---
sidebar_position: 6
---

# Mini-jeux - `LE3-Plugin-Minigames`

La base des mini-jeux de l'événement. Elle porte le vote, le cycle d'un match, les manches, les
arènes générées et le crédit des points au classement général. Un jeu tient dans une classe de
définition, une classe de manche et un fichier YAML.

| | |
| :--- | :--- |
| **Dépôt** | `LE3-Plugin-Minigames` |
| **Dépend de** | `LE3-Plugin-Core` (équipes, points, stockage) et `LE3-Plugin-Event` (phase, réseau, kit) |
| **Contenu** | `LE3-Editions`, dossier `v6/minigames/` copié dans `plugins/LE3-Editions/` |
| **Serveurs** | Le lancement se fait depuis le principal, le match se joue sur le serveur mini-jeux |

---

## 1. Modules

| Module | Rôle |
| :--- | :--- |
| `minigames-rules` | Java pur : barème, normalisation, classement, positions de départ, décompte du vote, simulation |
| `minigames-api` | Ce que voit un auteur de jeu : `GameDefinition`, `RoundLogic`, `RoundContext`, `GameSpec`, `ArenaBuilder` |
| `minigames-toolkit` | Briques partagées entre jeux : disque à couches, rondes, outils de neige, chronomètre, habillage des cartes (`ArenaDecor`), village symétrique (`Settlement`, `Stamps`) |
| `minigames-testkit` | Manche simulée, horloge virtuelle, joueurs fictifs : tester un jeu sans serveur |
| `minigames-engine` | Vote, match, manches, arènes, spectateurs, kits, placeholders, persistance, reprise, crédit |
| `games/<jeu>` | Un module Maven par jeu, découvert par `ServiceLoader` ; `games/_template` est un jeu minimal à copier, jamais sélectionnable |
| `minigames-plugin` | Assemble le tout en `LE3MinigamesPlugin.jar` et porte les tests d'architecture |

La frontière entre un jeu et le moteur est garantie par le compilateur : un module de jeu ne
dépend pas du moteur, et un test ArchUnit le vérifie.

---

## 2. Déroulé d'un créneau

```mermaid
sequenceDiagram
    participant S as Staff
    participant P as Serveur principal
    participant J as Joueurs
    participant M as Serveur mini-jeux

    S->>P: /mg launch spleef
    P->>P: synchronise les équipes, crée le match, phase VOTE
    P->>J: vote présent ou absent, 60 s
    alt majorité de présents
        P->>M: phase MINIGAME, transfert natif
        J->>M: reconnexion
        M->>M: salle d'attente, puis manche 1
        M->>M: manches suivantes, intermission de 3 min
        M->>M: résultats, crédit des points, phase OPEN
        M->>P: retour des joueurs à leur dernière position
    else vote refusé
        P->>P: match annulé, phase OPEN
    end
```

1. **Vote** : le staff lance un jeu de la sélection de l'édition. Chaque joueur d'une équipe
   répond présent ou absent. Un absent est spectateur pour tout le jeu et ne pénalise pas son
   équipe au-delà de l'effectif réduit.
2. **Salle d'attente** : une plateforme flottante dans le monde `le3_minigames_lobby` accueille
   les joueurs avant la première manche, entre deux manches, après la dernière et à l'annulation
   (aucun dégât, aucune construction, une chute ramène sur la plateforme, une carte présente le
   jeu). Si le pack de ressources de l'édition est configuré (section `intro` de `config.yml`),
   des diapositives plein écran du jeu y défilent. La manche 1 démarre dès que tout le monde est
   connecté, ou après 90 secondes ; l'arène est construite pendant ce temps. Le staff peut y
   demander un échauffement (`/mg warmup`) : la manche suivante ne compte pas.
3. **Manche** : compte à rebours de 10 secondes, puis la durée du jeu, une escalade éventuelle à
   horaire fixe, et une mort subite si le jeu la demande. Une bossbar affiche le temps restant.
4. **Intermission** : 3 minutes entre deux manches, l'arène de la suivante se construit pendant
   ce temps. Les positions de départ tournent de trois crans : sur trois manches, aucune équipe
   ne joue deux fois la même zone.
5. **Résultats** : les points de manche sont cumulés, le classement final donne les points du
   barème, crédités une seule fois par match dans `point_awards`.

