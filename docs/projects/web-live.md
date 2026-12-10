---
sidebar_position: 3
---

# Live Web - `LE3-Web-Live`

Le front temps réel destiné aux spectateurs et au cast : classement des équipes, phase de
l'événement, derniers résultats, statut des streams Twitch, pronostics, overlays et régie.

| | |
| :--- | :--- |
| **Dépôt** | `LE3-Web-Live` |
| **Paquet npm** | `le3-live-server` |
| **Port** | `3001` |
| **Domaine** | `live.3levent.fr` |
| **Base** | MongoDB du site (`LE3_MONGO_URI`) : collections `live*` et `predictions` à lui, `users`, `teams`, `signups` en lecture |

Stack, arborescence et scripts : voir [Applications Web](./web-applications).

---

## 1. Principe : un read-model, pas une API cliente

Le Live **n'appelle jamais** l'API du Core et **n'ouvre jamais** la base MySQL des plugins. Il
s'abonne au bus `le3:eventbus` et projette les événements qu'il comprend dans ses collections
`live*` (`live-event-consumer.ts`). Le classement et le statut de partie sont servis depuis cette
projection, croisée avec les équipes et inscriptions du site.

```text
plugin ──publish──► le3:eventbus ──► live-event-consumer ──► MongoDB Live
Core   ──publish──►                                                │
                                            GET /api/live/leaderboard
```

Le Live reste ainsi disponible même si le Core est arrêté ou si le serveur Minecraft redémarre.

### Événements consommés

| Type | Payload | Projection |
| :--- | :--- | :--- |
| `plugin.teams.snapshot` | `{ teams: [{ slotKey, name, members }] }` | upsert de `liveteamstates` (nom, points à 0 à la création) |
| `plugin.team.points.updated` | `{ slotKey, points }` | mise à jour des points |
| `plugin.achievement.granted` | `{ uuid, achievementKey?, slotKey? }` | `$inc` sur `liveplayerachievementstates` |
| `plugin.settings.updated` | `{ key, value }` | upsert de `livesettingstates` (ex. `hide_scores`) |
| `event.phase.changed` | `{ from, to, edition, actor, revision }` | upsert de `liveeventstates` (`key: 'current'`), ignoré si `revision` est plus ancien, sauf si la phase enregistrée date de plus de 60 secondes (`STALE_PHASE_MS`) |
| `minigame.match.completed` | `{ matchId, gameId, edition, ranking, awards }` | upsert de `livematchresults` par `match_id` |
| `event.boss.defeated` | `{ bossId, teams, damage, day }` | insertion dans `livebossdefeats` |

Une révision qui redescend signifie que la ligne d'état du plugin a été recréée (table vidée,
nouvelle base) : sans échappatoire, l'ancienne phase resterait affichée pour toujours. Pub/Sub ne
réordonne qu'à quelques millisecondes près, donc une phase vieille de plus d'une minute ne bloque
plus une révision inférieure.

Le plugin publie l'identifiant d'un jeu (`gameId`), jamais son nom. `backend/utils/game-names.ts`
(`GAME_NAMES`, `gameName()`) en garde la copie, une entrée par jeu du roster plus `manual` : elle
se tient alignée sur les noms du plugin (`game.name.<id>`) quand un jeu est ajouté ou renommé,
comme sa copie `public/js/game-names.ts` du panel. Un
identifiant inconnu s'affiche tel quel.

Tout autre type est **ignoré volontairement** (`default: break`), ce qui permet d'ajouter des
producteurs sans toucher à ce fichier.

Les `slotKey` sont normalisés en minuscules, les UUID en minuscules sans tirets. Une erreur de
projection est journalisée et n'interrompt pas l'abonnement.

### Événement publié

Le Live publie `EventTypes.PREDICTION_CREATED` (`live.prediction.created`) à chaque vote
enregistré, avec le payload `{ userId, username, teamId, teamName }`.

Aucun service ne le consomme : il est déclaré dans le contrat pour qu'un consommateur puisse s'y
abonner sans toucher au producteur.

---

## 2. API

### `GET /api/live/leaderboard`

Fusionne les équipes et inscriptions approuvées du site (jointure par nom normalisé, une seule
requête groupée) avec le read-model événementiel. **Mise en cache Redis 5 secondes** dans la clé
`leaderboard_live_data`, partagée par toutes les instances.

### `GET /api/live/game-status`

Renvoie l'épreuve en cours du calendrier (nom, description, modalités, image), le nom de la
suivante et un compte à rebours en secondes, plus la phase projetée (`phase`, `phase_since`), le
dernier match (`last_match`, avec le nom affiché du jeu dans `game_name`) et le dernier boss
vaincu (`last_boss`). Le statut vaut
`IN_PROGRESS` quand la phase est `MINIGAME` ou `VOTE` ; sans phase connue, quand une épreuve du
calendrier est en cours.

### `GET /api/live/schedule`

Renvoie le programme complet, chaque épreuve portant un statut `PAST`, `LIVE` ou `UPCOMING`
calculé au moment de la requête. La page publique n'affiche plus de section calendrier ; la route
reste servie.

:::info[Le calendrier est édité depuis le panel]
Le panel possède le calendrier dans sa propre base et le publie dans la clé Redis partagée
`le3:calendar:live`. Live la lit à travers `services/calendar-service.ts`, avec un cache de cinq
secondes.

**Aucune donnée de repli.** Si Redis est injoignable ou la clé absente, le site affiche un
programme vide. Un planning de secours masquerait une publication ratée, c'est-à-dire
exactement le défaut que cette architecture corrige.
:::

### `POST /api/predictions/vote` · `GET /api/predictions/my-vote`

