---
sidebar_position: 1
---

# Gestion des Secrets

Aucun secret ne doit apparaître en clair dans le code source ni dans un fichier commité.

---

## 1. Principes

* **Zéro persistance en dépôt** : y compris sur une branche privée, y compris dans un commit
  ultérieurement supprimé. L'historique Git conserve tout.
* **Injection au runtime** : les secrets arrivent par variables d'environnement, jamais par
  fichier versionné.
* **Moindre privilège** : une clé par usage, avec la portée minimale (la clé Pterodactyl est une
  clé *client*, pas *application*).
* **Échec explicite** : un secret manquant doit faire échouer le démarrage bruyamment, jamais
  dégrader silencieusement. Pas de valeur de repli codée en dur.

---

## 2. Nomenclature

Les variables suivent `LE3_[SERVICE]_[NOM]`. Six exceptions subsistent, toutes documentées avec
leur service : `REDIS_URL`, `TWITCH_CLIENT_ID` et `TWITCH_CLIENT_SECRET` (Live),
`DISCORD_ROLE_INSCRIT_ID` et `DISCORD_TEAM_ROLES_IDS` (Core),
`DISCORD_PREDICTION_WEBHOOK_URL` (Live).

---

## 3. Catalogue par service

### `LE3-Web-Main` - Core Web

