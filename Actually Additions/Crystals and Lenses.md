---
type: reference
title: Crystals and Lenses
summary: "Atomic Reconstructor: the six crystals, its numbers, every lens and every laser conversion recipe."
keywords:
  - atomic reconstructor
  - crystal
  - lens
  - restonia
  - palo
  - diamatine
  - emerald
  - conversion
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - crystals
  - atomic-reconstructor
  - lenses
---

# Crystals and Lenses

> [!abstract] In one line
> Atomic Reconstructor: the six crystals, its numbers, every lens and every laser conversion recipe.

The **Atomic Reconstructor** is the mod's crystal maker and general-purpose laser. It turns raw materials into the six crystal types, converts those crystals into blocks, cycles lenses, changes colours, splits enchanted books, and — with the Lens of the Miner — turns stone into ore. This page covers the crystals, the Reconstructor's numbers, every lens and every conversion recipe.

## On this page

- [[#The six crystals]]
- [[#The Atomic Reconstructor]]
- [[#The lenses]]
- [[#Default-lens conversion recipes]]
- [[#Lens of the Miner — weighted ore tables]]
- [[#Sources]]
- [[#Related]]

## The six crystals

Each crystal has a raw source, a block form (9 crystals), a shard form (1/9 crystal) and an empowered form ([[Empowerer]]).

| Crystal | Colour | Convert from (default lens) | Energy per gem | Empowered from (Empowerer modifiers) |
|---|---|---|---:|---|
| **Restonia Crystal** | Red | any `forge:dusts/redstone` | 40 FE | red dye, nether brick, redstone dust, brick |
| **Palis Crystal** | Blue | any `forge:gems/lapis` | 40 FE | cyan dye, 3 prismarine shards |
| **Diamatine Crystal** | Light blue | any `forge:gems/diamond` | 60 FE | light-blue dye, 2 clay balls, 1 clay block |
| **Void Crystal** | Black | any `minecraft:coals` | 60 FE | black dye, any coal, flint, stone |
| **Enori Crystal** | White | any `forge:ingots/iron` | 80 FE | gray dye, snowball, stone button, cobblestone |
| **Emeradic Crystal** | Green | any `forge:gems/emerald` | 100 FE | lime dye, grass, saplings, slimeball |

Blocks convert in one shot from their raw storage block for 10× the single-crystal energy: Restonia/Palis **400 FE**, Diamatine/Void **600 FE**, Enori **800 FE**, Emeradic **1,000 FE**.

**Shards and blocks.** 9 shards (3×3) → 1 crystal; 9 crystals → 1 crystal block; shapeless decompression gives 9 shards from a crystal or 9 crystals from a block. The **Crystal Clusters** (`restonia_crystal_cluster`, etc., light level 7) drop **2–8 shards** (or themselves with Silk Touch), but their only worldgen code is commented out and no recipe or pack script places them — treat clusters as creative-only in this pack (**My inference**).

**Using crystals.** Crystals are ingredients in coils, batteries, machine recipes and the Empowerer; blocks are required by several pack recipes (Ender Casing uses 1 Block of Black Quartz and 4 Empowered Diamatine Crystals; Extended Crafting and Avaritia recipes use empowered crystal blocks — see [[Project Infinity Changes]]). [[Blocks by colour]] lists the crystal cluster and lamp block ids.

> [!info] Sourced
> `data/actuallyadditions/recipes/laser/crystalize_*.json` (ingredient tags and `energy` values), `recipes/compress/*.json` and `recipes/decompress/*.json`; `data/actuallyadditions/loot_tables/blocks/*_crystal_cluster.json` (uniform 2–8 shard roll, Silk Touch alternative); `assets/actuallyadditions/lang/en_us.json` block names; `CrystalClusterBlock.java` light level 7; `WorldGenLushCaves.java` commented out. Empowering modifiers: `recipes/empowering/*.json`.

## The Atomic Reconstructor

| Fact | Value |
|---|---|
| Block id | `actuallyadditions:atomic_reconstructor` (6-sided directional) |
| Crafting | Shaped `I R I / R C R / I R I` — 4 iron ingot, 4 redstone dust, 1 Iron Casing |
| Energy buffer | **300,000 FE** (`machineSettings.reconstructorPower`) |
| Energy input | **5,000 FE/t** (buffer × 0.016666, rounded up) |
| Cost per firing | **1,000 FE** up front, plus the lens's or recipe's energy cost |
| Lens slot | 1; right-click with a lens to insert, right-click empty-handed to remove; no lens = default conversion lens |
| Automatic cycle | ~**5 s** (reload 100, decrement to 0); redstone pulse mode fires once per pulse |
| Default lens beam | **10 blocks**; converts the first eligible block in a **3×3 cross-section** at the hit position and converts loose items along the beam |

When the Reconstructor fires, it spends the 1,000 FE, then the lens does one job:
- **Default conversion lens:** scans the 3×3 cross-section at the first solid block for a `laser` recipe; converts the first match (block or item) and spends that recipe's energy. Loose item stacks in the beam path are converted in bulk, up to `energy ÷ recipe cost` items per shot. Converted item outputs are tagged `aa_cnv` so they are not converted again.
- **Any other lens:** runs its own effect and cost (below); the 1,000 FE shot cost still applies.

> [!info] Sourced
> [`TileEntityAtomicReconstructor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityAtomicReconstructor.java) (`ENERGY_USE = 1000`, `new CustomEnergyStorage(power, ceil(power * 0.016666F), 0)`, `currentTime = 100`), [`MethodHandler.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/misc/apiimpl/MethodHandler.java) `invokeReconstructor` and `invokeConversionLens`, [`BlockAtomicReconstructor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockAtomicReconstructor.java) lens slot, pack `actuallyadditions-common.toml` (`reconstructorPower = 300000`).

## The lenses

| Lens | Item id | Cost per shot | Beam | What it does |
|---|---|---:|---:|---|
| **Lens** (default conversion) | `actuallyadditions:lens` | 1,000 FE + recipe energy | 10 | Block/item conversion via laser recipes (table below) |
| **Lens of Color** | `actuallyadditions:lens_of_color` | 1,000 + **200 FE** per block/item | 10 | Cycles a block or item through its `color_change` recipe (wool, carpet, stained glass and panes, glazed terracotta, terracotta, dyes, all 16 lamps); beam colour is randomised from 12 colours |
| **Lens of Detonation** | `actuallyadditions:lens_of_detonation` | 1,000 + **250,000 FE** | 30 | Creates an explosion of strength **10** centred on the hit block (`ExplosionInteraction.NONE`) |
| **Lens of Certain Death** | `actuallyadditions:lens_of_certain_death` | 1,000 + **350 FE per entity** | 15 | Deals **20 damage** (10 hearts) to every living entity in the hit block; uses the mod's `atomic_reconstructor` damage type |
| **Lens of the Killer** (WIP) | `actuallyadditions:lens_of_the_killer` | 1,000 + **2,500 FE per entity** | 15 | 20 damage as a player attack (fake player), so player-attack drops/enchantment rules apply |
| **Lens of Disenchanting** | `actuallyadditions:lens_of_disenchanting` | 1,000 + **250,000 FE** | 5 | Strips one enchantment from an enchanted item entity in the hit block and puts it on a single book (plain book or enchanted book) in the same block; both stacks must have count 1 |
| **Lens of the Miner** | `actuallyadditions:lens_of_the_miner` | 1,000 + **60,000 FE** per block | 10 | Replaces the hit non-air block with a weighted-random ore from the mining-lens recipes matching that block's item |
| **Lens of Disruption** | `actuallyadditions:lens_of_disruption` | 1,000 + **100,000 FE** | 4 | Replaces an item entity stack in the hit block with a random item of the same count. **The pack removes its recipe** |

**Crafting the lenses:**
- **Lens:** shaped `GGG / GBG / GGG` — 8 glass, 1 Black Quartz.
- **Lens of Color / Detonation / Certain Death / back to Lens:** no crafting recipe — convert the previous lens in the Atomic Reconstructor for **5,000 FE** each, in the cycle `Lens → Lens of Color → Lens of Detonation → Lens of Certain Death → Lens`.
- **Lens of Disenchanting:** shapeless — 1 Lens + 1 Enchanting Table + 7 Empowered Diamatine Crystal.
- **Lens of the Miner:** shaped `D G I / C L B / Q P E` — diamond, gold ingot, iron ingot, any coal, Lens, Black Quartz, quartz, lapis lazuli, emerald.
- **Lens of the Killer:** shapeless — 1 diamond sword + 1 Lens of Certain Death + 1 enchanted book.
- **Lens of Disruption:** shaped `BBB / BLB / BBB` (8 bedrock + Lens) in the jar, but removed by Project Infinity's `remove_recipes.js`.

> [!info] Sourced — lens behaviour
> [`LensConversion.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/api/lens/LensConversion.java), [`LensColor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensColor.java) (`ENERGY_USE = 200`), [`LensDetonation.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensDetonation.java) (`250000`, distance 30, explosion 10F), [`LensDeath.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensDeath.java) (`350`, 20F, distance 15), [`LensKiller.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensKiller.java) (`2500`), [`LensDisenchanting.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensDisenchanting.java) (`250000`, distance 5), [`LensMining.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensMining.java) (uses `machineSettings.minerLensEnergy = 60000`, distance 10), `LensDisruption.java` (`100000`, distance 4). Recipes: `data/actuallyadditions/recipes/lens*.json`; pack removal: `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js`.

## Default-lens conversion recipes

All of these use `type: actuallyadditions:laser`; **cost** is charged on top of the 1,000 FE shot.

### Crystals, lenses, relays and utility

| Input | Output | Cost |
|---|---|---:|
| any `forge:dusts/redstone` / `forge:storage_blocks/redstone` | Restonia Crystal / Restonia Crystal Block | 40 / 400 |
| any `forge:gems/lapis` / `forge:storage_blocks/lapis` | Palis Crystal / Palis Crystal Block | 40 / 400 |
| any `forge:gems/diamond` / `forge:storage_blocks/diamond` | Diamatine Crystal / Diamatine Crystal Block | 60 / 600 |
| any `minecraft:coals` / `forge:storage_blocks/coal` | Void Crystal / Void Crystal Block | 60 / 600 |
| any `forge:gems/emerald` / `forge:storage_blocks/emerald` | Emeradic Crystal / Emeradic Crystal Block | 100 / 1,000 |
| any `forge:ingots/iron` / `forge:storage_blocks/iron` | Enori Crystal / Enori Crystal Block | 80 / 800 |
| Canola Seeds | Crystallized Canola Seeds | 2,000 |
| Lens / Lens of Color / Lens of Detonation / Lens of Certain Death | Lens of Color / Lens of Detonation / Lens of Certain Death / Lens | 5,000 |
| Energy Laser Relay | Fluid Laser Relay | 2,000 |
| Fluid Laser Relay | Item Laser Relay | 2,000 |
| Item Laser Relay | Energy Laser Relay | 2,000 |
| Quartz Block | Ethetic Quartz | 10 |
| Chiseled Quartz Block | Ethetic Green Quartz | 10 |
| any `forge:sand` | Soul Sand | 20,000 |
| Rotten Flesh | Leather | 20,000 |
| Quartz | Prismarine Shard | 30,000 |
| Red Mushroom | Nether Wart | 150,000 |
| Enchanted Book | **One enchanted book per enchantment** on it (input book is consumed) | 155,000 |

**Enchanted-book splitting** (added in 1.2.14.19): throw an Enchanted Book item on the ground in the beam; the Reconstructor discards it and spawns one Enchanted Book per enchantment, each carrying that single enchantment. The cost is 155,000 FE per input book; outputs are marked `aa_cnv` so they are not split again.

> [!info] Sourced
> Every row is a JSON in `data/actuallyadditions/recipes/laser/` of the shipped jar (27 files). Enchanted-book output handling: `MethodHandler.java` lines 247–260 (`ENCHANTED_BOOK` branch; one `EnchantedBookItem.addEnchantment` per entry, `extractEnergy(energy × itemsPossible)`, `aa_cnv` tag). Relay cycle: `laser_relay.json`, `laser_relay_fluids.json`, `laser_relay_item.json`.

## Lens of the Miner — weighted ore tables

The Lens of the Miner matches the **block's item** against each `actuallyadditions:mining_lens` recipe and picks one weighted-random recipe from every match. It costs **60,000 FE** per converted block (the pack's `minerLensEnergy`). Inputs are tags, so each row works on any block whose item is in that tag.

### Stone inputs (`forge:stone`)

| Output ore | Weight | Source |
|---|---:|---|
| Coal Ore | 5,000 | mod |
| Copper Ore | 5,000 | mod |
| Iron Ore | 3,000 | mod |
| Black Quartz Ore | 3,000 + 450 | mod + pack-added (`add_laser.js`, count both entries) |
| Gold Ore | 500 | mod |
| Lapis Ore | 250 | mod |
| Redstone Ore | 200 | mod |
| Diamond Ore | 50 | mod |
| Emerald Ore | 30 | mod |
| Aluminum Ore (`forge:ores/aluminum`) | 250 | mod conditional |
| Lead Ore | 2,000 | mod conditional |
| Nickel Ore | 2,000 | mod conditional |
| Silver Ore | 1,000 | mod conditional |
| Sulfur Ore | 1,000 | mod conditional (plus Thermal Sulfur Ore 300 and Cinnabar 250, pack-added) |
| Tin Ore | 2,000 | mod conditional |
| Uranium Ore | 500 | mod conditional |
| Yellorite Ore | 1,200 | mod conditional |
| Zinc Ore | 1,000 | mod conditional |
| Inert Crystal Ore | 500 | mod compat (Elementalcraft) |
| Agate / Citrine / Onyx / Rubellite / Ruby / Sapphire Ore | 25 each | mod compat (Elements of Power) |
| Fluorite Ore | 1,000 | mod compat (Mekanism) |
| Osmium Ore | 3,000 | mod compat (Mekanism) |
| Antimony Ore | 1,000 | mod compat (Modern Industrialization) |
| Lignite Coal Ore | 1,500 | mod compat (Modern Industrialization) |
| Monazite Ore | 100 | mod compat (Modern Industrialization) |
| Salt Ore | 500 | mod compat (Modern Industrialization) |
| Uraninite Ore | 200 | mod compat (Powah) |
| Xychorium Ore (blue / dark / green / light / red) | 300 each | mod compat (XyCraft) |
| Silent Gems: Carnelian 300, Topaz 250, Citrine 150, Heliodor 200, Moldavite 300, Peridot 500, Turquoise 300, Kyanite 250, Iolite 250, Alexandrite 300, Ammolite 300, Rose Quartz 300, Black Diamond 500, White Diamond 500 | — | pack-added (`add_laser.js`) |
| Thermal Sulfur Ore 300, Thermal Cinnabar Ore 250 | — | pack-added (`add_laser.js`) |

### Deepslate inputs (`minecraft:deepslate`)

| Output ore | Weight |
|---|---:|
| Deepslate Coal Ore | 2,000 |
| Deepslate Copper Ore | 3,000 |
| Deepslate Iron Ore | 3,000 |
| Deepslate Gold Ore | 500 |
| Deepslate Lapis Ore | 250 |
| Deepslate Redstone Ore | 200 |
| Deepslate Diamond Ore | 50 |
| Deepslate Emerald Ore | 30 |

### Netherrack inputs (`forge:netherrack`)

| Output ore | Weight |
|---|---:|
| Nether Quartz Ore | 3,000 |
| Nether Gold Ore | 500 |
| Ancient Debris | **1** |
| Cobalt Ore (`forge:ores/cobalt`) | 50 (mod conditional) |

All weights are the `weight` field of the jar's `recipes/mininglens/**` files or the pack's `add_laser.js` list. Multiple matching recipes mean the chance is `weight ÷ total weight of all matching entries`; those probabilities are arithmetic and not reproduced here. Inputs other than stone/deepslate/netherrack have no mining-lens recipe in the jar unless listed, so aiming at dirt or netherrack has no effect unless the block's item matches a recipe.

> [!info] Sourced
> `data/actuallyadditions/recipes/mininglens/` in the shipped jar (including `stone_ores_*`, `nether_ores_*` conditional tag entries and nested `elementalcraft/`, `elementsofpower/`, `mekanism/`, `modern_industrialization/`, `powah/`, `xycraft/` directories); pack `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_laser.js` (weights for Silent Gems, Thermal sulfur/cinnabar and black quartz); [`LensMining.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/lens/LensMining.java) weighted pick; [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) for the pack-added lens routes.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `recipes/laser/**`, `recipes/mininglens/**`, `recipes/compress/**`, `recipes/decompress/**`, `recipes/colorchange/**`, `loot_tables/blocks/**`, `worldgen/**`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `TileEntityAtomicReconstructor.java`, `MethodHandler.java`, `BlockAtomicReconstructor.java`, `api/lens/*`, `mod/items/lens/*`, `CrystalClusterBlock.java`, `WorldGenLushCaves.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_laser.js`, `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) and [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Getting Started]] · [[Empowerer]] · [[Project Infinity Changes]]
- [[Blocks by colour]] · [[Light producing blocks]]
- [[Home]]

Back to [[Home]].
