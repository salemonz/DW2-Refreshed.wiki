**Developed worlds come alive: small civilian craft stream between traffic hub stations in low orbit, down to the planet, out to your spaceports, and away into space and back.**

![Craft round an Ackdarian traffic hub over an ocean world](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/craft-round-ackdarian-traffic.gif)

## At a glance

- **Current version:** [1.0.0](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Orbital-Traffic-v1.0.0)
- **Steam Workshop:** [Refreshed Orbital Traffic](https://steamcommunity.com/sharedfiles/filedetails/?id=3842774959)
- **What it touches:** visual only. No real ships, nothing to select, nothing that changes gameplay or game data.
- **Existing saves:** safe to add to or remove from games in progress. Nothing from this mod is stored in your save.
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases), 1.0.41 or newer to see the setting pictures.
- **Tested with:** Distant Worlds 2 version 1.3.8.8.

## What it does

Zoom in on a colony. Every one has civilian craft coming and going; at a billion people it gets the rest:

- **Traffic hubs:** small twin-disc stations just above the atmosphere. Craft fly in and out of the gap between the two discs from any direction.
- **Streams:** two-way lanes of small craft between every pair of hubs, on gentle arcs round the planet. Traffic is uneven, like real traffic: loose groups with gaps between, craft easing out of a hub, cruising, and slowing to dock.
- **Down to the planet:** a light stream from each hub to the surface and back.
- **Your spaceports:** a few streams run between the hubs and the colony's own spaceports, in and out along the edges of a docking bay, leaving the middle to the game's own ships.
- **Comings and goings:** at every colony and outpost, from the day it is founded, civilian craft come in from a way out and dock at a hub or one of the colony's spaceports, or land on the planet where there are no hubs. Others leave and head off into space.

![A Haakonish hub on the horizon, with craft streaming past](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/haakonish-hub-horizon-craft.jpg)

Streams fanning out from a hub across the planet:

![Streams of craft fanning out from a Gizurean hub](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/streams-craft-fanning-out.gif)

### Every race its own

All 14 races with their own ships (the 13 playable races and the Shakturi) have their own hub, styled after their stations: round, square, hexagonal, a star, a triangle, a jellyfish bell, a thorned seed pod, a crowned crag and more. The craft come in three sizes taken from each race's own civilian ships, with a few lit windows and engine glow.

A colony uses its owner's race, so its hubs match the empire's own ships and stations. Pirate colonies use Human hubs and craft.

![The traffic hub of every race](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/traffic-hub-every-race.jpg)

![A Gizurean hub over a desert world](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/gizurean-hub-desert-world.jpg)

### Growth, decline and war

Traffic grows with the colony, in steps:

| Population | Hubs | Craft arriving and leaving (Normal density) |
|---|---|---|
| Under 1 billion, and outposts | none | about 17 |
| 1 billion | 3 | about 17 |
| 2.5 billion | 4 | about 30 |
| 5 billion | 5 | about 45 |
| 8 billion | 6 | about 60 |

- **Streams thicken** as the colony grows, and each new hub spreads the craft over more streams.
- **No flicker:** a hub is only taken away when the population falls well below its line.
- **Built and taken apart:** a new hub is built in a few seconds, filling in from the base. When a colony shrinks, a hub is taken apart.
- **War:** when a colony is attacked or invaded, no new craft set out, those already flying finish their trips, and traffic picks up again a while after the fighting ends. The hubs stay. A hub lost during the fighting explodes in a small fireball.

### Day and night

Hubs and craft are lit by the system's star, with a soft sheen on their hulls, and fall into the planet's shadow on the night side. There the hubs' windows and floodlights come up in each race's own light color, and a ring of small landing lights marks the gap where the traffic flies in. In sunlight the lights stay soft. Hubs drift slowly round the planet.

![A Haakonish hub on the night side, over the city lights](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/traffic/haakonish-hub-night-side.jpg)

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Orbital Traffic**, and open its mod settings. Hover a setting to see a picture of what it does (launcher 1.0.41 or newer). **Settings apply on the next game launch.**

