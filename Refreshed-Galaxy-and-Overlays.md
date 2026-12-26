**A clearer galaxy map in two parts: a better-looking galaxy, and map overlays and panels that say more while staying out of the way.**

## At a glance

- **Current version:** [1.0.29](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Galaxy-View-v1.0.29)
- **Steam Workshop:** [Refreshed Galaxy and Overlays](https://steamcommunity.com/sharedfiles/filedetails/?id=3840104109)
- **What it touches:** visual only. Nothing here changes gameplay or game data.
- **Existing saves:** safe to add to or remove from games in progress. Nothing from this mod is stored in your save.
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases), 1.0.41 or newer to see the setting pictures.
- **Tested with:** Distant Worlds 2 version 1.3.8.4.

**Don't like a part?** Each group of settings has one switch that brings back the game's own look: "Use this mod's ship symbols", "Use this mod's panels" and "Use this mod's map overlays". See [Settings](#settings).

## What it does

### Part 1: the galaxy

Stars and empires first, with a quiet backdrop behind them. Pick a look in the launcher with **Galaxy Map Preset**:

- **Bold Galaxy** (default): a backdrop built from your galaxy's own stars (core glow, arms, dust lanes, glowing nebulae) and bold territory with full-color emblems.
- **Dark Galaxy**: black space with faint distant stars, quiet nebulae, and dark territory fills in each empire's color with clear borders.
- **Adjust the preset**: change any background or territory setting, starting from the preset's own values. Take Dark Galaxy and make only its fill more solid, for example.

The same view: the game, Bold Galaxy, Dark Galaxy.

![The same view in the game's look, Bold Galaxy and Dark Galaxy](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/looks.jpg)

The whole galaxy.

![The whole galaxy map: the game, Bold Galaxy, Dark Galaxy](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/whole.jpg)

Also:

- Stars sized and colored by type (DW2-XL's star classes too).
- Nebulae drawn as soft haze, in your choice of four looks.
- Pirate zone stripes fixed to the map.
- System names in their owner's color.
- Each empire's emblem in full color, with its name laid into its territory.

![Pirate zone stripes, emblems, stars by type, nebulae](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/details.jpg)

### Part 2: the overlays

#### Markers and areas

The game draws most map information as filled, colored shapes on the map surface: discs around colonies, thick dashed lines, and ship symbols that grow as you zoom out. They swell, overlap and turn into blobs. This mod splits everything into two kinds:

- **Markers say "this is here":** ships, fleets, rings and hexagons around systems, pings, the selection. They face the screen at a fixed size in pixels at any zoom or tilt, so they never balloon or smear.
- **Areas say "this is the extent of something":** links between systems, fuel range, nebula and storm edges. They lie on the map at their true size, drawn as thin lines, so they stay sharp and never thicken as you zoom.

Everything gets a small drop shadow so it reads over territory and nebulae.

![Markers and areas on the galaxy map, the game and this mod](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/markers.jpg)

#### A selection that stays out of the way

The game's thick ring sat on top of the ship you picked. This mod uses a thin square reticle with corner brackets that gently pulse, sized to the ship, with its role and fleet mark inside. Hovering shows the same reticle, fainter.

![The game's selection ring and this mod's reticle](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/reticle.gif)

#### The Map display window

The Map display button (stacked map layers) sits to the left of the game's zoom buttons (bottom right). It opens a window for how the map looks while you play. Your choices are kept between games, and the button turns orange while anything isn't at its default.

- **Labels:** Calm (the default: quiet names and marks, details when you point at a system or zoom in) or Full (every system's badge, as before 1.0.26).
- **Fuel marks:** On or Off, a drop beside each system where you have fuel. With Off, a low or empty refueling point at your colonies still shows. Only with Calm labels.
- **Territory:** Full, Borders only (no fill, so the galaxy shows through) or Off.
- **Ships close in:** Normal, Tactical (reticles on every ship, also **Shift + comma**) or Clean (nothing over the ships, for watching battles).
- **Fleet names:** Yours + enemies (the default: your fleets and those of empires at war with you), All (every fleet you can identify) or Off. See [Fleet names](#fleet-names).
- **Ship symbols:** pick a set, or press "Choose symbols..." for the symbol window, where you set each ship and station role to Full, Faded or Hidden, or pick a set. The sets: Everything; Private sector faded (the default: freighter, passenger and mining ship symbols, and mining and resort stations, at about a fifth of their strength); Private sector hidden; and Military focus (warships, fleets, spaceports and defensive bases in full, the rest faded). A ship you hover or select always shows, and hidden ships can still be clicked.

"Reset to default" puts the whole window back. The launcher decides which features are on; this window decides how they look while you play.

![The Map display window](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/buttons.png)

The symbol window has a row for every ship and station role, in two columns. Each group's heading row sets the whole group at once (it shows no choice while the group is mixed), the sets run along the top ("Custom" shows when your choices match none of them), and "Reset to default" brings back Private sector faded. Choices apply in every view and to every empire, and are kept between games. Fighters and bombers have no symbols, and space creatures keep the game's own.

![The symbol window](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/symbol-window.jpg)

#### Fleet names

Each fleet symbol has the fleet's name beside it in its empire's color, with the fleet's mission in small text under it, so you can see who is coming and what they are up to. Names show wherever the game shows a fleet symbol and fade with it as you zoom out.

- A fleet you can't identify has no name. Other empires' missions show only for fleets you have scanned.
- The name goes to the right of the symbol, or to the left when there is no room there. Where it's crowded the mission line goes first, then the name; enemies come before your own fleets, and a fleet you select or hover is always named (unless Fleet names is Off).

![Fleet names on the galaxy map](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/fleet-names.jpg)

Close in, ship symbols draw over the ship models, not under them.

#### Where things start and stop

Areas are drawn where they meet the map.

- **Nebula boundaries** (still turned on and off with the game's map overlay button) become exact outlines. Each explored storm is its own disc in a deep shade of its storm color with a crisp edge, so overlapping and nested storms show where their colors mix. Nebulae you haven't explored are faint gray pools with a dashed edge that build up where they overlap; explored plain nebulae are dashed. Hover an outline for its name. Dark Galaxy uses a quieter version. Instead of gray bubbles, you can see whether your fleet's route crosses an ion storm.
- **Long-range scanner coverage** works the same way: one merged outline instead of white spheres.
- **Fuel range** is one clean dashed ring with a "Fuel 35/300" label, red when the tank is low. **Jump range** is a faint violet ring, so it never reads as the fuel ring. Both belong to the galaxy map: they fade out as you zoom in to a system.
- **A selected fleet** gets the same rings, in place of the game's yellow and orange circles. Its fuel ring reaches as far as the fleet's lowest-fuel ship can go, and its label gives that ship's fuel ("Fuel 64% (lowest)").
- **Colony range:** while the Colonies panel is open (Colonies, New Colonies or Colony Ships) or a colony ship of yours is selected, a lime dash-dot outline shows how far your empire may found colonies and outposts. It is the game's range limit drawn around every colony and outpost you have (the game measures in a straight line from the nearest one), labeled with the limit ("Colony range 300M"). Your colonization targets are marked: a lime ring where one is in range, gray and struck through where it isn't (only those within twice the limit, so the map doesn't fill up). Galaxy map only, fading as you zoom in like the fuel ring. Nothing is drawn when the game's colonization range is Unlimited.

![Nebula Boundaries overlay: the game, Bold Galaxy, Dark Galaxy](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/nebulae3.jpg)

![Fuel range of a selected fleet](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/fuel.jpg)

![Colony range: a 300M limit around your colonies, targets in range and out of it](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/colony-range.jpg)

#### Lines that show where things go

The game's wide travel, attack and flow arrows become **comet lines**: a thin line that brightens toward where it leads, with pulses running along it and a small head that always faces you, one per arrival. Lines start outside the ship and stop short of the target, so they never cover either. The colors keep the game's meanings. In battles the lines are faint and pass under the ships.

![The game's arrows and this mod's comet lines, on the galaxy map and in a battle](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/arrows.jpg)

#### Calm labels: what shows at each distance

With Labels set to Calm, each system shows only what helps at that distance, on one line without a panel:

- **Farthest out:** no names or alerts. Rings, hexagons, links, and a drop where you mine fuel.
- **Far:** also your colonies' names, with an unhappy or angry face where approval is low, and alerts.
- **Middle:** also every capital's name, and symbols for your bases and mining stations.
- **Close:** the name of every settled system and every star you've explored, and your colonies' full badges.
- **Point at or select a system** at any of these for its full badge.

Stars no ship of yours has visited are smaller and dimmer. Names move aside for rings, brackets and symbols, and hold still while the map moves.

- **Bracket around a star:** you have stations there but no colony or spaceport. To its right: a fuel drop, then your bases, then a pick for mining. Where stars are packed together only the fuel drop fits; point at the system for the rest.
- **Fuel drops:** where you mine fuel (Caslon), a large drop at every distance. From the middle distance in, also a small drop where you hold 2,000 or more, and an amber or hollow red one where your own refueling point is low or empty.
- **Danger alerts** name the cause: a skull for pirates, a creature for space creatures, an exclamation mark for anything else. They show where you have a colony or a station. Dangers elsewhere are on the system's badge when you point at it.

![The same map with Full and with Calm labels](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/labels.jpg)

#### Colony rings that tell you something

- **Double ring:** a colony. **Single faint ring:** outposts only.
- **Hexagon:** an empire's spaceport (pirates' are left out), also where no one has settled. The system badge lists every station there, in its owner's color.
- **Arc** in a second color: another empire shares the system.
- **Links to capital** (the game's dashed lines): solid trunks from spaceports to the capital, dotted spurs from colonies, and small rings where a link passes through a system.

#### Ship symbols, badges and panels

- **A symbol for every ship role** (27 instead of the game's 9 shapes), sized by class. Warships are pointed. Civilian ships are pills with their job cut out (a pick for mining, a magnifying glass for explorers, an adult and a child for passengers); freighters, the most common, are hollow with one, two or three crates for small, medium and large. Stations are hexagons with their job's mark (a pick for mining, an umbrella for resorts, an eye for monitoring), and spaceports carry the ship arrow with a ring per size. Fleets show their role mark in crisp corner brackets. Station symbols are drawn half again as large as ship symbols.
- **Status badges** beside your ships in trouble: boarded, ion-disabled, can't jump, retreating, low or no fuel.
- **Builds:** ships and stations you're building get amber corners where the model will stand, their symbol in the middle while the model fills in, and a progress bar, close in; they stay until the planet is only about as large as its symbols (a build you hover over or select keeps them). Private ships and anything built inside a spaceport's yards get none. Ships on their way to be scrapped or retired show a small scrap icon close in.
- **Pirates** stand apart from every empire: their symbols are gray with a red edge (the skull's red), and pirate fleets have red brackets. They also carry a skull and crossbones: after the name on their hover panels, on the badge of any system with a known pirate base, and on their symbols in the system view (fading with the symbols as you zoom in, so battles stay clean).
- **Derelicts** (abandoned ships and stations you can claim) show their outline as gray dashes from the system view in, and a dashed hexagon after their system's name on the galaxy map.
- **Stations on the badges:** station symbols stay off the galaxy map. The system badge lists them, a pick marks where your mining stations work, and hovering it (or a planet panel in the system view) lists what they mine.
- **Resources:** hover a badge to see what else the system holds, in a gray tray (led by an outline pick) under what you mine. On your own systems this shows at all times when the game's Location Badges are set to Detailed. A sparkle after a name marks a super-luxury, or a resource your empire is short of that you don't mine there yet.
- **Fuel stores:** how much fuel (Caslon) your colonies, spaceports and stations hold. The fuel drop after a system's name turns amber when it holds under 2,000 and becomes a hollow red drop when a refueling point of yours there has none. Hover a badge (or set the game's Location Badges to Detailed, for your systems) for a fuel row with the total and where it is ("17.8K · Colonies 14.4K · Stations 3.4K"). In the system view, planet panels show the amount beside the planet: after the troops on your colony, or after the mining row where your station holds it. A spaceport at a colony shares the colony's store, so it counts once. Only your own fuel counts, as in the On Hand column of the game's Resources & Stock Levels window; fuel other empires keep there is left out. Other empires' stores aren't shown: their refueling points keep the plain drop.
- **System badges** (when you point at a system, close in, or everywhere with Full labels): faint at rest, never piled up (your systems and capitals win the space), full strength when something's wrong. Alert discs for danger (pirates, creatures or other), enemy fleets, invasions, boarding, plagues (a green virus) and disasters (an ochre volcano); a planet's hover panel names the plague or disaster and how long it has left. Ground strength shows for every empire's colonies as the game shows it: exact for yours and those in sight, the game's estimate otherwise.
- **This mod's panels for every hover** (ships, fleets, bases, planets, stars, creatures, space items) and quieter planet panels in the system view. They follow the game's User interface size.
- **Calm, readable colors:** every panel has a nearly dark background with a hint of its owner's color, and names, borders and ship symbols use each empire's own color, never oversaturated or washed toward white.
- **Pings** as fixed-size markers: places waiting to be looked at, list items you point at, places a list highlights, and message locations, with a labeled arrow pointing the way when off screen.
- **Build buttons and hotkeys** show role symbols in your empire's color instead of tiny hull pictures.

![Ship symbols: one shape per role](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/symbols.png)

![Reading a system badge, alerts, glyphs and map marks](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/badges.png)

![Fuel stores on badges: stocked, low, empty](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/fuel-stores.jpg)

![Hover panels: system badge, ship, fleet, planet, station](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/panels.jpg)

![The system view: the game and this mod](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/system.jpg)

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Galaxy and Overlays**, and open its mod settings. Hover any setting to see a close-up picture of what it changes (launcher 1.0.41 or newer). **Settings apply on the next game launch.**

Each group's first switch turns the whole group back to the game's look; the switches under it turn single parts off. A setting grayed out in the launcher has no effect until the switch above it is on.

Sizes: **Overlay size** scales everything this mod draws. On screens up to 1200 pixels high (1080p), Normal matches the game's own interface size. On top of that, the game's own **User interface size** (Very Large and Extra Large make everything bigger) and **Ship and Base Symbols Scale** (ship symbols) also apply.

### Galaxy map look

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Overall overlay size | Smaller, Normal, Larger | Normal | Size of everything this mod draws over the map and in its panels: ship symbols and reticles, system badges, planet and hover panels, colony rings and links, map pings, range rings, nebula outlines, and their icons and text. Smaller is a fifth smaller, Larger a fifth bigger. Normal is what Larger was before 1.0.1.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-smaller.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-smaller.jpg" width="200" alt="Overall overlay size: Smaller"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-normal.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-normal.jpg" width="200" alt="Overall overlay size: Normal"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-larger.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-size-larger.jpg" width="200" alt="Overall overlay size: Larger"></a><br>Smaller · Normal · Larger |
| Border width | Thin, Normal, Thick, Thickest | Normal | How thick empire borders are, with Bold or Dark territory.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thin.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thin.jpg" width="200" alt="Border width: Thin"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-normal.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-normal.jpg" width="200" alt="Border width: Normal"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thick.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thick.jpg" width="200" alt="Border width: Thick"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thickest.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-width-thickest.jpg" width="200" alt="Border width: Thickest"></a><br>Thin · Normal · Thick · Thickest |
| Border opacity | 0.2 to 2 | 1 | How strong the borders and the glow along them are, relative to the chosen look (Dark Galaxy's are already softer).<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-opacity.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/border-opacity.jpg" width="320" alt="Border opacity"></a> |
| Territory continues through nebulae | On / Off | On | On: a nebula that an empire's colonies reach no longer cuts a hole in that empire's territory, so territory around nebulae stays in one piece. Nebulae out in open space still bound territory as in the game. Only the drawing changes: who owns what is the same either way. Off: the game's territory shapes.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-territory.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-territory.jpg" width="320" alt="Territory continues through nebulae"></a> |
| Nebula cloud graphics opacity | 0 to 1.5 | 1 | How strong the nebula clouds on the map are: the colored clouds of storms and the haze of plain nebulae, relative to the chosen look. 0 hides them.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-cloud-opacity.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-cloud-opacity.jpg" width="320" alt="Nebula cloud graphics opacity"></a> |
| Nebula overlay map circles fill | 0 to 2 | 1 | How strong the filled areas are while the Nebula Boundaries overlay is on: each storm's disc and the pools of unexplored nebulae. The outlines stay. 0 is outlines only.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-fill-opacity.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-fill-opacity.jpg" width="320" alt="Nebula overlay map circles fill"></a> |

### Galaxy Map Preset

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Galaxy Map Preset | Bold Galaxy, Dark Galaxy | Bold Galaxy | The overall look of the galaxy map. Bold Galaxy: the galaxy built from its stars with its glow and nebulae, and bold territory with a see-through fill. Dark Galaxy: black space with faint distant stars, no galaxy glow, quiet nebulae, dark territory fills in each empire's color with brighter borders, and brighter map overlays. The settings under Adjust the preset start from the chosen preset. Star, ship symbol, name and overlay settings apply with every preset.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/look-bold-galaxy.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/look-bold-galaxy.jpg" width="200" alt="Galaxy Map Preset: Bold Galaxy"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/look-dark-galaxy.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/look-dark-galaxy.jpg" width="200" alt="Galaxy Map Preset: Dark Galaxy"></a><br>Bold Galaxy · Dark Galaxy |

### Adjust the preset

Every setting here starts at the preset's own value: a slider at 1, or a choice at **Preset's choice**, leaves it as the preset has it. Sliders multiply the preset's value (1.5 is half again as much).

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Galaxy background | Preset's choice, From the stars, Black with distant stars, Black, Game's swirl | Preset's choice | What the map shows behind the stars. From the stars: a backdrop built from your galaxy's own stars (core glow, arm light, dust lanes, distant stars and galaxies beyond), matching the galaxy shape you chose. Black with distant stars: black space with only faint distant stars and galaxies. Black: pure black. Game's swirl: the game's spiral swirl. Bold Galaxy uses From the stars, Dark Galaxy Black with distant stars.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-from-the-stars.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-from-the-stars.jpg" width="200" alt="Galaxy background: From the stars"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-black-with-distant-stars.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-black-with-distant-stars.jpg" width="200" alt="Galaxy background: Black with distant stars"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-black.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-black.jpg" width="200" alt="Galaxy background: Black"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-games-swirl.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/background-games-swirl.jpg" width="200" alt="Galaxy background: Game's swirl"></a><br>From the stars · Black with distant stars · Black · Game's swirl |
| Galaxy glow | 0 to 2 | 1 | How bright the galaxy's core and arm light are. Needs the background From the stars; picking it over Dark Galaxy's black brings Bold Galaxy's glow.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-glow.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-glow.jpg" width="320" alt="Galaxy glow"></a> |
| Galaxy core glow | 0 to 1.5 | 1 | How bright the warm glow at the galaxy's center is, on top of Galaxy glow; the arms stay as they are. About 0.5 keeps the core's shape but stops it overwhelming the stars there. Needs the background From the stars.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-core-glow.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-core-glow.jpg" width="320" alt="Galaxy core glow"></a> |
| Galaxy dust | 0 to 1.5 | 1 | How dark the dust lanes and the nebula dust clouds are. 0 is none.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-dust.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/galaxy-dust.jpg" width="320" alt="Galaxy dust"></a> |
| Glowing nebulae | 0 to 4 | 1 | How bright the colored glowing nebulae are. Dark Galaxy's are a quarter of Bold Galaxy's, so 4 there matches Bold. Needs the background From the stars.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-glow.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-glow.jpg" width="320" alt="Glowing nebulae"></a> |
| Distant stars and galaxies | 0 to 3 | 1 | How bright the faint stars and distant galaxies beyond your galaxy are. 0 is black space.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/far-sky.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/far-sky.jpg" width="320" alt="Distant stars and galaxies"></a> |
| Plain nebulae | Preset's choice, Soft blue haze, Warm haze, Dark dust, Game's haze | Preset's choice | How nebulae without a storm look. Preset's choice: a soft blue haze with Bold Galaxy, a faint slate haze with Dark Galaxy. Warm haze: brown dust that catches the light. Dark dust: black clouds, seen only against the galaxy's glow (Bold Galaxy's look before 1.0.23). Game's haze: the vanilla game's. Storm nebulae keep their colors. Replaces "Nebulae as dark dust"; a choice you made there still applies.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-soft-blue.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-soft-blue.jpg" width="200" alt="Plain nebulae: Soft blue haze"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-warm.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-warm.jpg" width="200" alt="Plain nebulae: Warm haze"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-dark-dust.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-dark-dust.jpg" width="200" alt="Plain nebulae: Dark dust"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-games-haze.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/plain-nebulae-games-haze.jpg" width="200" alt="Plain nebulae: Game's haze"></a><br>Soft blue haze · Warm haze · Dark dust · Game's haze |
| Territory style | Preset's choice, Bold, Dark, Game's own | Preset's choice | Bold: a border line in each empire's color with a glow fading inward, a dark see-through fill, each empire's emblem in its own colors with its name in white, and stars drawn on top. Dark: as Bold, with dark fills of even brightness in each empire's color and brighter borders. Game's own: the game's territory.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-bold.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-bold.jpg" width="200" alt="Territory style: Bold"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-dark.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-dark.jpg" width="200" alt="Territory style: Dark"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-games-own.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-games-own.jpg" width="200" alt="Territory style: Game's own"></a><br>Bold · Dark · Game's own |
| Territory fill opacity | 0.25 to 2.5 | 1 | How solid the inside of each territory is, zoomed out. It turns lighter as you zoom in.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-fill.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/territory-fill.jpg" width="320" alt="Territory fill opacity"></a> |
| Emblem and name opacity | 0 to 2 | 1 | How visible each empire's emblem and name are in its territory. 0 hides them.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/label-opacity.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/label-opacity.jpg" width="320" alt="Emblem and name opacity"></a> |
| Pirate zone opacity | 0 to 3 | 1 | How strong the hatching over pirate zones is (Dark Galaxy's is about a third of Bold Galaxy's). 0 hides it.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/pirate-opacity.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/pirate-opacity.jpg" width="320" alt="Pirate zone opacity"></a> |
| Use my custom look from before | On / Off | Off | Only for players who used "Use custom look" before 1.0.1: on, those choices are the base instead of the preset, and the settings above adjust them. |

### Stars

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Galaxy map star look | On / Off | On | Draws stars as a bright near-white disc with a crisp edge and a thin rim in the star's color. Off: the game's soft star dots. |
| Star size by type | On / Off | On | Makes giants clearly bigger, and dwarfs and neutron stars clearly smaller, so star types are easy to tell apart.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-by-type.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-by-type.jpg" width="320" alt="Star size by type"></a> |
| Galaxy map star size | Small, Normal, Large | Normal | Size of every star on the map. Small is half of Normal, Large one and a half times.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-small.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-small.jpg" width="200" alt="Galaxy map star size: Small"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-normal.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-normal.jpg" width="200" alt="Galaxy map star size: Normal"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-large.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/star-size-large.jpg" width="200" alt="Galaxy map star size: Large"></a><br>Small · Normal · Large |
| Star colors by type | On / Off | On | Truer star colors by type: deep red dwarfs, orange giants, warm yellow-white main sequence, bluish white dwarfs and blue giants. |

### Ship symbols and markers

The first switch turns the whole group off and brings back the game's symbols and selection ring.

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Use this mod's ship symbols (off: the game's own) | On / Off | On | Off restores the game's ship, station and fleet symbols and its selection ring, whatever the settings below say. On, symbols always have a small shadow and outline, are as bright as their empire's border, and stay solid when small.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-refreshed.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-refreshed.jpg" width="320" alt="Use this mod's ship symbols (off: the game's own)"></a> |
| A symbol for every ship role | On / Off | On | Each kind of ship, station and fleet gets its own symbol: warships pointed, civilian ships rounded (freighters hollow), stations hexagons, fleets in corner brackets with their role's mark. Space creatures keep the game's symbol. Off: the game's few shared symbols.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-role.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-role.jpg" width="320" alt="A symbol for every ship role"></a> |
| Ship symbols at a fixed size | On / Off | On | Ship and fleet symbols stay the same size on screen at every zoom (a little larger close in) and face the screen, instead of growing until they crowd the map.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-fixed-size.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/symbols-fixed-size.jpg" width="320" alt="Ship symbols at a fixed size"></a> |
| Upright ship symbols | On / Off | On | Keeps ship and fleet symbols upright at any map rotation (the game draws them upside down in its default view). See [Compatibility](#compatibility) for Troop Logistics and other mods that turn symbols. |
| Ship symbols close in and selection reticle | On / Off | On | In the system and location views, ship symbols fade out once you can see the ships. The selected and hovered ship, planet or star get the square reticle in place of the game's ring, and your ships in trouble show status badges. Shift + comma shows reticles around every ship. Needs A symbol for every ship role.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/ship-frames.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/ship-frames.jpg" width="320" alt="Ship symbols close in and selection reticle"></a> |
| Ship status labels | On / Off | On | Close in, a line under the reticle of a hovered or selected ship (and of every ship in the Tactical view): its role symbol in its owner's color, the owner's flag when it isn't yours, three small gauges for shields (blue), armor (amber) and hull (gray) where you can see its condition, and its name colored by what it means to you: your warships blue-gray, your civilian ships green, at war with you red, anyone else gray. The same label Refreshed Comms shows under a ship that speaks. Off: the role symbol stays in the reticle's corner. Needs Ship symbols close in and selection reticle.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/ship-labels.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/ship-labels.jpg" width="320" alt="Ship status labels"></a> |
| Ships over battle debris | On / Off | On | In the system and location views, a ship under the mouse is hovered and selected instead of the battle debris lying over it (the game picks the smallest thing under the mouse, so wreckage won). Debris stays clickable where no ship is under the mouse. |
| Battle debris can't be clicked | On / Off | On | In the system and location views, the wreckage of destroyed ships gives no hover panel and can't be selected: the mouse picks the ship, planet or other thing behind it, or nothing. You can no longer right-click debris to send a ship to salvage it by hand; automated salvage carries on as before. Cargo containers, escape pods and other items stay clickable. |

### Panels

The first switch turns the whole group off and brings back every one of the game's own panels.

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Use this mod's panels (off: the game's own) | On / Off | On | Calmer system badges on the galaxy map, planet panels in the system and location views, and this mod's hover panels. Off restores all the game's panels.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-refreshed.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-refreshed.jpg" width="320" alt="Use this mod's panels (off: the game's own)"></a> |
| Hover panels | On / Off | On | This mod's panel when you hover a ship, fleet, planet, star, space creature or space item, in the owner's colors with role symbols, status and the owner's flag. Off: the game's hover pop-ups.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-hover.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-hover.jpg" width="320" alt="Hover panels"></a> |
| Planet panels | On / Off | On | Quiet planet panels in the system and location views: colonies show population, mood, bases and troops at rest, other planets just a faint name; everything, including resources, on hover.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-planets.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-planets.jpg" width="320" alt="Planet panels"></a> |
| Alert icons | On / Off | On | Small alert discs (danger, enemy fleet, invasion or siege, boarding, plague, disaster) on system badges and planet panels, with a colored stripe on the panel's left edge. An alerted badge shows at full strength.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-alerts.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/panels-alerts.jpg" width="320" alt="Alert icons"></a> |
| Your fuel stores | On / Off | On | How much fuel (Caslon) your colonies, spaceports and stations hold. On galaxy badges the fuel drop turns amber below 2,000 and hollow red when a refueling point of yours has none; hovering a badge shows the amount and where it is; planet panels in the system view show it beside the planet. Your own stores only.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/fuel-stores.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/fuel-stores.jpg" width="320" alt="Your fuel stores"></a> |
| Hubs, Troop HQ and staging zones | On / Off | On | With Mordachai's Freighter Logistics or Troop Logistics: your construction hubs (a crate stack), Troop HQ (a banner) and staging zones (a rally point) are marked after the name on galaxy badges and planet panels, and listed on the planet's hover panel. Where a system's badge isn't showing them (zoomed out past the badges, a badge hidden by its neighbors, or the game's badges turned off), they show as a small row of glyphs at the upper right of the colony ring. Without those mods nothing changes.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/facility-marks.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/facility-marks.jpg" width="320" alt="Hubs, Troop HQ and staging zones"></a> |
| Badge opacity | Subtle, Normal, Strong | Normal | How strongly badges and planet names show at rest. Normal: your systems 80%, other empires' 55%, uncolonized names faint. Subtle is quieter, Strong closer to the game. Hovered, selected and alerted badges are always at full strength.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-subtle.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-subtle.jpg" width="200" alt="Badge opacity: Subtle"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-normal.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-normal.jpg" width="200" alt="Badge opacity: Normal"></a> <a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-strong.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/badge-opacity-strong.jpg" width="200" alt="Badge opacity: Strong"></a><br>Subtle · Normal · Strong |

### Map overlays

The first switch turns the whole group off and brings back the game's own overlays.

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Use this mod's map overlays (off: the game's own) | On / Off | On | This mod's links to capital, colony rings and spaceport hexagons, fuel and jump range, area boundaries, map pings, comet lines, overlay shadows and system names. Off restores the game's overlays.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlays-refreshed.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlays-refreshed.jpg" width="320" alt="Use this mod's map overlays (off: the game's own)"></a> |
| Links to capital as trunks and spurs | On / Off | On | A spaceport's link toward the capital as a solid line, a colony's link to its nearest spaceport as a dotted line, both thin and in the empire's color, with a small ring where a link passes through another empire's system. Off: the game's dashed lines.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/capital-links.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/capital-links.jpg" width="320" alt="Links to capital as trunks and spurs"></a> |
| Hide links to capital | On / Off | Off | On: no lines between systems at all, neither this mod's trunks and spurs nor the game's dashes. Colony rings and spaceport hexagons stay.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/hide-capital-links.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/hide-capital-links.jpg" width="320" alt="Hide links to capital"></a> |
| Colony rings and spaceport hexagons | On / Off | On | A double thin ring for a colony (one faint ring for outposts only), a short arc for each other empire with a colony there, and a hexagon around systems with an empire's spaceport (other stations are listed on the system badge). Off: the game's filled circles.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/colony-rings.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/colony-rings.jpg" width="320" alt="Colony rings and spaceport hexagons"></a> |
| Clearer fuel and jump range | On / Off | On | The selected ship's or fleet's fuel range as amber dashes with a faint band inside (red-orange below a quarter tank) and a small label; a fleet's ring is set by its lowest-fuel ship. The jump range is a faint violet dashed ring. Galaxy map only: both fade out as you zoom in to a system. Hidden while flying a ship (cockpit cameras).<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/fuel-range.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/fuel-range.jpg" width="320" alt="Clearer fuel and jump range"></a> |
| Clearer area boundaries | On / Off | On | Nebulae, storms and long-range scanner coverage drawn where they meet the map, in place of hazy bubbles and white spheres: each storm a disc in a deep shade of its color with its own outline, unexplored nebulae as gray pools. Shows with the game's Nebula Boundaries or Long Range Scanners overlay on. Hover a nebula's outline for its name.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-boundaries.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/nebula-boundaries.jpg" width="320" alt="Clearer area boundaries"></a> |
| Faint nebula outlines | On / Off | Off | Every nebula's outline stays on the galaxy map as a faint line, so you can see where nebulae are without the game's Nebula Boundaries button. The button still brings up the full overlay. Needs Clearer area boundaries.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/faint-nebula-outlines.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/faint-nebula-outlines.jpg" width="320" alt="Faint nebula outlines"></a> |
| Colony range outline | On / Off | On | How far your empire may found colonies and outposts, as a lime outline around every colony and outpost, labeled with the game's range limit, with your colonization targets marked in or out of range. Shown on the galaxy map while the Colonies panel is open or a colony ship is selected. Nothing is drawn when the game's colonization range is Unlimited.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/colony-range.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/colony-range.jpg" width="320" alt="Colony range outline"></a> |
| Clearer map pings | On / Off | On | Pings as fixed-size markers: a gold ring with ticks for places waiting to be looked at, a white ring with closing brackets for things pointed at in a list, slowly turning red-orange arcs for places a list shows (such as Dangerous Locations), and rings in a message's color for its location, with a labeled arrow about a third of the screen in from the edge when off screen.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/map-pings.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/map-pings.jpg" width="320" alt="Clearer map pings"></a> |
| Comet lines for travel and attacks | On / Off | On | Where ships go, what attacks what, and resource flows as thin lines with pulses running along them, in place of the game's wide arrows. In battles they pass under the ships.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/direction-lines.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/direction-lines.jpg" width="320" alt="Comet lines for travel and attacks"></a> |
| Overlay shadows | On / Off | On | The same small drop shadow as the ship symbols on circles around systems, lines between systems, travel lines and arrows, the selection circle, fuel range and colony markers. |
| Map display button | On / Off | On | A button left of the game's zoom buttons that opens the [Map display window](#the-map-display-window): labels, fuel marks, territory, ships close in, fleet names and ship symbols. Off hides the button; what you chose in the window still applies.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-buttons.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/overlay-buttons.jpg" width="320" alt="Map display button"></a> |
| Clearer system names | On / Off | On | Draws system names brighter, with a dark outline, so they stand out from the background. |

### Build screens

| Setting | Options or range | Default | What it does |
|---|---|---|---|
| Symbols on build buttons and hotkeys | On / Off | On | Shows role symbols in the empire's color (dark colors lightened enough to read, with a dark rim) on the selection bar's build buttons and in the top bar's ship hotkey slots, in place of small ship pictures. Needs A symbol for every ship role.<br><br><a href="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/build-buttons.jpg"><img src="https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/gv/settings/build-buttons.jpg" width="320" alt="Symbols on build buttons and hotkeys"></a> |

## Compatibility

**Refreshed mods**

- [Refreshed Planets and Stars](Refreshed-Planets-and-Stars) covers planets, stars up close and system skies. This mod covers the galaxy map. They pair well and either works alone. With both installed, they share one shader compile window at startup.
- Refreshed Ship Symbols is retired and replaced by this mod. With both installed, this mod's symbols are used while "A symbol for every ship role" is on. Turn that setting off to see Ship Symbols' art instead.

**Other mods**

- **DW2-XL:** works. XL's extra star classes get their own colors and sizes.
- **Troop Logistics** and **Settings Keeper:** work. Their upright map symbols are replaced by this mod's while "Upright ship symbols" is on. If another mod turns the symbols some other way, that mod's are kept and this mod's upright symbols stay off.
- **Settings Keeper:** with Bold or Dark territory, its territory flag and fill settings have no effect, because this mod draws territory itself.
- **Conflicts:** another mod that also replaces the galaxy map's star, territory, symbol or overlay shaders will conflict.
- **Load order:** the mod tells the launcher to load it after Refreshed Planets and Stars and Troop Logistics. You don't need to arrange anything by hand.
- **Performance:** no measurable frame rate cost in testing (RTX 5070 Ti, 1440p). Its badges cost no more than the game's own.

**For mod authors: map pings**

From 1.0.14, other code mods can ping a place on the map in this mod's ping styles, through the launcher's live channel `dw2r.map.ping`, contract 1, delegate `Func<IDictionary<string, object>, long>`. It is offered only while this mod's map pings are on, so get it when you first need it and keep your own pings as the fallback when it's missing.

| Key | Type | Default | Meaning |
| --- | --- | --- | --- |
| `owner` | string | required | Your mod's name. |
| `op` | string | `ping` | `ping`, `clear` (with `id`) or `clearAll` (your pings). |
| `targetKind`, `targetId` | string, int | none | `system`, `orb`, `ship`, `fleet`, `creature` or `item`, and the game's id. |
| `galaxyX`, `galaxyY` | double | none | A point in galaxy coordinates, when no object is given. |
| `style` | string | `alert` | `waiting`, `pointing`, `alert` or `listed`. |
| `color` | int (ARGB) | the style's | 0xRRGGBB with no alpha reads as opaque. |
| `label` | string | none | Text on the edge arrow when the place is off screen. |
| `edgeArrow` | bool | true | Show that arrow. |
| `seconds` | double | 10 | Real seconds (running while paused); 0 until cleared; the last 4 s fade. |
| `views` | string | `all` | `all`, `galaxy` or `system` (system and location views). |
| `key` | string | none | A ping with the same owner and key replaces the earlier one. |

A ping returns its id (above 0). Otherwise: 0 nothing done, -1 this mod's pings are off for the session, -2 target not found, -3 unknown style, -4 bad argument, -5 more than 64 of your pings at once. The call can come from any thread. Pings follow moving objects, end when the object is gone, are cleared when another game loads, and have no effect on the game. Your mod decides who should see a ping: this mod draws what it's given.

## Troubleshooting

- **A small window appears at startup.** On the first launch after installing or updating, the shaders compile for a few seconds. This is normal.
- **The launcher's status line says "Bundle not loaded".** The game didn't load the mod's art and shaders. Check that the mod is enabled in the mod list, then reinstall it (unsubscribe and resubscribe on the Workshop) if it still shows.
- **A setting does nothing.** Most settings need a game restart. Also check that it isn't grayed out under a group switch, and read the mod's status line in the launcher: it says when a part is left to another mod (for example upright symbols).
- **Everything got bigger after 1.0.1.** Overlay size now starts one step up. Pick Smaller for the old Normal size; if you had picked Larger before, you now get the biggest size, so pick Normal to go back.
- **System badges or star names seem missing.** Labels start at Calm since 1.0.26. Point at a system or zoom in to see its badge, or set Labels to Full in the Map display window.
- **Territory, reticles or civilian ships seem missing.** Open the Map display window (the button left of the zoom buttons; it turns orange while anything isn't at its default) and press "Reset to default".
- **Badges and panels got smaller after 1.0.26.** On screens up to 1200 pixels high they now match the game's own interface size. Pick Larger in Overall overlay size, or a larger User interface size in the game.
- **Symbols, badges or panels are too small or too large.** Change Overlay size, or the game's User interface size and Ship and Base Symbols Scale.
- **You want the game's look back for one part.** Turn off that group's first switch ("Use this mod's ship symbols", "...panels" or "...map overlays").

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.0.30 (not yet released)**
- Fleet names: each fleet symbol on the map has the fleet's name to its right (or its left when there is no room), in its empire's color, and under it the fleet's mission. By default for your fleets and those of empires at war with you; Fleet names in the Map display window can show all fleets or none. Fleets you can't identify stay unnamed, and other empires' missions show only for fleets you have scanned.

**1.0.29 (2026-12-24)**
- Fixed: a planet's rings were cut away in a box around its panel. The rings now run right up to the panel.

**1.0.28 (2026-12-22)**
- Fixed: the game could crash to desktop while the mouse moved over the galaxy map (since 1.0.26). Thank you to the players who sent reports.

**1.0.27 (2026-12-21)**
- Fixed: a system's badge flickered open and closed while the mouse was on it, with the fuel drop and hub, Troop HQ and staging zone symbols beside the star. The badge now stays open while you point at it, and pointing at a system no longer moves other names.

**1.0.26 (2026-12-21)**
- A calmer galaxy map. Away from the mouse, a system shows only what helps you at that distance: your colonies' and every capital's names, then every settled system as you zoom in, on one line without a panel. Point at a system, select it or zoom in close for the full badge. Stars you haven't visited are smaller and dimmer. To go back to the badges as they were, set Labels to Full in the new Map display window.
- Systems where you only have stations get a thin bracket around the star, with symbols beside it for your fuel, bases and mining. A blue drop marks where you mine fuel at every distance, and your other fuel stores as you zoom in.
- Danger alerts say what the danger is: a skull for pirates, a creature for space creatures, and the exclamation mark for anything else. With calm labels they show only where you have a colony or a station; the rest are on the system's badge when you point at it, so old sightings no longer fill the map.
- One Map display button (stacked map layers) replaces the three buttons beside the zoom buttons. Its window sets labels, fuel marks, territory, ships close in and ship symbols, says what each choice does, and has a reset. Your earlier choices are kept, and Shift + comma still works.
- Names on the calm map move aside for rings, brackets and symbols, and hold still while you move the map.
- Pointing at a system's label opens that system. Before, the game often opened a neighbor instead, or a system while you pointed at empty space.
- Badges and panels are smaller on screens up to 1200 pixels high (1080p): they now match the size of the game's own interface. Overall overlay size still makes them bigger or smaller.
- Badge opacity also sets how strong the calm names are.

**1.0.25 (2026-12-20)**
- A message's map ping no longer stays on screen while its preview stays open under a resting mouse: after 20 seconds the arrow and its label fade, as when the mouse moves away.
- Ship status labels: close in, a hovered or selected ship (and every ship in the Tactical view) gets a line under its reticle with its role symbol, its owner's flag, small shield, armor and hull gauges and its name, colored by what the ship means to you (your warships blue-gray, your civilian ships green, enemies red, others gray). The same label Refreshed Comms shows under a ship that speaks. New setting "Ship status labels".
- Close in, ship symbols, reticles, labels and marks no longer draw over the game's message popups or the panels and buttons at the bottom of the screen.
- When the camera jumps to a ship (zooming to it, or locking the view onto a ship elsewhere), its reticle and label no longer flash in the wrong place, often far off the ship, for the first frame.

**1.0.24 (2026-12-18)**
- Compatibility notes for Settings Keeper 1.0.83 and War Chest 1.0.57, so the mod launcher no longer warns about this mod with them. Nothing changes in the game.

**1.0.23 (2026-12-15)**
- Plain nebulae (the ones without a storm) can be seen again in Bold Galaxy: they were drawn as black dust, which disappeared against black space, and are now a soft blue haze. New setting "Plain nebulae" in Adjust the preset, in place of "Nebulae as dark dust": Soft blue haze, Warm haze, Dark dust (the look until now) or Game's haze. Dark Galaxy keeps its slate haze, and a choice you made in the old setting still applies.
- New setting "Faint nebula outlines" (off) in Map overlays: nebula outlines stay on the galaxy map as faint lines, without the Nebula Boundaries button.
- New setting "Galaxy core glow" in Adjust the preset: dims or brightens the glow at the galaxy's center without changing the arms.

**1.0.22 (2026-12-13)**
- New setting "Hubs, Troop HQ and staging zones" (on) in Panels: with Mordachai's Freighter Logistics or Troop Logistics, your construction hubs (a crate stack), Troop HQ (a banner) and staging zones (a rally point) are marked after the name on galaxy badges and planet panels, and listed on the planet's hover panel. Where a system's badge isn't showing them (zoomed out past the badges, a badge hidden by its neighbors, or the game's badges turned off), they show as a small row of glyphs at the upper right of the colony ring. Without those mods nothing changes.

**1.0.21 (2026-12-13)**
- New setting "Battle debris can't be clicked" (on) in Ship symbols and markers: close in, the wreckage of destroyed ships no longer brings up a hover panel or takes clicks, so the ship, planet or other thing behind it is picked instead. Debris can no longer be right-clicked for salvage by hand; automated salvage is unchanged. Cargo containers, escape pods and other items stay clickable.

**1.0.20 (2026-12-11)**
- Fewer shader recompiles: this mod's map shaders now have their own place in the game's shader cache, so playing a session without it (another mod list or profile) no longer makes the game rebuild them the next time it's on. The first launch after updating builds them once.

**1.0.19 (2026-12-09)**
- Fixed: fuel stores on badges and planet panels counted fuel that other empires keep at your colonies and stations (the "Other" column of the game's Resources & Stock Levels window), so a dry store could show as stocked. Only your own fuel counts now.

**1.0.18 (2026-12-07)**
- New setting "Hide links to capital" (off) in Map overlays: on, no lines between systems at all, neither this mod's trunks and spurs nor the game's dashes. Colony rings and spaceport hexagons stay.

**1.0.17 (2026-12-07)**
- Fixed: a long build queue in a planet's BUILDING row merged into a few overlapping symbols and looked cut off. The row now shows the first builds at full size, then "+N more" for the rest. Hover over "+N more" to list the rest by design; click it to open the construction yards, where each yard's whole queue is listed.

**1.0.16 (2026-12-06)**
- Fixed: in battles, hovering or clicking a ship often brought up or selected the battle debris lying over it instead. In the system and location views, a ship under the mouse now wins over debris; debris stays clickable where no ship is under the mouse. New setting "Ships over battle debris" (on) in Ship symbols and markers.
- Fixed: when an empire was destroyed, its border, glow and name stayed on the galaxy map until the save was reloaded. They now go as soon as the game hands its space to others (a few seconds of game time).
- Fixed: after a conquest, territory near nebulae could be rebuilt again and again (a short pause each time) as a few points switched back and forth. When an empire is destroyed, territory near nebulae now follows within about 5 seconds.

**1.0.15 (2026-12-05)**
- Fixed: in very large late games (over 100,000 ships, at war with many empires) the game paused for about a quarter of a second every second, so it moved in surges. The check for enemy fleets on system badges now asks about far fewer ships, and the mod's periodic updates (alerts, mining, fuel, bases, colony rings, scanner outlines and others) now take turns on separate frames instead of landing on the same one; in a player's save the worst pause dropped to about 35 ms and the frame rate rose from 88 to 119.

**1.0.14 (2026-12-03)**
- For mod authors: other code mods can now ping a place on the map in this mod's ping styles, through the launcher's live channel "dw2r.map.ping" (a star system, planet, ship, fleet, creature, space item or a point in space; arrow with a label at the screen edge when off screen). Nothing changes for players unless another mod uses it. See "For mod authors: map pings" above.
- The "Your fuel stores" setting now has a picture in the launcher.

**1.0.13 (2026-12-02)**
- New: the colony range outline. While the Colonies panel is open or a colony ship is selected, the galaxy map shows how far your empire may found colonies and outposts: a lime outline around every colony and outpost (the game measures from the nearest one, in a straight line), labeled with the game's range limit. Your colonization targets are marked: a lime ring where one is in range, gray and struck through where none is. New setting "Colony range outline" (on) in Map overlays.
- New: your fuel stores. Galaxy badges color the fuel drop by how much fuel (Caslon) your colonies, spaceports and stations hold there: amber when under 2,000, hollow red when a refueling point of yours has none. Hovering a badge (or the game's Detailed badge mode, for your systems) adds a fuel row with the amount and where it is (colonies, stations). In the system view, planet panels show the amount: after the troops on your colony, after the mining row where your station holds it. Your own stores only. New setting "Your fuel stores" (on) in Panels.

**1.0.12 (2026-11-30)**
- The fuel and jump range rings of a selected ship or fleet now fade out as you zoom in to a system, and no longer show in the system and location views, where they stood far off near the horizon.

**1.0.11 (2026-11-29)**
- Territory around nebulae stays in one piece. The game's map cut a hole in an empire's territory at every nebula, even one surrounded by its own colonies (only the drawing: nebulae never reduced what an empire owns). Now a nebula within an empire's reach no longer cuts it, while nebulae out in open space still bound territory. New setting "Territory continues through nebulae" (on) in Galaxy map look.

**1.0.10 (2026-11-26)**
- The Private sector button now opens the symbol window directly, and a second click closes it. Its short list of sets is gone: the same sets are at the top of the window.

**1.0.9 (2026-11-26)**
- New: a window for choosing, role by role, which ship and station symbols show in full, faded or not at all. Open it from the Private sector button's list ("Choose symbols..."), which also offers four sets: Everything, Private sector faded (the default, as before), Private sector hidden and Military focus. Your earlier Private sector choice carries over.
- While you hover a message, the circles at the place it refers to keep rippling for as long as the mouse stays on it (they stopped after a second and a half).
- Fixed: a selected ship in hyperjump showed two symbols in the system view. The selection frame now adds its own symbol only where the map draws none.

**1.0.8 (2026-11-26)**
- The jump range circle is back for selected ships and fleets, faint and in violet so it can't be mistaken for the fuel range.
- The fuel range circle is a little quieter.
- The large diamond around stars is gone. A smaller hexagon, like the station symbols, now marks only systems with an empire's spaceport. The system badge still lists every base there.
- The exploration ship symbol is redrawn so it stays clean when small: a larger clear lens and a thinner ring.

**1.0.7 (2026-11-25)**
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**1.0.6 (2026-11-25)**

- Construction marks stay visible much farther out, until the planet is only about as large as its symbols, and small builds no longer lose them long before large ones.
- Construction marks no longer show for private ships, or for anything being built inside a spaceport's yards (a busy spaceport stacked its progress bars).
- Fixed: the empty-fuel badge showed for ships still being built (most visibly over spaceports).
- Territory borders are drawn in the empire's own color. They came out much brighter, with or without Refreshed Lighting.
- Hotkey symbols in the top bar and the symbols on build buttons and build rows are in the empire's color, with a dark rim; very dark colors are lightened enough to read.
- Exploration ship symbol: a larger magnifier with a smaller lens and a thicker handle, easier to tell apart when small.
- Off-screen message arrows are larger, sit about a third of the screen in from the edges, and are drawn over the system badges. Their label never overlaps the arrow.
- The fuel range circle is hidden while flying a ship (cockpit cameras).
- Comet lines in place of the game's wide travel, attack and flow arrows: a thin line that brightens toward where it leads, with pulses running along it and a small head that always faces you. Lines start outside the ship and stop short of the target, so they no longer cover ships and stations. In battles they are fainter and pass under the ships. New setting: Comet lines for travel and attacks.
- New setting pictures for the presets, borders, territory, badge opacity and build buttons, showing the new colors.

**1.0.5 (2026-11-23)**

- Calmer panels: every panel (system badges, planet panels, and the ship, fleet, planet and station hover panels) now has a nearly dark background with only a hint of the empire's color, firm enough that the territory underneath no longer shows through, at rest or on hover. Bright empires' panels were hard to read.
- Colors keyed to each empire's own color: names, panel borders, base and mining marks, reticles and colony rings now use the empire's color as it is, no longer lifted toward white. Very dark empire colors are still lightened just enough to read on the black map.
- Ship symbols are no longer oversaturated: they show the empire's own color, without the game's extra saturation and this mod's brightening.
- Pirate ships stand out: their gray symbols now have a red edge (the same red as the pirate skull), and pirate fleets have red brackets.

**1.0.4 (2026-11-22)**
- The hotkey numbers in the top bar are readable again: ship and fleet symbols in the hotkey slots are drawn a little smaller, to the right of the number and centered on the bar, so they no longer sit under it.
- Fixed: the "being boarded" alert on system badges and the boarded badge beside ships showed whenever pirates or enemies had a raid or capture mission against a ship or base, often while they were still far away. They now show only while boarders are actually fighting the crew, and for a few seconds after. The badge alert is for your own ships and bases.
- Construction marks (the amber brackets, symbol and progress bar around a build) fade out as you zoom out, and are gone before the system view, so many builds at once no longer cover the view. A hovered or selected build keeps its marks.

**1.0.3 (2026-11-22)**
- Fixed: the gray tray of resources "here, not mined" on system badges listed resources your colonies were already mining (a colony mines its own planet and asteroids in range). They now count as mined: they move to your mining row on the badge and are underlined on planet panels. The pick on line 2 still means your mining stations.
- Fixed: in the system view, a colony on a moon (such as a capital on a gas giant's moon) showed only the planet's name at rest. Its panel now shows the colony's population, mood, bases and ground strength, and the capital star.
- New pictures on the Workshop page and in this guide, with today's badges, symbols and panels, a guide to reading a system badge, and the setting pictures in the settings tables.

**1.0.2 (2026-11-21)**
- The capital star on system badges, planet panels and hover panels now points straight up, in gold with an outline in the empire's color.
- Ship symbols are crisper: each symbol now sits on whole screen pixels at a whole-pixel size (it was resampled differently every frame, soft and shimmering), small details such as crates, figures and the explorer's magnifier are sampled sharper, and thin lines on small symbols are no longer boosted into ragged edges.
- New pictures for every setting in the launcher, cropped close so the difference shows at the size the launcher draws them, with Vanilla | Mod or Low | High halves, and settings descriptions that say what each picture shows.
- The four small symbol switches (shadow, outline, brightness, solid lines when small) are gone: they are always on with this mod's ship symbols. Values saved for them are ignored.
- Renamed: Overall overlay size, Nebula cloud graphics opacity, Nebula overlay map circles fill.

**1.0.1 (2026-11-21)**
- Overlay size starts one step bigger: the new Normal is the old Larger, and the old Normal is now Smaller; Larger is the old Largest. If you had picked Larger before, you now get the biggest size; pick Normal to go back to what you had.
- Galaxy Map Preset (was Galaxy map look) now has its own section, right above Adjust the preset.
- Custom look is now Adjust the preset: every setting there starts from the chosen preset (sliders at 1 and choices at "Preset's choice" leave it as the preset has it), so you can take Bold or Dark Galaxy and change only the part you want. If you used Use custom look before, your choices stay as the base while "Use my custom look from before" is on; turn it off to start from a preset.
- Nebula Boundaries overlay: explored plain nebulae are outlined with dashes instead of dots, which broke up when zoomed out (longer dashes than the outline of nebulae not yet explored, so the two still look different).
- In the system and location views, ships and stations you are building are marked with amber corners where the model will stand, the ship's symbol in the middle while the model fills in, and a progress bar with the share done, so a fresh build is easy to find. Ships on their way to be scrapped or retired show a small scrap icon beside them close in.
- Hover panels for ships, fleets, bases and colonized planets now show the owner's flag at the top right.
- New symbol for Manual fleets: three ship arrows of different sizes in a staggered column, in place of the plain ring.
- Derelicts (abandoned ships and stations you can claim) show their ship's outline as gray dashes in the system and location views, and a system with a known derelict gets a dashed hexagon after its name on the galaxy map.
- Pirates are marked with a skull and crossbones: after the name on their ships' and bases' hover panels, after the name of any system with a known pirate base, and as a small skull on their ships' and bases' symbols in the system view, which fades out with the symbols as you zoom in so battles stay clean.
- Top bar hotkeys: a fleet saved under a number key shows its fleet symbol (Attack, Defend, Invasion, Raid, Manual) instead of its lead ship's symbol.

**1.0.0 (2026-11-21)**
- Galaxy map badges hold steady: panning or tilting the map no longer makes names and badges flicker in and out, and a badge that does appear or go fades instead of popping.
- Hovering a system no longer hides the names and badges around it; the hovered badge is drawn on top of them.
- Ground strength now shows on badges, planet panels and planet hovers for every empire's colonies, as the game shows it: exact for your colonies and those in sight, the game's estimate otherwise.
- On system badges, resources found but not yet mined sit in their own gray tray under the panel, led by an outline pick-axe, so they read as present but unclaimed.
- Nebula Boundaries overlay: every explored storm is its own disc in a deep shade of its storm color with its own outline, so overlapping and nested storms show where their colors mix. Unexplored nebulae are dark slate discs with a dashed outline. Dark Galaxy uses a quieter version.
- New symbols: a pick-axe for mining stations and ships, a solid umbrella for resorts, an eye for monitoring stations, a magnifying glass for explorers, an adult and a child for passenger ships. All stations are hexagons. Freighters are hollow with one, two or three crates for their size, and spaceports carry the ship arrow with a ring per size.
- Plagues and disasters show as alerts (a green virus, an ochre volcano) on planet panels, planet hovers (with the name and time left) and system badges.
- New settings: Border width, Border opacity, Nebula cloud opacity and Nebula Boundaries fill opacity, with any look.

**0.9.17 (2026-11-21)**
- Fixed: after loading another save, the previous game could stay in memory, and system badges could pick up the previous game's details while the save loaded.

**0.9.16 (2026-11-20)**
- Fixed: after loading another save or starting a new game, ship frames could keep the previous game's empire colors, Ship Construction could show the wrong role symbols, and system badges and planet panels could briefly show the previous game's details.

**0.9.15 (2026-11-20)**
- Fixed: in a system view, the system's galaxy-map hover badge (with its star type line) could stay by the star wherever the pointer was. It now shows only on the galaxy map, where the game shows its own.

**0.9.14 (2026-11-20)**
- A selected fleet now gets the same fuel range ring as a single ship, in place of the game's yellow and orange circles; the jump range circle is gone for fleets too. A fleet's ring reaches as far as its lowest-fuel ship can go, and its label gives that ship's fuel ("Fuel 64% (lowest)"), turning red-orange below a quarter tank.

**0.9.13 (2026-11-20)**
- Fixed: empire territory didn't update when a system changed hands next to an empire's existing space (a conquered system kept its old owner's color and border). It now redraws when the game updates its territory, as the game's own does.
- Fixed: if the system badges had turned themselves off after an error, hovering a system made its badge disappear. The game's own badge now shows on hover in that case.
- Fixed: mid game, the system badges, colony rings and links to capital could switch back to the game's look for the rest of the session. They now read the galaxy's ship list safely, and a single bad frame no longer turns any map feature off.

**0.9.12 (2026-11-19)**
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.

**0.9.11 (2026-11-19)**

- Fixed: hovering a planet in the system view listed the resources of its whole neighborhood (its moons and asteroids too). The panel now shows that planet's own resources, with the ones your mining stations take underlined in your color.
- System badges on the galaxy map show what else a system holds: under your mining row, a faded row of the known resources you don't mine there yet, most valuable first. It shows on hover, and on your own systems at all times when the game's Location Badges are set to Detailed.
- A small sparkle after a system's or planet's name marks a resource worth a look: a super-luxury (Loros Fruit, Korabbian Spice, Zentabia Fluid) or one your empire is critically short of, that you don't mine there yet.
- Fixed: a ship's status badges could show on the galaxy map with no ship symbol beside them. They now show only where the ship's symbol is drawn, so the Private sector button and hidden stations hide their badges too.
- If the game didn't load this mod's art and shaders, the status line now says so ("Bundle not loaded: enable this mod in the game's mod list, or reinstall it").

**0.9.10 (2026-11-19)**

- The Private sector button now starts at Faded, so civilian ship and station symbols are quieter from the start. (Anyone who picked Full before starts at Faded once; pick Full again to keep it.)

**0.9.9 (2026-11-19)**

- Station symbols are drawn half again as large as ship symbols.
- Fixed: zoomed in partway, unsettled systems switched back to the game's boxed name labels. They now keep this mod's plain name, with its alert icons, at every zoom.
- New third button, Private sector: Full, Faded or Removed, for the symbols of freighters, passenger and mining ships, mining stations and resort bases. Warships, tankers, explorers, construction and colony ships and other stations are untouched, and a private ship you hover or select always shows.
- Station symbols show only from the system view in. The system badge lists them on the galaxy map. Your mining shows on the panels instead.
- Long-range scanner coverage drawn as one thin cyan outline, merged where scanners overlap. "Clearer nebula boundaries" is now "Clearer area boundaries"; your choice carries over.
- Fixed: spaceport and station symbols seemed to vanish as you zoomed in on a busy planet. Symbols now draw in priority order: warships over stations over civilian ships.
- The base diamond sits wholly outside the colony ring. System badges show the dominant race's portrait at all times.
- Fixed: the game's "Ship and Base Symbols Scale" option did nothing to this mod's symbols. It now sizes them.
- The count row in the summary bar at the bottom shows this mod's symbols.

**0.9.8 (2026-11-19)**

- Ship symbols now draw over the ship models in the system and location views.
- Two new buttons left of the game's zoom buttons. Territory: Full, Borders only or Off. Ships close in: Normal, Tactical or Clean. A button turns orange while it isn't at its default, and your choices are kept between games. New setting "Territory and ship view buttons" to hide them.

**0.9.7 (2026-11-18)**

- Ships in the middle of a hyperjump stay easy to find when you zoom in.
- Symbols, rings, pings and other map markers now follow the game's User interface size option, as the panels already did. Overlay size still applies on top.
- Fixed: systems with only a refuel point or a known ruin or wonder kept the game's own badge. They now get this mod's badge.
- Fixed: a hovered system badge could show the wrong race's portrait when other mods change the order of the game's race list.

Full history: [Releases](https://github.com/salemonz/DW2-Refreshed/releases).
