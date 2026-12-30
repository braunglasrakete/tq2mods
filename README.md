# Titan Quest II mods

Three optional gameplay mods and a browser tool for customizing movement and attack speed independently.

**Compatibility** · Works with the latest PC Early Access version tested on December 30, 2026. A player confirmed both speeds at 1.5× and increased vendor stock in game. The other speed combinations, scavenger quantities, rarity changes and loot odds have not all been verified in game. Future game updates may require new files.

[Browse releases](https://github.com/braunglasrakete/tq2mods/releases) or download individual files below.

| Download | What it changes |
| --- | --- |
| [Speed Builder](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/TQ2-Speed-Builder.html) | Choose movement and combat (attack) speed separately from 1.0× through 2.0× in 0.1 steps. Casting speed stays unchanged. |
| [Triple Merchant Stock](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/TripleMerchantStock.zip) | Triples standard vendor offer counts and scavenger box quantities. Boxes may stack. |
| [Better Merchant Rarity](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/BetterMerchantRarity.zip) | Enables Infrequent gear in 12 vendor equipment pools. Vendors already roll Rare items. Scavenger purchases retain their existing Rare and Infrequent chances. |

## Better Loot variants

**Install only one Better Loot ZIP.** Each version changes the same loot table. Remove all three files of any previous variant, including the original `TQ2-Windows-BetterLoot_150_P` set, before switching.

| Download | Increase for each of Rare, Infrequent and Epic | Multiple of base chance |
| --- | ---: | ---: |
| [BetterLoot50.zip](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/BetterLoot50.zip) | +50% | 1.5× |
| [BetterLoot100.zip](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/BetterLoot100.zip) | +100% | 2× |
| [BetterLoot200.zip](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/BetterLoot200.zip) | +200% | 3× |
| [BetterLoot500.zip](https://raw.githubusercontent.com/braunglasrakete/tq2mods/main/BetterLoot500.zip) | +500% | 6× |

BetterLoot50 retains the original bonus. Each variant keeps the total base weight constant by reducing Common and Magic proportionally. For example, a 1% base chance becomes 6% with BetterLoot500. Level, encounter and chest rules can still affect actual drops. These variants change rarity distribution, not total item count.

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
