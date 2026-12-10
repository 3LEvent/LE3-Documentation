---
sidebar_position: 2
---

# Schéma des Données

L'écosystème **3LEvent** compte **six espaces de stockage** : quatre bases MongoDB (celle du
site, partagée par Main et Live ; celle du panel ; celle du bot joueurs ; celle du bot
d'administration), une base MySQL commune aux quatre plugins Minecraft, et Redis.

---

## 1. Cartographie

| Stockage | Propriétaire | Contenu | Accès externe |
| :--- | :--- | :--- | :--- |
| **MongoDB site** | `LE3-Web-Main` | Comptes, forum, inscriptions, journal du bus ; le Live y ajoute son read-model temps réel et les pronostics | `LE3-Web-Live` (mêmes `users`, `teams`, `signups`), les deux bots en lecture, le bot joueurs en écriture ciblée (`verifications`, `signups`, `teams`) |
| **MongoDB Panel** | `LE3-Web-Panel` | Staff, rôles, logs, métriques, config, calendrier, audit | `LE3-Discord-Admin` : lecture de `staffusers` et `panelroles`, écriture de `siteconfigs` |
| **MongoDB bot** (`3levent-bot`) | `LE3-Discord-Bot` | Tickets, salons vocaux, réglages de guilde | aucun |
| **MongoDB admin** | `LE3-Discord-Admin` | Journal d'audit, état des alertes | aucun |
| **MySQL** | `LE3-Plugin-Core` (pool), tables créées par chaque plugin | Équipes, points, succès, phase, matchs, épreuves | Panel (éditeur audité, page mini-jeux en lecture) |
| **Redis** | partagé | Sessions, bus d'événements, drapeaux, cache d'équipes | tous |

:::warning[Deux bases sont partagées]
La base MySQL est ouverte par le pool du plugin Core, que les trois autres plugins empruntent par
l'API `LE3Core`, et par le panel (éditeur en liste blanche, lecture des matchs). La base MongoDB du site est ouverte par Main (propriétaire des
schémas), par Live, qui y déclare des copies de `User`, `Team` et `Signup` plus ses propres
collections, et par les deux bots, dont les modèles sont des copies conformes qui n'ajoutent jamais
un champ. Toute modification de schéma sur `users`, `teams` ou `signups` concerne donc quatre
dépôts.
:::

---

## 2. Conventions

### MongoDB / Mongoose

* Les noms de collections sont ceux que **Mongoose dérive automatiquement** du nom de modèle
  (minuscules + pluriel) : `User` → `users`, `PanelRole` → `panelroles`, `EventLog` → `eventlogs`.
  Aucun modèle des trois applications web ne force `collection:` ; les copies des bots le font,
  pour retomber sur les collections du site et du panel.
* Champs en `snake_case` pour les données métier et les clés étrangères (`team_id`, `mc_uuid`,
  `authentik_sub`). Quelques champs de présentation historiques restent en `camelCase`
  (`isPinned`, `isLocked`, `imageUrl`, `displayOrder`, `parentId`, `isCaptain`) : ne pas propager
  ce style sur les nouveaux champs.
* `timestamps: true` sur la quasi-totalité des schémas ; les journaux n'activent que `createdAt`.
* Les types TypeScript sont **dérivés** du schéma avec `InferSchemaType`, jamais écrits à la main.
* Les identifiants Minecraft sont des UUID en `String`. Le Live les **normalise** (minuscules,
  tirets retirés) avant écriture.
* Mongoose est en **9.x** sur les trois applications et les deux bots.

### MySQL (plugins)

* Tables du Core sans préfixe (`teams`, `team_achievements`, …) ; tables des autres plugins
  préfixées par leur domaine (`event_*`, `minigame_*`, `exploration_*`, `objective_progress`).
* Créées au démarrage de chaque plugin (`CREATE TABLE IF NOT EXISTS`) : par
  `DatabaseManager.initializeTables()` pour le Core, par les repositories des autres plugins. Il
  n'y a **pas** de système de migration.
* **MySQL est le seul backend supporté** : un plugin qui écrirait dans un fichier que ni le Panel
  ni les sites ne lisent paraîtrait en bonne santé tout en perdant chaque score. Identifiants
  manquants = refus de démarrer, avec un message explicite.
* Encodage `utf8mb4`.

---

## 3. MongoDB - base Core (`LE3-Web-Main`)

