**Every race fights with its own ground troops, in full color, on a ground combat screen you can read, with a clearer colony troop panel.**

## At a glance

- **Current version:** [1.1.10](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Ground-Units-v1.1.10)
- **Steam Workshop:** [Refreshed Ground Units v2](https://steamcommunity.com/sharedfiles/filedetails/?id=3828649663)
- **What it touches:** troop art and the screens that show troops. It changes no game data: the images are set in code, not by replacing the troop files.
- **Existing saves:** safe to add to a running game, including saves started with the old Refreshed Ground Units or without any mod. Safe to remove.
- **Requirements:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases). It does not work through the game's own Modifications menu. Setting pictures and grayed-out settings need launcher 1.0.41 or newer. Tested with Distant Worlds 2 version 1.3.8.8.

This is the new version of Refreshed Ground Units. If you use the old Refreshed Ground Units, unsubscribe from it first. Your saves keep working.

## What it does

### Ground combat screen

- **Every race's own troops**, redrawn in color: infantry, armor, planetary defense, special forces and titans.
- **Real colors.** Units keep their own colors instead of being darkened into an empire-colored silhouette, here and on every other screen that shows troops (colony details, Military window, troop lists). Plain white troop icons (the game's, or another mod's) keep their empire color, brightened so dark empires stay readable.
- **Defenders face the attackers**, so the two sides actually face off.
- **Battle cards.** Under each unit: its type symbol in its empire's color and a readable readiness (health) bar.
- **Bigger unit pictures** wherever there's room.

![Ground combat with per-race troops](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/ground-combat-perrace-troops.png)

![Battle cards under each unit](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/battle-cards-under-each.png)

### Big garrisons

When a planet holds more troops than fit in a column, the mod stacks units of the same kind under one picture, each with its own readiness bar. No more unreadable stacks.

![Stacked units in a crowded column](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/stacked-units-crowded-column.png)

### Colony panel

