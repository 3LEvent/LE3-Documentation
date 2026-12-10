---
sidebar_position: 4
---

# Staff Panel - `LE3-Web-Panel`

L'outil interne du staff, derrière SSO Authentik : monitoring serveur, répertoire des succès,
résultats des mini-jeux, éditeur de base de données, gestion des accès, CMS et calendrier.

| | |
| :--- | :--- |
| **Dépôt** | `LE3-Web-Panel` |
| **Paquet npm** | `le3-panel-server` |
| **Port** | `3200` |
| **Domaine** | `panel.3levent.fr` |
| **Bases** | MongoDB dédiée + MySQL des plugins (lecture/écriture auditée) |

Stack, arborescence et scripts : voir [Applications Web](./web-applications).

:::info[Le panel ne publie rien sur le bus]
C'est un **consommateur pur** : il reçoit la télémétrie et les mises à jour de roster, et
n'émet aucun événement. Ses canaux d'écriture vers les autres services sont les clés Redis
`le3:maintenance:*` et `le3:calendar:live`.
:::

---

## 1. Les modules

### Tableau de bord

* Métriques serveur en direct : TPS, MSPT, charge CPU, RAM, joueurs connectés. Les cartes
  montrent le serveur choisi dans le sélecteur « Serveur affiché » ; le graphique « Historique TPS
  par serveur » trace une courbe par instance (`main`, `minigames`, `pterodactyl`).
* Console de logs temps réel via **SSE** (`GET /api/dashboard/stream`).
* Hub de ressources configurable (wiki, docs, règlement, Docker, Pterodactyl), filtré par rôle
  via le champ `required_roles`.

Deux sources alimentent les mêmes collections et le même hub temps réel, de façon transparente
pour le frontend :

1. les événements `server.metrics.heartbeat` / `log.entry.created` reçus sur le bus (aucun
   service ne publie encore `log.entry.created`) ; les heartbeats sont persistés par échantillon,
   par instance ;
2. le **service Pterodactyl** (`pterodactyl-service.ts`), qui interroge directement le serveur de
   jeu quand il est configuré, et ne fait rien sinon.

