---
sidebar_position: 3
---

# Bibliothèque de Snippets

Modèles extraits du code réellement déployé. Copiez ces structures plutôt que d'inventer les
vôtres : elles portent des décisions déjà prises (format de réponse, sécurité, asynchronisme).

---

## 1. Backend TypeScript

### Réponse API standard

Sur Main, chaque contrôleur définit ce helper en haut de fichier ; le Panel l'importe de
`utils/helpers.ts`, le Live a son équivalent `createResponse`. Le format est un contrat public.

```ts
const sendResponse = (
    res: Response,
    statusCode: number,
    data: unknown = null,
    error: string | null = null
): void => {
    res.status(statusCode).json({
        success: statusCode < 400,
        timestamp: new Date().toISOString(),
        data,
        error: error ? { message: error, code: statusCode } : null
    });
};
```

### Squelette de contrôleur

```ts
/**
 * Endpoint: GET /api/<domaine>/<ressource>
 * Description: ...
 * Security: ...
 */
export const getResource = async (req: Request, res: Response, next: NextFunction): Promise<void> => {
    try {
        // 1. Sécurité / validation des entrées
        // 2. Accès aux données (Mongoose, MySQL…)
        const data = await Model.find().lean();

        // 3. Réponse
        sendResponse(res, 200, data);
    } catch (error) {
        console.error('[LE3-API] Critical Error while fetching resource:', error);
        next(error);   // délègue au gestionnaire d'erreurs global
    }
};
```

### Route avec permission (Panel)

```ts
import { requireAuth, requirePermission } from '../middleware/auth.js';

router.get('/tables', requireAuth, requirePermission('MANAGE_DATABASE'), dbEditorCtrl.listTables);

// Protection d'un routeur entier
router.use(requireAuth, requirePermission('MANAGE_IAM'));
```

### Route avec rôle (Core)

```ts
import { requireAuth } from '../utils/helpers.js';
import { authorize } from '../middleware/auth.js';

router.get('/stats', requireAuth, authorize('STAFF', 'ADMIN'), adminCtrl.getDashboardStats);
```


### Authentification par secret partagé

```ts
import { secureCompare } from '../utils/secure-compare.js';

const isPluginAuthenticated = (req: Request): boolean => {
    const pluginSecret = req.headers['x-plugin-secret'];
    const expectedSecret = process.env.LE3_PLUGIN_SECRET;
    return typeof pluginSecret === 'string'
        && typeof expectedSecret === 'string'
        && secureCompare(pluginSecret, expectedSecret);
};
```

`secureCompare` effectue une comparaison à **temps constant**. Un `===` sur un jeton laisse fuiter
sa longueur et son préfixe par mesure du temps de réponse.

---

## 2. Bus d'événements

### Publier

```ts
import { createEcosystemEvent, EventTypes } from '../events/ecosystem-event.js';

const bus = req.app.locals.eventBus;

if (bus) {
    void bus.publish(createEcosystemEvent({
        // Constante typée, jamais une chaîne littérale : une faute de frappe
        // produit un événement que personne ne recevra, sans aucune erreur.
        type: EventTypes.TEAM_SNAPSHOT_PUBLISHED,
        aggregate: { type: 'plugin-sync', id: 'teams' },
        payload: { teams: payload },
        source: {
            service: 'core-web',
            instanceId: process.env.HOSTNAME || 'core'
        }
    })).catch((error) => {
        console.error('[LE3-BUS] Failed to publish team snapshot event:', error);
    });
}
```

Quatre règles visibles dans ce fragment : la publication ne bloque pas la réponse HTTP (`void` +
`.catch`), le bus peut être absent (on teste), le type vient de `EventTypes`, et l'enveloppe passe
**toujours** par `createEcosystemEvent`.

### Consommer

```ts
import { EventTypes, type EcosystemEventEnvelope } from '../events/ecosystem-event.js';

export const startMyConsumer = async (bus: RedisEventBus): Promise<void> => {
    await bus.subscribe(async (event: EcosystemEventEnvelope) => {
        try {
            switch (event.type) {
                case EventTypes.TEAM_POINTS_UPDATED:
                    await handleTeamPointsUpdated(event.payload as PluginTeamPointsPayload);
                    break;
                default:
                    // Type inconnu : ignoré volontairement, pour que d'autres
                    // producteurs puissent être ajoutés sans toucher ce fichier.
                    break;
            }
        } catch (error) {
            console.error(`[LE3-BUS] Failed to handle ${event.type}:`, error);
        }
    });
};
```

### Projection idempotente

```ts
await LiveTeamState.updateOne(
    { slot_key: payload.slotKey.toLowerCase() },
    {
        $set: { points: payload.points },
        $setOnInsert: { name: payload.slotKey }
    },
    { upsert: true }
);
```

Un événement rejoué doit produire le même état. `$set` pour ce que l'événement fait autorité,
`$setOnInsert` pour les valeurs de création uniquement.

---

## 3. Modèle Mongoose

