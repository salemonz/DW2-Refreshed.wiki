**Combat visuals you can read at a glance: shields that shimmer when hit and shatter when they fail, armor damage you can see, ships that die in stages, and strike craft trails you can follow.**

## At a glance

- **Current version:** [1.0.47](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.47)
- **Steam Workshop:** [Refreshed Visual Effects](https://steamcommunity.com/sharedfiles/filedetails/?id=3835033391)
- **What it touches:** visual only. Nothing changes damage, range, accuracy, or who wins a fight.
- **Saves:** safe to add to a game in progress. Works on new games and existing saves.
- **Requires:** [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases). Tested with Distant Worlds 2 version 1.3.8.8.

## What it does

In the base game every hit aims at the exact center of a ship, shields fizzle in the center of the ship, and most battles come down to thick colored beam bars and random fireballs. This mod rebuilds combat visuals so you can read a battle at a glance: who's shielded, who's burning, what's firing, and what's about to die.

Nearly everything is drawn by new shaders written for this mod, and it covers all 463 ship and station models in the game. Inspired by EVE Online, X4, Homeworld, Starsector and Star Trek.

Every comparison below is the same scene with the mod off (left) and on (right).

![The same battle with the mod off and on](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/same-battle-mod-off.jpg)

### Shields

- **A real shield shell.** Every hull gets a closed shell shaped to it, near invisible until struck.
- **Shots stop at the shield.** Beams, bolts and missiles end on the shell while it's up, with a shimmer where they struck.
- **Missed shots don't just end.** They keep flying and fade out past their target.
- **Five shimmer styles,** each with its own color and character: early shields in crude amber, mainline shields in watery cyan, advanced shields in oily violet, rippling green or glassy silver.

![Shield shimmer where shots strike](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/shield-shimmer-where-shots.gif)

**Shield collapse.** The shell shatters into shards when it fails, and shots reach the hull until it recharges.

![A shield shattering into shards](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/shield-shattering-into-shards.gif)

### Hits

- **Hits spread across the hull.** Each shot lands at its own point instead of at the ship's center.
- **Armor burns.** Hits leave heated patches that cool from orange to red, so you can see armor damage happening.
- **Missile craters** with a scorched middle and a glowing torn edge.
- **Different weapons, different hits.** Energy bolts pop, kinetic slugs glance off shields with a quick glint and a small ripple and leave a glowing pinpoint in armor, and beams hold a bright contact point.

### Weapons

- **Beams:** thin, unbroken lances that shoot out, strike and vanish, instead of thick colored bars that hang in space. Each family has its own pattern woven round the line: tendrils on Shatterforce, coils on Phased, waves on Graviton, arcs on Electromagnetic. Fusion beams throb in three surges. They start at the turret, with a small muzzle glow. Point defense beams are quick, thin flicks.
- **A color for every family:** red Thuon beams, orange Particle, gold Shatterforce, lime Fusion, green Dealbreaker, turquoise Phased Array, sky blue Star, blue Phaser, violet Graviton, magenta Resonant Graviton, pink Omega. Blasters, ion weapons and energy torpedoes are colored the same way, with matching muzzle flashes and shield hits. Weapons recolored by another mod keep that mod's color.

![Weapon colors in earlier versions of this mod and now](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/weapon-family-colors.jpg)

*Each weapon in versions of this mod before 1.0.43 (before) and in 1.0.45 (after), enlarged.*

- **Bolts:** 52 direct-fire weapons in six styles that climb with tech level, from plain kinetic needles and energy bolts up to darts, comets and exotic shapes. Energy bolts are glowing drops in the weapon's color.
- **Kinetic slugs:** thin and white-hot, so they don't read as beams or energy bolts. Cannons fire warm tracers with a tongue of fire at the muzzle, rail guns fire white darts trailing blue sparks, Hail Cannons fire machine gun bursts, and point defense guns and autocannons fire streams of tracers. Bolts and slugs fly straight from the gun to the spot they hit.
- **Missiles:** a hot engine streak and a thin smoke trail along the path they actually fly, so you can watch a salvo leave the tubes and curl onto its target. They pop when shot down.

![A missile salvo with engine streaks and smoke trails](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/missile-salvo-engine-streaks.gif)

- **Energy torpedoes:** 43 weapons in five looks: Flare, Star, Rays, Vortex and Tendrils. Volatile packets of energy barely held together. They break up in sparks when shot down.

![Energy torpedoes in flight](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/energy-torpedoes-flight.gif)

- **Area weapons:** a torn cloud of energy in the weapon's color fills the area it damages, and you can still see the ships inside, instead of a purple ball that hides them. Ion bursts crackle with lightning, and gravity bursts pull light inward to a dark core. The burst plays only where the shot lands.

![An ion burst and a gravity burst among a group of ships](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/area-weapon-bursts.gif)

### Ships

**Engine plumes** (EVE Online inspired). Short, see-through layers of streaked exhaust, white-hot at the nozzle with each engine family's color, instead of long pale ribbons.

- **Shaped to each engine.** A plume takes the shape of its own nozzle on every race's ships and starts inside the engine, so it doesn't poke through the housing.
- **Zenox ports.** Every Zenox plume is a triangle that starts from the glowing core of its exhaust port, matching the ports painted by [Refreshed Ship Textures: Zenox](Refreshed-Ship-Textures-Zenox).
- **Thrust in stages.** An idling engine glows; the plume lights up in stages as the ship gets under way, grows a tail at full thrust, and cools down for a few seconds after it stops.

![Engine plumes at full thrust, then cooling down](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/engine-plumes-layered.gif)

**Warp** (Star Trek inspired). Ships stretch along their heading into a flash, then snap back on arrival, in the color of their drive.

![A ship warping out](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/ship-warping-out.gif)

**Strike craft trails** (Homeworld inspired). Fine engine ribbons and flares, so you can find fighters in a battle and tell them from missile smoke.

![Strike craft with engine trails](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/strike-craft-engine-trails.gif)

**Running lights** (EVE Online inspired). Soft glows in place of solid dots, each race with its own lighting language. They fade away at distance.

- **Every ship carries navigation lights, as at sea.** Each ship of every race has a steady pair of sidelights at its widest point, a masthead light forward, a stern light, a second masthead aft on long hulls, and on warships the race's own red warning on its highest point. Masthead and stern lights are white with a hint of the race's color; sidelights take the race's color. A race's own lights and patterns stay as they are: the new lights only fill in roles a race was missing, every one placed on the hull. A light with a special role always comes with its mirrored twin, so ships of one race read alike.
- **Human ships carry the full set as ships at sea do.** Green to starboard and red to port (a Human tradition: other races' sidelights are their own color on both sides), white on the tower and at the stern, all steady, while the yellow hull markers strobe. Like a real ship's, the sidelights show only from ahead and their own side, the stern light only from behind, and the tower lights only from ahead and the sides. Battleships, carriers, cruisers, Pioneers and passenger liners also carry a second, lower masthead light forward, as real ships over about 50 meters do, on the deck lamp fitting [Refreshed Ship Textures: Human](Refreshed-Ship-Textures-Human) paints there. Refuelers carry a red light for their dangerous cargo, and red warning lights on station spires blink slowly, once every four seconds.
- **Every race has its own rhythm:**
  - **Shakturi:** one heartbeat for the whole race, in deep red. Every Shakturi ship and station in view swells twice and rests, all together.
  - **Ikkuro:** gold lights with a red echo: a flash answered by a fainter one.
  - **Haakonish:** green, with a quick rising red triple flash as their warning. Escorts, frigates, destroyers and cruisers, which have no running lights at all in the base game, carry green lights at the corners of the hull and along its top, flashing in pairs like the race's other ships.
  - **Gizurean:** the royal hive. Most Gizurean lights never light at all in the base game; now every light flashes pale gold, like the hulls' windows, all together on a quick double beat. Every ship carries a pair of steady gold sidelights at its widest point; warships carry a red pair on top, knocking hard on the same beat, and stations their top lights; refuelers keep their top pair a steady red. Docking lanes have gold edges with a toxic green glow chasing in toward the bay. Made to match [Refreshed Ship Textures: Gizurean](Refreshed-Ship-Textures-Gizurean).
  - **Pirates:** scavenged white and red bulbs, an erratic red strobe, and navigation lights that sputter.
  - **Independents:** plain white, with a slow red blink.
  - **Quameno:** lagoon light. Every light rests at a faint cool white, and a slow glow drifting from bow to stern tints it blue-violet as it passes, like light moving through water. Battleships, carriers and cruisers carry a red warning light on top that swells as the blue-violet glow flows past, never blinking, for the most peaceful race in the galaxy. Civilian ships show steady navigation lights (a white masthead and stern light, blue-violet sidelights), and refuelers a red masthead. Stations glow the same cool white, with breathing red warning lights on their highest and outermost points, and their docking lanes stay violet. The Securan fly Quameno ships, so theirs match. Made to match [Refreshed Ship Textures: Quameno](Refreshed-Ship-Textures-Quameno).
  - **Zenox:** calm light from within, never flashing. Steady pale aqua-white lights with a faint, slow ripple from bow to stern; the same aqua-white wingtip lights on the outer engine spikes or side fins; rose warning lights on fin and spire tips that slowly breathe in and out. Stations add steady side markers and cool white work lights by their docking bays (amber on mining stations), and their docking lanes are pale aqua with a cool white pulse gliding along them. Made to match [Refreshed Ship Textures: Zenox](Refreshed-Ship-Textures-Zenox), whose painted light fittings these lights sit on.
  - **Boskara:** running dark. Their hulls glow molten orange in the cracks, so their lights are a cold teal, dark most of the time, each opening now and then in a slow dim swell like an eye in the dark. Warships and stations carry a deep red warning on their highest point (stations also on their outermost) that flares and slowly cools like an ember. Civilian ships show steady navigation lights (a white masthead and stern light, teal sidelights), and refuelers a red masthead. Docking lanes have dim teal edges with a slow magma-orange glow creeping in toward the bay, like lava along a channel. Made to match [Refreshed Ship Textures: Boskara](Refreshed-Ship-Textures-Boskara).
  - **Teekan:** salvaged fixtures, every lamp taken off something else, on uneven timing with a light or two that sputters like bad wiring. Warships carry one warm white, the navy having at least standardized its lamps, with a red warning light on top that catches like a bad contact each time it comes on. Civilian ships show proper navigation lights (a white masthead and stern light, sodium sidelights) that burn steady and now and then sputter, and every other light is a mismatched bulb: sodium, warm white, cool white or amber, different on every ship, like the strings of bulbs painted on their hulls. Refuelers keep a steady red masthead, the one light they keep in good repair, and mining ships and constructors carry an amber work beacon that now and then misses a beat. Spaceports are lit warm white and the mining and research stations wear the mismatched bulbs, with red warning lights on their highest and outermost points. Docking lanes are edged with mismatched bulbs, with a warm comet chasing along them. Made to match [Refreshed Ship Textures: Teekan](Refreshed-Ship-Textures-Teekan).
  - **Dhayut:** amber lights placed where they read from above: on the tips of each ship's arms, prongs and legs, along the top of its spine, and at the stern. On warships the tip lights flash in two alternating sets, like a spider walking; civilian ships flash theirs together on a steady beat so they can be seen. The spine lights flicker nervously now and then, and the widest tips glow red, staying dark, then twitching twice. Stations glow dim with a slow brightening that travels across them, with red warning lights on their highest and outermost points. Docking lanes are dim red-amber: an arriving ship is reeled in by amber pulses that speed up as it closes in, a departing ship gets a slow sweep outward, and a red pair blinks at the mouth of a bay in use. Made to match [Refreshed Ship Textures: Dhayut](Refreshed-Ship-Textures-Dhayut).
  - **Mortalen:** lantern gold and heraldic red, like a monument lit at night. Warships carry steady gold lanterns in pairs, and every few seconds a slow brightening marches from stern to bow one pair at a time, like a procession, holding a moment at the bow, where a red beacon slowly breathes; a red warning light breathes on the mast. Troop transports keep their lanterns steady, with no march. Civilian ships sail by the rules with proper navigation lights: a white masthead and stern light, gold sidelights, and slowly blinking red warnings, with a red masthead on refuelers. Stations are lit with gold lanterns and a slow brightening that walks once round them every twelve seconds like a sentry, with red warning lights breathing on their highest and outermost points. Docking lanes are marked by dim crimson bars, with paired gold lights stepping in toward the bay at a measured pace and a steady gold pair at the mouth of a bay in use. Made to match [Refreshed Ship Textures: Mortalen](Refreshed-Ship-Textures-Mortalen).
  - **Ackdarian:** the working lights of a harbor people. Warships carry steady sea-foam lights, with a slow swell rolling from bow to stern like a wave every eight seconds and a red warning light on top flashing one second in four. Civilian ships show proper navigation lights (a white masthead and stern light, sea foam sidelights, red warnings) and warm work lights elsewhere, sea foam on the Curiosity colony ship. Mining ships and constructors flash amber work beacons like a rotating beacon, freighters show a slower amber beacon only while docking or leaving, and refuelers carry a red masthead light. Stations glow with warm work lights and red warning lights on their outermost points, and each spaceport has a lighthouse on its highest point: one flash every 6 seconds on a small port, two every 10 on a star base, three every 15 on a star citadel. Docking lanes are marked like a harbor channel: amber buoys on an arriving ship's left and sea foam on its right, flashing slowly down the line, warm white lights stepping in toward the bay, and a steady white pair at the mouth of a bay in use. Made to match [Refreshed Ship Textures: Ackdarian](Refreshed-Ship-Textures-Ackdarian).
  - **Wekkarus:** the deep sea. Every light burns steady and dim in pale aqua-white. Warships carry one red lure at the bow that slowly swells and fades, like a deep-sea fish; battleships, carriers and cruisers add a red warning light on top that glimmers softly at uneven times, like a deep-sea creature. Civilian ships carry no lure, only steady navigation lights (a white masthead and stern light, aqua sidelights), and refuelers a red masthead. Stations stay steady, with staggered red warnings on their highest and outermost points and their outer lights breathing slowly, like a tide. Docking lanes are aqua with a slow cool white swell gliding in toward the bay. Made to match [Refreshed Ship Textures: Wekkarus](Refreshed-Ship-Textures-Wekkarus).
  - **Atuuk:** lantern light. Every light is a warm amber lantern burning steady, each at its own brightness with a slow, slight flicker, as if hand-fitted, and now and then one dims and recovers like a lamp being trimmed. Warships and stations keep a red lantern on their highest point, and battleships on their wingtips too, flickering and trimmed like the amber ones. Civilian ships carry amber sidelights and a white masthead, and refuelers a red masthead. Docking lanes are lantern amber, with warm white lanterns carried in toward the bay. Made to match [Refreshed Ship Textures: Atuuk](Refreshed-Ship-Textures-Atuuk).
- **True colors.** Many ships in the base game show the empire color on lights meant to have their race's own, or have an empire-colored copy drawn over them that washes them out. Each light now shows the color its ship design gives it.

![Running lights strobing on a ship](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/running-lights-strobing-ship.gif)

### Stations

**Docking lanes.** Every docking bay gets a lane of faint lights in space along its approach, so you can see where ships come and go.

- **Each race has its own lanes:** colors, one to three rows of chase lights, and rhythm.
- **Parking spots:** ships docked out in open space sit over a small box of lights flashing in unison.
- **Station running lights:** Ackdarian, Haakonish and pirate stations, which had none, now have running lights in their race's colors and flash patterns. Derelict stations stay dark.

![Docking lanes at a station](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/docking-lanes-at-station.gif)

### Planets

**Planetary shields.** A faint shell of hexagon cells just outside a shielded planet's atmosphere, with a soft rim and cells fading slowly in and out at rest.

- **Hits show what the shield did.** In Distant Worlds 2 a planetary shield never runs down: it takes a fixed amount off every bomb. A bomb it stops whole lights a small cluster of cells, with the grid fading out around it. A bomb too strong for it lights the shell more weakly and flies on to the ground. A bomb that wins the shield's penetration roll leaves only a flicker of cells as it passes.
- **Collapse.** Damage that gets through wears down the planet's facilities, and a damaged shield generator gives no shield at all. When that happens the shell fails across the planet from the last hit, and it comes back when the generator is repaired.
- **The game's own shell is hidden** while this one is drawn, so the two never show together.

![Bombs striking a planetary shield](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/planetary-shield-hits.gif)

![A planetary shield collapsing](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/planetary-shield-collapse.gif)

**Bombardment.** Only bombardment weapons ever fire at planets. Bombs that reach the ground leave their mark where they land:

- **A flash** that cools from white to orange, sized to the damage that got through.
- **A slow shockwave,** a faint, broken ring of dust crawling out across the surface.
- **A firestorm** that flickers, breaks up and dies down over about 15 seconds.
- **A blackened scar** that fades out over about a minute.
- **Turning with the planet,** and spread over the side facing the attackers instead of landing side by side.

These sit on top of [Refreshed Planets and Stars](Refreshed-Planets-and-Stars)' long-term planet damage (its scorched ground, fires and haze), which is unchanged.

![Bombardment impacts on a planet, sped up](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/bombardment-impacts.gif)

### Damage

The lava-core look is gone. Hulls scorch with blackened sections that keep their panel detail, burn through in patches, and carry thin red-orange edges that glow during battle and cool afterward.

![Hull damage on a ship](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/hull-damage-ship.gif)

**Hull breaches.** A crippled ship leaks, as a sign it's close to dying.

- **Venting.** Below half hull, one or two breaches vent pale jets of atmosphere that spread into fading gas.
- **Fire.** In the last few percent of hull, two or three breaches catch fire: short pillars of rolling flame, white-hot at the hull.
- **After the battle,** the fire dies down within seconds and the venting thins, but keeps leaking until the hull is repaired.
- **Stations** get more breaches, not bigger ones.

![A crippled cruiser venting and burning](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/hull-breaches-venting-burning.gif)

### Death

Ships no longer just vanish in one fireball. They die in stages, and nothing is ever seen to simply disappear.

- **The lead-up.** Small blasts build across the hull into larger ones, timed to the ship's size: escorts go quickly, capital ships take longer, stations longest of all.
- **The finale.** A final blast with a bright flash, a shockwave and a spray of sparks. Each fireball opens with a white pop that briefly lights the hull around it, billows out and cools.
- **Breaking apart.** Most ships break at their narrow points (wings, booms, pods) into charred pieces with glowing torn edges. The pieces drift apart and slow to a stop, then each goes up in its own blast or behind a flash.
- **Stations** stay whole: explosions spread across the hull, small fires burn on it, then the core goes critical and the station disappears in a large whiteout.
- **Reactor colors.** Explosions take the color of the ship's best reactor: ember for fission, blazing orange for fusion, gold, rose, plasma blue, teal and violet for the more advanced reactors. Hive ships die in toxic green.
- **Strike craft** die in a small, quick flash.
- **Space creatures** die like living things: their glow flickers out, soft clouds in their color drift off, and a gentle flash covers the change to their carcass, which sheds faint glowing motes for a while.
- **Wreckage** the game leaves behind is drawn smaller, to fit the ship it came from, and other ships keep clear of a dying ship until the explosion is over.
- **Less explosion noise.** The constant fireballs from ordinary hits are gone. Shield shimmer and armor burns already show when a ship or station is taking hits.

![A cruiser dying in stages: blasts building across the hull, the final flash and the glow fading](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/ship-death-cascade.gif)

### Construction

Ships don't pop in fully formed under a gray construction grid. They start as open space and build out from the stern in uneven blocks, with islands ahead of the work and holes left behind it. Bare gray frame comes first, finished hull follows, and the running lights come on when it's done.

![A ship partly built](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/ship-partly-built.jpg)

![A ship building out from the stern](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/ship-building-out-stern.gif)

![A ship near the end of construction](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/vfx/ship-near-end-construction.jpg)

### At any zoom

Effects are built to read from fleet view as well as up close. Beams, missiles and engines thin to fine lines of light in the distance instead of swelling into blobs.

### Credits

The fireballs are the mod's own fluid simulations. Some lead-up blasts come from Distant Worlds: Universe, and a backup fireball, used only if the mod's own art can't load, is from Unity Labs' free effects (CC0). Everything else was made for this mod.

## Settings

Every effect is on by default. In the DW2 Mod Launcher, open the mod's settings to switch any of them off and get the game's own look for that effect instead. A change takes effect after a restart.

| Group | Switches |
|---|---|
| Weapons | Beams, Bolts and slugs, Missiles, Energy torpedoes, Area weapon bursts |
| Hits | Shield shimmer, Armor hits |
| Ships | Ship deaths, Hull damage and construction, Engine plumes, Strike craft trails, Warp, Running lights, Docking lanes |
| Planets | Planetary shields |

With shield shimmer off, shots still stop at the shield as long as any weapon look is on.

## Compatibility

- **[Refreshed Lighting](Refreshed-Lighting):** pairs well. Shields, beams and engines read clearly against its darker scene.
- **[Refreshed Planets and Stars](Refreshed-Planets-and-Stars):** pairs well. Weapon fire and death explosions draw correctly over planet rings, and bombardment marks sit on top of its planet damage, which stays as it is.
- **Other mods:** tested alongside a list of 23 mods with no conflicts. Troop Logistics works with it, and Settings Keeper is not needed.
- **XL:** its renamed weapons get the same looks and family colors. Weapons XL recolored, such as Ion Cannons and Shatterforce, keep XL's color.
- **Weapons from other mods:** weapons that use the game's stock bolt art, or whose names include one of the game's weapon families, should pick up a matching style. Only XL's have been tested.
- **Conflicts:** none known. The mod replaces none of the game's files: its shaders and art sit under its own names and are swapped in from code, and a shader of ours that fails to load leaves the game's own in place.
- **Load order:** no special order needed.

## Troubleshooting

- **Engine plumes look like the game's own and the game's status line shows a warning:** the mod's art files didn't load. Unsubscribe and resubscribe on the Workshop (or reinstall the mod folder), then restart the game.
- **Frame rate drops in big fights:** expected to a degree. The effects cost roughly 5 ms a frame in a 200-ship fight.
- **Weapon effects missing:** make sure you're on the latest version, and check the mod's settings in the launcher: an effect switched off there shows the game's own look.
- **Don't like one of the effects:** switch it off in the mod's settings (see Settings above).

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**[1.0.47](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.47) (2026-12-23)**
- Zooming out while a station or ship is exploding no longer leaves its hull stuck on screen at close-up size until the final blast. Pieces of a broken ship also stay in place in the system view.
- Stations and ships now explode in full when seen from far out. Past a certain zoom, the blasts and the final flash were missing, and a large station just vanished.
- Area weapon bursts also show from far out now. They were missing past the same zoom.
- Loading a save right after starting the game is safer: the mod's shader preparation no longer touches ship materials the game is still loading. No visible problem was ever seen from it.

**[1.0.46](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.46) (2026-12-20)**
- Small and fighter Forge Rail Batteries now fire like the rest of their family: white darts trailing blue sparks, with a cold blue-white flash. They used to look like cannons.
- A little less work in large games: the check for ghost ships now looks only at the ships in view, not every ship in the galaxy.

**[1.0.45](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.45) (2026-12-16)**
- Energy bolts have rounded noses. Up close, their glow used to be cut off flat at the front.

**[1.0.44](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.44) (2026-12-16)**
- Beams, energy bolts and ballistic weapons are easier to tell apart. Every beam is now one unbroken line between the ships, with its character woven round it: tendrils on Shatterforce, coils on Phased, waves on Graviton, arcs on Electromagnetic. Shatterforce no longer fires as separate pulses. Energy bolts are rounder glowing drops, and slugs are thin and white-hot.
- Guns have proper muzzle flashes: a tongue of fire on cannons, a cold blue-white spark on rail guns. Rail gun slugs are white darts trailing blue sparks, and cannon shells are warm streaks. Slugs are smaller, and their trails no longer show through the ship that fired them. Hail Cannons fire machine gun bursts, and point defense guns and autocannons fire streams of tracers. Damage and rate of fire are unchanged.
- Bolts and slugs fly straight from the gun to the spot they hit, instead of curving toward it on the way. Slugs are easier to see from far away.
- Area weapons burst as a full, torn cloud of energy filling the area they damage, instead of flat rings around the ships. Ion bursts are laced with lightning, and gravity bursts still fall into a dark core.

**[1.0.43](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.43) (2026-12-15)**
- Beams no longer fill a battle with lines. A beam now shoots out from its weapon, strikes, thins to a hairline and is gone in about half a second; the heaviest beams hold a little longer. Shield flashes, glows and burns wait for the beam to arrive. Damage and timing in the game are unchanged.
- Shatterforce beams fire as a burst of three short pulses that fly to the target, instead of a line joining the two ships.
- Fusion beams throb in three strong surges.
- Energy weapons show their colors instead of bleaching to white, and each family has a color of its own: red Thuon beams, orange Particle, gold Shatterforce, lime Fusion, green Dealbreaker, turquoise Phased Array, sky blue Star, blue Phaser, violet Graviton, magenta Resonant Graviton and pink Omega. Blasters, ion weapons and energy torpedoes are colored the same way, along with their muzzle flashes and shield hits. Weapons recolored by another mod keep that mod's color.
- Area weapons burst as a thin shockwave in the weapon's color that shows how far the damage reaches, instead of a purple ball that hides the ships inside. Ion bursts crackle with lightning, and gravity bursts pull light inward to a dark core. New launcher option: Area weapon bursts.
- Area weapons no longer burst as the shot leaves the gun; the burst only plays where it lands.
- Point defense beams are quick, thin flicks instead of staying lit.
- Beams that miss end just past their target instead of crossing the battle.
- A beam no longer stretches across the screen when its target, or the ship firing it, jumps away.

**[1.0.42](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.42) (2026-12-12)**
- Human carriers light the mast lights on their island again.
- Added navigation lights no longer float above the hull where a ship's own light was in the way: they move to a clear spot on the plating (most visible on the Human destroyer and small troop transport).

**[1.0.41](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.41) (2026-12-12)**
- Every ship of every race carries a full set of navigation lights: steady sidelights at its widest point, a masthead light forward, a stern light, a second masthead aft on long hulls, and on warships the race's red warning on its highest point. Each race's own lights stay; the new ones only fill in what was missing, and every one sits on the hull.
- Gizurean running lights match [Refreshed Ship Textures: Gizurean](Refreshed-Ship-Textures-Gizurean): pale gold lights flashing together on a quick double beat like a hive, steady gold sidelights, red warnings knocking on the same beat, and gold docking lanes with a toxic green chase.
- Running lights are consistent across each race's ships: a light with a special role always comes with its mirrored twin.
- Each race has its own red warning: Quameno red swells as the glow passes, Wekkarus red glimmers at uneven times, Dhayut red twitches twice, Atuuk red is a lantern among the amber ones, Boskara red flares and cools like an ember.
- New light themes for Ikkuro (gold with a red echo), Haakonish (green with a rising red triple flash), Shakturi (deep red heartbeat), pirates (scavenged bulbs and an erratic red strobe) and independents (white with a slow red blink). Haakonish escorts, frigates, destroyers and cruisers, which had no running lights at all, now carry green lights at the corners and along the top of the hull.

**[1.0.40](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.40) (2026-12-11)**
- Fewer shader recompiles: this mod's ship shaders now have their own place in the game's shader cache, so playing a session without it (another mod list or profile) no longer makes the game rebuild every ship shader the next time it's on. The first launch after updating builds them once.

**[1.0.39](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.39) (2026-12-11)**
- Boskara running lights match [Refreshed Ship Textures: Boskara](Refreshed-Ship-Textures-Boskara): cold teal lights that stay dark and open in slow dim swells, deep red warnings breathing on the highest point of warships and stations, and teal docking lanes with a slow magma-orange glow creeping in.

**[1.0.38](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.38) (2026-12-10)**
- Atuuk running lights match [Refreshed Ship Textures: Atuuk](Refreshed-Ship-Textures-Atuuk): steady warm amber lanterns, each with its own brightness and a slight flicker, red beacons breathing slowly on the highest point of warships and stations, and lantern amber docking lanes.

**[1.0.37](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.37) (2026-12-10)**
- Human battleships, carriers, cruisers, Pioneers and passenger liners carry a second, lower masthead light forward: a steady white seen from ahead and the sides, on the deck lamp fitting [Refreshed Ship Textures: Human](Refreshed-Ship-Textures-Human) paints there.

**[1.0.36](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.36) (2026-12-09)**
- Wekkarus running lights match [Refreshed Ship Textures: Wekkarus](Refreshed-Ship-Textures-Wekkarus): steady, dim pale aqua-white lights, a red lure swelling at the bow of warships, slowly breathing red warnings on large warships and stations, and aqua docking lanes with a slow cool-white swell.
- Station running lights and docking lanes now show at the game's usual station view for every race, not only when zoomed in close.
- Red port and green starboard sidelights are now for Human ships only. Other races show sidelights in their own color on both sides, and Ackdarian docking lanes use amber and sea foam buoys.

**[1.0.35](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.35) (2026-12-09)**
- Quameno running lights match [Refreshed Ship Textures: Quameno](Refreshed-Ship-Textures-Quameno): a faint cool white with a blue-violet glow drifting from bow to stern, slowly breathing red warnings on large warships and stations, and navigation lights on civilian ships. The Securan, who fly Quameno ships, match too.

**[1.0.34](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.34) (2026-12-08)**
- Teekan running lights match [Refreshed Ship Textures: Teekan](Refreshed-Ship-Textures-Teekan): salvaged fixtures, warm white on warships with a red warning that catches like a bad contact, navigation lights and mismatched bulbs on civilian ships, an amber work beacon on mining ships and constructors, red warnings on stations, and docking lanes edged with mismatched bulbs.

**[1.0.33](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Visual-Effects-v1.0.33) (2026-12-07)**
- Ship deaths are rebuilt: chains of blasts timed to each ship's size, a final flash with a shockwave and sparks, and explosions in the color of the ship's reactor (toxic green for the Hive).
- Most ships break at their narrow points into charred pieces with glowing torn edges that drift apart and go up one by one. Stations stay whole, burn, and go out in a large whiteout.
- New explosion art made for the mod; strike craft die in a small flash; space creatures die like living things.
- Ships no longer fly into a dying ship for its wreckage, and the game's wreckage is drawn smaller to fit the ship.
- New launcher options switch off any of 14 effects for the game's own look (see Settings).
- The mod no longer replaces any of the game's files, and a shader of ours that fails to load leaves the game's in place.
- Fixed: a stall of up to a second the first time a station died. Large battles run faster.

**1.0.32 (2026-12-04)**
- Ackdarian running lights follow their own theme, the working lights of a harbor people: a slow sea-foam swell along warships with a red warning on top, navigation lights and amber work beacons on civilian ships, freighter beacons while docking, a lighthouse on every spaceport, and docking lanes marked by channel buoys.

**1.0.31 (2026-12-03)**
- Fixed: the game's wreckage pieces no longer appear around a dying ship as soon as its explosions begin, where they looked like stray boxes stuck to an intact hull. They now fly out of the final blast.

**1.0.30 (2026-12-03)**
- Mortalen running lights follow their own theme in lantern gold and heraldic red: a stern-to-bow procession of gold lantern pairs with a breathing red bow beacon on warships, steady lanterns on troop transports, proper navigation lights on civilian ships, a sentry's slow round of light on stations, and crimson docking lanes with gold lights marching in toward the bay.

**1.0.29 (2026-12-02)**
- Dhayut running lights follow their own theme in amber-orange: lights on the tips of each ship's arms, prongs and legs that flash like a spider walking on warships and on a steady beat on civilian ships, a nervously flickering spine row, red breathing tips, a stern marker, a slow traveling glow on stations, and red-amber docking lanes that reel arriving ships in.

**1.0.28 (2026-12-01)**
- Zenox engine plumes are triangles that start from the exhaust ports painted by Refreshed Ship Textures: Zenox, sized to each port's glowing core.
- Zenox running lights follow their own calm theme: steady lights with a slow ripple, wingtip lights, breathing warning lights, station side markers and work lights, and docking lanes with a gliding pulse.

**1.0.27 (2026-11-30)**
- Human ships now show steady navigation lights: green to starboard, red to port, white on the tower and at the stern, while the yellow markers keep their strobe. Like a real ship's, the sidelights show only from ahead and their own side, the stern light only from behind, and the tower lights only from ahead and the sides. Red warning lights on station spires blink slowly, refuelers carry a red light, and freighters, explorers and refuelers that showed only the empire color get their proper colors.
- Running lights by race: Shakturi ships share one slow heartbeat, Ikkuro lights ping outward like sonar, Quameno lights glow in a slow wave, Zenox lights step one at a time down the hull, Boskara ships run nearly dark, Teekan ships have a light or two that sputters, and Dhayut ships open a cluster of eye lights at the bow.
- Fixed: on many ships of every race, running lights showed the empire color instead of the race's own, or had an empire-colored copy drawn on top that washed them out.
- Fixed: beams fired by fast-moving ships (most visibly Shadows Rising escorts) could start in empty space beside the ship instead of at its turret, or come loose from it as they faded.

**1.0.26 (2026-11-28)**
- Fixed: pulsing lasers and other effects kept moving while the game was paused. Beams, bolts, hull burns, warp flashes, death explosions and planetary shield effects now hold still on a pause and pick up where they left off.

**1.0.25 (2026-11-25)**
- Crippled ships and stations now leak. Below half hull, one or two breaches vent pale jets of atmosphere that spread into fading gas. In the last few percent, two or three breaches catch fire: short pillars of slowly rolling flame, white-hot at the hull. The fire dies down after a battle, and the venting continues until the hull is repaired. Stations get more breaches, not bigger ones.
- Fixed: big station explosions could flicker or not show when the camera was close, and their smoke cut off suddenly.
- Engine plumes are now layers of see-through, streaked exhaust. They light up in stages as a ship gets under way, grow a tail at full thrust, and cool down for a few seconds after it stops. Each plume now takes the shape of its own nozzle on every race's ships and starts inside the engine, so it no longer pokes through the housing.

**1.0.24 (2026-11-25)**
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**1.0.23 (2026-11-23)**
- Kinetic weapons: point defense, main guns and heavy guns now have their own tracers, so main guns read heavier than point defense and slugs are easier to see.
- Slugs glance off shields the moment they reach them, with a small ripple on the shield; on armor they leave a glowing pinpoint instead of a flash.
- Muzzle flashes for guns and missiles are now a quick flash with nothing lingering.
- Fixed: slugs could look like they were flying slightly sideways.
- Planetary shields: a faint shell of hexagon cells just outside a shielded planet's atmosphere. Bombs the shield stops light a small cluster of cells with a slow ripple; bombs too strong for it light it more weakly and hit the ground; when the shield generator is knocked out, the shell fails across the planet, and it comes back when repaired.
- Bombardment that reaches the ground leaves its mark: a flash, a slow shockwave across the surface, a firestorm that dies down, and a blackened scar that fades over about a minute, all turning with the planet. Bombs in a volley now come down at different places on the side facing the attackers instead of side by side.

**1.0.22 (2026-11-22)**
- Mod page: images now load from the DW2 Refreshed wiki, and the page is shorter; full details are on the wiki.

**1.0.21 (2026-11-21)**
- Fixed: right after loading a save, station docking lights could briefly follow the previous game's stations.
- Fixed: after watching a battle, the game you left could stay in memory when you loaded another save.

**1.0.20 (2026-11-20)**
- Fixed: after loading another save or starting a new game, beam and torpedo looks could follow the previous game's weapons, and strike craft trails from the previous game could linger.

**1.0.19 (2026-11-20)**
- Missile smoke costs much less frame time in battles: in a missile-heavy raid the mod's per-frame work fell from about 3.5 ms to under 1 ms. Trails look the same.

**1.0.18 (2026-11-19)**
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.

**1.0.17 (2026-11-19)**
- Stations that had no running lights (Ackdarian, Haakonish and pirate stations) now have them, placed along their outer hulls like other races' stations, in their race's colors and flash patterns. Derelict stations stay dark.

**1.0.16 (2026-11-19)**
- Ship death explosions stay where the ship died when you pan the camera, instead of drifting along with the view.
- Ship death explosions now show over planet rings behind them, instead of being painted over by the ring.

**1.0.15 (2026-11-17)**
- US spelling on the mod page.

**1.0.14 (2026-11-15)**
- Docking lanes: every station with docking bays now has faint lights in space marking each bay's approach, styled differently for each race. While a ship arrives or leaves, a chase runs along the lane toward the bay or away from it.
- Ships parked in open space beside a station get a box of lights flashing under them.

**1.0.13 (2026-11-13)**
- Fixes an error that could occur in big battles, which briefly let shots pass through shields for a frame.

Older versions are listed on the [Releases](https://github.com/salemonz/DW2-Refreshed/releases) page.