---

## 3. Équité

Les règles qui suivent valent pour tous les jeux, et le moteur les applique, pas les jeux.

* **Normalisation par l'effectif** : une équipe à 5 n'est pas désavantagée face à une équipe à 6.
  Chaque jeu déclare sa politique de mesure, le moteur ramène les mesures à un effectif de
  référence. Un simulateur vérifie qu'à niveau égal, les rangs moyens restent les mêmes.
* **Aucun point pour une élimination** : faire tomber un joueur ne rapporte rien, seul le fait de
  survivre compte.
* **Barème plafonné** : les mini-jeux ne dépassent jamais un quart du classement final. La table
  des points est figée au lancement de chaque match, donc une modification en cours d'événement
  ne réécrit pas le passé.
* **Équipes figées au début de chaque manche** : un retardataire entre à la manche suivante.
* **Abandon** : une équipe qui abandonne marque 0 sur la manche en cours et les suivantes ; les
  autres sont classées entre elles.

---

## 4. Commandes

| Commande | Serveur | Effet |
| :--- | :--- | :--- |
| `/mg launch <jeu> [--confirm]` | principal | Synchronise les équipes et ouvre le vote |
| `/vote present\|absent` | principal | Vote d'un joueur |
| `/mg vote force\|cancel` | principal | Termine ou annule le vote |
| `/mg start` | mini-jeux | Démarre la manche sans attendre |
| `/mg pause`, `/mg resume` | mini-jeux | Suspend et reprend les chronomètres |
| `/mg next-round` | mini-jeux | Termine la manche en cours |
| `/mg warmup` | mini-jeux | Depuis la salle d'attente, avant la manche 1 : la prochaine manche est un échauffement non compté |
| `/mg test <jeu> [variante]` | mini-jeux | Joue une manche de test, sans écriture ni crédit |
| `/mg symmetry <rayon> [minY] [maxY]` | mini-jeux | Depuis le centre d'une carte construite : compare les huit symétries du carré et liste les écarts |
| `/mg forfeit <équipe>` | mini-jeux | Abandon d'une équipe |
| `/mg ranking <équipes…>` | mini-jeux | Classement saisi à la main (jeu `manual`) |
| `/mg recover` | mini-jeux | Reprend un match après un redémarrage |
| `/mg cancel` | mini-jeux | Annule le match, sans crédit |
| `/mg adjust <équipe> <points> <raison>` | mini-jeux | Correction journalisée |
| `/mg validate` | les deux | Vérifie les fichiers de l'édition et liste les erreurs |
| `/mg reload` | les deux | Relit les réglages |
| `/mg status` | les deux | État du moteur, du match et du vote |

Permissions : `le3minigames.vote` (tous), `le3minigames.launch` (lancement et contrôle du vote),
`le3minigames.admin` (contrôle du match, reprise, tests), `le3minigames.admin.correct`
(`/mg adjust`, qui touche le classement général), toutes `op` sauf la première. Dans
`plugin.yml`, la commande `/mg` exige elle-même `le3minigames.launch` : toute sous-commande de
`/mg` la demande d'abord, puis la sienne.

Les manches de test et d'échauffement ne publient rien sur le bus et ne créditent rien.

---

## 5. Les jeux livrés

Les identifiants ne changent pas ; les noms affichés suivent le style MCC.

