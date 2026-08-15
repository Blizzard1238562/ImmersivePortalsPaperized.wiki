All commands live under `/immersiveportalspaperized`, which can be shortened to `/bp` or `/p` — every example below uses the `/bp` form since that's what most people type, but all three are interchangeable.

Run `/bp help` (or just `/bp` with no arguments) for an interactive, paginated, permission-aware help menu in-game — it only lists the sub-commands you actually have permission to use, and clicking an entry autofills it into your chat box.

# Commands

| Command | Aliases | Args | Console? | Description |
|---|---|---|---|---|
| `/bp help [page]` | — | `page` optional | ✅ | Shows the in-game help menu |
| `/bp reload` | — | — | ✅ | Reloads the plugin and the config file |
| `/bp reconnect` | — | — | ✅ | Reconnects to the proxy if the connection dropped |
| `/bp wand` | — | — | ❌ | Gives you the portal selection wand |
| `/bp setOrigin` | `origin` | — | ❌ | Sets your current wand selection as the origin position |
| `/bp setDestination` | `destination`, `dest` | — | ❌ | Sets your current wand selection as the destination position |
| `/bp linkPortals [twoWay] [invert]` | `link` | `twoWay`/`invert` optional, default `false` | ❌ | Links your origin and destination selections together |
| `/bp linkExternalPortals [invert]` | `linkexternal` | `invert` optional, default `false` | ❌ | Links your origin selection with a destination selected on another server (see [[Creating Cross Server Portals]]) |
| `/bp createfromcoords <originWorld> <originCorner1> <originCorner2> <destWorld> <destCorner1> <destCorner2> [twoWay] [invert] [name]` | — | corners as `x,y,z` vectors | ✅ | Creates a portal directly from coordinates, without needing a player or wand |
| `/bp remove [removeDestination]` | `delete`, `del` | `removeDestination` optional, default `true` | ❌ | Removes the nearest portal within 20 blocks of you. When `removeDestination` is true (default) and the portal isn't cross-server, the portal(s) at the destination are removed too |
| `/bp removebyname <portalName>` | `deletename` | `portalName` required | ✅ | Removes **all** portals with the given name |
| `/bp setPortalName <newName>` | `setname` | `newName` required | ❌ | Sets the name of the nearest custom portal within 20 blocks (nether portals can't be named) |
| `/bp getportalname` | `getname` | — | ❌ | Tells you the name of the nearest portal within 20 blocks |
| `/bp setprice <price>` | — | `price` required | ❌ | Sets the price of the nearest custom portal (requires Vault) |
| `/bp setpreset <preset>` | — | `preset` required | ❌ | Sets the effect preset of the nearest custom portal (see the `portalEffects` section in [[Editing the Config file]]) |
| `/bp getallowNonPlayerTeleportation` | `getcanteleportmobs` | — | ❌ | Tells you whether the nearest portal allows non-player (item/mob) teleportation |
| `/bp setAllowNonPlayerTeleportation <allow>` | `setcanteleportmobs` | `allow` required (boolean) | ❌ | Sets whether the nearest portal allows non-player (item/mob) teleportation |
| `/bp setseethroughportal <true\|false>` | `setenablebpview` | required (boolean) | ❌ | Sets whether *you personally* can see through portals |
| `/bp toggleseethroughportal` | `togglevanillaview` | — | ❌ | Toggles whether *you personally* can see through portals |
| `/bp menu` | `list`, `admin`, `gui` | — | ❌ | Opens the Portal Admin GUI |

"Console?" marks whether the sub-command can be run from the server console (some commands need a player for a location or selection and are player-only).

For the step-by-step flow of `wand` → `setOrigin`/`setDestination` → `linkPortals`, see [[Creating Custom Portals]]. For `linkExternalPortals`, see [[Creating Cross Server Portals]].

# Permissions

| Permission | Default | Allows |
|---|---|---|
| `immersiveportalspaperized.createfromcoords` | op | `/bp createfromcoords` |
| `immersiveportalspaperized.getname` | op | `/bp getportalname` |
| `immersiveportalspaperized.link` | op | `/bp linkPortals` |
| `immersiveportalspaperized.linkexternal` | op | `/bp linkExternalPortals` (cross-server portals) |
| `immersiveportalspaperized.remove` | op | `/bp remove` and `/bp removebyname` |
| `immersiveportalspaperized.remove.others` | op | Removing portals you don't own, or nether portals |
| `immersiveportalspaperized.reload` | op | `/bp reload` |
| `immersiveportalspaperized.reconnect` | op | `/bp reconnect` |
| `immersiveportalspaperized.select` | op | `/bp setOrigin`, `/bp setDestination`, `/bp menu` |
| `immersiveportalspaperized.setname` | op | `/bp setPortalName`, `/bp setprice`, `/bp setpreset` |
| `immersiveportalspaperized.setname.others` | op | Renaming portals you don't own |
| `immersiveportalspaperized.getallowNonPlayerTeleportation` | op | `/bp getallowNonPlayerTeleportation` |
| `immersiveportalspaperized.setAllowNonPlayerTeleportation` | op | `/bp setAllowNonPlayerTeleportation` |
| `immersiveportalspaperized.wand` | op | `/bp wand` |
| `immersiveportalspaperized.notifyupdate` | op | Get notified in chat, shortly after joining, when a newer plugin release is available on Modrinth |
| `immersiveportalspaperized.user` | **true** (everyone) | Teleporting through portals |
| `immersiveportalspaperized.see` | **true** (everyone) | Seeing through portals, and `/bp setseethroughportal`/`toggleseethroughportal` |

By default, everyone can walk through and see through portals (`.user`/`.see`). Everything related to creating, editing, or removing portals defaults to op.

# Portal-specific permissions

You can also restrict individual worlds or named custom portals with wildcard-style permission nodes, layered on top of `.use`/`.see` above:

- `immersiveportalspaperized.use.nether.<originWorldName>` — allowed to teleport through nether portals originating in `<originWorldName>`
- `immersiveportalspaperized.see.nether.<originWorldName>` — allowed to see through nether portals originating in `<originWorldName>`
- `immersiveportalspaperized.use.custom.<portalName>` — allowed to teleport through the named custom portal
- `immersiveportalspaperized.see.custom.<portalName>` — allowed to see through the named custom portal

These default to allowed for everyone; negate them with a permissions plugin (e.g. LuckPerms) to lock specific portals down:

```
/lp user SomePlayer permission set immersiveportalspaperized.see.custom.myPortal false
```
