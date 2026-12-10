---
sidebar_position: 3
---

# Protocoles de Communication

Tous les canaux par lesquels les services du 3LEvent échangent des données. Les lectures directes
d'une base par un autre service (panel sur MySQL, bots sur MongoDB) sont décrites dans
[Schéma des données](./database-schema) ; l'API Java entre plugins dans
[Plugins Minecraft](../projects/minecraft-plugins).

---

## 1. Les canaux, en une table

| Canal | Producteurs | Consommateurs | Transport |
| :--- | :--- | :--- | :--- |
| **Bus d'événements** | Plugins (via le Core), Main, Live | Plugin Core, Main, Live, Panel, Discord-Admin | Redis Pub/Sub, canal `le3:eventbus` |
| **API Plugin** | Plugin Core | Main | HTTPS + en-tête `x-plugin-secret` |
| **API navigateur** | Frontends `public/js/*.ts` | Core, Live, Panel | `fetch` + cookie de session |
| **Flux temps réel** | Panel | Navigateurs staff | SSE (`GET /api/dashboard/stream`) |
| **Drapeaux partagés** | Panel, Discord-Admin | Main, Live | Clés Redis `le3:maintenance:*` |
| **Calendrier publié** | Panel | Live, Discord-Admin | Clé Redis `le3:calendar:live` |
| **Suivi des déploiements** | Serveur (`deploy.sh`) | Discord-Admin | Canal Redis `le3:admin:deploy` |
| **Cache partagé** | Plugin Core | Écosystème | Clés Redis `le3:core:team:*` |
| **Limitation de débit** | Main | Main | Clés Redis `le3:ratelimit:*` |

---

## 2. Bus d'événements (Redis Pub/Sub)

### Enveloppe standard

Toute publication sur `le3:eventbus` est un JSON respectant `EcosystemEventEnvelope`
(`backend/events/ecosystem-event.ts`). Les messages qui ne valident pas
`isEcosystemEventEnvelope()` sont ignorés avec un avertissement.

```json
{
  "eventId": "6f1c2f2e-...",
  "type": "plugin.team.points.updated",
  "version": 1,
  "occurredAt": "2026-08-02T15:30:00.000Z",
  "source": {
    "service": "minecraft-plugin",
    "instanceId": "main",
    "environment": "production"
  },
  "aggregate": { "type": "team", "id": "red" },
  "correlationId": "1b0f...",
  "causationId": null,
  "payload": { "slotKey": "red", "points": 420 }
}
```

| Champ | Règle |
| :--- | :--- |
| `eventId` | UUID unique. Sert de clé d'idempotence côté Core (index unique sur `event_id`). |
| `type` | `<domaine>.<entité>.<action>`. **Jamais** de suffixe de version. Voir le catalogue ci-dessous. |
| `version` | Version du *payload*. Incrémentée sur toute rupture de compatibilité. |
| `source.service` | `minecraft-plugin`, `core-web`, `live-web`, `panel-web`, `discord-bot`, `unknown`. |
| `source.instanceId` | Identifiant de l'instance émettrice. Côté plugin : `general.instance_id` du `config.yml` du Core (`main` ou `minigames`), obligatoire. Côté Main : `HOSTNAME`. |
| `source.environment` | `production`, `development`… Côté plugin, vient de `general.environment` du `config.yml`. |
| `aggregate` | Entité concernée : `{ type, id }`. Permet le regroupement et le rejeu. |
| `correlationId` | Identifie une chaîne d'actions. Généré si absent. |
| `causationId` | `eventId` de l'événement déclencheur, ou `null`. |

Utilisez toujours la fabrique `createEcosystemEvent()` (TypeScript) ou `EcosystemEvent.envelope()`
(Java) plutôt que de construire l'objet à la main : elles remplissent `eventId`, `occurredAt`,
`environment` et `correlationId` avec les bonnes valeurs par défaut.

:::danger[Pas de suffixe `.v<n>` dans le type]
La version vit **uniquement** dans le champ `version` de l'enveloppe. Deux endroits pour la même
information finissent toujours par se contredire : un type suffixé n'a aucun abonné et part
dans le vide.
:::

### Contrat dupliqué : règle d'or

