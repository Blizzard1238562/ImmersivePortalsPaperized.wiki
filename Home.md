# Welcome to the ImmersivePortalsPaperized wiki!

This is where you can find out how to use the different parts of the plugin.

⚠️ **The plugin is currently in Alpha** — expect rough edges, and please report anything odd on [GitHub Issues](https://github.com/Blizzard1238562/ImmersivePortalsPaperized/issues/new).

- Need help installing? See [[Installation]]
- Looking for the full list of commands and permissions? See [[Commands and Permissions]]
- Want to tweak the config file? See [[Editing the Config file]]
- Want to build your own portals in-game? See [[Creating Custom Portals]]
- Want portals that go between servers on a proxy network? See [[Creating Cross Server Portals]]
- Building a plugin against the API? See [[API Usage]]

## What is ImmersivePortalsPaperized?

ImmersivePortalsPaperized is a server-side [Paper](https://papermc.io/)/[Folia](https://papermc.io/software/folia) plugin that lets players see through nether portals — and fully custom portals — in real time, entirely without any client-side modification. It's a from-scratch port for modern Minecraft versions, built on ideas from [NetherView](https://github.com/GorgeousOne/NetherView) and [BetterPortals](https://github.com/OpenCommunity-Original/BetterPortals).

**This project is not affiliated with, nor a continuation of, the original BetterPortals plugin.** It's an independent, from-scratch server-side implementation that happens to share some portal-linking terminology and command style with its inspirations. If you're looking for older BetterPortals documentation, you're in the wrong place — everything on this wiki describes ImmersivePortalsPaperized as it exists today.

**Highlights:**
- See-through nether portals and fully custom portals, rendered in real time
- Entity tracking through portals (mobs, items, and other entities are visible on the other side)
- Cross-server portals over BungeeCord or Velocity
- Portal effects and presets, an admin GUI, economy integration (Vault), and more
- Folia-compatible, TPS-aware rendering
- Internationalization — 25+ bundled languages, with automatic per-player locale detection

**Requirements at a glance:** Paper (or a Paper-API-compatible fork) 1.21.4, Java 21+, and the [PacketEvents](https://www.spigotmc.org/resources/packetevents-api.80279/) plugin. See [[Installation]] for details.

## License

ImmersivePortalsPaperized is a substantially modified/derivative version of [BetterPortals](https://github.com/OpenCommunity-Original/BetterPortals) (copyright (c) 2020 envel) and is distributed under the same [Zlib License](https://github.com/Blizzard1238562/ImmersivePortalsPaperized/blob/main/LICENSE) — a short, permissive license that allows commercial use, modification, and redistribution, as long as the license notice is kept intact and altered versions aren't misrepresented as the original.