| Jeu | Nom affiché | Principe |
| :--- | :--- | :--- |
| `manual` | - | Le staff saisit le classement. Sert de secours pour un jeu qui ne serait pas prêt |
| `spleef` | Frost Fall | Trois manches sur un disque de neige à couches : pelle, boules de neige, sol fissuré |
| `balls_of_steel` | Balls Of Steel | On construit ses ponts jusqu'aux sphères de minerai qui flottent dans le vide, on mine, puis on dépose le butin sur la laine de son équipe, au centre. La trêve tient cinq minutes, le cœur de la carte s'ouvre plus tard. Tuer un joueur, ou le pousser dans le vide, prend ce qu'il portait |
| `territory` | Color Clash | On peint le sol en marchant et en tirant. La manche est notée sur la moyenne de la surface possédée, mesurée toutes les trente secondes, et non sur la surface finale |
| `pack` | Food Chain | Chaque équipe chasse une équipe et est chassée par une autre, tout le long de la manche. Les coups portés hors de sa paire ne font rien |
| `core` | Core Breakers | Chaque équipe défend un noyau dans sa base et attaque ceux de deux adversaires, atteints par des portails. Les bases sont des copies : les portails décident qui affronte qui, pas la géographie |
| `rings` | Wing Rush | Vol en élytres à travers des anneaux enfilés le long d'un tracé. Trois modes : contre-la-montre, chasse aux anneaux, relais aérien |
| `workshop` | Blueprint Rush | Chaque équipe reproduit un modèle sur sa parcelle, avec une palette comptée. La note est la part des positions correctes, orientation comprise |
| `hunger_games` | Last Island | Survie sur une carte construite ou un village généré, plan de loot fixe, bordure qui se referme. Un kill ne rapporte rien : ce qui compte est de rester debout |
| `seekers` | Blend In | Une équipe traque, les autres se cachent déguisées en blocs. Jamais plus de manches que d'équipes présentes (`GameSpec.oneRoundPerTeam()`), pour que chaque équipe traque une fois |
| `quickfire` | Quickfire | Trois épreuves de réflexes en solo, une par manche, chacune en rondes courtes jusqu'au dernier debout : NIA Says (n'obéir qu'aux ordres précédés de « NIA dit », trois cœurs), Wall Crash (passer par les trous de murs qui avancent) et Beat Drop (rejoindre la couleur appelée avant que le reste du sol tombe). Noté sur la moyenne par joueur des points de survie |
| `cutoff` | Cutoff | Course de parkour en cinq étapes sur un parcours tiré d'une graine : seuls les 75 % premiers arrivés passent à l'étape suivante, la dernière n'a qu'une place. Trois courses par manche, plus dures de manche en manche, plateformes mobiles à la troisième. Une chute ramène au début de l'étape ; les coupés regardent depuis un balcon |
| `square_off` | Square Off | Tournoi en duel d'une heure, compté comme une seule manche : chaque équipe affronte toutes les autres, jusqu'à quatre matchs en même temps, en deux manches gagnantes et à nombre égal (banc tournant). Au centre, un morpion géant : trois cases de sa laine en ligne, tenues 3 s, gagnent la manche. Score : manches gagnées par match joué |
| `blast_off` | Blast Off | Le même tournoi en duel, sur deux îles face à face : chacun reçoit un mouton toutes les 10 s, le même pour tous dans une rotation fixe, et le lance sur l'île adverse, où il creuse, attire, gèle, perce ou repousse. Le vol et les effets sont ceux du plugin, jamais une explosion vanilla. Le vide élimine jusqu'à la manche suivante |
| `order_up` | Order Up | Un atelier par équipe : des commandes écrites d'avance, les mêmes pour tous, à fabriquer avec les outils du jeu et à livrer au comptoir avant leur délai. Coup de feu, panne des fourneaux, banquet. Score : taux de service |
| `hold_the_line` | Hold the Line | Un fort par équipe : des vagues de créatures écrites d'avance, une par minute, rongent le fragment. Toutes les trois vagues, une relâche où l'équipe vote une amélioration avec ses pieds. Score : santé moyenne du fragment |
| `last_grain` | Last Grain | Un temple par équipe, tiré d'une graine : prendre les fragments sur leurs socles (les gardiens se réveillent) et les déposer à l'autel avant que les niveaux se ferment, le plus profond d'abord. Score : valeur déposée |
| `magma_rise` | Magma Rise | Un pilier par équipe autour d'un pilier central plus riche : la lave monte à heure fixe, un bloc posé pourrit au bout de 30 s, il faut miner encore pour rester en haut. Deux rondes par manche, notées comme Frost Fall |
| `claim_card` | Claim Card | Un carton de 25 défis dans un monde vanilla préparé par le staff : chaque case a un podium au lieu d'un verrouillage, une ligne complète rapporte plus. Le carton se lit sur une carte tenue en main |