`ecosystem-event.ts` existe en quatre exemplaires (Main, Live, Panel, Discord-Admin) et les copies
doivent rester **identiques au caractère près**, pas seulement compatibles. Un test de contrat
(`ecosystem-event.test.ts`) fige la liste des `EventTypes` dans chaque dépôt : un type ajouté
dans un seul dépôt fait échouer sa propre CI tant que le test n'est pas mis à jour, et les
empreintes divergent.

Vérification manuelle :

```bash
md5 repos/LE3-Web-{Main,Live,Panel}/backend/events/ecosystem-event.ts \
    repos/LE3-Discord-Admin/backend/events/ecosystem-event.ts
# une seule empreinte attendue
```

Le plugin Minecraft porte la même définition en Java
(`fr.le3event.core.redis.EcosystemEvent`, testée par `EcosystemEventTest`) : elle doit être
modifiée dans la même série de PR, et `CONTRACT_REVISION` incrémenté des deux côtés. Révision
courante : **`2026-09-16.1`**. Les plugins Event, Minigames et Exploration n'ont pas de copie :
ils publient avec les constantes `EcosystemEvent.Types` du Core.

### Catalogue des types d'événements

Tous les types sont déclarés dans `EventTypes` (TypeScript) et `EcosystemEvent.Types` (Java).
**Aucun producteur ni consommateur ne doit utiliser une chaîne littérale** : une faute de frappe y
produit un consommateur qui ne reçoit jamais rien, sans la moindre erreur.

**Publiés par le plugin Core**, directement sur Redis :

| Constante | Type | Payload | Consommé par |
| :--- | :--- | :--- | :--- |
| `TEAM_ROSTER_UPDATED` | `team.roster.updated` | `{ slotKey, name, points, memberCount, lpGroup }` | Panel (`teamcaches`), l'autre serveur |
| `TEAM_POINTS_UPDATED` | `plugin.team.points.updated` | `{ slotKey, points }` | Live (classement), l'autre serveur |
| `PLAYER_ACHIEVEMENT_GRANTED` | `plugin.achievement.granted` | `{ uuid, achievementKey, slotKey }` | Live (compteur joueur) |
| `SETTING_UPDATED` | `plugin.settings.updated` | `{ key, value }` | Live (réglages, ex. `hide_scores`), l'autre serveur |
| `METRICS_HEARTBEAT` | `server.metrics.heartbeat` | `{ tps, mspt, cpuLoad, ramUsedMb, ramMaxMb, playersOnline }` | Panel, Discord-Admin |

`TEAM_ROSTER_UPDATED` et `TEAM_POINTS_UPDATED` sont émis par `TeamManager` à chaque
synchronisation et à chaque variation de score ; le total publié est relu dans MySQL.
`PLAYER_ACHIEVEMENT_GRANTED` est émis par `AchievementManager` quand un joueur est crédité.
`SETTING_UPDATED` est émis par `LE3CorePlugin.setHideScoresEnabled()`. `METRICS_HEARTBEAT` est
émis par `MetricsPublisher` toutes les `redis.metrics.interval_seconds` (30 s par défaut, 5 s
minimum), sauf si `redis.metrics.enabled` vaut `false`.

Le Core tourne sur deux serveurs qui partagent la même base. Chacun consomme les
`TEAM_POINTS_UPDATED`, `TEAM_ROSTER_UPDATED` et `SETTING_UPDATED` (`hide_scores`) de l'autre pour
rafraîchir sa copie en mémoire, sans republier.

**Publiés par les plugins de l'événement**, par le client Redis du Core (`LE3Core.bus()`) :

| Constante | Type | Émetteur | Payload | Consommé par |
| :--- | :--- | :--- | :--- | :--- |
| `EVENT_PHASE_CHANGED` | `event.phase.changed` | `LE3-Plugin-Event` (`PhaseService`), à chaque transition acceptée | `{ from, to, edition, actor, revision }` | Live (phase) |
| `MINIGAME_ROUND_COMPLETED` | `minigame.round.completed` | `LE3-Plugin-Minigames` (`MatchRunner`), à chaque manche comptée | `{ matchId, gameId, round, rounds, points }` | aucun consommateur |
| `MINIGAME_MATCH_COMPLETED` | `minigame.match.completed` | `LE3-Plugin-Minigames`, une fois les points écrits dans `point_awards` | `{ matchId, gameId, edition, ranking, awards }` | Live (derniers résultats) |
| `EVENT_BOSS_DEFEATED` | `event.boss.defeated` | `LE3-Plugin-Exploration` (`Bosses`) | `{ bossId, teams, damage, day }` | Live (boss vaincus) |

