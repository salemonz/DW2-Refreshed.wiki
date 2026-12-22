**Hundreds of new flags for every race, AI empires that actually fly them, a flag picker that shows them all, and a way to change any empire's flag mid-game.**

## At a glance

- **Current version:** [1.1.2](https://github.com/salemonz/DW2-Refreshed/releases/tag/DW2R-Flags-v1.1.2)
- **Steam Workshop:** [Refreshed Flags v2](https://steamcommunity.com/sharedfiles/filedetails/?id=3829956114)
- **What it touches:** flag art and the flag picker. It changes no game data: the flags live in their own folder, and the picker and editor changes are made in code.
- **Existing saves:** safe to add to a running game. AI flags change only for empires created afterwards.
- **Requirements:** the [DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases). It does not work through the game's own Modifications menu. Tested with Distant Worlds 2 version 1.3.8.8.

This is the new version of Refreshed Flags. If you use the old Refreshed Flags or any of the per-race Refreshed Flags mods, unsubscribe from them first (see [Compatibility](#compatibility) about old saves).

## What it does

### 381 new flags

- **Every playable race gets its own set**, true to the race's shapes, colors and feel: from 6 for Atuuk and Wekkarus up to 50 for the Zenox.
- **The game's own flags stay.** Nothing is replaced, so every vanilla flag is still there to pick.
- **Empire colors match the flag**, just like the game's own flags.

![New flags, part 1](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/new-flags-part-1.jpg)

![New flags, part 2](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/new-flags-part-2.jpg)

![New flags, part 3](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/new-flags-part-3.jpg)

### AI empires fly the new flags too

In the base game, AI empires only ever use the six standard flags of their race, always in the same order: every Human AI gets Human flag 1, the next one gets flag 2, and so on. Flag mods, including the old Refreshed Flags, could only add flags for you to pick. The AI never touched them, so every galaxy looked the same.

With this mod:

- **Every AI empire picks a random flag from all of its race's flags**, the game's own and the new ones. A Zenox AI picks from 56 flags, not 6.
- **No two empires share a flag** while unused ones are left.
- **Their empire colors match their flags.**
- **Every new galaxy looks different.** You'll meet rivals flying flags you've never seen.

You can switch this off in the mod's settings if you prefer the base game's flags for the AI.

### A flag picker you can use

The game's flag picker is a small, unlabeled grid that runs off the screen once mods add flags. This mod replaces it with:

- **Each race's flags under its own name**, with a divider line, the game's flags first and then the new ones.
- **Only playable races.** No Shakturi or Hive flags cluttering the list.
- **Sized to your screen**, with a scroll wheel and scroll bar when it doesn't all fit.
- **Pirate games get the same picker** for the pirate flags (Pirate Faction and Lone Pirate).

![The grouped flag picker](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/grouped-flag-picker.jpg)

![Scrolling through the race groups](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/scrolling-through-race-groups.jpg)

![The pirate flag picker](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/pirate-flag-picker.jpg)

### Choose your empire color

The Your Empire and Government page and the Refugee Fleet page get an **Empire Color** button right of the flag. Use it to pick your empire's primary color separately from your flag. Changed your mind? The **Flag** entry at the top of the list goes back to your flag's color. (This used to be part of Refreshed Shipset Colors, now [Refreshed Shipset Color Framework](Refreshed-Shipset-Color-Framework).)

### Change any empire's flag mid-game

The Game Editor's empire page gets a **Flag** button, between Government and Primary Color, showing the empire's current flag. Click it to open the same picker. The new flag and its matching empire color apply at once and stay when you save. Handy for a fresh look, or if an empire's flag ever goes missing.

Primary Color gets the same **Flag** entry at the top of its list, to put an empire back on its flag's color, and shows "Flag" while it has it.

![The Flag button in the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/flag-button-game-editor.jpg)

![Picking a new flag in the Game Editor](https://raw.githubusercontent.com/wiki/salemonz/DW2-Refreshed/images/flags/picking-new-flag-game.jpg)

## Settings

Open the DW2 Mod Launcher, select Refreshed Flags v2 in the mod list and open its mod settings. Settings apply the next time you start the game from the launcher.

### Flags

| Setting | Options | Default | What it does |
|---|---|---|---|
| AI empires use all flags | On / Off | On | AI empires pick a random unused flag from all of their race's flags, including the new designs. Off: they use only the six standard flags, as in the base game. Applies to empires created from then on (new games, and empires that form later). Existing empires keep their flags. |

## Compatibility

- **Changes no game data**, so it doesn't clash with data mods.
- **[Refreshed Shipset Color Framework](Refreshed-Shipset-Color-Framework):** works alongside it. Its Ship Color button follows this mod's Empire Color button. Its [Ship Painter](Refreshed-Shipset-Color-Framework#ship-painter) (3.1 or later) has a **Change flag** button that opens this mod's flag picker, so you can change your flag during play (this mod 1.1.0 or later). Update both together: an older Shipset Colors (1.1.0 or earlier) still has its own Empire Color button, and then this mod leaves empire color to it.
- **Old Refreshed Flags mods** (the old all-in-one mod and the per-race ones): unsubscribe from them. This version names its flags differently, so in a save made with the old mods, an empire that uses one of their flags shows no flag. Open the Game Editor (game menu), pick that empire and click its flag to give it a new one.
- **Other flag mods:** flags they add for the playable races show up in the picker too, under the right race.
- **Settings Keeper:** works with it. If Settings Keeper remembers a flag from the old mods, it falls back to the default once. Pick a new flag and it remembers that one.
- **Load order:** no special needs.
- **Removing this mod:** empires that use one of its flags show no flag. Pick a new one in the Game Editor.

## Troubleshooting

- **An empire shows no flag.** Its save uses a flag from the old Refreshed Flags mods, or from this mod after you removed it. Open the Game Editor from the game menu, pick the empire, click its Flag button and choose a new flag.
- **AI empires still fly only the standard flags.** Check that "AI empires use all flags" is on. It only affects empires created after you turn it on, so existing AI empires keep their flags. Start a new game to see it.
- **The Empire Color button is missing on the new game page, with a "Empire color button failed" error.** Update to 1.1.2 or later. Older versions failed when a translation or another mod changed the game's "Empire Flag" or "Fleet Flag" text.
- **Two Empire Color buttons, or none where you expect one.** Update Refreshed Shipset Color Framework (formerly Refreshed Shipset Colors) to the current version along with this mod.
- **The mod doesn't seem to load.** It needs the DW2 Mod Launcher. Start the game through the launcher with the mod enabled; the game's own Modifications menu can't run it.

For general steps, see [Troubleshooting](Troubleshooting).

## Version history

**1.1.2** (2026-12-22)
- Fixed: the Empire Color button was missing from new-game setup, with an error message, when a translation or another mod changed the game's "Empire Flag" or "Fleet Flag" text.

**1.1.1** (2026-12-11)
- Faster new-game setup: the game no longer reads every flag's colors again each time it lists the flags (five or more times per setup). Opening the setup and changing pages or flags no longer stutters with this mod's 381 flags.
- Fixed: a Refugee Fleet start could give your empire the color of the flag you had before, not the one you picked. With Empire Color on "Flag", your empire now always starts in your flag's color.

**1.1.0** (2026-12-05)
- Change your flag during play from Refreshed Shipset Color Framework's Ship Painter: its "Change flag" button now opens this mod's flag picker, with every playable race's flags grouped. The pick sets your flag and empire color, as in the Game Editor.

**1.0.6** (2026-11-30)
- Signed release: DW2 Mod Launcher can now confirm this update comes from the mod's author. Nothing in the game changes.

**1.0.5** (2026-11-25)
- Mod page: a link to the full guide on this wiki is now at the top. Nothing in the game changes.

**1.0.4** (2026-11-22)
- Behind the scenes: the mod page's screenshots now load from the DW2 Refreshed wiki. Nothing in the game changes.

**1.0.3** (2026-11-21)
- Behind the scenes: updated the shared code the Refreshed mods use to start fresh when you load another save or start a new game. Nothing you see changes.

**1.0.2** (2026-11-20)
- Fixed: an empire color picked in a new-game setup you canceled no longer carries over to a new game started after playing a save; the color follows the flag again until you pick one.

**1.0.1** (2026-11-19)
- Now also available without Steam: install it from DW2 Mod Launcher's Browse Mod Catalog.

**1.0.0** (2026-11-15)
- Empire color has moved here from Refreshed Shipset Colors: an Empire Color button right of the flag on the Your Empire and Refugee Fleet pages, with a Flag entry to go back to the flag's color, and the same Flag entry on the Game Editor's Primary Color.
- Game Editor: changing an empire's flag now also shows "Flag" on Primary Color straight away, instead of the old color until the page was reopened.

**0.1.0** (2026-10-30)
- First release of Refreshed Flags v2: every Refreshed Flags design for every race in one mod (381 flags), alongside the game's own flags, which are no longer replaced.
- A new flag picker for new games: each playable race's flags under its name, the game's flags first, then this mod's. Pirate games get the pirate flags in the same layout. It fits your screen and scrolls with the mouse wheel when needed.
- Change an empire's flag in a running game: Game Editor, pick the empire, then click its flag (under Government). Its color changes to match. Useful if a flag ever goes missing.
- AI empires pick a random unused flag of their race, from the game's flags and this mod's, and their empire color matches it. Setting "AI empires use all flags" (on by default) switches this off.
- The flags have new names, so saves made with the older Refreshed Flags mods won't show those flags. Re-pick them by clicking the empire's flag in the Game Editor.

Full list: [Releases](https://github.com/salemonz/DW2-Refreshed/releases).
