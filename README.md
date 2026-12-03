<h1 align="center">Shelf Limiter</h1>

<p align="center">
  <img src="About/Preview.png" alt="Shelf Limiter" width="324">
</p>

**Tell a shelf to hold only 10 meals, or cap an entire stockpile at 300 steel.** Shelf Limiter adds per-item and category-wide storage limits to RimWorld 1.6 and 1.7.

[GitHub Releases](https://github.com/kolop049/Shelf-Limiter/releases) · [Nexus Mods](https://www.nexusmods.com/rimworld/mods/731)

## Features

- Set a maximum for an individual item or a shared maximum for a category and its subcategories.
- Set limits on vanilla shelves, small shelves, nutrient paste hoppers, stockpile zones, and dumping stockpile zones.
- Apply one shared limit across linked shelves or an entire stockpile zone.
- Account for items pawns are already hauling to storage and clamp limits to the storage’s physical capacity.
- See the stored amount and configured limit in the item’s tooltip. A colored marker shows whether storage is below, at, or above its limit.
- Copy limits with RimWorld’s built-in storage settings copy and paste. Limits persist in saved games.

## Requirements

- RimWorld 1.6 or 1.7
- [Harmony](https://steamcommunity.com/sharedfiles/filedetails/?id=2009463077)

## Installation

1. Download the latest release.
2. Extract the `Shelf Limiter` folder into RimWorld’s `Mods` directory.
3. Enable Harmony and Shelf Limiter in the mod list. Place Harmony above Shelf Limiter in the load order.

## Usage

Open the **Storage** tab and type a number beside an item or category. For example, a **Foods** limit of `300` counts 200 rice, 70 corn, and 30 meals toward the same cap.

- Entering a number beside an unchecked item enables that item if the storage supports it. Category limits use your existing item filters.
- Press **Enter** to leave the field. Clear the number or right-click the field to restore `Default`.
- Select multiple storage targets to edit them together. If their limits differ, the field shows `Mixed`. Entering a number applies it to every selected target.
- Use **Reset limits** to clear all limits for the selected storage and keep its item filters.

If you lower a limit below the amount already stored, pawns can haul the excess away when another valid destination has room.

## Compatibility

Shelf Limiter uses Harmony patches and supports the vanilla storage types listed above. Mods that rewrite storage or hauling may require compatibility work.

Pawns use their normal work and storage priorities. Shelf Limiter checks the cap before a stack-merge job starts to prevent repeated failed hauling attempts. Partial stacks within the same shelf group may stay separate while the group is at its cap.

## License

The original Shelf Limiter source code is available under the [MIT License](LICENSE). RimWorld and any visual elements derived from it belong to Ludeon Studios. See [Third-Party Notices](THIRD-PARTY-NOTICES.md).