Les dix-huit jeux du roster sont livrés, `manual` restant derrière eux. Chaque jeu dure **une heure de
jeu** : trois manches de 20 minutes en référence, deux de 30 minutes pour Balls Of Steel et Last
Island, huit courtes pour Blend In. Quand l'édition ne nomme pas
de carte construite, `hunger_games` et `seekers` génèrent un village symétrique de maisons vanilla
(modèles `.schem` dans `LE3-Editions/v6/minigames/models/village/`). `workshop` lit ses modèles
dans `LE3-Editions/v6/minigames/models/`. Une manche dont la carte ou le modèle manque n'a pas
d'arène, et le jeu le dit avec le nom qu'il a cherché. La sélection jouable d'une édition vit dans
`LE3-Editions/<édition>/minigames/selection.yml` : `/mg launch` refuse un jeu absent de cette liste.

Core Breakers et Food Chain changent d'adversaires à chaque manche (`OpponentCycle.forRound`, module
`minigames-rules`). Avec huit ou sept équipes, les trois manches suivent les ordres écrits du
catalogue, choisis pour que personne ne retrouve deux fois le même adversaire ; au-delà de la
troisième manche, le cycle reprend au premier ordre. Pour un autre nombre d'équipes, la manche `r`
parcourt les places de `r` en `r` quand ce pas passe par toutes les équipes, et garde l'ordre du
match sinon : à six équipes ou moins, une paire finit de toute façon par revenir.

### Ce que ces jeux ont en commun

Ces choix reviennent dans tous les jeux, et méritent d'être connus avant d'en écrire un.

- **Aucun jeu ne compense l'effectif lui-même**, sauf Color Clash qui le fait sur la mesure parce
  que le pourcentage affiché aux joueurs doit être le score. Partout ailleurs, le jeu renvoie une
  mesure brute et le moteur applique la politique déclarée dans `GameSpec`.
- **Une escalade est une entrée de `timeline:`**, jamais un minuteur écrit dans le jeu. Le staff
  peut ainsi l'annoncer et une édition peut la déplacer sans toucher au code.
- **Ce qui doit être fermé est fermé par de la matière**, pas par une région protégée : le cœur de
  Balls Of Steel et le mur central de Color Clash sont en bedrock, et la timeline le retire. Un
  joueur voit la différence depuis le terrain. Quand c'est tout le terrain qui se referme, c'est la
  bordure de monde vanilla, pour la même raison.
- **Un même cadre partout** : salle d'attente, sons, mort et couleurs passent par les briques du
  toolkit, pas par du code propre au jeu.
- **L'arène se protège seule**, sans WorldGuard : hors des zones que le jeu déclare cassables, on
  ne casse ni ne pose rien. La règle couvre aussi ce qui est une entité et non un bloc : cadres,
  tableaux, coussins (Minecraft 26.3) et tout objet posé comme une entité. Aucun golem ni Wither
  ne peut être construit avec les blocs d'une arène.

### Jouer sur une carte construite à la main

Un jeu qui ne peut pas générer son terrain demande une copie d'un monde construit :
`ArenaBuilder.template(nom)` pointe un dossier `le3_template_<nom>` posé à côté des mondes du
serveur, que le serveur ne charge jamais. Le moteur le copie hors du thread principal vers le
dossier où Paper 26.x range les mondes (`<level>/dimensions/minecraft/le3_arena_<match>_<n>`),
joue dans la copie, et supprime la copie à la fin de la manche ; les copies orphelines sont
balayées au démarrage. Le monde d'origine n'est jamais touché.

Les deux dispositions sont acceptées : un monde sauvegardé avant 26.1 (`level.dat` à côté de
`region/`), dont seuls les dossiers de chunks sont copiés, ou un dossier de dimension 26.x, copié
entier. Les fichiers qui identifient un monde (dont `data/paper/metadata.dat`) ne sont jamais
copiés : Paper refuserait la copie comme doublon. Une copie qui échoue ne bloque pas la soirée, la
manche continue sans arène et la console dit pourquoi.

Pour préparer une carte : la construire dans un monde normal, arrêter le serveur, renommer son
dossier en `le3_template_<nom>`, et le retirer de la liste des mondes chargés.

### Les décors

Chaque arène générée reçoit le décor de l'édition, façon MCC : `scenery.model` dans
`LE3-Editions/<édition>/minigames/games/<jeu>.yml` nomme un `.schem` de `minigames/models/`, que le
moteur pose avant les blocs du jeu. Le modèle porte son ancrage, au format WorldEdit : le centre de
l'arène, à la hauteur du sol. Il tombe donc au même endroit, qu'il soit posé par le plugin ou collé
à la main par WorldEdit. Une carte construite (ci-dessus) ne reçoit jamais de décor.

