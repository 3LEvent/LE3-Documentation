---
sidebar_position: 5
---

# Plugins Minecraft - `LE3-Plugin-Core` et `LE3-Plugin-Event`

Quatre plugins Paper tournent pendant l'événement, sur deux serveurs (`main`, le serveur
principal, et `minigames`) qui partagent la même base MySQL :

| Plugin | Serveurs | Rôle | Page |
| :--- | :--- | :--- | :--- |
| `LE3CorePlugin` | les deux | Données : équipes, succès, points, bus et cache Redis, API `LE3Core` | §1 à §16 ci-dessous |
| `LE3EventPlugin` | les deux | Phase, édition, annuaire des serveurs, transfert, accès, bibliothèque `le3-kit` | [§17](#17-le3-plugin-event) |
| `LE3MinigamesPlugin` | `minigames` | Vote, matchs, manches, barème | [Mini-jeux](./minecraft-minigames) |
| `LE3ExplorationPlugin` | `main` | Cérémonies, épreuves, boss | [Exploration](./minecraft-exploration) |

Le contenu d'une édition (barème, jeux, épreuves, messages, thème) vit dans le dépôt
`LE3-Editions`, déposé sur chaque serveur sous `plugins/LE3-Editions/<édition>/`.

Le Core est le plugin de données : il gère les équipes (en lecture seule), le système de succès
par équipe et par joueur, les points, les menus in-game, le chat d'équipe, et la synchronisation
avec le site web. Il ne décide jamais d'une phase et ne déplace aucun joueur.

| | |
| :--- | :--- |
| **Dépôt** | `LE3-Plugin-Core` |
| **Artefact Maven** | `fr.le3event.core:le3-core-plugin` |
| **Nom du JAR** | `LE3CorePlugin-<version>.jar` |
| **Nom du plugin** | `LE3CorePlugin` |
| **Classe principale** | `fr.le3event.core.LE3CorePlugin` |
| **Java / API** | Java 25 · Paper `26.4.build.61-alpha` (`api-version: 26.4`) ; alpha tant que Paper n'a pas de build stable 26.4 |
| **Auteurs** | 3LEvent |

---

## 1. Stack et dépendances

| Dépendance | Portée | Rôle |
| :--- | :--- | :--- |
| `paper-api` `26.4.build.61-alpha` | `provided` | API serveur |
| `HikariCP` 7.1.0 | `compile` (shadée) | Pool de connexions SQL |
| `mysql-connector-j` 26.10.0 | `compile` (shadée) | Pilote MySQL |
| `jedis` 8.1.0 | `compile` (shadée) | Client Redis : cache partagé et bus d'événements, en RESP2 comme les applications web |
| `PlaceholderAPI` 2.12.3 | `provided` | Expansion `%le3_*%` |
| `LuckPerms` 5.5 | `provided` | Groupes, préfixes et permissions d'équipe (dépendance **obligatoire**, `depend`) |
| `VaultAPI` 1.7.1 | `provided` | Économie (récompenses `money`) |
| `Citizens` 2.0.35-SNAPSHOT | `provided` | PNJ de dépôt d'objets |
| `MythicMobs` 5.13.0 | `provided` | Reconnaissance des créatures MythicMobs dans `EntityKillListener` |
| JUnit 6, H2 | `test` | Tests unitaires, dont le test de contrat `EcosystemEventTest` |

Toutes les dépendances embarquées sont **relocalisées** par le `maven-shade-plugin` sous
`fr.le3event.core.libs.*` (`libs.hikari`, `libs.mysql`, `libs.jedis`, `libs.pool2`) afin d'éviter
tout conflit de classes avec les autres plugins du serveur. Les signatures
`META-INF/*.SF|DSA|RSA` sont exclues du JAR final.

Le `fmt-maven-plugin` 2.29 (phase `validate`) applique le **Google Java Style** automatiquement à
chaque build : le formatage n'est pas un sujet de revue de code.

LuckPerms est en `depend` : sans lui, le serveur refuse de charger le plugin. Vault, Citizens,
PlaceholderAPI et MythicMobs sont en `softdepend` : le plugin démarre sans eux, en journalisant un
avertissement pour chaque hook absent.

---

## 2. Organisation du code

```text
fr.le3event.core
├── LE3CorePlugin.java          # Cycle de vie, getters des managers, jour courant, épinglage
├── api/                        # LE3Core, Teams, Points, Achievements, Bus, Storage, EventSource (§16)
├── commands/                   # TeamCommandHandler, AchievementCommandHandler, LE3CoreCommandHandler
├── data/                       # Achievement, AchievementCatalog, Team, SiteTeam, TeamOverride, RosterComposer
├── events/                     # CustomAchievementCompleteEvent, CustomAchievementProgressEvent
├── lib/                        # ToastNotification, AdvancementFrame
├── listeners/
│   ├── MenuListener, PlayerListener, PlayerChatListener
│   └── advancements/           # 51 listeners, un par type de succès
├── managers/                   # DatabaseManager, TeamManager, AchievementManager, LuckPermsManager,
│                               # PointAwardRepository, RosterSnapshotRepository, TeamOverrideRepository
├── menus/                      # AchievementMenu, NPCMenu
├── redis/                      # EcosystemEvent, EcosystemEventBus, HandlerRegistry, MetricsPublisher,
│                               # RedisCache, RedisManager, RedisSettings
├── service/                    # CoreService, implémentation de l'API
└── utils/                      # EventListenerRegistrar, StyledLogger, ColorTranslator, PlaceholdersAPI,
                                # InstanceId, ProgressGate, Throttle
```

Ressources : `config.yml`, `achievements.yml`, `data.yml`, `plugin.yml`.

### Convention de paquetage pour un nouveau plugin

`fr.le3event.<nom>.{commands,listeners,managers,menus,data,utils}`, dépôt nommé
`LE3-Plugin-<Nom>` en CamelCase.

---

## 3. Séquence de démarrage (`onEnable`)

L'ordre compte : plusieurs étapes dépendent des précédentes.

1. `saveDefaultConfig()`, initialisation de `StyledLogger` et `ToastNotification`.
2. **Identité** : `general.instance_id` validé (minuscules, chiffres, tirets, 32 caractères au
   plus) ; vide ou invalide, le plugin se désactive.
3. **Stockage fichier** : crée `achievements.yml` (depuis les ressources) et `data.yml`
   (`current_day`, `hide_scores`) ; un échec désactive le plugin.
4. **Hooks** : Vault (économie), puis les trois prérequis, dans cet ordre : LuckPerms, API web
   (`api.sync_url` et `api.secret` renseignés), **base de données**.
5. **Redis** (optionnel) : pool, cache et bus ; adoption du masque des scores partagé
   (`core_settings`).
6. Lecture de `achievements.enabled`.
7. **Managers** : `LuckPermsManager`, `TeamManager`, `AchievementManager`, chargement des succès,
   puis **synchronisation des équipes depuis le site**.
8. Construction des menus, enregistrement des listeners, des commandes et des placeholders, des
   handlers du bus, puis démarrage du souscripteur Redis et de la télémétrie. Purge du cache du
   menu des succès.
9. **Enregistrement du service `LE3Core`**, en dernier : les autres plugins dépendent du Core et
   le cherchent après cette ligne.

:::danger[Un prérequis manquant arrête `onEnable` immédiatement]
Chaque `initialize*()` obligatoire renvoie `false`, désactive le plugin, et l'appelant **retourne
sur-le-champ**. Tout ce qui suit déréférence ces objets : continuer ne ferait que transformer une
erreur de configuration lisible en cascade de `NullPointerException`. Un échec du pool MySQL
journalise la chaîne des causes et la cible visée.
:::

:::note[Redis, à l'inverse, n'arrête rien]
Une section `redis` mal formée est signalée en `ERROR`, le cache et le bus sont désactivés, et le
serveur démarre quand même. Le plugin fonctionne sur MySQL seul.
:::

:::caution[La synchronisation initiale est bloquante]
`syncTeamsFromSite().join()` bloque le thread principal au démarrage, volontairement : les équipes
doivent être prêtes avant l'arrivée du premier joueur. Si le site est injoignable, le démarrage
est retardé jusqu'au timeout de 10 secondes de la requête HTTP, puis le roster de secours est
chargé (voir §4).
`/le3core reload`, lui, relance la synchronisation sans bloquer : elle tourne sur le thread
`LE3Core-TeamSync` du plugin, arrêté proprement à la désactivation.
:::

À l'arrêt (`onDisable`) : retrait du service `LE3Core`, sauvegarde du jour dans `data.yml`, arrêt
de la télémétrie et du souscripteur Redis, fermeture du pool Redis, arrêt de la synchronisation,
puis fermeture du pool HikariCP.

---

## 4. Équipes : le site est la source de vérité

Le plugin **ne crée pas** d'équipes et n'en modifie jamais la composition. `TeamManager.syncTeamsFromSite()`
effectue un `GET` sur `api.sync_url` (par défaut `https://3levent.fr/api/plugin/sync-teams`) avec
l'en-tête `x-plugin-secret`, via le `HttpClient` de Java, timeout 10 s.

Les huit `slotKey` d'équipe (`red`, `blue`, `orange`, `pink`, `green`, `purple`, `cyan`,
`yellow`) plus le slot `admin` sont déclarés dans `config.yml` sous `team_slots`, chacun avec :

