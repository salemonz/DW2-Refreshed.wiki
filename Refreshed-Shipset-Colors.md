**Ships wear their empire's color: every race's ships show their empire's color on the parts the race paints, and 56 hand-made colors are there when you want something else.**

## At a glance

- **Current version:** [2.2.0](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Shipset-Colors-v2.2.0)
- **Steam Workshop:** [Refreshed Shipset Colors](https://steamcommunity.com/sharedfiles/filedetails/?id=3833408745)
- **What it touches:** ship looks only. It doesn't change any game data. The art lives in its own bundle and everything else is done in code.
- **Existing saves:** safe to add to a running game and safe to remove (ships go back to the original look). Saves from 1.x: see [Compatibility](#compatibility).
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases), and about 2 GB of disk space.
- **Tested with:** Distant Worlds 2 version 1.3.8.8.

## What it does

### Ships follow their empire's color (new in 2.0)

Every empire's ships show its empire color: yours match your flag and borders, and every AI empire flies its own colors. It works on all 14 shipsets, with the game's own models and textures: the color is painted in as the game draws each ship.

- **Each race keeps its own style.** The color goes where the race's ships are painted, from thin trim to the whole hull (see the table below).
- **Whole-hull races stay deep.** On races painted all over, the empire color is kept as deep and muted as the original paint, so a bright red becomes a deep red and yellow a brass gold.
- **Lights and glows stay** as they are.
- **Live:** change an empire's color in the Game Editor (Primary Color) and its ships follow on the next frame.
- **Menus match:** ship pictures in selection panels, design lists and the Ship Color flyout are tinted too.
- **Black or gray empire colors** use the empire's secondary color, so ships don't vanish into dark armor.

| Race | What takes the empire color |
|---|---|
| Ackdarian | The gray bands across the white hull. The battleship has none and keeps its look. |
| Atuuk | Warships: the whole slate hull. Civilian ships and stations: the brown plates. |
| Boskara | Each ship's main camouflage tone (green on most warships, purple on stations, civilian ships and the frigate). |
| Dhayut | The blue trim on every ship and station. |
| Gizurean | The gold panels. |
| Haakonish | The green hull. |
| Hive (Crazed Hive Insectoids) | The tan-brown hull. The purple-gray patches and green pods stay. |
| Human | The blue panels and stripes. |
| Ikkuro | The whole green hull. |
| Mortalen | The red trim on warships. Civilian ships, stations and turrets have none and keep their look. |
| Quameno (and Securan) | The dark navy trim and fins. The white hull and glowing domes stay. |
| Teekan | The dark brown recessed panels between the tan plating. |
| Wekkarus | The slate-blue hull. |
| Zenox | The teal and cyan hull panels. |

![Every shipset in its own empire's color](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/empire-colors-every-race.jpg)

![One Human cruiser in Original and four empire colors](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/empire-colors-one-ship.jpg)

### Or pick a named color

Every shipset also has four hand-made colors, 56 in all. These are full recolors of the game's own ship textures: warships, civilian ships, stations and bases, turrets, engines and cargo pods. **Original** keeps the game's own look. Ships being built show a named color too.

> **Using a Refreshed Ship Textures pack?** Named colors are repaints of the game's original textures, so they aren't offered for a race whose pack is installed. That race gets Empire Color and Original only. See [Compatibility](#compatibility).

| Race | Named colors |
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

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-2.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-3.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-4.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-5.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-6.jpg)

### Ship Color at new game setup

The Your Empire and Government page and the Refugee Fleet page get a **Ship Color** button in the flag's row. It opens a flyout with a labeled sample ship for each choice, in rows of three that always stay inside the game window: **Empire Color** (the default), **Original**, then the race's named colors.

**Looking for the Empire Color button?** It's in [Refreshed Flags v2](Refreshed-Flags-v2), next to the flag. Ship Color follows the color you pick there, and the Empire Color sample in the flyout shows it.

![The Ship Color flyout on the new game page, in two rows](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-new-game.jpg)

### AI empires

AI empires fly their own empire colors. To have them pick named colors instead, turn on **AI empires pick named ship colors** (see [Settings](#settings)): in a new game, each AI empire of a race with named colors then picks one at random, or keeps its empire color. Pirates keep their own ships.

### Change colors mid-game

The Game Editor's empire page gets a **Ship Color** row with the same choices. Pick one and that empire's ships change right away, with no reload.

![The Ship Color row and flyout in the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-editor.jpg)

### Empire emblems on hull crests (new in 2.2)

Some [Refreshed Ship Textures](#compatibility) packs paint a crest on the hull: the white shield on the deck of Mortalen warships. With this mod, each empire's ships show **their own flag's emblem** there instead, cut out of the flag in its own colors with a dark outline so it reads on the armor.

- **Follows the flag:** change an empire's flag and its ships show the new emblem a moment later.
- **Empire Color and Original:** the emblem shows in both. Ships being built show the painted crest.
- **Mortalen:** the destroyer, battleship, frigate, escort and troop transports carry it. The cruiser and carrier keep the painted shield: their crest is drawn once and mirrored on both sides of the ship, so an emblem would come out folded in half.
- **Flags with no clear emblem** (a plain field) keep the painted crest.
- **Off switch:** the setting **Empire emblems on hull crests** (see [Settings](#settings)).

![The empire's flag, the painted crest, and the flag's emblem on a Mortalen destroyer](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/hull-emblem.jpg)

### Good to know

- **Ships being built** keep the original colors on empire color and take the color when they're finished. Named colors show while they're being built.
- **Some menu pictures stay original:** Teekan and Ackdarian ship pictures keep their original look on empire color.
- **Glows mostly stay vanilla.** Windows, lights and engine glows keep their original colors. Named colors also recolor Quameno's domes and Zenox's light strips; small glass or shield parts on Atuuk and Ackdarian ships stay vanilla.
- **Some named colors are subtle by nature.** Ackdarian Gold, Jade and Oxblood change thin trim, and Mortalen Navy changes small marks.
- **Named colors use 2K textures.** That keeps the download near 2 GB. Original and empire-color ships keep the game's own textures, so a few large ships are very slightly sharper in those at the closest zoom.
- **Big battles:** colored ships cost the same to draw as uncolored ones.

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Shipset Colors**, and open its mod settings. **Settings apply on the next game launch.**

### Ship colors

| Setting | Options | Default | What it does |
|---|---|---|---|
| AI empires pick named ship colors | On / Off | Off | Off: every empire's ships show its own empire color. On: in a new game, AI empires of a race with named colors pick one at random (or keep their empire color). Games already started keep their colors. |
| Empire emblems on hull crests | On / Off | On | On: where a Refreshed Ship Textures pack paints a crest on the hull (Mortalen warships), each empire's ships show its own flag emblem there. Off: the painted crest. |

## Compatibility

**Refreshed mods**

- [Refreshed Flags v2](Refreshed-Flags-v2): the natural partner. It has the Empire Color button, next to the flag, and ships follow the color you pick there. Without Flags v2, the empire color follows the flag, as in the base game.
- **Refreshed Ship Textures packs** ([Human](Refreshed-Ship-Textures-Human), [Zenox](Refreshed-Ship-Textures-Zenox), [Dhayut](Refreshed-Ship-Textures-Dhayut), [Mortalen](Refreshed-Ship-Textures-Mortalen)): **named colors aren't available for a race whose pack is installed.** This mod's named colors are repaints of the game's original textures, so on top of a pack they would cover its new art with the old. For that race, Ship Color offers **Empire Color** and **Original** only, and both follow the pack's new textures. An empire that already had a named color shows its empire color while the pack is installed, and gets its named color back if the pack is removed. Races without a pack keep all their named colors. Where a pack paints a crest on the hull (Mortalen), this mod puts each empire's emblem on it (see [Empire emblems on hull crests](#empire-emblems-on-hull-crests-new-in-22)).

**Other mods**

- **Ships from other mods:** only the game's own race shipsets have colors. Ships added by other mods keep their look.
- No known conflicts with other mods, and no load order needs.

**Saves**

- **Saves from 1.x:** empires that had no named color now follow their empire color, so their ships change look when you load the save. To keep the old look, pick **Original** for that empire in the Game Editor. Empires with a named color keep it.
- With [Positronic Matrix](https://steamcommunity.com/sharedfiles/filedetails/?id=3833406787) installed (optional), colors are kept inside the saved game, so they travel with a save you copy, share or rename.
- Without it, colors are saved next to your save file, as `<save name>.shipcolors.json`. If you copy a save to someone else, copy this file too. Without it the save loads fine, with every empire on its empire color.

## Troubleshooting

- **My 1.x save's ships changed color.** Empires with no named color now follow their empire color. Pick Original for them in the Game Editor to get the old look back.
- **A save lost its named colors after copying or moving it.** Without Positronic Matrix, copy the matching `.shipcolors.json` file into the same folder as the save.
- **An empire's ships are nearly black or gray.** Very dark and gray empire colors use the empire's secondary color; if that's dark too, pick a brighter empire color or a named color.
- **No Empire Color button on the new game page.** It's in [Refreshed Flags v2](Refreshed-Flags-v2).
- **A race or ship has no colors.** Only the game's own shipsets have colors, a few ships have no painted parts (see the table above), and ships from other mods keep their own look.
- **A race's named colors are gone from the Ship Color list.** A Refreshed Ship Textures pack for that race is installed: named colors only fit the game's original textures (see [Compatibility](#compatibility)). Disable the pack to get them back.
- **A Mortalen ship shows the painted shield, not my emblem.** The cruiser and carrier always do (their crest is mirrored). On other ships: check the setting **Empire emblems on hull crests**, and that the flag has an emblem on a plain field; a flag that is all pattern has none to cut out.
- **Lights or glass didn't change color.** That's expected for most glows and small glass parts (see "Good to know").

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**2.2.0 (2026-12-03)**
- New: empire emblems on hull crests. Where a Refreshed Ship Textures pack paints a crest on the hull (Mortalen warships: the white shield on the deck), each empire's ships show its own flag emblem there instead, and change with the flag. Shown on Empire Color and Original. The Mortalen cruiser and carrier keep the painted shield, because their crest is mirrored on both sides of the ship. New setting "Empire emblems on hull crests", on by default; off shows the painted crest.

**2.1.0 (2026-12-01)**
- With a Refreshed Ship Textures pack installed for a race, that race offers only Empire Color and Original. The named colors are repaints of the game's original textures and would cover the new ones. An empire that already had a named color shows its empire color instead, and gets the named color back if the pack is removed.
- Behind the scenes: ready for ship texture mods that give some ships (such as civilian ships) a look of their own. Empire colors, Original and named colors work on top of it.

**2.0.2 (2026-11-30)**
- Mod page: Positronic Matrix is no longer listed as a required item. It stays optional: with it, ship colors are kept inside the save. Nothing in the game changes.

**2.0.1 (2026-11-30)**
- Signed release: DW2 Mod Launcher can now confirm this update comes from the mod's author. Nothing in the game changes.

**2.0.0 (2026-11-28)**
- New default: every empire's ships show its empire color on the parts its race paints, AI empires included. Change an empire's color in the Game Editor and its ships follow at once; ship pictures in menus follow too.
- The Ship Color list starts with Empire Color and Original (the game's own look), then the named colors, which work as before.
- "AI empires pick named ship colors" is now off by default, so AI empires show their own empire color.
- All 14 shipsets: see the table under "Ships follow their empire's color" for what changes on each race.
- Faster battles with colored ships: colored ships now cost the same to draw as uncolored ones.
- The Ship Color list shows its ships in rows of three and always stays inside the game window.
- Saves from 1.x: empires with no named color now follow their empire color. Pick Original to keep the old look.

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
