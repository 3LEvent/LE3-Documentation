---
sidebar_position: 4
---

# Authentification et Sessions

L'écosystème utilise **deux domaines d'authentification totalement séparés** : les joueurs d'un
côté, le staff de l'autre. Ils ne partagent ni base de comptes, ni cookie, ni préfixe de session.

| | Joueurs (Core + Live) | Staff (Panel) |
| :--- | :--- | :--- |
| Fournisseur | Microsoft, Discord, Twitch (compte local désactivé par défaut) | **Authentik** (OIDC) |
| Base de comptes | `users` (MongoDB Core) | `staffusers` (MongoDB Panel) |
| Cookie | `3levent.sid` sur `.3levent.fr` | `le3panel.sid` |
| Préfixe Redis | `le3:sess:` | `le3panel:sess:` |
| Durée | 7 jours, glissante | 8 heures, glissante |
| Mots de passe stockés | oui (`bcryptjs`) si pas d'OAuth | **jamais** |
| Autorisation | rôle (`authorize`) | permissions (`requirePermission`) |

---

## 1. Session partagée Core ↔ Live

Le Core et le Live utilisent **la même session** : mêmes `secret`, même nom de cookie
`3levent.sid`, même préfixe Redis `le3:sess:`, cookie posé sur le domaine
`LE3_COOKIE_DOMAIN` (`.3levent.fr`). Un joueur connecté sur `3levent.fr` est donc authentifié sur
`live.3levent.fr` sans redirection. En production, `LE3_COOKIE_DOMAIN` est obligatoire
(`requireEnvInProduction`) : sans lui, le service refuse de démarrer.

```ts
rolling: true,
store: new RedisStore({ client: redisClient, prefix: 'le3:sess:', ttl: 60 * 60 * 24 * 7 }),
cookie: {
    ...(COOKIE_DOMAIN ? { domain: COOKIE_DOMAIN } : {}),
    httpOnly: true,
    secure: isProduction,
    sameSite: 'lax',
    maxAge: 1000 * 60 * 60 * 24 * 7
}
```

:::danger[Ces trois valeurs sont solidaires]
`LE3_SESSION_SECRET`, le nom du cookie et le préfixe Redis doivent être **identiques** dans
`LE3-Web-Main` et `LE3-Web-Live`. Toute divergence déconnecte silencieusement les joueurs en
passant d'un sous-domaine à l'autre, sans la moindre erreur au démarrage.
:::

À la déconnexion et à la suppression du compte, Main efface le cookie avec les attributs de sa
pose (`clearSessionCookie`, `backend/utils/session-cookie.ts` : domaine `LE3_COOKIE_DOMAIN`, chemin
`/`). Un `clearCookie` sans le même domaine viserait un autre cookie : le navigateur garderait le
vrai, et le joueur resterait connecté côté navigateur jusqu'à expiration.

Un middleware d'hydratation recopie `req.session.user` dans `req.user` sur chaque requête, de sorte
que les contrôleurs n'aient jamais à connaître la mécanique de session.

:::info[Pas de session partagée en développement]
En local, le cookie n'a pas de domaine (`domain: undefined`) : `localhost:3000` et
`localhost:3001` ne partagent donc pas la session. C'est attendu ; le partage se teste en
pré-production, sur un domaine parent commun.
:::

---

## 2. Authentification des joueurs (Core)

### Fournisseurs

| Route | Rôle |
| :--- | :--- |
| `GET /api/auth/microsoft/login` · `/callback` | **Connexion principale** : `id_token` Microsoft vérifié (`verifyMicrosoftIdToken`), puis chaîne Xbox Live → XSTS → profil Minecraft. Prouve la possession du compte et fournit `mc_uuid` / `mc_ign`. |
| `GET /api/auth/discord/login` · `/callback` | Liaison Discord (session requise) |
| `GET /api/auth/twitch/login` · `/callback` | Liaison Twitch (session requise) |
| `DELETE /api/auth/discord/unlink` · `/twitch/unlink` | Déliaison |
| `GET /api/auth/me` · `/logout` | Session courante (session requise), déconnexion |

Le portail d'inscription (`/api/portal`, session requise) rejoue ses propres flux Discord et
Microsoft (`/auth/discord/*`, `/auth/microsoft/*`), expose `GET /me` et `POST /signup`, et ajoute un
mécanisme d'**OTP** (`POST /api/portal/otp/create`, 5 codes par membre et par 10 minutes) stocké
haché dans `verifications`, avec date d'expiration et `used_at`.