Aucun de ces quatre types ne porte d'état qui décide quoi que ce soit : MySQL reste la vérité, et
un consommateur qui en manque un le rattrape en relisant la base. Les manches de test et
d'échauffement ne publient rien. Un `revision` de phase inférieur à celui déjà vu signale un
message périmé.

**Publié par le Core** :

| Constante | Type | Payload | Consommé par |
| :--- | :--- | :--- | :--- |
| `TEAM_SNAPSHOT_PUBLISHED` | `plugin.teams.snapshot` | `{ teams: [{ slotKey, name, members[] }] }` | Live (read-model équipes), **plugin** (re-synchronisation, hors auto-écho) |

:::warning[Boucle de rebouclage sur `plugin.teams.snapshot`]
Ce type est publié en réponse à `GET /api/plugin/sync-teams`, dont le plugin est le seul appelant.
Se re-synchroniser à chaque snapshot produirait une boucle infinie : sync → snapshot → sync → …

`TeamManager.wasSyncRequestedRecently()` horodate chaque requête sortante et ignore les snapshots
reçus dans les **30 secondes** qui suivent : ce sont ses propres échos. Un snapshot arrivant hors
de cette fenêtre a été déclenché par quelqu'un d'autre et provoque bien une re-synchronisation.
:::

**Télémétrie serveur → Panel** :

| Constante | Type | Effet |
| :--- | :--- | :--- |
| `METRICS_HEARTBEAT` | `server.metrics.heartbeat` | Panel : persisté dans `servermetrics` (échantillonné par instance) + diffusé en SSE. Discord-Admin : surveillance de chaque instance, alerte quand elle se tait |
| `LOG_ENTRY_CREATED` | `log.entry.created` | Panel : persisté dans `serverlogs` + diffusé en SSE ; Discord-Admin : relayé dans Discord. **Aucun émetteur** : aucun plugin ne publie ses logs, seuls ceux de Pterodactyl arrivent au panel |

**Publié par le Live** :

| Constante | Type | Payload | Consommé par |
| :--- | :--- | :--- | :--- |
| `PREDICTION_CREATED` | `live.prediction.created` | `{ userId, username, teamId, teamName }` | aucun consommateur |

:::note[Un type sans consommateur reste un type du contrat]
Il est déclaré dans les cinq copies pour qu'un service puisse s'y abonner sans toucher au
producteur. C'est aussi le cas de `minigame.round.completed`.
:::

:::info[Types supprimés le 2026-08-02]
Les types `achievement.progress.updated`, `achievement.granted` et les trois commandes
`achievement.*.requested` n'existent plus. Les succès sont attribués **uniquement** dans le
plugin ; le Panel n'en est qu'un annuaire en lecture seule.
:::

### Auto-filtrage

Un service ne réagit jamais à ses propres événements : ils reviennent sur le même canal, et les
traiter produirait une boucle. Côté plugin, le Core tourne sur deux serveurs sous le même
`source.service` : `EcosystemEventBus.isOwnEcho()` compare donc **le service et
`source.instanceId`** à `general.instance_id`, et laisse tomber le message avant même de chercher
un handler. Un événement du serveur voisin passe, le sien non.

### Règle de tolérance

Chaque consommateur ignore explicitement les types qu'il ne connaît pas
(`default: break` dans le `switch`). C'est ce qui permet d'ajouter un producteur ou un
consommateur sans toucher aux services existants.

### Persistance et idempotence

Le Core abonne `startEventLogConsumer` au bus et écrit chaque enveloppe dans la collection
`eventlogs` (modèle `EventLog`) via un `updateOne(..., { upsert: true })` sur `event_id`. Une
erreur de clé dupliquée (`11000`) est traitée comme un succès : elle signifie qu'une autre
instance a déjà persisté l'événement. Le journal est donc sûr en scaling horizontal.

---

## 3. API Plugin (HTTP, secret partagé)

Le plugin Core est le seul client de ces deux routes, montées sous `/api/plugin` sur Main.
Elles ne sont **pas** protégées par session : l'authentification repose sur l'en-tête
`x-plugin-secret`, comparé à `process.env.LE3_PLUGIN_SECRET` avec `secureCompare()` (comparaison à
temps constant, protection contre les attaques temporelles).