Routes : `GET /api/dashboard/metrics` et `/resources` (`VIEW_DASHBOARD`), `/logs` (`VIEW_LOGS`),
`/stream` (l'une des deux).

`/metrics` lit l'historique **instance par instance** : les `limit` derniers points de chacune
(60 par défaut, 500 au plus), fusionnés du plus ancien au plus récent, chaque point gardant son
`instance`. Une lecture des N derniers points toutes instances confondues laissait le serveur le
plus bavard évincer les autres. `?instance=<id>` restreint la réponse à un serveur ; un
identifiant malformé répond 422 (`utils/metric-history.ts`).

:::caution[Les intervalles du moniteur Pterodactyl sont bruyants]
Chaque `spark tps` et chaque `list` envoyés par le moniteur s'affichent dans la console du serveur
de jeu. Les valeurs par défaut (`60000` ms et `300000` ms) sont un compromis ; les baisser rend les
logs illisibles pour les administrateurs connectés en console.
:::

### Gestion in-game

Répertoire des succès lu directement depuis `achievements.yml` (le fichier du plugin, ou son
miroir désigné par `LE3_ACHIEVEMENTS_CONFIG_PATH`), avec filtres par jour et par monde.

Routes : `GET /api/achievements`, `/days`, `/worlds`, `/:id/yaml`, toutes sous
`MANAGE_ACHIEVEMENTS`. La liste est paginée et triée côté serveur.

:::warning[Ce module est en lecture seule]
Il n'existe **aucune** route d'attribution ou de progression de succès dans le panel. Les succès
sont accordés uniquement en jeu, par `/achievement give|add|set` ou par les déclencheurs du
plugin.

Pour corriger une progression à la main, deux voies restent ouvertes : la commande in-game, ou
l'éditeur de base de données ci-dessous.
:::

### Mini-jeux

Lecture seule des tables écrites par `LE3-Plugin-Minigames` et du journal `point_awards` du Core
(`services/minigame-results-service.ts`) : liste des matchs, détail d'un match par manche et par
équipe, journal des crédits avec l'instance qui les a écrits (`main` ou `minigames`). Requêtes
paramétrées à colonnes explicites : rien ne s'y écrit. Chaque match montre le nom affiché du jeu
à côté de son identifiant, tiré de `public/js/game-names.ts`, copie de la table du Live à tenir
alignée avec elle. Une base injoignable est expliquée sur la
page plutôt que présentée comme une liste vide.

Routes : `GET /api/minigames/matches`, `/matches/:matchId`, `/awards`, sous `VIEW_DASHBOARD`.
Le filtre `?prefix=` de `/awards` est pris littéralement : un `%` ou un `_` saisi ne sert pas de
joker.

### Éditeur de base de données

Remplace phpMyAdmin pour la base MySQL des plugins. Restreint à une **liste blanche stricte**
(`EDITABLE_TABLES`) : le nom de table *et* chaque nom de colonne sont validés avant toute requête
(`assertEditableTable`, `assertEditableColumn`), ce qui ferme la porte à l'injection par
identifiant.

| Table | Clé primaire | Colonnes éditables |
| :--- | :--- | :--- |
| `teams` | `id` | `id`, `name`, `points` |
| `team_achievements` | `team_id`, `achievement_key` | + `progress`, `completed` |
| `player_achievements` | `team_id`, `player_id`, `achievement_key` | (clé seule) |
| `core_settings` | `setting_key` | `setting_key`, `setting_value` |

Les tables des autres plugins, `point_awards`, `team_roster_snapshot` et `team_overrides` n'y
figurent pas.

Pagination bornée (25 par défaut, 100 maximum) et recherche `LIKE` sur les colonnes autorisées.
**Chaque écriture est auditée** : `dbeditoraudits` conserve l'auteur, l'action, la clé primaire
et les états `before` / `after`.

Routes : `GET /api/db-editor/tables`, `/tables/:table/rows`, `POST`/`PATCH`/`DELETE`
`/tables/:table/rows`, `GET /audit`.

### IAM

Gestion des rôles panel, des groupes d'accès et de l'annuaire du staff. Toutes les routes sont
protégées en bloc :

```ts
router.use(requireAuth, requirePermission('MANAGE_IAM'));
```

Routes : `GET /health`, `/access-groups`, `/roles`, `PUT /roles`, `DELETE /roles/:id`,
`GET /staff`, `PATCH /staff/:id/role`, `PATCH /staff/:id/status`, `DELETE /staff/:id`.
Chaque action est bornée par la hiérarchie des rôles (priorité et non-amplification).

Modèle de permissions complet : [Authentification et sessions](../architecture/authentication).

### CMS

`GET/PATCH /api/cms/config` (maintenance par site et son message, `registrations_open` qui
autorise ou non la création automatique des comptes staff), `GET/PATCH /api/cms/env`
(intégrations), `GET/PUT /api/cms/achievements-file` (édition du YAML des succès, forme
validée), `GET /api/cms/roles`, et la gestion des liens de ressources (`GET /links`, `PUT /links`,
`DELETE /links/:id`). `GET /config` et `GET /links` n'exigent qu'une session ; le reste exige
`MANAGE_CMS`.

Onze clés seulement sont exposées par `/api/cms/env` :

```text
LE3_DISCORD_CLIENT_ID / _CLIENT_SECRET / _REDIRECT_URI
LE3_PLUGIN_MYSQL_HOST / _PORT / _DATABASE / _USER / _PASSWORD
LE3_PTERODACTYL_URL / _API_KEY / _SERVER_ID
```

Les trois secrets de la liste (`LE3_DISCORD_CLIENT_SECRET`, `LE3_PLUGIN_MYSQL_PASSWORD`,
`LE3_PTERODACTYL_API_KEY`) ne sont jamais renvoyés au navigateur, seulement leur présence. **En
production, le formulaire est en lecture seule** : les valeurs vivent dans Infisical, et une
écriture dans un `.env` serait perdue au redémarrage. L'écriture (`.env` + `process.env`, sans
redémarrage) n'existe qu'en développement.

