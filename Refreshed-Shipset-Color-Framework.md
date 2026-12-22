**Ships wear their empire's color: every race's ships show their empire's color on the parts the race paints, picked per empire at new game setup or in the Game Editor. The engine behind Refreshed Ship Textures and Refreshed Vanilla Texture Color Schemes.**

## At a glance

- **Current version:** [3.1.3](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Shipset-Colors-v3.1.3)
- **Steam Workshop:** [Refreshed Shipset Color Framework](https://steamcommunity.com/sharedfiles/filedetails/?id=3833408745)
- **New name:** this mod was **Refreshed Shipset Colors** until 3.0.0. Its named colors moved to [Refreshed Vanilla Texture Color Schemes](Refreshed-Vanilla-Texture-Color-Schemes); install it to keep them.
- **What it touches:** ship looks only. It doesn't change any game data.
- **Existing saves:** safe to add to a running game and safe to remove (ships go back to the original look). Updating from 2.x: see [Compatibility](#compatibility).
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases). About 85 MB of disk space.
- **Tested with:** Distant Worlds 2 version 1.3.8.8.

Yes, GenAI is used in my workflow.

## What it does

### Ships follow their empire's color

Every empire's ships show its empire color: yours match your flag and borders, and every AI empire flies its own colors. It works on all 14 shipsets, with the game's own models and textures: the color is painted in as the game draws each ship.

- **Each race keeps its own style.** The color goes where the race's ships are painted, from thin trim to the whole hull (see the table below).
- **Whole-hull races stay deep.** On races painted all over, the empire color is kept as deep and muted as the original paint, so a bright red becomes a deep red and yellow a brass gold.
- **Lights and glows stay** as they are.
- **Live:** change an empire's color in the Game Editor (Primary Color) and its ships follow on the next frame.
- **Menus match:** ship pictures in selection panels, design lists and the Ship Color flyout are tinted too.
- **Black or gray empire colors** use the empire's secondary color, so ships don't vanish into dark armor.
- **Original** keeps the game's own look, for any empire you choose.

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

With a [Refreshed Ship Textures](#compatibility) pack installed, that race's new textures take the empire color instead, in the places the pack chose.

![Every shipset in its own empire's color](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/empire-colors-every-race.jpg)

![One Human cruiser in Original and four empire colors](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/empire-colors-one-ship.jpg)

### Ship Painter

On races with a [Refreshed Ship Textures](#compatibility) pack (Human, Zenox, Dhayut, Mortalen, Ackdarian, Teekan, Quameno, Wekkarus, Atuuk, Boskara, Gizurean, Haakonish, Ikkuro), you can paint your ships yourself. Open it with the **Ship Painter** button on the **Designs** window (beside Delete Selected), or with the **Ship Painter** button beside Ship Color in the Game Editor, which paints any empire. It needs the pack's latest version: older versions don't carry the painter's maps.

![The Ship Painter](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-painter.jpg)

- **Four colors:** **Main** (the main hull paint), **Secondary** (the second paint tone), **Accent** (trim and markings) and **Trim Lights** (the decorative lit lines; windows, hangars, engines and running lights keep their own colors). A race shows only the colors its pack offers: Human has no Trim Lights. Wekkarus hulls are bare metal; from 3.1.2 (with its pack's 1.0.1) the painted parts look like paint rather than colored chrome, and the unpainted parts keep their metal finish.
- **Pick a color:** select a color on the right, then click one of the 24 swatches, or **Empire Color 1** or **Empire Color 2** to make it follow your empire's colors (it changes with your flag). Each color has a strength slider, from the pack's own look (0%) to the full new color. Trim Lights also have a brightness slider; at 0 they go dark.
- **Preview any hull:** click a hull on the left. Nothing in the galaxy changes until you apply.
- **Apply:** to **All ships**, or only to **Warships**, **Civilian**, **Stations** or **Fighters**, so each group can wear its own color set. Troop transports count as warships; explorers, construction ships and tankers as civilian; defensive bases, mining and research stations as stations.
- **Color sets on ships:** a panel under the top bar lists the color set each group wears. Click a group to load its colors and preview one of its hulls.
- **Color sets:** the **Parent Color Set** list holds what your ships wear now, the built-in sets and your own. Load one, change it, then **Discard** to go back to it, or **Save as** under the name in **Current Color Set**. **Delete** removes one of your own sets (click twice). Your sets are files in `Documents\DW2 Refreshed\Ship Schemes`, one per set, and work in every game.
- **Built-in sets:** **Re-texture Baseline** (the pack's own look), **Empire Color** (your empire color on the same parts as without the painter: the accents, or the kelp hull on Ackdarian; it's what these races' ships wear until you apply something else), **Two empire colors** (main in Empire Color 2, accent and trim lights in Empire Color 1), and twelve standard sets: Navy & Gold, Imperial Red, Stealth (trim lights off), Arctic, Desert, Woodland, Royal Purple, Steel & Teal, Hazard, Ivory & Crimson, Deep Space and Frontier.
- **Flag:** change your flag right in the painter, in normal play too. With [Refreshed Flags v2](Refreshed-Flags) you get its full flag picker; without it, your race's own flags. Empire Color 1 is the flag's background; Empire Color 2 its other main color (usually the emblem).
- **Leaving:** **Done** or Escape. If you changed colors without applying or saving them, the painter asks first.
- **Saved with the game:** the colors you apply are kept in the save, like the Ship Color choice.

The Game Editor's **Ship Color** list offers the same color sets, each with a picture of the race's cruiser wearing it (your own sets show a color card), so you can give an AI empire a set in one click.

### Ship Color at new game setup

The Your Empire and Government page and the Refugee Fleet page get a **Ship Color** button in the flag's row. It opens a flyout with a labeled sample ship for each choice, in rows of three that always stay inside the game window: **Empire Color** (the default), **Original**, then any named colors installed.

**Looking for the Empire Color button?** It's in [Refreshed Flags v2](Refreshed-Flags), next to the flag. Ship Color follows the color you pick there, and the Empire Color sample in the flyout shows it.

![The Ship Color flyout on the new game page](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-new-game.jpg)

### Change colors mid-game

The Game Editor's empire page gets a **Ship Color** row with the same choices. Pick one and that empire's ships change right away, with no reload.

![The Ship Color row and flyout in the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-editor.jpg)

### Named colors

Named colors are hand-made repaints of each race's original ship textures, four per race. They come with [Refreshed Vanilla Texture Color Schemes](Refreshed-Vanilla-Texture-Color-Schemes), which needs this mod. With it installed they appear in the Ship Color flyout after Empire Color and Original.

On a race whose **Refreshed Ship Textures** pack is installed, the named colors would paint the old art over the new, so they show **grayed out**, marked **Vanilla textures only**, with a line under the flyout naming the pack that replaced them. Empire Color and Original still work on that race and follow the pack's new textures.

![Named colors grayed out on a retextured race](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-vanilla-only.jpg)

### AI empires

AI empires fly their own empire colors. On races the Ship Painter can paint, about half of them fly a random color set instead in a new game: a built-in set, or one you saved (setting **AI empires pick Ship Painter color sets**, on by default). To have them pick named colors instead, install Refreshed Vanilla Texture Color Schemes and turn on **AI empires pick named ship colors** (see [Settings](#settings)): in a new game, each AI empire of a race with named colors then picks one at random, or keeps its empire color. Pirates keep their own ships.

### Empire emblems on hull crests

Some [Refreshed Ship Textures](#compatibility) packs paint a crest on the hull: the white shield on the deck of Mortalen warships. With this mod, each empire's ships show **their own flag's emblem** there instead, cut out of the flag in its own colors with a dark outline so it reads on the armor.

- **Follows the flag:** change an empire's flag and its ships show the new emblem a moment later.
- **Empire Color and Original:** the emblem shows in both. Ships being built show the painted crest.
- **Mortalen:** the destroyer, battleship, frigate, escort and troop transports carry it, and the carrier on the flanks of its aft spine (from Refreshed Ship Textures: Mortalen 1.0.1). The cruiser keeps the painted shield: its crest is drawn once and mirrored on both sides of the ship, so an emblem would come out folded in half.
- **Flags with no clear emblem** (a plain field) keep the painted crest.
- **Off switch:** the setting **Empire emblems on hull crests** (see [Settings](#settings)).

![The empire's flag, the painted crest, and the flag's emblem on a Mortalen destroyer](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/hull-emblem.jpg)

### For texture mod makers

Any mod can give its textures empire colors, texture sets per ship model and hull crests by shipping a `paint-manifest.json` in its mod folder, as the Refreshed Ship Textures packs do. This mod finds it on its own; no load order or link is needed. Any mod can also add named colors by shipping textures at `ShipColors/<Race>/<Color>/<original texture name>`, as Refreshed Vanilla Texture Color Schemes does.

### Good to know

- **Ships being built** keep the original colors on empire color and take the color when they're finished.
- **Some menu pictures stay original:** Teekan and Ackdarian ship pictures keep their original look on empire color.
- **Glows stay vanilla.** Windows, lights and engine glows keep their original colors.
- **Big battles:** colored ships cost the same to draw as uncolored ones.

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Shipset Color Framework**, and open its mod settings. **Settings apply on the next game launch.**

### Ship colors

| Setting | Options | Default | What it does |
|---|---|---|---|
| AI empires pick Ship Painter color sets | On / Off | On | On: in a new game, AI empires of a race the Ship Painter can paint keep their empire color or, about half the time, take a color set at random: a built-in set or one you saved. Games already started keep their colors. |
| AI empires pick named ship colors | On / Off | Off | Off: every empire's ships show its own empire color. On: in a new game, AI empires of a race with named colors pick one at random (or keep their empire color). Named colors come from Refreshed Vanilla Texture Color Schemes; without it this does nothing. Games already started keep their colors. |
| Empire emblems on hull crests | On / Off | On | On: where a Refreshed Ship Textures pack paints a crest on the hull (Mortalen warships), each empire's ships show its own flag emblem there. Off: the painted crest. |

## Compatibility

**Refreshed mods**

- [Refreshed Vanilla Texture Color Schemes](Refreshed-Vanilla-Texture-Color-Schemes): adds four named colors per race for the original textures. It needs this mod.
- [Refreshed Flags v2](Refreshed-Flags): the natural partner. It has the Empire Color button, next to the flag, and ships follow the color you pick there. Without Flags v2, the empire color follows the flag, as in the base game. The Ship Painter's Change flag button opens its flag picker (version 1.1 or later; earlier, your race's own flags).
- **Refreshed Ship Textures packs** ([Human](Refreshed-Ship-Textures-Human), [Zenox](Refreshed-Ship-Textures-Zenox), [Dhayut](Refreshed-Ship-Textures-Dhayut), [Mortalen](Refreshed-Ship-Textures-Mortalen), [Ackdarian](Refreshed-Ship-Textures-Ackdarian), [Teekan](Refreshed-Ship-Textures-Teekan), [Quameno](Refreshed-Ship-Textures-Quameno), [Wekkarus](Refreshed-Ship-Textures-Wekkarus), [Atuuk](Refreshed-Ship-Textures-Atuuk), [Boskara](Refreshed-Ship-Textures-Boskara), [Gizurean](Refreshed-Ship-Textures-Gizurean), [Haakonish](Refreshed-Ship-Textures-Haakonish), [Ikkuro](Refreshed-Ship-Textures-Ikkuro)): each pack ships the maps this mod uses, so its new textures take the empire color and the Ship Painter's colors, and Mortalen's hull crests take the empire's emblem. Named colors for that race show grayed out (see [Named colors](#named-colors)). An empire that had a named color shows its empire color while the pack is installed, and gets its named color back if the pack is removed.

**Other mods**

- **Ships from other mods:** only the game's own race shipsets have colors. Ships added by other mods keep their look.
- No known conflicts with other mods, and no load order needs.

**Saves**

- **Updating from 2.x (Refreshed Shipset Colors):** empires with a named color show their empire color until Refreshed Vanilla Texture Color Schemes is installed, then get their named color back. The choice is kept in the save either way.
- **Saves from 1.x:** empires that had no named color now follow their empire color. To keep the old look, pick **Original** for that empire in the Game Editor.
- With [Positronic Matrix](https://steamcommunity.com/sharedfiles/filedetails/?id=3833406787) installed (optional), colors are kept inside the saved game, so they travel with a save you copy, share or rename.
- Without it, colors are saved next to your save file, as `<save name>.shipcolors.json`. If you copy a save to someone else, copy this file too. Without it the save loads fine, with every empire on its empire color.

## Troubleshooting

- **My named colors are gone after updating.** They moved to [Refreshed Vanilla Texture Color Schemes](Refreshed-Vanilla-Texture-Color-Schemes). Install it and your empires get them back.
- **A race's named colors are grayed out and marked "Vanilla textures only".** A Refreshed Ship Textures pack for that race is installed: named colors only fit the original textures. Disable the pack to use them.
- **A save lost its colors after copying or moving it.** Without Positronic Matrix, copy the matching `.shipcolors.json` file into the same folder as the save.
- **An empire's ships are nearly black or gray.** Very dark and gray empire colors use the empire's secondary color; if that's dark too, pick a brighter empire color.
- **No Empire Color button on the new game page.** It's in [Refreshed Flags v2](Refreshed-Flags).
- **A race or ship has no colors.** Only the game's own shipsets have colors, a few ships have no painted parts (see the table above), and ships from other mods keep their own look.
- **The Ship Color button is missing on the new game page, with a "Ship color button failed" error.** Update to 3.1.3 or later. Older versions failed when a translation or another mod changed the game's "Empire Flag" or "Fleet Flag" text.
- **No Ship Painter button.** It shows only for races with a Refreshed Ship Textures pack installed and up to date (the mod's status may say a pack "has older painter masks": update that pack). Gizurean and other races without a pack have no painter.
- **A painted color doesn't show on some parts.** Machinery (turret bodies, engine housings), glass, lights, decals and wear marks keep their look under any paint, by design. Dark colors on dark hulls (Navy or Black on Dhayut or Mortalen as the main color) barely show.
- **A Mortalen ship shows the painted shield, not my emblem.** The cruiser always does (its crest is mirrored). On other ships: check the setting **Empire emblems on hull crests**, and that the flag has an emblem on a plain field.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**3.1.3 (2026-12-22)**
- Fixed: the Ship Color button was missing from new-game setup, with an error message, when a translation or another mod changed the game's "Empire Flag" or "Fleet Flag" text.

**3.1.2 (2026-12-09)**
- Ship Painter: on races whose hulls are bare metal (Wekkarus, with Refreshed Ship Textures: Wekkarus 1.0.1 or later), painted areas now read as paint instead of colored chrome, so bright colors and white come out as chosen and stay visible on the shadow side. Unpainted parts keep their metal finish.

**3.1.1 (2026-12-05)**
- Ship Painter: Empire Color now paints the same parts of the ship as the plain empire color mode, so Ackdarian ships wear the empire color on their hull, not only on their gold trim. Races with a Refreshed Ship Textures pack now draw their empire color through the painter, so it looks the same in the painter's preview and in space.

**3.1.0 (2026-12-05)**
- New: the Ship Painter. Paint your empire's ships in up to four colors: Main, Secondary, Accent and Trim Lights (the decorative lights), each with a strength slider. Pick from 24 swatches or follow your Empire Color 1 or 2. Works on races with a Refreshed Ship Textures pack (Human, Zenox, Dhayut, Mortalen, Ackdarian; update the pack to its latest version). Open it with the Ship Painter button on the Designs window, or beside Ship Color in the Game Editor for any empire.
- Ship Painter: preview the colors on any hull before applying them, then apply them to all ships or only to Warships, Civilian, Stations or Fighters, so each group can wear its own color set. A panel lists the color set each group wears; click one to edit it.
- Ship Painter: 12 ready-made color sets (Navy & Gold, Imperial Red, Stealth, Arctic, Desert, Woodland, Royal Purple, Steel & Teal, Hazard, Ivory & Crimson, Deep Space, Frontier), plus Empire Color, Two empire colors and Re-texture Baseline (the pack's own look). Save your own under a name; they're kept in Documents\DW2 Refreshed\Ship Schemes and work in every game. Colors you apply are kept in the save.
- Ship Painter: change your flag right there, in normal play too. With Refreshed Flags v2 you get its full flag picker; without it, your race's flags.
- Ship Painter: leaving with colors not yet applied asks first.
- The Game Editor's Ship Color list now also offers the color sets, each with a picture of the race's cruiser wearing it (or a color card for your own sets).
- New setting "AI empires pick Ship Painter color sets" (on by default): in a new game, about half the AI empires of races the painter can paint fly a random color set; the rest keep their empire color. Pirates keep their own ships.

**3.0.0 (2026-12-03)**
- Renamed to Refreshed Shipset Color Framework. The named colors (Crimson, Gunmetal and the others, four per race) moved to their own mod, Refreshed Vanilla Texture Color Schemes. Subscribe to it to keep them. This mod is now about 84 MB instead of 2 GB.
- Without the color schemes mod, every race offers Empire Color and Original. An empire that had a named color shows its empire color instead, and gets the named color back once the color schemes mod is installed.
- On a race that a Refreshed Ship Textures pack replaces, the Ship Color list now shows the named colors grayed out and marked "Vanilla textures only", with a line saying why they're off.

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