```ts
import { Schema, model } from 'mongoose';
import type { Types, HydratedDocument, InferSchemaType } from 'mongoose';

const TeamCacheSchema = new Schema({
    slot_key: { type: String, required: true, unique: true, index: true },
    name: { type: String, required: true },
    points: { type: Number, default: 0 },
    member_count: { type: Number, default: 0 }
}, {
    timestamps: true,
    toJSON: { virtuals: true },
    toObject: { virtuals: true }
});

TeamCacheSchema.virtual('id').get(function () {
    return this._id.toHexString();
});

export type ITeamCache = InferSchemaType<typeof TeamCacheSchema> & { _id: Types.ObjectId };
export type TeamCacheDocument = HydratedDocument<ITeamCache>;

export const TeamCache = model<ITeamCache>('TeamCache', TeamCacheSchema);
```

Le type est **dérivé** du schéma avec `InferSchemaType` : une interface écrite à la main finit
toujours par diverger.

### Journal borné (capped)

```ts
}, {
    capped: { size: 25 * 1024 * 1024, max: 50_000 },
    timestamps: { createdAt: true, updatedAt: false }
});
```

Empreinte disque bornée, sans tâche de purge.

---

## 4. Frontend TypeScript

### Appel API avec session

```ts
export const apiFetch = async <T>(url: string, options: RequestInit = {}): Promise<StandardResponse<T>> => {
    const response = await fetch(url, {
        credentials: 'include',        // indispensable : cookie de session
        headers: { 'Content-Type': 'application/json', ...options.headers },
        ...options
    });
    return response.json() as Promise<StandardResponse<T>>;
};
```

### Avatar joueur avec repli

```ts
const MC_HEAD_ENDPOINT = 'https://minotar.net/helm';
export const STEVE_HEAD_URL = `${MC_HEAD_ENDPOINT}/MHF_Steve/100.png`;

export const getUserAvatarURL = (user: BaseUser | null): string => {
    if (user && user.mc_uuid) {
        return `${MC_HEAD_ENDPOINT}/${user.mc_uuid}/100.png`;
    }
    return STEVE_HEAD_URL;
};
```

Le repli est doublé côté HTML par un `onerror` qui se désarme lui-même
(`this.onerror=null;this.src='...'`) : `minotar.net` répond 404 sur un profil inconnu, et le
désarmement évite une boucle si la tête de repli échoue à son tour.

:::warning Le rendu doit échouer bruyamment

Le service précédent, `mc-heads.net`, a été abandonné le 2026-09-17 : il s'était mis à répondre
`200` avec une tête Steve pour **tous** les profils, skin ou pas. La réponse restant un PNG
valide, l'`onerror` ne se déclenchait jamais et tous les avatars du site sont devenus Steve sans
la moindre erreur. Avant de changer de service de rendu, vérifier qu'il répond bien `404` sur un
profil inconnu, plutôt qu'une image par défaut.

:::

---

## 5. Java / Paper

### Écriture SQL asynchrone avec relecture

`DatabaseManager.modifyTeamPointsAsync()` du Core : l'écriture et la relecture du total dans la
même tâche asynchrone, parce que deux serveurs écrivent la même colonne.

```java
public void modifyTeamPointsAsync(
    @NotNull String teamId, int pointsDelta, @NotNull IntConsumer onTotal) {
  var update = "UPDATE teams SET points = points + ? WHERE id = ?";
  var select = "SELECT points FROM teams WHERE id = ?";
  runAsync(() -> {
    try (var conn = getConnection()) {
      try (var stmt = conn.prepareStatement(update)) {
        stmt.setInt(1, pointsDelta);
        stmt.setString(2, teamId);
        stmt.executeUpdate();
      }
      try (var stmt = conn.prepareStatement(select)) {
        stmt.setString(1, teamId);
        try (var rs = stmt.executeQuery()) {
          if (rs.next()) onTotal.accept(rs.getInt("points"));
        }
      }
    } catch (SQLException e) {
      // Pas de rappel : publier un total que personne n'a écrit serait pire que se taire.
      StyledLogger.error("[Database] Failed to modify points for slot {0}.", teamId);
    }
  });
}
```

### Utiliser le Core depuis un autre plugin

```java
var registration = Bukkit.getServicesManager().getRegistration(LE3Core.class);
if (registration == null || registration.getProvider().apiMajor() != LE3Core.API_MAJOR) {
  // refuser de démarrer : Core absent ou API incompatible
}
LE3Core core = registration.getProvider();

// Crédit idempotent : un rejeu sous la même clé ne crédite rien et renvoie le total.
core.points()
    .award("minigame:" + matchId, slotKey, points, "Frost Fall, 1re place", "LE3MinigamesPlugin")
    .whenComplete((total, error) -> { /* hors thread principal */ });
```

`Points.award` renvoie un `CompletableFuture<Integer>` qui échoue (`IllegalArgumentException`,
erreur SQL) au lieu de se taire : un `CompletableFuture` qui ne se complète jamais gèle l'appelant.

### Upsert MySQL

```java
var sql = "INSERT INTO core_settings (setting_key, setting_value) VALUES (?, ?)"
        + " ON DUPLICATE KEY UPDATE setting_value = VALUES(setting_value)";
```

MySQL est le seul backend des plugins.

