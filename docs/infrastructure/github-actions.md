---
sidebar_position: 2
---

# CI/CD (GitHub Actions)

L'automatisation est centralisée dans le dépôt **`LE3-Shared-Workflows`** : chaque projet appelle
un moteur de build partagé plutôt que de redéfinir sa logique.

Les onze dépôts de code appellent un moteur partagé : les trois applications web et les deux bots
Discord `node-engine.yml` (lint, tests, build, rapport de vulnérabilités), les six plugins
`java-engine.yml`. Les applications web disposent en plus d'un workflow de déploiement, inerte tant
que la variable `DEPLOY_ENABLED` n'est pas positionnée.

| Dépôt | Workflows |
| :--- | :--- |
| `LE3-Web-Main`, `LE3-Web-Live`, `LE3-Web-Panel` | `build-verify.yml`, `deploy.yml` |
| `LE3-Discord-Bot`, `LE3-Discord-Admin` | `build-verify.yml` |
| `LE3-Plugin-Core` | `build-verify.yml`, `deploy-dev.yml`, `publish.yml`, `release.yml`, `security.yml` |
| `LE3-Plugin-Event`, `LE3-Plugin-Minigames`, `LE3-Plugin-Exploration` | `build-verify.yml`, `publish.yml`, `release.yml` |
| `LE3-Plugin-Effects`, `LE3-Plugin-Cosmetics` | `build-verify.yml`, `release.yml` |
| `LE3-Editions` | `release.yml` (archive de chaque édition, sans build) |
| `LE3-Documentation` | `deploy.yml` |
| `LE3-Shared-Workflows` | `java-engine.yml`, `node-engine.yml` (moteurs, jamais déclenchés seuls) |
| `.github`, `LE3-Wiki` | aucun |

---

## 1. Partage des moteurs réutilisables

`LE3-Shared-Workflows` est un dépôt **privé**. Ses moteurs ne sont appelables par les autres dépôts
que parce que son réglage d'accès Actions vaut `organization` :

```bash
gh api repos/3LEvent/LE3-Shared-Workflows/actions/permissions/access
# {"access_level":"organization"}
```

