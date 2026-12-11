---
sidebar_position: 1
---

# Vue d'ensemble de l'écosystème

L'écosystème **3LEvent** fait tourner un événement Minecraft compétitif : quatre plugins Paper
sur les serveurs de jeu, un site public, un front temps réel, un panel staff et deux bots Discord.

---

## 1. Principe directeur : services découplés, bus partagé

Aucun service web n'importe le code d'un autre. La coordination passe par **un canal Redis
Pub/Sub unique** (`le3:eventbus`) sur lequel transitent des enveloppes JSON au format
standardisé. Les types qu'un consommateur ne connaît pas sont ignorés sans erreur : un nouveau
consommateur ne demande aucune modification des services existants.

Les plugins font exception sur le code : `LE3-Plugin-Event`, `LE3-Plugin-Minigames` et
`LE3-Plugin-Exploration` dépendent de l'API de `LE3-Plugin-Core` (service Bukkit `LE3Core` :
équipes, points, succès, stockage MySQL, bus) et de la bibliothèque `le3-kit`. Ils n'ouvrent ni
leur propre pool MySQL ni leur propre connexion Redis : tout passe par le Core.

Les bases sont lues directement à quatre endroits, tous documentés : le panel lit et écrit la
base MySQL des plugins ; `LE3-Discord-Bot` lit la base MongoDB du site ; `LE3-Discord-Admin` lit
celles du site et du panel, et écrit la configuration du site dans celle du panel. Le détail est
dans [Schéma des données](./database-schema).

```mermaid
flowchart TD
    subgraph MC["Serveurs Minecraft (Paper 26.3, Java 25)"]
        PCORE["LE3-Plugin-Core"]
        PEVT["LE3-Plugin-Event"]
        PMG["LE3-Plugin-Minigames"]
        PEXP["LE3-Plugin-Exploration"]
    end
    CORE["Core Web - LE3-Web-Main<br/>3levent.fr"]
    LIVE["Live Web - LE3-Web-Live<br/>live.3levent.fr"]
    PANEL["Staff Panel - LE3-Web-Panel<br/>panel.3levent.fr"]
    ADMIN["LE3-Discord-Admin"]
    BOT["LE3-Discord-Bot"]
    BUS[("Redis<br/>canal le3:eventbus")]
    CACHE[("Redis<br/>cache le3:core:team:*")]
    MYSQL[("MySQL<br/>base des plugins")]
    MDB1[("MongoDB<br/>Core")]
    MDB2[("MongoDB<br/>Live")]
    MDB3[("MongoDB<br/>Panel")]

    PEVT -->|API LE3Core| PCORE
    PMG -->|API LE3Core| PCORE
    PEXP -->|API LE3Core| PCORE
    PCORE -->|"GET /api/plugin/sync-teams<br/>(x-plugin-secret)"| CORE
    PCORE --> MYSQL
    PCORE -->|"write-through"| CACHE
    PCORE -->|publish| BUS
    CORE -->|publish| BUS
    LIVE -->|publish| BUS
    BUS -->|subscribe| CORE
    BUS -->|subscribe| LIVE
    BUS -->|subscribe| PANEL
    BUS -->|subscribe| ADMIN
    BUS -->|subscribe| PCORE
    CORE --- MDB1
    LIVE --- MDB2
    PANEL --- MDB3
    PANEL -->|"lecture/écriture auditée"| MYSQL
    BOT -.->|lecture| MDB1
    ADMIN -.->|lecture| MDB1
    ADMIN -.->|"lecture, config du site"| MDB3
```

:::note[Le plugin Core parle à Redis sans intermédiaire]
Le Core embarque **Jedis** (shadé sous `fr.le3event.core.libs.jedis`) : il publie sur
`le3:eventbus`, souscrit au même canal et alimente le cache partagé `le3:core:team:*`. Les trois
autres plugins publient par le même client, via `LE3Core.bus()`.

Le relais HTTP `POST /api/plugin/events` du site existe toujours, mais aucun plugin ne l'utilise.
Il reste la voie d'un producteur sans accès direct à Redis.
:::