:::danger[Les clés `LE3_AUTHENTIK_*` ne sont pas éditables depuis le CMS]
C'est volontaire : une faute de frappe sur l'issuer ou le `client_id` verrouillerait **tout le
monde** hors du panel, y compris l'administrateur qui vient de faire la modification, et sans
possibilité de correction par l'interface. Ces clés se modifient uniquement dans l'environnement.
:::

### Calendrier

`GET/POST /api/calendar`, `PUT /api/calendar/:id`, `DELETE /api/calendar/:id` et
`POST /api/calendar/republish`. Le panel possède le programme des épreuves affiché sur
`live.3levent.fr` : il vit dans sa propre base, comme le reste du contenu éditorial. Un créneau
peut désigner un mini-jeu (`game_slug`), que la modification d'un créneau conserve.

Le site Live ne lit jamais la base du panel. Chaque mutation republie le calendrier complet dans
la clé Redis partagée `le3:calendar:live`, **avec relecture après écriture** : un `SET` qui
réussit contre une autre instance Redis que celle lue par Live donnerait un panel affichant
« publié » pendant que le site garde l'ancien programme. C'est le même mécanisme, et le même
contrôle, que la bascule de maintenance.

Le calendrier est également republié au démarrage du panel, ce qui couvre un vidage de Redis ou
un démarrage à froid.

:::info[Une écriture qui persiste sans publier répond 207]
Si l'événement est bien enregistré en base mais que la publication vers Live échoue, l'API
renvoie **207** avec la raison, jamais un succès. L'opérateur voit que sa modification n'est pas
encore visible du public.
:::

Toutes ces routes exigent **`MANAGE_CALENDAR`**, une permission distincte de `MANAGE_CMS` :
confier le programme public à quelqu'un ne suppose pas de lui ouvrir la configuration du site,
l'éditeur d'intégrations et les liens de ressources.

### Recherche

`GET /api/search` expose une recherche universelle sur les entités du panel, protégée par
`requireAuth` seul.

---

## 2. Sécurité : trois barrières

1. **Pages** : `PRIVATE_PAGES` (`dashboard`, `achievements`, `database`, `iam`, `profile`, `cms`,
   `calendar`, `minigames`) est déclaré **avant** `express.static`, pour qu'un HTML privé ne
   puisse jamais être servi à un visiteur non authentifié. `/` redirige vers `/dashboard.html` ou
   `/login.html` selon la session.
2. **Navigation** : le frontend masque les onglets non autorisés. Confort, pas sécurité.
3. **API** : chaque route re-vérifie sa permission via `requirePermission`. C'est la seule
   barrière qui compte.

La session du panel est **isolée** de celle des joueurs : cookie `le3panel.sid`, préfixe Redis
`le3panel:sess:`, TTL de 8 heures - une session de panel staff ne doit pas traîner des jours.

---

## 3. Temps réel : une souscription, N onglets

```text
Redis le3:eventbus ──► telemetry-consumer ──► realtimeHub (EventEmitter) ──► N flux SSE
                              ├──► MongoDB (servermetrics / serverlogs, capped)
                              └──► MongoDB (teamcaches, sur team.roster.updated)
```

Ouvrir dix onglets du dashboard ne crée **pas** dix souscriptions Redis : une seule souscription
par processus alimente un hub in-process qui diffuse à tous les clients SSE.

---

## 4. Développement local

Le panel est la seule application avec un environnement local complet et scripté.