### Opération Redis tolérante à la panne

```java
// `execute` renvoie un Optional vide si Redis est injoignable : un cache manquant
// est une absence de donnée, jamais une erreur à propager.
public Optional<Map<String, Integer>> getTeamProgress(@NotNull String teamId) {
    return redis.execute(jedis -> jedis.hgetAll(progressKey(teamId)))
            .filter(entries -> !entries.isEmpty())
            .map(this::parseProgress);
}
```

Toute méthode de `RedisCache` est réseau : elle s'appelle **hors du thread principal**, exactement
comme une requête SQL.

### Publier un événement depuis le plugin

```java
var eventBus = plugin.getEventBus();
if (eventBus == null) return;   // Redis désactivé : le reste du code doit continuer à marcher

var payload = new JsonObject();
payload.addProperty("slotKey", teamId);
payload.addProperty("points", points);

// Constante de EcosystemEvent.Types, jamais une chaîne littérale.
// publish() est asynchrone et ne lève jamais : une panne du bus n'interrompt pas le jeu.
eventBus.publish(EcosystemEvent.Types.TEAM_POINTS_UPDATED, "team", teamId, payload);
```

Depuis un autre plugin, même appel par `core.bus().publish(...)` : l'enveloppe porte l'identité
du serveur (`general.instance_id`).

### Réagir à un événement du bus

```java
eventBus.on(EcosystemEvent.Types.TEAM_SNAPSHOT_PUBLISHED, (source, payload) -> {
    // Le handler est rappelé sur le thread principal : l'API Bukkit est utilisable ici.
    if (teamManager.wasSyncRequestedRecently()) return;   // notre propre écho
    teamManager.syncTeamsFromSite();
});
// `source` (EventSource) dit qui a publié : source.isSiblingPlugin(instanceId) reconnaît
// l'autre serveur du plugin. Les échos de cette instance n'arrivent jamais jusqu'ici.

eventBus.start();   // à appeler après avoir enregistré tous les handlers
```

### Appel HTTP vers l'API du site

```java
// TeamManager.fetchRosterFromSite(), appelé hors du thread principal par syncTeamsFromSite().
// Aucune valeur par défaut : api.sync_url et api.secret sont validés au démarrage.
String apiUrl = plugin.getConfig().getString("api.sync_url");
String apiSecret = plugin.getConfig().getString("api.secret");
if (apiUrl == null || apiUrl.isBlank() || apiSecret == null || apiSecret.isBlank()) {
    StyledLogger.error("[Teams] api.sync_url or api.secret is empty in config.yml. Roster sync aborted.");
    return Optional.empty();
}

HttpRequest request = HttpRequest.newBuilder()
        .uri(URI.create(apiUrl))
        .header("x-plugin-secret", apiSecret)
        .timeout(Duration.ofSeconds(10))   // toujours borner un appel réseau
        .GET()
        .build();
// ... vérifier response.statusCode(), puis le champ "success" de l'enveloppe
```

### Texte coloré

Le Core utilise le `LegacyComponentSerializer` d'Adventure via `ColorTranslator`, avec les codes
`&` et hexadécimaux `&#RRGGBB`, **pas** MiniMessage. Event, Minigames et Exploration, eux, écrivent
leurs messages en MiniMessage avec la palette du thème de l'édition (`Messages` et `Theme` de
`le3-kit`).

```java
// Message lu depuis config.yml, jamais écrit en dur
var raw = plugin.getConfig().getString("messages.achievement_granted");
player.sendMessage(ColorTranslator.translateColors(player, raw
        .replace("%achievement_name%", achievement.getName())
        .replace("%team_name%", team.getName())));
```

`translateColors` applique aussi les placeholders PlaceholderAPI quand le plugin est présent, et
retire l'italique par défaut des composants. Autres méthodes : `stripColors`, `toPlainText`.

### Journalisation

```java
StyledLogger.success("[Core] Plugin enabled successfully - Version {0}", getPluginMeta().getVersion());
StyledLogger.warn("[Hook] Vault not found. Economy features are disabled.");
StyledLogger.error("[Teams] Web API unreachable: {0}", String.valueOf(e.getMessage()));
```

Messages paramétrés `{0}` (`MessageFormat`), jamais de concaténation.

---

## 6. Configuration YAML d'un succès

```yaml
achievement_equip_diamond_helmet:
  name: "Diamond Helmet Equipped"
  description: "Equip a diamond helmet."
  material: "DIAMOND_HELMET"
  type: "ARMOR_EQUIP"
  arguments: ["DIAMOND_HELMET"]
  threshold: 1
  points: 5
  world: "world"
  day: 1
  rewards:
    xp: 100
    money: 50.0                                  # nécessite Vault
    items: ["GOLD_INGOT:5", "DIAMOND:1:SHARPNESS_1"]
    effects: ["SPEED:30:1"]                      # EFFET:DURÉE_SEC:AMPLIFICATEUR
    commands: ["broadcast %player% has completed a challenge!"]
```

---

### Prochaines étapes

* **[Standards de programmation](./coding-standards)**
* **[Protocoles de communication](../architecture/communication-protocol)**