Pronostic du spectateur sur l'équipe gagnante, protégé par `protect` (session partagée).
La logique valide l'équipe demandée, refuse un second vote, persiste dans `predictions`, déclenche
un **webhook Discord** (`DISCORD_PREDICTION_WEBHOOK_URL`) puis publie l'événement sur le bus.

### `GET /api/cast/overlays` · `GET /api/cast/obs-scenes.json`

Routes publiques en lecture seule de la régie du cast. La première renvoie le catalogue des
overlays (`services/overlay-catalog.ts`) et les scènes conseillées ; la seconde télécharge une
collection de scènes OBS prête à importer, dont les URL portent l'origine de l'instance (lue dans
`x-forwarded-host` derrière le proxy). Un overlay ne se règle que par les paramètres de son URL :
la régie n'écrit rien et ne demande aucune session. La collection compte cinq scènes : Attente, Direct, Entre deux jeux, Pause,
Podium.

---

## 3. Régie et overlays du cast

`/cast` sert `cast.html`, la régie : elle liste les overlays, construit leurs URL et propose le
fichier de scènes OBS. Les overlays sont des pages statiques `public/overlay/<clé>.html` (base
commune `_base.css`, logique dans `public/js/overlay-kit.ts`), chacune dessinée à une taille fixe :
`top-bar`, `leaderboard`, `players`, `phase`, `countdown`, `game-card`, `last-match`, `boss`,
`team-focus`, `lower-third`, `ticker`, `standby`, `break`, `podium`. Le catalogue est la seule
liste : en ajouter un se fait dans `overlay-catalog.ts`.

---

## 4. Intégration Twitch

`TwitchService.start()` est lancé au démarrage, juste après la connexion MongoDB. C'est un worker
de fond qui :

1. obtient un *App Access Token* via le flux **Client Credentials** ;
2. interroge périodiquement l'API **Helix** (`/streams` et `/users`) pour les pseudos Twitch liés ;
3. maintient un cache en mémoire indexé par `twitch_username` en minuscules, contenant le statut
   « en direct » et l'URL de l'avatar.

Le cache est en mémoire : il est reconstruit à chaque redémarrage et n'est pas partagé entre
instances. Un échec d'authentification remet le jeton à vide : le cycle s'arrête au lieu
d'interroger Helix avec un jeton périmé, et le suivant se réauthentifie.

---

## 5. Routage frontend

`/cast` est servi nommément ; les overlays, demandés avec leur extension, passent par
`express.static`. Toute autre requête ne commençant pas par `/api` renvoie `index.html`.

```ts
app.get(/^(?!\/api).*/, (_req, res) => res.sendFile(path.join(PUBLIC_PATH, 'index.html')));
```

Le frontend tient en quatre fichiers : `live-api.ts` (appels réseau), `live-ui.ts` (rendu),
`overlay-kit.ts` (overlays) et `utils.ts`.

---

## 6. Session partagée avec le Core

Même cookie `3levent.sid`, même préfixe `le3:sess:`, même TTL de 7 jours, domaine
`.3levent.fr`. Le middleware `protect` du Live est **purement basé sur la session** : il n'accepte
pas de JWT, contrairement à son homonyme du Core.

:::danger[Démarrage fail-fast]
Le Live **refuse de démarrer** si `LE3_SESSION_SECRET`, `LE3_MONGO_URI` ou `REDIS_URL` manque,
ou `LE3_COOKIE_DOMAIN` en production : il n'existe aucune valeur de repli. Le Core applique la
même règle.
:::

---

## 7. Thème sombre

Le Live est la seule application au thème sombre. Ses tokens propres, définis dans
`public/src/input.css`, s'ajoutent à la palette de marque :

| Token | Valeur | Usage |
| :--- | :--- | :--- |
| `--color-live-bg` | `#0f1424` | Fond principal |
| `--color-live-panel` | `#161d31` | Conteneurs et cartes |
| `--color-live-card` | `#202840` | Lignes du classement |
| `--color-live-border` | `#ffffff1a` | Bordures (blanc 10 %) |

Le Live conserve aussi la palette historique complète (`le3-yellow`, `le3-pink`) et les couleurs
sociales réelles des plateformes, là où le Core les a fusionnées. Voir
[Design System](../guidelines/design-system).

---

## 8. Variables d'environnement

| Variable | Rôle |
| :--- | :--- |
| `PORT`, `NODE_ENV` | Serveur (défaut `3001`) |
| `LE3_MONGO_URI` | MongoDB - **obligatoire** |
| `REDIS_URL` | Sessions, bus, cache du classement, calendrier - **obligatoire** |
| `LE3_SESSION_SECRET` | **Identique au Core** - obligatoire |
| `LE3_COOKIE_DOMAIN` | Domaine du cookie (`.3levent.fr`) - **obligatoire en production** |
| `TWITCH_CLIENT_ID` / `TWITCH_CLIENT_SECRET` | API Helix |
| `DISCORD_PREDICTION_WEBHOOK_URL` | Notification des pronostics |

:::note[Deux variables sans le préfixe `LE3_`]
`TWITCH_CLIENT_ID` et `TWITCH_CLIENT_SECRET` échappent à la convention `LE3_` appliquée partout
ailleurs, y compris aux variables Twitch du Core (`LE3_TWITCH_*`). C'est l'état déployé : renommer
ces deux clés est une rupture, elle demande de mettre à jour le coffre Infisical et les conteneurs
en même temps que le code.
:::

Modèle complet et commenté : [`.env.example`](https://github.com/3LEvent/LE3-Web-Live/blob/main/.env.example).

---

### Prochaines étapes

* **[Core Web](./web-core)** · **[Staff Panel](./staff-panel)**
* **[Schéma des données](../architecture/database-schema)**