```mermaid
erDiagram
    users ||--o| signups : "s'inscrit"
    teams ||--o{ signups : "regroupe"
    users ||--o{ threads : "rédige"
    threads ||--o{ comments : "contient"
    categories ||--o{ threads : "classe"
    categories ||--o{ categories : "parentId"
    users ||--o| verifications : "OTP"

    users {
        ObjectId _id PK
        string username UK
        string password "optionnel (OAuth)"
        string microsoft_id UK
        string mc_uuid UK
        string mc_ign
        string discord_id UK
        string twitch_id UK
        string role "ADMIN|STAFF|MEMBER|CAPTAIN"
        bool isCaptain
        string assigned_team
    }

    teams {
        ObjectId _id PK
        string name
        ObjectId captain_user_id FK
        string invite_code UK
    }

    signups {
        ObjectId _id PK
        ObjectId user_id FK "unique"
        ObjectId team_id FK
        string role "CAPTAIN|MEMBER"
        string status "PENDING|APPROVED|REJECTED"
        string ign
        string uuid
        bool rules_accepted
    }
```

### `users`

Table pivot de l'identité : un compte agrège jusqu'à quatre identités externes.

| Champ | Type | Notes |
| :--- | :--- | :--- |
| `username` | String, unique | Pseudo du site |
| `password` | String | **Requis uniquement** si aucun fournisseur OAuth n'est lié (`bcryptjs` 3.x) |
| `microsoft_id` | String, unique sparse | Connexion Microsoft = preuve de possession du compte Minecraft |
| `mc_uuid` / `mc_ign` | String | UUID et pseudo Minecraft, alimentent `sync-teams` |
| `discord_id` / `discord_handle` | String | Liaison Discord |
| `twitch_id` / `twitch_username` | String | Liaison Twitch |
| `role` | Enum | `ADMIN`, `STAFF`, `MEMBER`, `CAPTAIN` (défaut `MEMBER`) |
| `isCaptain` | Boolean | Capitanat tournoi |
| `assigned_team` | Enum | Une des huit équipes prédéfinies, ou `null` |

Les huit équipes prédéfinies sont figées dans le modèle : *Requins Rouges, Bélier Bleus, Ours
Orange, Jaguards Jaunes, Vipères Vertes, Renards Roses, Vautours Violets, Caimans Cyan*.

### `signups`

Inscription à l'événement, **une par utilisateur** (`user_id` unique). Porte `ign` et `uuid`
dénormalisés pour que la synchronisation plugin n'ait pas à peupler `users`.

### `teams`

Équipe du site : `name`, `captain_user_id`, `invite_code` (unique). C'est le `name` qui est
traduit en `slotKey` du plugin par `TEAM_SLOT_MAP`.

### Forum : `categories`, `threads`, `comments`

* `categories` : `name`, `slug` (unique), `description`, `icon` (classe FontAwesome), `parentId`
  (auto-référence pour les sous-catégories), `isStaffOnly`, `displayOrder`.
* `threads` : `title`, `content`, `imageUrl`, `author` → `users`, `category` → `categories`,
  `isPinned`, `isLocked`.
* `comments` : `content`, `author` → `users`, `thread` → `threads`.

### `moderationlogs`

Journal de modération (modèle `ModerationLog`) : `admin_id`, `action`, `target_id`, `target_model`
(`User|Thread|Comment|Category|System|Team`), `details`, `reason`, `ip_address`.
`createdAt` seulement.

### `verifications`

OTP de liaison Discord : `user_id` (unique), `otp_hash`, `method` (`DM|SLASH`), `used_at`,
`created_at`, `expires_at` (index TTL : le document disparaît à expiration).

### `eventlogs`

Journal du bus d'événements (modèle `EventLog`). Un document par enveloppe : `event_id` (unique,
clé d'idempotence), `type`, `version`, `occurred_at`, `source`, `aggregate`, `correlation_id`,
`causation_id`, `payload` (Mixed), `status` (`RECEIVED|PROCESSED|FAILED`), `processed_at`,
`error_message`. Deux index composés : `{ type: 1, occurred_at: -1 }` et
`{ 'aggregate.type': 1, 'aggregate.id': 1, occurred_at: -1 }`. Un index TTL sur `createdAt`
purge les documents après `EVENT_LOG_RETENTION_DAYS` (30 jours). `server.metrics.heartbeat`
n'est pas journalisé.

---

## 4. MongoDB - base Live (`LE3-Web-Live`)

Le Live n'ouvre jamais MySQL. Il reconstruit localement un read-model à partir des événements du
bus (`live-event-consumer.ts`), dans la même base MongoDB que le site.