:::danger[C'est le dépôt partagé qui autorise, pas les appelants qui demandent]
Rien n'est configuré côté appelant. Repasser ce réglage à `none` **casserait la CI des onze
dépôts consommateurs d'un coup**, avec une erreur qui ressemble à un fichier manquant plutôt qu'à
un refus de permission.
:::

:::caution[Les appelants pointent sur `@main`, une branche mobile]
Un commit sur `LE3-Shared-Workflows` s'applique immédiatement partout, sans revue côté
consommateur. Toute modification d'un moteur doit être traitée comme un changement en production
sur onze dépôts.
:::

---

## 2. Workflows des plugins Minecraft

### `LE3-Plugin-Core`

Cinq workflows.

| Fichier | Nom | Déclencheur | Effet |
| :--- | :--- | :--- | :--- |
| `build-verify.yml` | LE3-Plugin-Verify | push `develop`, PR vers `main`/`develop`/`releases/*`/`hotfix/*`, manuel | Appelle `LE3-Shared-Workflows/.github/workflows/java-engine.yml@main` |
| `deploy-dev.yml` | LE3-Plugin-Dev-Build | push `develop`, manuel | `mvn -B package`, JAR en artefact (rétention **7 jours**) |
| `publish.yml` | LE3-Plugin-Publish | push `main`, manuel | `mvn -B deploy` vers GitHub Packages, puis resynchronise `develop` |
| `release.yml` | LE3-Plugin-Release | push `main`, tag `v*`, manuel | `mvn -B clean package`, checksums SHA-256, Release GitHub (pré-release roulante sur `main`, stable sur un tag) |
| `security.yml` | LE3-Security-Scan | push/PR `main`+`develop`, cron `25 4 * * 5`, manuel | Semgrep OSS + osv-scanner |

Tous utilisent **JDK 25 Temurin** (`actions/setup-java`, épinglée par SHA) et un groupe de
concurrence `${{ github.workflow }}-${{ github.ref }}`, qui annule le build précédent sur des push
successifs (sauf `publish.yml`, qui ne coupe jamais une publication en cours).

### Appel du moteur partagé

```yaml
jobs:
  call-java-engine:
    uses: 3LEvent/LE3-Shared-Workflows/.github/workflows/java-engine.yml@main
    permissions:
      contents: read
    secrets: inherit
```

`secrets: inherit` transmet les secrets disponibles sans les redéclarer localement. Entrées du
moteur : `java-version` (défaut `25`), `artifact-path` (défaut `target/*.jar`),
`artifact-retention-days` (défaut 5). Les six appelants passent `java-version: '25'`, à garder
aligné avec `<java.version>` de leurs `pom.xml`.

Le moteur exécute `mvn -B -U clean verify` avec un `settings.xml` généré par `setup-java`
(serveur `github`), puis téléverse le ou les JAR en artefact `LE3-Verify-Build-<dépôt>-<run>`. Le
`-U` force Maven à revérifier les SNAPSHOT de GitHub Packages : sans lui, le cache `~/.m2` restauré
ferait compiler un consommateur contre un `le3-kit` de la veille.

Le moteur ne déclare **aucun bloc `permissions:`**, volontairement : un workflow réutilisable ne
peut pas dépasser ce que l'appelant accorde, et exiger `packages: read` ferait échouer tout
appelant qui ne l'accorde pas. Le Core n'accorde que `contents: read` ; Event, Minigames,
Exploration, Effects et Cosmetics ajoutent `packages: read`.

Pour s'authentifier auprès de GitHub Packages, le moteur prend le secret de dépôt
`LE3_PACKAGES_READ_TOKEN` s'il existe, le jeton du workflow sinon. Les paquets Maven de GitHub
sont liés à leur dépôt : le jeton du workflow d'un dépôt ne lit pas le paquet d'un autre, même
dans l'organisation (réponse 404). Le jeton du workflow suffit donc au Core, qui ne consomme aucun
paquet d'un autre dépôt ; les cinq autres plugins portent le secret (voir
[Gestion des secrets](./secrets-management)).

### Build de développement à la demande

`deploy-dev.yml` ne déploie rien malgré son nom : il **prépare un artefact téléchargeable**
que le staff récupère depuis l'onglet Actions pour l'installer manuellement sur le serveur. Le
`workflow_dispatch` permet de le lancer sans push.

### Release

`release.yml` publie à chaque push sur `main` une pré-release roulante `build-<n>`, et sur un tag
`v*` une release stable dont les notes sont générées par comparaison avec la version précédente.
Il joint un `checksums.txt` (SHA-256) au JAR, et passe par le CLI `gh`, sans action tierce. Une
release taguée n'est jamais annulée en cours de route.

```bash
git tag v1.0.0
git push origin v1.0.0
```

### `LE3-Plugin-Event`, `LE3-Plugin-Minigames`, `LE3-Plugin-Exploration`

| Fichier | Déclencheur | Effet |
| :--- | :--- | :--- |
| `build-verify.yml` | push `develop`, PR vers `main`/`develop`/`releases/*`/`hotfix/*`, manuel | `java-engine.yml` avec l'`artifact-path` du module plugin (par exemple `minigames-plugin/target/*.jar`), `packages: read` et `LE3_PACKAGES_READ_TOKEN` pour lire le Core et Event sur GitHub Packages |
| `publish.yml` | push `main`, manuel | `mvn deploy` vers GitHub Packages, puis avance rapide de `develop` sur `main` (sans force) |
| `release.yml` | push `main`, tag `v*`, manuel | Sur `main` : pré-release roulante `build-<n>` ; sur un tag : release stable. Un seul jar et son `checksums.txt` SHA-256 |

`/releases/latest/download/<fichier>` pointe toujours la dernière release stable, jamais une
pré-release.

### `LE3-Plugin-Effects`, `LE3-Plugin-Cosmetics`

