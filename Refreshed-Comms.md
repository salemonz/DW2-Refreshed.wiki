**Your ships talk. Fleets call contacts and losses, damaged ships report their shields, armor and hull, freighters beg for escorts and colonies cry for help, each race in its own voice. Messages float under the ship saying them, and a chat box keeps every line.**

![A battle over Karusos: the chat box on the left, two escorts' damage reports floating under them on the right](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/comms/comms-battle.jpg)

## At a glance

- **Current version:** [1.0.0](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Comms-v1.0.0)
- **Steam Workshop:** [Refreshed Comms](https://steamcommunity.com/sharedfiles/filedetails/?id=3860066890)
- **Feedback:** if a line reads wrong, or comms get too busy or too quiet, say so in the Workshop comments or [report it here](https://github.com/salemonz/DW2-Refreshed/issues).
- **What it touches:** text on screen only. Comms report what happens; they change nothing in the game.
- **Existing saves:** safe to add to or remove from games in progress. Nothing from this mod is stored in your save.
- **Requires:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases).
- **Tested with:** Distant Worlds 2 version 1.3.8.8.

## What it does

In vanilla, ships fight and die and you barely notice, and there's no easy way to see every battle at once or to tune in to one. Refreshed Comms lets your ships, military and civilian, talk about what is happening to them, in the spirit of Starsector's combat messages and Homeworld's unit chatter. It's text, not voice, so it can carry each ship's status with it.

### Two views

- **Full** (the default): each new message floats briefly just under the ship, fleet or colony saying it, with its symbol, gauges and name over the text, and the chat box keeps every line so you can read back what faded.
- **Chat box only:** the chat box alone.

The small switch left of the **Local** tab changes the view in play: it shows the view in use (an eye in a box for Full, three lines of text for the chat box). The comms button at the chat box's lower corner opens and closes comms. **Closed means quiet:** only the button shows, with no count of missed messages and no sound.

### The chat box

The chat box sits above the selection panel at the lower left, as wide as the panel. It's meant to be left open: at rest it has no frame, just text over a soft shadow, older lines dimmed. The frame, close button and scrollbar appear with the mouse over it. Empty space in it clicks through to the map. While an empire list at the top left is expanded, the chat box steps aside.

Prefer it on the other side? Set **Comms position** to Right in the settings: the chat box then sits above the buttons at the lower right, with the comms button at its lower right corner. The game's message banners stop above it, so the two never overlap. When one of the game's popups or decision windows covers that spot, comms hide until it closes.

![Comms position on Right: the chat box above the buttons at the lower right, in a battle over Karusos](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/comms/chat-box-right.jpg)

Each message is one line:

- the date (month.day);
- the speaker's symbol, in its owner's color;
- three small gauges for **shields, armor and hull** (blue, amber, gray), filled from the bottom with what's left, with a dash where a ship has no shields or armor;
- the speaker's name, then the text.

![The chat box in a battle: fleets, warships, freighters and a colony](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/comms/chat-box.png)

How each line reads:

| What | How it looks |
|---|---|
| A loss, a ship going down or captured, a colony lost | Bold orange, with a short radio sound |
| Fleets, stations and colonies | Bold, with a bar in the name's color at the left |
| Warships and civilians | Normal text |
| An enemy's hail | Red name and text, the enemy's flag in place of the gauges |

- **Hover** a line to see the ship's type (or "Fleet, N ships", or "Colony"), system, status and, for a fleet, its commander's persona.
- **Click** a line to select that ship, fleet or colony and take the camera to it.
- When the same speaker talks again within a few seconds, its new line is added to its last one.

### Channels

The tabs run along the bottom of the chat box, right of the button.

- **Local** (always first): in peacetime, the routine talk of the system in view (see [Local chatter](#local-chatter)). When that system has a fight, Local shows one line pointing to it ("Fighting in Karusos: four new. Click to listen.") and the fight's tab pulses gently.
- **One tab per battle:** a channel opens for each system with fighting, with a count of the messages you haven't read. A few seconds after the last shot the tab reads "Karusos (over)", dimmed, and a minute later it closes (not while you're reading it).
- **Double-click a battle's tab** to go to the fight: the latest speaker still there is selected, or the system is shown.
- With **Follow the camera into battles** on (the default), comms switch to a battle's tab while you look at its system, and back to Local when you look away.
- When the tabs don't fit, the battle tabs scroll with `<` and `>` arrows, lit when a tab they hide has news.

### Who speaks

- **Fleets** speak for their ships about the fight: enemy sighted and how many, engaging, taking fire (and how many of their ships), a loss, a kill, reinforcements, the enemy retreating or fled, pursuing, all clear. "They've jumped out" and "all clear" come only once no hostile ship you can see is left in the system; when only some of them run, the fleet calls out the one that is leaving.
- **Each ship** reports its own condition, never grouped: shields below half, shields failing, armor gone, hull hit, going down, its retreat, and heading for repairs afterwards. Each call comes once and only again after the ship has been repaired.
- **A ship in no fleet** speaks for itself about everything.
- **Civilians** (freighters, miners, passenger liners, explorers, constructors, colony ships) are chattier than warships: they call for help, panic and run, each type in its own words. A colony ship's crew worries about its sleepers.
- **Stations** hold their post: contact, guns firing, damage, launching their craft.
- **Colonies** report an enemy fleet approaching, bombardment, each facility lost, invasion and the colony lost.
- **Boarding:** a ship reports being boarded, beating the boarders back, being outmatched, and being captured.
- **Strike craft:** a carrier or base calls launching its craft, and the last one back aboard.
- **Space creatures:** sighted, attacking, killed.
- **The enemy** (with **Enemy taunts** on): now and then an enemy warship hails yours in its own people's voice: a threat when the fight begins, gloating when you lose a ship, defiance when they lose one.

![Damage reports floating under two escorts](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/comms/labels.png)

### Local chatter

Local is for peacetime. It only speaks when you settle the camera close on something: zoomed in, the speaker near the center of the view, the camera still for a few seconds. The ship, station or colony you have selected speaks first. Following a freighter, you'll hear its run; scrolling around giving orders, Local stays quiet.

- Ships talk about what they are really doing: one on its way in asks for a berth, one leaving says so, and one going to be broken up knows it's the last trip.
- Spaceports, mining stations and colonies answer the ships that call them; some exchanges run a few lines, and a few get testy.
- Miners at the seam or drawing gas, constructors at their site, new ships leaving the yard.
- Explorers report what they find: the star, planets, rich deposits, habitable worlds.
- Stations make announcements: resorts, research stations, defense bases.
- Your ships greet each other and chat about sports and festivals, odd things seen out there and broken equipment, and now and then a civilian complains to the local authorities.
- Civilians ask your warships for war stories and secrets; each race has its own way of not answering.
- **News:** ships, stations and colonies pass on what is really happening in your empire and around it: raids and sieges, wars, lost ships, new technology, colonies' moods, pirate bases, ruins, newly charted systems and places worth seeing.
- Warnings of pirates and space creatures in the system.
- **Discoveries** (ruins, derelicts, finds) show on Local wherever you are looking.

Everything said on Local shares one pace, with a longer quiet spell after a long conversation. Idle chatter goes quiet above 2x game speed, and while that system has a fight.

![Local at Elaux Spaceport: port control and freighters](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/comms/port-local.png)

### Voices

Every line fits its speaker. Content is layered:

- **Race:** all 13 playable races speak in their own voice, built from their lore, temperament and personality: how they talk, what they care about, how they panic, what they call their escape craft. Proud Mortalen warriors welcome a worthy fight and never apologize for it; Teekan traders count the cost of every dent; the Wekkarus speak slowly of the deep; Gizurean are always hungry and very sure of themselves; Zenox tell stories about everything. Other races speak a plain voice.
- **Persona:** each fleet and warship has a character, kept for the whole game: plain, bold, careful, commanding, unsure, unruly or ruthless, each told the way its race would. A fleet whose admiral has character traits takes its persona from them. Commanders keep their persona in peacetime, in small talk, news and how they dodge a question.
- **Government:** a hive mind says "we" and feels its losses as one body; republics, monarchies, guilds, technocracies and the rest show through in some of the lines.
- **Pirates** have a voice of their own, raiders, smugglers and mercenaries alike: shares, the take, the crew's vote. Anyone who lives on a planet is "dirtborne".
- **To strangers:** taunts and greetings for foreign ships are more theatrical than what a crew says to its own.
- **Against one enemy:** a few lines come up only against an old foe.

Recent lines aren't repeated.

### Pacing

- Each channel has a **real-time budget**, so the log stays readable even at high game speeds.
- **Priorities:** losses and heavy damage beat first contact, which beats status reports, which beat idle talk. Low-priority lines are dropped, never queued, so the log never runs behind the fight.
- Cooldowns per speaker and per kind of message.
- Numbers are written as words from zero to nine.

## Settings

Open the **DW2 Mod Launcher**, select **Refreshed Comms**, and open its mod settings. **Settings apply on the next game launch.**

| Setting | Options | Default | What it does |
|---|---|---|---|
| Open comms when a game starts | On, Off | On | Show the chat box as soon as a game starts or loads. Off: only the comms button shows until you click it. |
| Comms view | Full, Chat box only | Full | Full: each new message floats briefly under its speaker, and the chat box keeps every line. Chat box only: the chat box alone. The switch left of the Local tab changes it in play. |
| Comms position | Left, Right | Left | Left: above the selection panel. Right: above the buttons at the lower right, with the game's message banners kept above the chat box. |
| Follow the camera into battles | On, Off | On | Comms switch to a battle's tab while you look at its system, and back to Local when you look away. Off: Local points to the battle and you click in. |
| Idle chatter on Local | On, Off | On | Your ships' and stations' routine talk on Local, zoomed in close in peacetime. Off: Local only points you to battles. |
| Enemy taunts | On, Off | On | Now and then an enemy warship hails yours: a threat, gloating or defiance. |
| Chatter level | Normal, Less chatter, Minimal chatter | Normal | Less chatter: idle talk at half the rate, the smallest battle calls left out, fewer taunts. Minimal chatter: battles report only what matters (contact, taking fire, losses, heavy damage, retreats, boarding, colonies), and Local only warns of pirates and creatures and reports rare discoveries. Losses and ships going down always get through. |
| Message sound | Off, Quiet, Normal, Loud | Normal | A rising tick and a burst of radio static for losses, ships going down or captured, and a colony lost. Every other message is silent. Plays only with comms open, for the tab you're viewing. Follows the game's sound-effect volume. |

## Adding or translating lines

The lines are plain text files in the mod's `lines\en\` folder, one file per voice (a race, a persona, a government, the pirates), grouped by event and speaker. `lines\README.txt` explains the format, the events, the speakers and the placeholders such as `{enemy}`, `{count}` and `{target}`. Edit a file, or add your own, and the new lines are used on the next launch.

## Good to know

- **Only your own empire speaks**: your ships, stations and colonies, plus the odd enemy hail.
- **Performance:** a fraction of a millisecond per frame. Ships are checked twice a second, and only those in or near a fight closely.

## Credits

fateash collaborated on many of the peacetime conversations and inspired many more.

## Compatibility

- **Works alone.** Ships show the game's own symbols.
- **[Refreshed Galaxy and Overlays](Refreshed-Galaxy-and-Overlays):** pairs well. Comms use its ship and fleet symbols, and the two share one label under a ship: while a ship speaks, its message hangs under that mod's label without a jump.
- **[Refreshed Visual Effects](Refreshed-Visual-Effects):** pairs well. A dying ship's last words stay over the drifting wreck until the final blast.
- **Mods that replace the game's ship symbols:** their symbols show in comms too.
- **DW2-XL:** works with it.
- **Conflicts:** none known. Comms only read the game and draw their own text.

## Troubleshooting

- **No messages:** open comms with the button above the selection panel's left end (or, with **Comms position** on Right, above the buttons at the lower right). Only your own empire speaks.
- **Local is quiet:** zoom in close on a ship, station or colony and hold the camera still a few seconds, at 2x game speed or slower. Check that **Idle chatter on Local** is on and **Chatter level** isn't Minimal.
- **Too much or too little:** change **Chatter level**, or turn **Enemy taunts** or **Idle chatter on Local** off.
- **Messages float over the screen and you'd rather they didn't:** set **Comms view** to Chat box only, or click the switch left of the Local tab.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.0.0 (2026-12-24)**
- Out of beta.
- Ships talk about what they are really doing, and miners at gas giants talk about gas, not ore.
- News on Local: what is really happening in your empire and around it.
- Ships chat with each other more, and civilians ask your warships questions they won't answer.
- Your warships' commanders keep their personality in peacetime.
- Over 20,000 new lines, nearly all peacetime, so you hear the same one far less often. They don't mean more talk: Local now shares one pace, a little calmer at busy ports. fateash collaborated on many of the new conversations and inspired many more.
- Fixed: a ship that has told everyone to abandon it no longer goes on to call its shields, fight back or retreat.
- Fixed: when a fight starts, the first call is the enemy sighted, not the damage.
- Fixed: fewer messages that contradict themselves.
- Fixed: with Refreshed Visual Effects, a kill is called as soon as the enemy ship is lost, not after its last explosion.
- Fixed: wording such as "one Human raider ships" and "a Ackdarian raider".

**0.6.5 (2026-12-23)**
- Fixed: with **Comms position** on Right, the chat box no longer draws over the game's message popups and decision windows. It hides while one covers it and comes back when the popup closes.

**0.6.4 (2026-12-22)**
- Settings: **Comms position** shows a preview picture of Left and Right in the launcher.

**0.6.3 (2026-12-22)**
- New setting **Comms position**: Left (as before) or Right, above the buttons at the lower right.
- Fixed: ships no longer say the enemy is gone while enemies are still in the system.
- Lines: 11 races and the pirates revised with more character, with new taunts and greetings for foreign ships. Raiders, smugglers and mercenaries have taunts of their own.
- Lines: races no longer mention old history that the game's stories reveal.
- Line packs can aim lines at any enemy that isn't a pirate (`vs empires`, see `lines\README.txt`).

**0.6.2 (2026-12-20)**
- Lines: Teekan first-contact calls reworded to sound more like traders.

**0.6.1 (2026-12-20)**
- Workshop page only: the preview picture and the beta note.

**0.6.0 (2026-12-20)**
- First release (beta), on Steam and in DW2 Mod Launcher's Browse Mod Catalog.

Yes, GenAI is used in my workflow.
