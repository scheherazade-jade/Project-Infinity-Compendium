---
type: reference
title: Project Infinity Changes
summary: "Every pack script, recipe change, quest requirement, config value and integration that touches Actually Additions."
keywords:
  - pack changes
  - kubejs
  - config
  - recipes
  - quests
  - emc
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - pack-changes
  - integrations
  - quests
---

# Project Infinity Changes

> [!abstract] In one line
> Every pack script, recipe change, quest requirement, config value and integration that touches Actually Additions.

Project Infinity 0.1 **0.0.53.3** ships `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`. This page records every way the pack bends the mod — config values, changed/removed recipes, KubeJS additions, quest requirements, worldgen, EMC and cross-mod recipes — so you can tell a pack recipe from the mod's own default.

Nothing here was measured in a running world; it is read from the 0.0.53.3 pack zip and the mod jar/source. For the mod itself see [[Actually Additions]].

## On this page

- [[#Config (overrides/config/actuallyadditions-common.toml)]]
- [[#Changed and removed mod recipes]]
- [[#KubeJS recipes Project Infinity adds]]
- [[#Quests]]
- [[#Worldgen, JEI and ProjectE]]
- [[#Version history relevant to this pack]]
- [[#Sources]]
- [[#Related]]

## Config (`overrides/config/actuallyadditions-common.toml`)

The pack ships 34 settings in `config/actuallyadditions-common.toml`. The ones that change play in this pack:

| Section / key | Pack value | What it does |
|---|---|---|
| `other.giveBookletOnFirstCraft` | **true** | Hands you the Actually Additions Manual the first time you craft anything from the mod ([[In-game Manual]]) |
| `other.tinyCoal` | **true** | Tiny Coal and Tiny Charcoal recipes are enabled |
| `other.waterBowl` / `waterBowlSpilling` | **true / true** | Bowls can be filled from water; the bowl spills when you move without sneaking |
| `other.tillingWorms` / `wormDeathTime` | **true / 0** | Tilling grass can drop worms; worms never die naturally |
| `other.furDropChance` | **5000** | 1/n per-tick chance for cats to drop a fur ball |
| `other.doCatDrops`, `doBatDrops`, `doSeedsDrops`, `doXpDrops` | **all true** | Cat fur, bat wings, grass seeds, mob Solidified Experience drops enabled |
| `other.villageAndDungeonLoot` | **true** | Mod loot injects into dungeon/stronghold/mineshaft/etc. chests |
| `other.superDuperHardRecipes` | **false** | The mod's joke hard-recipe mode is off |
| `other.redstoneConfigurator` / `relayConfigurator` | `minecraft:redstone_torch` / `minecraft:compass` | Items used to toggle Redstone Mode and relay flow direction |
| `machineSettings.reconstructorPower` | **300,000** | Atomic Reconstructor FE buffer |
| `machineSettings.minerLensEnergy` | **60,000** | FE per block converted by the Lens of the Miner |
| `machineSettings.farmerArea` | **9** | Farmer works a 9×9 area (must be odd) |
| `machineSettings.leafGeneratorArea` | **7** | Leaf Generator "7x7x7" per comment (code scans ±7 — see [[Power Generation and Oil]]) |
| `machineSettings.leafGeneratorCooldown` | **5** | Ticks between Leaf Generator harvests |
| `machineSettings.leafGeneratorCPPerLeaf` | **300** | FE per leaf |
| `machineSettings.oilGeneratorTransfer` | **500** | Oil Generator output cap, FE/t |
| `machineSettings.laserRelayLoss` | **true** | Energy Laser Relays lose energy (5/8/10%) |
| `machineSettings."Vertical Digger Blacklist"` / `"Vertical Digger Extra Whitelist"` | **[] / []** | Empty: the Vertical Digger uses its default ore-tag rules |
| `itemsSettings."Drill Extra Whitelist"` | **[""]** | Empty whitelist string: drills only mine their own tags |
| `worldgenSettings.blackQuartzGeneration` | **true** | Black Quartz Ore generates in the Overworld |
| `worldgenSettings.engineerHouseGeneration` | **true** | Engineer houses can generate in villages — the void Overworld has no villages; see **Engineer houses** below |

Also in `other`: `solidXPOrbs = false` (players get XP directly from Solidified Experience), `doUpdateCheck = true`, `versionSpecificUpdateChecker = true`, `advancedInfo = true`, `advancedInfoTooltips = true`, `noColoredItemNames = false`.

> [!info] Sourced
> Pack zip 0.0.53.3 `overrides/config/actuallyadditions-common.toml` (all 34 keys read directly); [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) config section. The mod's own default comments are in the same TOML; ForgeBase notes it cannot compare mod defaults for every key, so values are what the pack runs, not necessarily changed from the mod default.

## Changed and removed mod recipes

[ForgeBase's 0.0.53.3 recipe-changes page](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions) compares the pack's final recipe dump (after KubeJS ran) with the mod's own recipes. It lists **17 rewritten recipes** and **1 removed recipe**:

| Recipe | Recipe id | Note |
|---|---|---|
| Advanced Coil | `actuallyadditions:advanced_coil` | Reworked by the pack; its ingredients use the any-gold-nugget tag |
| Tiny Charcoal | `actuallyadditions:charcoal_to_tiny` | Reworked: 1 charcoal → 8 Tiny Charcoal |
| Coal Generator | `actuallyadditions:coal_generator` | Reworked |
| Tiny Coal | `actuallyadditions:coal_to_tiny` | Reworked: 1 coal → 8 Tiny Coal |
| Milk Tagged | `actuallyadditions:coffee_ingredient/milk_tagged` | Reworked (uses the `forge:milk` tag) |
| Cobalt | `actuallyadditions:mininglens/nether_ores_cobalt` | Reworked Mining Lens entry |
| Aluminum | `actuallyadditions:mininglens/stone_ores_aluminum` | Reworked Mining Lens entry |
| Lead | `actuallyadditions:mininglens/stone_ores_lead` | Reworked Mining Lens entry |
| Nickel | `actuallyadditions:mininglens/stone_ores_nickel` | Reworked Mining Lens entry |
| Silver | `actuallyadditions:mininglens/stone_ores_silver` | Reworked Mining Lens entry |
| Sulfur | `actuallyadditions:mininglens/stone_ores_sulfur` | Reworked Mining Lens entry |
| Tin | `actuallyadditions:mininglens/stone_ores_tin` | Reworked Mining Lens entry |
| Uranium | `actuallyadditions:mininglens/stone_ores_uranium` | Reworked Mining Lens entry |
| Zinc | `actuallyadditions:mininglens/stone_ores_zinc` | Reworked Mining Lens entry |
| Ring of Magnetizing | `actuallyadditions:ring_of_magnetizing` | Reworked (lapis tag) |
| Charcoal | `actuallyadditions:tiny_to_charcoal` | Reworked |
| Coal | `actuallyadditions:tiny_to_coal` | Reworked |
| **Lens of Disruption** | `actuallyadditions:lens_of_disruption` | **Removed** by `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` |

The recipe shapes in [[Getting Started]], [[Empowerer]] and [[Tools and Gear]] are the jar's recipes; where ForgeBase lists a recipe as reworked, the pack's final recipe is what the game shows. In particular, follow JEI for the Advanced Coil, Tiny Coal/Charcoal, Ring of Magnetizing and Mining Lens ores rather than a wiki.

> [!info] Sourced
> [ForgeBase — Actually Subtractions recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions) (17 rewritten, 1 removed; list and recipe ids); pack zip `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` (contains `'actuallyadditions:lens_of_disruption'`); jar `recipes/**` for the mod's originals.

## KubeJS recipes Project Infinity adds

### Actually Subtractions script folder

`overrides/kubejs/server_scripts/mods_recipes/actually_subtractions/`:

| Script | Adds |
|---|---|
| `add_crushing.js` | 7 crushing recipes: `kubejs:{arcmetal,solarmetal,plasteel,voidmetal}_ore` → 2 matching `raw_*`; `kubejs:{azure_silver,blaze_gold,azure_electrum}_ingot` → 1 matching `*_dust`. Recipe ids `aa_<output>` (e.g. `aa_kubejs:azure_silver_dust`). |
| `add_empowering.js` | `empowering_enderio:double_layer_capacitor` (base any coal dust; 2 Energetic Alloy Ingot, 2 Basic Capacitor; 5,000 energy / 50 ticks) and `empowering_enderio:octadic_capacitor` (base Glowstone; 2 Vibrant Alloy Ingot, 2 Double Layer Capacitor; 5,000 / 50). |
| `add_laser.js` | 17 `actuallyadditions:mining_lens` recipes on `forge:stone`: 14 Silent Gems ores, Thermal Sulfur Ore, Thermal Cinnabar Ore, and Black Quartz Ore (weight 450). Full weights are on [[Crystals and Lenses]]. |

### Integration scripts in other mod folders

| Script (under `overrides/kubejs/server_scripts/`) | What it does with this mod |
|---|---|
| `misc.js` | Shapeless `actuallyadditions:ender_star` = Nether Star + Dragon's Breath + Black Quartz + Prismarine Shard; a 2×2 recipe for `actuallyadditions:black_quartz_brick_block` from Block of Black Quartz |
| `mods_recipes/botania/add.js` | Smelting `botania:quartz_dark` → `actuallyadditions:black_quartz` (`minecraft:kjs/actuallyadditions_black_quartz`); **Blacker Lotus** recipe uses Empowered Enori, Empowered Diamatine, Empowered Emeradic and Empowered Void Crystals (plus an HNN Botania/Gaia Spirit prediction, Crystal Dragonstone, Black Lotus) |
| `mods_recipes/enderio/add.js` | Pulsating Crystal recipe needs an **Empowered Diamatine Crystal** |
| `mods_recipes/enderio/add_alloy_smelter.js` | **Crystalline Alloy** recipe uses a Diamatine Crystal Shard (with Pulsating Powder, Gold Ingot) |
| `mods_recipes/mekanism/alloyer.js` | **Crystalline Alloy** alloying recipe uses a Diamatine Crystal Shard (plus Pulsating Powder, Gold Ingot) |
| `mods_recipes/extendedcrafting/endgame_items/crystal_matrix.js` | **Crystal Matrix Ingot** uses **Empowered Enori Crystal** |
| `.../endgame_items/endest_pearl.js` | **Endest Pearl** uses **Empowered Emeradic Crystal** |
| `.../endgame_items/energy_condenser.js` | **Energy Condenser** uses **Empowered Emeradic Crystal** |
| `.../endgame_items/neutronium_solar_panel.js` | uses all five **Empowered crystal blocks** (Enori, Restonia, Palis, Diamatine, Void) — **My inference** from the key block entries read in the script |
| `.../endgame_items/neutron_collector.js` | uses **Empowered Enori Crystal Block** |
| `.../endgame_items/philosophers_stone.js` | uses **Empowered Restonia Crystal** |
| `.../endgame_items/tablecrafting.js` | Epic/Ultimate table recipes use Empowered Crystals and Empowered Crystal Blocks (Emeradic, Void, Enori, Restonia, Diamatine, Palis) |
| `.../endgame_items/ultimate_gem.js` | **Ultimate Gem** shapeless recipe includes all six Empowered Crystals |
| `.../endgame_items/creative_botany_bot.js`, `creative_hopper_botany_bot.js`, `creative_hopper_botany_bot2.js` | **Creative Botany Pot** recipes need **Greenhouse Glass** |
| `.../endgame_items/creative_fluid_tank.js` | **Creative Fluid Tank** recipes need **Fluid Placer** and **Fluid Collector** |
| `.../seed_crafting/tier4/add_crafting_core_recipes.js` | Mystical Agriculture **Experience Seeds** tier-4 combination includes Solidified Experience (see [[Experience farms]]) |
| `.../voidminer/add_voidminer.js` | **Caerium Miner** recipe needs **Phantom Breaker** |
| `.../masterfull_machinery/ports_and_controllers.js` | **Auto Crusher Controller** needs a **Double Crusher**; **Mechanical Empowerer Controller** needs **Empowered Emeradic Crystal Block** and **Empowered Diamatine Crystal Block** |
| `.../masterfull_machinery/mechanical_empowerer/mechanical_empowerer_recipes_tier1.js` and `_tier2.js` | Mechanical Empowerer recipes for crystal blocks (iron block → Enori Crystal Block, redstone block → Restonia Crystal Block, lapis block → Palis, diamond block → Diamatine, coal block → Void, emerald block → Emeradic) and for all six Empowered Crystal Blocks from their crystal block + modifiers; tier 2 includes a 512-redstone-block → 512 Restonia Crystal Block recipe |
| `.../masterfull_machinery/{loot_fabrication_plant/loot_fabrication_plant_layout.js,prediction_chamber/prediction_chamber_layout.js}` | Multiblock layouts key **Ender Casing** (`actuallyadditions:ender_casing`) as a building block |
| `.../masterfull_machinery/water_condenser/water_condenser_layout.js` | Water Condenser layout keys **Empowered Diamatine Crystal Block** |
| `mods_recipes/thermal/add.js` | Thermal Crucible: **1 Solidified Experience → 50 mB `mob_grinding_utils:fluid_xp`** (`thermal:solidified_experience_to_xp`) |
| `tags.js` | Adds `compressium:dirt_1` … `dirt_9` to `actuallyadditions:mineable/aio` (AIOTs), `forge:mineable/paxel` and `minecraft:mineable/mattock` |
| `scripts/world_interaction_scripts/fix_mining_common_ore_library.js` | Lists the stone/iron/gold/diamond/netherite AIOTs in its paxel-tier table (as stone/iron/diamond tier equivalents) |

> [!info] Sourced
> The pack zip files named in the first column of each table were read directly (0.0.53.3 `overrides/kubejs/server_scripts/...`). [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) independently lists the main pack recipe changes.

## Quests

There is no dedicated Actually Additions quest chapter. Its items appear in two chapters of the Production group:

| Chapter | Quest | Requirement |
|---|---|---|
| **Masterful Machinery** (`masterful_machinery.snbt`, Production group) | **Water Condenser Tier 1** | 1 × `actuallyadditions:empowered_diamatine_crystal_block` |
| **Masterful Machinery** | **Prediction Chamber Tier 1** | **16 × `actuallyadditions:ender_casing`** |
| **Masterful Machinery** | **Loot Fabrication Plant Tier 1** | **47 × `actuallyadditions:ender_casing`** |
| **ProjectE Philo Stone** (`projecte.snbt`, Production group) | Three quests | `actuallyadditions:empowered_restonia_crystal`: two quests ask for 1, one asks for **2** |

> [!warning] Correction — 2026-12-23
> The chapter cells previously carried ForgeBase's numbering, "chapter 23 of 42" and "chapter 31 of 42". The 0.0.53.3 instance's `config/ftbquests/quests/chapters/` has **43** chapter files; both chapters sit in group `29543B666C58207C` (Production), with `masterful_machinery.snbt` at `order_index: 0` and `projecte.snbt` at `order_index: 8`. The task counts in the table above match the instance (`masterful_machinery.snbt` line 1021: 16 `ender_casing`; line 726: 47 `ender_casing`; line 3226: `empowered_diamatine_crystal_block`; `projecte.snbt` lines 636/658/1172: `empowered_restonia_crystal` ×1, ×1, ×2).

The quest book describes the Machine Empowerer multiblock as making "most of the Actually Additions's Empowerer recipes way faster" (chapter text), which is why the Mechanical Empowerer controller and its tier recipes also appear in the Masterful Machinery scripts. The mod is not on the ATM Star quest path.

> [!info] Sourced
> Pack zip `overrides/config/ftbquests/quests/chapters/masterful_machinery.snbt` (`actuallyadditions:ender_casing` tasks with `count: 47L` and `count: 16L`, `actuallyadditions:empowered_diamatine_crystal_block` task), `projecte.snbt` (`actuallyadditions:empowered_restonia_crystal` tasks, one `count: 2L`), `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (quest titles), `kubejs/server_scripts/mods_recipes/masterfull_machinery/...`; [ForgeBase quest pages](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions).

## Worldgen, JEI and ProjectE

| Area | Pack value / change |
|---|---|
| **Overworld Black Quartz Ore** | Mod worldgen: 8 attempts/chunk, vein size 6, y −25..45 (trapezoid), stone/deepslate. Enabled (`blackQuartzGeneration = true`). |
| **Mining Dimension** (JAMD) | `overrides/config/jamd/mining.json` adds `actuallyadditions:black_quartz_ore` as an ore: size 6, 14 attempts per chunk, y −60..100 (trapezoid), replacing stone/deepslate |
| **Engineer houses** | `engineerHouseGeneration = true` adds `actuallyadditions:andrew_period_house` to the five vanilla village house pools: weight **10** in plains, snowy, savanna and taiga; weight **50** in desert. Built from the mod's `data/actuallyadditions/structures/andrew_period_house.nbt` with the white-lamp→coloured-lamp processor list. Detail below |
| **JEI** | `overrides/config/jei/blacklist.json` hides `actuallyadditions:crate_small` |
| **ProjectE pregenerated EMC** | `pregenerated_emc.json` gives 40 Actually Additions items EMC values — e.g. Black Quartz 264, Black Quartz Block 1,056, Iron Casing 1,304, Coal Generator 2,742, Atomic Reconstructor 2,584, Filter 1,032, Lens 272, Lens of the Miner 28,600, Ring 9,600, Tiny Coal 16, Tiny Charcoal 8, AIOTs (wooden 124, stone 47, iron 2,852, gold 22,564, diamond 90,148, netherite 270,958) and Ender Star 139,785. `custom_emc.json` adds none; no crystal, empowered crystal or other machine has a pre-generated EMC value |
| **Dungeon loot** | `villageAndDungeonLoot = true` — chest loot modifier active ([[Crops and Food]]) |
| **Botany Pots** | Canola, Flax and Rice crop entries added under `kubejs/data/botanypots/recipes/actuallysubtration/crop/` (note the folder spelling `actuallysubtration` in the pack) |

**Where the houses generate.** The mod adds the house to the global vanilla village template pools when the server starts, so every village in any dimension rolls for it. The Overworld generates no villages in Project Infinity: the pack's default world preset is `skyblockbuilder:skyblock`, SkyblockBuilder's Overworld chunk generator returns empty chunks, and its `skyblockbuilder/structures.json5` `generationStructures` allow-list contains only `minecraft:fortress` (the generator skips any structure not on that list). The villages that can carry an Engineer house are therefore in dimensions that use a vanilla `minecraft:noise` generator with village biomes (**My inference** from the generator and biome-source data):

- **Hunting Dimension** (`hunting_dimension_reforged:hunting_dimension`) — `minecraft:noise` generator with a multi_noise source of 53 Overworld biomes, including `plains`, `meadow`, `desert`, `savanna`, `snowy_plains` and `taiga`; all five village types are possible. Reached through the Hunting Dimension portal (Welcome quest "Hunting Dimension": 14 frames plus the Portal Igniter; jar recipes: 1 arrow → igniter, 8 oak logs + 1 igniter → 4 frames; right-click the frame with the igniter).
- **Lost City** (`lostcities:lostcity`) — `minecraft:noise` generator using the Overworld noise settings and Overworld multi_noise preset; all five village types are possible. Lost Cities' own `StructureAvoidance` checks for villages and keeps cities off them (`avoidVillages = true` is the mod default). Reached by eating a TelePastries **Lost City Cake** (pack recipe in `kubejs/server_scripts/misc.js`: `skeleton_skull, diamond_block, skeleton_skull` / `white_bed, cake, skeleton_skull` / `skeleton_skull, diamond_block, skeleton_skull`).
- **NuclearCraft Wasteland** (`nuclearcraft:wasteland`) — `minecraft:noise` generator whose multi_noise source has `minecraft:desert` alongside `nuclearcraft:wasteland`, so desert villages (`village_desert`) are possible in the desert patches. Enabled with `wasteland = true` in the pack's `NuclearCraft/world.toml`; reached through the Wasteland Portal block (Pressurizer: 32 Wasteland Earth → portal; Irradiator: coarse dirt → Wasteland Earth).

**Locating a village.** In Explorer's Compass use the **Structures** list (the Biomes list only searches biomes) and pick one of the five vanilla village entries: `Village Plains` (`minecraft:village_plains`), `Village Desert` (`minecraft:village_desert`), `Village Savanna` (`minecraft:village_savanna`), `Village Snowy` (`minecraft:village_snowy`) or `Village Taiga` (`minecraft:village_taiga`). A compass search scans the dimension the player is standing in, so stand in the Hunting Dimension, Lost City or Wasteland first; in the Wasteland only `Village Desert` can match. `Engineer` is not a compass entry (the house is a village house piece, not a structure), and other village-named structures — Cataclysm's Abandoned Village / Desert Occupied Village, Allthemodium's Piglin Village and NuclearCraft's Wasteland Village — use their own structures and pools, not the vanilla village house pools, so they cannot contain an Engineer house.

**Lamp chance and the house.** Against the vanilla 1.20.1 house-pool weights, the mod's addition gives the Engineer house about a 10–13% share of a house slot in the four weight-10 villages and about 41% in desert villages (**My inference** — added weight ÷ pool total including the mod's weight; other mods' additions to the pools are not counted). A village rolls several house slots, so a village can still have none. The 10×11×13 `andrew_period_house` has one `actuallyadditions:lamp_white` beside a `lamp_controller`; the `engineer_house` processor list turns that white lamp into one of the 15 non-white colours (6.25% per rule, lit) or leaves it white, so every house has exactly one lit `actuallyadditions:lamp_<colour>`. Breaking the lamp drops the lamp itself (`loot_tables/blocks/lamp_*.json`). The house also has 7 Tiny Torches, 6 Wood Casings, 2 Laser Relays, an Atomic Reconstructor, Crusher, Canola Press, Coffee Machine (the Engineer villager profession's job site), Fermenting Barrel and Coal Generator, a chest using the `actuallyadditions:engineer_house` loot table (4–7 rolls), a composter and a small crop plot of rice, flax, canola and coffee; the mod manual warns that the machines shatter when broken.

> [!info] Sourced
> Pack `overrides/config/jamd/mining.json`, `overrides/config/jei/blacklist.json`, `overrides/config/ProjectE/{pregenerated_emc,custom_emc}.json`; jar `data/actuallyadditions/worldgen/**` and `structures/andrew_period_house.nbt`; pack `kubejs/data/botanypots/recipes/actuallysubtration/crop/*.json`. The JAMD config snippet for black quartz was read from `ores[46]` in the JSON (size 6, count 14, height −60..100).
> Engineer houses: pack `overrides/config/actuallyadditions-common.toml`, `overrides/config/defaultworldtype/client-config.toml`, `overrides/config/skyblockbuilder/{dimensions,structures,world}.json5`, `overrides/config/NuclearCraft/world.toml`, `overrides/kubejs/server_scripts/misc.js`; jar `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` (`ActuallyVillages`, `ActuallyProcessorLists`, `data/actuallyadditions/structures/andrew_period_house.nbt`, `data/actuallyadditions/worldgen/processor_list/engineer_house.json`, `data/actuallyadditions/loot_tables/blocks/lamp_*.json`); `SkyblockBuilder-1.20.1-5.1.34.jar` (`SkyblockNoiseBasedChunkGenerator`); `hunting_dimension_reforged-1.0.0-forge-1.20.1-woods.jar` (dimension JSON, portal recipes); `lostcities-1.20-7.5.10.jar` (dimension JSON, `StructureAvoidance`, `Config.avoidVillages`); `NuclearCraft-1.20.1-1.2.40.jar` (wasteland dimension JSON, portal recipe); vanilla `client-1.20.1-20230612.114412-extra.jar` (`template_pool/village/*/houses.json`, `tags/worldgen/biome/has_structure/village_*.json`). Village finding: `Explorer-s-Compass-Enhance-1.20.1-forge-2.0.1.jar` (`CompassSearchPacket` searches `player.level()`, `StructureUtils` structure list and names, `assets/explorerscompass/lang/en_us.json`) and pack `overrides/config/explorerscompass-common.toml`.

## Version history relevant to this pack

- **1.2.14.20** (the jar in 0.0.53.3): village spawns configurable, vertical digger fixed, coffee can no longer be repaired, better worm compatibility, block-breaker loot calculations fixed — per mod changelog as quoted by [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions).
- **1.2.14.19**: atomic reconstructor can split enchanted books at a CF cost (the 155,000 FE recipe in [[Crystals and Lenses]]).
- Project Infinity 0.1 has shipped 1.2.14.20 since at least 0.0.52.0; 0.0.53.3 uses the same jar. ForgeBase's release table lists 29 pack releases containing the mod, all from 0.0.45.4 onward.

> [!info] Sourced
> [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) "What changed between versions" and "Version in each release" sections; jar `gradle.properties` (`mod_version=1.2.14.20`).

## Sources

> [!info] Sourced
> - Project Infinity 0.1 0.0.53.3 pack zip: <https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip> — `overrides/config/actuallyadditions-common.toml`, `overrides/config/jamd/mining.json`, `overrides/config/jei/blacklist.json`, `overrides/config/ProjectE/pregenerated_emc.json`, `overrides/config/ftbquests/quests/chapters/{masterful_machinery,projecte}.snbt`, `overrides/kubejs/server_scripts/**`, `overrides/kubejs/data/botanypots/recipes/actuallysubtration/crop/*.json`
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `recipes/**`, `worldgen/**`, `loot_modifiers/**`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13)
> - [ForgeBase — Actually Subtractions guide](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) and [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Actually Additions]] · [[Getting Started]] · [[Empowerer]] · [[Crystals and Lenses]] · [[Power Generation and Oil]] · [[Machines and Automation]] · [[Laser Relays]] · [[Phantomfaces]] · [[Tools and Gear]] · [[Crops and Food]] · [[In-game Manual]]
- [[Masterful Machinery]] · [[Crafting Core]] · [[Experience farms]]
- [[Home]]

Back to [[Home]].