:::caution[Redis est optionnel côté plugin, obligatoire côté web]
Avec `redis.enabled: false` dans le `config.yml` du Core, ou pendant une panne Redis, les plugins
continuent de tourner sur MySQL seul : seules la vue temps réel du Panel et celle du Live sont
perdues. Les trois applications web et le bot d'administration ouvrent Redis au démarrage et ne
démarrent pas sans lui.
:::

---

## 2. Rôle de chaque service

### Core Web - dépôt `LE3-Web-Main`

Le site public et le point d'entrée de l'écosystème.

* Forum (catégories, threads, commentaires, recherche, modération).
* Portail d'inscription à l'événement (liaison Microsoft/Minecraft + Discord, OTP, équipes).
* Profils joueurs et liaison de comptes Discord / Twitch.
* Back-office `/admin` réservé aux rôles `STAFF` et `ADMIN`.
* Dossier de presse `/presskit`, avec une archive construite à la demande (`/api/press`).
* **Passerelle du plugin** : `GET /api/plugin/sync-teams` est la source de vérité des équipes ;
  chaque synchronisation republie la composition sur le bus (`plugin.teams.snapshot`).
* **Journal d'événements** : persiste chaque enveloppe du bus, sauf `server.metrics.heartbeat`,
  dans la collection `eventlogs`.

### Live Web - dépôt `LE3-Web-Live`

Le front temps réel destiné aux spectateurs et au cast.

* Classement des équipes, phase de l'événement, derniers résultats de mini-jeux et boss vaincus,
  construits à partir d'un *read-model* local alimenté par le bus.
* Intégration Twitch (worker de synchronisation en tâche de fond, API Helix).
* Pronostics des spectateurs, avec notification par webhook Discord.
* Régie du cast `/cast` : catalogue d'overlays et collection de scènes OBS (`/api/cast/*`, en
  lecture seule).
* **Session partagée** avec le Core : même cookie `3levent.sid`, même préfixe Redis `le3:sess:`,
  domaine `.3levent.fr`. Un joueur connecté sur `3levent.fr` est connecté sur `live.3levent.fr`.

### Staff Panel - dépôt `LE3-Web-Panel`

L'outil interne du staff, derrière SSO Authentik.

* Monitoring serveur : métriques TPS/MSPT/CPU/RAM et console de logs en direct (SSE).
* Répertoire des succès en **lecture seule**, lu depuis `achievements.yml`.
* Page mini-jeux : matchs, résultats par manche et journal des points (`point_awards`), lus dans
  MySQL.
* Éditeur MySQL maison remplaçant phpMyAdmin, restreint à une liste blanche de tables et audité.
* IAM : rôles panel, hiérarchie des rôles, annuaire du staff.
* CMS : configuration du site, mode maintenance par site, édition de `achievements.yml`, liens de
  ressources, réglage des intégrations (`.env` éditables).
* Calendrier des épreuves, publié pour le Live.