Les jeux qui jouent en copies côte à côte ont **une arène fermée par copie** :
- les duels de Square Off et Blast Off ;
- une copie par équipe pour Order Up, Hold the Line et Last Grain ;
- les bases de Core Breakers.

Le jeu déclare le centre de chaque copie (`ArenaBuilder.sceneryAt`) et `scenery.models` donne
plusieurs décors, posés à tour de rôle. Un fichier absent laisse l'arène nue, avec un avertissement
en console. Les décors de la V6 sont fabriqués par script et ne se retouchent pas à la main : un
décor ne doit rien offrir qu'un joueur puisse atteindre d'un saut depuis la zone de jeu.

### Les écrans d'intro

Avant chaque manche, la salle d'attente affiche les diapositives du jeu en plein écran : des
glyphes de la police `le3:intro` envoyés en titre, l'un après l'autre. La carte du jeu dans le chat
reste affichée dans tous les cas. La police et ses images vivent dans le pack ItemsAdder de
l'édition (`LE3-Editions/<édition>/itemsadder/contents/le3/`, `font/intro.json` et
`textures/intro/`). La clé `intro.pack` du `config.yml` dit qui envoie ce pack :

| Valeur | Effet |
| :--- | :--- |
| `itemsadder` (défaut du jar) | Le pack d'ItemsAdder du serveur, envoyé par ItemsAdder à la connexion. Le plugin n'envoie rien et montre les diapositives à qui a chargé un pack (`IntroSlides.loadedAlready`, puisque l'événement de chargement est passé bien avant le match) |
| `url` | Le plugin propose lui-même le zip de `intro.pack_url`, vérifié par `intro.pack_sha1` (40 caractères hexadécimaux). Sans URL ou avec une empreinte invalide, aucune diapositive |
| `none` | Pas de diaporama |

Une valeur inconnue coupe le diaporama plutôt que d'arrêter le plugin. Un `config.yml` écrit avant
cette clé, qui ne la contient donc pas, reste en `url` s'il renseigne `pack_url`, et passe en
`itemsadder` sinon. Un joueur qui a refusé le pack, ou ne l'a pas fini de charger, ne voit rien
plutôt que des carrés.

### Placeholders (`le3mg`)

Expansion PlaceholderAPI `le3mg`, faite pour TAB : communs (`game_name`, `variant`, `phase`,
`next`, `next_in`), classement en direct de la manche (`live_<n>_name`, `live_<n>_score`,
`live_<n>_color`, fourni par `RoundLogic.liveScores`), équipe du joueur (`team_*`), dernier
classement (`rank` et `award` pour l'équipe du joueur, `rank_<n>_name` et `rank_<n>_award` pour la
`n`-ième place ; une position non numérique ne renvoie rien), et données
propres à chaque jeu (`g_<clé>`, fournies par `RoundLogic.placeholders`). Aucune sidebar n'est
dessinée par le plugin.

---

## 6. Écrire un nouveau jeu

1. Copier `games/_template` en `games/<jeu>`, l'ajouter aux modules du parent et aux dépendances
   de `minigames-plugin`.
2. Remplir `GameSpec` : variantes des manches, politique de mesure, mode d'équipe, arène.
3. Assembler les briques du toolkit dans `build()` et `start()`, renvoyer la mesure brute dans
   `result()`.
4. Écrire `src/main/resources/games/<jeu>/game.yml` avec les valeurs par défaut, en n'utilisant
   que des clés de plateforme, jamais un nom de `Material`.
5. Ajouter au moins un test de mesure avec le testkit.
6. Tester avec `/mg test <jeu>` sur un serveur de test.
7. Ajouter le jeu à la sélection de l'édition et lui donner un nom dans son thème. S'il a des
   diapositives d'intro, l'ajouter **à la fin** de `IntroSlides.GAMES`, jamais en réordonnant.

---

### Prochaines étapes

* **[Plugins Minecraft](./minecraft-plugins)**
* **[Protocoles de communication](../architecture/communication-protocol)**