```bash
npm install
cp .env.example .env      # puis remplir
npm run docker:up         # mongo + redis + mysql (données de démo)
npm run seed:dev          # rôles panel + config du site (aucun compte staff)
npm run seed:links        # liens de ressources du staff (facultatif)
npm run build
npm start                 # http://localhost:3200
```

Sur la page de connexion, le bouton **« Connexion développeur (local) »** ouvre une session
`SUPER_ADMIN` sans instance Authentik. Il exige les **deux** conditions :
`NODE_ENV !== 'production'` **et** `LE3_DEV_AUTH_BYPASS=true`.

`docker-compose.dev.yml` lance MongoDB 7, Redis 7 (Alpine) et MySQL 8 (port hôte **3307** pour
éviter le conflit avec un MySQL local), initialisé par `scripts/mysql-init.sql` qui reproduit les
quatre tables éditables du Core avec des données de démonstration, et crée vides trois tables
des mini-jeux (`minigame_matches`, `minigame_round_results`, `minigame_absences`) et
`point_awards` : la page mini-jeux s'affiche en local, sans aucun match.

Arrêt : `npm run docker:down` (`-v` pour effacer les volumes).

Rechargement à chaud : `npm run dev` (backend) et `npm run dev:css` (Tailwind) dans deux
terminaux.

---

## 5. Variables d'environnement

| Variable | Rôle |
| :--- | :--- |
| `PORT`, `NODE_ENV` | Serveur (défaut `3200`) |
| `LE3_MONGO_URI` | MongoDB du panel - **obligatoire** |
| `REDIS_URL` | Bus **partagé** avec le Core, le Live, le bot d'administration et le plugin - **obligatoire** |
| `LE3_SESSION_SECRET`, `LE3_COOKIE_DOMAIN` | Session isolée du panel |
| `LE3_AUTHENTIK_ISSUER` | Issuer OIDC, **slash final obligatoire** |
| `LE3_AUTHENTIK_CLIENT_ID` / `_CLIENT_SECRET` | Client OIDC |
| `LE3_AUTHENTIK_REDIRECT_URI` | Doit correspondre **au caractère près** à Authentik |
| `LE3_AUTHENTIK_POST_LOGOUT_REDIRECT_URI`, `LE3_AUTHENTIK_SCOPES` | Optionnels ; des scopes vides ou absents valent `openid profile email` |
| `LE3_BOOTSTRAP_SUPER_ADMIN` | Amorçage du premier admin - **à vider ensuite** |
| `LE3_DEV_AUTH_BYPASS` | Bypass local, jamais en production |
| `LE3_DISCORD_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | Liaison Discord (jamais connexion) |
| `LE3_ACHIEVEMENTS_CONFIG_PATH` | Chemin du `achievements.yml` |
| `LE3_PLUGIN_MYSQL_HOST` / `_PORT` (3306 par défaut) / `_DATABASE` / `_USER` / `_PASSWORD` | Base des plugins |
| `LE3_PTERODACTYL_URL` / `_API_KEY` / `_SERVER_ID` | Clé **client** (`ptlc_…`) avec accès console |
| `LE3_PTERODACTYL_TPS_INTERVAL_MS` / `_LIST_INTERVAL_MS` / `_RAM_MAX_MB` | Réglages du moniteur, optionnels |
| `LE3_PANEL_URL` | URL publique - **obligatoire** |
| `LE3_PANEL_ALLOWED_ORIGIN` | Origines CORS, liste séparée par des virgules ; non définie = aucune origine croisée autorisée |

Modèle complet et commenté : [`.env.example`](https://github.com/3LEvent/LE3-Web-Panel/blob/main/.env.example).

---

### Prochaines étapes

* **[Authentification et sessions](../architecture/authentication)**
* **[Schéma des données](../architecture/database-schema)**
* **[Core Web](./web-core)** · **[Live Web](./web-live)**
