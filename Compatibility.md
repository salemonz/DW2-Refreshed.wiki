# Compatibility

Each Refreshed mod works on its own, and they're made to work together. You never need to arrange load order by hand: where order matters, the mods tell DW2 Mod Launcher and it handles it.

## How the Refreshed mods fit together

| Mods | How they relate |
|---|---|
| [Lighting](Refreshed-Lighting) + [Visual Effects](Refreshed-Visual-Effects) | Made as a pair. Shields, beams and engines read clearly against Lighting's darker scene. |
| [Lighting](Refreshed-Lighting) + [Planets and Stars](Refreshed-Planets-and-Stars) | Planets and Stars looks right without Lighting and best with it. |
| [Planets and Stars](Refreshed-Planets-and-Stars) + [Galaxy and Overlays](Refreshed-Galaxy-and-Overlays) | Planets and Stars covers planets, stars up close and skies; Galaxy and Overlays covers the galaxy map. Together they share one shader compile at startup. |
| [Flags](Refreshed-Flags) + [Shipset Colors](Refreshed-Shipset-Colors) | Partners. Flags has the Empire Color button and Shipset Colors the Ship Color button next to it. Update both together. |
| [Ground Units](Refreshed-Ground-Units) replaces [Troop Symbols](Refreshed-Troop-Symbols) | Ground Units' "Alternate symbols" set is the newer version of Troop Symbols' art. Keep Troop Symbols only if you want its symbols everywhere the game draws troops, including Ground Units' battle cards. |
| [Galaxy and Overlays](Refreshed-Galaxy-and-Overlays) replaces [Ship Symbols](Refreshed-Ship-Symbols) | With both installed, Galaxy and Overlays' symbols are used. Its page explains how to keep Ship Symbols' art instead. |
| [Resources](Refreshed-Resources) | Doesn't overlap any other Refreshed mod. |

## Replacing older versions

Unsubscribe from these before using the new ones:

- **Refreshed Flags v2** replaces the old Refreshed Flags and the per-race flag mods. Empires in old saves that used those flags show no flag until you pick one with the Game Editor's Flag button. See [Refreshed Flags](Refreshed-Flags).
- **Refreshed Ground Units v2** replaces the old Refreshed Ground Units. Old saves keep working.
- **Refreshed Galaxy and Overlays** replaces Refreshed Ship Symbols.
- **Refreshed Ground Units v2** also replaces Refreshed Troop Symbols. Troop Symbols can stay installed with it; see its page.

## Other mods

| Mod | With the Refreshed mods |
|---|---|
| **DW2-XL** | Works with all of them. Lighting and Galaxy and Overlays handle XL's extra star types; Planets and Stars its extra planet and star types; Ground Units adds art for XL's added troops. Order is handled for you. |
| **Troop Logistics** | Works. It overlaps [Ground Units](Refreshed-Ground-Units) on the colony summary's troop rows and troop icons: each mod has a switch per feature, and with both on, the one later in the load order draws it. Galaxy and Overlays' upright ship symbols take over from Troop Logistics' while that setting is on. |
| **Settings Keeper** | Works. With Galaxy and Overlays' Bold or Dark territory style, Settings Keeper's territory flag and fill settings have no effect. |
| **Control The Stars** | Works. Its star density and nebula settings apply to Planets and Stars' skies. |
| **Other flag mods** | Their flags for playable races appear in Refreshed Flags' picker under their race. |
| **Other art mods** (troop symbols, resource icons, ship symbols) | The one later in the load order wins. |

### What would conflict

Mods that replace the same parts of the game's drawing:

- **Scene lights or tone mapping:** conflicts with Lighting.
- **Shield, weapon, engine or explosion shaders:** conflicts with Visual Effects.
- **Planet, star or sky shaders:** conflicts with Planets and Stars.
- **Galaxy map star, territory, symbol or overlay shaders:** conflicts with Galaxy and Overlays.

If you find a conflict not listed here, please [report it](https://github.com/salemonz/DW2-Refreshed/issues).

## Saves

All Refreshed mods are safe to add to a game in progress. Most are also safe to remove; see each mod's page. A few changes only apply to things created after you add the mod, such as AI empires' flags.
