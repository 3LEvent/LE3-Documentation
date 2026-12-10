---
sidebar_position: 2
---

# Core Web - `LE3-Web-Main`

Le site public du 3LEvent : forum, portail d'inscription, profils joueurs, back-office, dossier
de presse, et **passerelle HTTP du plugin Minecraft** vers le reste de l'écosystème.

| | |
| :--- | :--- |
| **Dépôt** | `LE3-Web-Main` |
| **Paquet npm** | `le3-app-server` |
| **Port** | `3000` |
| **Domaine** | `3levent.fr` |
| **Base** | MongoDB (`LE3_MONGO_URI`) |

Stack, arborescence et scripts : voir [Applications Web](./web-applications).

---

## 1. Responsabilités

1. **Forum** : catégories hiérarchiques, threads, commentaires, recherche, épinglage, verrouillage.
2. **Portail d'inscription** : liaison Microsoft (compte Minecraft) et Discord, OTP, rattachement
   à une équipe.
3. **Profils** : liaison/déliaison Discord et Twitch.
4. **Back-office `/admin`** : statistiques, architecture du forum, gestion des membres, audit,
   gestion du tournoi.
5. **Passerelle plugin** : `/api/plugin/*`, seul point de contact HTTP du serveur Minecraft.
6. **Journal du bus** : persiste chaque événement de `le3:eventbus` dans `eventlogs`, sauf
   `server.metrics.heartbeat`, avec une rétention de 30 jours.
7. **Dossier de presse** : page `/presskit` et archive des visuels construite à la demande.

---

## 2. Pages servies

| Route | Fichier | Garde |
| :--- | :--- | :--- |
| `/` | `index.html` | - |
| `/signup` | `signup.html` | - |
| `/forum` | `forum.html` | - |
| `/forum/threads/:id` | `thread.html` | - |
| `/forum/create` | `create-thread.html` | session requise, sinon redirection vers `/login` |
| `/search` | `search.html` | - |
| `/presskit` | `presskit.html` | - |
| `/profile` | `profile.html` | - |
| `/login` | `login.html` | redirige vers `/profile` si déjà connecté |
| `/admin` | `admin.html` | rôle `STAFF` ou `ADMIN`, sinon redirection vers `/login` |

### Redirections courtes

`server.ts` expose une table `REDIRECTS` :

| Chemin | Cible |
| :--- | :--- |
| `/wiki` | `3levent.gitbook.io/3levent` |
| `/soutien` | `ko-fi.com/M4M21T1YHZ/shop` |
| `/discord` | `discord.gg/MREthDheAK` |
| `/twitter` | `x.com/3LEvent_OFF` |
| `/youtube` | `youtube.com/@3LEvent` |
| `/direct` | `live.3levent.fr` |
| `/rules`, `/cgu`, `/credits` | threads du forum, par identifiant |

:::caution[Les trois dernières redirections sont fragiles]
`/rules`, `/cgu` et `/credits` pointent vers des threads du forum **par `ObjectId`**. Supprimer ou
recréer l'un de ces threads casse la redirection sans le moindre avertissement.
:::

---

## 3. API

### `/api/auth` - identité

`GET /microsoft/login` · `/microsoft/callback` · `/discord/login` · `/discord/callback` ·
`/twitch/login` · `/twitch/callback` · `/me` · `/logout`, `DELETE /discord/unlink` ·
`/twitch/unlink`.

Détail des flux : [Authentification et sessions](../architecture/authentication).

### `/api/portal` - inscription à l'événement

`GET /me` (statut du portail), `POST /otp/create`, flux Discord (`GET /auth/discord/login`,
`/auth/discord/callback`) et Microsoft (`GET /auth/microsoft/login`, `/auth/microsoft/callback`)
dédiés, `POST /signup` (finalisation).

### `/api/forum`

Lecture publique : `/categories`, `/news/latest`, `/activity`, `/search`, `/threads`,
`/threads/:id`, `/stats`, `/users/search`, `/my-posts`.

Écriture authentifiée : `POST /threads`, `PUT /threads/:id`, `POST /threads/:id/comments`,
`PUT /comments/:id`.

Modération : `PATCH /threads/:id/lock` et `DELETE /comments/:id` (`STAFF`, `ADMIN`),
`DELETE /threads/:id` et `PATCH /threads/:id/pin` (`ADMIN`).

### `/api/users`

`GET /me` (via `protect`), `GET /:id`, `DELETE /:id` (via `protect`). `POST /register` et
`POST /login` ne sont montées que si `LE3_LOCAL_AUTH_ENABLED=true`, derrière une limitation de
débit : voir [Authentification et sessions](../architecture/authentication).

### `/api/press` - dossier de presse

Deux routes publiques en lecture seule : `GET /kit` (textes, chiffres, visuels, règles et liens,
définis dans `services/press-kit.ts`) et `GET /assets.zip` (archive des visuels, construite à
chaque demande par `services/zip.ts`, sans cache serveur).

### `/api/admin`

Toutes les routes exigent `requireAuth` **et** `authorize(...)` :

| Section | Routes | Rôles |
| :--- | :--- | :--- |
| Dashboard | `GET /stats` | `STAFF`, `ADMIN` |
| Forum | `GET /categories/:id`, `POST /categories`, `PUT /categories/:id`, `PATCH /categories/reorder`, `DELETE /categories/:id` | `ADMIN` |
| Membres | `GET /users/search` | `STAFF`, `ADMIN` |
| Membres | `PATCH /users/status`, `DELETE /users/:id` | `ADMIN` |
| Audit | `GET /logs` | `ADMIN` |
| Tournoi | `GET /signups`, `GET /teams` | `STAFF`, `ADMIN` |
| Tournoi | `DELETE /signups/:id`, `DELETE /teams/:id` | `ADMIN` |