Un seul module Maven chacun : `build-verify.yml` appelle `java-engine.yml` avec
`artifact-path: target/*.jar`, `packages: read` et `LE3_PACKAGES_READ_TOKEN` pour lire le Core, et
`release.yml` se comporte comme celui des trois plugins ci-dessus. Pas de `publish.yml` : aucun autre dépôt ne consomme
leurs paquets, donc `develop` se réaligne à la main après une release.

### `LE3-Editions`

`release.yml`, sur un tag `v<n>-*` ou à la main : zippe chaque dossier d'édition (`v6.zip`), calcule
les empreintes et attache le tout à une release. C'est l'archive à déposer dans
`plugins/LE3-Editions/` de chaque serveur.

---

## 3. Synchronisation `main` → `develop`

Sur `LE3-Plugin-Core`, un seul mécanisme : l'étape « Sync Develop with Main » de `publish.yml`,
qui ne s'exécute qu'**après** une publication réussie.

:::danger[`develop` du Core est écrasée à chaque publication]
`publish.yml` exécute `git reset --hard origin/main` puis `git push --force` sur `develop`.
Toute modification présente sur `develop` mais absente de `main` est **définitivement
perdue**. Ne laissez jamais de travail non fusionné vivre sur `develop` : créez une branche
`feat/`.
:::

Event, Minigames et Exploration avancent `develop` par un simple push de `main` (avance rapide) : si
`develop` a divergé, l'étape échoue au lieu d'écraser. Les applications web et les bots n'ont pas
de synchronisation automatique : après une release par commit de merge,
`git push origin origin/main:develop`. Le push utilise le jeton du workflow, aucun PAT.

---

## 4. Analyse de sécurité

`security.yml` exécute **Semgrep OSS** (jeux de règles `p/java` et `p/secrets`) et
**osv-scanner** sur l'arbre de dépendances Maven résolu, donc transitives comprises.

CodeQL n'est pas utilisé : le *code scanning* exige GitHub Advanced Security, indisponible sur un
dépôt privé en plan Free. `security.yml` n'existe que sur `LE3-Plugin-Core`.

Aucune action tierce n'est utilisée : Semgrep est installé via `pipx`, osv-scanner depuis son
binaire de release. Les résultats vont dans le résumé de job et dans un artefact conservé 30 jours.

:::warning[Les résultats n'apparaissent pas dans l'onglet Security]
L'onglet Security exige lui aussi Advanced Security. Les rapports SARIF et JSON ne sont lisibles
que dans le résumé du run et dans les artefacts. Personne ne sera notifié à votre place : il faut
ouvrir le run.
:::

Le scan hebdomadaire (`cron: '25 4 * * 5'`, vendredi 04h25 UTC) détecte les vulnérabilités
publiées après la fusion du code. Ni Semgrep ni osv-scanner ne font échouer le job (`|| true`) :
ils posent un `::warning::` quand ils trouvent quelque chose.

---

## 5. Modèle de branches et CI

| Branche | Ce que déclenche un push |
| :--- | :--- |
| `feat/*`, `fix/*` | rien (la CI part de la PR) |
| PR vers `develop`/`main` | `build-verify` ; sur le Core, `security` |
| `develop` | `build-verify` ; sur le Core, `deploy-dev` (artefact) et `security` |
| `main` | plugins : `publish` (GitHub Packages, puis remise à niveau de `develop`), `release` roulante, `security` sur le Core ; applications web : `deploy` si activé ; documentation : GitHub Pages |
| tag `v*` | `release` stable (Release GitHub + checksums) ; sur `LE3-Editions`, tag `v<n>-*` |

`build-verify.yml` ne tourne pas sur push `main` : un push direct sur `main` n'est vérifié par
rien.

:::danger[La CI ne bloque rien sur les dépôts privés]
Le plan GitHub Free ne permet **aucune protection de branche ni aucun ruleset** sur un dépôt
privé. Rien n'empêche techniquement de pousser sur `main`, de fusionner une PR rouge ou de forcer
un `push --force`. La CI affiche un état ; c'est la discipline qui l'applique. Seul
`LE3-Documentation`, public, dispose d'un ruleset.
:::