- **One icon per kind of unit with a count** ("x 12") instead of every unit squeezed into one strip.
- **TROOPS, GARRISON and INVADERS rows**, each shown only when there's something on it. Invading generals are listed with the INVADERS.
- **EXTRAS row** for the planet's characters and artifacts.
- **Your choice of troop icons** (in the mod's settings):
  - **Vanilla symbols** (default): the game's type symbols in empire colors. Dark empire colors are brightened so every symbol stays readable.
  - **Alternate symbols:** a new symbol set in empire colors that also tells apart militias, XL's advanced armor, battlebots, robots, synthetics, and pirate and hive raiders.
  - **Unit art:** each race's full-color unit pictures. Small at this size, but there if you want them.
- **Click a stack for details.** The colony details open with one of its units selected, one that is free to go if there is one.
- **Troops waiting for a transport** get a small arrow on their stack, and the tooltip says how many.
- **No more useless buttons.** The move up, move down and move to top buttons the game shows for a selected troop are gone; they did nothing for troops.

![The colony panel's troop rows](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/colony-panels-troop-rows.png)

### The troops

Distant Worlds: Universe (DW1) had great ground unit art for each race: Dhayut spider tanks, Zenox battle suits. Distant Worlds 2 uses the same ground unit icons for all races.

The first version of this mod brought back a lot of the DW1 art, squeezed into DW2's white silhouettes. This version drops the silhouettes: every unit has been redrawn in full color, for every race, including the minor races.

Playing with [XL](https://steamcommunity.com/sharedfiles/filedetails/?id=2916197192)? Its per-race militias and advanced armor (the last two columns), battle droids and battlebots get their own art too.

![Troop art, part 1](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/troop-art-part-1.png)

![Troop art, part 2](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/troop-art-part-2.png)

![Troop art, part 3](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/troop-art-part-3.png)

Militias, raiders, battle robots and synthetics get their own art too:

![Militias, raiders, robots and synthetics](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/ground/militias-raiders-robots-synthetics.png)

## Settings

Open the DW2 Mod Launcher, select Refreshed Ground Units v2 in the mod list and open its mod settings. Settings apply the next time you start the game from the launcher. In launcher 1.0.41 or newer, hover a setting to see a picture of what it does. All settings are on by default, so every feature can be switched off.

### Troop art

| Setting | Options | Default | What it does |
|---|---|---|---|
| Per-race troop images | On / Off | On | Show each race's own ground unit art. Works in existing saves too. |
| Untinted troop art | On / Off | On | Show this mod's troop art in its own colors instead of shaded with the empire color. Plain white troop icons (the game's, or another mod's) keep their empire color, brightened so they stay readable. |

### Ground combat screen

| Setting | Options | Default | What it does |
|---|---|---|---|
| Defenders face attackers | On / Off | On | Mirror the defenders' troop images so both sides face each other. |
| Battle card | On / Off | On | Show each unit's type symbol in its empire's color and a larger readiness bar under its image, instead of the thin bar above it. |

### Colony summary panel

Troop Logistics has these features too. Each mod draws a feature only while its own switch for it is on, so you can mix them: one mod's rows with the other's icons, for example.

| Setting | Options | Default | What it does |
|---|---|---|---|
| Summary panel: troop rows | On / Off | On | TROOPS, GARRISON and INVADERS rows: one icon per kind of unit with a count, the owner's garrisoned troops and the invaders each on their own row, shown only when there are any. If Troop Logistics also has this on, the mod later in the load order draws it. |
| Summary panel: characters and artifacts row | On / Off | On | An EXTRAS row for the planet's characters and artifacts, shown only when there are any. If Troop Logistics also has this on, the mod later in the load order draws it. |
| Troop icon art and colors | On / Off | On | The troop rows show each unit's type symbol in a brightened empire color, since the unit art is too small there to tell apart. If Troop Logistics also has this on, the mod later in the load order draws it. |
| Troop icons in the summary panel | Vanilla symbols / Alternate symbols / Unit art | Vanilla symbols | What the troop rows show for each kind of unit. Vanilla symbols: the game's type symbols. Alternate symbols: a second set that also tells militias, advanced armor, battlebots and raiders apart. Unit art: each race's full-color picture (small at this size). Grayed out while "Troop icon art and colors" is off. |
| Summary panel: click a stack for details | On / Off | On | Clicking a stack of your troops opens the colony details with one of its units selected: one that is free to go if there is one, otherwise a garrisoned one. Works on this mod's troop rows (grayed out while they're off); Troop Logistics' rows have their own. |
| Summary panel: mark troops awaiting pickup | On / Off | On | A TROOPS stack holding troops a transport is coming to collect gets a small up arrow, and its tooltip says how many. Works on this mod's troop rows (grayed out while they're off); Troop Logistics' rows have their own. |
| Hide troop move buttons | On / Off | On | Leave out the move-to-top, move-up and move-down buttons the game shows for a selected troop; they do nothing useful for troops. Troop Logistics does the same while its troop sorting is on; the result is the same either way. |

## Compatibility

- **Changes no game data.** The old version replaced the game's troop definition files; this one sets the images in code, so it works alongside other mods that change troops.
- **Refreshed Troop Symbols (retired):** this mod's "Alternate symbols" set is the newer version of its art, so you don't need it. If you keep it, its pictures replace the game's symbols everywhere, including the battle cards and the colony panel's troop rows when the "Vanilla symbols" icon style is on.
- **XL:** works with it, and adds art for XL's militias, advanced armor, battle droids and battlebots.
- **Troop Logistics:** both mods can draw the colony summary's troop rows, its characters and artifacts row, and the troop icons, with the same settings in each. Turn a feature off in one mod to let the other draw it. With both on, the mod later in the load order does it. Troop Logistics brings its own stack click and pickup arrows to its rows. While Troop Logistics draws the troop rows, this mod's icon choice applies only with Troop Logistics' "Full color icons in the summary panel" setting off.
- **Other launcher mods:** marked as compatible in the DW2 Mod Launcher with Troop Logistics, Coherent R&D, Freighter Logistics, Diplomatic Corps and Ship Logistics. They share some interface hooks with this mod, each acting on its own items, so the launcher doesn't warn about them.
- **Old Refreshed Ground Units:** unsubscribe from it. Running both does nothing useful.
- **Removing this mod:** safe. The mod never writes its image paths into your saves, so a save made with it shows the game's own troop icons once the mod is removed. Saves played with the old Refreshed Ground Units are cleaned up the next time you save with this version.

## Troubleshooting

- **The icon style setting has no effect.** Check that "Troop icon art and colors" is on. If Troop Logistics draws the troop rows (it's later in the load order, or this mod's troop rows are off), the style applies only while Troop Logistics' "Full color icons in the summary panel" is off.
- **A colony panel feature looks different from the pictures.** Troop Logistics may be drawing it. Decide which mod should draw each feature and switch it off in the other, or change the load order.
- **Leaving ground unit mods behind entirely?** A save played with the old Refreshed Ground Units holds that mod's image paths. Load it once with this version enabled and save it; that cleans them up, so the save shows the game's own icons without any troop mod.
- **No setting pictures in the launcher.** Update the DW2 Mod Launcher to 1.0.41 or newer.
- **The mod doesn't seem to load.** It needs the DW2 Mod Launcher. Start the game through the launcher with the mod enabled.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.1.10** (2026-12-13)
- DW2 Mod Launcher no longer flags this mod with Troop Logistics 1.0.66 and later on the planet panel (checked: they work together). Nothing in the game changes.

**1.1.9** (2026-12-01)
- DW2 Mod Launcher no longer flags a conflict with Troop Logistics 1.0.64 on the colony panel's item rows (its new station button changes only the BUILDING row). Nothing in the game changes.

**1.1.8** (2026-11-30)
- Signed release: DW2 Mod Launcher can now confirm this update comes from the mod's author. Nothing in the game changes.

**1.1.7** (2026-11-25)
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**1.1.6** (2026-11-22)
- Mod page: pictures now load from the DW2 Refreshed wiki. No gameplay changes.

**1.1.5** (2026-11-21)
- Fixed: after a troop report had been open, the game you left could stay in memory when you loaded another save.

**1.1.4** (2026-11-20)
- Behind the scenes: the troop screens now start fresh when you load another save or start a new game, instead of keeping a few leftovers from the game before. Nothing you see changes.

**1.1.3** (2026-11-19)
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.
- Mod page: Refreshed Troop Symbols is retired; its pictures are this mod's "Alternate symbols" set.

**1.1.2** (2026-11-17)
- US spelling in the settings text.

**1.1.1** (2026-11-15)
- No more "unreviewed overlap" warnings with Troop Logistics 1.0.42 in DW2 Mod Launcher 1.0.41: the four shared game hooks (colony summary rows, panel clicks, troop action buttons, colony panel layout) are marked reviewed per hook, so the mark holds across updates until either mod changes those hooks.

**1.1.0** (2026-11-15)
- Settings are grouped into troop art, the ground combat screen and the colony summary panel.
- Hover a setting in the launcher to see a picture of what it does.
- Settings that need another one now gray out while it is off: the icon style needs "Troop icon art and colors", and the stack click and pickup marks need this mod's troop rows.
- The pictures and grayed-out settings need DW2 Mod Launcher 1.0.41 or newer; older launchers show the settings without them.

**1.0.10** (2026-11-15)
- No gameplay changes. Marked as compatible with Diplomatic Corps 1.0.16 and Ship Logistics 1.0.43 in the DW2 Mod Launcher (they share a few colony panel and list drawing hooks with this mod, each acting on its own items). Also brings the launcher's hook list up to the current version, and ships the 1.0.9 change notes that its upload missed.

**1.0.9** (2026-11-15)
- Marked as compatible with Troop Logistics 1.0.41, Coherent R&D 1.0.38 and Freighter Logistics 1.0.40 in the DW2 Mod Launcher (tested together). No gameplay changes.

Full list: [Releases](https://github.com/salemonz/DW2-Refreshed/releases).
