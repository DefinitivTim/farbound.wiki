# Performance and Settings

Farbound ships with a full optimization stack (Sodium, Lithium, ModernFix, C2ME and many more) and is tuned to run well out of the box. A few options are left to you, because they depend on your hardware.

## RAM

- **8 GB minimum** allocated to Minecraft.
- **12 GB recommended** if you enable Distant Horizons.
- Do not allocate everything your PC has. Leave a few GB to the system.
- The first launch is slow (mod setup, asset and shader compilation). That is normal and only happens once.

## Optional heavyweights

Two visually impressive mods ship **disabled by default**, so the pack runs on modest hardware:

| Mod | What it does | Cost |
|---|---|---|
| **Distant Horizons** | Renders terrain all the way to the horizon (LOD). Spectacular from an airship. | RAM hungry, allocate 12 GB or more |
| **Atmospherics** | Atmospheric visual mood | Does not play well with shaders |

To enable one in the Modrinth App, open the instance, go to the *Content* tab and switch the mod on. Restart the game afterwards. Farbound plays fine without both.

> A pack update can reset these switches. If something looks different after an update, check them again.

## Shaders

**Iris** is included for shader support, with an important caveat:

⚠️ **Create: Aeronautics has known rendering issues with Iris shaders.** Moving contraptions (airships in flight) may render incorrectly with some shader packs. The pack includes Euphoria Patcher, which improves compatibility with Complementary-based shaders, but results vary. If your airship looks wrong in flight, try without shaders before reporting a bug.

## Good starting settings

These are starting points, not rules. Adjust to your hardware.

| Setting | Suggestion |
|---|---|
| Render distance | 10 to 12 chunks without Distant Horizons |
| Simulation distance | 6 to 8 chunks. Physics contraptions are CPU intensive, so this matters. |
| Distant Horizons | Moderate render distance first, then raise it slowly |
| Shaders | Off while you are building and testing large vehicles |

## If performance drops

1. Check that Distant Horizons and Atmospherics are off, or lower the Distant Horizons render distance.
2. Disable shaders, especially around large moving contraptions.
3. Lower the simulation distance.
4. Check how many contraptions are loaded nearby. Very large or numerous contraptions cost real performance. Elegant beats enormous.
5. Park vehicles away from your main base, and not in many different chunks.

## Reporting performance issues

Please include your specs, allocated RAM, whether Distant Horizons or shaders were active, and what contraptions were nearby. Report on the [issue tracker](https://github.com/DefinitivTim/farbound/issues/new/choose).