---

## 6. CI des applications web et des bots

Les trois applications et les deux bots appellent `node-engine.yml` depuis `LE3-Shared-Workflows` :

```yaml
jobs:
  verify:
    uses: 3LEvent/LE3-Shared-Workflows/.github/workflows/node-engine.yml@main
    permissions:
      contents: read
    secrets: inherit
```

Le moteur enchaîne `npm ci`, `npm run lint`, `npm test`, `npm run build`, puis publie un
rapport `npm audit`. Ses entrées : `node-version` (défaut `22`), `run-lint`, `run-tests`,
`run-audit`.

:::note[`npm audit` ne fait pas échouer le build]
Une alerte publiée pendant la nuit sur une dépendance transitive rendrait rouge une PR sans
rapport avec elle. C'est Dependabot qui ouvre le correctif ; cette étape rend l'état visible dans
le résumé et pose un `::warning::` s'il existe des alertes critiques ou hautes. Le lint et les
tests, eux, sont bloquants.
:::

Chaque dépôt TypeScript exécute une suite **Vitest** : le test de contrat du bus d'événements,
plus des tests unitaires ciblés (limiteur de débit, jeton Microsoft, calendrier, permissions,
selon le dépôt). Les plugins exécutent leurs tests JUnit (et ArchUnit) dans `java-engine.yml`.

### Déploiement

Les services Node sont réellement déployés par un script côté serveur, lancé par un cron toutes
les cinq minutes : il suit `main`, construit et redémarre ce qui a changé, puis vérifie la santé
du conteneur (pour les bots, qui n'exposent aucun port : conteneur stable depuis vingt secondes).
Le bot d'administration peut aussi le déclencher (`/deploy run`).

Chaque application web dispose en outre d'un `deploy.yml` qui, sur push vers `main`, appelle ce
même script par SSH. Le job est **inerte** tant que la variable de dépôt `DEPLOY_ENABLED` ne vaut
pas `true`.

---

## 7. Conventions applicables à tout workflow

1. **Actions épinglées par SHA de commit**, jamais par tag. Un tag est repointable à volonté par
   son propriétaire : `@v4` n'est pas une version, c'est une promesse. Le tag reste en commentaire
   pour la lisibilité.
2. **Bloc `permissions:` explicite et minimal.** Sans lui, le workflow hérite des permissions par
   défaut du dépôt. Seule exception : le moteur `java-engine.yml`, borné par ce que l'appelant
   accorde (§2).
3. **`concurrency` déclaré dans le workflow appelant**, pas dans le moteur : il doit porter sur la
   branche du dépôt appelant.
4. **Aucune action tierce**, aucun secret en dur. Les releases passent par le CLI `gh`.
5. **Cache de dépendances activé** (`cache: 'npm'`, `cache: maven`).
6. **Résumé de job systématique**, pour qu'un run se lise sans ouvrir les logs.

---

## 8. En cas d'échec

1. **Logs** : onglet **Actions** du dépôt, job concerné.
2. **Moteur introuvable** : si `build-verify` échoue en disant que le workflow réutilisable
   n'existe pas, vérifiez d'abord le réglage d'accès de `LE3-Shared-Workflows` (§1). L'erreur
   ressemble à un fichier manquant, pas à un refus de permission.
3. **Formatage Java** : `fmt-maven-plugin` reformate en phase `validate`. Un échec de build sur le
   style est presque toujours résolu par `mvn clean package` en local suivi d'un commit.
4. **Publication** : `publish.yml` requiert `packages: write`. Un `401` sur GitHub Packages est
   généralement un problème de `settings.xml` ou de permissions de workflow.
5. **Sync** : la resynchronisation de `develop` fait partie de `publish.yml`. Si elle échoue,
   la publication a réussi mais `develop` est restée en arrière : relancer le workflow.

---

### Prochaines étapes

* **[Gestion des secrets](./secrets-management)**
* **[Processus de Pull Request](../workflow/pull-request-process)**
* **[Déploiement et hébergement](./cloudflare-setup)**