`POST /api/users/register` et `POST /api/users/login` (mot de passe `bcryptjs`) ne sont montées
que si `LE3_LOCAL_AUTH_ENABLED=true` : aucune page ne les appelle. Elles sont alors limitées
(inscription 5 par heure et par IP ; connexion 20 par 15 minutes et par IP, 10 par compte), avec
un `429` au-delà. Dans `users`, `password` n'est requis que si aucun fournisseur OAuth n'est lié.

### Middleware

* `requireAuth` (`utils/helpers.ts`) : garde simple basée sur la session.
* `protect` (`middleware/auth.ts`) : garde **hybride**. Elle accepte la session, et à défaut un
  `Authorization: Bearer <jwt>` vérifié avec `LE3_JWT_SECRET`.
* `authorize('STAFF', 'ADMIN')` : contrôle de rôle, renvoie `403` avec la liste des rôles requis.

Le gating des pages HTML est fait dans `server.ts` : `/admin` exige un rôle `STAFF` ou `ADMIN`,
`/forum/create` exige une session, `/login` redirige vers `/profile` si déjà connecté.

Côté Live, `protect` protège les deux routes de pronostic ; le classement et le statut de partie
sont publics.

---

## 3. Authentification du staff (Panel, Authentik)

Le panel **ne stocke aucun mot de passe**. Toute l'authentification est déléguée à l'instance
Authentik auto-hébergée (`sso.3levent.fr`) en **OpenID Connect, Authorization Code + PKCE S256**.

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant P as Panel
    participant A as Authentik

    N->>P: GET /api/auth/login
    P->>P: state + nonce + code_verifier (PKCE S256)
    P->>A: redirection /authorize
    A->>N: authentification
    N->>P: GET /api/auth/callback?code&state
    P->>P: vérifie state, nonce, PKCE
    P->>A: POST /token (code + code_verifier)
    A-->>P: tokens
    P->>A: GET /userinfo
    A-->>P: sub, preferred_username, email, groups
    P->>P: upsert staffuser (ACTIVE, aucun rôle)
    P->>N: session le3panel.sid → /dashboard.html
