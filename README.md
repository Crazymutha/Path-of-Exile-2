# Path of Exile 2 Loot Filter

This repository contains the `PoE2_Loot.filter` item filter used by Path of Exile 2. The filter styles and hides ground items according to its rules.

## Install

The filter is stored in the Path of Exile 2 Documents folder. In game, select it under **Options > Game > Item Filter**. If it does not appear, confirm the file has the `.filter` extension and is in the game's filter folder.

## Editing

Edit `PoE2_Loot.filter` with a plain-text editor. Filter rules are evaluated from top to bottom; keep item class names and syntax valid for Path of Exile 2. See the [official item filter reference](https://www.pathofexile.com/item-filter/about).

Only `.filter` files and the repository documentation are intended to be tracked; other local game data is ignored by `.gitignore`.