| Variable | Criticité | Rôle |
| :--- | :--- | :--- |
| `LE3_MONGO_URI` | **bloquant** | MongoDB |
| `LE3_SESSION_SECRET` | **bloquant** | Session - identique au Live |
| `REDIS_URL` | **bloquant** | Sessions, bus, limitation de débit |
| `LE3_JWT_SECRET` | critique | Vérification JWT dans `protect` |
| `LE3_PLUGIN_SECRET` | **critique** | Secret partagé avec le plugin |
| `LE3_COOKIE_DOMAIN` | **bloquant en production** | Domaine du cookie |
| `LE3_MS_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | **bloquant** | OAuth Microsoft |
| `LE3_DISCORD_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | **bloquant** | OAuth Discord |
| `LE3_DISCORD_BOT_TOKEN`, `LE3_DISCORD_GUILD_ID` | critique | Attribution de rôles |
| `DISCORD_ROLE_INSCRIT_ID`, `DISCORD_TEAM_ROLES_IDS` | config | Identifiants de rôles |
| `LE3_TWITCH_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | **bloquant** | OAuth Twitch |
| `LE3_LOCAL_AUTH_ENABLED` | config | `true` monte les routes locales d'inscription et de connexion |

### `LE3-Web-Live` - Live Web

| Variable | Criticité | Rôle |
| :--- | :--- | :--- |
| `LE3_MONGO_URI` | **bloquant** | MongoDB |
| `LE3_SESSION_SECRET` | **bloquant** | Session - **identique au Core** |
| `REDIS_URL` | **bloquant** | Sessions, bus, cache du classement, calendrier |
| `LE3_COOKIE_DOMAIN` | **bloquant en production** | Domaine du cookie |
| `TWITCH_CLIENT_ID` / `TWITCH_CLIENT_SECRET` | critique | API Helix |
| `DISCORD_PREDICTION_WEBHOOK_URL` | critique | Webhook des pronostics |

Le Live n'utilise **pas** de JWT : son middleware `protect` est purement basé sur la session
partagée. Aucun `LE3_JWT_SECRET` n'y est lu.

### `LE3-Web-Panel` - Staff Panel

| Variable | Criticité | Rôle |
| :--- | :--- | :--- |
| `LE3_MONGO_URI` | **bloquant** | MongoDB du panel |
| `LE3_SESSION_SECRET` | **bloquant** | Session isolée |
| `REDIS_URL` | **bloquant** | Bus **partagé** avec tous les services |
| `LE3_AUTHENTIK_ISSUER` / `_CLIENT_ID` / `_CLIENT_SECRET` / `_REDIRECT_URI` | **critique** | SSO (`_REDIRECT_URI` bloquant) |
| `LE3_BOOTSTRAP_SUPER_ADMIN` | **temporaire** | Amorçage - à vider après usage |
| `LE3_DEV_AUTH_BYPASS` | **danger** | Doit rester `false` en production |
| `LE3_DISCORD_CLIENT_ID` / `_SECRET` / `_REDIRECT_URI` | critique | Liaison Discord |
| `LE3_PLUGIN_MYSQL_HOST` / `_PORT` / `_DATABASE` / `_USER` / `_PASSWORD` | **critique** | Base du plugin |
| `LE3_PTERODACTYL_URL` / `_API_KEY` / `_SERVER_ID` | critique | Clé **client** `ptlc_…` |
| `LE3_PANEL_URL` | **bloquant** | URL publique |
| `LE3_ACHIEVEMENTS_CONFIG_PATH`, `LE3_PANEL_ALLOWED_ORIGIN`, `LE3_AUTHENTIK_POST_LOGOUT_REDIRECT_URI`, `LE3_AUTHENTIK_SCOPES`, `LE3_PTERODACTYL_*_INTERVAL_MS`, `LE3_PTERODACTYL_RAM_MAX_MB` | config | |

:::warning[Onze de ces clés sont modifiables depuis le CMS du panel, en développement seulement]
`PATCH /api/cms/env` écrit `LE3_DISCORD_*`, `LE3_PLUGIN_MYSQL_*` et `LE3_PTERODACTYL_*` dans le
`.env` local. **En production, l'écriture est refusée** : les valeurs vivent
dans Infisical, un `.env` écrit par le panel disparaîtrait au redémarrage suivant. Le formulaire
est alors en lecture seule, et les trois secrets (`LE3_DISCORD_CLIENT_SECRET`,
`LE3_PLUGIN_MYSQL_PASSWORD`, `LE3_PTERODACTYL_API_KEY`) ne sont jamais renvoyés au navigateur,
seulement leur présence. Les clés `LE3_AUTHENTIK_*` en sont volontairement exclues : une faute de
frappe sur l'issuer verrouillerait tout le monde hors du panel, sans possibilité de correction par
l'interface.
:::

### `LE3-Discord-Bot`

| Variable | Criticité | Rôle |
| :--- | :--- | :--- |
| `LE3_DISCORD_BOT_TOKEN`, `LE3_DISCORD_CLIENT_ID`, `LE3_DISCORD_GUILD_ID` | **bloquant** | Bot joueurs |
| `LE3_BOT_MONGO_URI` | **bloquant** | Base du bot, distincte de celle du site |
| `LE3_MONGO_URI` | **bloquant** | Base du site, lue et écrite de façon ciblée |
| `LE3_BOT_STATUS`, `LE3_BOT_ACTIVITY`, `LE3_BOT_ACTIVITY_TYPE`, `LE3_BOT_STREAM_URL` | config | Présence affichée |

### `LE3-Discord-Admin`

| Variable | Criticité | Rôle |
| :--- | :--- | :--- |
| `LE3_ADMIN_BOT_TOKEN`, `LE3_ADMIN_CLIENT_ID`, `LE3_DISCORD_GUILD_ID` | **bloquant** | Bot staff |
| `LE3_ADMIN_MONGO_URI`, `LE3_PANEL_MONGO_URI`, `LE3_MONGO_URI` | **bloquant** | Sa base, celle du panel, celle du site ; trois valeurs distinctes |
| `REDIS_URL` | **bloquant** | Bus, maintenance, calendrier, annonces de déploiement |
| `LE3_PTERODACTYL_URL` / `_API_KEY` / `_SERVER_ID` | critique | `/mc status`, `/mc restart` |
| `LE3_AUTHENTIK_ISSUER`, `LE3_AUTHENTIK_ADMIN_TOKEN`, `LE3_AUTHENTIK_ENROLLMENT_FLOW` | critique | `/staff invite` |
| `LE3_DEPLOY_SSH_HOST` / `_USER` / `_KEY` / `_HOST_KEY` | **critique** | `/deploy`, clé contrainte à une commande côté serveur |

### `LE3-Plugin-Core`

`config.yml` porte trois groupes de valeurs sensibles :

| Clé | Criticité | Rôle |
| :--- | :--- | :--- |
| `database.host` / `port` / `database` / `username` / `password` | **critique** | MySQL du plugin, la même base que l'éditeur du Panel |
| `api.secret` | **critique** | Doit valoir exactement `LE3_PLUGIN_SECRET` côté Core |
| `redis.uri` (ou `redis.password`) | **critique** | Doit valoir exactement `REDIS_URL` des trois applications web |

:::danger[`config.yml` est versionné et embarqué dans chaque JAR publié]
Les valeurs livrées dans le dépôt sont vides, et **doivent le rester**. Un identifiant commité ici
se retrouverait dans un paquet GitHub, où le supprimer ne le révoque pas.
:::

Le plugin refuse de démarrer si `database.database`, `database.username` ou `database.password`
sont absents : il n'existe aucun repli silencieux.

---

## 4. Trois secrets à ne jamais désynchroniser

| Secret | Doit être identique entre |
| :--- | :--- |
| `LE3_SESSION_SECRET` | `LE3-Web-Main` et `LE3-Web-Live` |
| `LE3_PLUGIN_SECRET` ↔ `api.secret` | Core et plugin |
| `REDIS_URL` ↔ `redis.uri` | Main, Live, Panel, Discord-Admin et le plugin Core (bus et cache communs) |

:::danger[Une divergence ne provoque aucune erreur au démarrage]
Elle se manifeste plus tard, et ailleurs : des joueurs déconnectés en changeant de sous-domaine,
une synchronisation d'équipes en `401`, ou un panel qui n'affiche plus rien en temps réel. C'est
précisément pour cette raison que ces trois valeurs vivent dans un projet Infisical dédié,
`le3-shared`.
:::

---

## 5. Infisical

Les secrets applicatifs vivent dans **Infisical** (`vault.3levent.fr`) : un projet par
application, plus `le3-shared` pour les trois valeurs ci-dessus.

Les conteneurs les récupèrent au démarrage par le réseau Docker interne : aucun identifiant
Infisical ne transite par GitHub.

Runbook complet de mise en place et procédure de bascule des conteneurs : documents
`docs/infisical-setup.md` et `docs/deploy-infisical.md` du workspace.

:::note[Suivi des rotations]
L'état des rotations de secrets est tenu dans un registre interne, hors de cette documentation
publique.
:::

---

## 6. Développement local

1. Copier `.env.example` en `.env`. Les trois applications web en fournissent un, à jour et
   commenté.
2. Renseigner des valeurs de **test**, jamais celles de production.
3. Vérifier que `.env` est bien ignoré par Git avant tout commit.

Toute nouvelle variable est ajoutée au `.env.example` avec une **valeur vide**.

---

## 7. Implémentation

### Node.js

```ts
const MONGO_URI = process.env.LE3_MONGO_URI;
if (!MONGO_URI) {
    throw new Error('[CRITICAL] Missing LE3_MONGO_URI in environment variables.');
}
```

En développement, `.env` est chargé par `tsx --env-file=.env` (`npm run dev`) ou
`node --env-file=.env` (`npm start`). En production, il n'y a pas de `.env` : les variables sont
injectées dans le processus par le CLI Infisical au lancement du conteneur. Les applications web
lisent leurs variables obligatoires par `requireEnv` (`utils/env.ts`).

### Java

Le plugin lit ses identifiants depuis `config.yml`, fichier **versionné** et embarqué dans chaque
JAR publié. La valeur livrée dans le dépôt est vide, et
`DatabaseManager` lève une `IllegalStateException` si elle le reste au démarrage :

```java
if (isBlank(dbName) || isBlank(username) || isBlank(password)) {
    throw new IllegalStateException(
        "database.database, database.username and database.password must all be set in config.yml.");
}
```

---

## 8. GitHub Secrets

**Aucun secret d'organisation.** Un seul secret de dépôt, dans cinq plugins :

| Secret | Dépôts | Usage |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | tous | Fourni automatiquement, publication sur GitHub Packages |
| `LE3_PACKAGES_READ_TOKEN` | `LE3-Plugin-Event`, `LE3-Plugin-Minigames`, `LE3-Plugin-Exploration`, `LE3-Plugin-Effects`, `LE3-Plugin-Cosmetics` | Jeton personnel en lecture des paquets, pour résoudre les artefacts des autres plugins : dans `build-verify.yml` (lu par `java-engine.yml` via `secrets: inherit`), `release.yml` et, pour les trois premiers, `publish.yml` |

Sur le plan Free, un secret d'organisation n'est pas transmis aux dépôts privés : le jeton est
donc déclaré dépôt par dépôt. Le jeton du workflow ne suffit pas, même avec `packages: read` : un
paquet Maven de GitHub est lié à son dépôt, et le jeton d'un autre dépôt reçoit une 404. Les
exécutions déclenchées par Dependabot ne lisent que les secrets Dependabot : le même jeton y est
posé une seconde fois (`gh secret set LE3_PACKAGES_READ_TOKEN --app dependabot`), sans quoi la CI
des PR Dependabot échoue sur le paquet du Core.

Les workflows s'exécutent avec des permissions restreintes, élargies explicitement au cas par
cas (`contents: write`, `packages: write`).

---

## 9. Ne jamais coder un secret en dur

Une valeur de repli littérale, par exemple :

```ts
secret: SESSION_SECRET || 'une_constante_committee'
```

laisse l'application démarrer sans la variable et signer tous les cookies avec une constante
lisible dans le dépôt : quiconque a accès au code forge une session pour n'importe quel compte, y
compris `super-admin` sur le panel, ce qui contourne entièrement Authentik. Les applications
refusent de démarrer sans `LE3_SESSION_SECRET`, conformément au principe d'**échec explicite** du
§1.

---

## 10. Procédure en cas de fuite

1. **Révoquer immédiatement** : régénérer le jeton, le mot de passe ou la clé. C'est la seule
   étape qui compte vraiment : purger l'historique Git ne fait rien si la valeur reste valide.
2. **Mettre à jour** la valeur dans Infisical, puis redémarrer les conteneurs concernés : aucun
   `.env` applicatif ne subsiste sur le serveur, les conteneurs relisent le coffre au démarrage.
3. **Auditer** les accès sur la période d'exposition (logs MongoDB, MySQL, Discord, Twitch).
4. **Nettoyer l'historique** si nécessaire, avec `git filter-repo` ou `bfg-repo-cleaner`, après
   avoir prévenu tous les contributeurs, car cela réécrit les hachages.
5. **Documenter** l'incident et la date de rotation dans le registre interne des rotations.

---

### Prochaines étapes

* **[CI/CD (GitHub Actions)](./github-actions)**
* **[Authentification et sessions](../architecture/authentication)**
