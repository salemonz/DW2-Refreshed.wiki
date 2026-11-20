# Installing

The Refreshed mods need **[DW2 Mod Launcher](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases)**. It loads the mods' code into the game, applies their changes to the game's data and holds their settings. Install it first. ([Refreshed Resources](Refreshed-Resources) is art only and also works from the game's own Modifications menu, but the launcher is still the easiest way to manage it.)

## 1. Install DW2 Mod Launcher

1. Download the newest `DW2ModLauncher-...-win-x64.zip` from the launcher's [Releases](https://github.com/lucky-wolf/DW2-Mod-Launcher/releases) page.
2. Extract it to a folder of your choice (not inside the game folder).
3. Run `DW2ModLauncher.exe`. It finds Steam, GOG and direct-purchase copies of the game. If it can't, it asks you to choose the game folder.
4. From now on, start the game with the launcher's **Play** button. Starting the game any other way runs it without the mods' code.

## 2. Get the mods

Pick one way. They all end with the mod in the launcher's mod list.

### With Steam

1. Open the mod's Steam Workshop page (links on [Home](Home)) and click **Subscribe**.
2. Steam downloads it. The launcher lists it the next time it opens.

Steam keeps it up to date.

### Without Steam (GOG, direct purchase, or by choice)

Every Refreshed mod except [Refreshed Resources](Refreshed-Resources) (Steam only for now) is in the launcher's catalog.

1. In DW2 Mod Launcher, click **Browse Mod Catalog**.
2. Search for **Refreshed**, select the mod and install it. If it needs another mod, the launcher can fetch that too.

Mods installed this way update automatically. Browse has a checkbox to turn that off.

### By hand

1. Open [Releases](https://github.com/salemonz/DW2-Refreshed/releases) and download the mod's `.zip` (named like `DW2R-Lighting-v1.3.1.zip`).
2. Extract it into the game's `mods` folder, for example `C:\Program Files (x86)\Steam\steamapps\common\Distant Worlds 2\mods\`. You should get a folder like `mods\DW2R-Lighting\` with a `mod.json` inside it.

To update, delete the mod's folder and extract the new zip.

## 3. Enable and play

1. In DW2 Mod Launcher, check the box next to each mod you want.
2. Optional: open a mod's settings (see [Mod Settings](Mod-Settings)).
3. Click **Play**.

The game's status line (top of the screen, in game) lists the loaded mods. Gray means all is well; yellow or red means a mod has something to tell you. Click it for details.

## Updating

- **Steam:** automatic.
- **Catalog:** automatic unless you turned it off. Outdated mods are marked in the mod list.
- **By hand:** replace the folder with the new release.

Restart the game after an update.

## Removing a mod

Uncheck it in the launcher, then unsubscribe on Steam, or right-click it and choose **Delete Mod** (catalog or hand installs). Each mod's page says whether it's safe to remove from a game in progress. Most are.

## Old versions

Some mods replaced older Steam items: **Refreshed Flags v2** replaces the old Refreshed Flags and the per-race flag mods, **Refreshed Ground Units v2** replaces the old Refreshed Ground Units, and **Refreshed Galaxy and Overlays** replaces Refreshed Ship Symbols. Unsubscribe from the old one first. The mod pages say what happens to your saves.
