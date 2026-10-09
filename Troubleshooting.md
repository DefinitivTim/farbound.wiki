# Troubleshooting

Most problems fall into one of the groups below. If yours does not, open an [issue](https://github.com/DefinitivTim/farbound/issues/new/choose) and include the details listed at the bottom of this page.

## Known issues

| Problem | Status and workaround |
|---|---|
| **Airships look broken or flicker with shaders** | Known issue of Create: Aeronautics with Iris on moving contraptions. Try without shaders. Euphoria Patcher improves compatibility with Complementary-based shader packs, but results vary. |
| **Atmospherics with shaders** | Does not play well together. Atmospherics is off by default. |

## The game does not start or crashes on launch

1. **Wait on the first launch.** It takes much longer than usual and can look frozen.
2. **Check your RAM.** Allocate at least 8 GB, but do not allocate more than your system can spare.
3. **Did you change the mods?** Remove your changes or reinstall the instance, then try again.
4. **Update the pack completely** through your launcher. A half-updated instance is a common cause of crashes.
5. **Still crashing?** Open the instance folder, then `crash-reports` and `logs/latest.log`, and attach them to an issue.

## "Mod mismatch" or "Cannot connect" on a server

- Server and client need the **same pack version**. Update your pack or ask the server owner.
- Remove any mods you added yourself and try again.

## Low FPS or stutter

See [[Performance and Settings]]. The usual suspects, in order:

1. Distant Horizons or shaders active.
2. High simulation distance with many contraptions around.
3. Too little (or far too much) allocated RAM.

## Vehicles behave strangely

- Large or complicated contraptions can lag or glitch. Try a smaller version to see if the problem remains.
- Check whether the contraption is partly in unloaded chunks.
- If the problem only appears with shaders, see the first entry in the table above.

## Missing items or quests after an update

Updates can change or remove content. Check the changelog on the [Modrinth page](https://modrinth.com/modpack/farbound). If something important is missing, report it.

## What to include in a bug report

- Pack version and launcher
- Singleplayer or multiplayer
- Allocated RAM and your system (CPU, GPU)
- Whether shaders, Distant Horizons or Atmospherics were active
- Whether you added, removed or updated mods yourself
- What you did, what you expected, what happened
- Your `latest.log` (for example through https://mclo.gs) and, for crashes, the crash report

The issue form asks for exactly this, so you can simply fill it out.
