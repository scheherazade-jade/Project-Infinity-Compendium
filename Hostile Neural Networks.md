---
type: reference
title: Hostile Neural Networks
summary: "HNN kill simulator: Data Model, Simulation Chamber, Loot Fabricator, Predictions and 65 mob data models."
keywords:
  - hostile neural networks
  - hnn
  - data model
  - prediction
  - simulation chamber
  - loot fabricator
  - mob drops
mod: Hostile Neural Networks
mod_version: 5.3.3
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/hostile-neural-networks
  - mobs
  - automation
---

# Hostile Neural Networks

> [!abstract] In one line
> HNN kill simulator: Data Model, Simulation Chamber, Loot Fabricator, Predictions and 65 mob data models.

**Hostile Neural Networks** (HNN, `hostilenetworks`, version 5.3.3) is a kill simulator. A **Data Model** records data from kills and simulations; the **Simulation Chamber** turns data and a **Prediction Matrix** into **Predictions**; the **Loot Fabricator** turns a model-bound Prediction into the mob's drops without spawning anything. In Project Infinity 0.1 it is the upstream mod for [[Sanguine Neural Networks]], which turns a trained model into LP in a Blood Altar.

| Fact | Value |
|---|---|
| Mod | **Hostile Neural Networks 5.3.3** (`hostilenetworks`) |
| Blocks | **Simulation Chamber** (`hostilenetworks:sim_chamber`) · **Loot Fabricator** (`hostilenetworks:loot_fabricator`) |
| Items | **Model Framework** (`hostilenetworks:blank_data_model`) → **Data Model** (`hostilenetworks:data_model`) · **Deep Learner** (`hostilenetworks:deep_learner`) · **Prediction Matrix** (`hostilenetworks:prediction_matrix`) · four **Generalized Predictions** (`overworld_prediction`, `nether_prediction`, `end_prediction`, `twilight_prediction`) · model-bound **Prediction** (`hostilenetworks:prediction`) |
| Data-model files | **78** — 67 in the HNN jar and 40 in the pack (29 overrides + 11 pack-only additions) |
| Models loaded in 0.0.53.3 | **65** — the game log confirms it: *Registered 65 data_models.* (23 Dec 2026 12:55:04); 35 from the jar, 30 from the pack; **63** of them also have a [[Sanguine Neural Networks]] blood recipe, **2** do not |
| Models not loaded | **13** — their `forge:mod_loaded` condition names a mod not installed; listed under [[#Models that do not load]] |
| Prediction ranking | Every mob that makes LP, ranked least to most, is on [[LP per interval]] |
| Verified in a running world? | **No** — read from `HostileNeuralNetworks-1.20.1-5.3.3.jar`, the 0.0.53.3 instance and the mod source |

> [!info] Sourced — counts and files
> `HostileNeuralNetworks-1.20.1-5.3.3.jar` (mods.toml `version="5.3.3"`) holds 67 `data/hostilenetworks/data_models/*.json` files and five `model_tiers/*.json`. The 0.0.53.3 instance's `kubejs/data/hostilenetworks/data_models/` holds 40 more files: 29 share a path with a jar file (override it) and 11 are new. Union by path = **78**; after evaluating each file's `conditions`, **65** should load — and the running game confirms the count: `logs/latest.log`, 23 Dec 2026 12:55:04, a client synced from the server, logs `[hostilenetworks/]: Registered 65 data_models.` and `Registered 5 model_tiers.` The 0.0.53.3 `mods/` folder has no `artifacts`, `reliquary` or `ars_nouveau` jar (`modlist.html` and the `logs/latest.log` mod list agree), which is why the 13 files below do not load. The jar's data models are under [`src/main/resources/data/hostilenetworks/data_models`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/data_models) and its tier files under [`src/main/resources/data/hostilenetworks/model_tiers`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/model_tiers) on the mod's `1.20` branch.

## On this page

- [[#How a model works]]
- [[#Simulation Chamber]]
- [[#Loot Fabricator]]
- [[#Prediction items]]
- [[#Data models]]
- [[#Pack configuration]]
- [[#Sources]]
- [[#Related]]

## How a model works

1. **Build the model.** Right-click a mob with a **Model Framework** (`hostilenetworks:blank_data_model`). If HNN has a data model whose `entity` field is exactly that mob (variants do not count here — see [[#Variants]]), the Framework becomes that mob's **Data Model**; otherwise the game says *"No known models exist for this specimen."* (`Right Click To Attune = true` in this pack.)
2. **Collect data.** Each model tracks an integer amount of data from 0 upward. Its tier is the highest threshold it has reached, and every tier changes the **data per kill** and the **simulation accuracy**:

| Tier | Data required (default) | Data per kill (default) | Simulation success (accuracy) |
|---|---:|---:|---:|
| Faulty | 0 | 1 | 0 % |
| Basic | 6 | 4 | 5 % |
| Advanced | 54 | 10 | 22 % |
| Superior | 354 | 18 | 65 % |
| Self Aware | 1254 | 0 | 99.5 % |

- **Kills add data.** A matching kill adds the model's `data_per_kill` for the model's **current tier** to every matching model inside a **Deep Learner** held in the inventory, off-hand or Curios slot; a Deep Learner holds four models. Variants listed for the model count as that mob (`Killing Upgrades Model = true`).
- **Simulations add 1 data.** Each completed Simulation Chamber cycle adds **+1 data** while the model is below Self Aware (`Sim Chamber Upgrades Model = 1`).
- **Accuracy is continuous.** With `Continuous Accuracy = true` the success chance rises linearly from the current tier's accuracy toward the next tier's as data climbs; at Self Aware it is fixed at **99.5 %**.
- **Per-model overrides.** A model file can set its own `tier_data` (the four thresholds after Faulty's 0) and `data_per_kill` (the four values for Faulty → Superior; Self Aware's value is always appended as 0). **19** loaded models change the thresholds and **2** change data per kill — every value is in the [[#Model table]] below.

> [!info] Sourced — tiers, accuracy and overrides
> [`ModelTier.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/ModelTier.java) (enum defaults and `getByData`), the five [`model_tiers/*.json`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/model_tiers) files in the jar, [`DataModel.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/DataModel.java) (codec defaults and the 4-value `tier_data` / `data_per_kill` arrays), [`CachedModel.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/CachedModel.java) (`getAccuracy` interpolation), and [`HostileEvents.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/HostileEvents.java) (`modelAttunement`, `kill`, `updateModels`). The pack does not override `model_tiers`: the values match the jar.

## Simulation Chamber

The **Simulation Chamber** (`hostilenetworks:sim_chamber`) has four item slots — model, input, base-drop output, Prediction output. Its energy buffer is **2,000,000 FE**.

- **Starting a simulation** needs the model's input in slot 1 (every model in this pack uses `hostilenetworks:prediction_matrix`, count 1), room for the outputs, and at least `sim_cost` FE stored. Starting consumes **1 input item** and rolls `predictionSuccess` once: the roll passes when `random <= accuracy`. The timer is set to **300 ticks** (15 s at 20 TPS).
- **Running** costs the model's **`sim_cost` FE/t**. If energy drops below `sim_cost` mid-cycle, the timer pauses (`ENERGY_MID_CYCLE`) and nothing is lost.
- **Finishing** (the timer reaches 0) adds:
  - **1 base drop** — the model's Generalized Prediction (`base_drop`), always;
  - **1 model-bound Prediction** (`hostilenetworks:prediction` carrying this model's id) if the roll passed;
  - **+1 data** to the model while it is below Self Aware.
- **A Faulty model cannot simulate** — the Chamber reports *"Insufficient data in model / please insert a basic model or better"* and stays at runtime 0. Train it to Basic with kills first: a Faulty model will not start a simulation.

> [!info] Sourced — Simulation Chamber
> [`SimChamberTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/SimChamberTileEntity.java) (`serverTick`, `canStartSimulation`, `hasPowerFor`); `sim_cost` is documented there as *"FE cost per-tick to run this model in the simulation chamber"*. The 300-tick timer, the 1-input shrink at start, the accuracy roll and the three completion outputs are in the same `serverTick`. Energy cap from `config/hostilenetworks.cfg`.
>
> **My inference:** the finishing tick returns before the per-tick `sim_cost` deduction, so one 300-tick cycle is charged **299 × `sim_cost`** FE. The buffer holds `2,000,000 ÷ sim_cost` ticks of run time (e.g. **1 tick** for the Chaos Guardian's 2,000,000 FE/t, so its buffer must be topped up every tick to finish a cycle).

## Loot Fabricator

The **Loot Fabricator** (`hostilenetworks:loot_fabricator`) has one input slot, which takes **model-bound Predictions** (`hostilenetworks:prediction` with a `data_model` id in its NBT), and 16 output slots; its energy buffer is **1,000,000 FE**. You choose one of that model's `fabricator_drops` as the selected output.

- Each output costs **60 ticks × 256 FE/t = 15,360 FE** (My inference: 60 × 256) and consumes **1 Prediction**. The output is the drop entry as written in the model file — its `count` is part of the stack, so one Prediction gives the whole listed count at once.
- A model with no usable drop cannot fabricate (see the Chaos Guardian note under [[#Predictions and fabricator drops]]).
- The pack's `Loot Fab Power Cost` is **256 FE/t** (the mod default).

> [!info] Sourced — Loot Fabricator
> [`LootFabTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/LootFabTileEntity.java) (`serverTick`: `runtime >= 60`, one energy tick = `fabPowerCost`, shrink input by 1 on output); `config/hostilenetworks.cfg` (`Loot Fab Power Cost = 256`, `Loot Fab Power Cap = 1000000`).

## Prediction items

| Item | What it is | How it is made | What it is for |
|---|---|---|---|
| **Prediction Matrix** (`hostilenetworks:prediction_matrix`) | The simulation input | Crafted: 4 glass panes, 1 iron ingot, 1 clay ball, 1 gold ingot → **16** | 1 consumed at the start of every simulation, for every model |
| **Generalized Overworld Prediction** (`hostilenetworks:overworld_prediction`) | Base prediction for the Overworld group | 1 per completed simulation of any model whose `base_drop` is `overworld_prediction` | HNN living-matter recipes (e.g. + porkchop → 16 rotten flesh) |
| **Generalized Nether Prediction** (`hostilenetworks:nether_prediction`) | Base prediction for the Nether group | 1 per completed simulation | HNN living-matter recipes; 4 + end stone → 1 Generalized Ender Prediction |
| **Generalized Ender Prediction** (`hostilenetworks:end_prediction`) | Base prediction for the End group | 1 per completed simulation | HNN living-matter recipes (e.g. + emerald + snowball + slime ball → ender pearl) |
| **Generalized Twilight Prediction** (`hostilenetworks:twilight_prediction`) | Base prediction for the Twilight Forest group | 1 per completed simulation | HNN living-matter recipes (e.g. + feather → 4 raven feathers) |
| **Model-bound Prediction** (`hostilenetworks:prediction`) | "`<Mob>` Prediction"; stores `data_model:{id:"hostilenetworks:..."}` | 1 per simulation whose accuracy roll passed (the roll uses the model's accuracy at the start of that cycle) | The Loot Fabricator's input (one Prediction → one chosen fabricator drop); the pack names specific predictions in endgame recipes (e.g. `kubejs:chaos_guardian_prediction`) |

> [!info] Sourced — prediction items
> Lang keys and recipes in `HostileNeuralNetworks-1.20.1-5.3.3.jar` (`assets/hostilenetworks/lang/en_us.json`, `data/hostilenetworks/recipes/prediction_matrix.json`, `data/hostilenetworks/recipes/living_matter/**`); `DataModel.getPredictionDrop()` and `DataModelCodec` in [`DataModel.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/DataModel.java); completion outputs in [`SimChamberTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/SimChamberTileEntity.java); pack recipe `kubejs/server_scripts/kubejs_materials.js` (Chaos Guardian prediction → `kubejs:chaos_guardian_prediction`).

## Data models

Every data model that **loads in Project Infinity 0.1** — 65 mobs, sorted by display name. The 13 files that do not load are at [[#Models that do not load]].

**Column key**

- **Source** — `HNN` = the jar's file is the one read; `Pack` = a pack-only file in `kubejs/data/hostilenetworks/data_models/`; `Pack override` = the pack file replaces the jar file of the same path.
- **Sim cost** — `sim_cost`, in **FE/t** while a Simulation Chamber cycle runs (see [[#Simulation Chamber]]).
- **Tier data** — data needed to reach **Basic / Advanced / Superior / Self Aware** (Faulty is always 0). The default is `6 / 54 / 354 / 1254`.
- **Data per kill** — data added per kill at **Faulty / Basic / Advanced / Superior** (Self Aware is always 0). The default is `1 / 4 / 10 / 18`.
- **General prediction** — the model's `base_drop`: one **Generalized** prediction of that world, produced on **every completed simulation** (all 65 are ×1).
- Every model's input is **1 × Prediction Matrix**; every model's own prediction is **`hostilenetworks:prediction` bound to that model**, produced only when the accuracy roll passes.

### Model table

| Mob | Entity ID | Source | Sim cost (FE/t) | Tier data (B / A / S / SA) | Data per kill (F / B / A / S) | General prediction |
|---|---|---:|---:|---|---|---|
| **Alpha Yeti** | `twilightforest:alpha_yeti` | Pack override | 4,096 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Ancient Remnant** | `cataclysm:ancient_remnant` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Basalz** | `thermal:basalz` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Blaze** | `minecraft:blaze` | Pack override | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Blitz** | `thermal:blitz` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Blizz** | `thermal:blizz` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Block and Chain Goblin** | `twilightforest:blockchain_goblin` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Chaos Guardian** | `draconicevolution:draconic_guardian` | Pack | 2,000,000 | 1 / 12500 / 25000 / 32767 | 1 / 1000 / 1000 / 1000 | Generalized Ender Prediction |
| **Chicken** | `minecraft:chicken` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Cod** | `minecraft:cod` | Pack override | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Cow** | `minecraft:cow` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Creeper** | `minecraft:creeper` | Pack override | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Death Tome** | `twilightforest:death_tome` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Deer** | `twilightforest:deer` | HNN | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Drowned** | `minecraft:drowned` | HNN | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Elder Guardian** | `minecraft:elder_guardian` | HNN | 1,024 | 6 / 54 / 354 / 1254 | 3 / 12 / 30 / 45 | Generalized Overworld Prediction |
| **Ender Dragon** | `minecraft:ender_dragon` | Pack override | 4,096 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Ender Golem** | `cataclysm:ender_golem` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Enderman** | `minecraft:enderman` | Pack override | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Evoker** | `minecraft:evoker` | HNN | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Ghast** | `minecraft:ghast` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Giant Miner** | `twilightforest:giant_miner` | HNN | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Glow Squid** | `minecraft:glow_squid` | HNN | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Guardian** | `minecraft:guardian` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Guardian of Gaia** | `botania:doppleganger` | Pack | 16,384 | 4 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Hoglin** | `minecraft:hoglin` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Hydra** | `twilightforest:hydra` | Pack override | 2,560 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Iron Golem** | `minecraft:iron_golem` | HNN | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Knight Phantom** | `twilightforest:knight_phantom` | Pack | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Lich** | `twilightforest:lich` | Pack override | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Magma Cube** | `minecraft:magma_cube` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Maledictus** | `cataclysm:maledictus` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Minoshroom** | `twilightforest:minoshroom` | Pack override | 2,560 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Minotaur** | `twilightforest:minotaur` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Mooshroom** | `minecraft:mooshroom` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Naga** | `twilightforest:naga` | Pack override | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Nether Gauntlet** | `bosses_of_mass_destruction:gauntlet` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Night Lich** | `bosses_of_mass_destruction:lich` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Obsidilith** | `bosses_of_mass_destruction:obsidilith` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Phantom** | `minecraft:phantom` | HNN | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Pig** | `minecraft:pig` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Piglich** | `allthemodium:piglich` | Pack override | 16,384 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Polar Bear** | `minecraft:polar_bear` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Rabbit** | `minecraft:rabbit` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Redcap** | `twilightforest:redcap` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Sheep** | `minecraft:sheep` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Shulker** | `minecraft:shulker` | Pack override | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Skeleton** | `minecraft:skeleton` | Pack override | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Skeleton Druid** | `twilightforest:skeleton_druid` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Slime** | `minecraft:slime` | HNN | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Snow Golem** | `minecraft:snow_golem` | HNN | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Snow Queen** | `twilightforest:snow_queen` | Pack override | 4,096 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Spider** | `minecraft:spider` | HNN | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Squid** | `minecraft:squid` | HNN | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **The Harbinger** | `cataclysm:the_harbinger` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Troll** | `twilightforest:troll` | HNN | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Ur-Ghast** | `twilightforest:ur_ghast` | Pack override | 8,192 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction |
| **Vindicator** | `minecraft:vindicator` | HNN | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Void Blossom** | `bosses_of_mass_destruction:void_blossom` | Pack | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Warden** | `minecraft:warden` | Pack override | 2,560 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Witch** | `minecraft:witch` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Wither** | `minecraft:wither` | Pack override | 2,560 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Ender Prediction |
| **Wither Skeleton** | `minecraft:wither_skeleton` | Pack override | 768 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |
| **Zombie** | `minecraft:zombie` | Pack override | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Overworld Prediction |
| **Zombified Piglin** | `minecraft:zombified_piglin` | HNN | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Nether Prediction |

### Predictions and fabricator drops

For each model: the **General prediction** its Simulation Chamber produces on every completed cycle, and the **fabricator drops** one model-bound Prediction can make in the Loot Fabricator (60 ticks × 256 FE/t = 15,360 FE per output; the count is the whole stack that one Prediction produces). Item names come from the installed mods' `en_us.json`; the id in backticks is the exact item id.

| Mob | Entity ID | General prediction (per completed simulation) | Fabricator drops (per model-bound Prediction) |
|---|---|---|---|
| **Alpha Yeti** | `twilightforest:alpha_yeti` | Generalized Twilight Prediction ×1 | Ice Bomb ×32 (`twilightforest:ice_bomb`)<br>Alpha Yeti Trophy ×4 (`twilightforest:alpha_yeti_trophy`)<br>Alpha Yeti Fur ×16 (`twilightforest:alpha_yeti_fur`)<br>Arcmetal Ingot ×4 (`kubejs:arcmetal_ingot`) |
| **Ancient Remnant** | `cataclysm:ancient_remnant` | Generalized Overworld Prediction ×1 | Ancient Metal Ingot ×4 (`cataclysm:ancient_metal_ingot`)<br>Necklace of the desert ×1 (`cataclysm:necklace_of_the_desert`) |
| **Basalz** | `thermal:basalz` | Generalized Overworld Prediction ×1 | Basalz Rod ×16 (`thermal:basalz_rod`) |
| **Blaze** | `minecraft:blaze` | Generalized Nether Prediction ×1 | Blaze Rod ×16 (`minecraft:blaze_rod`)<br>Blaze Shard ×2 (`igleelib:blaze_shard`)<br>Blaze Heart ×4 (`kubejs:blaze_heart`) |
| **Blitz** | `thermal:blitz` | Generalized Overworld Prediction ×1 | Blitz Rod ×16 (`thermal:blitz_rod`) |
| **Blizz** | `thermal:blizz` | Generalized Overworld Prediction ×1 | Blizz Rod ×16 (`thermal:blizz_rod`) |
| **Block and Chain Goblin** | `twilightforest:blockchain_goblin` | Generalized Twilight Prediction ×1 | Armor Shard ×16 (`twilightforest:armor_shard`) |
| **Chaos Guardian** | `draconicevolution:draconic_guardian` | Generalized Ender Prediction ×1 | — (only `minecraft:air` in the file) |
| **Chicken** | `minecraft:chicken` | Generalized Overworld Prediction ×1 | Raw Chicken ×32 (`minecraft:chicken`)<br>Feather ×24 (`minecraft:feather`) |
| **Cod** | `minecraft:cod` | Generalized Overworld Prediction ×1 | Raw Cod ×32 (`minecraft:cod`)<br>Bone Meal ×2 (`minecraft:bone_meal`) |
| **Cow** | `minecraft:cow` | Generalized Overworld Prediction ×1 | Raw Beef ×32 (`minecraft:beef`)<br>Leather ×24 (`minecraft:leather`) |
| **Creeper** | `minecraft:creeper` | Generalized Overworld Prediction ×1 | Gunpowder ×32 (`minecraft:gunpowder`)<br>Creeper Head ×4 (`minecraft:creeper_head`)<br>Creeper Heart ×4 (`kubejs:creeper_heart`) |
| **Death Tome** | `twilightforest:death_tome` | Generalized Twilight Prediction ×1 | Paper ×32 (`minecraft:paper`)<br>Book ×16 (`minecraft:book`)<br>Book and Quill ×4 (`minecraft:writable_book`)<br>Magic Map Focus ×1 (`twilightforest:magic_map_focus`) |
| **Deer** | `twilightforest:deer` | Generalized Twilight Prediction ×1 | Raw Venison ×32 (`twilightforest:raw_venison`)<br>Leather ×24 (`minecraft:leather`) |
| **Drowned** | `minecraft:drowned` | Generalized Overworld Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Copper Ingot ×8 (`minecraft:copper_ingot`) |
| **Elder Guardian** | `minecraft:elder_guardian` | Generalized Overworld Prediction ×1 | Raw Cod ×16 (`minecraft:cod`)<br>Raw Salmon ×2 (`minecraft:salmon`)<br>Pufferfish ×2 (`minecraft:pufferfish`)<br>Tropical Fish ×2 (`minecraft:tropical_fish`)<br>Prismarine Crystals ×8 (`minecraft:prismarine_crystals`)<br>Prismarine Shard ×24 (`minecraft:prismarine_shard`)<br>Wet Sponge ×32 (`minecraft:wet_sponge`) |
| **Ender Dragon** | `minecraft:ender_dragon` | Generalized Ender Prediction ×1 | Dragon's Breath ×16 (`minecraft:dragon_breath`)<br>Dragon Egg ×1 (`minecraft:dragon_egg`)<br>Left Dragon Heart ×1 (`kubejs:left_dragon_heart`)<br>Right Dragon Heart ×1 (`kubejs:right_dragon_heart`)<br>Miniature Green Heart ×1 (`bhc:green_heart`) |
| **Ender Golem** | `cataclysm:ender_golem` | Generalized Ender Prediction ×1 | Enderite Ingot ×4 (`cataclysm:enderite_ingot`)<br>Void Core ×1 (`cataclysm:void_core`)<br>Void Jaw ×1 (`cataclysm:void_jaw`)<br>Voidmetal Ingot ×4 (`kubejs:voidmetal_ingot`) |
| **Enderman** | `minecraft:enderman` | Generalized Ender Prediction ×1 | Ender Pearl ×16 (`minecraft:ender_pearl`)<br>End Crystal ×1 (`minecraft:end_crystal`)<br>Enderman Head ×1 (`enderio:enderman_head`)<br>Stalker Meat ×32 (`outer_end:stalker_meat`) |
| **Evoker** | `minecraft:evoker` | Generalized Overworld Prediction ×1 | Totem of Undying ×2 (`minecraft:totem_of_undying`)<br>Emerald ×16 (`minecraft:emerald`) |
| **Ghast** | `minecraft:ghast` | Generalized Nether Prediction ×1 | Ghast Tear ×16 (`minecraft:ghast_tear`)<br>Gunpowder ×32 (`minecraft:gunpowder`) |
| **Giant Miner** | `twilightforest:giant_miner` | Generalized Twilight Prediction ×1 | Giant's Sword ×1 (`twilightforest:giant_sword`)<br>Giant's Pickaxe ×1 (`twilightforest:giant_pickaxe`)<br>Giant Cobblestone ×16 (`twilightforest:giant_cobblestone`)<br>Giant Log ×16 (`twilightforest:giant_log`)<br>Giant Leaves ×16 (`twilightforest:giant_leaves`)<br>Giant Obsidian ×16 (`twilightforest:giant_obsidian`) |
| **Glow Squid** | `minecraft:glow_squid` | Generalized Overworld Prediction ×1 | Glow Ink Sac ×32 (`minecraft:glow_ink_sac`) |
| **Guardian** | `minecraft:guardian` | Generalized Overworld Prediction ×1 | Raw Cod ×24 (`minecraft:cod`)<br>Prismarine Crystals ×16 (`minecraft:prismarine_crystals`) |
| **Guardian of Gaia** | `botania:doppleganger` | Generalized Ender Prediction ×1 | Gaia Spirit ×1 (`botania:life_essence`) |
| **Hoglin** | `minecraft:hoglin` | Generalized Nether Prediction ×1 | Raw Porkchop ×32 (`minecraft:porkchop`)<br>Leather ×16 (`minecraft:leather`) |
| **Hydra** | `twilightforest:hydra` | Generalized Twilight Prediction ×1 | Hydra Trophy ×4 (`twilightforest:hydra_trophy`)<br>Hydra Chop ×24 (`twilightforest:hydra_chop`)<br>Fiery Blood ×16 (`twilightforest:fiery_blood`)<br>Solarmetal Ingot ×2 (`kubejs:solarmetal_ingot`) |
| **Iron Golem** | `minecraft:iron_golem` | Generalized Overworld Prediction ×1 | Iron Ingot ×32 (`minecraft:iron_ingot`)<br>Poppy ×24 (`minecraft:poppy`) |
| **Knight Phantom** | `twilightforest:knight_phantom` | Generalized Twilight Prediction ×1 | Knightmetal Ingot ×16 (`twilightforest:knightmetal_ingot`)<br>Knight Phantom Trophy ×4 (`twilightforest:knight_phantom_trophy`)<br>Armor Shard ×8 (`twilightforest:armor_shard`) |
| **Lich** | `twilightforest:lich` | Generalized Twilight Prediction ×1 | Lich Trophy ×4 (`twilightforest:lich_trophy`)<br>Ender Pearl ×24 (`minecraft:ender_pearl`)<br>Bone ×32 (`minecraft:bone`)<br>Scepter of Fortification ×1 (`twilightforest:fortification_scepter`)<br>Zombie Scepter ×1 (`twilightforest:zombie_scepter`)<br>Scepter of Twilight ×1 (`twilightforest:twilight_scepter`) |
| **Magma Cube** | `minecraft:magma_cube` | Generalized Nether Prediction ×1 | Magma Cream ×32 (`minecraft:magma_cream`) |
| **Maledictus** | `cataclysm:maledictus` | Generalized Ender Prediction ×1 | Cursium Ingot ×4 (`cataclysm:cursium_ingot`)<br>Athame ×1 (`cataclysm:athame`) |
| **Minoshroom** | `twilightforest:minoshroom` | Generalized Twilight Prediction ×1 | Meef Stroganoff ×16 (`twilightforest:meef_stroganoff`)<br>Minoshroom Trophy ×4 (`twilightforest:minoshroom_trophy`)<br>Diamond Minotaur Axe ×1 (`twilightforest:diamond_minotaur_axe`)<br>Borer Essence ×8 (`twilightforest:borer_essence`) |
| **Minotaur** | `twilightforest:minotaur` | Generalized Twilight Prediction ×1 | Raw Meef ×32 (`twilightforest:raw_meef`)<br>Maze Map Focus ×1 (`twilightforest:maze_map_focus`) |
| **Mooshroom** | `minecraft:mooshroom` | Generalized Overworld Prediction ×1 | Raw Beef ×32 (`minecraft:beef`)<br>Leather ×24 (`minecraft:leather`)<br>Red Mushroom ×16 (`minecraft:red_mushroom`)<br>Brown Mushroom ×16 (`minecraft:brown_mushroom`) |
| **Naga** | `twilightforest:naga` | Generalized Twilight Prediction ×1 | Naga Trophy ×4 (`twilightforest:naga_trophy`)<br>Naga Scale ×16 (`twilightforest:naga_scale`) |
| **Nether Gauntlet** | `bosses_of_mass_destruction:gauntlet` | Generalized Nether Prediction ×1 | Blazing Eye ×1 (`bosses_of_mass_destruction:blazing_eye`)<br>Obsidian ×16 (`minecraft:obsidian`)<br>Crying Obsidian ×16 (`minecraft:crying_obsidian`)<br>Ancient Debris ×1 (`minecraft:ancient_debris`) |
| **Night Lich** | `bosses_of_mass_destruction:lich` | Generalized Overworld Prediction ×1 | Ancient Anima ×1 (`bosses_of_mass_destruction:ancient_anima`)<br>Bone ×64 (`minecraft:bone`)<br>Diamond ×16 (`minecraft:diamond`) |
| **Obsidilith** | `bosses_of_mass_destruction:obsidilith` | Generalized Ender Prediction ×1 | Obsidian Heart ×1 (`bosses_of_mass_destruction:obsidian_heart`)<br>Obsidian ×32 (`minecraft:obsidian`)<br>Purpur Block ×64 (`minecraft:purpur_block`) |
| **Phantom** | `minecraft:phantom` | Generalized Overworld Prediction ×1 | Phantom Membrane ×8 (`minecraft:phantom_membrane`) |
| **Pig** | `minecraft:pig` | Generalized Overworld Prediction ×1 | Raw Porkchop ×32 (`minecraft:porkchop`) |
| **Piglich** | `allthemodium:piglich` | Generalized Ender Prediction ×1 | Piglich Heart ×4 (`allthemodium:piglich_heart`) |
| **Polar Bear** | `minecraft:polar_bear` | Generalized Overworld Prediction ×1 | Raw Cod ×32 (`minecraft:cod`)<br>Raw Salmon ×8 (`minecraft:salmon`) |
| **Rabbit** | `minecraft:rabbit` | Generalized Overworld Prediction ×1 | Rabbit Hide ×32 (`minecraft:rabbit_hide`)<br>Raw Rabbit ×32 (`minecraft:rabbit`)<br>Rabbit's Foot ×8 (`minecraft:rabbit_foot`) |
| **Redcap** | `twilightforest:redcap` | Generalized Twilight Prediction ×1 | Coal ×32 (`minecraft:coal`)<br>Iron Pickaxe ×1 (`minecraft:iron_pickaxe`) |
| **Sheep** | `minecraft:sheep` | Generalized Overworld Prediction ×1 | White Wool ×32 (`minecraft:white_wool`)<br>Orange Wool ×32 (`minecraft:orange_wool`)<br>Magenta Wool ×32 (`minecraft:magenta_wool`)<br>Light Blue Wool ×32 (`minecraft:light_blue_wool`)<br>Yellow Wool ×32 (`minecraft:yellow_wool`)<br>Lime Wool ×32 (`minecraft:lime_wool`)<br>Pink Wool ×32 (`minecraft:pink_wool`)<br>Gray Wool ×32 (`minecraft:gray_wool`)<br>Light Gray Wool ×32 (`minecraft:light_gray_wool`)<br>Cyan Wool ×32 (`minecraft:cyan_wool`)<br>Purple Wool ×32 (`minecraft:purple_wool`)<br>Blue Wool ×32 (`minecraft:blue_wool`)<br>Brown Wool ×32 (`minecraft:brown_wool`)<br>Green Wool ×32 (`minecraft:green_wool`)<br>Red Wool ×32 (`minecraft:red_wool`)<br>Black Wool ×32 (`minecraft:black_wool`)<br>Raw Mutton ×32 (`minecraft:mutton`) |
| **Shulker** | `minecraft:shulker` | Generalized Ender Prediction ×1 | Shulker Shell ×8 (`minecraft:shulker_shell`)<br>End Rod ×4 (`minecraft:end_rod`)<br>Plasteel Ore ×4 (`kubejs:plasteel_ore`) |
| **Skeleton** | `minecraft:skeleton` | Generalized Overworld Prediction ×1 | Arrow ×32 (`minecraft:arrow`)<br>Bone ×24 (`minecraft:bone`)<br>Skeleton Skull ×4 (`minecraft:skeleton_skull`)<br>Miniature Red Heart ×1 (`bhc:red_heart`) |
| **Skeleton Druid** | `twilightforest:skeleton_druid` | Generalized Twilight Prediction ×1 | Torchberries ×32 (`twilightforest:torchberries`)<br>Bone ×32 (`minecraft:bone`)<br>Skeleton Skull ×4 (`minecraft:skeleton_skull`) |
| **Slime** | `minecraft:slime` | Generalized Overworld Prediction ×1 | Slimeball ×32 (`minecraft:slime_ball`)<br>Slime Block ×8 (`minecraft:slime_block`) |
| **Snow Golem** | `minecraft:snow_golem` | Generalized Overworld Prediction ×1 | Snowball ×32 (`minecraft:snowball`) |
| **Snow Queen** | `twilightforest:snow_queen` | Generalized Twilight Prediction ×1 | Snowball ×32 (`minecraft:snowball`)<br>Packed Ice ×24 (`minecraft:packed_ice`)<br>Snow Queen Trophy ×4 (`twilightforest:snow_queen_trophy`)<br>Tri-Bow ×1 (`twilightforest:triple_bow`) |
| **Spider** | `minecraft:spider` | Generalized Overworld Prediction ×1 | String ×32 (`minecraft:string`)<br>Spider Eye ×16 (`minecraft:spider_eye`)<br>Cobweb ×4 (`minecraft:cobweb`) |
| **Squid** | `minecraft:squid` | Generalized Overworld Prediction ×1 | Ink Sac ×32 (`minecraft:ink_sac`) |
| **The Harbinger** | `cataclysm:the_harbinger` | Generalized Nether Prediction ×1 | Witherite Ingot ×4 (`cataclysm:witherite_ingot`) |
| **Troll** | `twilightforest:troll` | Generalized Twilight Prediction ×1 | Magic Beans ×4 (`twilightforest:magic_beans`) |
| **Ur-Ghast** | `twilightforest:ur_ghast` | Generalized Twilight Prediction ×1 | Carminite ×32 (`twilightforest:carminite`)<br>Fiery Tears ×16 (`twilightforest:fiery_tears`)<br>Ur-Ghast Trophy ×4 (`twilightforest:ur_ghast_trophy`) |
| **Vindicator** | `minecraft:vindicator` | Generalized Overworld Prediction ×1 | Emerald ×8 (`minecraft:emerald`)<br>Iron Axe ×1 (`minecraft:iron_axe`) |
| **Void Blossom** | `bosses_of_mass_destruction:void_blossom` | Generalized Overworld Prediction ×1 | Void Thorn ×1 (`bosses_of_mass_destruction:void_thorn`)<br>Chorus Flower ×64 (`minecraft:chorus_flower`)<br>Oak Sapling ×64 (`minecraft:oak_sapling`)<br>Crystal Fruit ×1 (`bosses_of_mass_destruction:crystal_fruit`) |
| **Warden** | `minecraft:warden` | Generalized Ender Prediction ×1 | Warden Tendril ×1 (`apotheosis:warden_tendril`)<br>Echo Shard ×2 (`minecraft:echo_shard`)<br>Miniature Blue Heart ×1 (`bhc:blue_heart`)<br>Warden Heart ×1 (`kubejs:warden_heart`) |
| **Witch** | `minecraft:witch` | Generalized Overworld Prediction ×1 | Redstone Dust ×16 (`minecraft:redstone`)<br>Glowstone Dust ×16 (`minecraft:glowstone_dust`)<br>Sugar ×32 (`minecraft:sugar`)<br>Stick ×32 (`minecraft:stick`)<br>Spider Eye ×16 (`minecraft:spider_eye`)<br>Glass Bottle ×16 (`minecraft:glass_bottle`) |
| **Wither** | `minecraft:wither` | Generalized Ender Prediction ×1 | Nether Star ×1 (`minecraft:nether_star`)<br>Miniature Yellow Heart ×1 (`bhc:yellow_heart`)<br>Wither Heart ×1 (`kubejs:wither_heart`) |
| **Wither Skeleton** | `minecraft:wither_skeleton` | Generalized Nether Prediction ×1 | Wither Skull Fragment ×32 (`wstweaks:fragment`)<br>Bone ×24 (`minecraft:bone`)<br>Coal ×32 (`minecraft:coal`)<br>Wither Skeleton Skull ×3 (`minecraft:wither_skeleton_skull`)<br>Wither Bone ×2 (`bhc:wither_bone`) |
| **Zombie** | `minecraft:zombie` | Generalized Overworld Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Iron Ingot ×8 (`minecraft:iron_ingot`)<br>Carrot ×16 (`minecraft:carrot`)<br>Potato ×16 (`minecraft:potato`)<br>Miniature Red Heart ×1 (`bhc:red_heart`) |
| **Zombified Piglin** | `minecraft:zombified_piglin` | Generalized Nether Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Gold Ingot ×8 (`minecraft:gold_ingot`) |

### Variants

`variants` lists other entity ids that count as the same model **for kills** (a kill of a variant adds the model's data per kill). 14 loaded models have variants; entity ids whose mod is not installed are dropped silently by the loader. Model Framework attunement does **not** use variants: `DataModelRegistry.getForEntity` only looks up the model's primary `entity`, so a Framework clicked on a variant (e.g. a Husk for Zombie) finds no model.

| Mob | Variants (entity ids) |
|---|---|
| **Block and Chain Goblin** | `twilightforest:lower_goblin_knight`<br>`twilightforest:upper_goblin_knight` |
| **Chicken** | `twilightforest:penguin` |
| **Deer** | `naturalist:deer` |
| **Ghast** | `twilightforest:carminite_ghastguard`<br>`twilightforest:carminite_ghastling` |
| **Giant Miner** | `twilightforest:armored_giant` |
| **Pig** | `twilightforest:boar`<br>`naturalist:boar` |
| **Rabbit** | `twilightforest:dwarf_rabbit` |
| **Redcap** | `twilightforest:redcap_sapper` |
| **Sheep** | `twilightforest:bighorn_sheep` |
| **Skeleton** | `minecraft:stray` |
| **Slime** | `tconstruct:earth_slime`<br>`twilightforest:maze_slime`<br>`twilightforest:slime_beetle` |
| **Spider** | `minecraft:cave_spider`<br>`twilightforest:hedge_spider`<br>`twilightforest:king_spider`<br>`twilightforest:swarm_spider`<br>`twilightforest:carminite_broodling` |
| **Zombie** | `minecraft:husk`<br>`minecraft:zombie_villager`<br>`twilightforest:rising_zombie` |
| **Zombified Piglin** | `minecraft:piglin` |

### Models that do not load

These 13 model files carry a `forge:mod_loaded` condition naming a mod that is not installed in 0.0.53.3, so they are not registered and their mobs have no Data Model in this pack. The ten `twilightforest` entries are **pack overrides** whose pack copy adds an `artifacts` condition (the jar copies they replace required `twilightforest`, which is installed).

| Mob | Entity ID | Model file | Required mod | Source |
|---|---|---|---|---|
| Bat | `minecraft:bat` | `bat.json` | `reliquary` | HNN |
| Carminite Golem | `twilightforest:carminite_golem` | `twilightforest/carminite_golem.json` | `artifacts` | Pack override |
| Fire Beetle | `twilightforest:fire_beetle` | `twilightforest/fire_beetle.json` | `artifacts` | Pack override |
| Helmet Crab | `twilightforest:helmet_crab` | `twilightforest/helmet_crab.json` | `artifacts` | Pack override |
| Kobold | `twilightforest:kobold` | `twilightforest/kobold.json` | `artifacts` | Pack override |
| Mimic | `artifacts:mimic` | `artifacts/mimic.json` | `artifacts` | HNN |
| Raven | `twilightforest:raven` | `twilightforest/raven.json` | `artifacts` | Pack override |
| Stable Ice Core | `twilightforest:stable_ice_core` | `twilightforest/stable_ice_core.json` | `artifacts` | Pack override |
| Towerwood Borer | `twilightforest:towerwood_borer` | `twilightforest/towerwood_borer.json` | `artifacts` | Pack override |
| Wilden Hunter | `ars_nouveau:wilden_hunter` | `ars_nouveau/wilden_mobs.json` | `ars_nouveau` | HNN |
| Winter Wolf | `twilightforest:winter_wolf` | `twilightforest/winter_wolf.json` | `artifacts` | Pack override |
| Wraith | `twilightforest:wraith` | `twilightforest/wraith.json` | `artifacts` | Pack override |
| Yeti | `twilightforest:yeti` | `twilightforest/yeti.json` | `artifacts` | Pack override |

> [!warning] Chaos Guardian has no usable fabricator drop
> `kubejs/data/hostilenetworks/data_models/draconicevolution/draconic_guardian.json` lists one drop, `minecraft:air`. Placebo's item reader makes that an empty stack and `DataModelCodec` removes empty stacks (`fabDrops.removeIf(ItemStack::isEmpty)`), so the Loot Fabricator has nothing to select for this model. Its model-bound Prediction is still the input to the pack's `kubejs:chaos_guardian_prediction` recipe. **My inference** from the JSON and the codec; not tested in game.
>
> The same filter removes **19 optional drops across 15 loaded models** whose items belong to mods not installed here (`reliquary`, `croptopia`, `hexerei`, `naturalist`, `potionsmaster`, `silentgear`): Cow, Ghast, Glow Squid, Guardian, Magma Cube, Pig, Polar Bear, Sheep, Slime, Snow Golem, Spider, Squid, Deer, Skeleton Druid and Witch. They are omitted from the drop column above.

Two loaded models have **no Sanguine Neural Networks blood recipe**, so they cannot pay LP in the Virtual Sacrificer: **Chaos Guardian** (`draconicevolution:draconic_guardian`) and **Ur-Ghast** (`twilightforest:ur_ghast`). The other 63 loaded models are ranked on [[LP per interval]].

## Pack configuration

`config/hostilenetworks.cfg` in the 0.0.53.3 instance has the mod's default values; the pack does not change any of them.

| Option | Value | What it does |
|---|---|---|
| `Sim Chamber Power Cap` | **2,000,000 FE** | Maximum FE stored in the Simulation Chamber |
| `Loot Fab Power Cap` | **1,000,000 FE** | Maximum FE stored in the Loot Fabricator |
| `Loot Fab Power Cost` | **256 FE/t** | Energy drained per tick while fabricating (60 ticks per output) |
| `Right Click To Attune` | **true** | Right-click a mob with a Model Framework to build its Data Model |
| `Sim Chamber Upgrades Model` | **1** | Simulation cycles add 1 data per cycle (2 = only up to the next tier boundary; 0 = off) |
| `Killing Upgrades Model` | **true** | Kills add data to models inside a carried Deep Learner |
| `Continuous Accuracy` | **true** | Accuracy rises with progress toward the next tier; false = flat per-tier accuracy |

> [!info] Sourced
> `config/hostilenetworks.cfg` in the 0.0.53.3 instance, checked 23 Dec 2026; the option names, defaults and comments match [`HostileConfig.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/HostileConfig.java) on the `1.20` branch. The 300-tick cycle, slot roles and energy behaviour are from [`SimChamberTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/SimChamberTileEntity.java) and [`LootFabTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/LootFabTileEntity.java).

## Sources

| Source | Supports |
|---|---|
| [Mod source, branch `1.20`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20) (`version="5.3.3"` in `mods.toml`) | Mechanics and code behaviour |
| [`DataModel.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/DataModel.java) | Data model schema, defaults, `sim_cost` per-tick comment, prediction item, drop validation |
| [`DataModelRegistry.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/DataModelRegistry.java) | `getForEntity` maps only each model's primary `entity`, not its variants |
| [`ModelTier.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/ModelTier.java) · [`model_tiers/`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20/src/main/resources/data/hostilenetworks/model_tiers) | Tier thresholds, data per kill and accuracy |
| [`CachedModel.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/data/CachedModel.java) | Continuous accuracy interpolation |
| [`SimChamberTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/SimChamberTileEntity.java) | 300-tick cycle, input shrink, accuracy roll, outputs, 1 data per cycle, per-tick FE |
| [`LootFabTileEntity.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/tile/LootFabTileEntity.java) | 60 ticks × 256 FE/t, one Prediction per output |
| [`HostileEvents.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/HostileEvents.java) | Model Framework attunement; kills adding data through a Deep Learner |
| [`HostileConfig.java`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/blob/1.20/src/main/java/dev/shadowsoffire/hostilenetworks/HostileConfig.java) | Config defaults |
| [Placebo `ItemAdapter.java`](https://github.com/Shadows-of-Fire/Placebo/blob/1.20/src/main/java/dev/shadowsoffire/placebo/json/ItemAdapter.java) | `optional` drops and missing items becoming empty stacks |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) · 0.0.53.3 instance | `HostileNeuralNetworks-1.20.1-5.3.3.jar`, the 40 pack data-model files, `config/hostilenetworks.cfg`, `modlist.html`, `logs/latest.log` (`Registered 65 data_models.`, `Registered 5 model_tiers.` at 12:55:04 on 23 Dec 2026) |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/HostileNeuralNetworks-1.20.1-5.3.3.jar` (67 data models, 5 model tiers, lang, recipes); `kubejs/data/hostilenetworks/data_models/` (40 files); `config/hostilenetworks.cfg`; mod list in `logs/latest.log` and `modlist.html` (no `artifacts`, `reliquary` or `ars_nouveau`; `thermal` is listed as a child of `thermal_foundation`, so the three `thermal:*` models load). Every number in the model and drop tables is read directly from those JSON files; arithmetic is marked **My inference**. The **65-data-model count is confirmed at runtime** by `logs/latest.log` (23 Dec 2026 12:55:04): `[placebo/]: Starting sync for data_models` → `[hostilenetworks/]: Registered 65 data_models.`, and `Registered 5 model_tiers.`

## Related

- [[Sanguine Neural Networks]] — turns a trained data model into LP in a Blood Altar
- [[LP per interval]] — every mob with a blood recipe, ranked least to most LP per cycle, with its HNN model data
- [[Mob spawners]] — the kill-simulator routes, including HNN
- [[Experience farms]] — XP and drop farming alternatives
- [[Enderman]] — worked example of an HNN model on a mob note

Back to [[Home]].

