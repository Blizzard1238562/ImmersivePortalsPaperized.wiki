ImmersivePortalsPaperized exposes a small Java API for other plugins to create portals and hook into portal activation/viewing/teleportation, via the `org.envel.immersiveportalspaperized.api` package (published from this repo's `api` Gradle module).

> **Note on distribution:** as of this writing there's no confirmed public Maven repository or JitPack build for the API artifact (unlike the original BetterPortals project, which published to JitPack). Until that's set up, the most reliable way to compile against it is to build the project from source and depend on the `api` module directly, or compile against the plugin jar you downloaded from Modrinth/GitHub Releases. If you *do* publish this module somewhere, replace this note with the real coordinates.

## Adding it to a Gradle project

If you're building this project from source alongside your own (as a composite/multi-module build), add a `compileOnly` dependency on the `api` module:

```gradle
dependencies {
    compileOnly project(':api')
}
```

Otherwise, drop a copy of the plugin jar (or just the compiled `api` module's classes) into a local `libs/` folder and depend on it directly:

```gradle
dependencies {
    compileOnly files('libs/ImmersivePortalsPaperized-api.jar')
}
```

**NOTE:** If you use the API, add ImmersivePortalsPaperized to your `plugin.yml`'s `depend` section so your plugin loads after it:

```yml
depend: [ImmersivePortalsPaperized]
```

## Getting the API instance

The API is accessed through the [`ImmersivePortalsPaperizedAPI`](../blob/master/api/src/main/java/org/envel/immersiveportalspaperized/api/ImmersivePortalsPaperizedAPI.java) singleton. Call `ImmersivePortalsPaperizedAPI.get()` to get an instance:

```java
package com.someone;

import org.envel.immersiveportalspaperized.api.ImmersivePortalsPaperizedAPI;

public class ApiUser {
    private ImmersivePortalsPaperizedAPI api;

    public ApiUser() {
        try {
            this.api = ImmersivePortalsPaperizedAPI.get();
        } catch (IllegalStateException ex) {
            // ImmersivePortalsPaperized is not enabled
        }
    }
}
```

**NOTE:** Calling `get()` throws `IllegalStateException` if ImmersivePortalsPaperized isn't enabled — make sure your plugin depends on it (see above) so this can't happen during your own `onEnable()`.

# Examples

## Creating a portal

```java
public ImmersivePortal createAPortal(World world) {
    // Coordinates should be the exact center of the portal window, on all three axes.
    // For a 2x3 portal, some coordinates won't be whole numbers as a result.
    PortalPosition originPos = new PortalPosition(
            new Location(world, 0.5, 64.5, 0),
            PortalDirection.EAST
    );

    PortalPosition destinationPos = new PortalPosition(
            new Location(world, 500.5, 64.5, 0),
            PortalDirection.EAST
    );

    // Size is always X/Y regardless of the portal's facing direction - Z is ignored.
    return api.createPortal(
            originPos,
            destinationPos,
            new Vector(2.0, 3.0, 0.0)
    );
}
```

There are overloads of `createPortal` for supplying an owner UUID, a name, and whether it counts as a "custom" portal (`ImmersivePortalsPaperizedAPI.createPortal(origin, dest, size)` defaults `owner`/`name` to `null` and `custom` to `true`).

## Creating a two-way portal

Two-way portals are just two separate one-way portals pointing at each other:

```java
ImmersivePortal returnPortal = api.createPortal(
    destinationPos,
    originPos,
    new Vector(2.0, 3.0, 0.0)
);
```

## Removing a portal

```java
portal.remove(false);
```

Pass `true` instead to also remove any portal(s) at this portal's destination.

## Cross-server portals

Build the destination `PortalPosition` with the cross-server constructor, giving it a server name and world name instead of a `Location`:

```java
PortalPosition destinationPos = new PortalPosition(
    new Vector(500.5, 64.5, 0),
    PortalDirection.EAST,
    "myDestinationServer", // Must be running ImmersivePortalsPaperized and be connected via the proxy - see [[Creating Cross Server Portals]]
    "world"                // Must be a valid world name on the destination server
);
```

**NOTE:** As with in-game cross-server portals, the API currently only supports creating a cross-server portal *from* this server *to* another — not the reverse — since registering it requires notifying the other server over the proxy connection.

## Registering predicates

`PortalPredicate` is a simple functional interface: `boolean test(ImmersivePortal portal, Player player)`. You can register one to control activation, visibility, or teleportation for *every* portal (not just ones you created):

```java
api.addPortalViewPredicate((portal, player) -> {
    // e.g. hide all portals from players in spectator mode
    return player.getGameMode() != GameMode.SPECTATOR;
});
```

- `addPortalActivationPredicate` / `removePortalActivationPredicate` — controls whether a portal activates (starts rendering) at all.
- `addPortalViewPredicate` / `removePortalViewPredicate` — controls whether a specific player can *see* through an active portal.
- `addPortalTeleportPredicate` / `removePortalTeleportPredicate` — controls whether a specific player can *teleport* through a portal.

Removing a predicate that was never registered throws `UnknownPredicateException`.

## Looking up a portal

```java
ImmersivePortal portal = api.getPortalById(someUuid); // null if not found
```

## Key types

| Type | Purpose |
|---|---|
| `ImmersivePortal` | A single portal: ID, owner, name, origin/destination `PortalPosition`, size, and whether it's custom/cross-server. |
| `PortalPosition` | A world position plus a `PortalDirection`; may be external (cross-server) instead of holding a local `Location`. |
| `PortalDirection` | `UP`/`DOWN`/`NORTH`/`SOUTH`/`EAST`/`WEST` — the facing of a portal, used to translate coordinates between the two sides. |
| `IntVector` | An immutable integer 3D vector, convertible to/from Bukkit's `Location`/`Vector`/`BlockVector`. |
| `PortalPredicate` | Functional interface used for the activation/view/teleport hooks above. |
