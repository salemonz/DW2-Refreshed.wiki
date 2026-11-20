# Troubleshooting

## First checks

1. **Start the game from DW2 Mod Launcher** with **Play**. Starting it from Steam or the game's own shortcut skips the mods' code.
2. **Update the launcher and the mods.** Many problems are already fixed. The launcher updates itself; see [Installing](Installing#updating) for the mods.
3. **Check the in-game status line** at the top of the screen. It lists the loaded mods. Yellow or red means a mod is reporting a problem; click the line to see which and why.
4. **Remove old versions.** Refreshed Flags v2 and Refreshed Ground Units v2 replace older Steam items, and Refreshed Galaxy and Overlays replaces Refreshed Ship Symbols. Having the old and new versions both enabled can mix up the art.
5. **Turn mods off one at a time** to find which one causes the problem, starting with mods outside the Refreshed family that change the same thing (see [Compatibility](Compatibility)).
6. **Reset a mod's settings** to their defaults if a change made things look wrong.

## Common problems

| Problem | Try |
|---|---|
| A mod's changes don't show at all | Start through the launcher, check the mod is enabled, and look at the status line. For hand installs, check the folder is `mods\<ModName>\` with `mod.json` directly inside it, not one folder deeper. |
| A setting changed nothing | Settings apply on the next game launch. Restart the game. |
| Crashes or slowdowns after adding a visual mod | See the mod's page; some have a setting for slower graphics cards (for example ambient occlusion in [Refreshed Lighting](Refreshed-Lighting)). |
| Art looks like the base game's in a running save | Some changes only affect things created after the mod was added (for example AI flags). The mod's page says so. |
| The mod isn't in Browse Mod Catalog | The catalog refreshes once a day, so a new release can take up to a day to appear. |

## Reporting a problem

Open an [issue](https://github.com/salemonz/DW2-Refreshed/issues) and include:

- **Which mod and version** (shown in the launcher's mod list).
- **What you did and what you saw.** A screenshot helps a lot.
- **The launcher's problem summary:** in DW2 Mod Launcher, open **About** and click **Copy Problem Summary**, then paste it into the issue. **Create Bug Report** in the same place gathers logs into one file you can attach.
- Your other mods, if any.

A Steam Workshop comment works too, but issues are easier to follow up on.
