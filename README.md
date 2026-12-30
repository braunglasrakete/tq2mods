# Titan Quest II mods

Three optional gameplay mods and a browser tool for customizing movement and attack speed independently.

**Compatibility** · Works with the latest PC Early Access version tested on December 30, 2026. A player confirmed both speeds at 1.5× and increased vendor stock in game. The other speed combinations, scavenger quantities, rarity changes and loot odds have not all been verified in game. Future game updates may require new files.

[Browse releases](https://github.com/braunglasrakete/tq2mods/releases) or download individual files below.

| Download | What it changes |
| --- | --- |
| [Speed Builder](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/TQ2-Speed-Builder.html) | Choose movement and combat (attack) speed separately from 1.0× through 2.0× in 0.1 steps. Casting speed stays unchanged. |
| [Triple Merchant Stock](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/03-TripleMerchantStock.zip) | Triples standard vendor offer counts and scavenger box quantities. Boxes may stack. |
| [Better Merchant Rarity](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/04-BetterMerchantRarity.zip) | Enables Infrequent gear in 12 vendor equipment pools. Vendors already roll Rare items. Scavenger purchases retain their existing Rare and Infrequent chances. |
| [Better Loot](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/05-BetterLoot.zip) | Raises the base shares of Rare, Infrequent and Epic items by 50% each. Common and Magic shares decrease proportionally. Level and encounter rules still apply. |

## Build your speed mod

1. Download **TQ2-Speed-Builder.html** and open the saved file in Chrome or Edge. If your browser displays the source, use **Save link as** and keep the .html extension.
2. Select the original **TQ2-Windows.utoc** and **TQ2-Windows.ucas** together from the game's `TQ2\Content\Paks` directory. Hold Ctrl to select both.
3. Choose each multiplier. Select 1.0× to keep that speed unchanged. To restore both defaults, remove the previous speed files.
4. Choose **Build ZIP**, then save the ZIP. Both settings share one player record, so the builder packages them together. No prebuilt speed mod is included.

Your browser reads the game files locally. The builder loads [ooz-wasm 2.0.0](https://github.com/SnosMe/ooz-wasm) from jsDelivr and needs internet access for that step. It checks the original index and player record before writing a download. If the build check fails, confirm that you selected the original files and check for an updated builder.

## Install or remove

1. Close the game and back up your save.
2. Create `TQ2\Content\Paks\~mods` if necessary. Extract each desired ZIP directly into that folder. Each set has three matching files with the extensions `.pak`, `.utoc` and `.ucas`. Keep all three together.
3. Remove older speed sets first, including MovementSpeed_150, AttackSpeed_150 and SpeedV2 variants. Install only one generated speed set. You can use all three other mods alongside it.
4. Start the game. Check vendors after a stock refresh. Other mods that replace the same data can conflict.

To uninstall a mod, close the game and remove its three files. Leave the original game archives in place. Items already acquired may remain in your save.

Unofficial community project for Titan Quest II on PC.
