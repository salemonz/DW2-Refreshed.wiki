**Ships lit by their star: a bright side and a dark side, real shadows on the hull, and filmic color, inspired by EVE Online.**

## At a glance

- **Current version:** [1.3.2](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Lighting-v1.3.2)
- **Steam Workshop:** [Refreshed Lighting](https://steamcommunity.com/sharedfiles/filedetails/?id=3836570075)
- **What it touches:** visual only. Nothing changes gameplay.
- **Saves:** safe to add to a game in progress. Works on new games and existing saves.
- **Requires:** [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases) (1.0.41 or newer for the setting pictures). Tested with Distant Worlds 2 version 1.3.8.4.

## What it does

In the base game the star's light comes down steeply from above, and a bright, even fill light lights up everything. Every ship looks evenly lit from every side. This mod relights the system view so ships have form: the star lights one side, the other side falls into shadow, and the superstructure casts shadows across the hull.

The same scene with the mod off (left) and on (right):

![The same scene with the mod off and on](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/same-scene-mod-off.jpg)

- **Light from the star's side.** The star's light comes in low from its direction instead of from overhead. What you look at is partly lit and partly in shadow.
- **Dark shadows, not gray ones.** The even fill light is cut way down. A faint cool light from the camera's side keeps hulls in shadow readable, so a ship never turns completely dark.
- **Ships shadow themselves.** Hull ribs, towers and superstructure cast crisp shadows onto the hull. Planets still cast shadows on ships in orbit.
- **Ambient occlusion.** Soft darkening in hull seams, between ribs and where superstructure meets the deck, for extra depth up close.
- **Filmic tone mapping.** Bright metal holds its detail instead of clipping to white, and dark areas stay dark instead of washing out to gray.
- **Glow carries the dark side.** Windows, running lights and glowing hull details stand out against the shadowed hull.
- **Star color.** Ships pick up the color of the star they're near, as in the base game. Red dwarfs give a warm orange-red light instead of pink.
- **Smooth zoom.** The system-wide view uses the same tone map, so the backdrop doesn't jump in brightness when you zoom out.
- **Galaxy map and main menu.** The galaxy map gets the filmic tone map too, with deeper blacks and clearer spiral arms. The main menu's ships and stations are lit like the rest of the game.

**Every race's ships.** It's all lighting, so every hull in the game gets it, with no new textures needed.

![Ships of several races under the new lighting](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/ships-several-races-under.jpg)

**The shadow side.** With the star behind a ship, the hull you see is in shadow, lit only by the faint cool fill and its own lights.

![A ship seen from its shadow side](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/ship-seen-shadow-side.jpg)

## Settings

Open the DW2 Mod Launcher, select Refreshed Lighting and open its mod settings. Settings apply the next time you start the game. In launcher 1.0.41 or newer, hover a choice to see a picture of it next to the others.

### Lighting

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Lighting style | Soft, Balanced, Dramatic | Balanced | Soft: light from higher up and lighter shadows, closest to the game's own look. Balanced: low star light from the side with dark shadows (the mod's look). Dramatic: harder, lower light, near-black shadows and stronger star colors. |
| Ambient occlusion | Off, Subtle, Strong | Subtle | Darkens creases, seams and the base of superstructure. Pick Off if you have crashes or a slow graphics card. |
| Filmic tone map | On or off | On | Film-like color response: bright metal without clipping to white, dark areas left dark. |
| Fine-tune by hand | On or off | Off | Use the sliders below instead of the Lighting style and Ambient occlusion choices. The sliders start from Balanced. |

### Fine-tuning

These sliders are used only while **Fine-tune by hand** is on. The launcher grays them out while it's off.

| Setting | Range | Default | What it does |
|---|---|---|---|
| Star light angle | 0 to 60 | 10 | Degrees the star's light comes down from the side. Low values give ships a lit side and a dark side. The base game is steep and varies by system. |
| Star light strength | 0.5 to 5 | 2 | Multiplier on the star's light. |
| Fill light | 0 to 1 | 0.3 | Multiplier on the even fill light. Lower gives darker shadows; 1 is the base game. |
| Shadow-side light | 0 to 0.5 | 0.05 | A faint cool light from the camera's side, so hulls in shadow still read. 0 turns it off. |
| Star color strength | 0 to 3 | 1 | How strongly the star's color tints ships. 1 is the game's color; higher makes red stars redder and blue stars bluer, at the same brightness. |
| Ambient occlusion strength | 0 to 3 | 0.5 | Darkens creases, seams and the base of superstructure. 0 turns it off; Subtle is 0.5, Strong 1.5. |
| Exposure | -2 to 3 | 0.9 | Works with the filmic tone map. In stops: +1 doubles the brightness. |
| Brightness | -0.5 to 0.5 | 0 | Works with the filmic tone map. Raising it lifts the shadows. |
| Contrast | 0 to 1 | 0.15 | Works with the filmic tone map. |

If you changed the sliders in a version before 1.3.0, your values stay in use until you pick a style or switch fine-tuning off.

## Compatibility

- **[Refreshed Visual Effects](Refreshed-Visual-Effects):** pairs well. Shields, beams and engines read clearly against the darker scene.
- **[Refreshed Planets and Stars](Refreshed-Planets-and-Stars):** pairs well. Planets and Stars looks right on the game's own lighting and best with this mod.
- **DW2-XL:** works with it, including its added star types. Refreshed Lighting loads after DW2-XL so XL's star entries don't undo the red dwarf light fix. The launcher handles this order for you.
- **Conflicts:** a mod that also changes the scene lights or the tone map will conflict.

## Troubleshooting

- **Crashes:** set **Ambient occlusion** to Off (or, with fine-tuning on, **Ambient occlusion strength** to 0) and see if they stop. Since 1.2.4 the effect switches itself off for the session if it fails while drawing, but turning it off is the first thing to try.
- **Low frame rate on a slow graphics card:** set **Ambient occlusion** to Off.
- **Too dark for your taste:** try the Soft lighting style. With fine-tuning on, raise **Shadow-side light**, **Fill light** or **Brightness**.
- **Red dwarfs look pink:** make sure Refreshed Lighting loads after DW2-XL in the launcher's mod list.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.3.2 (2026-11-19)**
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.

**1.3.1 (2026-11-17)**
- US spelling in the settings, the mod page and the mod's messages.

**1.3.0 (2026-11-15)**
- Simpler settings: pick a Lighting style (Soft, Balanced or Dramatic) and an Ambient occlusion level (Off, Subtle or Strong). Hover an option in the launcher to see a picture of it next to the others. Balanced and Subtle are the look so far.
- The old sliders are still there under "Fine-tune by hand". If you changed any of them before, your values stay in use until you pick a style or switch fine-tuning off.
- The pictures and the grayed-out sliders need DW2 Mod Launcher 1.0.41 or newer; older launchers show the settings without them.

**1.2.4 (2026-11-15)**
- Ambient occlusion is safer: if it ever fails while drawing, it now switches itself off for the session and writes a note to the mod's log, instead of crashing the game.
- The startup check for ambient occlusion now tests the exact shader versions the game draws with.

**1.2.3 (2026-11-12)**
- Fixed ships suddenly going fully dark (a "camera shadow") at some camera positions, and popping back as the camera moved.
- Planets and ships far from the current location no longer cast stray shadows onto nearby ships.

**1.2.2 (2026-11-09)**
- With DW2-XL, this mod now loads after XL, so XL's star entries no longer undo the red dwarf light fix.

Older versions are listed on the [Releases](https://github.com/salemonz/DW2-Refreshed/releases) page.
