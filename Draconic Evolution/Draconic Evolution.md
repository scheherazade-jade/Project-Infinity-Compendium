---
type: mod
title: Draconic Evolution
summary: "Introduction to Draconic Evolution in Project Infinity 0.1: Draconium, Fusion Crafting, the Wyvern → Draconic → Chaotic ladder, Energy Cores, the Chaos Guardian and the pack's changes."
keywords:
  - draconic evolution
  - draconicevolution
  - draconium
  - draconium ore
  - fusion crafting
  - fusion crafting core
  - crafting injector
  - wyvern
  - draconic
  - chaotic
  - awakened draconium
  - energy core
  - reactor
  - chaos guardian
  - chaos shard
  - modules
  - dislocator
  - stabilized spawner
mod: Draconic Evolution
mod_version: 3.1.2.621
mod_id: draconicevolution
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/draconicevolution
  - endgame
---

# Draconic Evolution

> [!abstract] In one line
> Introduction to Draconic Evolution in Project Infinity 0.1: Draconium, Fusion Crafting, the Wyvern → Draconic → Chaotic ladder, Energy Cores, the Chaos Guardian and the pack's changes.

**Draconic Evolution** (`draconicevolution`, **3.1.2.621**, by brandon3055) is the pack's endgame tech mod. Its premise is the ore **Draconium**: mine it, refine it through **Fusion Crafting**, and climb four tiers of components — **Draconium → Wyvern → Draconic → Chaotic** — into modular armour and tools, an **Energy Core** that stores trillions of FE, teleporters, the Draconium Reactor, and the **Chaos Guardian** in The End, which guards the **Chaos Shard**. The mod's own jar ships no guidebook; the pack's in-game introduction is the FTB Quests chapter **Draconic Evolution** (60 quests, order 9). Three add-ons are installed alongside it ([[#Add-ons]]): Draconic Additions, PackagedDraconic and draconicfixes.

## On this page

