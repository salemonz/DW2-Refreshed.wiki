**Four hand-made color schemes for every race's ships, 56 in all, for players who keep the game's own ship textures. Pick one per empire at new game setup or in the Game Editor.**

## At a glance

- **Current version:** [1.0.0](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Vanilla-Color-Schemes-v1.0.0)
- **Steam Workshop:** [Refreshed Vanilla Texture Color Schemes](https://steamcommunity.com/sharedfiles/filedetails/?id=3850254985)
- **What it touches:** ship looks only. Art only: no code, and no game data changed.
- **Existing saves:** safe to add to a running game and safe to remove.
- **Requires:** [Refreshed Shipset Color Framework](Refreshed-Shipset-Color-Framework) and the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases). About 1.8 GB of disk space.
- **Tested with:** Distant Worlds 2 version 1.3.8.8.

Yes, GenAI is used in my workflow.

## Where these came from

These colors used to come with **Refreshed Shipset Colors**. In version 3.0.0 that mod became [Refreshed Shipset Color Framework](Refreshed-Shipset-Color-Framework), and the colors moved here, so players who don't use them skip the 1.8 GB download. If your empires had named colors in a 2.x game, install this mod and they come back.

## What it does

Every shipset gets four named colors. They are full recolors of the game's own ship textures: warships, civilian ships, stations and bases, turrets, engines and cargo pods. The framework draws them and lists them in its **Ship Color** flyout after Empire Color and Original, on the Your Empire and Government page, the Refugee Fleet page and the Game Editor's empire page.

| Race | Named colors |
|---|---|
| Ackdarian | Gold, Jade, Obsidian, Oxblood |
| Atuuk | Aubergine, Brass, Forest, Oxblood |
| Boskara | Autumn, Bone, Ember, Indigo |
| Dhayut | Crimson, Ivory, Royal, Steel |
| Gizurean | Crimson, Emerald, Steel, Violet |
| Haakonish | Bone, Rust, Sand, Steel |
| Hive (and Crazed Hive Insectoids) | Blood, Iron, Verdant, Violet |
| Human | Crimson, Gunmetal, Olive, Purple |
| Ikkuro | Burgundy, Charcoal, Navy, Sand |
| Mortalen | Gunmetal, Khaki, Navy, White |
| Quameno (and Securan) | Bone, Forest, Oxblood, Plum |
| Teekan | Brick, Lavender, Sage, Slate |
| Wekkarus | Bone, Clay, Graphite, Olive |
| Zenox | Acid, Crimson, Magenta, Orange |

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-2.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-3.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-4.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-5.jpg)

![Recolored ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/recolored-ships-6.jpg)

### AI empires

AI empires fly their own empire colors by default. To have them pick named colors, turn on **AI empires pick named ship colors** in the framework's settings ([Settings](Refreshed-Shipset-Color-Framework#settings)): in a new game, each AI empire of a race with named colors picks one at random, or keeps its empire color. Pirates keep their own ships.

### Good to know

- **Ships being built** show the named color too.
- **Glows mostly stay vanilla.** Named colors also recolor Quameno's domes and Zenox's light strips; small glass or shield parts on Atuuk and Ackdarian ships stay vanilla.
- **Some colors are subtle by nature.** Ackdarian Gold, Jade and Oxblood change thin trim, and Mortalen Navy changes small marks.
- **2K textures.** The colors use 2K textures, which keeps the download near 1.8 GB. Ships on Empire Color or Original keep the game's own textures, so a few large ships are very slightly sharper in those at the closest zoom.

## Vanilla textures only

These colors are repaints of the game's original textures. A **Refreshed Ship Textures** pack replaces a race's textures with new art, and a named color on top would paint the old art back over it. So on a race whose pack is installed ([Human](Refreshed-Ship-Textures-Human), [Zenox](Refreshed-Ship-Textures-Zenox), [Dhayut](Refreshed-Ship-Textures-Dhayut), [Mortalen](Refreshed-Ship-Textures-Mortalen), [Ackdarian](Refreshed-Ship-Textures-Ackdarian), [Teekan](Refreshed-Ship-Textures-Teekan), [Quameno](Refreshed-Ship-Textures-Quameno), [Wekkarus](Refreshed-Ship-Textures-Wekkarus), [Atuuk](Refreshed-Ship-Textures-Atuuk), [Boskara](Refreshed-Ship-Textures-Boskara), [Gizurean](Refreshed-Ship-Textures-Gizurean), [Haakonish](Refreshed-Ship-Textures-Haakonish), [Ikkuro](Refreshed-Ship-Textures-Ikkuro)), the Ship Color flyout shows the named colors **grayed out**, marked **Vanilla textures only**, with a line naming the pack. That race keeps Empire Color and Original, which follow the pack's new textures. Every other race keeps all four colors.

An empire that already had a named color on such a race shows its empire color while the pack is installed, and gets the named color back if the pack is removed.

![Named colors grayed out on a retextured race](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/colors/ship-color-flyout-vanilla-only.jpg)

## Settings

This mod has no settings of its own. The framework's **AI empires pick named ship colors** decides whether AI empires use these colors (see [AI empires](#ai-empires)).

## Compatibility

- [Refreshed Shipset Color Framework](Refreshed-Shipset-Color-Framework): required. It draws the colors and adds the Ship Color button and Game Editor row.
- **Refreshed Ship Textures packs:** see [Vanilla textures only](#vanilla-textures-only).
- **Ships from other mods:** only the game's own race shipsets have colors. Ships added by other mods keep their look.
- No known conflicts with other mods, and no load order needs.

**Saves**

- **Safe to add or remove.** Without this mod, empires with a named color show their empire color; the choice stays in the save and comes back when the mod is installed again.
- Where colors are saved (inside the save with Positronic Matrix, or in a `.shipcolors.json` file beside it) is up to the framework: see its [Compatibility](Refreshed-Shipset-Color-Framework#compatibility).

## Troubleshooting

- **No named colors in the Ship Color flyout.** Check that both this mod and Refreshed Shipset Color Framework are enabled in the DW2 Mod Launcher, then restart the game.
- **A race's colors are grayed out and marked "Vanilla textures only".** A Refreshed Ship Textures pack for that race is installed (see [Vanilla textures only](#vanilla-textures-only)). Disable the pack to use them.
- **Lights or glass didn't change color.** That's expected for most glows and small glass parts (see "Good to know").

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.0.0 (2026-12-03)**
- First release. The named ship colors (four per race) that used to come with Refreshed Shipset Colors, now in their own mod. Needs Refreshed Shipset Color Framework 3.0.0 or later.

Full history: [Releases](https://github.com/salemonz/DW2-Refreshed/releases).