Quatre chemins défont une inscription au tournoi : désinscription par le staff
(`DELETE /signups/:id`), suppression d'une équipe (`DELETE /teams/:id`), déliaison Discord depuis
le profil et suppression d'un compte. Tous passent par `services/team-cleanup-service.ts`. Quand
le joueur concerné est capitaine, `dissolveTeam` supprime l'équipe et toutes ses inscriptions ;
sinon seule son inscription disparaît. `releaseTeamMembers` libère ensuite chaque joueur touché :
`isCaptain` à `false`, `assigned_team` retiré, rôle `CAPTAIN` ramené à `MEMBER` (un `ADMIN` ou un
`STAFF` garde le sien), rôles Discord d'inscrit et d'équipe retirés. À la déliaison Discord, ce
nettoyage passe avant l'effacement du `discord_id`, sans quoi les rôles ne pourraient plus être
retirés.

### `/api/plugin` - réservé au serveur Minecraft

`GET /sync-teams` et `POST /events`, authentifiées par l'en-tête `x-plugin-secret`.
Contrat détaillé : [Protocoles de communication](../architecture/communication-protocol).

---

## 4. Correspondance équipes site ↔ plugin

`plugin-api-controller.ts` traduit le nom d'équipe du site en `slotKey` du plugin :

| Équipe (site) | `slotKey` | Équipe (site) | `slotKey` |
| :--- | :--- | :--- | :--- |
| Requins Rouges | `red` | Renards Roses | `pink` |
| Bélier Bleus | `blue` | Vautours Violets | `purple` |
| Ours Orange | `orange` | Caimans Cyan | `cyan` |
| Jaguards Jaunes | `yellow` | Administrateurs | `admin` |
| Vipères Vertes | `green` | | |

Une équipe dont le nom n'est pas dans cette table reçoit le `slotKey` `unknown`, que le plugin
écarte avec un avertissement puisqu'aucun `team_slots.unknown` n'existe dans son `config.yml`.

Les comptes `ADMIN` et `STAFF` ayant lié leur compte Minecraft sont injectés automatiquement dans
l'équipe `admin`, mais **jamais** s'ils appartiennent déjà à une équipe de tournoi : l'équipe
admin a la priorité la plus basse, il n'y a pas de transfert. Si l'équipe `admin` n'existe pas en
base, elle est créée à la volée dans la réponse.

---

## 5. Mode maintenance

`createMaintenanceGuard(redisClient, 'le3:maintenance:main')` est monté juste après la session. Le
drapeau est écrit par le CMS du [Staff Panel](./staff-panel) ou par `/site maintenance` du bot
d'administration ; le Core ne fait que le lire. Aucun appel HTTP entre ces services.

## 6. Limitation de débit

`middleware/rate-limit.ts` compte les tentatives dans Redis (`le3:ratelimit:<nom>:<sujet>`) et
répond `429` au-delà du seuil. Quatre limiteurs : `otp` (5 codes par membre et par 10 minutes),
et, quand les routes locales sont activées, `register` (5 par heure et par IP), `login-ip` (20 par
15 minutes) et `login-account` (10 par 15 minutes et par pseudo).

## 7. Écritures venant d'ailleurs

La base du site n'est pas écrite que par Main. `LE3-Discord-Bot` y écrit de façon ciblée :
`verifications.used_at` (OTP consommé), `signups.status`, `ign` et `uuid` à la vérification, et
`teams.invite_code`. Ses modèles sont des copies conformes de ceux du site et n'ajoutent jamais de
champ : toute modification de schéma sur `users`, `teams`, `signups` ou `verifications` se répercute
dans le bot.

---

## 8. Variables d'environnement

| Variable | Rôle |
| :--- | :--- |
| `PORT`, `NODE_ENV` | Serveur (défaut `3000`) |
| `LE3_MONGO_URI` | MongoDB - **obligatoire** |
| `REDIS_URL` | Sessions, bus, limitation de débit - **obligatoire**, sans valeur par défaut |
| `LE3_SESSION_SECRET` | Secret de session - **obligatoire**, doit être identique au Live |
| `LE3_COOKIE_DOMAIN` | Domaine du cookie (`.3levent.fr`) - **obligatoire en production** |
| `LE3_JWT_SECRET` | Vérification des JWT dans `protect` |
| `LE3_PLUGIN_SECRET` | Secret partagé avec le plugin (`api.secret` du `config.yml`) |
| `LE3_MS_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | OAuth Microsoft - **obligatoires** |
| `LE3_DISCORD_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | OAuth Discord - **obligatoires** |
| `LE3_DISCORD_BOT_TOKEN`, `LE3_DISCORD_GUILD_ID` | Attribution de rôles Discord |
| `DISCORD_ROLE_INSCRIT_ID`, `DISCORD_TEAM_ROLES_IDS` | Identifiants de rôles Discord (liste séparée par des virgules) |
| `LE3_TWITCH_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | OAuth Twitch - **obligatoires** |
| `LE3_LOCAL_AUTH_ENABLED` | `true` monte les routes locales d'inscription et de connexion |

Une variable obligatoire absente fait échouer le démarrage (`requireEnv`).

Modèle complet et commenté : [`.env.example`](https://github.com/3LEvent/LE3-Web-Main/blob/main/.env.example).

---

### Prochaines étapes

* **[Live Web](./web-live)** · **[Staff Panel](./staff-panel)**
* **[Protocoles de communication](../architecture/communication-protocol)**