| Collection | Champs | Alimentée par |
| :--- | :--- | :--- |
| `liveteamstates` | `slot_key` (unique), `name`, `points` | `plugin.teams.snapshot`, `plugin.team.points.updated` |
| `liveplayerachievementstates` | `uuid` (normalisé), `achievement_count` | `plugin.achievement.granted` (`$inc`) |
| `livesettingstates` | `key`, `value` | `plugin.settings.updated` (ex. `hide_scores`) |
| `liveeventstates` | `key` (`current`), `phase`, `edition`, `actor`, `revision` | `event.phase.changed` (un `revision` inférieur est ignoré) |
| `livematchresults` | `match_id` (unique), `game_id`, `edition`, `ranking`, `awards` | `minigame.match.completed` |
| `livebossdefeats` | `boss_id`, `teams`, `damage`, `day` (un fil, sans clé unique) | `event.boss.defeated` |
| `predictions` | `user_id` (unique), `team_id` | Votes des spectateurs |

Le Live embarque aussi des copies des schémas `User`, `Team` et `Signup` du Core, lues pour
résoudre l'identité d'une session partagée, construire le classement (équipes et inscriptions
approuvées) et trouver les comptes Twitch liés.

---

## 5. MongoDB - base Panel (`LE3-Web-Panel`)

| Collection | Rôle | Particularité |
| :--- | :--- | :--- |
| `staffusers` | Comptes staff | Identité **possédée par Authentik** : `authentik_sub` (unique), `username`, `display_name`, `email`, `authentik_groups`, `status`, `role_slug`, `permissions` (cache), liaison Discord facultative. Aucun mot de passe. |
| `panelroles` | Rôles panel | `slug` (unique), `name`, `color`, `priority`, `access_groups`, `permissions` (dérivées et cachées), `is_system` |
| `serverlogs` | Logs serveur | **Capped** 25 Mo / 50 000 documents ; `level`, `message`, `source`, `instance`, `meta` |
| `servermetrics` | Métriques | **Capped** 15 Mo / 100 000 documents ; `tps`, `mspt`, `cpu_load`, `ram_used_mb`, `ram_max_mb`, `players_online`, `source`, `instance` |
| `siteconfigs` | Config du site | Singleton `key: 'global'` : `maintenance_main`, `maintenance_live` (+ messages), `registrations_open`, `updated_by`. Les champs `hide_scores`, `event_name`, `event_tagline`, `maintenance_mode` et `maintenance_message`, jamais lus, ont été retirés du schéma le 2026-09-15 ; `hide_scores` vit dans `core_settings` du plugin |
| `calendarevents` | Calendrier des épreuves | `slug` (unique), `name`, `description`, `modalities`, `game_slug` (mini-jeu du créneau, facultatif), `image_url`, `starts_at`, `ends_at`, `is_published` ; les épreuves publiées sont recopiées dans la clé Redis `le3:calendar:live` |
| `dbeditoraudits` | Audit de l'éditeur MySQL | `action` (`INSERT|UPDATE|DELETE`), `table_name`, `record_pk`, `before`, `after`, auteur |
| `teamcaches` | Cache équipes | `slot_key` (unique), `name`, `points`, `member_count`, `lp_group` |
| `resourcelinks` | Hub de ressources | `title`, `url`, `icon`, `category`, `kind` (`RESOURCE|TOOL`), `required_roles`, `display_order` |

Les collections *capped* garantissent une empreinte disque bornée : les plus anciens documents
sont écrasés automatiquement, sans tâche de purge.

Les collections `teamachievementprogresses` et `webhooks`, supprimées le 2026-08-02, peuvent
subsister dans une base ancienne : plus aucun code ne les lit.

Le modèle d'autorisation (`PANEL_PERMISSIONS`, `ACCESS_GROUP_CATALOGUE`) est détaillé dans
[Authentification et sessions](./authentication).

---

## 6. MySQL - base des plugins

Ouverte par `DatabaseManager` du Core (HikariCP 7.1.0, pool `LE3Core-Pool`, 10 connexions,
timeout 5 s, pilote `mysql-connector-j` 26.10.0). Les autres plugins empruntent ce pool par
`LE3Core.storage()`. Aucune écriture sur le thread principal.

### Tables du Core

