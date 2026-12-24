---
type: guide
title: Getting Started
summary: "Build order from first Black Quartz to Empowered crystal and Ender Casing, with the first recipes."
keywords:
  - getting started
  - black quartz
  - atomic reconstructor
  - coal generator
  - crusher
  - empowerer
  - progression
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - guide
  - progression
---

# Getting Started

> [!abstract] In one line
> Build order from first Black Quartz to Empowered crystal and Ender Casing, with the first recipes.

Actually Additions has no quest chapter in Project Infinity 0.1 and its in-game manual only covers the first machine ([[In-game Manual]]). This page is the build order that gets from your first Black Quartz to an Empowered crystal and an Ender Casing.

Everything here is checked against the **Actually Subtractions 1.2.14.20+mc1.20.1** jar and the 0.0.53.3 pack scripts; recipe ids and crafting shapes are in the Sourced callouts. Nothing was measured in a running world.

## On this page

- [[#The short order]]
- [[#Step 1 — Black Quartz]]
- [[#Step 2 — Iron Casing, Reconstructor and first power]]
- [[#Step 3 — First crystals]]
- [[#Step 4 — Basic Coil and Crusher]]
- [[#Step 5 — Tiny Coal and steady fuel]]
- [[#Step 6 — Ethetic Quartz, Display Stand and Empowerer]]
- [[#Step 7 — Quest targets and what comes next]]
- [[#Sources]]
- [[#Related]]

## The short order

1. Find or make **Black Quartz**.
2. Make **Iron Casings**. Build an **Atomic Reconstructor** and a **Coal Generator** (or connect any FE source).
3. Convert **Redstone Dust → Restonia Crystal** in the Reconstructor.
4. Craft a **Basic Coil**. Build a **Crusher**.
5. Make **Tiny Coal** from coal/charcoal for steady fuel; craft the **Advanced Coil**.
6. Make **Ethetic Quartz**, **Display Stands** and the **Empowerer**.
7. Empower crystals (first target: **Empowered Restonia Crystal** for the quest book).
8. Compress crystals to blocks, craft **Ender Casings**, and move on to the pack's Extended Crafting and Masterful Machinery recipes.

## Step 1 — Black Quartz

Black Quartz is the root ingredient for casings, coils, the Reconstructor and the Empowerer.

| Route | Recipe / rule | Where it comes from |
|---|---|---|
| **Mine Black Quartz Ore** | Generates in the Overworld: **8 attempts per chunk**, vein size **6**, height **−25 to 45** (trapezoid), replacing stone and deepslate. Needs a pickaxe; drops **1 Black Quartz** with Fortune applied, or the ore itself with Silk Touch. | Mod `worldgen/configured_feature/ore_black_quartz.json` + `placed_feature/ore_black_quartz.json`, loot table `blocks/black_quartz_ore.json` |
| **Smelt / blast the ore** | Smelting: **200 ticks**, 0.7 XP; Blasting: **100 ticks**, 0.7 XP → 1 Black Quartz | `data/actuallyadditions/recipes/black_quartz_ore_{smelting,blasting}.json` |
| **Crush the ore** | Crusher: any `forge:ores/black_quartz` → **2 Black Quartz**, 100% | `recipes/crushing/black_quartz_ore.json` |
| **Smelt Botania Smokey Quartz** (pack-added) | `botania:quartz_dark` → 1 Black Quartz (`minecraft:kjs/actuallyadditions_black_quartz`) | 0.0.53.3 `kubejs/server_scripts/mods_recipes/botania/add.js`; [ForgeBase guide](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) |
| **Mining Lens on stone** (pack-added) | Stone → Black Quartz Ore with the Lens of the Miner, 60,000 FE per shot; weight 450 among all mining-lens entries | 0.0.53.3 `kubejs/server_scripts/mods_recipes/actually_subtractions/add_laser.js`; see [[Crystals and Lenses]] |
| **Mining Dimension** (pack-added) | JAMD's Mining Dimension is configured with Black Quartz Ore: vein size 6, **14 attempts per chunk**, height **−60 to 100** (trapezoid) | 0.0.53.3 `config/jamd/mining.json` (pack override) |

**Block forms.** 4 Black Quartz (2×2) → **Block of Black Quartz**. The decorative family — pillar, chiseled, smooth, bricks, slabs, stairs and walls — is in the jar's recipes; the pack adds a 2×2 crafting recipe for Black Quartz Bricks from the Block of Black Quartz (`misc.js`). Blocks of Black Quartz are used in Ender Casings and Phantom range upgrades.

> [!info] Sourced
> Worldgen JSONs and ore loot table in the jar; recipe files named above; [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) for the pack-added routes; pack zip files listed. The 8-attempts/size-6/−25..45 figures are the jar's `placed_feature`/`configured_feature`; JAMD values are from the pack's `overrides/config/jamd/mining.json`.

## Step 2 — Iron Casing, Reconstructor and first power

Almost every machine needs an **Iron Casing** (`actuallyadditions:iron_casing`).

| Item | Crafting | Notes |
|---|---|---|
| **Iron Casing** | Shaped `W S W / S Q S / W S W` — 4 any iron ingot, 4 stick, 1 Black Quartz | `actuallyadditions:iron_casing` |
| **Wood Casing** | Shaped `W S W / S R S / W S W` — 4 planks, 4 stick, 1 log | Used in Feeder and Fermenting Barrel |
| **Atomic Reconstructor** | Shaped `I R I / R C R / I R I` — 4 iron ingot, 4 redstone dust, 1 Iron Casing | 1 lens slot; needs CF to fire |
| **Coal Generator** | Shaped `C I C / C A C / C I C` — 6 cobblestone, 2 Iron Casing, 1 coal | 20 FE/t from coal/charcoal; buffer 60,000 FE; see [[Power Generation and Oil]] |

The Reconstructor has **no hand crank**. A Coal Generator burning coal or charcoal produces 20 FE/t for 1,600 ticks (32,000 FE), and the Reconstructor stores up to 300,000 FE and accepts 5,000 FE/t. Any other FE source in the pack works just as well.

**Everything you need for first power:** 8 iron ingots + 8 sticks + 2 Black Quartz (two Iron Casings), 6 cobblestone and 1 coal (the Coal Generator), plus coal or charcoal to burn. Place the Coal Generator directly beside the Reconstructor — it auto-shares FE into adjacent blocks on all sides, so no cable is needed. At 20 FE/t the Reconstructor reaches its first 1,000 FE shot in about 2.5 seconds; the Restonia conversion adds 40 FE. Full breakdown on [[Power Generation and Oil]].

### Power needs of the Reconstructor

- Capacity **300,000 FE** (`machineSettings.reconstructorPower`); input **5,000 FE/t** (capacity × 0.016666, rounded up).
- Every firing consumes **1,000 FE** up front, then the conversion's own energy cost (see [[Crystals and Lenses]]).
- With no lens installed it uses the **default conversion lens** (distance 10 blocks). Right-click with a lens to insert it; right-click empty-handed to take it back.
- It fires on a roughly **100-tick (~5 s) cycle** when not redstone-controlled; redstone pulse mode fires on each pulse.

> [!info] Sourced
> Pack `overrides/config/actuallyadditions-common.toml` (`reconstructorPower = 300000`); [`TileEntityAtomicReconstructor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityAtomicReconstructor.java) (`ENERGY_USE = 1000`, `receive = ceil(power * 0.016666F)`, timer 100); [`MethodHandler.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/misc/apiimpl/MethodHandler.java) `invokeReconstructor`; recipes `atomic_reconstructor.json`, `coal_generator.json`, `iron_casing.json`.

## Step 3 — First crystals

Put **Restonia Crystal** as the first target; it is used by the Basic Coil, the Crusher and many other recipes.

| Crystal | Convert from | Reconstructor energy beyond the 1,000 FE shot |
|---|---|---:|
| **Restonia Crystal** (red) | any `forge:dusts/redstone` | 40 FE |
| **Palis Crystal** (blue) | any `forge:gems/lapis` | 40 FE |
| **Diamatine Crystal** (light blue) | any `forge:gems/diamond` | 60 FE |
| **Void Crystal** (black) | any `minecraft:coals` | 60 FE |
| **Enori Crystal** (white) | any `forge:ingots/iron` | 80 FE |
| **Emeradic Crystal** (green) | any `forge:gems/emerald` | 100 FE |

Aim the Reconstructor at the block you want to convert. The default lens converts the first eligible block in a 3×3 cross-section at the end of the beam, and also converts loose items lying along the beam (up to the energy available). Crystal blocks convert in the same way for 10× the energy (400–1,000 FE); the full recipe list is on [[Crystals and Lenses]].

> [!info] Sourced
> `data/actuallyadditions/recipes/laser/crystalize_*.json` in the jar (energies are the `energy` field of each recipe); `MethodHandler.invokeConversionLens` for the 3×3 slice and item conversion; `TileEntityAtomicReconstructor.ENERGY_USE = 1000` for the per-shot cost.

## Step 4 — Basic Coil and Crusher

| Item | Crafting | Use |
|---|---|---|
| **Basic Coil** | Shaped `_ R _ / R I R / _ R _` — 4 Restonia Crystal, 1 Black Quartz | Every basic machine |
| **Advanced Coil** | Shaped `G G G / G C G / G G G` — 1 Basic Coil, 8 any gold nugget | Canola Press, Energizer, Enervator, Display Stand, machines |
| **Crusher** | Shaped `R F C / B I B / C F R` — 2 Restonia Crystal, 2 flint, 2 cobblestone, 2 Basic Coil, 1 Iron Casing | 1 input lane; 40 FE/t for 100 ticks = 4,000 FE per item |
| **Double Crusher** | Shaped `S A S / C I C / S A S` — 4 cobblestone, 2 Advanced Coil, 2 Crushers, 1 Iron Casing | 2 input lanes running in parallel; 150 ticks per lane = 6,000 FE per item per lane |

The pack changed the **Advanced Coil** recipe's ingredient tag (it accepts any `forge:nuggets/gold`); the shape is the same. Put coal or charcoal in the Crusher to get **Tiny Coal** / **Tiny Charcoal** fuel, crush Black Quartz Ore for 2 Black Quartz, and crush vanilla ores for 2 raw materials (iron/copper have a bonus chance of gold). The complete crushing table is on [[Machines and Automation]].

> [!info] Sourced
> Recipes `basic_coil.json`, `advanced_coil.json`, `crusher.json`, `crusher_double.json`; [`TileEntityCrusher.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCrusher.java) (`ENERGY_USE = 40`, `getMaxCrushTime` 100 single / 150 double); [ForgeBase — recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions).

## Step 5 — Tiny Coal and steady fuel

With `other.tinyCoal = true` (the pack value):

- **1 coal (any `minecraft:coal` item) → 8 Tiny Coal** (shapeless) — each Tiny Coal burns **200 ticks** for **4,000 FE** in the Coal Generator.
- **1 charcoal → 8 Tiny Charcoal** (shapeless) — same burn.
- 8 Tiny Coal in the ring pattern (`CCC / C_C / CCC`) → 1 Coal; 8 Tiny Charcoal → 1 Charcoal.
- 1 Tiny Coal or Tiny Charcoal + 1 stick → **2 Tiny Torches** (light 12; see [[Light producing blocks]]).

The pack reworked the Tiny Coal and Tiny Charcoal recipes (it accepts the tag/any coal item), while keeping 8-per-coal. [ForgeBase — recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions) lists both as pack-changed.

> [!info] Sourced
> `recipes/coal_to_tiny.json`, `charcoal_to_tiny.json`, `tiny_to_coal.json`, `tiny_to_charcoal.json`, `tiny_torch.json`; `recipes/solid_fuel/tiny-coal.json` (`burn_time 200`, `total_energy 4000`); pack `actuallyadditions-common.toml` `tinyCoal = true`.

## Step 6 — Ethetic Quartz, Display Stand and Empowerer

The Empowerer needs four **Display Stands** placed three blocks away from it in the four cardinal directions.

| Item | Crafting | Notes |
|---|---|---|
| **Ethetic Quartz** (`ethetic_white_block`) | Default lens: 1 Quartz Block → 1 Ethetic Quartz, 10 FE | Used in Display Stands |
| **Ethetic Green Quartz** (`ethetic_green_block`) | Default lens: 1 Chiseled Quartz Block → 1 Ethetic Green Quartz, 10 FE | Used in Display Stands |
| **Display Stand** | Shaped `_ R _ / E E E / G G G` — 1 Advanced Coil, 3 Ethetic Green Quartz, 3 Ethetic Quartz | 80,000 FE buffer; accepts 1,000 FE/t; holds 1 item |
| **Empowerer** | Shaped `_ R _ / _ B _ / C D C` — 1 Restonia Crystal, 1 Double Battery, 2 Iron Casing, 1 Display Stand | Holds the base item; no energy of its own |

**Double Battery:** shaped `_ R _ / I C I / I I I` — 1 Single Battery, 1 Advanced Coil, 5 Enori Crystal. **Single Battery:** shaped `_ R _ / I C I / I I I` — 1 Restonia Crystal, 1 Advanced Coil, 5 Enori Crystal. Upgrade recipes copy the old battery's charge.

Build the Empowerer with one Display Stand **3 blocks north, south, east and west**, at the **same Y**, and give every stand energy (each stand draws its own power; see [[Empowerer]]). Put the base crystal in the Empowerer and one modifier on each stand. The first crystal the quest book wants is **Empowered Restonia Crystal**:

| Empowerer recipe | Base | Four stand modifiers | Energy per stand / time | Result |
|---|---|---|---:|---|
| Empowered Restonia Crystal | Restonia Crystal | 1 brick, 1 nether brick, 1 any red dye, 1 any redstone dust | 5,000 / 50 ticks | Empowered Restonia Crystal |

The 5,000 FE is charged **per stand** (100 FE/t each, 20,000 FE total for the craft). The full recipe list is on [[Empowerer]].

> [!info] Sourced
> Recipes `ethetic_white_block.json`/`ethetic_green_block.json` (laser recipes), `display_stand.json`, `empowerer.json`, `single_battery.json`, `double_battery.json`; `TileEntityEmpowerer.java` (`worldPosition.relative(facing, 3)` for the four stands, `recipe.getEnergyPerStand() / recipe.getTime()` per stand); `TileEntityDisplayStand.java` (`CustomEnergyStorage(80000, 1000, 0)`); `recipes/empowering/restonia.json`.

## Step 7 — Quest targets and what comes next

Project Infinity uses the mod's items in three places in the quest book (details in [[Project Infinity Changes]]):

| Quest | What it asks for |
|---|---|
| **Water Condenser Tier 1** (Masterful Machinery) | 1 **Empowered Diamatine Crystal Block** |
| **Prediction Chamber Tier 1** (Masterful Machinery) | **16 Ender Casings** |
| **Loot Fabrication Plant Tier 1** (Masterful Machinery) | **47 Ender Casings** |
| Three **ProjectE Philo Stone** quests | **Empowered Restonia Crystal** (1, 1 and 2) |

**Ender Casing** is shaped `W S W / S R S / W S W` — 4 any ender pearl, 4 Empowered Diamatine Crystal, 1 Block of Black Quartz. **Empowered Diamatine Crystal Block** needs a Diamatine Crystal Block on the Empowerer plus light-blue dye, 2 clay balls and 1 clay block (50,000 FE per stand over 500 ticks). So the practical next goals are:

1. Automate Black Quartz and diamond → Diamatine Crystal, and power a steady Empowerer.
2. Make the Ender Casings for the Masterful Machinery quests (63 total across the two quests) before starting those multiblocks.
3. Move into [[Power Generation and Oil]] for canola oil and the bigger generators once the first machines are running.
4. Check [[Project Infinity Changes]] before following any wiki recipe for the Advanced Coil, Tiny Coal, Ring of Magnetizing, Coal Generator or mining-lens ores — the pack rewrote those.

> [!info] Sourced
> Quest tasks: 0.0.53.3 `overrides/config/ftbquests/quests/chapters/masterful_machinery.snbt` (`actuallyadditions:ender_casing` counts 16 and 47, `actuallyadditions:empowered_diamatine_crystal_block` one task) and `projecte.snbt` (`actuallyadditions:empowered_restonia_crystal` tasks, one with `count: 2L`); [ForgeBase quest pages](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions). Recipes `ender_casing.json`, `empowering/diamatine_block.json`.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — all recipe JSONs named above and the worldgen/loot files
> - [MelnCat/ActuallyAdditions `port/1.20.1` at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `TileEntityAtomicReconstructor.java`, `TileEntityCrusher.java`, `TileEntityEmpowerer.java`, `TileEntityDisplayStand.java`, `MethodHandler.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/config/jamd/mining.json`, `overrides/kubejs/server_scripts/mods_recipes/{botania/add.js,actually_subtractions/add_laser.js}`, `overrides/kubejs/server_scripts/misc.js`, quest chapters `masterful_machinery.snbt`, `projecte.snbt`
> - [ForgeBase — Actually Subtractions guide](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) and [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[In-game Manual]] · [[Crystals and Lenses]] · [[Empowerer]] · [[Power Generation and Oil]] · [[Machines and Automation]]
- [[Project Infinity Changes]] · [[Masterful Machinery]] · [[Crafting Core]]
- [[Home]]

Back to [[Home]].
