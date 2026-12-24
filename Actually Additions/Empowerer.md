---
type: block
subtype: multiblock
title: Empowerer
summary: "Empowerer block and four Display Stands: layout, charging, 13 mod recipes plus two pack Ender IO recipes."
keywords:
  - empowerer
  - display stand
  - empowered crystal
  - ethetic quartz
  - ender casing
  - recipe
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
block_id: actuallyadditions:empowerer
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - multiblock
  - empowerer
  - crystals
---

# Empowerer

> [!abstract] In one line
> Empowerer block and four Display Stands: layout, charging, 13 mod recipes plus two pack Ender IO recipes.

The **Empowerer** turns a crystal (or crystal block) into its empowered form. It is not a single block: the `actuallyadditions:empowerer` block holds the base item, and **four Display Stands** placed exactly **3 blocks away** from it in the four cardinal directions hold the four modifiers. Each Display Stand needs its own FE.

## On this page

- [[#Layout]]
- [[#Crafting the parts]]
- [[#Energy accounting]]
- [[#All empowering recipes]]
- [[#Uses of empowered products]]
- [[#Sources]]
- [[#Related]]

## Layout

```text
                  [Display Stand]   ← 3 blocks north, same Y
                         |
[Display Stand] — [ Empowerer ] — [Display Stand]   ← 3 blocks west / east, same Y
                         |
                  [Display Stand]   ← 3 blocks south, same Y
```

- The four stands must be `actuallyadditions:display_stand` block entities at `(x±3, y, z)` and `(x, y, z±3)` — exactly 3 blocks horizontally, same Y, one in each cardinal direction.
- The Empowerer itself holds **1 base item** (slot 0; stack limit 1). Insert the base by right-clicking the block's GUI, or by automation (the slot accepts only valid Empowerer base items).
- Each Display Stand holds **1 modifier** (stack limit 1) and has an **80,000 FE** buffer that accepts **1,000 FE/t**.
- All four stands must contain an item and must each have enough energy for the recipe's per-tick cost. If any stand is missing an item, has the wrong modifier, or cannot pay, the recipe does not run (progress resets when the matched recipe goes away).
- On completion the base item is replaced by the output, and **one item is consumed from each stand**. Each stand slot has a stack limit of 1.

The pack does not require the space between them to be clear; only the four exact block positions are checked.

> [!info] Sourced
> [`TileEntityEmpowerer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityEmpowerer.java) — `getNearbyStands()` checks `worldPosition.relative(Direction.from2DDataValue(i), 3)` for i = 0..3; `serverTick` matches the base + four stand stacks, checks each stand's `storage >= recipe.getEnergyPerStand() / recipe.getTime()`, and extracts that per tick; `getMaxStackSize` = 1. [`TileEntityDisplayStand.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityDisplayStand.java) — `CustomEnergyStorage(80000, 1000, 0)`. [`EmpowererRecipe.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/crafting/EmpowererRecipe.java) — `getEnergyPerStand()`, `getTime()`, four modifier ingredients.

## Crafting the parts

| Part | Crafting | Notes |
|---|---|---|
| **Display Stand** | Shaped `_ R _ / E E E / G G G` — 1 Advanced Coil, 3 Ethetic Green Quartz (`actuallyadditions:ethetic_green_block`), 3 Ethetic Quartz (`actuallyadditions:ethetic_white_block`) | 80,000 FE buffer, 1,000 FE/t input |
| **Empowerer** | Shaped `_ R _ / _ B _ / C D C` — 1 Restonia Crystal, 1 Double Battery, 2 Iron Casing, 1 Display Stand | No energy buffer; holds the base |
| **Ethetic Quartz** | Atomic Reconstructor default lens: 1 Quartz Block → 1 Ethetic Quartz (10 FE) | Needs a light-blue/white-looking block; see [[Crystals and Lenses]] |
| **Ethetic Green Quartz** | Atomic Reconstructor default lens: 1 Chiseled Quartz Block → 1 Ethetic Green Quartz (10 FE) | Use the chiseled quartz block, not quartz pillars |
| **Double Battery** | Shaped `_ R _ / I C I / I I I` — 1 Single Battery, 1 Advanced Coil, 5 Enori Crystal | Single Battery is the same shape with 1 Restonia Crystal in R; both copy charge when upgraded |

> [!info] Sourced
> Jar recipes `display_stand.json`, `empowerer.json`, `double_battery.json`, `single_battery.json`, `laser/ethetic_white_block.json`, `laser/ethetic_green_block.json`. The `_` means an empty slot; rows read top-to-bottom, left-to-right.

## Energy accounting

The `energy` value in an empowering recipe is **per Display Stand**, not the machine total. Each stand is charged `energy ÷ time` FE per tick (integer division) for `time` ticks:

| Recipe type | JSON `energy` | JSON `time` | Per stand per tick | Per stand total | All four stands, total |
|---|---:|---:|---:|---:|---:|
| Crystal → Empowered Crystal | 5,000 | 50 t | 100 FE/t | 5,000 FE | **20,000 FE** |
| Crystal Block → Empowered Block | 50,000 | 500 t | 100 FE/t | 50,000 FE | **200,000 FE** |
| Crystallized Canola Seeds → Empowered Canola Seeds | 1,000 | 30 t | 33 FE/t (floor of 33.33) | 990 FE | **3,960 FE** (integer division) |
| Pack Ender IO capacitor recipes | 5,000 | 50 t | 100 FE/t | 5,000 FE | **20,000 FE** |

Every stand must be able to pay its own per-tick share; feeding one stand does not feed the others. A Display Stand buffers 400 ticks of a 100 FE/t recipe (80,000 FE). The per-stand total column is `energy`; the all-four column is `4 × energy` (**My inference** from the per-stand extraction code). The 990 FE canola figure is integer arithmetic: `floor(1000/30) × 30`.

> [!info] Sourced
> `TileEntityEmpowerer.serverTick` adds `processTime` each tick, extracts `recipe.getEnergyPerStand() / recipe.getTime()` from each of the four stands, and completes at `processTime >= recipe.getTime()`. Recipe values are the `energy` and `time` fields of `recipes/empowering/*.json` and pack `add_empowering.js`. Packet totals are arithmetic ([[Editing rules]] — arithmetic is **My inference**).

## All empowering recipes

The four modifiers are a multiset: the stands can hold them in any order for distinct ingredients. Each row is written as **base → result** with the four modifier ingredients.

| Result | Base | Four modifiers | Energy / time |
|---|---|---|---:|
| **Empowered Restonia Crystal** | Restonia Crystal | red dye, nether brick, any redstone dust, brick | 5,000 / 50 |
| **Empowered Palis Crystal** | Palis Crystal | cyan dye, 3 prismarine shards | 5,000 / 50 |
| **Empowered Diamatine Crystal** | Diamatine Crystal | light-blue dye, 2 clay balls, 1 clay | 5,000 / 50 |
| **Empowered Void Crystal** | Void Crystal | black dye, any coal, flint, stone | 5,000 / 50 |
| **Empowered Enori Crystal** | Enori Crystal | gray dye, snowball, stone button, any cobblestone | 5,000 / 50 |
| **Empowered Emeradic Crystal** | Emeradic Crystal | lime dye, grass, any sapling, any slimeball | 5,000 / 50 |
| **Empowered Restonia Crystal Block** | Restonia Crystal Block | red dye, nether brick, any redstone dust, brick | 50,000 / 500 |
| **Empowered Palis Crystal Block** | Palis Crystal Block | cyan dye, 3 prismarine shards | 50,000 / 500 |
| **Empowered Diamatine Crystal Block** | Diamatine Crystal Block | light-blue dye, 2 clay balls, 1 clay | 50,000 / 500 |
| **Empowered Void Crystal Block** | Void Crystal Block | black dye, any coal, flint, stone | 50,000 / 500 |
| **Empowered Enori Crystal Block** | Enori Crystal Block | gray dye, snowball, stone button, any cobblestone | 50,000 / 500 |
| **Empowered Emeradic Crystal Block** | Emeradic Crystal Block | lime dye, grass, any sapling, any slimeball | 50,000 / 500 |
| **Empowered Canola Seeds** | Crystallized Canola Seeds | 4 Canola Seeds | 1,000 / 30 |

> [!info] Sourced
> All 13 files `data/actuallyadditions/recipes/empowering/{restonia,palis,diamatine,void,enori,emeradic,restonia_block,palis_block,diamatine_block,void_block,enori_block,emeradic_block,empowered_canola}.json` in the shipped jar. The order of the modifier list in the JSON is not a stand order: `EmpowererRecipe.matches` assigns each stand stack to the first still-unused modifier it matches.

### Pack-added Ender IO capacitors

Project Infinity adds two empowering recipes in `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_empowering.js`:

| Result | Base | Four modifiers | Energy / time |
|---|---|---|---:|
| **Double Layer Capacitor** (`enderio:double_layer_capacitor`) | any `forge:dusts/coal` | 2× Energetic Alloy Ingot, 2× Basic Capacitor | 5,000 / 50 |
| **Octadic Capacitor** (`enderio:octadic_capacitor`) | Glowstone | 2× Vibrant Alloy Ingot, 2× Double Layer Capacitor | 5,000 / 50 |

The Octadic Capacitor needs the Double Layer Capacitor as a modifier, so make the Double Layer one first. Recipe ids are `empowering_enderio:double_layer_capacitor` and `empowering_enderio:octadic_capacitor`. [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) lists both under pack-added empowering recipes.

> [!info] Sourced
> Pack zip 0.0.53.3 `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_empowering.js`.

## Uses of empowered products

- **Masterful Machinery:** Empowered Restonia Crystal (ProjectE Philo Stone quests), Empowered Diamatine Crystal Block (Water Condenser Tier 1), Ender Casing (16 for Prediction Chamber Tier 1, 47 for Loot Fabrication Plant Tier 1; each casing uses 4 Empowered Diamatine Crystals), Mechanical Empowerer controller and its recipes, and various Empowered blocks in the Masterful Machinery layouts.
- **Extended Crafting / Avaritia:** Crystal Matrix Ingot, Endest Pearl, Energy Condenser, Neutronium Solar Panel, Neutron Collector, Epic/Ultimate Crafting Table recipes, Ultimate Gem, the Empowered Super Block, and the Black Iron recipes.
- **Other mods:** Botania's Blacker Lotus, Ender IO's Pulsating Crystal, Crystalline Alloy (Ender IO alloy smelter and Mekanism alloying), and the two Ender IO capacitors above.
- Full recipe-by-recipe list: [[Project Infinity Changes]].

> [!info] Sourced
> Pack scripts under `overrides/kubejs/server_scripts/mods_recipes/` (`extendedcrafting/**`, `masterfull_machinery/**`, `botania/add.js`, `enderio/*.js`, `mekanism/alloyer.js`); quest chapter `masterful_machinery.snbt`; ForgeBase guide.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `recipes/empowering/*.json`, `recipes/display_stand.json`, `recipes/empowerer.json`, `recipes/double_battery.json`, `recipes/single_battery.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `TileEntityEmpowerer.java`, `TileEntityDisplayStand.java`, `EmpowererRecipe.java`, `PatchouliGenerator.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_empowering.js` and the integration scripts named above
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Getting Started]] · [[Crystals and Lenses]] · [[Project Infinity Changes]]
- [[Masterful Machinery]] · [[Crafting Core]]
- [[Home]]

Back to [[Home]].
