---
type: reference
title: Power Generation and Oil
summary: "Coal Generator, Oil Generator, Bio Reactor, Heat Collector, batteries and the canola to oil chain."
keywords:
  - power
  - coal generator
  - oil generator
  - bio reactor
  - canola
  - oil
  - battery box
  - energizer
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - energy
  - canola
  - oil
---

# Power Generation and Oil

> [!abstract] In one line
> Coal Generator, Oil Generator, Bio Reactor, Heat Collector, batteries and the canola to oil chain.

Actually Additions calls its Forge Energy (FE) **CF** — Crystal Flux. Generators and machines use the standard Forge energy capability; the mod's own generators and sharing machines push energy into adjacent blocks automatically. This page covers every CF source, the canola → oil fuel chain, batteries and the machines that store or transfer CF.

> [!info] Sourced
> `TileEntityBase` / `ISharingEnergyProvider` handling in [`TileEntityBase.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityBase.java); each machine class named below; energy values are the `CustomEnergyStorage` constructor arguments and JSON `energy`/`total_energy` fields. CF = FE: the code reads and writes `ForgeCapabilities.ENERGY`.

## On this page

- [[#What you need to generate FE]]
- [[#Generators]]
- [[#The canola → oil chain]]
- [[#Energy storage and item charging]]
- [[#Sources]]
- [[#Related]]

## What you need to generate FE

FE (the mod calls it **CF**) comes from a **generator**, not from the ME system. An ME network can store FE in Applied Flux cells and move it with a Flux Accessor, but it does not create FE: you still need a generator to put FE into the network or into a machine. The Atomic Reconstructor has no built-in generator — it only has an FE input (300,000 FE buffer, accepts up to 5,000 FE/t on any side) and spends 1,000 FE per shot plus the conversion's energy (40–1,000 FE for ordinary crystal conversions; see [[Crystals and Lenses]]).

**Earliest in-mod setup: one Coal Generator.**

| What you need | How many | Made from |
|---|---:|---|
| Iron Casing | 2 | each: 4 iron ingots + 4 sticks + 1 Black Quartz → **8 iron ingots, 8 sticks, 2 Black Quartz** |
| Coal Generator | 1 | 6 cobblestone + 2 Iron Casings + 1 coal |
| Fuel | at least 1 | 1 coal or 1 charcoal → **32,000 FE** (1,600 ticks at 20 FE/t); 1 Tiny Coal or Tiny Charcoal → 4,000 FE |

- Put the Coal Generator **directly next to the Atomic Reconstructor** (or between them put any FE cable/pipe). Actually Additions generators auto-share energy to adjacent FE-capable blocks on all six sides; a generator with one adjacent machine sends its full 20 FE/t into it once burning, so **no cable is needed** for the first setup. The Reconstructor accepts FE on any side. (**My inference** on the one-neighbour rate from `TileEntityBase.serverTick`: it tries `buffer ÷ 6` per side each tick.)
- The Reconstructor starts empty. At 20 FE/t from the Coal Generator it reaches its first 1,000 FE shot in about **50 ticks (2.5 s)**; the first Restonia Crystal needs another 40 FE for the conversion. You can watch the FE fill in the Reconstructor's GUI.
- The Coal Generator **produces 20 FE/t** and holds **60,000 FE**; its storage can discharge a built-up buffer at up to 80 FE/t per side, but its steady output is the 20 FE/t it makes. It stops accepting fuel while full.
- Any FE generator from any other mod works just as well — the Reconstructor reads Forge Energy like every other machine. Nothing about it is CF-only.

**What to build next for more FE** (full numbers below): add **Oil Generators** fed by the canola → oil chain (40 FE/t on Canola Oil, 80 on Refined, 100 on Crystallized, 120 on Empowered — per generator), or use the **Bio Reactor**, **Leaf-Eating Generator** or **Heat Collector**. One Coal Generator is enough for the Reconstructor's early crystal conversions; Mining Lens conversions (60,000 FE each) and large operations want the higher-tier generators.

> [!warning] The ME system is not a generator
> Applied Flux's **ME FE Storage Cell** stores FE in the ME network and its **Flux Accessor** exposes it as Forge Energy, but nothing in the ME network generates FE. To store FE in the ME network, feed a Flux Accessor from a generator or FE cable: its FE capability inserts FE into ME storage (`receiveEnergy`) and external cables can pull it out (`extractEnergy`). The pack's Applied Flux config (`config/appflux-common.toml`) sets `io_limit = 0` (no accessor I/O limit), `enable = false` (the accessor does not charge the AE network's own power budget from stored FE), and `enable_FE_pull = false` (ME Import Bus cannot pull FE). Those two disabled options do not stop you using a generator + Flux Accessor to fill ME FE cells or powering a Reconstructor from them; they stop the two listed input modes.

> [!info] Sourced — generation and Reconstructor power
> Coal Generator recipe `recipes/coal_generator.json`; Iron Casing recipe `recipes/iron_casing.json`; `recipes/solid_fuel/{coal,charcoal,tiny-coal}.json`; [`TileEntityCoalGenerator.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCoalGenerator.java) (`CustomEnergyStorage(60000, 0, 80)`, 20 FE/t production); [`TileEntityAtomicReconstructor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityAtomicReconstructor.java) (capability on all sides, `ENERGY_USE = 1000`, receive = 5,000 FE/t); [`TileEntityBase.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityBase.java) `shareEnergy` / `doEnergyInteraction`. Applied Flux: `overrides/config/appflux-common.toml` in the 0.0.53.3 pack zip, `com/glodblock/github/appflux/common/caps/NetworkFEPower.class` in AppliedFlux-1.20-1.3.7-forge (the Modrinth jar closest to the pack's 1.20-1.4.1-forge), and [ForgeBase — Applied Flux](https://forgebase.johnhalls.com/projectinfinity/mods/appflux). Time arithmetic (1,000 ÷ 20 = 50 ticks) is **My inference**.

## Generators

| Generator | Crafting | Buffer | Max output | Fuel / rule |
|---|---|---|---:|---|
| **Coal Generator** (`coal_generator`) | Shaped `C I C / C A C / C I C` — 6 cobblestone, 2 Iron Casing, 1 coal | 60,000 FE | 80 FE/t | Any `solid_fuel` item: all burn at **20 FE/t** |
| **Oil Generator** (`oil_generator`) | Shaped `C I C / C A C / C I C` — 6 cobblestone, 2 Iron Casing, 1 Canola | 50,000 FE; 2,000 mB tank | 500 FE/t (pack `oilGeneratorTransfer`) | 50 mB of a liquid fuel per burn cycle |
| **Bio Reactor** (`bio_reactor`) | Shaped `E I E / E S E / E I E` — 4 Empowered Enori Crystal, 2 Iron Casing, 1 sapling (any) | 200,000 FE | 800 FE/t | Up to 8 distinct food/plant items; output rises sharply with variety |
| **Leaf-Eating Generator** (`leaf_generator`) | Shaped `C I C / E L E / C A C` — 4 Enori Crystal, 1 Iron Casing, 2 Empowered Restonia Crystal Block, 1 any leaves, 1 Advanced Coil | 35,000 FE | 450 FE/t | Breaks one leaf per ~6-tick cycle (counter reaches 5, then resets) for 300 FE |
| **Heat Collector** (`heat_collector`) | Shaped `I R I / A E A / I C I` — 4 iron bars, 2 Advanced Coil, 1 repeater, 1 Enori Crystal, 1 Iron Casing | 30,000 FE | 80 FE/t | 40 FE/t when at least 4 of its 5 non-top sides touch lava or magma |

### Coal Generator

- Accepts recipe-matched solid fuels only: **Coal**, **Charcoal**, **Tiny Coal/Tiny Charcoal** (`actuallyadditions:tiny_coals`), **Block of Coal**, **Stick**, and a **Lava Bucket** (the bucket is consumed as a solid fuel item). Each fuel has a fixed `total_energy` and `burn_time`; `total_energy ÷ burn_time = 20 FE/t` for every one.

| Fuel | Burn time | Total energy | Output |
|---|---:|---:|---:|
| Tiny Coal / Tiny Charcoal | 200 t (10 s) | 4,000 FE | 20 FE/t |
| Stick | 100 t (5 s) | 2,000 FE | 20 FE/t |
| Coal / Charcoal | 1,600 t (80 s) | 32,000 FE | 20 FE/t |
| Block of Coal | 16,000 t (800 s) | 320,000 FE | 20 FE/t |
| Lava Bucket | 20,000 t (1,000 s) | 400,000 FE | 20 FE/t |

It stops accepting fuel while its buffer is full; the comparator output tracks buffer percentage. The generator auto-shares its stored energy to all six neighbours.

> [!info] Sourced
> [`TileEntityCoalGenerator.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCoalGenerator.java) (`CustomEnergyStorage(60000, 0, 80)`, `produce = totalEnergy / burnTime`, `ISharingEnergyProvider` all sides); `data/actuallyadditions/recipes/solid_fuel/*.json` and `recipes/coal_generator.json`.

### Oil Generator

- Has a **2,000 mB** tank that accepts only valid liquid fuels, and a **50,000 FE** buffer with **500 FE/t** output (the pack sets `oilGeneratorTransfer = 500`, the minimum the config allows is 101).
- Each burn uses **50 mB** of the fluid; per-tick output is `total_energy ÷ burn_time`.

| Fuel | 50 mB gives | Burn time | Output | FE per 1,000 mB (20 burns) — My inference |
|---|---:|---:|---:|---:|
| **Canola Oil** | 4,000 FE | 100 t | 40 FE/t | 80,000 FE |
| **Refined Canola Oil** | 9,600 FE | 120 t | 80 FE/t | 192,000 FE |
| **Crystallized Oil** | 28,000 FE | 280 t | 100 FE/t | 560,000 FE |
| **Empowered Oil** | 48,000 FE | 400 t | 120 FE/t | 960,000 FE |

- To fill it: pipe/bucket fuel into the block; the tank does not auto-output (drain methods return empty). The generator auto-shares energy to adjacent blocks.
- Even Empowered Oil is only **120 FE/t** from one generator; more generators are how you scale. **Empowered Oil** is the best liquid fuel in the mod.

> [!info] Sourced
> [`TileEntityOilGenerator.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityOilGenerator.java) (`new CustomEnergyStorage(50000, 0, CommonConfig.Machines.OIL_GENERATOR_TRANSFER.get())`, `FluidTank(2 * BUCKET_VOLUME)`, `currentEnergyProduce = totalEnergy / burnTime`, `tank.getFluid().shrink(fuelUsage)`); `recipes/liquid_fuel/*.json` (`fuel.Amount: 50`, `result.burn_time`, `result.total_energy`); pack `oilGeneratorTransfer = 500`; `recipes/oil_generator.json`. Per-bucket figures are ×20 arithmetic (**My inference**).

### Bio Reactor

- **8 slots**. Each burn cycle consumes **one item from each slot holding a distinct valid type**; valid types are edible items and blocks that are `IPlantable` or `BonemealableBlock` (crops, saplings, seeds that are foods, etc.). Duplicate item types in other slots are skipped, so variety is the point.
- With `n` distinct types burned at once:
  - output = **(2n)² FE/t**;
  - burn time = **200 − floor(1.8ⁿ) ticks**.
- Buffer **200,000 FE**, max output **800 FE/t**. All 8 slots filled with 8 different types gives 256 FE/t for 90 ticks; it refuels when the burn ends and the buffer is not full.

| Distinct types (n) | Output | Burn time | Energy per cycle — My inference |
|---:|---:|---:|---:|
| 1 | 4 FE/t | 199 t | 796 FE |
| 2 | 16 FE/t | 197 t | 3,152 FE |
| 3 | 36 FE/t | 195 t | 7,020 FE |
| 4 | 64 FE/t | 190 t | 12,160 FE |
| 5 | 100 FE/t | 182 t | 18,200 FE |
| 6 | 144 FE/t | 166 t | 23,904 FE |
| 7 | 196 FE/t | 139 t | 27,244 FE |
| 8 | 256 FE/t | 90 t | 23,040 FE |

> [!info] Sourced
> [`TileEntityBioReactor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityBioReactor.java) (`CustomEnergyStorage(200000, 0, 800)`, 8 slots, `producePerTick = (int) Math.pow(amount * 2, 2)`, `maxBurnTime = 200 - (int) Math.pow(1.8, amount)`, `isValidItem` accepts edible items and plantable/bonemealable blocks, one per distinct type); `recipes/bio_reactor.json`. The energy-per-cycle column is output × burn time (**My inference**).

### Leaf-Eating Generator

- Every cycle (the counter runs to `leafGeneratorCooldown = 5`, then resets, so one leaf per ~6 ticks), when not redstone-powered and it has at least 300 FE of buffer space, it scans its configured area for a leaf block, breaks **one** leaf (sets it to air, **no drops**), and adds **300 FE**.
- Buffer **35,000 FE**, max output **450 FE/t**. At one leaf per ~6 ticks the steady production is **50 FE/t** (**My inference**), below the output cap.
- **Area discrepancy:** the config comment calls `leafGeneratorArea` the "7x7x7" harvesting area, but the 1.2.14.20 code uses that value as a radius (`pos.offset(-range … +range)`); with the pack value **7** the scan cube is **15×15×15** (**My inference** from [`TileEntityLeafGenerator.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLeafGenerator.java)). Either way it only breaks leaves and stops when it runs out or its buffer fills.

> [!info] Sourced
> `TileEntityLeafGenerator.java` (`CustomEnergyStorage(35000, 0, 450)`, `nextUseCounter >= LEAF_GENERATOR_COOLDOWN`, `energyProduced = LEAF_GENERATOR_CF_PER_LEAF`, `BlockPos.betweenClosedStream(pos.offset(-range…), pos.offset(range…))`, `LeavesBlock`/`BlockTags.LEAVES`, `level.setBlockAndUpdate(theCoord, Blocks.AIR...)`); pack `actuallyadditions-common.toml` (`leafGeneratorCooldown = 5`, `leafGeneratorCPPerLeaf = 300`, `leafGeneratorArea = 7`); recipe `leaf_generator.json`.

### Heat Collector

- Checks the **5 sides other than UP** (DOWN, NORTH, EAST, SOUTH, WEST) for **lava fluid** or a **Magma Block**. If at least **4** of those 5 are heat sources, it produces **40 FE/t**.
- Buffer **30,000 FE**, max output **80 FE/t**. Every 1,000 producing ticks it resets `disappearTime` and rolls `1/200`; on a hit it **deletes one of those adjacent heat blocks** (sets it to air). That is a rare consumption, not a steady drain: 5% chance per 1,000 producing ticks (**My inference** from the code: `nextInt(200) == 0`).
- Feed it with a lava bucket or pipe lava around it, or place magma blocks (magma is not consumed differently in code).

> [!info] Sourced
> [`TileEntityHeatCollector.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityHeatCollector.java): `ENERGY_PRODUCE = 40`, `BLOCKS_NEEDED = 4`, loop `i = 1..5` over `WorldUtil.getDirectionBySidesInOrder` (DOWN, NORTH, EAST, SOUTH, WEST), checks `FluidTags.LAVA` or `MagmaBlock`, increments `disappearTime` only while producing, `nextInt(200)==0` deletes a random one; `CustomEnergyStorage(30000, 0, 80)`; recipe `heat_collector.json`.

### No Solar Panel in this version

`TileEntityFurnaceSolar.java` is entirely commented out in the 1.2.14.20 source and there is no `solar_panel` block or recipe in the jar. The Solar Panel chapter name in the language file is a leftover like the other legacy chapter names ([[In-game Manual]]). Use the generators above.

> [!info] Sourced
> [`TileEntityFurnaceSolar.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFurnaceSolar.java) (whole class commented out); no `solar_panel` registration in `ActuallyBlocks.java`, no recipe or blockstate/model in the jar, no `solar_panel` entry in `en_us.json` `block.actuallyadditions.*`.

## The canola → oil chain

Canola is the mod's renewable fuel. The chain has four oil grades; each step raises the Oil Generator output.

### Growing and pressing

1. **Get Canola Seeds.** Breaking grass or tall grass has a `1/18` chance per seed type to drop that seed (`doSeedsDrops = true`); Canola Seeds are one of the four. Break a mature **Canola Plant** (age 7) to get 1 Canola + Canola Seeds (plus Fortune-bonus seeds). Turning a Canola item into seeds is a shapeless recipe (1 → 1).
2. **Grow Canola** on farmland like wheat (crop age 0–7). The pack also adds a Botany Pots crop entry: growth **1,200 ticks**, 50% chance of 1–2 Canola and 1% chance of 1 seed per harvest; display block `actuallyadditions:canola`. (Flax and Rice seeds have identical 1,200-tick Botany Pots entries; Flax yields string, Rice yields rice.)
3. **Press it** in a **Canola Press**: 1 Canola → **80 mB Canola Oil**; costs **1,050 FE** per item (35 FE/t for 30 ticks). Press buffer 40,000 FE, accepts 100 FE/t, output tank 2,000 mB. Crafting: shaped `C E C / C X C / C A C` — 6 cobblestone, 1 Enori Crystal, 1 Canola, 1 Advanced Coil.
4. **Refine it** in a **Fermenting Barrel**: **80 mB Canola Oil → 80 mB Refined Canola Oil** over **100 ticks**, **no power**. Input tank 2,000 mB, output tank 2,000 mB; the barrel's output is auto-shared. Crafting: shaped `L A L / L C L / L W L` — 6 any logs, 1 Enori Crystal, 1 Canola, 1 Wood Casing.
5. **Crystallize it (optional):** convert Canola Seeds → **Crystallized Canola Seeds** in the Atomic Reconstructor (2,000 FE), then **throw the seeds as an item into a source block of Refined Canola Oil**. The item is consumed and the source block becomes **Crystallized Oil**. (Any number of seeds can be processed; the item entity's block must be a fluid source block.)
6. **Empower it (optional):** make **Empowered Canola Seeds** in the Empowerer (base Crystallized Canola Seeds, four Canola Seeds, 1,000 FE per stand over 30 ticks), then throw them into a source block of **Crystallized Oil** to turn it into **Empowered Oil**.

### Oil fuel values

The Oil Generator burns 50 mB per cycle; see the Oil Generator table above for totals and FE/bucket. In short: Canola Oil 40 FE/t → Refined 80 FE/t → Crystallized 100 FE/t → Empowered 120 FE/t.

> [!info] Sourced
> `recipes/pressing/canola.json` (item canola → 80 mB canola_oil), `recipes/fermenting/refined_canola.json` (80 mB canola_oil → 80 mB refined_canola_oil, time 100), `recipes/laser/crystallized_canola_seed.json` (2,000 FE), `recipes/empowering/empowered_canola.json`, `recipes/liquid_fuel/*.json`; [`TileEntityCanolaPress.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCanolaPress.java) (`ENERGY_USE = 35`, `TIME = 30`, buffers), [`TileEntityFermentingBarrel.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFermentingBarrel.java) (two 2,000 mB tanks), `CanolaSeed.java` (throwing seeds into refined/crystallized oil sources), crop loot tables, `GrassLootModifier.java`, pack `kubejs/data/botanypots/recipes/actuallysubtration/crop/{canola,flax,rice}_seeds.json`; `recipes/canola_press.json`, `fermenting_barrel.json`.

## Energy storage and item charging

### Energizer and Enervator

Both are 2-slot (input → output) 50,000 FE machines that fill or drain an FE-charging item (batteries, tools, other mods' energy items).

| Machine | Crafting | Behaviour |
|---|---|---|
| **Energizer** (`energizer`) | Shaped `R _ R / A I A / R _ R` — 4 Restonia Crystal, 2 Advanced Coil, 1 Iron Casing | Accepts 1,000 FE/t from cables. Charges the item in slot 0 from its buffer (up to the buffer's contents per tick); when the item is full it moves to slot 1. Does **not** push energy to neighbours. |
| **Enervator** (`enervator`) | Shaped `_ R _ / A I A / _ R _` — 2 Restonia Crystal, 2 Advanced Coil, 1 Iron Casing | Drains the item in slot 0 into its buffer at up to 1,000 FE/t; when empty the item moves to slot 1. Auto-shares its buffer with all six neighbours (output 1,000 FE/t). |

### Battery Box and batteries

The **Battery Box** (`battery_box`) is a shapeless craft of **1 Energizer + 1 Enervator + 1 Basic Coil**. It holds one battery item. While a battery is in the box:
- the battery's energy capability is exposed to adjacent blocks (right-click/pipe the box as you would the battery);
- if the battery is in **discharge mode** (`IsEnabled` true), the box pushes energy to other Battery Boxes within a connected box network (up to 15 boxes) whose batteries are **not** in discharge mode;
- pulses/sneak-right-click toggle the battery's mode.

A battery item held in the player's inventory and in discharge mode also charges other FE items in the same inventory, one target at a time.

| Battery | Capacity | Transfer rate (in/out) | Crafting |
|---|---:|---:|---|
| **Single Battery** | 200,000 FE | 1,000 FE/t | Shaped `_ R _ / I C I / I I I` — 1 Restonia Crystal, 1 Advanced Coil, 5 Enori Crystal |
| **Double Battery** | 350,000 FE | 5,000 FE/t | Same shape; 1 Single Battery + Advanced Coil + 5 Enori Crystal |
| **Triple Battery** | 600,000 FE | 10,000 FE/t | Same shape; 1 Double Battery + Advanced Coil + 5 Empowered Enori Crystal |
| **Quadruple Battery** | 1,000,000 FE | 30,000 FE/t | Same shape; 1 Triple Battery + Advanced Coil + 5 Empowered Enori Crystal |
| **Quintuple Battery** | 2,000,000 FE | 100,000 FE/t | Same shape; 1 Quadruple Battery + Advanced Coil + 5 Empowered Diamatine Crystal |

All upgrade recipes are `actuallyadditions:copy_nbt` recipes, so the upgraded battery keeps its stored charge. **Sneak-right-click** a battery in hand (or activate a Battery Box with a pulse) to toggle discharge mode; the tooltip says "Charging other items in inventory" when enabled.

> [!info] Sourced
> `TileEntityEnergizer.java` (`CustomEnergyStorage(50000, 1000, 0)`, slot logic), `TileEntityEnervator.java` (`CustomEnergyStorage(50000, 0, 1000)`, `ISharingEnergyProvider`), `TileEntityBatteryBox.java` (battery slot, push-off loop, 15-box cap), `ActuallyItems.java` lines 146–150 (battery capacities/transfers), `ItemBattery.java`, `ItemEnergy.java`, `ItemUtil.isEnabled`; recipes `single_battery.json`, `double_battery.json`, `triple_battery.json`, `quadruple_battery.json`, `quintuple_battery.json`, `battery_box.json`, `energizer.json`, `enervator.json`. Recipe shapes were read from the jar's recipe JSON.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `data/actuallyadditions/recipes/{solid_fuel,liquid_fuel,pressing,fermenting,empowering,laser}` and the machine recipe JSONs named above
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `TileEntityCoalGenerator.java`, `TileEntityOilGenerator.java`, `TileEntityBioReactor.java`, `TileEntityLeafGenerator.java`, `TileEntityHeatCollector.java`, `TileEntityCanolaPress.java`, `TileEntityFermentingBarrel.java`, `TileEntityEnergizer.java`, `TileEntityEnervator.java`, `TileEntityBatteryBox.java`, `CanolaSeed.java`, `ItemBattery.java`, `ItemEnergy.java`, `ActuallyItems.java`, `ItemUtil.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml` (`oilGeneratorTransfer = 500`, `leafGeneratorCooldown = 5`, `leafGeneratorCPPerLeaf = 300`, `leafGeneratorArea = 7`), `overrides/kubejs/data/botanypots/recipes/actuallysubtration/crop/*.json`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Getting Started]] · [[Machines and Automation]] · [[Laser Relays]] · [[Crops and Food]]
- [[Experience farms]] · [[Masterful Machinery]]
- [[Home]]

Back to [[Home]].