| Setting | Options | Default | What it does |
|---|---|---|---|
| Orbital traffic | On, Off | On | Shows civilian traffic round colonies and outposts in the planet view, with traffic hubs from a billion people. Off: nothing is drawn. |
| Traffic density | Light, Normal, Busy | Normal | How many craft fly. Light has half as many as Normal; Busy about half again as many. Traffic also grows with the colony's population. |
| Traffic hubs at most | 3, 4, 5, 6 | 6 | The most traffic hubs a colony gets. Every hub sends craft to every other hub, so more hubs means more streams. Craft arriving and leaving still follow the colony's population. |

## Good to know

- **Kept subtle on purpose:** busy enough to read as life, never covering the planet. Craft are small next to the game's ships and show best zoomed in close. Craft too small to see fade out instead of flickering, and nothing is drawn once you zoom out to the system.
- **First appearance:** the first time a colony comes into view after launching, the traffic takes a few seconds to appear while its shader compiles in the background.
- **Performance:** a few draws per colony on screen, a small fraction of a millisecond per frame. Only the craft flying are drawn.
- **No spoilers:** nothing is drawn round planets you haven't explored, and craft only use spaceports you can see.

## Compatibility

- **Works alone.**
- **[Refreshed Planets and Stars](Refreshed-Planets-and-Stars):** pairs well. The traffic sits just above its atmospheres and clouds.
- **[Refreshed Lighting](Refreshed-Lighting):** pairs well. The traffic is lit by the same star light.
- **DW2-XL:** works with it (same races and ships).
- **Conflicts:** none known. It draws its own traffic and changes none of the game's ships, stations or shaders.

## Troubleshooting

- **No traffic at all:** you need to have explored the planet and be zoomed in to the planet view. Hubs and streams need a billion people; smaller colonies only have small craft coming and going, which show best zoomed in close. Check that **Orbital traffic** is on, and give it a few seconds after the first colony comes into view.
- **Traffic stopped:** the colony is under attack or being invaded. Traffic picks up again a while after the fighting ends.
- **Too busy or too quiet:** change **Traffic density**, or lower **Traffic hubs at most**.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.0.0 (2026-12-20)**
- Hub lights now show in each race's own color (cyan, blue and green lights were coming out mint, violet and yellowish).
- Hub windows and floodlights are softer in sunlight and brighter on the night side.
- Small landing lights ring the gap of each hub, where the traffic flies in.
- Gizurean and Teekan hubs have new deck textures: finer carapace plates for the Gizurean, calm rings of deck panels for the Teekan.
- Hubs and craft shade smoothly on curved surfaces instead of facet by facet, with a faint sun highlight and edge light.

**0.9.8 (2026-11-30)**
- Signed release: DW2 Mod Launcher can now confirm this update comes from the mod's author. Nothing in the game changes.

**0.9.7 (2026-11-25)**
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**0.9.6 (2026-11-25)**
- Much lighter on the graphics card: only the craft actually flying are drawn, and craft too small or out of view to show are skipped. The streams carry as much traffic as before.
- The first look at a colony of each race no longer waits for its traffic art to load.
- About four times as many civilian craft come and go between space and the hubs and spaceports, at every colony size and density.
- Every colony now has civilian craft coming and going from the day it is founded, outposts included, not only worlds of a billion people. Where there are no hubs they land on the planet, or use its spaceport.
- Civilian craft coming and going far out now simply grow in and out of view, with no warp stretch or glow.
- Fixed: traffic no longer shows round planets you haven't explored, or flies to spaceports you can't see.
- Fixed: traffic stayed off if you had played with Refreshed Visual Effects and then switched it off.

**0.9.5 (2026-11-22)**
- No changes in game. The Workshop page's pictures now come from this wiki page.

**0.9.4 (2026-11-21)**
- Fixed: loading a save while looking at a planet could start its traffic from the previous game's numbers.
- Fixed: the game you left could stay in memory until you opened a planet view in the new one.

**0.9.3 (2026-11-20)**
- Fixed: after loading another save or starting a new game, colonies could show the previous game's hub count and traffic for a while.

**0.9.2 (2026-11-20)**
- Fixed: hubs and traffic no longer show up round planets and moons with no colony. Looking at any world in a system with a colony drew that colony's traffic round the world in view instead.

**0.9.1 (2026-11-20)**
- Fixed: traffic hubs and craft no longer show up among the warp streaks when you follow a ship in hyperspace after it leaves a colony's system.

**0.9.0 (2026-11-19)**
- First release, on Steam and in DW2 Mod Launcher's Browse Mod Catalog.

Yes, GenAI is used in my workflow.
