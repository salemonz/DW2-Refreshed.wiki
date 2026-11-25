**Four new colors for every shipset, chosen per empire: pick your ship color when you start a new game, and AI empires fly their own colors too.**

## At a glance

- **Current version:** [1.3.1](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Shipset-Colors-v1.3.1)
- **Steam Workshop:** [Refreshed Shipset Colors](https://steamcommunity.com/sharedfiles/filedetails/?id=3833408745)
- **What it touches:** ship looks only. It doesn't change any game data. The colors live in their own art bundle and everything else is done in code.
- **Existing saves:** safe to add to a running game (ships stay Default until you pick a color in the Game Editor) and safe to remove (ships go back to Default).
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases), and about 1.9 GB of disk space.
- **Tested with:** Distant Worlds 2 version 1.3.8.4.

## What it does

### 56 new ship colors

Every shipset gets four new colors, and the game's original look stays as Default, so each race has five to choose from. These are recolors of the game's own ship textures: same models, same detail, new paint.

- **Warships, civilian ships, stations and bases** are all recolored, including turrets, engines and cargo pods.
- **Ships being built** show your color too.
- **The game's 2D ship images match**, so selection panels and design lists show the color you picked.

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-2.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-3.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-4.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-5.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-6.jpg)

### Pick your ship color at new game setup

The Your Empire and Government page and the Refugee Fleet page get a **Ship Color** button in the flag's row. It opens a flyout with a labeled sample ship in each color, sized to fit your screen.

**Looking for the Empire Color button?** It moved to [Refreshed Flags v2](Refreshed-Flags-v2), next to the flag it belongs with. Use that mod to keep choosing your empire color separately from your flag.

![The Ship Color button on the new game page](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-button-new.jpg)

![The Ship Color flyout](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout.png)

![The Ship Color flyout](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-2.png)

### AI empires get colors too

In a new game, each AI empire of a race with colors picks one at random, with Default among the choices, so two empires of the same race can look different. You can switch this off in the mod's settings. Pirates keep their own ships.

### Change colors mid-game

The Game Editor's empire page gets a **Ship Color** row under Primary Color. Pick a color and that empire's ships change right away, with no reload.

![The Ship Color row in the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-row-game.png)

![Ships recolored from the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ships-recolored-game-editor.png)

### Which races have colors

| Race | Colors (besides Default) |
|---|---|
| Ackdarian | Gold, Jade, Obsidian, Oxblood |
| Atuuk | Aubergine, Brass, Forest, Oxblood |
| Boskara | Autumn, Bone, Ember, Indigo |
| Dhayut | Crimson, Ivory, Royal, Steel |
| Gizurean | Crimson, Emerald, Steel, Violet |
| Haakonish | Bone, Rust, Sand, Steel |
| Hive | Blood, Iron, Verdant, Violet |
| Human | Crimson, Gunmetal, Olive, Purple |
| Ikkuro | Burgundy, Charcoal, Navy, Sand |
| Mortalen | Gunmetal, Khaki, Navy, White |
| Quameno and Securan | Bone, Forest, Oxblood, Plum |
| Teekan | Brick, Lavender, Sage, Slate |
| Wekkarus | Bone, Clay, Graphite, Olive |
| Zenox | Acid, Crimson, Magenta, Orange |

### Good to know

- **Glows mostly stay vanilla.** Windows, lights and engine glows keep their original colors, apart from Quameno's domes and Zenox's light strips.
- **Quameno domes change color.** Each Quameno color recolors the glass domes as well as the hull. Small orange running lights stay vanilla.
- **Small glass parts:** Atuuk and Ackdarian have small glass or shield parts that stay vanilla.
- **Zenox colors change the whole ship:** the hull and its camo stripes, the panels and the glowing light strips.
- **Some colors are subtle by nature.** Ackdarian Gold, Jade and Oxblood change thin trim, and Mortalen Navy changes small marks.
- **Colored ships use 2K textures.** That keeps the download to 1.9 GB. Default ships keep the game's own textures, so a few large ships are very slightly sharper in Default at the closest zoom.

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Shipset Colors**, and open its mod settings. **Settings apply on the next game launch.**

### Ship colors

| Setting | Options | Default | What it does |
|---|---|---|---|
| AI empires use ship colors | On / Off | On | In a new game, AI empires of a race with color variants pick one at random. Off: AI empires keep the Default look. Games already started keep their colors. |

## Compatibility

**Refreshed mods**

- [Refreshed Flags v2](Refreshed-Flags-v2): works alongside and is the natural partner. It now has the Empire Color button, next to the flag, and Ship Color follows it. Without Flags v2, the empire color follows the flag, as in the base game.

**Other mods**

- **Ships from other mods:** only the game's own race shipsets have colors. Ships added by other mods keep their look.
- No known conflicts with other mods, and no load order needs.

**Saves**

- Colors are saved next to your save file, as `<save name>.shipcolors.json`. If you copy a save to someone else, copy this file too. Without it the save loads fine, with Default colors.

## Troubleshooting

- **A save shows Default colors after copying or moving it.** Copy the matching `.shipcolors.json` file into the same folder as the save.
- **AI empires all fly Default.** AI colors are picked only when a new game starts, and only if "AI empires use ship colors" is on. Games already started keep their colors; use the Game Editor to change them.
- **No Empire Color button on the new game page.** It moved to [Refreshed Flags v2](Refreshed-Flags-v2).
- **A race or ship has no colors.** Only the races in the table above have colors, and ships from other mods keep their own look.
- **Lights or glass didn't change color.** That's expected for most glows and small glass parts (see "Good to know").

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.3.1 (2026-11-25)**
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**1.3.0 (2026-11-22)**
- With Positronic Matrix installed, your ship colors are kept inside the saved game, so they stay with a save you copy, share or rename. Older saves keep their colors and move into the save the next time you save. Without it, colors are kept in a file beside the save, as before.

**1.2.4 (2026-11-21)**
- Behind the scenes: updated the shared code the Refreshed mods use to start fresh when you load another save or start a new game. Nothing you see changes.

**1.2.3 (2026-11-20)**
- Fixed: after leaving a game, ships in the main menu's background could keep that game's empire colors.

**1.2.2 (2026-11-20)**
- Fixed short freezes in big battles. Colored ship textures now load in the background instead of mid-frame, so a ship or wreck new to the view may show its default colors for a frame or two. Your own empire's colors load right after the game starts or loads.

**1.2.1 (2026-11-19)**
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.

**1.2.0 (2026-11-15)**

- The Empire Color button (new game setup) and the Flag entry on the Game Editor's Primary Color have moved to Refreshed Flags v2, next to the flag. Ship Color stays here. Use Refreshed Flags v2 to keep choosing your empire color; without it the empire color follows the flag, as in the base game.

**1.1.0 (2026-11-08)**

- Zenox colors redone, as players found them hard to tell apart. Crimson, Orange, Magenta and Acid now change the whole ship: the hull, its camo stripes, the panels and the glowing light strips, which used to stay teal. The names are the same, so games that already use a Zenox color keep it.

**1.0.0 (2026-11-06)**

- The Refugee Fleet page now has Empire Color and Ship Color buttons beside the flag, as on the standard page.
- Larger sample ships in the Ship Color flyout, on the new game page and in the Game Editor.
- You can go back to your flag's color after picking another: the empire color list has a Flag entry at the top.
- The Game Editor's Primary Color shows "Flag" when an empire has its flag's color, where it used to be blank.

**0.1.0 (2026-11-03)**

- First release.

Full history: [Releases](https://github.com/salemonz/DW2-Refreshed/releases).