```

Les endpoints ne sont pas codés en dur : ils sont résolus depuis
`<issuer>/.well-known/openid-configuration`. L'issuer doit se terminer par un slash.

Routes complètes : `GET /api/auth/login`, `/callback`, `/dev-login`, `/me`, `/profile`,
`POST /logout`, plus la liaison Discord facultative (`GET /discord/link`,
`/discord/link/callback`, `DELETE /link/discord`). Discord sert **uniquement** à la liaison de
compte depuis le profil, jamais à la connexion.

### Création de compte et attribution des droits

À la première connexion, le compte est créé avec le statut `ACTIVE` et **aucun rôle**, donc aucune
permission : le membre ne voit que sa page de profil. Un administrateur lui attribue ensuite un
rôle depuis la page IAM.

Quand `registrations_open` vaut `false` dans `siteconfigs`, un membre inconnu est refusé au lieu
d'être créé.

L'identité (pseudo, nom affiché, e-mail, groupes) appartient à Authentik et est **resynchronisée à
chaque connexion** : elle est en lecture seule dans le panel. La déconnexion ferme aussi la session
Authentik (*RP-initiated logout*).

`requireAuth` relit le compte en base toutes les 30 s (`SESSION_PERMISSIONS_TTL_MS`) : un membre
rétrogradé ou désactivé perd ses droits en quelques secondes, et un compte supprimé ou
`DISABLED` voit sa session détruite.

:::warning[Couper un accès ne se fait pas qu'en supprimant le compte]
Désactiver le membre (statut `DISABLED`) ou lui retirer son rôle suffit à bloquer le panel. Le
**supprimer** ne suffit pas : tant qu'il reste attaché à l'application côté Authentik, une
reconnexion recrée un compte, sans rôle. Retirez-le des deux côtés.
:::

### Amorçage du premier administrateur

Sur une base neuve, personne n'a de rôle, donc personne ne peut en attribuer.
`LE3_BOOTSTRAP_SUPER_ADMIN` (pseudos ou e-mails Authentik séparés par des virgules) promeut ces
comptes `super-admin` **tant qu'ils n'ont aucun rôle**. Videz la variable une fois les vrais
administrateurs en place.

### Bypass de développement

`GET /api/auth/dev-login` ouvre une session `SUPER_ADMIN` locale sans Authentik. Il exige les
**deux** conditions simultanément : `NODE_ENV !== 'production'` **et** `LE3_DEV_AUTH_BYPASS=true`.

### Migration depuis l'authentification locale

À faire **une seule fois** sur une base qui contenait des comptes avec mot de passe. Mongoose crée
les index manquants au démarrage mais ne supprime jamais les obsolètes : l'ancien index
`username_1` reste `unique` et fait échouer la création du compte SSO en `E11000`, la connexion
renvoyant alors `?error=account_conflict`.

```js
// mongosh sur la base du panel
db.staffusers.deleteMany({ authentik_sub: { $exists: false } });
db.staffusers.dropIndex('username_1');
db.staffusers.dropIndex('email_1');
```

Puis redémarrer le service. `panelroles` et `siteconfigs` ne sont pas concernés : les rôles sont
conservés.

---

## 4. Modèle d'autorisation du Panel (RBAC)

Le panel ne raisonne pas en rôles Discord ni en groupes Authentik : les rôles sont des entités
propres au panel.

```text
Groupes d'accès (interface admin)  →  Permissions (appliquées par le code)  →  Rôle → Membre
```

### Permissions internes

`VIEW_DASHBOARD`, `VIEW_LOGS`, `MANAGE_ACHIEVEMENTS`, `MANAGE_DATABASE`, `MANAGE_CMS`,
`MANAGE_CALENDAR`, `MANAGE_IAM`, `SUPER_ADMIN`.

Elles ne sont **pas** exposées dans l'interface : elles sont dérivées des groupes d'accès.

:::info[Chaque permission est appliquée par au moins une route]
Aucune permission n'est déclarée sans route qui la vérifie : un groupe qui accorderait une
permission inerte promettrait un contrôle d'accès inexistant. Les outils externes sont filtrés par
le champ `required_roles` des liens de ressources.
:::

### Groupes d'accès (`ACCESS_GROUP_CATALOGUE`)

| Groupe | Libellé | Permissions accordées |
| :--- | :--- | :--- |
| `MONITORING` | Monitoring & Serveur | `VIEW_DASHBOARD`, `VIEW_LOGS` |
| `IN_GAME` | Gestion In-Game | `MANAGE_ACHIEVEMENTS` |
| `DATABASE` | Base de données | `MANAGE_DATABASE` |
| `SITE_CONFIG` | Configuration du site | `MANAGE_CMS` |
| `CALENDAR` | Calendrier | `MANAGE_CALENDAR` |
| `ADMINISTRATION` | Administration (IAM) | `MANAGE_IAM` |
| `SUPER_ADMIN` | Super Admin | `SUPER_ADMIN` (accès total) |

`permissionsForGroups()` développe les groupes en permissions ; le résultat est **caché** sur le
rôle (`panelroles.permissions`) puis sur le membre (`staffusers.permissions`), afin que le
middleware et la session n'aient aucune jointure à faire.

### Application

```ts
router.get('/tables', requireAuth, requirePermission('MANAGE_DATABASE'), listTables);
```

`requirePermission` accorde l'accès si le membre possède **au moins une** des permissions
demandées, ou `SUPER_ADMIN`. Un `403` renvoie explicitement la liste des permissions attendues.

### Hiérarchie IAM

`MANAGE_IAM` ne suffit pas à tout faire (`services/iam-hierarchy.ts`) :

1. **Priorité** : on n'agit que sur un membre ou un rôle de priorité strictement inférieure à la
   sienne. À égalité, rien : deux administrateurs ne se révoquent pas, personne ne modifie son
   propre rôle.
2. **Pas d'amplification** : on n'accorde pas un groupe d'accès qu'on ne détient pas soi-même.
   Sans cette règle, créer un rôle bas portant `SUPER_ADMIN` contournerait la priorité.

### Défense en profondeur

1. **Pages** : les routes HTML privées sont déclarées **avant** `express.static`, pour qu'un
   fichier HTML privé ne puisse jamais être servi à un visiteur non authentifié.
2. **Navigation** : le frontend masque les onglets auxquels le membre n'a pas droit. Confort,
   pas sécurité.
3. **API** : chaque route re-vérifie la permission côté serveur. C'est la seule barrière qui
   compte.

---

### Prochaines étapes

* **[Staff Panel](../projects/staff-panel)**
* **[Gestion des secrets](../infrastructure/secrets-management)**
* **[Protocoles de communication](./communication-protocol)**
