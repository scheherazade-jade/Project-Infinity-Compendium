---
type: mod
title: Ex Deorum
summary: "Ex Deorum 1.53 overview: crooks, hammers, sieves, barrels, crucibles, watering cans and the mechanical machines — their controls, operation and the pack's changes."
keywords:
  - ex deorum
  - exdeorum
  - ex nihilo
  - crook
  - hammer
  - sieve
  - mesh
  - barrel
  - crucible
  - watering can
  - porcelain
  - silk worm
  - infested leaves
  - mechanical sieve
  - mechanical hammer
  - witch water
  - compost
mod: Ex Deorum
mod_version: "1.53"
mod_id: exdeorum
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/exdeorum
  - guide
---

# Ex Deorum

> [!abstract] In one line
> Ex Deorum 1.53 overview: crooks, hammers, sieves, barrels, crucibles, watering cans and the mechanical machines — their controls, operation and the pack's changes.

**Ex Deorum** (`exdeorum`, **1.53**, by TheDarkColour) is the pack's skyblock-style extraction mod — *"Bringing back the original Ex Nihilo."* You break leaves with a **Crook** for Silk Worms and string, infest leaves, **hammer** gravel into sand and sand into dust, **sieve** the results through a **Mesh**, **compost** and mix fluids in a **Barrel**, melt cobblestone into lava in a **Crucible**, and water crops with a **Watering Can**. This page is the folder's overview: what each block does and its basic controls. The lava-crucible heat table lives on [[Porcelain Crucible]].

## On this page