```sql
CREATE TABLE IF NOT EXISTS teams (
    id     VARCHAR(255) PRIMARY KEY,   -- slotKey : red, blue, orange…
    name   VARCHAR(255) NOT NULL,
    points INT DEFAULT 0
);

CREATE TABLE IF NOT EXISTS team_achievements (
    team_id         VARCHAR(255) NOT NULL,
    achievement_key VARCHAR(255) NOT NULL,
    progress        INT DEFAULT 0,
    completed       BOOLEAN DEFAULT FALSE,
    PRIMARY KEY (team_id, achievement_key)
);

CREATE TABLE IF NOT EXISTS player_achievements (
    team_id         VARCHAR(255) NOT NULL,
    player_id       VARCHAR(255) NOT NULL,   -- UUID Minecraft
    achievement_key VARCHAR(255) NOT NULL,
    PRIMARY KEY (team_id, player_id, achievement_key)
);

CREATE TABLE IF NOT EXISTS core_settings (
    setting_key   VARCHAR(255) PRIMARY KEY,  -- ex. hide_scores
    setting_value VARCHAR(255)
);

CREATE TABLE IF NOT EXISTS point_awards (      -- depuis le 2026-09-15
    award_id        VARCHAR(100) NOT NULL,     -- minigame:<matchId>, correction:<uuid>
    team_id         VARCHAR(255) NOT NULL,
    points          INT          NOT NULL,     -- signé : une correction peut retirer
    reason          VARCHAR(255) NOT NULL,
    source_instance VARCHAR(64)  NOT NULL,     -- general.instance_id du serveur émetteur
    actor           VARCHAR(64)  NULL,
    created_at      TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (award_id, team_id)
);
```

```sql
CREATE TABLE IF NOT EXISTS team_roster_snapshot (  -- depuis le 2026-09-15
    id              TINYINT      NOT NULL PRIMARY KEY,  -- toujours 1
    payload         TEXT         NOT NULL,              -- tableau `data` du site, tel quel
    synced_at       TIMESTAMP    NOT NULL,
    source_instance VARCHAR(64)  NOT NULL
);
```

```sql
CREATE TABLE IF NOT EXISTS team_overrides (          -- depuis le 2026-09-15
    id          INT          NOT NULL AUTO_INCREMENT PRIMARY KEY,
    player_uuid CHAR(36)     NOT NULL,
    player_name VARCHAR(16)  NOT NULL,
    team_id     VARCHAR(255) NULL,                   -- NULL = retiré de toute équipe
    until_kind  VARCHAR(16)  NOT NULL,               -- RELEASED ou MATCH
    reason      VARCHAR(255) NOT NULL,
    actor       VARCHAR(64)  NOT NULL,
    created_at  TIMESTAMP    NOT NULL,
    released_at TIMESTAMP    NULL,                   -- renseigné à la levée, la ligne reste
    released_by VARCHAR(64)  NULL,                   -- acteur, 'site' quand le site a rattrapé
    INDEX idx_team_overrides_active (player_uuid, released_at)
);
```

`team_overrides` porte les affectations manuelles (`/team assign`) et leur journal : au plus une
ligne active par joueur, les lignes levées restent. `core_settings.team_sync_paused` fige la
synchronisation avec le site pour les deux serveurs.

`team_roster_snapshot` garde la dernière réponse du site : un serveur qui démarre pendant une panne
du site charge ce roster au lieu de démarrer sans équipe, en le disant.

`point_awards` est le journal des crédits de points qui ne viennent pas d'un succès : résultat
d'un mini-jeu, correction du staff. L'insertion, la mise à jour de `teams.points` et la relecture
du total forment **une seule transaction** : un rejeu sous la même clé ne change rien, et c'est ce
qui protège d'un double crédit après un crash.

`completed` est calculé à l'écriture : `progress >= threshold`, le seuil venant de
`achievements.yml` et non de la base. Modifier un seuil dans le YAML ne recalcule donc **pas**
rétroactivement les lignes déjà écrites.

Les quatre premières tables sont exactement celles reproduites avec des données par
`scripts/mysql-init.sql` du panel pour le développement local, et celles autorisées par la liste
blanche `EDITABLE_TABLES` de l'éditeur. Le même script crée `point_awards` vide, pour la page
mini-jeux. `point_awards`, `team_roster_snapshot` et `team_overrides` ne figurent pas dans la liste
blanche, volontairement :
un journal et une sauvegarde ne s'éditent pas, et une affectation se fait par commande. Les tables
des autres plugins n'y figurent pas non plus.

### Tables de `LE3-Plugin-Event`