### `GET /api/plugin/sync-teams`

Renvoie la composition des équipes telle que définie **sur le site**. C'est la source de vérité :
le plugin gère les équipes en lecture seule.

* Le nom d'équipe du site est traduit en `slotKey` du plugin via `TEAM_SLOT_MAP`
  (`Requins Rouges` → `red`, `Bélier Bleus` → `blue`, …, `Administrateurs` → `admin`) ; un nom
  absent de la table donne `unknown`.
* Les comptes `ADMIN` et `STAFF` ayant lié leur compte Minecraft sont injectés dans l'équipe
  `admin`, **sauf** s'ils appartiennent déjà à une équipe de tournoi (pas de transfert).
* En effet de bord, la réponse est aussi publiée sur le bus en `plugin.teams.snapshot`, ce qui
  met à jour le Live automatiquement.

```json
{
  "success": true,
  "timestamp": "2026-08-02T15:30:00.000Z",
  "data": [
    { "slotKey": "red", "name": "Requins Rouges", "members": ["<uuid>", "..."] }
  ],
  "error": null
}
```

Côté plugin, `TeamManager.syncTeamsFromSite()` est appelé au démarrage (bloquant, avant l'arrivée
des joueurs), au `/le3core reload`, par `/le3core sync` et `/team sync now`, par l'API `LE3Core`, et à
la réception d'un `plugin.teams.snapshot` externe. Si le site ne répond pas (ou si la synchronisation
est en pause, `/team sync pause`), le Core garde la composition déjà en mémoire, et à froid la
recompose depuis le dernier instantané enregistré dans `team_roster_snapshot`.

### `POST /api/plugin/events`

Relais HTTP vers le bus, pour un producteur qui n'a **pas** d'accès direct à Redis.

Aucun plugin ne l'utilise : le Core publie directement sur Redis. L'endpoint reste la seule voie
pour un producteur sans accès Redis.

Deux formes de corps sont acceptées :

1. **Enveloppe complète** validée par `isEcosystemEventEnvelope()` → republiée telle quelle.
2. **Forme courte** `{ type, aggregateType, aggregateId, payload, instanceId }` → complétée par
   `createEcosystemEvent()` avec `source.service: 'minecraft-plugin'`.

Réponse `202 Accepted` :

```json
{
  "success": true,
  "data": { "accepted": true, "channel": "le3:eventbus", "eventId": "...", "type": "..." }
}
```

Seuls les types du contrat passent : un `type` absent de `EventTypes` (ensemble
`KNOWN_EVENT_TYPES` de `plugin-event-controller.ts`) est refusé, qu'il arrive dans une enveloppe
complète ou dans la forme courte. Le secret du plugin ne permet donc pas de publier un message
arbitraire sur le bus partagé.

Codes d'erreur : `401` (secret invalide ou absent), `422` (forme courte sans `type` chaîne, ou
type inconnu du contrat), `503` (bus indisponible).

---

## 4. Format de réponse des API

Toutes les API des trois applications renvoient la même enveloppe, y compris le gestionnaire
d'erreurs global (`app.use((err, req, res, next) => ...)`) quand le chemin commence par `/api/`.

```json
{
  "success": true,
  "timestamp": "2026-08-02T15:30:00.000Z",
  "data": { },
  "error": null
}
```

En erreur, `success` est `false`, `data` est `null` et `error` vaut
`{ "message": "...", "code": <statut HTTP> }`.

| Statut | Signification |
| :--- | :--- |
| `200` / `201` | Succès |
| `202` | Événement accepté et publié sur le bus |
| `207` | Calendrier du panel enregistré mais non publié dans Redis |
| `401` | Session absente/expirée, ou secret plugin invalide |
| `403` | Authentifié mais permission insuffisante (`requirePermission`) |
| `404` | Ressource introuvable |
| `422` | Corps invalide |
| `429` | Trop de tentatives (limitation de débit des identifiants sur Main) |
| `503` | Bus d'événements indisponible, ou site en maintenance |

Hors `/api/`, une erreur renvoie la page d'accueil (`index.html` sur Core et Live,
`login.html` sur le Panel) avec le code HTTP correspondant.

---