- [[#At a glance]]
- [[#Controls and operation]]
- [[#Barrels, crucibles and fluids]]
- [[#The two machines]]
- [[#Project Infinity changes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | Ex Deorum **1.53** (`exdeorum`), by TheDarkColour, GNU GPLv3 |
| Tools | **Crook** and **Bone Crook**; **Hammers** (wooden, stone, golden, iron, diamond, netherite) |
| Meshes | Six tiers — string, flint, iron, golden, diamond, netherite (`#exdeorum:sieve_meshes`) |
| Hand blocks | **Sieve**, **Barrel**, **Water Crucible** (wooden/stone crucibles), **Lava Crucible** (Porcelain and the other lava crucibles), **Infested Leaves**, **End Cake** |
| Machines | **Mechanical Sieve** and **Mechanical Hammer** — FE powered, GUI, redstone control |
| Barrel tank | **1,000 mB** + one item slot |
| Crucible tank | **4,000 mB**, solid buffer **1,000** |
| Pack heat table | Nine heat sources — see [[Porcelain Crucible#Heat sources in this pack]] |

> [!info] Sourced — identity and registered parts
> `exdeorum-1.53.jar` (local 0.0.53.3 Prism instance): `META-INF/mods.toml` (`modId="exdeorum"`, `version="1.53"`, `authors="TheDarkColour"`, description *"Bringing back the original Ex Nihilo."*, `license="GNU GPLv3"`); `assets/exdeorum/lang/en_us.json` (block and item names); `data/exdeorum/tags/items/{crooks,hammers,sieve_meshes}.json`; `thedarkcolour/exdeorum/blockentity/{BarrelBlockEntity$FluidHandler,AbstractCrucibleBlockEntity}.class` (tank 1,000 mB; `MAX_SOLIDS = 1000`, `MAX_FLUID_CAPACITY = 4000`). Default config values: local instance `defaultconfigs/exdeorum-server.toml`.

## Controls and operation

| Thing | How you use it | What it does |
|---|---|---|
| **Crook** (`exdeorum:crook`, `bone_crook`) | Hold and break leaves | Mines `#minecraft:leaves` at its own faster speed and rolls the **crook** recipe table for drops. The mod's table: 1% Silk Worm from any leaves; from fully-infested leaves, 1% Silk Worm plus 40% and 10% string. The pack's two override files raise the Silk Worm rolls to **5%** (leaves) and **8%** (fully infested leaves). |
| **Silk Worm** (`exdeorum:silk_worm`) | Right-click any `#minecraft:leaves` block that is not yet Infested Leaves | Turns the block into **Infested Leaves** that mimic the original leaf; the infestation matures to `fully_infested` and spreads to nearby leaves. Crook fully-infested leaves for string and more worms. |
| **Hammer** (six tiers) | Break a block that has a hammer recipe | A `DiggerItem` that is the correct tool for hammer-recipe blocks and breaks them into the recipe result (26 mod recipes: gravel → sand, sand → dust, cobblestone → gravel, basalt, coral, crushed blackstone/netherrack/end stone, and more; the pack adds several). |
| **Sieve** | Right-click: with a mesh → fit it (empty sieve only); with a sieve-valid block → place one item of contents; empty hand → sift; sneak + empty hand → pop the mesh out when contents are empty | Sifting adds **0.1** progress per click (10 clicks per item at efficiency 1), no more often than `sieve_interval_ticks` (**1** tick by default). When progress hits 1 it rolls the block + mesh recipe. Right-clicking one sieve also sifts every **Sieve** in a **5×5** area (`simultaneous_sieve_range = 2`) that carries the **same mesh** and has contents, restocking from your hotbar if you hold the same block. |
| **Mechanical Sieve** | Put input in slot 0, mesh in slot 1, supply FE | Runs the same sieve logic automatically; outputs appear in slots 2–21 for pipes/hoppers. |
| **Mechanical Hammer** | Put input in slot 0, a hammer in slot 1, supply FE | Hammers the block over time, putting the result in slot 2 and wearing the hammer. |
| **Barrel** | Right-click with an input item, a fluid container (bucket, bottle, porcelain bucket) or empty hand on a finished result; pipes/hoppers on the item and fluid capabilities | One item slot over a 1,000 mB tank: compacts compost, mixes an item with a fluid, mixes two fluids, transforms water to Witch Water; collects rain water when open to the sky. |
| **Water Crucible** (wooden and stone crucibles) | Right-click with a meltable plant item; right-click or pipe out the water | Melts 26 plant items into water at a fixed rate of 4 per tick, with **no** heat source needed. |
| **Lava Crucible** (Porcelain and others) | Place on a heat source, right-click with cobblestone/stone/gravel/netherrack, pipe or bucket out the lava | The block **directly below** must be one of the nine pack heat sources; the higher its heat value the faster it melts. Full table: [[Porcelain Crucible]]. |
| **Watering Can** | Fill with water, then hold use on crops; right-click water/barrel to refill | Waters crops while hold-use continues; the six tiers differ in tank capacity (`wooden` → `netherite`) |
| **Porcelain Bucket** | Smelt an Unfired Porcelain Bucket; use like a bucket | Carries water, lava, milk or Witch Water. |
| **End Cake** | Right-click with an end-cake material to add a slice; right-click to take a slice | Teleports the player to The End. **Unobtainable in Project Infinity** — the pack removes its recipe. |

> [!info] Sourced — controls
> `exdeorum-1.53.jar`: `item/CrookItem.class` (`getDestroySpeed` checks `BlockTags.LEAVES`; `mineBlock` damages the tool) and `loot/CrookLootModifier.class`; recipes `data/exdeorum/recipes/crook/{silkworm,silkworm_bonus,string_roll_1,string_roll_2}.json` — pack overrides in `kubejs/data/exdeorum/recipes/crook/{silkworm,silkworm_bonus}.json` (0.05 and 0.08). `item/SilkWormItem.class` (`useOn` replaces a `#minecraft:leaves` block with `exdeorum:infested_leaves` and copies the mimic state; item in world infests), `blockentity/InfestedLeavesBlockEntity$Ticker.class` (`fully_infested` matures and `trySpread`). `item/HammerItem.class` (`validBlocks` built from hammer recipes; `isCorrectToolForDrops`) and `loot/HammerLootModifier.class`. `blockentity/AbstractSieveBlockEntity.class` (`use` branches: mesh, contents, sneak-pop, `sift(sieveInterval, gameTime)`, the 5×5 simultaneous loop), `blockentity/SieveBlockEntity.class` (`SIEVE_INTERVAL` passed as `0.1f`), `blockentity/logic/SieveLogic.class` (progress comparison to `0.99999f`), `config/EConfig$Server.class` and `defaultconfigs/exdeorum-server.toml` (`simultaneous_sieve_usage = true`, `simultaneous_sieve_range = 2`, `sieve_interval = 1`). `blockentity/BarrelBlockEntity.class` (`use`, `tryCrafting`, `tryMixing`, `tryComposting`, `giveResultItem`, `fillRainWater`, `updateFluidTransform`); `blockentity/WaterCrucibleBlockEntity.class` (`getMeltingRate() = 4`); `blockentity/AbstractCrucibleBlockEntity.class` (`use`, `MAX_SOLIDS`, `MAX_FLUID_CAPACITY`); `item/WateringCanItem.class`; `item/PorcelainBucket.class`; `block/EndCakeBlock.class` (`use`, `tryTeleport`). Recipe counts from the jar's `data/exdeorum/recipes/`: 4 crook, 26 hammer, 63 barrel_compost, 8 barrel_mixing, 5 barrel_fluid_mixing, 1 barrel_fluid_transformation, 26 water_crucible, 4 lava_crucible.

> [!warning] The pack replaces the whole sieve table
> `kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_sieve.js` calls `exdeorum.removeDefaultSieveRecipes(event)`, removes every `exdeorum:compressed_sieve` recipe and every recipe whose output is an `exdeorum:*_compressed_sieve`. The pack then adds its own sieve recipes in `exdeorum_sieve_{dirt,gravel,sand,dust,soulsand,moss_block,crushed_blackstone,crushed_end_stone,crushed_netherrack}.js`, each with `string_mesh`, `flint_mesh`, `iron_mesh` (and higher) rows using binomial chance amounts. Read those scripts, not the jar's 852 sieve recipes, for what drops in Project Infinity.

## Barrels, crucibles and fluids

**Barrel recipe types** (jar counts): **63** `barrel_compost` entries (compostable item → compost volume → dirt when full; the pack's `barrel_progress_step = 0.004` per tick), **8** `barrel_mixing` entries (one fluid + one item → block — e.g. water + Dust → Clay, lava + Glowstone Dust → End Stone, water + Snowball → Ice, water + Milk → Slime Block), **5** `barrel_fluid_mixing` entries (two fluids → block — lava base + water additive → Stone and Obsidian; lava base + Witch Water → Blackstone; Witch Water base + lava → Netherrack; water base + milk → Slime Block), and **1** `barrel_fluid_transformation` (water with a **Mycelium** catalyst block → Witch Water over **1,700 ticks**, with a chance of mushrooms).

- **Rain:** a barrel exposed to the sky fills with water while it rains (`barrels_collect_rain_water = true`).
- **Witch Water:** the config's entity conversions (`allow_witch_water_entity_conversion = true`) include Villager → Zombie Villager, Cleric → Witch, Skeleton → Wither Skeleton, Creeper → Charged Creeper, Spider → Cave Spider, Pig/Piglin → Zombified Piglin, Squid → Ghast, Mooshroom → Brown Mooshroom, Axolotl → Blue Axolotl, Rabbit → Killer Rabbit, Pufferfish → Guardian, Horse → Skeleton/Zombie Horse.
- **Witch Water generators:** the pack leaves `witch_water_netherrack_generator = true` (lava flowing into Witch Water makes Netherrack) and `witch_water_dirt_generator = false`.
- **Crucibles:** both kinds hold up to **1,000** solid units and **4,000 mB** of fluid, take one item per right-click, melt in 10-tick steps, and can be filled or drained by pipes, hoppers, buckets, bottles and porcelain buckets (`allow_water_bottle_transfer = true`). The nine pack heat sources for lava crucibles and their values are on [[Porcelain Crucible#Heat sources in this pack]].
- **Water crucible inputs:** 26 jar recipes — e.g. Apple 100 mB, Carrot 100 mB, Beetroot 100 mB, Cactus 250 mB, Grass/Tall Grass 100 mB, Grass Block 150 mB; check JEI for the full list.

> [!info] Sourced — barrel and crucible mechanics
> `exdeorum-1.53.jar`: `blockentity/BarrelBlockEntity.class` (`isBrewing` checks 1,000 mB, `tryComposting` reads `BarrelCompostRecipe.getVolume()`, `updateFluidTransform`, `fillRainWater`), `data/exdeorum/recipes/barrel_compost/` (63 files), `barrel_mixing/` (8), `barrel_fluid_mixing/` (5), `barrel_fluid_transformation/witch_water.json` (`duration: 1700`, catalyst `minecraft:mycelium`); `blockentity/AbstractCrucibleBlockEntity.class` (every-10-tick tick loop, `MAX_SOLIDS = 1000`, `MAX_FLUID_CAPACITY = 4000`) and `WaterCrucibleBlockEntity.class` (rate 4, no heat check); `data/exdeorum/recipes/water_crucible/` (26 files). Config: `defaultconfigs/exdeorum-server.toml` (`barrel_progress_step = 0.004`, `witch_water_dirt_generator = false`, `witch_water_netherrack_generator = true`, `allow_witch_water_entity_conversion = true`, `allow_water_bottle_transfer = true`, `barrels_collect_rain_water = true`).

## The two machines

Both are in Ex Deorum and both use Forge Energy. Each has a GUI with **redstone control** — three modes shown in the tooltip (`gui.exdeorum.redstone_control.*`): **Always**, **Powered** (runs only with a signal) and **Unpowered** (runs only without).

| | Mechanical Sieve (`exdeorum:mechanical_sieve`) | Mechanical Hammer (`exdeorum:mechanical_hammer`) |
|---|---|---|
| Energy buffer | **40,000 FE** | **40,000 FE** |
| Draw while working | **40 FE/t** | **20 FE/t** |
| Slots | 0 = sieve input, 1 = mesh (one item, not extracted by the machine), 2–21 = 20 output slots | 0 = input, 1 = hammer (takes durability), 2 = output |
| Speed | **0.01** sieve progress per tick — 100 ticks (5 s) per item at efficiency 1 (**My inference** from the constants) | **50,000** progress per tick toward **10,000,000** — 200 ticks (10 s) at efficiency 1 (**My inference**) |
| Automation | Outputs (slots 2–21) can be extracted; input and mesh can be inserted by pipes/hoppers | Output (slot 2) can be extracted; input and hammer inserted |
| Recipe | `exdeorum:mechanical_sieve` — 3×3: Iron Block + Glass on top, Iron Bars/Hopper/Iron Bars, Iron Bars / empty / Iron Bars | `exdeorum:mechanical_hammer` — 3×3: Iron Ingots around a `#exdeorum:hammers` hammer, Iron Block + Hopper below |

> [!info] Sourced — machines
> `exdeorum-1.53.jar`: `blockentity/MechanicalSieveBlockEntity.class` (`runMachineTick` calls `logic.sift(0.01f, Long.MAX_VALUE)`; energy from `mechanicalSieveEnergyConsumption`), `MechanicalSieveBlockEntity$ItemHandler.class` (22 slots; slot 1 is the mesh, `canMachineExtract` only above slot 1), `blockentity/MechanicalHammerBlockEntity.class` (`runMachineTick`: +`50000 × efficiency` per tick, completes at `10000000`, output slot 2, hammer slot 1, `damageHammer`), `blockentity/AbstractMachineBlockEntity.class` (redstone mode), `ItemHandler` getters. Config: `defaultconfigs/exdeorum-server.toml` (`mechanical_sieve_energy_storage = 40000`, `mechanical_sieve_energy_consumption = 40`, `mechanical_hammer_energy_storage = 40000`, `mechanical_hammer_energy_consumption = 20`). Recipes: `data/exdeorum/recipes/{mechanical_sieve,mechanical_hammer}.json`. The tick-to-seconds figures are **My inference** (arithmetic on the constants).

## Project Infinity changes

| Pack file | What it does |
|---|---|
| `kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js` | Removes every default heat source and registers **nine** — see [[Porcelain Crucible#Heat sources in this pack]] |
| `.../exdeorum/exdeorum_sieve*.js` | Removes all default sieve recipes and compressed-sieve recipes, then adds the pack's own sieve tables (dirt, gravel, sand, dust, soul sand, moss block, crushed blackstone, crushed end stone, crushed netherrack) |
| `.../exdeorum/exdeorum_barrel.js` | Adds `barrel_mixing`: 1,000 mB water + `exdeorum:compressed_dust` → `compressium:clay_1` |
| `.../exdeorum/add.js` | 2×2 ore-chunk recipes for zinc, aluminum, nickel, silver, lead, tin, osmium, cobalt, platinum, uranium and iridium; 3 Wood Chippings → 3 Paper |
| `.../exdeorum/hammers.js` | Smithing-table upgrades from the Netherite Hammer through the Advanced Netherite and Allthemodium hammer chains; a shapeless Allthemodium Alloy Hammer |
| `kubejs/server_scripts/recipe_change/remove_recipes.js` | Removes recipes outputting `exdeorum:compressed_cobblestone`, `compressed_gravel`, `compressed_soul_sand`, `compressed_sand`, `compressed_red_sand`, `compressed_netherrack`, `compressed_end_stone`, the six `compressed_*_hammer` items, `exdeorum:compressed_sieve`, `exdeorum:compressed_hammer` and `exdeorum:end_cake`; removes the `exdeorum:compressed_sieve` and `exdeorum:compressed_hammer` recipe types |
| `config/exdeorum-common.toml` (0.0.53.3 instance) | Preferred ore id for each tag-crafted ore — e.g. tin `thermal:tin_ore`, silver `thermal:silver_ore`, lead `thermal:lead_ore`, nickel `thermal:nickel_ore`, uranium `mekanism:uranium_ore`, osmium `mekanism:osmium_ore`; several metals have no preferred item (`minecraft:air`) |
| `defaultconfigs/exdeorum-server.toml` | `starting_watering_can = false` (the mod default is on); all other shown server values are the mod defaults |

Because `exdeorum:end_cake` is in the remove list, the **End Cake is unobtainable in Project Infinity** — see [[Editing rules#The rules]] rule 13.

> [!info] Sourced — pack changes
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/mods_recipes/exdeorum/` (`exdeorum_heatValue.js`, `exdeorum_sieve.js`, `exdeorum_barrel.js`, `add.js`, `hammers.js`, the `exdeorum_sieve_*.js` files), `kubejs/server_scripts/recipe_change/remove_recipes.js` (output and type removal lists), `kubejs/data/exdeorum/recipes/{crook,hammer,ores,sieve}/` and `kubejs/server_scripts/kubejs_materials.js` (the `exdeorum:mechanical_sieve` shapeless conversion with `kubejs:auto_mechanical_sieve`), `config/exdeorum-common.toml`, `defaultconfigs/exdeorum-server.toml`.

## Sources

| Source | Supports |
|---|---|
| `exdeorum-1.53.jar` (local 0.0.53.3 Prism instance; [CurseForge file 8384/482](https://mediafilez.forgecdn.net/files/8384/482/exdeorum-1.53.jar)) | `META-INF/mods.toml`; `assets/exdeorum/lang/en_us.json`; `data/exdeorum/recipes/**`; `data/exdeorum/tags/items/**`; `block/`, `blockentity/`, `item/`, `loot/`, `config/EConfig$Server.class` |
| `defaultconfigs/exdeorum-server.toml`; `config/exdeorum-common.toml` (local 0.0.53.3 instance) | Server values quoted above, preferred ore ids |
| `kubejs/server_scripts/mods_recipes/exdeorum/*.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/data/exdeorum/recipes/**` (local 0.0.53.3 instance) | Every Project Infinity change listed above |
| [Ex Deorum source, release 1.53](https://github.com/thedarkcolour/ExDeorum/tree/22247c9cab7b6b4b35a8a10111041f4484252981) | The same classes read as source for [[Porcelain Crucible]] |
| [ForgeBase — Ex Deorum guide](https://forgebase.johnhalls.com/projectinfinity/mods/ex-deorum) | Pack ships Ex Deorum 1.53 in 0.0.53.3; recipe summary; Ender IO alloy-smelting alternative |

> [!info] Sourced
> Everything in this note comes from the local 0.0.53.3 Prism instance's `exdeorum-1.53.jar` (decompiled with `javap` and read as JSON for recipes/tags) and the pack's `kubejs/`, `config/` and `defaultconfigs/` files, read 27 Dec 2026. Nothing here was measured in a running world; figures marked **My inference** are arithmetic on the quoted constants.

## Related

- [[Porcelain Crucible]] — the lava crucible, the nine pack heat sources, melting times and making the crucible
- [[Mechanical Apothecary]] — Botanical Machinery's machine that uses the same Petal Apothecary recipes
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
