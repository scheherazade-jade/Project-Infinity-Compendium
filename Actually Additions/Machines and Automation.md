---
type: reference
title: Machines and Automation
summary: "Crusher, Powered Furnace, Lava Factory, Vertical Digger, Farmer, Breaker and the other Actually Additions machines."
keywords:
  - crusher
  - powered furnace
  - lava factory
  - farmer
  - breaker
  - placer
  - ranged collector
  - xp solidifier
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - machines
  - automation
---

# Machines and Automation

> [!abstract] In one line
> Crusher, Powered Furnace, Lava Factory, Vertical Digger, Farmer, Breaker and the other Actually Additions machines.

This page covers the machines that turn resources into other resources or move blocks and items. Power generation and the canola chain are on [[Power Generation and Oil]]; laser logistics on [[Laser Relays]]; remote block/inventory access on [[Phantomfaces]]; the Coffee Maker's effects are on [[Crops and Food]].

All CF numbers are `CustomEnergyStorage(capacity, maxReceive, maxExtract)` arguments and per-tick costs in the 1.2.14.20 source. Nothing was measured in a running world.

## On this page

- [[#Processing machines]]
- [[#Farming and resource collection]]
- [[#Crafting-recipe quick reference]]
- [[#Sources]]
- [[#Related]]

## Processing machines

### Crusher and Double Crusher

| Fact | Crusher (`crusher`) | Double Crusher (`crusher_double`) |
|---|---|---|
| Crafting | Shaped `R F C / B I B / C F R` — 2 Restonia Crystal, 2 flint, 2 cobblestone, 2 Basic Coil, 1 Iron Casing | Shaped `S A S / C I C / S A S` — 4 cobblestone, 2 Advanced Coil, 2 Crushers, 1 Iron Casing |
| Buffer / input | 60,000 FE / 100 FE/t | 60,000 FE / 100 FE/t |
| Input lanes | 1 | 2, run in parallel from the same buffer |
| Energy per tick | 40 FE/t while Crushing | 40 FE/t per active lane |
| Time per item | 100 ticks (5 s) | 150 ticks (7.5 s) per lane |
| Energy per item — My inference | 4,000 FE | 6,000 FE per lane |
| Outputs | 2 output slots per lane (primary + chance secondary) | 4 output slots (2 per lane) |
| Slots | 3 (1 in, 2 out) | 6 (2 in, 4 out) |
| Extra | — | **S** button toggles auto-split of input stacks across both lanes |

A lane only runs when its input has a crushing recipe and its output slots can accept the result; it stops and resets its timer if not. Both lanes can draw 40 FE/t at once, so the Double Crusher's 100 FE/t input cap is enough for both.

**Crushing recipes in the jar** (always the first output is 100%; a second output has the listed chance):

| Input | Output(s) |
|---|---|
| Black Quartz Ore (`forge:ores/black_quartz`) | 2 Black Quartz |
| Coal Ore / Block of Coal | 3 Coal / 9 Coal |
| Iron Ore | 2 Raw Iron + 20% 1 Raw Gold |
| Copper Ore | 2 Raw Copper + 5% 1 Raw Gold |
| Gold Ore | 2 Raw Gold |
| Diamond Ore | 2 Diamond |
| Emerald Ore | 2 Emerald |
| Lapis Ore | 12 Lapis Lazuli |
| Redstone Ore | 10 Redstone |
| Nether Quartz Ore | 3 Nether Quartz |
| Gravel | 1 Flint + 50% 1 Flint |
| Cobblestone (`forge:cobblestone`) | 1 Sand |
| Glowstone | 4 Glowstone Dust |
| Blaze Rod | 3 Blaze Powder |
| Bone | 6 Bone Meal |
| Prismarine Shard | 1 Prismarine Crystals |
| Rice | 2 Sugar |
| Sugar Cane | 3 Sugar |
| 14 single flowers: allium → magenta, azure_bluet → light gray, blue_orchid → light blue, cornflower → blue, dandelion → yellow, lily_of_the_valley → white, orange_tulip → orange, oxeye_daisy → light gray, pink_petals → pink, pink_tulip → pink, poppy → red, red_tulip → red, white_tulip → light gray, wither_rose → black | 3 dye of that colour |
| 5 tall flowers: lilac → magenta, peony → pink, pitcher_plant → cyan, rose_bush → red, sunflower → yellow | 4 dye of that colour |
| Diamond Horse Armor / Golden Horse Armor / Iron Horse Armor | 6 Diamond / 6 Raw Gold / 6 Raw Iron |

**Pack-added crushing recipes** (`overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_crushing.js`, ids `aa_<output>`):

| Input | Output |
|---|---|
| `kubejs:arcmetal_ore`, `kubejs:solarmetal_ore`, `kubejs:plasteel_ore`, `kubejs:voidmetal_ore` | 2 of the matching `kubejs:raw_*` |
| `kubejs:azure_silver_ingot`, `kubejs:blaze_gold_ingot`, `kubejs:azure_electrum_ingot` | 1 of the matching `kubejs:*_dust` |

> [!info] Sourced
> [`TileEntityCrusher.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCrusher.java) (`ENERGY_USE = 40`, `CustomEnergyStorage(60000, 100, 0)`, `getMaxCrushTime()` 100 / 150, `isAutoSplit`, `finishCrushing`), [`TileEntityCrusherDouble.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCrusherDouble.java); jar `data/actuallyadditions/recipes/crushing/*.json` and `recipes/crusher.json`, `crusher_double.json`; pack `add_crushing.js`. Energy per item is 40 × ticks (**My inference**).

### Powered Furnace

| Fact | Value |
|---|---|
| Block / crafting | `powered_furnace`; shaped `E X C / F I F / C X E` — 2 Enori Crystal, 2 cobblestone, 2 Basic Coil, 2 furnace, 1 Iron Casing |
| Buffer / input | 30,000 FE / 150 FE/t |
| Lanes | 2 parallel smelting lanes (like the Double Crusher) |
| Cost / time | **25 FE/t** for **80 ticks** per item = **2,000 FE per smelt** (vanilla furnace is 200 ticks — **2.5× faster**) |
| Slots | 4 (2 inputs, 2 outputs); **S** button toggles auto-split |
| Recipes | Any vanilla smelting recipe, including the pack's smelting recipes; no solid fuel |

> [!info] Sourced
> [`TileEntityPoweredFurnace.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPoweredFurnace.java) (`ENERGY_USE = 25`, `SMELT_TIME = 80`, `CustomEnergyStorage(30000, 150, 0)`, `autoSplit`, `getRecipeForInput` uses `RecipeType.SMELTING`); `recipes/powered_furnace.json`.

### Lava Factory

The **Lava Factory** is the mod's lava cobblestone-generator equivalent: it turns CF into source lava above its controller.

**Structure (5 blocks total):**
- Put the **Lava Factory Controller** (`lava_factory_controller`) at the centre.
- Put the **Lava Factory Casing** (`lava_factory_casing`) in the four positions **one block up and one block out** in each cardinal direction: `(x+1, y+1, z)`, `(x−1, y+1, z)`, `(x, y+1, z+1)`, `(x, y+1, z−1)`.
- Leave the block directly **above the controller** (`(x, y+1, z)`) as **air**. That is where the lava appears.
- Run: if the four casings are present and the space above the controller is air, it counts **200 ticks** while the buffer holds **150,000 FE**, then places one **Lava** source block there and consumes **150,000 FE**. If the space above already contains lava, it reports "working" but cannot place more until the lava is removed.
- Buffer **300,000 FE**, input **2,000 FE/t**. No fluid output capability; extract the lava with buckets or a pump.

**Crafting:**
- **Lava Factory Controller:** shaped `A C A / E A E / B B B` — 3 Advanced Coil, 1 Iron Casing, 2 Empowered Enori Crystal Block, 3 lava buckets.
- **Lava Factory Casing ×4:** shaped `E C E` — 2 Enori Crystal Block + 1 Iron Casing, gives **4 casings**.

> [!info] Sourced
> [`TileEntityLavaFactoryController.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLavaFactoryController.java) (`ENERGY_USE = 150000`, `CustomEnergyStorage(300000, 2000, 0)`, `isMultiblock()` checks the four `(±1,+1,0)/(0,+1,±1)` casing positions and the block above; `currentWorkTime >= 200` places `Blocks.LAVA`; states `NOT_MULTI`, `HAS_LAVA`, `HAS_AIR`); `recipes/lava_factory_casing.json`, `lava_factory_controller.json`. The HUD message "This Lava Factory is complete and can produce Lava!" comes from `BlockLavaFactoryController.displayHud`.

## Farming and resource collection

### Farmer

| Fact | Value |
|---|---|
| Block / crafting | `farmer`; shaped `I S I / S C S / I S I` — 4 Enori Crystal Block, 4 any seed, 1 Iron Casing |
| Buffer / input | 100,000 FE / 1,000 FE/t |
| Work area | **9×9** (`machineSettings.farmerArea = 9`; odd, even values are rounded up). Centre is **5 blocks in front** of the Farmer along its facing (radius 4 + 1). |
| Speed | One block position every ~6 ticks (5-tick wait + reload tick) while it has energy |
| Slots | 12: **6 seed slots (0–5)** and **6 output slots (6–11)** |
| Energy per action | Harvest/plant behaviours charge the Farmer: default harvest **250 FE**; default planting costs **350 FE** to plant plus **350 FE** more if it had to till the block first (so up to 700 FE per plant, and it requires at least 700 FE to start the plant check); cactus/reeds/nether wart/melon behaviours use their own 250–350 FE charges |
| Supported crops | Mature `CropBlock` / `AGE_7` plants (default behaviour), cactus, sugar cane/reeds, nether wart, melons/pumpkins; it tills dirt/grass with a fake hoe before planting |

The Farmer plants one of the seeds in its six seed slots into an empty spot and harvests mature plants into its output slots. It runs when not redstone-powered and has stored energy. The block faces the direction it was placed; put it **facing the field** so the 9×9 centre lands where you want it.

> [!info] Sourced
> [`TileEntityFarmer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFarmer.java) (`CustomEnergyStorage(100000, 1000, 0)`, 12 slots, `waitTime = 5`, `area`/`radius = area / 2`, `center = pos.relative(facing, radius + 1)`, slots `< 6` accept seeds, outputs `>= 6`), `misc/apiimpl/farmer/{DefaultFarmerBehavior,CactusFarmerBehavior,ReedFarmerBehavior,NetherWartFarmerBehavior,MelonPumpkinFarmerBehavior}.java` (`use = 250` harvest, `use = 350` plant, `use * 2` check), `ContainerFarmer.java`; pack `farmerArea = 9`; recipe `farmer.json`.

### Auto-Breaker and Auto-Placer

| Machine | Crafting | Behaviour |
|---|---|---|
| **Auto-Breaker** (`breaker`) | Shaped `C C C / C X V / C C C` — 7 cobblestone, 1 Basic Coil, 1 Void Crystal | Every ~16 ticks (15-tick timer, plus the tick it fires), breaks the block **directly in front** (its facing side) and puts the drops in its **9 slots**. Slot 0 is a tool slot: if the tool is not correct for a block that needs the right tool, it calculates drops as if using a netherite pickaxe (the block still needs to be breakable and the drops must fit). No energy. |
| **Auto-Placer** (`placer`) | Shaped `C C C / C X P / C C C` — 7 cobblestone, 1 Basic Coil, 1 Palis Crystal | Every ~16 ticks, takes the first filled slot among its 9 slots and uses it on the block in front (same facing); places blocks, uses redstone or other use-on items. No energy. |

Both have a redstone toggle and pulse mode: with redstone power they stop cycling; switch to pulse mode with the configured Redstone Torch to trigger one action per pulse. Crafting ranges: the input slots are **not** automation-accessible for the Breaker (items are loaded by the player); the Placer accepts automation input.

> [!info] Sourced
> [`TileEntityBreaker.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityBreaker.java) (`currentTime = 15`, `doWork`, tool fallback to `Items.NETHERITE_PICKAXE` when the block requires a correct tool, `StackUtil.addAll`, redstone toggle), [`TileEntityPlacer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPlacer.java); recipes `breaker.json`, `placer.json`. ~16 ticks is the 15-tick timer plus the reload tick (**My inference**).

### Long-Range Breaker

| Fact | Value |
|---|---|
| Block / crafting | `long_range_breaker`; shaped `A A A / _ V _` — 3 Auto-Breakers + 1 Void Crystal |
| Buffer / input | 10,000 FE / 20 FE/t |
| Energy | **5 FE per block broken**; requires at least **40 FE** (5 × 8 range) to start a sweep |
| Range | **8 blocks** in a straight line in front of it (facing) |
| Cycle | ~16 ticks (15-tick timer); redstone toggle/pulse |
| Inventory | **9 slots**; automation cannot insert/remove |

On each work tick it walks the 8 blocks in front, breaks the first breakable blocks whose drops fit, and charges 5 FE per block. It uses `Block.getDrops` with fake-harvest event chance (so Fortune-like event hooks from other mods can apply); it does not use a tool from its inventory.

> [!info] Sourced
> [`TileEntityLongRangeBreaker.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLongRangeBreaker.java) (`RANGE = 8`, `ENERGY_USE = 5`, `CustomEnergyStorage(10000, 20, 0)`, `if (storage >= ENERGY_USE * RANGE)`, loop `0..RANGE-1`, extracts 5 per broken block, `fireFakeHarvestEventsForDropChance`, 9 slots); recipe `long_range_breaker.json`.

### Ranged Collector

- **No energy.** **6 slots** and a **12-entry filter** (`FilterSettings`); picks up item entities in a **6-block cube** around it (AABB ±6 on all axes) into its inventory.
- Redstone toggle / pulse: in normal mode it runs periodically; with a pulse it collects once per pulse.
- Crafting: shaped `_ V _ / E H E / _ C _` — 1 Void Crystal, 2 Ender Pearl, 1 Hopper, 1 Iron Casing.

> [!info] Sourced
> [`TileEntityRangedCollector.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityRangedCollector.java) (`RANGE = 6`, `FilterSettings(12, ...)`, 6 slots, `activateOnPulse` adds all matching `ItemEntity` stacks with `!hasPickUpDelay` via `StackUtil.canAddAll`); recipe `ranged_collector.json`.

### Automatic Precision Dropper

- **No energy.** **9 slots**; every ~6 ticks (5-tick timer + reload) it drops **one item** from the first filled slot out of its facing side, as an item entity. Redstone toggle / pulse.
- Crafting: shaped `C P C / C D A / C P C` — 5 cobblestone, 2 Palis Crystal, 1 Dropper, 1 Advanced Coil.

> [!info] Sourced
> [`TileEntityDropper.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityDropper.java) (`currentTime = 5`, 9 slots, `WorldUtil.dropItemAtSide` from facing side, shrinks one item); recipe `dropper.json`. ~6 ticks is inference from timer + reload.

### Vertical Digger

| Fact | Value |
|---|---|
| Block / crafting | `vertical_digger`; shaped `I R I / R C R / I D I` — 4 Iron Casing, 3 Block of Redstone, 1 Empowered Void Crystal, 1 any drill (`#actuallyadditions:drills`) |
| Buffer / input | 200,000 FE / 2,000 FE/t |
| Energy per block | **650 FE** normal; **1,950 FE** in **Ores Only** mode (`×3`) |
| Area | Square **5×5** centred on the digger by default (radius 2); each **Range Booster directly above** doubles the radius: 2 → 4 → 8 → 16 (33×33 max with 3 boosters). It scans from one block below the digger down to the dimension's min Y. |
| Speed | Checks one position every **5 ticks** |
| Tool tier | Requires **netherite pickaxe tier** drops (`TierSortingRegistry.isCorrectTierForDrops(Tiers.NETHERITE, state)`), and only blocks in `#actuallyadditions:mineable/drill` or the `itemsSettings.Drill Extra Whitelist` |
| Ores Only button | When on, accepts blocks in `forge:ores` items tag or `#forge:ores` block tag (plus the `"Vertical Digger Extra Whitelist"`), and charges 3× energy |
| Blacklist | `"Vertical Digger Blacklist"` is checked in **both** modes; both lists are empty in this pack |
| Inventory | 9 slots; automation cannot insert/remove |

It is a fire-and-forget chunk of mining: feed it 2,000 FE/t, put range boosters on top if you need a wider shaft, and switch Ores Only to avoid chewing stone. Craft it with any drill from the mod's `#actuallyadditions:drills` tag (any colour or crystal drill).

> [!info] Sourced
> [`TileEntityVerticalDigger.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityVerticalDigger.java) (`ENERGY_USE_PER_BLOCK = 650`, `DEFAULT_RANGE = 2`, `CustomEnergyStorage(200000, 2000, 0)`, `ticksElapsed % 5`, `upgradeRange(DEFAULT_RANGE, ...)`, `onlyMineOres ? 3 : 1`, netherite tier check, `Tags.Items.ORES` / `Tags.Blocks.ORES`, blacklist/whitelist config, 9 slots); `TileEntityPhantomface.upgradeRange`; pack `actuallyadditions-common.toml`; recipe `vertical_digger.json`.

### Feeder

- **No energy. 1 slot. Timer 100 ticks.** When at least **2** and fewer than **30** animals are within a 5-block radius (AABB inflated 5, i.e. 11×11×11), and one of them can be fed the item, it consumes 1 item and sets that animal in love (breeding ready). Horses must be tamed and accept golden apples/carrots; other animals accept their normal breeding food. It does not feed if fewer than 2 or 30+ animals are in range.
- Crafting: shaped `P G P / B C B / P G P` — 4 planks, 2 golden carrot, 2 Basic Coil, 1 Wood Casing.

> [!info] Sourced
> [`TileEntityFeeder.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFeeder.java) (`THRESHOLD = 30`, `TIME = 100`, range 5, `currentAnimalAmount >= 2 && < 30`, `canBeFed`, `feedAnimal` sets in love); recipe `feeder.json`.

### Fluid Collector and Fluid Placer

- **No energy.** Each has an **8,000 mB** tank (8 buckets) and runs every ~16 ticks (timer 15) when not redstone-powered, or once per pulse.
- **Fluid Collector** (`fluid_collector`): takes **1,000 mB of a source fluid block** directly in front of it into its tank (leaves the block as air); auto-shares its tank with all six neighbours; has a comparator output.
- **Fluid Placer** (`fluid_placer`): places **1,000 mB** of its stored fluid into the first replaceable position in front (source or not; skips source blocks); in an ultra-warm dimension water is voided with smoke instead of placed.
- Crafting: Collector = shaped `B F B` (2 buckets + 1 Auto-Breaker); Placer = shaped `B P B` (2 buckets + 1 Auto-Placer).

> [!info] Sourced
> [`TileEntityFluidCollector.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFluidCollector.java) (`AATank(8 * BUCKET_VOLUME)`, `currentTime = 15`, 1,000 mB per action, `isRedstoneToggle`/`activateOnPulse`, sharing only for collector), [`TileEntityFluidPlacer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFluidPlacer.java); recipes `fluid_collector.json`, `fluid_placer.json`.

### Greenhouse Glass

- A glass block that **random-ticks crops below it**: if the glass can see the sky and it is daytime, it scans down to the first solid or bonemealable block; if that block is bonemealable, it calls `performBonemeal` up to **3 times** per random tick.
- Crafting: shaped `G S G / S E S / G S G` — 4 any glass, 4 any sapling, 1 Empowered Palis Crystal → **2 Greenhouse Glass**.
- Pack use: the Creative Botany Pot and Creative Hopper Botany Pot recipes need Greenhouse Glass (see [[Project Infinity Changes]]).

> [!info] Sourced
> [`BlockGreenhouseGlass.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockGreenhouseGlass.java) (`randomTicks()`, `canSeeSkyFromBelowWater(pos) && isDay()`, `firstBlock` loop, three `performBonemeal` calls); recipe `greenhouse_glass.json`; pack scripts `creative_botany_bot.js`, `creative_hopper_botany_bot*.js`.

### Firework Box

- **Buffer 20,000 FE; input 200 FE/t.** Every **100 ticks** (~5 s), when not redstone-powered and not in pulse mode, it fires a random Firework Rocket upward from its top (random colours, flight duration, shape weights) and consumes **500 FE** per shot. Redstone power holds it off; pulse mode fires on a pulse (`activateOnPulse`). It has parameter controls in its GUI.
- Crafting: shaped `G F G / S A S / C C C` — 2 gunpowder, 1 firework rocket, 2 sticks, 1 Iron Casing, 3 Enori Crystal.
- The **Firework Box Cart** (`minecart_firework_box`) is a registered WIP item with no recipe.

> [!info] Sourced
> [`TileEntityFireworkBox.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityFireworkBox.java) (`USE_PER_SHOT = 500`, `CustomEnergyStorage(20000, 200, 0)`, `timeUntilNextFirework = 100`, `spawnFireworks`/`makeFirework`, `activateOnPulse`); recipe `firework_box.json`.

### Shock Suppressor

- **Buffer 300,000 FE; input 400 FE/t.** Whenever an explosion occurs, every Shock Suppressor that is **not redstone-powered** removes affected blocks and entities within **5 blocks** of it from the explosion's affected lists, spending **300 FE per block/entity removed** while energy lasts. It does not cancel the explosion itself — just its effects in that radius while powered.
- Crafting: shaped `O A O / A C A / O A O` — 4 obsidian, 4 Empowered Void Crystal, 1 Advanced Coil.

> [!info] Sourced
> [`TileEntityShockSuppressor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityShockSuppressor.java) (`USE_PER = 300`, `RANGE = 5`, `CustomEnergyStorage(300000, 400, 0)`), [`BlockShockSuppressor.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/blocks/BlockShockSuppressor.java) `onExplosion(ExplosionEvent.Detonate)`; recipe `shock_suppressor.json`.

### Player Interface

- **Buffer 30,000 FE; input 50 FE/t; range 32 blocks** (doubled by Range Boosters directly above: 32 → 64 → 128 → 256).
- Bind a player: use the **Player Probe** on another player (they must not be sneaking; it records UUID + name), then use the probe on the Player Interface. While that player is online and within range, the interface exposes the player's inventory as an item handler to adjacent automation, and charges FE items in the player's inventory (singletons, per the code) from its buffer. If the probed player sneaks while probed, the probe clears.
- Crafting: Interface = shaped `C W C / E C E / C A C` — 5 Ender Casing, 1 wither skeleton skull, 2 Empowered Diamatine Crystal, 1 Advanced Coil. Probe = shaped `A _ A / A I A / R H R` — 4 iron bars, 1 iron helmet, 2 Empowered Restonia Crystal, 1 wither skeleton skull.

> [!info] Sourced
> [`TileEntityPlayerInterface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPlayerInterface.java) (`DEFAULT_RANGE = 32`, `CustomEnergyStorage(30000, 50, 0)`, `PlayerInvWrapper`, `upgradeRange`, `connectedPlayer`), [`ItemPlayerProbe.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemPlayerProbe.java); recipes `player_interface.json`, `player_probe.json`.

### XP Solidifier

- **Block exists with no recipe in 0.0.53.3** (ForgeBase recipe dump; see [[Experience farms]]).
- It has 2 slots and **no energy**. It stores XP two ways: (a) a **5-block radius** (11×11×11 box) sucks up XP orbs (except orbs tagged as coming from Solidified Experience) at **8 XP per Solidified Experience** into an internal `amount` buffer; (b) its GUI buttons take 1, 5, 10, 20, 30, 40, 50, 64 items or **all** XP from the player's level. Solidified Experience is dispensed into slot 0 (up to 64) and can be piped out. Slot 1 accepts Solidified Experience from automation as a stored item.
- **Solidified Experience** (`solidified_experience`, 8 XP): right-click to claim 8 XP; sneak-right-click to claim the whole stack at once. It drops from mobs (`doXpDrops = true`) and can be made in the solidifier if you have one.

> [!info] Sourced
> [`TileEntityXPSolidifier.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityXPSolidifier.java) (`buttonAmounts`, `range = 5`, `singlePointAmount / SOLID_XP_AMOUNT`, `SLOT` accept rules), [`ItemSolidifiedExperience.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemSolidifiedExperience.java) (`SOLID_XP_AMOUNT = 8`), `SolidXpLootModifier.java`; ForgeBase [XP Solidifier](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/xp_solidifier) (no recipe).

### Coffee Maker (machine overview)

- **Buffer 300,000 FE; input 250 FE/t.** For each cup it consumes **35 coffee cache**, **500 mB water**, **1 Empty Cup**, and **150 FE/t for 500 ticks = 75,000 FE**. Coffee beans go in slot 0 (each bean adds **2 cache**, cap **300**); empty cups in slot 1; output in slot 2; coffee ingredient items in the **8 slots 3–10**. Water tank 4,000 mB. Full ingredient/effect details are on [[Crops and Food]].
- Crafting: shaped `_ C _ / _ I _ / X V X` — 1 coffee beans, 1 Iron Casing, 2 Basic Coil, 1 Void Crystal.

> [!info] Sourced
> [`TileEntityCoffeeMachine.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityCoffeeMachine.java) (`CACHE_USE = 35`, `ENERGY_USED = 150`, `WATER_USE = 500`, `COFFEE_CACHE_MAX_AMOUNT = 300`, `TIME_USED = 500`, `CustomEnergyStorage(300000, 250, 0)`, `FluidTank(4 * BUCKET_VOLUME)`, 11 slots, `storeCoffee` adds 2 cache per bean); recipe `coffee_machine.json`.

## Crafting-recipe quick reference

Shaped patterns read row by row; `_` is empty.

| Result | Method | Ingredients |
|---|---|---|
| Crusher | Shaped `R F C / B I B / C F R` | 2 Restonia Crystal, 2 flint, 2 cobblestone, 2 Basic Coil, 1 Iron Casing |
| Double Crusher | Shaped `S A S / C I C / S A S` | 4 cobblestone, 2 Advanced Coil, 2 Crushers, 1 Iron Casing |
| Powered Furnace | Shaped `E X C / F I F / C X E` | 2 Enori Crystal, 2 cobblestone, 2 Basic Coil, 2 furnace, 1 Iron Casing |
| Lava Factory Controller | Shaped `A C A / E A E / B B B` | 3 Advanced Coil, 1 Iron Casing, 2 Empowered Enori Crystal Block, 3 lava buckets |
| Lava Factory Casing ×4 | Shaped `E C E` | 2 Enori Crystal Block, 1 Iron Casing |
| Farmer | Shaped `I S I / S C S / I S I` | 4 Enori Crystal Block, 4 any seed, 1 Iron Casing |
| Auto-Breaker | Shaped `C C C / C X V / C C C` | 7 cobblestone, 1 Basic Coil, 1 Void Crystal |
| Auto-Placer | Shaped `C C C / C X P / C C C` | 7 cobblestone, 1 Basic Coil, 1 Palis Crystal |
| Long-Range Breaker | Shaped `A A A / _ V _` | 3 Auto-Breaker, 1 Void Crystal |
| Ranged Collector | Shaped `_ V _ / E H E / _ C _` | 1 Void Crystal, 2 Ender Pearl, 1 Hopper, 1 Iron Casing |
| Automatic Precision Dropper | Shaped `C P C / C D A / C P C` | 5 cobblestone, 2 Palis Crystal, 1 Dropper, 1 Advanced Coil |
| Vertical Digger | Shaped `I R I / R C R / I D I` | 4 Iron Casing, 3 Block of Redstone, 1 Empowered Void Crystal, 1 any `#actuallyadditions:drills` |
| Feeder | Shaped `P G P / B C B / P G P` | 4 planks, 2 golden carrot, 2 Basic Coil, 1 Wood Casing |
| Fluid Collector | Shaped `B F B` | 2 buckets, 1 Auto-Breaker |
| Fluid Placer | Shaped `B P B` | 2 buckets, 1 Auto-Placer |
| Greenhouse Glass ×2 | Shaped `G S G / S E S / G S G` | 4 any glass, 4 any sapling, 1 Empowered Palis Crystal |
| Firework Box | Shaped `G F G / S A S / C C C` | 2 gunpowder, 1 firework rocket, 2 sticks, 1 Iron Casing, 3 Enori Crystal |
| Shock Suppressor | Shaped `O A O / A C A / O A O` | 4 obsidian, 4 Empowered Void Crystal, 1 Advanced Coil |
| Player Interface | Shaped `C W C / E C E / C A C` | 5 Ender Casing, 1 wither skeleton skull, 2 Empowered Diamatine Crystal, 1 Advanced Coil |
| Player Probe | Shaped `A _ A / A I A / R H R` | 4 iron bars, 1 iron helmet, 2 Empowered Restonia Crystal, 1 wither skeleton skull |
| Coffee Maker | Shaped `_ C _ / _ I _ / X V X` | 1 Coffee Beans, 1 Iron Casing, 2 Basic Coil, 1 Void Crystal |

> [!info] Sourced
> All rows are the jar's `data/actuallyadditions/recipes/<name>.json` for 1.2.14.20. Pattern keys were read programmatically from the JSON `pattern`/`key` fields, not from a wiki.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `data/actuallyadditions/recipes/**`, `assets/actuallyadditions/lang/en_us.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — tile and block classes named in each section
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/add_crushing.js`, `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/creative_*_botany_bot*.js`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions), [XP Solidifier](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/xp_solidifier), [Shock Suppressor item page](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/shock_suppressor)
> - Full source list: [[Sources]]

## Related

- [[Power Generation and Oil]] · [[Laser Relays]] · [[Phantomfaces]] · [[Crops and Food]]
- [[Experience farms]] · [[Light producing blocks]]
- [[Home]]

Back to [[Home]].