## 5. Flux temps réel du Panel (SSE)

Le panel n'utilise **pas** de WebSocket pour son dashboard : il expose un flux
**Server-Sent Events** sur `GET /api/dashboard/stream`, protégé par
`requirePermission('VIEW_DASHBOARD', 'VIEW_LOGS')`.

Architecture volontairement économe : **une seule** souscription Redis par processus
(`telemetry-consumer.ts`) alimente un `RealtimeHub` in-process (un `EventEmitter`) qui diffuse à
tous les onglets connectés. Ouvrir dix onglets ne crée pas dix souscriptions Redis.

```text
Redis le3:eventbus ──► telemetry-consumer ──► realtimeHub ──┬──► onglet staff #1 (SSE)
                              │                             ├──► onglet staff #2 (SSE)
                              ├──► MongoDB (servermetrics)  └──► onglet staff #3 (SSE)
                              ├──► MongoDB (serverlogs)
                              └──► MongoDB (teamcaches, sur team.roster.updated)
```

Le service Pterodactyl (`pterodactyl-service.ts`) alimente le **même** hub et les mêmes
collections quand il est configuré, de sorte que la provenance des métriques est transparente
pour le frontend.

---

## 6. Drapeaux Redis partagés (maintenance)

Le mode maintenance est piloté par site depuis le CMS du panel, ou par `/site maintenance` du bot
d'administration, et transite **uniquement** par Redis. Aucun appel HTTP entre le panel et les
sites publics. Le bot écrit la clé, la relit, puis `siteconfigs` du panel, source de vérité.

| Clé Redis | Lue par |
| :--- | :--- |
| `le3:maintenance:main` | `LE3-Web-Main` (`createMaintenanceGuard`) |
| `le3:maintenance:live` | `LE3-Web-Live` (`createMaintenanceGuard`) |

Au démarrage, le panel appelle `primeMaintenanceKeys()` qui recopie l'état persisté en MongoDB
vers Redis, puis journalise l'état résultant. C'est ce log qui confirme, au boot, que le panel et
les sites publics parlent bien au même Redis :

```text
[LE3-PANEL] Maintenance synchronised -> 3levent: OFF, 3levent-live: OFF
```

---

## 7. Cache Redis partagé (`le3:core:team:*`)

Écrit en *write-through* par le plugin, lisible par n'importe quel service sans ouvrir la base
MySQL du plugin.

| Clé | Type | Contenu | TTL |
| :--- | :--- | :--- | :--- |
| `le3:core:team:<slot>:progress` | Hash | `achievement_key` → progression | 300 s |
| `le3:core:team:<slot>:points` | String | Total de points de l'équipe | 300 s |

Le préfixe est configurable (`redis.cache.key_prefix`), le TTL aussi
(`redis.cache.ttl_seconds`, `0` désactive l'expiration). Le TTL n'est qu'un filet de sécurité
contre une clé périmée ayant survécu à un crash : la source de vérité reste MySQL, et une clé
absente est un simple *cache miss*.

Le cache est invalidé équipe par équipe à chaque re-synchronisation du roster
(`RedisCache.invalidateTeam()`), pour qu'un instantané périmé ne survive jamais au renommage ou au
vidage d'une équipe.

---

## 8. Ajouter un nouvel événement

1. Choisir un `type` suivant `<domaine>.<entité>.<action>`. **Pas de suffixe `.v<n>`** : la
   version vit dans le champ `version` de l'enveloppe.
2. Le déclarer dans `EventTypes`, dans les **quatre** copies TypeScript du contrat, et dans
   `EcosystemEvent.Types` côté plugin. Incrémenter `CONTRACT_REVISION` dans la même PR.
3. Mettre à jour `ecosystem-event.test.ts` dans les quatre dépôts TypeScript et
   `EcosystemEventTest` côté plugin : les tests figent la liste des types.
4. Publier via `createEcosystemEvent()` ou `EcosystemEvent.envelope()`, jamais un objet construit
   à la main.
5. Ajouter un `case` dans le consommateur concerné. Ne rien changer chez les autres : ils
   ignoreront le type inconnu.
6. Documenter le type et son payload dans le catalogue de cette page.

---

### Prochaines étapes

* **[Schéma des données](./database-schema)**
* **[Authentification et sessions](./authentication)**
* **[Vue d'ensemble](./overview)**
