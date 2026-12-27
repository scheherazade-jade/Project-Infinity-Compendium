---
type: reference
title: LP per interval
summary: "Every mob with a Sanguine blood recipe ranked least to most LP per sacrificer interval, with its HNN model data."
keywords:
  - lp
  - sacrificer
  - sanguine neural networks
  - lp per interval
  - ranking
  - mobs
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - blood-magic
  - sanguine-neural-networks
  - reference
---

# LP per interval

> [!abstract] In one line
> Every mob with a Sanguine blood recipe ranked least to most LP per sacrificer interval, with its HNN model data.

Every mob that can pay LP in the [[01. Sanguine Neural Networks|Sanguine Neural Networks]] **Virtual Sacrificer**, ranked **least to most LP per interval**, with its [[01. Hostile Neural Networks|Hostile Neural Networks]] model data kept alongside. An **interval** is one sacrificer operation: `sacrificer_speed = 250` ticks (12.5 s at 20 TPS) from the pack's `config/sanguine_networks-common.toml`.

| Fact | Value |
|---|---|
| Mobs ranked | **63** — every entity with a `sanguine_networks:blood` recipe in `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` |
| Ranking basis | **Self-aware** model, **no catalyst**, **no Runes of Sacrifice** — the fully trained value (`70 / 130 / 180 / 300` LP per interval) |
| Interval | **250 ticks** (12.5 s) for every tier |
| Tier bands | Tier 1: **70** LP × 17 mobs · Tier 2: **130** × 23 · Tier 3: **180** × 9 · Tier 4: **300** × 14 |
| HNN coverage | All 63 have an HNN model that loads; **2** other loaded HNN models — Chaos Guardian and Ur-Ghast — have no blood recipe and are listed under [[#Mobs with no LP]] |
| Energy per interval | Tier 1 **2.5M** · Tier 2 **3.75M** · Tier 3 **18.75M** · Tier 4 **375M** FE (energy/tick × 250) |
| Verified in a running world? | **No** — read from the pack's `add_blood.js` and config; arithmetic is **My inference** |

## On this page

- [[#How to read the ranking]]
- [[#The four tiers at a glance]]
- [[#Ranked mobs — least to most LP per interval]]
- [[#Predictions and fabricator drops by mob]]
- [[#Mobs with no LP]]
- [[#Sources]]
- [[#Related]]

## How to read the ranking

- **Blood per interval** is `recipe.blood[model tier] × catalyst multiplier × (1 + 0.1 × Runes of Sacrifice)` (the sacrificer's cycle, [[01. Sanguine Neural Networks#The cycle|Sanguine Neural Networks#The cycle]]). The ladder column is **Faulty / Basic / Advanced / Superior / Self Aware**; the ranking column is the **Self Aware** value.
- **Why self-aware:** a Faulty model pays **0 LP** under the pack's blood recipes (`blood[0] = 0` for every tier), so every mob would tie at zero. A fully trained model is what the machine is for, and the ladder is strictly increasing, so the order is the same at Basic, Advanced or Superior too.
- **Catalysts and runes do not change the order.** Every catalyst and every Rune of Sacrifice multiplies all mobs by the same factor — the catalyst before the rune bonus — so the least-to-most order is unchanged; only the numbers scale. The table uses ×1 and 0 runes.
- **LP/t** = LP per interval ÷ 250; **LP/s** = LP per interval ÷ 12.5. **FE per interval** = the tier's energy/tick × 250 (`10,000 / 15,000 / 75,000 / 1,500,000` FE/t in `add_blood.js`).
- **Ties** at one LP value are alphabetical. **My inference:** all arithmetic in this note.
- **HNN columns** are the model data from [[01. Hostile Neural Networks|Hostile Neural Networks]]: `sim_cost` in FE/t, the data thresholds for Basic / Advanced / Superior / Self Aware (default `6 / 54 / 354 / 1254`), data per kill at Faulty / Basic / Advanced / Superior (default `1 / 4 / 10 / 18`), and the Generalized Prediction produced every 300-tick simulation cycle.

## The four tiers at a glance

| Tier | Mobs | Blood per interval (F / B / A / S / SA) | FE/t | FE per interval | FE per LP (SA, no catalyst) | LP/t (SA) | LP/interval with Infinity 12 (×16.66) | LP/t with Infinity 12 |
|---:|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | 17 | 0 / 10 / 22 / 45 / **70** | 10,000 | 2,500,000 | 35,714 | 0.28 | 1,166.2 | 4.66 |
| 2 | 23 | 0 / 25 / 65 / 95 / **130** | 15,000 | 3,750,000 | 28,846 | 0.52 | 2,165.8 | 8.66 |
| 3 | 9 | 0 / 40 / 95 / 145 / **180** | 75,000 | 18,750,000 | 104,167 | 0.72 | 2,998.8 | 12.0 |
| 4 | 14 | 0 / 100 / 150 / 195 / **300** | 1,500,000 | 375,000,000 | 1,250,000 | 1.20 | 4,998.0 | 20.0 |

The existing comparison on [[01. Sanguine Neural Networks|Sanguine Neural Networks]] holds in this ranking: **tier 2 is the cheapest LP per FE** (28,846 FE per LP) and **tier 4 the worst** (1,250,000 FE per LP, 43× more expensive than tier 2); tier 4 gives the highest LP per second. The numbers in this table are **My inference** from `add_blood.js` (`blood` and `energy` arrays) and the 250-tick cycle; the Infinity 12 row multiplies by the catalyst's **16.66×** (`kubejs:infinity_12`, infinite uses).

## Ranked mobs — least to most LP per interval

Sorted ascending by Self Aware LP per interval; ties alphabetical by mob name.

| # | Mob | Entity ID | SNN tier | Blood per interval (F / B / A / S / SA) | LP per interval (SA) | LP/t (SA) | FE per interval | HNN sim cost (FE/t) | HNN tier data (B / A / S / SA) | HNN data per kill (F / B / A / S) |
|---:|---|---|---:|---|---:|---:|---:|---:|---|---|
| 1 | **Block and Chain Goblin** | `twilightforest:blockchain_goblin` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 2 | **Chicken** | `minecraft:chicken` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 3 | **Cod** | `minecraft:cod` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 4 | **Cow** | `minecraft:cow` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 5 | **Death Tome** | `twilightforest:death_tome` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 6 | **Deer** | `twilightforest:deer` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 7 | **Glow Squid** | `minecraft:glow_squid` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 8 | **Mooshroom** | `minecraft:mooshroom` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 9 | **Pig** | `minecraft:pig` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 10 | **Polar Bear** | `minecraft:polar_bear` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 11 | **Rabbit** | `minecraft:rabbit` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 12 | **Redcap** | `twilightforest:redcap` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 13 | **Sheep** | `minecraft:sheep` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 14 | **Slime** | `minecraft:slime` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 15 | **Snow Golem** | `minecraft:snow_golem` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 64 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 16 | **Spider** | `minecraft:spider` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 17 | **Squid** | `minecraft:squid` | 1 | 0 / 10 / 22 / 45 / 70 | **70** | 0.28 | 2,500,000 | 32 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 18 | **Basalz** | `thermal:basalz` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 19 | **Blaze** | `minecraft:blaze` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 20 | **Blitz** | `thermal:blitz` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 21 | **Blizz** | `thermal:blizz` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 22 | **Creeper** | `minecraft:creeper` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 23 | **Drowned** | `minecraft:drowned` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 24 | **Enderman** | `minecraft:enderman` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 25 | **Evoker** | `minecraft:evoker` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 26 | **Ghast** | `minecraft:ghast` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 27 | **Guardian** | `minecraft:guardian` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 28 | **Hoglin** | `minecraft:hoglin` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 29 | **Magma Cube** | `minecraft:magma_cube` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 30 | **Minoshroom** | `twilightforest:minoshroom` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 2,560 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 31 | **Phantom** | `minecraft:phantom` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 128 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 32 | **Shulker** | `minecraft:shulker` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 33 | **Skeleton** | `minecraft:skeleton` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 34 | **Skeleton Druid** | `twilightforest:skeleton_druid` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 35 | **Troll** | `twilightforest:troll` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 36 | **Vindicator** | `minecraft:vindicator` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 37 | **Witch** | `minecraft:witch` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 38 | **Wither Skeleton** | `minecraft:wither_skeleton` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 768 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 39 | **Zombie** | `minecraft:zombie` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 40 | **Zombified Piglin** | `minecraft:zombified_piglin` | 2 | 0 / 25 / 65 / 95 / 130 | **130** | 0.52 | 3,750,000 | 256 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 41 | **Alpha Yeti** | `twilightforest:alpha_yeti` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 4,096 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 42 | **Elder Guardian** | `minecraft:elder_guardian` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 6 / 54 / 354 / 1254 | 3 / 12 / 30 / 45 |
| 43 | **Ender Dragon** | `minecraft:ender_dragon` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 4,096 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 44 | **Giant Miner** | `twilightforest:giant_miner` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 45 | **Iron Golem** | `minecraft:iron_golem` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 46 | **Knight Phantom** | `twilightforest:knight_phantom` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 47 | **Lich** | `twilightforest:lich` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 48 | **Minotaur** | `twilightforest:minotaur` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 512 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 49 | **Naga** | `twilightforest:naga` | 3 | 0 / 40 / 95 / 145 / 180 | **180** | 0.72 | 18,750,000 | 1,024 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 50 | **Ancient Remnant** | `cataclysm:ancient_remnant` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 51 | **Ender Golem** | `cataclysm:ender_golem` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 52 | **Guardian of Gaia** | `botania:doppleganger` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 16,384 | 4 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 53 | **Hydra** | `twilightforest:hydra` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 2,560 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 54 | **Maledictus** | `cataclysm:maledictus` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 55 | **Nether Gauntlet** | `bosses_of_mass_destruction:gauntlet` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 56 | **Night Lich** | `bosses_of_mass_destruction:lich` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 57 | **Obsidilith** | `bosses_of_mass_destruction:obsidilith` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 58 | **Piglich** | `allthemodium:piglich` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 16,384 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 59 | **Snow Queen** | `twilightforest:snow_queen` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 4,096 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 60 | **The Harbinger** | `cataclysm:the_harbinger` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 61 | **Void Blossom** | `bosses_of_mass_destruction:void_blossom` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 50,000 | 3 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 62 | **Warden** | `minecraft:warden` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 2,560 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |
| 63 | **Wither** | `minecraft:wither` | 4 | 0 / 100 / 150 / 195 / 300 | **300** | 1.20 | 375,000,000 | 2,560 | 6 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 |

## Predictions and fabricator drops by mob

The same 63 mobs in the same rank order, with the HNN side each one brings: the **General prediction** produced every completed Simulation Chamber cycle and the **fabricator drops** one model-bound Prediction makes in the Loot Fabricator. Full mechanics: [[01. Hostile Neural Networks#Prediction items|Hostile Neural Networks#Prediction items]].

| # | Mob | Entity ID | General prediction (per completed simulation) | Fabricator drops (per model-bound Prediction) |
|---:|---|---|---|---|
| 1 | **Block and Chain Goblin** | `twilightforest:blockchain_goblin` | Generalized Twilight Prediction ×1 | Armor Shard ×16 (`twilightforest:armor_shard`) |
| 2 | **Chicken** | `minecraft:chicken` | Generalized Overworld Prediction ×1 | Raw Chicken ×32 (`minecraft:chicken`)<br>Feather ×24 (`minecraft:feather`) |
| 3 | **Cod** | `minecraft:cod` | Generalized Overworld Prediction ×1 | Raw Cod ×32 (`minecraft:cod`)<br>Bone Meal ×2 (`minecraft:bone_meal`) |
| 4 | **Cow** | `minecraft:cow` | Generalized Overworld Prediction ×1 | Raw Beef ×32 (`minecraft:beef`)<br>Leather ×24 (`minecraft:leather`) |
| 5 | **Death Tome** | `twilightforest:death_tome` | Generalized Twilight Prediction ×1 | Paper ×32 (`minecraft:paper`)<br>Book ×16 (`minecraft:book`)<br>Book and Quill ×4 (`minecraft:writable_book`)<br>Magic Map Focus ×1 (`twilightforest:magic_map_focus`) |
| 6 | **Deer** | `twilightforest:deer` | Generalized Twilight Prediction ×1 | Raw Venison ×32 (`twilightforest:raw_venison`)<br>Leather ×24 (`minecraft:leather`) |
| 7 | **Glow Squid** | `minecraft:glow_squid` | Generalized Overworld Prediction ×1 | Glow Ink Sac ×32 (`minecraft:glow_ink_sac`) |
| 8 | **Mooshroom** | `minecraft:mooshroom` | Generalized Overworld Prediction ×1 | Raw Beef ×32 (`minecraft:beef`)<br>Leather ×24 (`minecraft:leather`)<br>Red Mushroom ×16 (`minecraft:red_mushroom`)<br>Brown Mushroom ×16 (`minecraft:brown_mushroom`) |
| 9 | **Pig** | `minecraft:pig` | Generalized Overworld Prediction ×1 | Raw Porkchop ×32 (`minecraft:porkchop`) |
| 10 | **Polar Bear** | `minecraft:polar_bear` | Generalized Overworld Prediction ×1 | Raw Cod ×32 (`minecraft:cod`)<br>Raw Salmon ×8 (`minecraft:salmon`) |
| 11 | **Rabbit** | `minecraft:rabbit` | Generalized Overworld Prediction ×1 | Rabbit Hide ×32 (`minecraft:rabbit_hide`)<br>Raw Rabbit ×32 (`minecraft:rabbit`)<br>Rabbit's Foot ×8 (`minecraft:rabbit_foot`) |
| 12 | **Redcap** | `twilightforest:redcap` | Generalized Twilight Prediction ×1 | Coal ×32 (`minecraft:coal`)<br>Iron Pickaxe ×1 (`minecraft:iron_pickaxe`) |
| 13 | **Sheep** | `minecraft:sheep` | Generalized Overworld Prediction ×1 | White Wool ×32 (`minecraft:white_wool`)<br>Orange Wool ×32 (`minecraft:orange_wool`)<br>Magenta Wool ×32 (`minecraft:magenta_wool`)<br>Light Blue Wool ×32 (`minecraft:light_blue_wool`)<br>Yellow Wool ×32 (`minecraft:yellow_wool`)<br>Lime Wool ×32 (`minecraft:lime_wool`)<br>Pink Wool ×32 (`minecraft:pink_wool`)<br>Gray Wool ×32 (`minecraft:gray_wool`)<br>Light Gray Wool ×32 (`minecraft:light_gray_wool`)<br>Cyan Wool ×32 (`minecraft:cyan_wool`)<br>Purple Wool ×32 (`minecraft:purple_wool`)<br>Blue Wool ×32 (`minecraft:blue_wool`)<br>Brown Wool ×32 (`minecraft:brown_wool`)<br>Green Wool ×32 (`minecraft:green_wool`)<br>Red Wool ×32 (`minecraft:red_wool`)<br>Black Wool ×32 (`minecraft:black_wool`)<br>Raw Mutton ×32 (`minecraft:mutton`) |
| 14 | **Slime** | `minecraft:slime` | Generalized Overworld Prediction ×1 | Slimeball ×32 (`minecraft:slime_ball`)<br>Slime Block ×8 (`minecraft:slime_block`) |
| 15 | **Snow Golem** | `minecraft:snow_golem` | Generalized Overworld Prediction ×1 | Snowball ×32 (`minecraft:snowball`) |
| 16 | **Spider** | `minecraft:spider` | Generalized Overworld Prediction ×1 | String ×32 (`minecraft:string`)<br>Spider Eye ×16 (`minecraft:spider_eye`)<br>Cobweb ×4 (`minecraft:cobweb`) |
| 17 | **Squid** | `minecraft:squid` | Generalized Overworld Prediction ×1 | Ink Sac ×32 (`minecraft:ink_sac`) |
| 18 | **Basalz** | `thermal:basalz` | Generalized Overworld Prediction ×1 | Basalz Rod ×16 (`thermal:basalz_rod`) |
| 19 | **Blaze** | `minecraft:blaze` | Generalized Nether Prediction ×1 | Blaze Rod ×16 (`minecraft:blaze_rod`)<br>Blaze Shard ×2 (`igleelib:blaze_shard`)<br>Blaze Heart ×4 (`kubejs:blaze_heart`) |
| 20 | **Blitz** | `thermal:blitz` | Generalized Overworld Prediction ×1 | Blitz Rod ×16 (`thermal:blitz_rod`) |
| 21 | **Blizz** | `thermal:blizz` | Generalized Overworld Prediction ×1 | Blizz Rod ×16 (`thermal:blizz_rod`) |
| 22 | **Creeper** | `minecraft:creeper` | Generalized Overworld Prediction ×1 | Gunpowder ×32 (`minecraft:gunpowder`)<br>Creeper Head ×4 (`minecraft:creeper_head`)<br>Creeper Heart ×4 (`kubejs:creeper_heart`) |
| 23 | **Drowned** | `minecraft:drowned` | Generalized Overworld Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Copper Ingot ×8 (`minecraft:copper_ingot`) |
| 24 | **Enderman** | `minecraft:enderman` | Generalized Ender Prediction ×1 | Ender Pearl ×16 (`minecraft:ender_pearl`)<br>End Crystal ×1 (`minecraft:end_crystal`)<br>Enderman Head ×1 (`enderio:enderman_head`)<br>Stalker Meat ×32 (`outer_end:stalker_meat`) |
| 25 | **Evoker** | `minecraft:evoker` | Generalized Overworld Prediction ×1 | Totem of Undying ×2 (`minecraft:totem_of_undying`)<br>Emerald ×16 (`minecraft:emerald`) |
| 26 | **Ghast** | `minecraft:ghast` | Generalized Nether Prediction ×1 | Ghast Tear ×16 (`minecraft:ghast_tear`)<br>Gunpowder ×32 (`minecraft:gunpowder`) |
| 27 | **Guardian** | `minecraft:guardian` | Generalized Overworld Prediction ×1 | Raw Cod ×24 (`minecraft:cod`)<br>Prismarine Crystals ×16 (`minecraft:prismarine_crystals`) |
| 28 | **Hoglin** | `minecraft:hoglin` | Generalized Nether Prediction ×1 | Raw Porkchop ×32 (`minecraft:porkchop`)<br>Leather ×16 (`minecraft:leather`) |
| 29 | **Magma Cube** | `minecraft:magma_cube` | Generalized Nether Prediction ×1 | Magma Cream ×32 (`minecraft:magma_cream`) |
| 30 | **Minoshroom** | `twilightforest:minoshroom` | Generalized Twilight Prediction ×1 | Meef Stroganoff ×16 (`twilightforest:meef_stroganoff`)<br>Minoshroom Trophy ×4 (`twilightforest:minoshroom_trophy`)<br>Diamond Minotaur Axe ×1 (`twilightforest:diamond_minotaur_axe`)<br>Borer Essence ×8 (`twilightforest:borer_essence`) |
| 31 | **Phantom** | `minecraft:phantom` | Generalized Overworld Prediction ×1 | Phantom Membrane ×8 (`minecraft:phantom_membrane`) |
| 32 | **Shulker** | `minecraft:shulker` | Generalized Ender Prediction ×1 | Shulker Shell ×8 (`minecraft:shulker_shell`)<br>End Rod ×4 (`minecraft:end_rod`)<br>Plasteel Ore ×4 (`kubejs:plasteel_ore`) |
| 33 | **Skeleton** | `minecraft:skeleton` | Generalized Overworld Prediction ×1 | Arrow ×32 (`minecraft:arrow`)<br>Bone ×24 (`minecraft:bone`)<br>Skeleton Skull ×4 (`minecraft:skeleton_skull`)<br>Miniature Red Heart ×1 (`bhc:red_heart`) |
| 34 | **Skeleton Druid** | `twilightforest:skeleton_druid` | Generalized Twilight Prediction ×1 | Torchberries ×32 (`twilightforest:torchberries`)<br>Bone ×32 (`minecraft:bone`)<br>Skeleton Skull ×4 (`minecraft:skeleton_skull`) |
| 35 | **Troll** | `twilightforest:troll` | Generalized Twilight Prediction ×1 | Magic Beans ×4 (`twilightforest:magic_beans`) |
| 36 | **Vindicator** | `minecraft:vindicator` | Generalized Overworld Prediction ×1 | Emerald ×8 (`minecraft:emerald`)<br>Iron Axe ×1 (`minecraft:iron_axe`) |
| 37 | **Witch** | `minecraft:witch` | Generalized Overworld Prediction ×1 | Redstone Dust ×16 (`minecraft:redstone`)<br>Glowstone Dust ×16 (`minecraft:glowstone_dust`)<br>Sugar ×32 (`minecraft:sugar`)<br>Stick ×32 (`minecraft:stick`)<br>Spider Eye ×16 (`minecraft:spider_eye`)<br>Glass Bottle ×16 (`minecraft:glass_bottle`) |
| 38 | **Wither Skeleton** | `minecraft:wither_skeleton` | Generalized Nether Prediction ×1 | Wither Skull Fragment ×32 (`wstweaks:fragment`)<br>Bone ×24 (`minecraft:bone`)<br>Coal ×32 (`minecraft:coal`)<br>Wither Skeleton Skull ×3 (`minecraft:wither_skeleton_skull`)<br>Wither Bone ×2 (`bhc:wither_bone`) |
| 39 | **Zombie** | `minecraft:zombie` | Generalized Overworld Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Iron Ingot ×8 (`minecraft:iron_ingot`)<br>Carrot ×16 (`minecraft:carrot`)<br>Potato ×16 (`minecraft:potato`)<br>Miniature Red Heart ×1 (`bhc:red_heart`) |
| 40 | **Zombified Piglin** | `minecraft:zombified_piglin` | Generalized Nether Prediction ×1 | Rotten Flesh ×64 (`minecraft:rotten_flesh`)<br>Gold Ingot ×8 (`minecraft:gold_ingot`) |
| 41 | **Alpha Yeti** | `twilightforest:alpha_yeti` | Generalized Twilight Prediction ×1 | Ice Bomb ×32 (`twilightforest:ice_bomb`)<br>Alpha Yeti Trophy ×4 (`twilightforest:alpha_yeti_trophy`)<br>Alpha Yeti Fur ×16 (`twilightforest:alpha_yeti_fur`)<br>Arcmetal Ingot ×4 (`kubejs:arcmetal_ingot`) |
| 42 | **Elder Guardian** | `minecraft:elder_guardian` | Generalized Overworld Prediction ×1 | Raw Cod ×16 (`minecraft:cod`)<br>Raw Salmon ×2 (`minecraft:salmon`)<br>Pufferfish ×2 (`minecraft:pufferfish`)<br>Tropical Fish ×2 (`minecraft:tropical_fish`)<br>Prismarine Crystals ×8 (`minecraft:prismarine_crystals`)<br>Prismarine Shard ×24 (`minecraft:prismarine_shard`)<br>Wet Sponge ×32 (`minecraft:wet_sponge`) |
| 43 | **Ender Dragon** | `minecraft:ender_dragon` | Generalized Ender Prediction ×1 | Dragon's Breath ×16 (`minecraft:dragon_breath`)<br>Dragon Egg ×1 (`minecraft:dragon_egg`)<br>Left Dragon Heart ×1 (`kubejs:left_dragon_heart`)<br>Right Dragon Heart ×1 (`kubejs:right_dragon_heart`)<br>Miniature Green Heart ×1 (`bhc:green_heart`) |
| 44 | **Giant Miner** | `twilightforest:giant_miner` | Generalized Twilight Prediction ×1 | Giant's Sword ×1 (`twilightforest:giant_sword`)<br>Giant's Pickaxe ×1 (`twilightforest:giant_pickaxe`)<br>Giant Cobblestone ×16 (`twilightforest:giant_cobblestone`)<br>Giant Log ×16 (`twilightforest:giant_log`)<br>Giant Leaves ×16 (`twilightforest:giant_leaves`)<br>Giant Obsidian ×16 (`twilightforest:giant_obsidian`) |
| 45 | **Iron Golem** | `minecraft:iron_golem` | Generalized Overworld Prediction ×1 | Iron Ingot ×32 (`minecraft:iron_ingot`)<br>Poppy ×24 (`minecraft:poppy`) |
| 46 | **Knight Phantom** | `twilightforest:knight_phantom` | Generalized Twilight Prediction ×1 | Knightmetal Ingot ×16 (`twilightforest:knightmetal_ingot`)<br>Knight Phantom Trophy ×4 (`twilightforest:knight_phantom_trophy`)<br>Armor Shard ×8 (`twilightforest:armor_shard`) |
| 47 | **Lich** | `twilightforest:lich` | Generalized Twilight Prediction ×1 | Lich Trophy ×4 (`twilightforest:lich_trophy`)<br>Ender Pearl ×24 (`minecraft:ender_pearl`)<br>Bone ×32 (`minecraft:bone`)<br>Scepter of Fortification ×1 (`twilightforest:fortification_scepter`)<br>Zombie Scepter ×1 (`twilightforest:zombie_scepter`)<br>Scepter of Twilight ×1 (`twilightforest:twilight_scepter`) |
| 48 | **Minotaur** | `twilightforest:minotaur` | Generalized Twilight Prediction ×1 | Raw Meef ×32 (`twilightforest:raw_meef`)<br>Maze Map Focus ×1 (`twilightforest:maze_map_focus`) |
| 49 | **Naga** | `twilightforest:naga` | Generalized Twilight Prediction ×1 | Naga Trophy ×4 (`twilightforest:naga_trophy`)<br>Naga Scale ×16 (`twilightforest:naga_scale`) |
| 50 | **Ancient Remnant** | `cataclysm:ancient_remnant` | Generalized Overworld Prediction ×1 | Ancient Metal Ingot ×4 (`cataclysm:ancient_metal_ingot`)<br>Necklace of the desert ×1 (`cataclysm:necklace_of_the_desert`) |
| 51 | **Ender Golem** | `cataclysm:ender_golem` | Generalized Ender Prediction ×1 | Enderite Ingot ×4 (`cataclysm:enderite_ingot`)<br>Void Core ×1 (`cataclysm:void_core`)<br>Void Jaw ×1 (`cataclysm:void_jaw`)<br>Voidmetal Ingot ×4 (`kubejs:voidmetal_ingot`) |
| 52 | **Guardian of Gaia** | `botania:doppleganger` | Generalized Ender Prediction ×1 | Gaia Spirit ×1 (`botania:life_essence`) |
| 53 | **Hydra** | `twilightforest:hydra` | Generalized Twilight Prediction ×1 | Hydra Trophy ×4 (`twilightforest:hydra_trophy`)<br>Hydra Chop ×24 (`twilightforest:hydra_chop`)<br>Fiery Blood ×16 (`twilightforest:fiery_blood`)<br>Solarmetal Ingot ×2 (`kubejs:solarmetal_ingot`) |
| 54 | **Maledictus** | `cataclysm:maledictus` | Generalized Ender Prediction ×1 | Cursium Ingot ×4 (`cataclysm:cursium_ingot`)<br>Athame ×1 (`cataclysm:athame`) |
| 55 | **Nether Gauntlet** | `bosses_of_mass_destruction:gauntlet` | Generalized Nether Prediction ×1 | Blazing Eye ×1 (`bosses_of_mass_destruction:blazing_eye`)<br>Obsidian ×16 (`minecraft:obsidian`)<br>Crying Obsidian ×16 (`minecraft:crying_obsidian`)<br>Ancient Debris ×1 (`minecraft:ancient_debris`) |
| 56 | **Night Lich** | `bosses_of_mass_destruction:lich` | Generalized Overworld Prediction ×1 | Ancient Anima ×1 (`bosses_of_mass_destruction:ancient_anima`)<br>Bone ×64 (`minecraft:bone`)<br>Diamond ×16 (`minecraft:diamond`) |
| 57 | **Obsidilith** | `bosses_of_mass_destruction:obsidilith` | Generalized Ender Prediction ×1 | Obsidian Heart ×1 (`bosses_of_mass_destruction:obsidian_heart`)<br>Obsidian ×32 (`minecraft:obsidian`)<br>Purpur Block ×64 (`minecraft:purpur_block`) |
| 58 | **Piglich** | `allthemodium:piglich` | Generalized Ender Prediction ×1 | Piglich Heart ×4 (`allthemodium:piglich_heart`) |
| 59 | **Snow Queen** | `twilightforest:snow_queen` | Generalized Twilight Prediction ×1 | Snowball ×32 (`minecraft:snowball`)<br>Packed Ice ×24 (`minecraft:packed_ice`)<br>Snow Queen Trophy ×4 (`twilightforest:snow_queen_trophy`)<br>Tri-Bow ×1 (`twilightforest:triple_bow`) |
| 60 | **The Harbinger** | `cataclysm:the_harbinger` | Generalized Nether Prediction ×1 | Witherite Ingot ×4 (`cataclysm:witherite_ingot`) |
| 61 | **Void Blossom** | `bosses_of_mass_destruction:void_blossom` | Generalized Overworld Prediction ×1 | Void Thorn ×1 (`bosses_of_mass_destruction:void_thorn`)<br>Chorus Flower ×64 (`minecraft:chorus_flower`)<br>Oak Sapling ×64 (`minecraft:oak_sapling`)<br>Crystal Fruit ×1 (`bosses_of_mass_destruction:crystal_fruit`) |
| 62 | **Warden** | `minecraft:warden` | Generalized Ender Prediction ×1 | Warden Tendril ×1 (`apotheosis:warden_tendril`)<br>Echo Shard ×2 (`minecraft:echo_shard`)<br>Miniature Blue Heart ×1 (`bhc:blue_heart`)<br>Warden Heart ×1 (`kubejs:warden_heart`) |
| 63 | **Wither** | `minecraft:wither` | Generalized Ender Prediction ×1 | Nether Star ×1 (`minecraft:nether_star`)<br>Miniature Yellow Heart ×1 (`bhc:yellow_heart`)<br>Wither Heart ×1 (`kubejs:wither_heart`) |

## Mobs with no LP

These loaded HNN models have **no `sanguine_networks:blood` recipe**, so the Virtual Sacrificer has no blood value for them (a bound model in slot 0 finds no recipe and the machine reports *"Missing data model!"*). They keep their HNN model data here for completeness.

| Mob | Entity ID | HNN sim cost (FE/t) | HNN tier data (B / A / S / SA) | HNN data per kill (F / B / A / S) | General prediction (per completed simulation) | Fabricator drops (per model-bound Prediction) |
|---|---|---:|---|---|---|---|
| **Chaos Guardian** | `draconicevolution:draconic_guardian` | 2,000,000 | 1 / 12500 / 25000 / 32767 | 1 / 1000 / 1000 / 1000 | Generalized Ender Prediction ×1 | — (only `minecraft:air` in the file) |
| **Ur-Ghast** | `twilightforest:ur_ghast` | 8,192 | 2 / 54 / 354 / 1254 | 1 / 4 / 10 / 18 | Generalized Twilight Prediction ×1 | Carminite ×32 (`twilightforest:carminite`)<br>Fiery Tears ×16 (`twilightforest:fiery_tears`)<br>Ur-Ghast Trophy ×4 (`twilightforest:ur_ghast_trophy`) |

Thirteen further HNN model files do not load at all in this pack (their `forge:mod_loaded` condition names a mod that is not installed), so those mobs have neither a model nor a blood recipe: see [[01. Hostile Neural Networks#Models that do not load|Hostile Neural Networks#Models that do not load]].

## Sources

| Source | Supports |
|---|---|
| [Sanguine Neural Networks source, branch `1.20.1`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/tree/1.20.1) · [`VSBlockEntity.java`](https://github.com/MtcLeo05/Sanguine-Neural-Networks/blob/1.20.1/src/main/java/com/luna/sanguine_networks/block/entity/VSBlockEntity.java) | Cycle order and the blood ladder used per operation |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) · 0.0.53.3 instance | `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` (63 entities, four tiers, blood ladders and energy/tick), `config/sanguine_networks-common.toml` (`sacrificer_speed = 250`) |
| [[01. Hostile Neural Networks\|Hostile Neural Networks]] · [HNN source, branch `1.20`](https://github.com/Shadows-of-Fire/Hostile-Neural-Networks/tree/1.20) | `sim_cost`, tier data, data per kill, generalized prediction and fabricator drops per model |
| [[01. Sanguine Neural Networks\|Sanguine Neural Networks]] | The cycle, catalysts, Runes of Sacrifice and the per-tier FE tables this page ranks |

> [!info] Sourced
> **0.0.53.3 instance, checked 2026-12-23:** `add_blood.js` has the four tiers exactly as listed here (tier 1 `[0,10,22,45,70]` / 10,000 FE/t / 17 entities; tier 2 `[0,25,65,95,130]` / 15,000 / 23; tier 3 `[0,40,95,145,180]` / 75,000 / 9; tier 4 `[0,100,150,195,300]` / 1,500,000 / 14); `config/sanguine_networks-common.toml` has `sacrificer_speed = 250`. The HNN columns are the loaded models in `kubejs/data/hostilenetworks/data_models/` and `HostileNeuralNetworks-1.20.1-5.3.3.jar`. Every LP/t, FE/interval, FE/LP and Infinity-12 figure is **My inference** (arithmetic).

## Related

- [[01. Sanguine Neural Networks|Sanguine Neural Networks]] — the Virtual Sacrificer, its cycle, catalysts and runes
- [[01. Hostile Neural Networks|Hostile Neural Networks]] — every loaded model's stats, predictions and drops
- [[09. Generating blood|Generating blood]] — the other LP sources for comparison
- [[01. Blood Magic|Blood Magic]] — the altar the machine fills
- [[04. Mob spawners|Mob spawners]] — how the models are fed
- [[Sources]] — every source used in the vault

Back to [[Home]].