| Table | Clé | Contenu |
| :--- | :--- | :--- |
| `event_state` | `id` (toujours 1) | `phase`, `edition`, `game_id` et `match_id` du mini-jeu en cours, `revision` (compare-and-set, publiée dans `event.phase.changed`), `updated_by`, `updated_at` |
| `event_servers` | `instance_id` | Annuaire des serveurs : `role`, `public_host`, `public_port`, `editions_present`, `last_seen` (vivacité) |
| `event_access` | `player_uuid` | Liste d'accès : `player_name`, `mode` (autorisé ou refusé), `reason`, `actor`, `created_at` |
| `event_access_mode` | `instance_id` | État de la porte par serveur (`mode`, dont l'état réservé au staff), conservé au redémarrage |

### Tables de `LE3-Plugin-Minigames`

| Table | Clé | Contenu |
| :--- | :--- | :--- |
| `minigame_matches` | `match_id` | `game_id`, `edition`, `status`, `award_table` (barème figé au lancement), `seed`, `state_json`, `started_at`, `ended_at`, `credited_at` |
| `minigame_round_results` | `(match_id, round_no, team_id)` | `headcount`, `raw_measure`, `normalized`, `round_points` |
| `minigame_absences` | `(match_id, player_uuid)` | Absences déclarées : `team_id`, `declared_at` |

Le crédit au classement général passe par `point_awards` du Core, sous la clé
`minigame:<matchId>`.

### Tables de `LE3-Plugin-Exploration`

| Table | Clé | Contenu |
| :--- | :--- | :--- |
| `exploration_flags` | `(edition, team_id, flag)` | Drapeaux levés par équipe, `raised_at` |
| `objective_progress` | `(edition, objective_id, team_id)` | État d'une épreuve par équipe : `state`, `steps`, `updated_at` |

---

## 7. Redis

| Clé / motif | Type | Usage | TTL |
| :--- | :--- | :--- | :--- |
| `le3:sess:<sid>` | Hash (connect-redis) | Session partagée Main ↔ Live, cookie `3levent.sid` | 7 jours (glissant) |
| `le3panel:sess:<sid>` | Hash (connect-redis) | Session du panel, cookie `le3panel.sid` | 8 heures |
| `le3:eventbus` | Canal Pub/Sub | Bus d'événements | - |
| `le3:maintenance:main` | String | Maintenance de `3levent.fr` | - |
| `le3:maintenance:live` | String | Maintenance de `live.3levent.fr` | - |
| `le3:calendar:live` | String (JSON `{ events: [...] }`) | Calendrier publié par le panel, lu par le Live et le bot d'administration | - |
| `le3:admin:deploy` | Canal Pub/Sub | Progression des déploiements de `deploy.sh`, suivie par le bot d'administration | - |
| `le3:ratelimit:<nom>:<sujet>` | String (compteur) | Limiteur de débit de Main (connexion, inscription, OTP) | fenêtre du limiteur |
| `le3:core:team:<slot>:progress` | Hash | Progression des succès d'une équipe, écrite par le plugin | 300 s |
| `le3:core:team:<slot>:points` | String | Total de points d'une équipe, écrit par le plugin | 300 s |
| `leaderboard_live_data` | String | Cache de la réponse de `GET /api/live/leaderboard` (clé sans préfixe) | 5 s |

Les deux familles `le3:core:team:*` sont écrites en *write-through* par le plugin Minecraft
(préfixe configurable via `redis.cache.key_prefix`). Elles évitent un aller-retour MySQL à chaque
connexion de joueur et donnent au reste de l'écosystème une lecture de l'état des équipes sans
accès à la base du plugin. Leur TTL n'est qu'un filet de sécurité : la source de vérité reste
MySQL, et une clé absente est un simple *cache miss*.

---

## 8. Intégrité et exploitation

1. **Idempotence plutôt que transactions** côté MongoDB : les consommateurs du bus utilisent des
   `upsert` idempotents, sans transaction multi-documents. Côté MySQL, le crédit de points
   (`point_awards`) est une transaction.
2. **Pas de migrations** : les schémas Mongoose s'appliquent à l'écriture, les tables MySQL sont
   créées si absentes. Un changement de schéma incompatible se gère à la main.
3. **Index obsolètes** : Mongoose crée les index manquants au démarrage mais ne supprime jamais
   les anciens : un index `username_1` unique résiduel sur `staffusers` provoque une erreur
   `E11000`. Vérifiez `db.<collection>.getIndexes()`
   après toute suppression de champ unique.

---

### Prochaines étapes

* **[Protocoles de communication](./communication-protocol)**
* **[Authentification et sessions](./authentication)**
* **[Staff Panel](../projects/staff-panel)**
