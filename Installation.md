## Requirements

- **Server software:** [Paper](https://papermc.io/) 1.21.4, or a fork that keeps full Paper API compatibility. [Folia](https://papermc.io/software/folia) is also supported (`folia-supported: true`). Spigot is **not** supported — the plugin relies on Paper-specific API that Spigot doesn't provide.
- **Java:** 21 or newer.
- **[PacketEvents](https://www.spigotmc.org/resources/packetevents-api.80279/)** — **required**. ImmersivePortalsPaperized uses PacketEvents for all of its packet-based rendering and will refuse to enable without it. Install it as a separate plugin alongside ImmersivePortalsPaperized (it is *not* bundled inside the plugin jar).

⚠️ **The plugin is currently in Alpha.** Don't expect a fully stable experience yet — back up your world/portal data before updating, and report bugs on [GitHub Issues](https://github.com/Blizzard1238562/ImmersivePortalsPaperized/issues/new).

## Optional dependencies

These are auto-detected via `softdepend` — install them only if you want the matching feature:

- **[Vault](https://www.spigotmc.org/resources/vault.34315/)** — enables charging players to use custom portals (`/bp setprice`).
- **[Multiverse-Core](https://www.spigotmc.org/resources/multiverse-core.390/)** or **My_Worlds** — for multi-world setups; not required for basic overworld/nether portals.

## Installing

1. Download the plugin jar from [Modrinth](https://modrinth.com/plugin/immersiveportalspaperized) (or a GitHub release) and drop it into your server's `plugins/` folder.
2. Install [PacketEvents](https://www.spigotmc.org/resources/packetevents-api.80279/) the same way, if you haven't already.
3. Start (or restart) the server. A default `config.yml` and a `lang/` folder (with 25+ bundled languages) will be generated under `plugins/ImmersivePortalsPaperized/`.
4. If the server log shows a severe error about PacketEvents being missing, double check step 2 — the plugin disables itself entirely if PacketEvents isn't present.

Only setting up portals on a single server? You're done — see [[Creating Custom Portals]] next. Want portals that cross between servers on a network? See [[Creating Cross Server Portals]] instead, which requires an additional proxy-side plugin.

## Warning about pre-existing portals

The plugin registers a portal the moment it's *lit* (a `PortalCreateEvent` with reason `FIRE`). Nether portals that already existed on your server **before** you installed the plugin were never lit through this code path, so they won't be see-through and won't be tracked until you relight them. Relit portals may also not spawn their destination at the exact coordinates as before, since the destination is recalculated when the portal is lit.
