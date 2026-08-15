Custom portals link any two points you choose — they don't need to be nether portals, and don't even need to be made of obsidian. This page walks through linking one origin portal to one destination portal.

You'll need `immersiveportalspaperized.wand` and `immersiveportalspaperized.select` (both default to op).

# 1. Get the wand

Run `/bp wand`. You'll be given a Blaze Rod named **Portal Wand**.

- **Left-click** a block with the wand to set corner A of your selection.
- **Right-click** a block to set corner B.

# 2. Select and set the origin

Left/right-click the two corners of what should be the *frame* of your origin portal — make sure you're selecting the actual corners of the window, not the inside or the outside, or the portal's size will come out wrong.

Once both corners are selected, run `/bp setOrigin` (alias: `/bp origin`).

# 3. Select and set the destination

Now select the two corners of your destination portal the same way, and run `/bp setDestination` (alias: `/bp dest`).

The origin and destination selections must be the **same size** (same width/height) — `/bp linkPortals` will refuse to link them otherwise.

# 4. Link them

Run `/bp linkPortals` (alias: `/bp link`) to create a one-way portal from the origin to the destination.

To make it two-way in one step, run `/bp linkPortals true` instead — this creates a second portal going back from the destination to the origin automatically.

If the destination portal appears to be facing the wrong way, `/bp linkPortals true true` (the second `true` is the `invert` argument) flips the destination's orientation.

# Naming and further configuration

Custom portals can optionally be given a name, priced (with Vault), or assigned an effect preset — see `/bp setPortalName`, `/bp setprice`, and `/bp setpreset` in [[Commands and Permissions]], or manage them visually with `/bp menu` (the Portal Admin GUI).

# Removing a portal

Stand near the portal and run `/bp remove`. By default this also removes the portal(s) at its destination — pass `false` (`/bp remove false`) to only remove the one you're standing next to.
