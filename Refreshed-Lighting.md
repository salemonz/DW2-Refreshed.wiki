**Ships lit by their star: a bright side and a dark side, real shadows on the hull, and filmic color, inspired by EVE Online.**

## At a glance

- **Current version:** [1.3.5](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Lighting-v1.3.5)
- **Steam Workshop:** [Refreshed Lighting](https://steamcommunity.com/sharedfiles/filedetails/?id=3836570075)
- **What it touches:** visual only. Nothing changes gameplay.
- **Saves:** safe to add to a game in progress. Works on new games and existing saves.
- **Where you see it:** the system view up close (ships, stations, planets), the system-wide view, the galaxy map's tone map and the main menu's scene. The ship designer keeps the game's own lighting.
- **Requires:** [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases) (1.0.41 or newer for the setting pictures). Tested with Distant Worlds 2 version 1.3.8.4.

## What it does

In the base game the star's light comes down from high above, and a bright, even fill light lights up everything. Every ship looks evenly lit from every side, so hulls look flat. This mod relights the system view so ships have form: the star lights one side, the other side falls into shadow, and the superstructure casts shadows across the hull.

The same ship, same camera, same star. The star is beyond the ship, to the upper left:

![The same ship in the base game and with Refreshed Lighting](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/compare.jpg)

In the base game the side facing you is lit almost as brightly as the side facing the star. With this mod, only the faces turned to the star are lit; the near flank is in shadow, and the windows and running lights stand out against it.

## How the lighting works

A system view in Distant Worlds 2 is lit by three lights. This mod changes all three and adds one of its own.

### The star's light (key light)

Each system's star lights everything near it from one direction, in the star's own color. The base game brings this light in steeply, from high above, so the tops of ships are lit and both flanks get about the same light.

This mod keeps the direction the light comes from (it still comes from the star) but brings it in low, about 10° above the horizon with the Balanced style. That gives every hull a lit side and a dark side, and long shadows across the deck. The light is also stronger (twice the game's), because it now carries the whole scene.

### The even fill light (ambient)

The base game adds an even light from every direction. It's the main reason everything looks flat: shadows never get darker than mid-gray. This mod cuts it to about a third (Balanced), so shadows are dark.

### The shadow-side light

With the fill light cut, a hull facing away from the star would turn black. So the mod adds a faint, cool light from the camera's direction. It's just enough to read the shape of a hull in shadow: its panels and outline show, but it never looks lit. Turn it up with **Shadow-side light** if you find shadows too dark.

![A ship seen from its shadow side, base game above, this mod below](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/shadow-side.jpg)

Above, the star is behind the ship (top left). The base game lights the hull facing you anyway. With this mod it's in shadow, lit only by the faint cool light and its own lights.

### Shadows

Ships already cast shadows in the base game, but its shadow settings are so coarse that small shadows vanish. The mod uses four shadow levels (cascades) instead of one, with tighter settings, so hull ribs, towers and superstructure cast crisp shadows on the ship itself. Planets still cast shadows on ships in orbit. Objects far from the current location (which the game draws pulled in and shrunk) no longer cast stray shadows onto nearby ships.

### Ambient occlusion

Ambient occlusion darkens the places light has trouble reaching: hull seams, the gaps between ribs, the base of a tower. It adds depth up close and is hard to see from far away. It's strongest on ribbed, blocky hulls (Human) and subtle on smooth, curved ones (Gizurean, Ackdarian). It's the one part of the mod with a cost of its own on a slow graphics card, and the first thing to turn off if you ever have crashes. Since 1.2.4, if it fails while drawing it switches itself off for the session instead of crashing.

### Filmic tone mapping

The renderer works out light in a range much wider than a screen can show; tone mapping squeezes it down. The game's own tone map lifts the dark areas and lets bright metal clip to flat white. The mod's filmic tone map (ACES, the curve used in film and many modern games) rolls bright areas off gently, so lit metal keeps its detail, and leaves dark areas dark.

![The same ship with the filmic tone map off and on](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/tone-map.jpg)

The backdrop is a little darker with it too, since the game's lift is gone. Changing this setting needs a game restart.

### Star color

Ships pick up the color of the star they're near, as in the base game. The mod keeps those colors (and can strengthen them, see **Star color strength**) and fixes one: red dwarfs gave a pinkish light in the base game, and now give a warm orange-red. Saves started before you installed the mod get the fixed colors too.

![The same ship under a yellow star, a red super giant and a blue giant](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/star-colors.jpg)

### The other views

- **System-wide view:** it has its own lights, which the mod leaves alone, but it gets the same tone map, so the backdrop doesn't jump in brightness as you zoom out of a location.
- **Galaxy map:** the filmic tone map with deeper blacks, and the light streaks that drew a faint X through every star are off. The galaxy's art itself comes from the game or from [Refreshed Galaxy and Overlays](Refreshed-Galaxy-and-Overlays).
- **Main menu:** the ships and stations behind the menu are lit like the rest of the game.
- **Ship designer:** unchanged; it keeps the game's own lighting.

**Every race's ships.** It's all lighting, so every hull in the game gets it, with no new textures needed.

![Ships of several races under the new lighting](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/ships-several-races-under.jpg)

## Choosing a look

- **Start with Balanced.** It's the look the mod was made for.
- **Soft** if you find Balanced too dark at your usual zoom, or want something closer to the base game with real shadows.
- **Dramatic** for the strongest look: lower, harder light, near-black shadows and stronger star colors. Best for screenshots and close zoom.
- **Ambient occlusion:** Subtle is a good default. Strong deepens the creases further. Off if you have a slow graphics card or crashes.
- **Fine-tune by hand** if a style is close but not quite: turn it on and the sliders start from Balanced. The table below gives each style's values, so you can start from one and adjust.

| Slider | Soft | Balanced | Dramatic |
|---|---|---|---|
| Star light angle | 25 | 10 | 6 |
| Star light strength | 1.6 | 2 | 2.4 |
| Fill light | 0.6 | 0.3 | 0.12 |
| Shadow-side light | 0.12 | 0.05 | 0.02 |
| Star color strength | 1 | 1 | 1.3 |
| Exposure | 0.9 | 0.9 | 0.8 |
| Brightness | 0.03 | 0 | 0 |
| Contrast | 0.1 | 0.15 | 0.3 |

Ambient occlusion levels: Off 0, Subtle 0.5, Strong 1.5.

## Settings

Open the DW2 Mod Launcher, select Refreshed Lighting and open its mod settings. Settings apply the next time you start the game. In launcher 1.0.41 or newer, hover a setting to see a picture of what it changes. Click a picture below to see it full size.

The style pictures show the same ship lit from the side, so the top is lit and the near flank is in shadow: the differences are in that flank. The slider pictures show a low value above and a high one below.

### Lighting

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Lighting style | Soft, Balanced, Dramatic | Balanced | How hard the star light is and how dark the shadows are. Soft: light from higher up and lighter shadows, closest to the game's own look. Balanced: low star light from the side with dark shadows (the mod's look). Dramatic: harder, lower light, near-black shadows and stronger star colors.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-soft.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-soft.jpg" width="200" alt="Lighting style: Soft"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-balanced.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-balanced.jpg" width="200" alt="Lighting style: Balanced"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-dramatic.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/lighting-style-dramatic.jpg" width="200" alt="Lighting style: Dramatic"></a> |
| Ambient occlusion | Off, Subtle, Strong | Subtle | Darkens creases, seams and the base of superstructure; most visible up close. Pick Off if you have crashes or a slow graphics card. The pictures compare each level with Off on a close-up.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-off.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-off.jpg" width="200" alt="Ambient occlusion: Off"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-subtle.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-subtle.jpg" width="200" alt="Ambient occlusion: Off and Subtle"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-strong.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/occlusion-strong.jpg" width="200" alt="Ambient occlusion: Off and Strong"></a> |
| Filmic tone map | On or off | On | Film-like color response: bright metal without clipping to white, dark areas left dark. Off uses the game's own tone map. Needs a game restart.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/filmic-tone-map.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/filmic-tone-map.jpg" width="320" alt="Filmic tone map off and on"></a> |
| Fine-tune by hand | On or off | Off | Use the sliders below instead of the Lighting style and Ambient occlusion choices. The sliders start from Balanced. |

### Fine-tuning

These sliders are used only while **Fine-tune by hand** is on. The launcher grays them out while it's off.

| Setting | Range | Default | What it does |
|---|---|---|---|
| Star light angle | 0 to 60 | 10 | Degrees the star's light comes down from the horizon. Low values give ships a lit side and a dark side and long shadows; high values light the tops and both flanks, closer to the base game (which is steep and varies by system).<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-light-angle.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-light-angle.jpg" width="320" alt="Star light angle 0 and 45"></a> |
| Star light strength | 0.5 to 5 | 2 | Multiplier on the star's light: how bright the lit side is. The shadow side doesn't change.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-light-strength.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-light-strength.jpg" width="320" alt="Star light strength 1 and 5"></a> |
| Fill light | 0 to 1 | 0.3 | Multiplier on the game's even fill light. Lower gives darker shadows; 1 is the base game. A small effect on its own, since the low star light does most of the work.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/fill-light.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/fill-light.jpg" width="320" alt="Fill light 0 and 1"></a> |
| Shadow-side light | 0 to 0.5 | 0.05 | A faint cool light from the camera's side, so hulls in shadow still read. 0 turns it off; high values tint the shadow side blue.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/shadow-side-light.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/shadow-side-light.jpg" width="320" alt="Shadow-side light 0 and 0.3"></a> |
| Star color strength | 0 to 3 | 1 | How strongly the star's color tints ships, at the same brightness. 0 is white light, 1 the game's color; higher makes red stars redder and blue stars bluer. The picture is under a red super giant.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-color-strength.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/star-color-strength.jpg" width="320" alt="Star color strength 0 and 2.5"></a> |
| Ambient occlusion strength | 0 to 3 | 0.5 | Darkens creases, seams and the base of superstructure. 0 turns it off; Subtle is 0.5, Strong 1.5.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/ambient-occlusion-strength.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/ambient-occlusion-strength.jpg" width="320" alt="Ambient occlusion strength 0 and 3"></a> |
| Exposure | -2 to 3 | 0.9 | Works with the filmic tone map. Overall brightness in stops: +1 doubles it. Raises lit and shadowed areas alike.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/exposure.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/exposure.jpg" width="320" alt="Exposure 0 and 2"></a> |
| Brightness | -0.5 to 0.5 | 0 | Works with the filmic tone map. Raising it lifts the dark areas, the backdrop included; lowering it crushes them.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/brightness.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/brightness.jpg" width="320" alt="Brightness -0.25 and 0.35"></a> |
| Contrast | 0 to 1 | 0.15 | Works with the filmic tone map. Spreads lit and dark areas further apart. A gentle effect.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/contrast.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/lighting/settings/contrast.jpg" width="320" alt="Contrast 0 and 1"></a> |

If you changed the sliders in a version before 1.3.0, your values stay in use until you pick a style or switch fine-tuning off.

## Performance

No frame-rate cost measured. With 120 ships on screen it ran faster than with the game's own shadow settings. Ambient occlusion is the only part with a cost of its own; on a slow graphics card, set it to Off.

## Compatibility

- **[Refreshed Visual Effects](Refreshed-Visual-Effects):** pairs well. Shields, beams and engines read clearly against the darker scene.
- **[Refreshed Planets and Stars](Refreshed-Planets-and-Stars):** pairs well. Planets and Stars looks right on the game's own lighting and best with this mod; its skies were tuned under this mod's tone map.
- **[Refreshed Galaxy and Overlays](Refreshed-Galaxy-and-Overlays):** works together. Galaxy and Overlays draws the galaxy map's art; this mod sets the map's tone map.
- **DW2-XL:** optional, not required. Works with it, including its added star types. Refreshed Lighting loads after DW2-XL so XL's star entries don't undo the red dwarf light fix. The launcher handles this order for you.
- **Conflicts:** a mod that also changes the scene lights or the tone map will conflict. ReShade and similar tools add their own grading on top; turn them off first if something looks wrong.

## Troubleshooting

- **Crashes:** set **Ambient occlusion** to Off (or, with fine-tuning on, **Ambient occlusion strength** to 0) and see if they stop. Since 1.2.4 the effect switches itself off for the session if it fails while drawing, but turning it off is the first thing to try.
- **Low frame rate on a slow graphics card:** set **Ambient occlusion** to Off.
- **Too dark for your taste:** try the Soft lighting style. With fine-tuning on, raise **Shadow-side light** first (it lifts only the shadow side), then **Fill light** or **Brightness**.
- **Ships look flat again:** check that **Fine-tune by hand** isn't on with a high **Star light angle** or **Fill light**.
- **Red dwarfs look pink:** make sure Refreshed Lighting loads after DW2-XL in the launcher's mod list.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.3.5 (2026-11-30)**
- Mod page: DW2-XL is now listed as optional. Refreshed Lighting never needed it; it only loads after XL when both are on. Nothing in the game changes.

**1.3.4 (2026-11-30)**
- Signed release: DW2 Mod Launcher can now confirm this update comes from the mod's author. Nothing in the game changes.

**1.3.3 (2026-11-22)**
- Clearer setting pictures in the launcher: each lighting style and ambient occlusion level shows plainly how it differs, and the filmic tone map and every fine-tuning slider now have a picture too.
- The mod page and the wiki explain each part of the lighting in more detail.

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

Yes, GenAI is used in my workflow.