* `display_color_name` - nom coloré affiché in-game ;
* `lp_group` - groupe LuckPerms correspondant (`team1` … `team8`, `staff`) ;
* `prefix` - préfixe LuckPerms pondéré (ex. `prefix.100.%img_team1% `) ;
* `permissions` - permissions cosmétiques attribuées aux membres (chapeaux, sacs).

:::warning[Le slot `admin` n'est pas optionnel]
`plugin-api-controller.ts` côté site injecte dans ce slot chaque compte `ADMIN`/`STAFF` ayant lié
un profil Minecraft. Sans ce slot dans `config.yml`, la synchronisation écarte tout le staff avec
un simple avertissement, sans erreur visible.
:::

À chaque synchronisation, `TeamManager` :

1. remplace intégralement le cache RAM des équipes et de l'appartenance joueur → équipe ;
2. écarte les slots absents de `config.yml`, avec un avertissement ;
3. reformate les UUID Mojang sans tirets en UUID Java canoniques ;
4. crée ou renomme la ligne `teams` correspondante en MySQL (`createTeamAsync`) ;
5. reconstruit le groupe LuckPerms de chaque équipe et déplace les joueurs qui ont changé de slot ;
6. supprime les groupes LuckPerms des slots devenus obsolètes ;
7. recharge les points depuis MySQL (les points sont **locaux**, jamais écrasés par le site) ;
8. invalide le cache Redis de chaque équipe et publie un `team.roster.updated` par équipe.

La synchronisation est rejouée sur `/le3core reload`, sur `/le3core sync` et `/team sync now`, par
l'API (`Teams.sync()`), et à la réception d'un événement `plugin.teams.snapshot` externe sur le bus
(voir §10).

### Affectations manuelles

Le site décide des équipes ; l'affectation manuelle est le pansement pour
les deux cas où il ne peut pas dire la vérité à temps : un joueur arrivé en cours de route sans
équipe, et une synchronisation qui se comporte mal. Permission `le3core.team.assign`, console
autorisée.

| Commande | Effet |
| :--- | :--- |
| `/team assign <team> <player> [--until match] [raison]` | Place le joueur dans l'équipe, quoi que dise le site. Refusé au-delà de six membres, pour le slot `admin` et pour une équipe inconnue. `--until match` : levée à la fin du mini-jeu en cours (branché par le plugin de mini-jeux) |
| `/team unassign <player> [raison]` | Retire le joueur de toute équipe |
| `/team release <player>` ou `--all` | Lève une affectation, ou toutes : le site redevient la référence |
| `/team sync pause` / `resume` / `now` | Fige la synchronisation avec le site (sur les deux serveurs), la reprend, ou la force |
| `/team reset-to-site` | Lève tout, reprend la synchronisation, synchronise : retour à l'état du site |
| `/team overrides` | Liste les affectations avec ce que dit le site pour chacune, signale les conflits et la pause |

Garanties : une affectation survit à toutes les synchronisations (le site est appliqué, puis les
affectations par-dessus) ; elle se lève d'elle-même quand le site finit par donner la même équipe ;
elle est journalisée (`team_overrides`, avec qui, pourquoi, et comment elle s'est terminée) ; les
deux serveurs la voient, immédiatement par le bus ou au plus tard à leur prochaine synchronisation ;
les points ne se fusionnent jamais. Le regroupement de deux équipes incomplètes se fait sur le
site, pas en jeu.

:::note[Roster de secours quand le site ne répond pas]
Chaque synchronisation réussie est enregistrée dans la table
`team_roster_snapshot`. Si le site est injoignable au démarrage, le plugin charge ce dernier roster
au lieu de démarrer sans équipe : erreur dans les logs, `/le3core status` affiche « FALLBACK », et
chaque membre du staff est prévenu à sa connexion. Les changements faits sur le site pendant la
panne n'arrivent qu'à la prochaine synchronisation réussie. Une re-synchronisation qui échoue alors
qu'un roster est déjà chargé garde ce roster.
:::

---

## 5. Système de succès

### Structure d'une entrée `achievements.yml`

```yaml
achievement_equip_diamond_helmet:
  name: "Diamond Helmet Equipped"
  description: "Equip a diamond helmet."
  material: "DIAMOND_HELMET"      # icône du menu
  type: "ARMOR_EQUIP"             # type de déclencheur
  arguments: ["DIAMOND_HELMET"]   # paramètres du déclencheur
  threshold: 1                    # seuil de complétion
  points: 5                       # points accordés à l'équipe
  world: "world"                  # monde où le succès est actif
  day: 1                          # jour d'événement
  hidden: false                   # optionnel ; true = étape de quête invisible
  rewards:                        # section optionnelle
    xp: 100
    money: 50.0                   # nécessite Vault
    items: ["GOLD_INGOT:5", "DIAMOND:1:SHARPNESS_1"]
    effects: ["SPEED:30:1"]       # EFFET:DURÉE_SEC:AMPLIFICATEUR
    commands: ["broadcast %player% has completed a challenge!"]
```

Un succès **caché** (`hidden: true`) progresse et se complète comme les
autres, mais n'apparaît ni dans les menus, ni dans les totaux (`%le3_total_*%`), ni dans les
compteurs par joueur ; il ne déclenche ni toast ni `plugin.achievement.granted`. C'est l'étape
d'une quête : « casser 200 bûches » réutilise `BLOCK_BREAK` sans polluer la liste, et la quête
récompense l'équipe avec un succès visible. `CustomAchievementCompleteEvent` est bien levé, c'est
ce que `LE3ExplorationPlugin` écoute pour ses épreuves.

Valeurs par défaut appliquées à la lecture : `material: BARRIER` (et avertissement si le matériau
est invalide ou de l'air), `type: MANUAL`, `threshold: 1`, `points: 0`, `world: world`, `day: 1`.

Une section `general_rewards` de `config.yml` est appliquée **en plus** des récompenses propres au
succès, à chaque complétion.

### Les 52 types de déclencheurs

Cinquante-deux types, dont `MANUAL` qui n'a pas de listener. Un listener dédié par type, dans
`listeners/advancements/` : cinquante sont enregistrés inconditionnellement par
`EventListenerRegistrar` ; le cinquante-et-unième (`NpcInteractionListener`) n'est enregistré que si
Citizens est présent. Aucun n'est enregistré quand `achievements.enabled` vaut `false`.

**Blocs et objets** : `BLOCK_BREAK`, `BLOCK_PLACE`, `BLOCK_MODIFY`, `CRAFT`, `SMELT`, `REPAIR`,
`ENCHANT`, `ITEM_DROP`, `ITEM_PICKUP`, `USE`, `BUCKET_FILL`, `HOE_LAND`, `FERTILIZE_PLANTS`,
`BOOK_SIGN`, `PLAY_MUSIC_DISC`, `FIREWORK_LAUNCH`.

**Combat et entités** : `ENTITY_KILL`, `PLAYER_KILL`, `ARROW_SHOOT`, `SNOWBALL_THROW`,
`EGG_THROW`, `WINDCHARGE_THROW`, `ICE_BALL_THROW` (26.4), `RAID_WIN`, `TAME`, `BREED`, `EXTRACT_FROM_ANIMAL`,
`VILLAGER_TRADE`.

**Consommation et effets** : `FOOD_CONSUME`, `BREW_POTION`, `USE_POTION`, `GAIN_EFFECT`,
`ARMOR_EQUIP`, `LEVEL_ACHIEVE`, `SLEEP`.

**Déplacement** : `WALK_DISTANCE`, `SNEAK_DISTANCE`, `JUMP_HEIGHT`, `ELYTRA_FLY`,
`ENDER_PEARL_TELEPORT`, `BOAT_DISTANCE`, `MINECART_DISTANCE`, `HORSE_DISTANCE`,
`CAMEL_DISTANCE`, `LLAMA_DISTANCE`, `PIG_DISTANCE`, `STRIDER_DISTANCE`, `GHAST_DISTANCE`.

**Autres** : `FISHING`, `VANILLA` (succès vanilla de Minecraft), `NPC_INTERACTION` (dépôt d'objets
auprès d'un PNJ).

Le type `MANUAL` n'a pas de listener : c'est la valeur par défaut, réservée aux succès attribués
uniquement par commande.

:::note[Deux types dépendent d'un plugin tiers]
`NPC_INTERACTION` n'est actif que si **Citizens** est installé : `NpcInteractionListener` n'est
alors pas enregistré, et l'avertissement `[Hook] Citizens not found` est journalisé au démarrage.
Les succès de ce type restent visibles dans le menu, mais rien ne peut les faire progresser.
:::

Plusieurs listeners acceptent des arguments symboliques en plus des matériaux : `*` (joker),
`FULL_DIAMOND` / `FULL_NETHERITE` / `FULL_IRON` / `FULL_GOLD` / `FULL_CHAINMAIL` / `FULL_COPPER`
et les pièces génériques `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS` pour `ARMOR_EQUIP`.
`USE` lit les portillons, portes, trappes et plaques de pression dans les *block tags* du
serveur : toute nouvelle essence (le peuplier de la 26.3) est couverte sans changer le code.

### Progression, complétion et révocation

`AchievementManager` centralise toute écriture dans `persistProgress()`, qui met à jour les trois
couches dans le même ordre : cache RAM → MySQL → cache Redis. Aucun autre chemin n'écrit la
progression, ce qui garantit que les trois couches ne peuvent pas diverger.

`applyProgressTransition()` gère les deux franchissements de seuil :

* **vers le haut** : le succès est accordé (points de l'équipe, récompenses à chaque membre en
  ligne, notification toast, `CustomAchievementCompleteEvent`) ;
* **vers le bas** (via `/achievement set` à une valeur inférieure) : les points sont **retirés** à
  l'équipe et le crédit joueur est effacé de `player_achievements`.

Un `CustomAchievementProgressEvent` est levé pour chaque membre en ligne à chaque progression
réelle. Les deux événements Bukkit portent le joueur, le succès, l'équipe, et pour la progression
les valeurs avant/après.

### Interrupteur et gel

Deux mécanismes distincts coupent la progression :

* **`achievements.enabled: false`** dans `config.yml`, pour le serveur mini-jeux : aucun listener de
  déclencheur, aucun menu, aucun PNJ ne sont enregistrés, `/achievement` répond que les succès ne
  sont pas disponibles. Les définitions restent chargées (la synchronisation du roster en a
  besoin) et `/achievement give|add|set` restent utilisables par le staff.
* **Le gel à l'exécution** (`AchievementManager.setProgressEnabled(false)`, `Achievements` de
  l'API), actionné par `LE3EventPlugin` selon la phase (actifs en `OPEN` et `VOTE`) : la progression déclenchée par le jeu est **ignorée**, pas
  mise en attente, avec une seule ligne de log par période de gel. `/achievement set` passe outre :
  une correction du staff n'est jamais accidentelle.

### Accès par jour

Un succès dont le `day` est supérieur au jour courant (`/le3core days`) est masqué et non
progressable, **sauf** pour un joueur portant `le3core.achievement.accessday.<jour>`. Le jour
courant est exposé aux autres plugins par `LE3Core.currentDay()` : les boss de l'exploration se
débloquent de la même façon.

### Ajouter un type de succès

1. Créer `listeners/advancements/<Nom>Listener.java`.
2. Ajouter une ligne dans `EventListenerRegistrar.ADVANCEMENT_LISTENERS` (ordre alphabétique).
3. Documenter le `type` et ses `arguments` dans l'en-tête de `achievements.yml`.
4. Ajouter le type à la liste de cette page.

---

## 6. Menus in-game

### Menu des succès (`/achievement`, `/achievement open`)

Inventaire de 54 emplacements, entièrement paramétré par `menu.slots.achievement_menu` et
`menu.materials.achievement_menu`.

| Interaction | Effet |
| :--- | :--- |
| Clic gauche sur un succès | Épingle le succès (`%le3_pinned_*%`) |
| Shift + clic gauche sur un succès | Affiche l'identifiant du succès (permission `le3core.achievement.copyid`) |
| Clic gauche sur un filtre | Valeur suivante |
| Clic droit sur un filtre | Active / désactive le filtre |
| Shift + clic gauche sur un filtre | Réinitialise tous les filtres |
| Flèches de navigation | Page précédente / suivante |

Trois filtres cumulables : **jour**, **monde**, **catégorie** (le type de déclencheur). Les
succès non terminés sont affichés en premier, chaque groupe trié par nom. Un indicateur de
progression globale occupe l'emplacement 49.

Les icônes sont mises en cache par succès, progression, locale du joueur et état du mode glitch,
si bien qu'un item n'est jamais servi périmé. Les états par joueur (filtres, page, cache de
traduction) sont libérés à la déconnexion.

### Menu PNJ (clic droit sur le PNJ Citizens `general.npc_id`)

Ne présente que les succès de type `NPC_INTERACTION` accessibles au jour courant.

| Interaction | Effet |
| :--- | :--- |
| Clic gauche / droit | Dépose **1** objet requis |
| Shift + clic | Dépose **tout** ce que le joueur possède, dans la limite du seuil restant |

Si les `arguments` valent `*`, l'objet déposé est celui tenu en main. Les objets sont retirés
exactement de l'inventaire, et seule l'icône du slot cliqué est reconstruite - pas tout le menu.

Anti-spam : 300 ms entre deux clics dans le menu PNJ, 500 ms sur le PNJ lui-même, 250 à 500 ms sur
les navigations et filtres du menu des succès.

---

## 7. Chat d'équipe

`PlayerChatListener` intercepte `AsyncChatEvent` en priorité `LOW`.

* Un joueur membre d'une équipe voit ses messages **redirigés vers son équipe uniquement**, avec
  le préfixe `general.team_chat_prefix` et son préfixe LuckPerms rendu via PlaceholderAPI.
* Préfixer le message par `!` force la diffusion **globale** : le `!` est retiré et l'événement
  poursuit son chemin normal.
* Un joueur sans équipe parle dans le chat global.
* La fonctionnalité entière se coupe avec `general.enable_team_chat: false`.

---

## 8. Placeholders (`%le3_*%`)

Expansion PlaceholderAPI d'identifiant `le3`, enregistrée uniquement si PlaceholderAPI est présent.

| Placeholder | Renvoie |
| :--- | :--- |
| `%le3_team_name%` · `_id%` · `_points%` · `_members%` · `_achievements%` | Données de l'équipe du joueur |
| `%le3_team_name_<slot>%` · `_points_<slot>%` · `_achievements_<slot>%` · `_teamid_<slot>%` | Données d'une équipe précise |
| `%le3_player_completed%` | Nombre de succès crédités au joueur |
| `%le3_player_completed_<pseudo>%` | Idem pour un autre joueur en ligne |
| `%le3_leaderboard_<n>%` | n-ième équipe du classement, formatée par `messages.leaderboard_entry` |
| `%le3_player_leaderboard_team_<n>%` | n-ième joueur de son équipe |
| `%le3_player_leaderboard_global_<n>%` | n-ième joueur toutes équipes confondues |
| `%le3_pinned_name%` · `_progress%` · `_goal%` · `_status%` | Succès épinglé par le joueur |
| `%le3_total_achievements%` · `%le3_total_points%` | Totaux possibles |
| `%le3_current_day%` | Jour d'événement courant |

:::info[Les compteurs sont lus en RAM, jamais en base]
PlaceholderAPI résout les placeholders **sur le thread principal**. Les compteurs de succès par
joueur sont donc maintenus en mémoire par `AchievementManager` et rafraîchis en une requête
groupée par équipe à chaque synchronisation du roster. Une résolution de placeholder ne déclenche
aucune requête MySQL.
:::

Quand le **mode glitch** est actif (`/le3core hidescores`), tous les scores et les noms des
classements sont préfixés de `&k` (texte brouillé). Le drapeau est persisté dans `data.yml`, dans
`core_settings` en MySQL, et diffusé sur le bus en `plugin.settings.updated`. **`core_settings`
fait foi** : au démarrage, la valeur partagée remplace la valeur locale, et un basculement sur un
serveur s'applique à l'autre par le bus. Le masque est un seul réglage pour tout l'événement.

---

## 9. Persistance

`DatabaseManager` (HikariCP, pool `LE3Core-Pool`, 10 connexions max, timeout 5 s) crée sept
tables au démarrage : `teams`, `team_achievements`, `player_achievements`, `core_settings`,
`point_awards` (journal des crédits de points hors succès : mini-jeux, corrections du staff,
garanti sans double crédit par une clé `(award_id, team_id)`), `team_roster_snapshot` (dernier
roster reçu du site) et `team_overrides` (affectations manuelles et leur journal). Les autres
plugins créent leurs propres tables par ce même pool.
Détail : [Schéma des données](../architecture/database-schema).

Si l'une des tables ne peut pas être créée, le plugin **se désactive** au démarrage : un plugin
sans tables aurait l'air de fonctionner et perdrait chaque score.

Deux règles absolues :

* **Toute écriture passe par `Bukkit.getScheduler().runTaskAsynchronously()`.** Aucune requête SQL
  ne s'exécute sur le thread principal. Si l'ordonnanceur refuse la tâche (plugin en cours de
  désactivation), l'écriture est rejouée en ligne plutôt que perdue silencieusement.
* Les méthodes de lecture synchrones (`getAllProgressForTeam()`,
  `getPlayerAchievementCountsForTeam()`) sont documentées comme devant être appelées depuis un
  thread annexe. Aucune n'est appelée depuis le thread principal.

**MySQL est le seul backend** : un plugin qui écrirait dans une base que ni le Panel ni les sites
ne lisent perdrait chaque score en ayant l'air de fonctionner. Identifiants absents = refus de
démarrer, avec un message explicite.

---

## 10. Redis : cache partagé et bus d'événements

Les deux usages sont **optionnels** : avec `redis.enabled: false`, ou
pendant une panne Redis, le plugin continue de tourner sur MySQL seul. Seule la vue temps réel du
Panel et du Live est perdue.

### Configuration

```yaml
redis:
  enabled: false
  uri: ""                # redis://:motdepasse@<hôte>:6379/0  (rediss:// pour TLS)

  # Utilisés seulement si `uri` est vide.
  host: "127.0.0.1"
  port: 6379
  username: ""
  password: ""
  database: 0
  ssl: false

  timeout_ms: 2000
  pool:
    max_size: 8
    min_idle: 1
  cache:
    key_prefix: "le3:core:"
    ttl_seconds: 300       # 0 = pas d'expiration
  pubsub:
    channel: "le3:eventbus"
  metrics:
    enabled: true
    interval_seconds: 30   # heartbeat server.metrics.heartbeat, 5 s minimum
```

`uri` l'emporte quand elle est renseignée, ce qui permet de coller **exactement** la même valeur
que le `REDIS_URL` des trois applications web. Le schéma `rediss://` force TLS. La forme
`redis://:motdepasse@hote` (sans nom d'utilisateur) est reconnue comme le `requirepass` habituel.

:::danger[Cette valeur doit être identique sur les cinq services]
Une divergence entre le `redis.uri` du plugin et le `REDIS_URL` des applications web ne produit
**aucune erreur au démarrage**. Elle se manifeste par un panel vide en temps réel et un classement
Live figé, des heures plus tard.
:::

:::warning[La section `redis` n'est pas relue par `/le3core reload`]
Rebâtir le pool et le thread d'écoute sous trafic est une reconnexion, pas un rechargement. Un
changement dans cette section demande un **redémarrage du serveur**. Tout le reste de `config.yml`
est bien rechargé à chaud.
:::

### Cache (`RedisCache`)

Write-through, en trois couches : RAM (chemin de lecture chaud) → MySQL (source de vérité) → Redis
(couche tiède partagée). À la connexion d'un joueur, la progression de son équipe est lue depuis
Redis ; en cas de *cache miss*, elle est chargée depuis MySQL puis réécrite dans Redis.

| Clé | Type | Contenu |
| :--- | :--- | :--- |
| `<prefix>team:<slot>:progress` | Hash | `achievement_key` → progression |
| `<prefix>team:<slot>:points` | String | Total de points |

Le cache est vidé équipe par équipe à chaque re-synchronisation du roster, pour qu'un instantané
périmé ne survive jamais à un renommage ou à un vidage d'équipe.

:::danger[Toute méthode de `RedisCache` est réseau]
Elles s'appellent **hors du thread principal**, sans exception, exactement comme une requête SQL.
Une panne Redis dégrade en *cache miss*, jamais en exception : un `Optional` vide signifie
« inconnu », une map vide signifie « connu, sans progression ».
:::

### Bus d'événements (`EcosystemEventBus`)

Le total porté par `plugin.team.points.updated` est **relu en base juste après l'écriture**, jamais
pris en RAM : deux serveurs créditent la même table, et chacun recharge ses points quand l'autre
publie un crédit. Le classement du Live reste juste quel que soit le serveur qui a crédité.

Le plugin **publie** `team.roster.updated`, `plugin.team.points.updated`,
`plugin.achievement.granted`, `plugin.settings.updated` et `server.metrics.heartbeat`, et
**souscrit** aux `plugin.team.points.updated`, `team.roster.updated` (affectations manuelles) et
`plugin.settings.updated` de l'autre serveur du plugin, ainsi qu'à `plugin.teams.snapshot`. Les
plugins Event, Minigames et Exploration publient leurs propres types par ce bus
(`LE3Core.bus()`).

:::danger[Piège de rebouclage sur `plugin.teams.snapshot`]
Le Core publie ce type chaque fois qu'il répond à `GET /api/plugin/sync-teams`, et le plugin est
le seul appelant de cet endpoint. Se re-synchroniser à chaque snapshot produirait donc une boucle
infinie : sync → snapshot → sync → …

`TeamManager.wasSyncRequestedRecently()` horodate chaque requête sortante et ignore les snapshots
reçus dans les **30 secondes** qui suivent : ce sont ses propres échos. Un snapshot arrivant hors
de cette fenêtre a été déclenché par quelqu'un d'autre (appel manuel, producteur externe) et
provoque bien une re-synchronisation.
:::

La souscription vit dans un thread démon dédié (`LE3Core-Redis-Subscriber`) : une connexion Redis
souscrite n'accepte plus aucune autre commande. Les reconnexions sont automatiques toutes les
10 secondes. Les handlers sont rappelés **sur le thread principal**, ils peuvent donc toucher
l'API Bukkit sans risque.

Un message qui n'est pas du JSON valide, qui ne valide pas l'enveloppe, ou qui provient de cette
instance même (`source.service == "minecraft-plugin"` **et** `source.instanceId` égal au sien) est
écarté avant d'atteindre un handler. Un message de l'autre serveur du plugin est, lui, traité :
c'est ce qui permet au serveur principal et au serveur mini-jeux de se tenir au courant.

Chaque enveloppe publiée porte `source.instanceId` = `general.instance_id` et
`source.environment` = `general.environment` du `config.yml`. Mettez cette dernière valeur à
`development` sur un serveur de test, pour que le Panel distingue la télémétrie de préproduction.

:::danger[`general.instance_id` est obligatoire et distinct sur chaque serveur]
Le plugin tourne sur deux serveurs, `main` et `minigames`, que Paper nomme tous les deux `paper`.
Seule cette clé les distingue sur le bus et dans la base partagée. Vide ou absente, le plugin
refuse de démarrer avec un message explicite. Un `config.yml` existant ne reçoit pas la clé tout
seul : l'ajouter à la main avant de déposer un jar qui l'exige.
:::

L'enveloppe JSON est définie par `fr.le3event.core.redis.EcosystemEvent`, jumelle Java de
`ecosystem-event.ts`, avec la même `CONTRACT_REVISION`. Voir
[Protocoles de communication](../architecture/communication-protocol).

---

## 11. Intégration LuckPerms

`LuckPermsManager` applique un motif *load-modify-save* strict, compatible avec les backends de
stockage asynchrones.

À chaque synchronisation, pour chaque équipe :

1. `createAndLoadGroup(lp_group)` ;
2. `group.data().clear()` - purge complète, pour qu'aucune identité d'une édition précédente ne
   survive ;
3. injection des `permissions` du slot ;
4. injection du `prefix` pondéré ;
5. injection du `DisplayNameNode` avec le nom d'équipe **choisi sur le site** ;
6. héritage de `default` et poids `2` ;
7. `saveGroup()`.

Les joueurs sont ajoutés au groupe de leur slot et retirés de leur ancien groupe s'ils ont changé
d'équipe. Les groupes des slots disparus du roster sont supprimés.

Sans LuckPerms, le plugin fonctionne : seuls les préfixes, les permissions cosmétiques et le
préfixe du chat d'équipe disparaissent.

---

## 12. Commandes et permissions

| Commande | Alias | Sous-commandes | Permission de base |
| :--- | :--- | :--- | :--- |
| `/team` | `t`, `teams` | `info` (ou `members`), `list` ; staff : `assign`, `unassign`, `release`, `sync`, `reset-to-site`, `overrides` (§4) | `le3core.team.use` (défaut : tous) |
| `/achievement` | `ach`, `success`, `advancements` | `open`, `give`, `add`, `set` | `le3core.achievement.use` (défaut : tous) |
| `/le3core` | `core`, `le3`, `advancementscore`, `acore` | `reload`, `days`, `status`, `sync`, `hidescores` | `le3core.admin.use` (défaut : op) |

Formes complètes :

```text
/team info                                      # membres de son équipe
/team list                                      # toutes les équipes (le3core.team.list)
/achievement                                    # ouvre le menu
/achievement give <equipe> <id> [joueur]        # accorde le succès, crédite un joueur
/achievement add  <equipe> <id> <montant>       # ajoute de la progression
/achievement set  <equipe> <id> <montant>       # fixe la progression (révoque si en dessous du seuil)
/le3core reload                                 # recharge config, succès, data.yml, roster, caches
/le3core days <n>                               # change le jour d'événement courant (n >= 1)
/le3core status                                 # jour, succès chargés, état BDD, version
/le3core sync                                   # resynchronise les équipes depuis le site
/le3core hidescores                             # bascule le mode glitch des scores
```

Permissions fines : `le3core.team.info`, `le3core.team.list`, `le3core.team.assign`,
`le3core.achievement.give|add|set|copyid`, `le3core.achievement.accessday.<jour>`,
`le3core.admin.reload|days|status|sync|hidescores`. Toutes sous le préfixe `le3core.` : un nœud
absent du `plugin.yml` n'aurait aucun effet.

Seule `/team` déclare une complétion de tabulation.

:::caution[`/achievement give` refuse un pseudo inconnu]
Un quatrième argument qui ne correspond à aucun joueur en ligne est traité comme une faute de
frappe, pas comme une demande de créditer l'émetteur : la commande échoue avec
`messages.player_not_found` plutôt que d'attribuer le succès au mauvais joueur.
:::

---

## 13. Configuration

`config.yml` couvre bien plus que la base de données :

| Section | Contenu |
| :--- | :--- |
| `general` | `instance_id` (**obligatoire**, `main` ou `minigames`, identité du serveur sur le bus), `enable_team_chat`, `team_chat_prefix`, `npc_id` du PNJ Citizens, `environment` (tag des événements du bus) |
| `achievements` | `enabled` (défaut `true`) : à `false`, aucun déclencheur, menu ni PNJ ; valeur du serveur mini-jeux |
| `general_rewards` | Récompenses ajoutées à **chaque** complétion, en plus de celles du succès |
| `team_slots` | Les neuf slots (voir §4) |
| `database` | `host`, `port`, `database`, `username`, `password`. Les trois derniers sont obligatoires |
| `api` | `sync_url` et `secret` (partagé avec `LE3_PLUGIN_SECRET` côté Core) |
| `redis` | Cache partagé et bus d'événements (voir §10) |
| `menu` | `slots`, `materials` et `lore_layouts` entièrement paramétrables |
| `messages` | Tous les messages joueurs, en français, avec codes `&` et hexadécimaux `&#RRGGBB` |

Placeholders disponibles dans les `lore_layouts` : `%name%`, `%description%`, `%current%`,
`%threshold%`, `%percent%`, `%points%`, `%id%`, `%rewards%`, `%reward_xp%`, `%reward_money%`,
`%completed%`, `%total%`, `%type%`, `%value%`.

Les zones d'objets s'écrivent en plages (`"10-16,19-25,28-34,37-43"`), et tout emplacement hors de
`0-53` est remplacé par sa valeur par défaut plutôt que de faire échouer l'ouverture du menu.

`data.yml` porte l'état persistant du serveur : `current_day` et `hide_scores`.

---

## 14. Chaîne CI/CD

Cinq workflows sont actifs dans le dépôt :

| Workflow | Déclencheur | Effet |
| :--- | :--- | :--- |
| `build-verify.yml` | push `develop`, PR vers `main`/`develop`/`releases/*`/`hotfix/*`, manuel | Appelle `LE3-Shared-Workflows/java-engine.yml@main` |
| `deploy-dev.yml` | push `develop`, manuel | JAR de dev en artefact GitHub (rétention 7 jours) |
| `publish.yml` | push `main`, manuel | `mvn deploy` vers GitHub Packages, puis resynchronise `develop` sur `main` |
| `release.yml` | push `main`, tag `v*`, manuel | Build de production, checksums SHA-256, Release GitHub (pré-release roulante sur `main`, stable sur un tag) |
| `security.yml` | push/PR `main`/`develop`, cron hebdomadaire, manuel | Semgrep OSS + osv-scanner |

`LE3-Plugin-Event` (comme Minigames et Exploration) a `build-verify.yml`, `publish.yml` (GitHub
Packages, puis avance rapide de `develop`) et `release.yml`. Détail :
[GitHub Actions](../infrastructure/github-actions).

---

## 15. Standards de développement Java

* **Java 25** : `var`, records et pattern matching sont encouragés ; l'API dépréciée de Paper est à
  éviter.
* **Thread safety** : jamais d'appel à l'API Bukkit depuis un thread asynchrone ; jamais de SQL,
  de HTTP ou de Redis sur le thread principal. Tout état partagé utilise une `ConcurrentHashMap`.
* **États par joueur indexés par UUID**, jamais par `Player` : une clé `Player` retient l'entité
  entière en mémoire pour toute la durée de vie du serveur après la déconnexion.
* **Journalisation** : passer par `StyledLogger` (`info`, `success`, `warn`, `error`) avec des
  messages paramétrés `{0}`, jamais par concaténation.
* **Messages joueurs** : toujours via la section `messages` de `config.yml`, jamais en dur. Une
  correction de texte ne doit pas exiger une recompilation.
* **Nullabilité** : annoter avec `@NotNull` les paramètres des méthodes publiques.

---

## 16. API pour les autres plugins

Le Core expose un service Bukkit `LE3Core` (paquetage
`fr.le3event.core.api`), enregistré en fin de démarrage et retiré à l'arrêt. C'est le seul contrat
que les plugins de l'événement (`LE3EventPlugin`, `LE3MinigamesPlugin`, `LE3ExplorationPlugin`)
peuvent utiliser, avec les constantes de types du bus (`EcosystemEvent.Types`). Tout le reste du
plugin est interne et change sans préavis.

```java
var registration = Bukkit.getServicesManager().getRegistration(LE3Core.class);
if (registration == null || registration.getProvider().apiMajor() != LE3Core.API_MAJOR) {
  // refuser de démarrer : Core absent ou API incompatible
}
LE3Core core = registration.getProvider();
```

| Interface | Ce qu'elle donne |
| :--- | :--- |
| `LE3Core` | `apiMajor()`, `instanceId()`, `currentDay()` (jour atteint par le staff, au moins 1), accès aux interfaces ci-dessous |
| `Teams` | Équipe d'un joueur par UUID (utilisable dès le pre-login), statut staff (slot `admin`), slots, membres, nom, points, resynchronisation, origine du roster |
| `Points` | `award(...)` : crédit idempotent dans `point_awards`, sous une clé d'attribution (un rejeu ne crédite rien) |
| `Achievements` | Interrupteur du serveur, gel de la progression, attribution d'un succès à une équipe (idempotente, joueur hors ligne crédité), complétion |
| `Bus` | Publication sur `le3:eventbus` sous l'identité du serveur, abonnement avec plusieurs handlers par type, disponibilité de Redis |
| `Storage` | Pool MySQL partagé, exécution hors thread principal, création de table au démarrage |
| `EventSource` | Source d'un événement reçu, avec `isSiblingPlugin()` pour reconnaître l'autre serveur du plugin |

`API_MAJOR` (actuellement `1`) est incrémenté à chaque changement incompatible : un consommateur
construit contre une autre version majeure refuse de démarrer au lieu d'échouer plus tard sur une
méthode absente. Un Core présent mais désactivé est signalé comme tel par les autres plugins,
au lieu d'un `NoClassDefFoundError`.

---

## 17. `LE3-Plugin-Event`

Colonne vertébrale de l'événement, sur les deux serveurs. Projet Maven multi-modules :

| Module | Artefact | Rôle |
| :--- | :--- | :--- |
| `le3-kit` | `fr.le3event.event:le3-kit` | Bibliothèque partagée : `StyledLogger`, portée `Scope` (tâches et listeners libérés ensemble, pausables), réglages typés `Settings` (avec parseur de durées), messages MiniMessage avec palette `Theme` et petites capitales, `Platform` (clés de contenu ItemsAdder ou vanilla, lues dans `mappings.yml`), `Overlay`, `Zones`, `ItemTags`, registre des dégâts `DamageLedger`, `Tracker` et `Waypoints` |
| `le3-event-api` | `fr.le3event.event:le3-event-api` | `LE3Event`, `EventPhase`, `Phase`, `ServerRole`, `Editions`, `Network`, `EventPhaseChangeEvent` |
| `le3-event-plugin` | `LE3EventPlugin-<version>.jar` | Le plugin, qui embarque le kit et l'API sans relocalisation |

Minigames et Exploration reçoivent `le3-kit` et `le3-event-api` en `provided` : une seule copie
des classes tourne, celle du jar d'Event. Les trois plugins résolvent le Core depuis GitHub
Packages (`packages: read` et secret `LE3_PACKAGES_READ_TOKEN` en CI, jeton `read:packages` dans `~/.m2/settings.xml` en local).
Dépendance obligatoire : `LE3CorePlugin` ; optionnelles : PlaceholderAPI, ItemsAdder,
DecentHolograms, TAB, Multiverse-Core, Essentials.

### Phase

`Phase` : `PREPARATION`, `OPEN`, `VOTE`, `MINIGAME`, `ENDED`. Les succès sont actifs en `OPEN` et
`VOTE` (gel du Core sinon) ; en `MINIGAME`, les joueurs sont routés vers le serveur `minigames`,
sinon vers `main`. L'état vit dans `event_state`, partagé par les deux serveurs, avec une
`revision` en *compare-and-set* : deux transitions concurrentes ne peuvent pas réussir toutes les
deux. Chaque transition acceptée lève `EventPhaseChangeEvent` et publie `event.phase.changed`.
Les transitions `VOTE` et `MINIGAME` sont réservées à `LE3MinigamesPlugin`
(`EventPhase.request`).

### Annuaire, transfert et accès

Chaque serveur publie son adresse publique, son rôle et les éditions présentes sur son disque
dans `event_servers`, avec un battement (`last_seen`). Un serveur muet depuis plus de
`liveness_timeout` est considéré comme arrêté : aucun transfert vers lui. Le transfert utilise le
transfert natif de Minecraft (`accepts-transfers=true` dans `server.properties` des deux
serveurs), sans proxy. Les joueurs qui doivent partir à un changement de phase attendent dans un
monde limbo, puis partent par lots de `transfer_batch_per_tick`, dans l'ordre d'arrivée ; si la
cible est muette, la file est retentée toutes les cinq secondes. `le3event.bypass` n'est jamais
déplacé.

L'accès au serveur suit un mode, retenu en base par serveur (`event_access_mode`) pour qu'un
redémarrage ne rouvre ni ne referme les portes : `STAFF_ONLY` (staff et invités), `ROSTER_AND_STAFF`
(équipes du site), `OPEN` (tout le monde ; serveur mini-jeux et serveur de test). La liste
`event_access` (invités et exclusions) est commune aux deux serveurs.

### Configuration (`plugins/LE3EventPlugin/config.yml`)

Toutes les clés sont obligatoires ; une valeur absente ou invalide arrête le plugin avec la liste
complète des erreurs.

| Clé | Valeur |
| :--- | :--- |
| `role` | `MAIN` ou `MINIGAMES` |
| `public_host`, `public_port` | Adresse à laquelle les clients se reconnectent quand ils sont transférés vers **ce** serveur |
| `access` | Mode d'accès du tout premier démarrage (`STAFF_ONLY` par défaut) ; ensuite `/event access mode` |
| `transfer_batch_per_tick` | Joueurs transférés par tick (5) |
| `liveness_timeout` | Délai de vivacité (`15s`) |
| `edition` | Édition du tout premier démarrage ; ensuite `/event edition` |

Le contenu d'édition est lu dans `plugins/LE3-Editions/<slug>/` sur chaque serveur : `theme.yml`
(palette et préfixes) et `messages/event.yml` surchargent clé par clé ceux du jar, comme
`mappings.yml` du serveur surcharge celui du jar.

Une clé de `mappings.yml` vaut `minecraft:<material>` ou `itemsadder:<namespace>:<id>`. La seconde
forme passe par `ItemsAdderItems` (`le3-kit`, `platform/`), un pont par réflexion vers l'API
d'ItemsAdder que `LE3EventPlugin` détecte au chargement (`ItemsAdderItems.detect()`) et passe à
`Platform.load` : le kit compile et tourne sans ItemsAdder. Sans ItemsAdder sur le serveur, une
clé `itemsadder:` arrête le démarrage avec la liste des erreurs. ItemsAdder charge ses items après
le démarrage : tant que son registre n'est pas prêt, l'existence de l'item n'est pas vérifiée, et
un item inconnu échoue à l'usage en nommant sa clé.

### Commandes

| Commande | Permission | Effet |
| :--- | :--- | :--- |
| `/event open` | `le3event.phase` | `PREPARATION → OPEN`, succès dégelés |
| `/event close` | `le3event.phase` | `OPEN → ENDED`, succès gelés |
| `/event status` | `le3event.status` | Phase, édition, révision, instances (vivante ou muette, éditions présentes), joueurs dans le limbo |
| `/event goto main\|minigames` | `le3event.goto` | Transfère l'émetteur sans tenir compte de la phase |
| `/event edition <slug>` | `le3event.edition` | Change l'édition active ; refusé si le dossier manque ici ou sur une instance vivante |
| `/event access allow\|deny <joueur> [raison]`, `remove <joueur>`, `list`, `mode [<mode>]` | `le3event.access` | Invités, exclusions et mode d'accès |

Toutes les permissions sont `op` par défaut. `/event` lui-même n'exige aucune permission dans
`plugin.yml` : chaque sous-commande vérifie la sienne, et l'autocomplétion ne propose que les
sous-commandes permises à l'émetteur (`access mode` compris).

### Placeholders (`le3event`)

`%le3event_phase%`, `%le3event_phase_label%`, `%le3event_edition%`, `%le3event_role%`,
`%le3event_other_alive%`, `%le3event_other_silent_seconds%`, `%le3event_limbo_count%`. Valeurs
brutes, mises en forme par TAB.

---

### Prochaines étapes

* **[Mini-jeux](./minecraft-minigames)** · **[Exploration](./minecraft-exploration)**
* **[Protocoles de communication](../architecture/communication-protocol)**
* **[Snippets de code](../guidelines/code-snippets)**