- [[#At a glance]]
- [[#The progression ladder]]
- [[#Where Draconium comes from]]
- [[#Fusion Crafting]]
- [[#Energy storage and the reactor]]
- [[#The Chaos Guardian and other mobs]]
- [[#Equipment and other systems]]
- [[#Project Infinity changes]]
- [[#Add-ons]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | **Draconic Evolution 3.1.2.621** (`draconicevolution`), by brandon3055, for Minecraft 1.20.1 Forge |
| Pack version | Project Infinity 0.1 **0.0.53.3** |
| Add-ons in this pack | Draconic Additions **2.4.1.5**, PackagedDraconic **3.1.2.9**, draconicfixes **1.20.1-1.3.0** ([[#Add-ons]]) |
| In-game guide | No guidebook in the jar; the FTB Quests chapter `draconic_evolution` has **60 quests** (order 9) |
| Where else in this vault | [[Armor and weapon upgrades#Draconic Evolution]] (gear and modules) · [[Bosses#Chaos Guardian (Draconic Evolution)]] (the boss) · [[Mob spawners#Draconic Evolution Stabilized Spawner — not a survival build here]] |
| Config | `config/brandon3055/DraconicEvolution.cfg`; `config/draconicfixes-common.toml` |

> [!info] Sourced — identity, quest chapter and add-ons
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` → `META-INF/mods.toml` (`modId="draconicevolution"`, `version="3.1.2.621"`, `authors="brandon3055"`, CoFH "Don't Be a Jerk" License); no `patchouli_books`, guide or `.md` files in the jar's namelist. Pack → `config/ftbquests/quests/chapters/draconic_evolution.snbt` (`filename: "draconic_evolution"`, `order_index: 9`, 60 quest objects) and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.draconic_evolution.title = "Draconic Evolution"`). Add-ons from the local instance's `mods/` and each jar's `META-INF/mods.toml`: Draconic Additions 2.4.1.5 (FoxMcloud5655), PackagedDraconic 3.1.2.9 (TheLMiffy1111, "A PackagedAuto addon that adds Draconic Evolution fusion autocrafting"), draconicfixes 1.20.1-1.3.0 (Knozyy, unofficial fixes + Chaos Altar).

## The progression ladder

Four tiers, each built on the last. The display names use **Draconic**, but a number of the internal item ids still say `awakened`.

| Tier | Core item | Energy controller | Fusion injector |
|---|---|---|---|
| **Draconium** | Draconium Core (`draconium_core`) | — | Draconium Fusion Crafting Injector (`basic_crafting_injector`) |
| **Wyvern** | Wyvern Core (`wyvern_core`) | Wyvern Energy Controller (`wyvern_energy_core`) | Wyvern Fusion Crafting Injector (`wyvern_crafting_injector`) |
| **Draconic** | Draconic Core (`awakened_core`) | Draconic Energy Controller (`draconic_energy_core`) | Draconic Fusion Crafting Injector (`awakened_crafting_injector`) |
| **Chaotic** | Chaotic Core (`chaotic_core`) | Chaotic Energy Controller (`chaotic_energy_core`) | Chaotic Fusion Crafting Injector (`chaotic_crafting_injector`) |

> [!info] Sourced — names and ids
> `assets/draconicevolution/lang/en_us.json` in the 3.1.2.621 jar: `item.draconicevolution.awakened_core = Draconic Core`, `block.draconicevolution.awakened_crafting_injector = Draconic Fusion Crafting Injector`, `item.draconicevolution.awakened_draconium_ingot = Awakened Draconium Ingot`, etc. The tier names (`DRACONIUM`, `WYVERN`, `DRACONIC`, `CHAOTIC`) are the `tier` field of the jar's `draconicevolution:fusion_crafting` recipes.

The quest chapter walks the ladder in this order:

1. **Draconium Ingot** — smelted from Draconium Dust ([[#Where Draconium comes from]]).
2. **Draconium Core** — shaped from **4 Draconium Ingots, 4 Gold Ingots and 1 Diamond** (the jar's recipe; see the conflict callout below).
3. **Fusion Crafting Core** — **4 Lapis Blocks, 4 Diamonds and 1 Draconium Core**.
4. **Draconium Fusion Crafting Injector** — **2 Diamonds, 1 Draconium Core, 5 Stone and 1 Iron Block**.
5. **Wyvern tier** — a **Wyvern Core** is **4 Draconium Ingots, 4 Draconium Cores and 1 Nether Star**; craft the **Wyvern Energy Controller** (4 Draconium Ingots, 4 Redstone Blocks, 1 Draconium Core) and fuse the Wyvern injector (DRACONIUM tier, 32,000 energy: a Draconium injector plus 4 Diamonds, 2 Draconium Cores, 1 Wyvern Core and 1 Draconium Block).
6. **Awakened Draconium and the Draconic tier** — fusion makes **Awakened Draconium Blocks** (WYVERN tier, 50,000,000 energy: 4 Draconium Blocks, 6 Draconium Cores and 1 Dragon Heart → 4 Awakened Draconium Blocks). Those make the **Draconic Core** (`awakened_core`; WYVERN tier, 1,000,000 energy, from a Nether Star catalyst + 4 Wyvern Cores + 4 Awakened Draconium Ingots) and the **Draconic Fusion Crafting Injector** (WYVERN tier, 256,000 energy).
7. **Energy relay crystals** — Basic, Wyvern and Draconic Energy Relay, I/O and Wireless Crystals ([[#Energy storage and the reactor]]).
8. **Chaos Shards** — from the Chaos Crystal on a Chaos Island after the Chaos Guardian dies; Shards feed the **Chaotic Core** (DRACONIC tier, 100,000,000 energy: Large Chaos Fragment catalyst + 4 Awakened Draconium Ingots + 4 Draconic Cores + 4 Large Chaos Fragments) and the **Chaotic injector** (DRACONIC tier, 8,000,000 energy).

Then modules, the chestplate tiers and the Chaotic gear are covered in [[Armor and weapon upgrades#Draconic Evolution]].

> [!warning] Quest text vs jar recipe — Draconium Core
> The pack's quest text for the Draconium Core says it is "Crafted by infusing Draconium with gold and redstone". The jar's recipe `data/draconicevolution/recipes/components/draconium_core.json` is a shaped 3×3 recipe: `ABA / BCB / ABA` with **A = Draconium Ingot, B = Gold Ingot, C = Diamond** — no redstone. The jar recipe is what the game uses; the quest line is the conflicting source.

> [!info] Sourced — core and recipe details
> Jar `data/draconicevolution/recipes/components/{draconium_core,draconium_ingot_from_dust,awakened_draconium_ingot_from_dust}.json`; `recipes/machines/{crafting_core,basic_crafting_injector,wyvern_crafting_injector,awakened_crafting_injector,chaotic_crafting_injector}.json`; `recipes/components/{wyvern_core,awakened_core,chaotic_core,wyvern_energy_core,draconic_energy_core}.json`; `recipes/awakened_draconium_block.json` (catalyst 4 Draconium Blocks, 6 Draconium Cores, Dragon Heart, WYVERN, 50,000,000 → 4 Awakened Draconium Blocks). Quest text: `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.draconic_evolution.quest1`–`quest12`, `quest20` descriptions). Draconium Core recipe counts and the discrepancy: the jar recipe JSON vs `quest2.description1`.

## Where Draconium comes from

**Ore generation**

| Block | Dimension | Generation | Drops (no Silk Touch) |
|---|---|---|---|
| Draconium Ore / Deepslate Draconium Ore (`overworld_draconium_ore`, `deepslate_draconium_ore`) | Overworld | rarity 1 in 10 chunks, Y **−64 to −48**, vein size 8 — the bottom of the world | 2–4 Draconium Dust, Fortune bonus |
| Nether Draconium Ore (`nether_draconium_ore`) | Nether | rarity 1 in 30, Y **4 to 16**, vein size 32 | 2–4 Draconium Dust |
| Ender Draconium Ore (`end_draconium_ore`) | The End | 3 features per chunk, Y **0 to 70**, vein size 8 | 2–4 Draconium Dust |

- The biome modifiers add each feature to `#minecraft:is_overworld`, `#minecraft:is_nether` and `#minecraft:is_end` (`forge/biome_modifier/*_draconium_ore.json`). The Overworld ore replaces both stone and deepslate (`stone_ore_replaceables`, `deepslate_ore_replaceables`).
- All four ores drop **2–4 Draconium Dust** with a Fortune bonus (`uniform_bonus_count`, `bonusMultiplier` 1), or the block itself with Silk Touch.
- Smelting: **Draconium Dust → Draconium Ingot** (200 ticks, 0 XP); **`forge:ores/draconium` → Draconium Ingot** (200 ticks, 1.0 XP). 9 nuggets ↔ ingot; 9 ingots ↔ block.
- **Ender Dragon:** the DE config `dragonDustLootModifier = 64` makes the dragon drop **64 ±10 % Draconium Dust**; the pack's LootJS also adds a **1 %** chance of **2 Draconium Blocks**.

> [!info] Sourced — worldgen, loot and smelting
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `data/draconicevolution/worldgen/placed_feature/{overworld,nether,end}_draconium_ore.json` (`rarity_filter` 10/30, `count` 3, height ranges, `in_square`), `configured_feature/*_draconium_ore.json` (`size` 8/32/8, target tags), `forge/biome_modifier/{overworld,nether,end}_draconium_ore.json`, `loot_tables/blocks/{overworld,deepslate,nether,end}_draconium_ore.json` (uniform 2–4 `draconium_dust`, `apply_bonus` fortune `uniform_bonus_count` 1, silk-touch alternative), `recipes/components/draconium_ingot_from_dust.json` and `..._from_ore.json`, `recipes/{compress,decompress}/*.json`. Pack/instance: `config/brandon3055/DraconicEvolution.cfg` (`dragonDustLootModifier = 64` — "The amount dropped will be this number +/- 10%"); `kubejs/server_scripts/lootjs/lootjs_add.js` lines 31–36 (1 % × 2 Draconium Blocks).

## Fusion Crafting

Fusion Crafting is the mod's own recipe type (`draconicevolution:fusion_crafting`). Place a **Fusion Crafting Core** and put the **catalyst** on it, then place **Fusion Crafting Injectors** around it holding the ingredients.

- Every recipe JSON has a `catalyst`, `ingredients`, `result`, **`tier`** (`DRACONIUM`, `WYVERN`, `DRACONIC` or `CHAOTIC`) and **`total_energy`**.
- Pack config: injectors must be **2 to 16 blocks** from the core (`fusionInjectorMinDist = 2`, `fusionInjectorRange = 16`). The charge and craft phases are **300 / 220 / 140 / 60 ticks** (15 / 11 / 7 / 3 seconds) for Draconium / Wyvern / Draconic / Chaotic injector tiers — the craft time comes from the **lowest-tier injector** used.
- Injectors upgrade by fusion: Draconium → Wyvern (DRACONIUM, 32,000) → Draconic (WYVERN, 256,000) → Chaotic (DRACONIC, 8,000,000).
- The jar ships **39 fusion recipes**: **2 DRACONIUM, 12 WYVERN, 12 DRACONIC and 13 CHAOTIC**.
- The pack replaces the tier tool, weapon and chestpiece chain with **26 recipe files** under `kubejs/data/draconicevolution/recipes/tools/` that stage through `kubejs:<item>` dummy items; see [[#Project Infinity changes]] and [[Armor and weapon upgrades#Draconic Evolution]]. `kubejs/server_scripts/mods_recipes/draconic_evolution/add_fusion_crafting.js` adds two pack recipes: `kubejs:infinity_4` (DRACONIC, 128,000,000) and `allthemodium:unobtainium_ingot` (WYVERN, 50,000,000).

> [!info] Sourced — fusion mechanics
> Jar: all 39 `data/draconicevolution/recipes/**` files with `"type": "draconicevolution:fusion_crafting"` and their `tier`/`total_energy`; injector recipes in `recipes/machines/{wyvern,awakened,chaotic}_crafting_injector.json`. Pack/instance: `config/brandon3055/DraconicEvolution.cfg` (`fusionInjectorRange = 16`, `fusionInjectorMinDist = 2`, `fusionChargeTime` and `fusionCraftTime` = `300 220 140 60` — the comments say the tiers are Draconium, Wyvern, Draconic, Chaotic and craft time uses the lowest-tier injector); `kubejs/data/draconicevolution/recipes/tools/*.json` (26 files); `kubejs/server_scripts/mods_recipes/draconic_evolution/add_fusion_crafting.js`.

## Energy storage and the reactor

**The Energy Core** is a multiblock around a `draconicevolution:energy_core` block, built in **eight tiers** (the jar's `data/draconicevolution/multiblocks/energy_core_1.json` … `energy_core_8.json`). **Energy Core Stabilizers** guard it and **Energy Pylons** connect it to machines.

| Tier | Energy Core Stabilizers | FE storage (config `coreCapacity`) |
|---:|---:|---:|
| 1 | 4 | 45.5 million |
| 2 | 4 | 273 million |
| 3 | 4 | 1.64 billion |
| 4 | 4 | 9.88 billion |
| 5 | 36 | 59.3 billion |
| 6 | 36 | 356 billion |
| 7 | 36 | 2.14 trillion |
| 8 | 36 | ∞ (config `-1` = `BigInteger.MAX_VALUE` × `Long.MAX_VALUE`) |

- The quest text lists the build materials per tier too (e.g. Tier 8: 786 Draconium Blocks, 378 Awakened Draconium Blocks, 36 stabilizers).
- **Energy crystals** move power: Basic, Wyvern and Draconic **Energy Relay Crystals**, **Energy I/O Crystals** and **Wireless Energy Crystals** (the quests say relay crystals "beam millions of FE across your base instantly"). Wyvern and Draconic crystals are made by combining lower crystals (`*_relay_crystal_combine`).
- **Draconic Reactor:** the jar registers `reactor_core`, `reactor_injector`, `reactor_stabilizer` and the `reactor_prt_*` parts (Focus Ring, Inner/Outer Rotor, Rotor Assembly, Stabilizer Frame) with their recipes and a config block named `Reactor`. In this pack `reactorOutputMultiplier` and `reactorFuelUsageMultiplier` are 1.0, `reactorExplosionScale` is 1.0 and `disableLargeReactorBoom` is false. The FTB quest chapter has no reactor quest.

> [!info] Sourced
> `multiblocks/energy_core_{1..8}.json`; config `coreCapacity` list in `config/brandon3055/DraconicEvolution.cfg`; quest 22 text in `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (stabilizers, materials, FE storage); `assets/draconicevolution/lang/en_us.json` (crystal and reactor part names); `data/draconicevolution/recipes/machines/*` (crystal, core, reactor and pylon recipes); config `[Reactor]` values. ForgeBase's DE page describes the Energy Core GUI (Assemble Core, Activate, Tier Up/Down and Toggle Build Guide).

## The Chaos Guardian and other mobs

- **Chaos Guardian** (`draconicevolution:draconic_guardian`) — the boss-bar fight on a **Chaos Island** in [[The End]]. Stats, spawn sequence, Chaos Crystal and drops are on [[Bosses#Chaos Guardian (Draconic Evolution)]]. Two pack points: the quest tells you to **break the Chaos Crystal in the middle with a vanilla pickaxe** ("Dont use paxels. Dont use any modded tools."), and **draconicfixes** adds a **Chaos Altar** — when the Guardian dies an unbreakable altar appears; after breaking the crystal for its shards, right-click the altar with the configured cost (here `kubejs:infinity_2` × 4) to bring back the crystal and the Guardian. Its `guardianDrops` setting replaces DE's own Dragon Heart drop with `dragon_heart;1;0.33`, `small_chaos_frag;1-3;0.66` and `nether_star;16;0.75` (XP and the Chaos Crystal's 5 shards are unaffected).
- **Spawn eggs:** Draconic Evolution registers **no spawn egg items at all** — see [[Spawn eggs]].
- **Stabilized Spawner** (`draconicevolution:stabilized_spawner`): a tiered spawner that takes a Mob Soul or spawn egg; **no recipe in 0.0.53.3** makes it — see [[Mob spawners#Draconic Evolution Stabilized Spawner — not a survival build here]].
- **Hostile Neural Networks** loads a Chaos Guardian data model (`draconicevolution:draconic_guardian`, 2,000,000 FE/t) with no usable fabricator drops; the pack uses its Prediction in `kubejs:chaos_guardian_prediction` — see [[Hostile Neural Networks]] and [[LP per interval]].
- **Mob Grinder** (`draconicevolution:grinder`): the pack removes the jar recipe and adds its own 3×3 recipe in `misc.js`; config `grinderEnergyPerHeart = 80`, with a blacklist and `allowGrindingPlayers = false`.

> [!info] Sourced
> `config/draconicfixes-common.toml` (`chaosAltar.enabled = true`, `costItem = "kubejs:infinity_2"`, `costCount = 4`; `guardianDrops.drops = [...]`; the comments say it replaces DE's own Dragon Heart drop and leaves XP and the Crystal's shards alone); `draconicfixes-1.20.1-1.3.0.jar` `META-INF/mods.toml`; pack quest `quest16.description2`; jar `com/brandon3055/draconicevolution/init/DEContent.class` registers the two living entities (`ENTITY_DRACONIC_GUARDIAN`, `ENTITY_GUARDIAN_WITHER`) and the jar has 0 `*_spawn_egg` models; config `[Stabilized Spawner]` and `grinderEnergyPerHeart` / `grinderBlackList` / `allowGrindingPlayers`; pack `kubejs/server_scripts/misc.js` grinder recipe and `recipe_change/remove_recipes.js` line 125.

## Equipment and other systems

- **Armour, tools and modules:** Wyvern → Draconic → Chaotic **Chestpiece** (wearable in the chest slot or as a curio — quest 29 says all tiers can be worn as a curio alongside another armour set), sword, axe, pickaxe, shovel, hoe and bow, Draconic and Chaotic **Staff of Power**, four tiers of modules, and Wyvern, Draconic and Chaotic **Capacitors** (handheld batteries). The full chain, module list and energy costs are on [[Armor and weapon upgrades#Draconic Evolution]].
- **A chestpiece does nothing until it has at least an Energy Module** (quest text) — energy drives the shields and the other modules.
- **Gadgets and machines:** Dislocator and Advanced Dislocator (bind a point, teleport back; config `dislocatorBlinkRange = 32`, `dislocatorBlinksPerPearl = 4`, `dislocatorMaxFuel = 1024`, `dislocatorBlinkCooldown = 5`), Dislocator Pedestal and Dislocator Receptacle (portals built from Draconium Infused Obsidian; `portalMaxArea = 65536`, `portalMaxDistance = 256`), **Item Dislocator** (magnet) and **Awakened Item Dislocator**, **Celestial Manipulator** (time and weather control), **Potentiometer** (redstone output 1–15), **Rain Sensor**, **Entity Detector** and **Advanced Entity Detector**, **Draconium Chest**, **Disenchanter**, **Energy Transfuser**, **Fluid Gate**, **Flux Gate**, **Generator**, **Particle Generator**, **Information Tablet**, **Crystal Binder** and **Draconium Infused Obsidian**.

> [!info] Sourced
> `assets/draconicevolution/lang/en_us.json` for block and item names; jar recipes in `data/draconicevolution/recipes/{tools,machines}/*`; config `dislocator*` and `portalMax*` values; quest texts `quest52`–`quest60` (Dislocator, magnets, portal, Celestial Manipulator, Potentiometer, Rain Sensor); `quest29` (curio), `quest32` (Wyvern gear), `quest41` (Draconic), `quest46` (Chaotic), `quest33` (necklace curio warning).

## Project Infinity changes

| Area | What the pack changes |
|---|---|
| Tool, weapon and chestpiece recipes | **26 files** under `kubejs/data/draconicevolution/recipes/tools/` (chaotic, draconic and wyvern axe/bow/capacitor/chestpiece/hoe/pickaxe/shovel/sword, plus draconic and chaotic staff) rewrite the fusion chain to produce `kubejs:<item>` dummy items; `kubejs/server_scripts/mods_recipes/draconic_evolution/add_kubejs.js` adds a shapeless swap in both directions between each `kubejs:<item>` dummy and the real `draconicevolution:<item>` |
| Removed recipe outputs | `kubejs/server_scripts/recipe_change/remove_recipes.js`: `draconicevolution:grinder`, `draconic_staff`, `chaotic_staff`, `wyvern_chestpiece`, `draconic_chestpiece`, `chaotic_chestpiece`; by id: `draconicevolution:modules/item_draconic_flight`, `draconicevolution:tools/chaotic_staff_alt` |
| New pack recipes | `kubejs/server_scripts/misc.js`: a 3×3 recipe for `draconicevolution:grinder` and one for `draconicevolution:item_draconic_flight`; `add_fusion_crafting.js`: `kubejs:infinity_4` and `allthemodium:unobtainium_ingot` as fusion recipes |
| Dragon Heart | `kubejs/server_scripts/kubejs_materials.js` adds shapeless `draconicevolution:dragon_heart` from `kubejs:left_dragon_heart` + `kubejs:right_dragon_heart`; both halves are Ender Dragon fabricator drops in `kubejs/data/hostilenetworks/data_models/ender_dragon.json`, and draconicfixes adds a 33 % Heart drop to the Chaos Guardian |
| Draconic Additions | The pack removes many Draconic Additions recipes (`remove_recipes.js`: `chaos_infuser`, `chaos_liquifier`, `chaos_extractor`, `chaos_crystalizer`, `chaos_container`, `item_chaos_injector`, the two tick accelerators, the three chaos holders, the harnesses, the three necklaces) and `add_kubejs.js` writes a kubejs necklace chain that ends in a shapeless swap to the real `draconicadditions:*_necklace` |
| Config | `config/brandon3055/DraconicEvolution.cfg` — see the table below; `config/draconicfixes-common.toml` holds the Chaos Altar cost and guardian drops |

**Config values worth knowing**

| Setting | Value | Effect |
|---|---|---|
| `fusionInjectorRange` / `fusionInjectorMinDist` | 16 / 2 blocks | How far from the core injectors can be |
| `fusionChargeTime` / `fusionCraftTime` | 300, 220, 140, 60 ticks | Draconium / Wyvern / Draconic / Chaotic injector tiers |
| `coreCapacity` | `45500000 … 2140000000000, -1` | Energy Core tier 1–8 storage; tier 8 `-1` = `BigInteger.MAX_VALUE` × `Long.MAX_VALUE` |
| `chaosIslandSeparation`, `chaosIslandSize`, `chaosIslandYPosition`, `enableGeneration` | 10000, 160, 80, true | Chaos Island grid: one every 10,000 blocks, radius 160, crystal at Y 80 |
| `guardianHealth`, `guardianShield`, `guardianCrystalShield`, `guardianCrystalUnstableWindow` | `-99` | The `-99` marker means the mod's internal defaults apply (1000, 16000, 512, 200) |
| `chaosDropCount` | 5 | Chaos Shards from the Chaos Crystal |
| `chaoticBypassCrystalShield` | true | Chaotic weapons can destabilise Guardian Crystal shields |
| `dragonDustLootModifier` | 64 | Ender Dragon drops 64 ±10 % Draconium Dust |
| `dragonEggSpawnOverride` | true | The dragon egg spawns on every kill, not just the first |
| `useToolTierTags` | false | Draconic and Chaotic tools are not limited to the Netherite harvest level |
| `armorSpeedLimit`, `enableElytraFlight`, `enableCreativeFlight` | 16.0, true, true | Modular armour speed cap (+1600 %), elytra and creative flight |
| `dislocatorBlinkRange`, `dislocatorBlinksPerPearl`, `dislocatorMaxFuel`, `dislocatorBlinkCooldown` | 32, 4, 1024, 5 ticks | Advanced Dislocator |
| `portalMaxArea`, `portalMaxDistance` | 65536, 256 | Dislocator portal limits |
| `grinderEnergyPerHeart` | 80 | Mob Grinder energy per entity health point |
| `soulDropChance`, `passiveSoulDropChance`, `allowBossSouls` | 1000, 800, false | Reaper Mob Soul chance: 1/1000 hostile, 1/800 passive; no boss souls |
| `spawnerDelays` | 200 800, 100 400, 50 200, 25 100 | Stabilized Spawner min/max delay ticks per tier |
| `reactorOutputMultiplier`, `reactorFuelUsageMultiplier`, `reactorExplosionScale`, `disableLargeReactorBoom` | 1.0, 1.0, 1.0, false | Draconic Reactor is at default output, fuel and explosion |

> [!info] Sourced — pack files
> Local 0.0.53.3 instance: `kubejs/data/draconicevolution/recipes/tools/` (26 files); `kubejs/server_scripts/mods_recipes/draconic_evolution/{add_kubejs,add_fusion_crafting}.js`; `kubejs/server_scripts/misc.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/server_scripts/kubejs_materials.js` (lines 422–425); `kubejs/data/hostilenetworks/data_models/ender_dragon.json`; `config/brandon3055/DraconicEvolution.cfg`; `config/draconicfixes-common.toml`; `config/ftbquests/quests/chapters/draconic_evolution.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Add-ons

| Add-on | Version | Mod id | What it brings |
|---|---|---|---|
| **Draconic Additions** | 2.4.1.5 | `draconicadditions` | Inert → Infused Potato armour ([[Armor and weapon upgrades#Draconic Additions]]); Wyvern, Draconic and Chaotic Necklaces and Harnesses; `hermal` ([[Foods]]); chaos items and machines (`chaos_infuser`, `chaos_liquifier`, `chaos_extractor`, `chaos_crystalizer`, `chaos_container`, `item_chaos_injector`, the tick accelerators and chaos holders). The pack removes most of their recipes. |
| **PackagedDraconic** | 3.1.2.9 | `packageddraconic` | "A PackagedAuto addon that adds Draconic Evolution fusion autocrafting" |
| **draconicfixes** | 1.20.1-1.3.0 | `draconicfixes` | Unofficial fixes for DE 1.20.1 and the Chaos Altar ([[#The Chaos Guardian and other mobs]]); config `config/draconicfixes-common.toml` |

> [!info] Sourced — add-ons
> Each add-on jar's `META-INF/mods.toml` in the 0.0.53.3 instance's `mods/` folder; `assets/draconicadditions/lang/en_us.json` for the Draconic Additions item and block names; `config/draconicfixes-common.toml`; `kubejs/server_scripts/recipe_change/remove_recipes.js` (Draconic Additions lines 143–153, 339–341, 418–420) and `kubejs/server_scripts/mods_recipes/draconic_evolution/add_kubejs.js`.

## Sources

> [!info] Sourced — note-level
> All counts and values come from the local 0.0.53.3 Prism instance (the 0.0.53.3 pack's jars, configs, KubeJS and quest chapter), read 23 Dec 2026. No Fusion Crafting, Energy Core, reactor or boss was run in game for this note; arithmetic is marked **My inference**.

| Source | Supports |
|---|---|
| `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` (local 0.0.53.3 instance) | Identity, item and block names, recipes, worldgen, loot, multiblocks, fusion tiers |
| Add-on jars: `Draconic-Additions-1.20.1-2.4.1.5-universal.jar`, `PackagedDraconic-1.20.1-3.1.2.9.jar`, `draconicfixes-1.20.1-1.3.0.jar` | Add-on versions and descriptions, Draconic Additions item names |
| Pack files: `config/brandon3055/DraconicEvolution.cfg`, `config/draconicfixes-common.toml`, `config/ftbquests/quests/chapters/draconic_evolution.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json`, `kubejs/server_scripts/**`, `kubejs/data/draconicevolution/recipes/tools/*.json`, `kubejs/data/hostilenetworks/data_models/ender_dragon.json` | Progression, config values, pack recipe changes, Chaos Altar, Dragon Heart |
| [Draconic Evolution README, branch `1.20`](https://github.com/Draconic-Inc/Draconic-Evolution/blob/1.20/README.md) | The mod's own premise paragraph |
| [ForgeBase — Draconic Evolution](https://forgebase.johnhalls.com/projectinfinity/mods/draconic-evolution) | Fan overview; Energy Core GUI description (not official) |
| Full list: [[Sources#Draconic Evolution]] | Every file and class read |

## Related

- [[Armor and weapon upgrades#Draconic Evolution]] — the tier chain, modules, Staff of Power and costs
- [[Bosses#Chaos Guardian (Draconic Evolution)]] — Chaos Island, boss fight, rewards
- [[Mob spawners#Draconic Evolution Stabilized Spawner — not a survival build here]]
- [[Hostile Neural Networks]] · [[LP per interval]] — the Chaos Guardian data model
- [[The End]] · [[Spawn eggs]] · [[Foods]]
- [[Home]]

Back to [[Home]].
