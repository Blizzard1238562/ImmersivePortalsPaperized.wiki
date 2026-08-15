This guide shows how to set up cross-server portals over a BungeeCord or Velocity network.

You need a proxy network (BungeeCord **or** Velocity) with at least 2 backend Paper/Folia servers. The proxy-side plugin is a plain TCP relay the plugin uses to sync portal selections between servers — it is **not** using BungeeCord/Velocity's plugin-messaging channels, so it needs its own port and a shared secret key.

# 1. Configuring the proxy

The same plugin jar you install on your Paper servers also contains the BungeeCord and Velocity proxy plugins bundled inside it (it ships as one universal jar with a `plugin.yml`, a `bungee.yml`, and a `velocity-plugin.json` all packaged together) — you don't need to build or download anything separately.

## BungeeCord

1. Copy the plugin jar into the BungeeCord proxy's `plugins/` folder.
2. Start the proxy once, then stop it — this generates the default config.
3. Edit `plugins/ImmersivePortalsPaperized/config.yml` on the proxy:
   - `bindAddress` — `0.0.0.0` by default; change to `127.0.0.1` if every backend server is on the same machine.
   - `serverPort` — the port backend servers will connect to (default `25510`). Must be reachable from every backend server.
   - `key` — auto-generated the first time the proxy starts if left blank. Copy it, you'll need it below.
4. Restart the proxy.

## Velocity

1. Copy the same plugin jar into Velocity's `plugins/` folder.
2. Start the proxy once, then stop it.
3. ⚠️ **Heads up:** the Velocity side of the plugin still registers under the internal ID `better-portals` (a leftover from before this project was renamed) — Velocity will create the config as `plugins/better-portals/config.toml`, not `plugins/ImmersivePortalsPaperized/`. Look there if you can't find it.
4. Edit `config.toml` — same three settings as BungeeCord (`bindAddress`, `serverPort`, `key`), just TOML syntax.
5. Restart the proxy.

# 2. Configuring each Paper/Folia server

Repeat this for every server that should be an origin *or* destination for cross-server portals:

1. Install ImmersivePortalsPaperized and PacketEvents on the server as usual (see [[Installation]]) and start it once.
2. Open `plugins/ImmersivePortalsPaperized/config.yml` and find the `proxy:` section.
3. Set:
   - `enableProxy: true`
   - `proxyAddress` — the proxy's address (`127.0.0.1` if it's on the same machine)
   - `proxyPort` — must match `serverPort` from the proxy's config
   - `key` — the key you copied from the proxy's config
   - `serverName` — this server's name exactly as it's configured in your BungeeCord/Velocity network config. **Strongly recommended** — if left blank, the plugin logs a startup warning and the proxy may have trouble figuring out which server is connecting.
4. Run `/bp reload` (requires `immersiveportalspaperized.reload`). The console should log a successful proxy connection.

Two more `proxy:` options worth knowing: `warnOnMissingSelection` warns a player if their wand selection is lost after switching servers (usually a sign UUID-forwarding isn't set up), and `keepAlive` (default `true`) enables TCP keep-alive on the proxy connection. `reconnectionDelay` controls how many ticks the plugin waits before retrying a dropped connection — **note:** the config comment currently says `-1` disables reconnecting, but the config loader as of this writing rejects any value `<= 0` at startup, so use a positive tick count until that's resolved.

# 3. Creating a cross-server portal

⚠️ The origin and destination servers must be on the **same Minecraft version** — mismatches will cause issues.

1. On the **destination** server: select the two corners of the destination portal with the wand, then run `/bp setDestination`.
2. On the **origin** server: select the two corners of the origin portal, then run `/bp setOrigin`.
3. Still on the **origin** server, run `/bp linkExternalPortals` (alias `/bp linkexternal`) — this must be run on the origin server, not the destination.

Requires `immersiveportalspaperized.select` (to set origin/destination) and `immersiveportalspaperized.linkexternal` (to link). See [[Commands and Permissions]] for the full list.

You now have a one-way cross-server portal. `linkExternalPortals` doesn't have the `twoWay` shortcut that `linkPortals` has (only `invert`, to flip the destination's orientation) — to make it two-way, repeat the whole process with origin and destination swapped.