Le panel est un **consommateur pur** du bus : il ne publie aucun événement. Ses canaux
d'écriture vers les autres services sont des clés Redis : `le3:maintenance:*` (maintenance par
site) et `le3:calendar:live` (calendrier des épreuves, lu par le Live et le bot d'administration).

### Plugins Minecraft

Six plugins Paper `26.4` en Java 25 (les serveurs de jeu restent en 26.3 jusqu'à leur bascule). Les équipes y sont en **lecture seule** : la composition
vient du site, jamais l'inverse.

| Plugin | Rôle | Page |
| :--- | :--- | :--- |
| `LE3-Plugin-Core` | Équipes, succès par équipe et par joueur, points, menus, chat d'équipe, placeholders ; bus et cache Redis ; API `LE3Core` pour les autres plugins | [Plugins Minecraft](../projects/minecraft-plugins) |
| `LE3-Plugin-Event` | Phase de l'événement, édition active, annuaire des serveurs, transfert entre serveurs, liste d'accès ; bibliothèque `le3-kit` partagée | [Plugins Minecraft](../projects/minecraft-plugins) |
| `LE3-Plugin-Minigames` | Vote, matchs, manches, barème vers le classement général, un module par jeu | [Mini-jeux](../projects/minecraft-minigames) |
| `LE3-Plugin-Exploration` | Jeu du serveur principal : cérémonies, épreuves, boss MythicMobs | [Exploration](../projects/minecraft-exploration) |

Le contenu d'une édition (jeux, barème, épreuves, messages) vit dans `LE3-Editions`, pas dans les
plugins.

### Bots Discord

`LE3-Discord-Bot` sert les joueurs (vérification OTP, équipes, tickets, salons vocaux) et n'est
pas sur le bus. `LE3-Discord-Admin` sert le staff : il écoute le bus pour ses alertes et pilote la
maintenance, les invitations et les déploiements. Voir [Discord Bot](../projects/discord-bot) et
[Discord Admin](../projects/discord-admin).

---

## 3. Les canaux de communication

| Canal | Usage | Détail |
| :--- | :--- | :--- |
| **Redis Pub/Sub** | Toute coordination inter-services | [Protocoles de communication](./communication-protocol) |
| **HTTP + secret partagé** | Plugin Core → site uniquement | En-tête `x-plugin-secret`, comparaison à temps constant |
| **API Bukkit `LE3Core`** | Plugins de l'événement → plugin Core, dans le même serveur | [Plugins Minecraft](../projects/minecraft-plugins) |
| **Clés Redis partagées** | État global lu à chaud | `le3:maintenance:main`, `le3:maintenance:live`, `le3:calendar:live` |
| **Cache Redis partagé** | État d'équipe lisible sans ouvrir MySQL | `le3:core:team:<slot>:progress`, `:points` |

Le panel et le bot d'administration écrivent les drapeaux de maintenance dans Redis ; le Core et
le Live les lisent à chaque requête via `createMaintenanceGuard`. Il n'y a aucun appel HTTP entre
le panel et les sites publics.

---

## 4. Répartition des données

Chaque service web possède sa propre base MongoDB, comme chaque bot.

* **MongoDB Core** : utilisateurs, forum, inscriptions, équipes du site, journal du bus.
* **MongoDB Live** : *read-model* local (points d'équipe, compteurs de succès, réglages, phase,
  résultats) + pronostics.
* **MongoDB Panel** : staff, rôles, logs serveur (capped), métriques (capped), config du site,
  calendrier, audit BDD.
* **MongoDB des bots** : tickets, salons vocaux et réglages pour le bot joueurs ; état
  d'exploitation pour le bot staff.
* **MySQL** : propriété des **plugins**, qui créent leurs tables au démarrage par le pool du Core.
  Le panel y accède en lecture/écriture auditée ; aucun autre service ne l'ouvre.
* **Redis** : sessions, bus d'événements, drapeaux de maintenance, calendrier, cache d'équipes,
  limitation de débit du site.

Détail des collections et des tables : [Schéma des données](./database-schema).

---

## 5. Philosophie de développement

### Duplication assumée du contrat

Le fichier `backend/events/ecosystem-event.ts` est **volontairement dupliqué** dans les quatre
dépôts TypeScript sur le bus (Main, Live, Panel, Discord-Admin), et porté en Java par
`fr.le3event.core.redis.EcosystemEvent`. Chaque service reste une unité déployable autonome ; en
contrepartie, toute modification du contrat doit être répercutée dans les cinq copies dans la
même série de PR, avec `CONTRACT_REVISION` incrémenté. Un test de contrat dans chaque dépôt
(`ecosystem-event.test.ts`, `EcosystemEventTest`) rend l'écart visible en CI.

### Sécurité par défaut

* `helmet` avec CSP explicite, HSTS un an, `x-powered-by` désactivé sur les trois applications.
* Cookies `httpOnly`, `secure` en production, `sameSite: lax`.
* Le panel gate chaque page privée **côté serveur avant** `express.static`, pour qu'un HTML privé
  ne puisse jamais être servi à un visiteur non authentifié.
* Chaque route d'API du panel re-vérifie la permission via `requirePermission`, indépendamment de
  ce que masque la navigation côté client.

### Arrêt propre

Les trois applications web interceptent `SIGINT` / `SIGTERM` et ferment le serveur HTTP, le bus
et le client Redis de session (plus le pool MySQL sur le panel) avant de sortir. Côté plugin
Core, `onDisable` désenregistre ses services, sauvegarde le jour courant dans `data.yml`, arrête
la télémétrie, le souscripteur Redis puis ferme les pools Redis et HikariCP.

---

### Prochaines étapes

* **[Protocoles de communication](./communication-protocol)**
* **[Schéma des données](./database-schema)**
* **[Authentification et sessions](./authentication)**
