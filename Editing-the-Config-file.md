This page explains what each setting in `plugins/ImmersivePortalsPaperized/config.yml` does. To apply changes without restarting the server, run `/bp reload` (requires `immersiveportalspaperized.reload`) — some changes may still require players to relog or re-enter render range.

**Chat messages and translations are *not* in `config.yml`.** They live in `plugins/ImmersivePortalsPaperized/lang/*.yml` — see [Chat messages and translations](#chat-messages-and-translations) below.

## Portal effect size

`portalEffectSizeXZ` is the radius (in blocks) on the X and Z axes that blocks on the other side of a portal are copied in. `portalEffectSizeY` is the same for the Y axis. The total rendered width/depth is twice `portalEffectSizeXZ`.

Be cautious increasing these — beyond roughly double the defaults (13 and 7) tends to cause noticeable server *and* client-side lag, since every rendered block also has to be tracked and kept in sync.

## World connections

`worldConnections` defines which worlds nether portals connect between, and how coordinates are rescaled crossing dimensions. It's a map keyed by string indices — **each key must be unique**, or entries will silently overwrite each other:

```yml
worldConnections:
  '0':
    originWorld: 'world'
    destinationWorld: 'world_nether'
    minSpawnY: 5
    maxSpawnY: 122
    coordinateRescalingFactor: 0.125
  '1':
    originWorld: 'world_nether'
    destinationWorld: 'world'
    minSpawnY: 5
    maxSpawnY: 250
    coordinateRescalingFactor: 8.0
```

- `coordinateRescalingFactor` is what X/Z coordinates are multiplied by when spawning a portal in the destination world — e.g. going from the overworld to the nether at `0.125` (1/8) matches vanilla's 8:1 ratio; going the other way uses `8.0`.
- `minSpawnY`/`maxSpawnY` bound where destinations are allowed to spawn (this is what stops portals spawning above the nether roof, for example).

If `enableDefaultWorldConnections: true`, the plugin automatically links the first loaded world (assumed to be the overworld) with a world literally named `<worldName>_nether`, on top of whatever you've defined in `worldConnections` — turn this off if you're defining every connection manually, or if your nether world isn't named that way.

Custom (non-nether) portals created via `/bp linkPortals`/`createfromcoords` don't use `worldConnections` at all — their destination is whatever you selected, not calculated from a scaling factor.

## Chat messages and translations

The plugin ships 25+ bundled languages under `lang/` (extracted to `plugins/ImmersivePortalsPaperized/lang/*.yml` on first start) and automatically shows each player messages in their client's language if a matching file exists, falling back to English (`en_US.yml`) for anything untranslated or for languages that aren't bundled at all.

To customize wording, edit the relevant `lang/<locale>.yml` file directly (e.g. `lang/en_US.yml`, `lang/de_DE.yml`). Messages use [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting tags (e.g. `<red>...</red>`, `<yellow>...</yellow>`) rather than legacy `&` color codes. Placeholders like `{name}`, `{size}`, `{price}` are substituted per-message — don't remove them unless you mean to drop that information from the message.

## Dimension blend

`dimensionBlend` creates a "glitching" effect where blocks from the nether are randomly mixed into the overworld side near a lit portal. Set `enable: true` to turn it on. `fallOffRate` controls how far the mixed-block effect extends — lower values spread it further.

## World background and portal collision

`worldBackgroundBlocks` lets you set a per-world fallback block (by material name) shown where the plugin can't render an actual block through the portal yet. `backgroundBlock`, if set to a material name, overrides this for *every* world. Leave both empty to use the built-in defaults (white concrete for daytime overworld, black concrete for night/other dimensions, red concrete for the nether, black concrete for cross-server destinations).

`portalCollisionBox` is a low-level tuning value for where the plugin places its internal collision/render rays relative to a portal's corners — leave this at its defaults unless you know exactly what you're changing.

## Entities

`enableEntitySupport` toggles whether mobs, items, and other entities are visible/replicated through portals at all. `entityCheckInterval` controls how often (in ticks) the plugin scans for entities near a portal — `checkForEntitiesEveryTick: true` forces this to `1` regardless of `entityCheckInterval`. `entityMetadataUpdateInterval` separately controls how often metadata (like glowing, pose, etc.) is resent for tracked entities — higher values reduce CPU/network load at the cost of the fake entities looking slightly less responsive.

## Portal activation, rendering, and performance

- `portalActivationDistance` — how close a player must be for a portal to activate (start rendering blocks/entities on the other side). Only the closest portal within range activates for a given player; further ones are skipped.
- `portalBlockUpdateInterval` — how often (ticks) the plugin re-checks the blocks around an active portal.
- `blockStateRefreshInterval` — how often (ticks) already-rendered block states are resent to players, to correct for client-side desync.
- `hidePortalBlocks` — hides the obsidian/portal-block frame itself so the render looks fully seamless; setting to `false` keeps the frame visible, which can look slightly more convincing if a player's client is lagging behind the actual portal state.
- `minimumPortalSpawnDistance` — minimum distance (blocks) enforced between two spawned portal destinations, to stop them overlapping.
- `maxPortalsPerPlayer` — caps how many portals render simultaneously per player (closest ones are prioritized); `0` disables the cap. This is a performance safeguard ("fair use"), not a limit on how many portals a player can *own*.
- `minTpsForRendering` — if server TPS drops below this, portal rendering is temporarily paused to relieve load; `0` disables this check.
- `preventDuplicatePortals` — refuses to register a second portal at coordinates that already have one.
- `lightBlockInterval`/`forceLightLevel` — on 1.18+, periodically replaces air on the destination side with light-emitting blocks so it isn't rendered pitch black; `lightBlockInterval` of `-1`/`0` disables this, `7` is a reasonable starting point. `forceLightLevel` overrides the light level used (`-1` = pick automatically based on dimension/time).
- `allowedSpawnTimePerTick` — max CPU time (ms) the async destination-finding search is allowed to use per tick, to avoid freezing the server thread while searching for a valid portal destination.

## Other options

- `maxPortalSize` — largest size (`x`/`y`, in blocks) a **nether** portal is allowed to be before the plugin refuses to activate it. Should generally not exceed twice `portalEffectSizeXZ`/`Y`.
- `disabledWorlds` — worlds where the plugin does nothing at all and nether portals fall back to fully vanilla behavior.
- `waitTimeAfterSwitchingWorlds` — delay (seconds) after a player changes world before the plugin starts rendering portals for them, to smooth over world-load lag.
- `teleportCooldown` — seconds before a player can teleport back through a portal they just came from; `0` disables the cooldown.
- `portalWandName` — display name of the item given by `/bp wand`. Existing wands already in players' inventories keep their old name.
- `enableTestingCommands` — enables the `/bp test/...` developer commands. Keep `false` on a production server.
- `logLevel` — `INFO` by default; set to `FINE`, `FINER`, or `FINEST` for progressively more verbose debug logging.
- `enableUpdateCheck` — when `true`, the plugin checks Modrinth for newer releases on startup/reload and notifies players with `immersiveportalspaperized.notifyupdate` (default op) shortly after they join if one is found.
- `portalSaveInterval` — how often (ticks) portal data is autosaved to `portals.yml`; `-1` disables autosaving (portals are still saved on shutdown/reload).

## Portal effects

`portalEffects` defines named particle/sound presets that custom portals can use via `/bp setpreset <name>` (the bundled `default`, `sparkles`, `fire`, and `mystic` presets are examples, not a fixed list — add your own entries the same way):

```yml
portalEffects:
  mypreset:
    particle:
      type: FLAME       # any Bukkit Particle enum name
      count: 4
      speed: 0.03
    sound:
      type: BLOCK_FIRE_AMBIENT   # any Bukkit Sound enum name
      volume: 0.4
      pitch: 0.8
      interval: 30      # ticks between plays
```

## Proxy settings (cross-server portals)

The `proxy:` section configures connecting this server to a BungeeCord/Velocity proxy running the plugin's proxy component, for cross-server portals. This is involved enough to have its own page — see [[Creating Cross Server Portals]].
