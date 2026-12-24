---
type: index
title: Generating Flowers
summary: "The 13 Botania generating flowers: mana per operation, fuel and buffers."
keywords:
  - generating flowers
  - botania
  - mana
  - endoflame
  - kekimurus
  - gourmaryllis
  - narslimmus
  - spectrolus
  - rosa arcana
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - flowers
  - generating-flower
  - mana
---

# Generating Flowers

> [!abstract] In one line
> The 13 Botania generating flowers: mana per operation, fuel and buffers.

Botania's **13 generating flowers** turn a resource into mana. Each one is a different answer to the same question — how cheaply can you buy a full mana buffer — and the differences decide what is worth automating. The Lexica's chapter for these is *"Flowers that consume resources to make mana"*.

Every flower here needs the same two things to be useful: **fuel**, and a **bound Mana Spreader** to empty its buffer. A full buffer stops production, and the buffers range from 150 to 638,554 mana, so the drain is part of the design, not an afterthought.

## On this page

- [[#The 13]]
- [[#What the cycle numbers mean]]
- [[#Two multipliers that change all of it]]
- [[#Related]]

## The 13

| Flower | Fuel | Pays | Cycle | Buffer |
|---|---|---|---|---|
| [**Endoflame**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/EndoflameBlockEntity.java) | Any furnace fuel | **0.75 × the fuel's burn ticks** (coal 1,600 → **1,200**), at 1.5 mana/tick while burning | Continues until the fuel's burn half runs out; capped at 32,000 burn ticks | 300 |
| [**Hydroangeas**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/HydroangeasBlockEntity.java) | Water source block | **~20 per water block** — 1 mana every 2 ticks in rain, 3 dry, over a 40-tick burn | Continuous; no cooldown | 150 |
| [**Thermalily**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/ThermalilyBlockEntity.java) | Lava source block | **600** (600 ticks × 1 mana) | After a burn: **400 × 1–15 ticks** cooldown, mean ≈ 5.85 → ≈ 2,340 ticks (2 min); low strengths are most likely | 750 |
| [**Munchdew**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/MunchdewBlockEntity.java) | Leaves | **160 per leaf** | Checks for a leaf every **4 ticks** while any are in range; once it finds none for 5 ticks, **1,600 ticks (80 s)** cooldown | 10,000 |
| [**Entropinnyum**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/EntropinnyumBlockEntity.java) | TNT | **6,500** (fills the buffer) | Absorbs TNT with **fuse 1** in air within 12 blocks; only while the buffer is **empty** | 6,500 |
| [[Kekimurus]] | Cake | **1,800 per slice** (7 slices → 12,600 per cake) | One slice per **80 ticks (4 s)** | 9,001 |
| [[Gourmaryllis]] | Food | **food value² × 70**, × **1.0–1.8** streak (7 different foods in a row); food value capped at 12 | **10 ticks per food point**; eats in bites every 2 + 2×count ticks | 18,144 |
| [[Narslimmus]] | Naturally spawned slimes | **1,200 × 2^size** — 2,400 / 4,800 / **19,200** for sizes 1 / 2 / 4 | One slime per **5 ticks** | 19,200 |
| [[Spectrolus]] | Wool, sheep | **1,200** per correct wool, **5,000** per correct sheep | No cooldown — as fast as wool arrives; 16-colour cycle | 16,000 |
| [**Dandelifeon**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/DandelifeonBlockEntity.java) | Cell growth | **60 × cell age** per cell consumed (age capped at **100** → 6,000) | Simulation every **10 ticks**, needs a **redstone signal** | 50,000 |
| [**Rafflowsia**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/RafflowsiaBlockEntity.java) | Botania flowers | **2,000 at streak 1 → 638,554 at streak 48** | One flower per **40 ticks (2 s)** | 638,554 |
| [**Shulk Me Not**](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/ShulkMeNotBlockEntity.java) | Shulker + its levitating target | **75,000** (fills the buffer) | Kills the pair within 8 blocks; only while the buffer is **empty** | 75,000 |
| [[Rosa Arcana]] | Experience | **50 per XP point** (from orbs, or 1 point/tick from a player standing on it) | One orb or one player point per tick | 6,000 |

Each note will get its own page; [[Spectrolus]] is the one written in full so far.

## What the cycle numbers mean

Mana per second, not per operation, is what decides a farm — and that is arithmetic on the two columns, not a promise:

| Flower | Sustained mana/s (my inference) |
|---|---|
| **Endoflame** | 30/s while burning (1.5/tick); a capped lava bucket is 24,000 over 800 s |
| **Hydroangeas** | 10/s in rain, 6.7/s dry — and it **dies at 72,000 ticks (1 h)** |
| **Thermalily** | 20/s for 30 s, then **~4/s** averaged over the mean ~2 min cooldown (600 mana per ~2,940 ticks) |
| **Munchdew** | 40/s while stripping leaves, then nothing for 80 s |
| **Kekimurus** | 450/s (1,800 every 4 s) while cake lasts |
| **Gourmaryllis** | **up to 3,024/s** at food value 12 with a max streak (151.2/tick); 2,016/s on steak |
| **Narslimmus** | 19,200 per size-4 slime, one slime per 5-tick check — **the drain is the limit**, not the flower |
| **Spectrolus** | 1,200 per wool with no internal cooldown — the wool supply is the clock |
| **Rosa Arcana** | 1,000/s from a player standing on it (1 XP/tick × 50) |
| **Entropinnyum / Shulk Me Not** | one buffer per event (6,500 / 75,000), gated by the drain and the TNT or shulker supply |
| **Rafflowsia** | the largest single number in the mod, gated by 48 distinct flowers and a 2 s cycle |
| **Dandelifeon** | up to 50,000 per simulation, gated by how old the cells you feed it are |

## Two multipliers that change all of it

- **Enchanted Soil** (from the Overgrowth Seed) makes a flower run `tickFlower()` **twice per game tick** — double speed, double fuel burn. **Hydroangeas opts out** (`isOvergrowthAffected() → false`), and **Dandelifeon** halves its own simulation step from 10 to 5 ticks instead.
- **The spreader is the drain.** A regular Mana Spreader fires **160-mana bursts**, an Elven one **240**, a Gaia one **640**, and a burst travels at **0.2 blocks/tick** (×1.25 Elven, ×2 Gaia). Long runs mean fewer bursts per second and mana lost after each variant's grace period (4/tick after 60 ticks for a regular spreader, 20/tick after 120 for Gaia). A 16,000-mana Spectrolus and a 638,554-mana Rafflowsia need very different plumbing.

> [!info] Sourced
> All values are constants in the 13 classes linked above plus [`FluidGeneratorBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/FluidGeneratorBlockEntity.java) (water 40 ticks / 1 mana per tick; lava 600 / 1) and [`RosaArcanaBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/RosaArcanaBlockEntity.java) (`MANA_PER_XP = 50`). The cycle order for Rafflowsia is `STREAK_OUTPUTS`, whose own comment calls it *"a best-fit approximation on the sorted raw mana costs of production of each flower"*.
>
> Overgrowth: [`SpecialFlowerBlockEntity.commonTick`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) calls `tickFlower()` twice on special soil; `HydroangeasBlockEntity` overrides `isOvergrowthAffected` to `false`; `DandelifeonBlockEntity.OVERGROWN_SPEED = SPEED / 2`.
>
> Spreaders: [`ManaSpreaderBlock.Variant`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/mana/ManaSpreaderBlock.java) (burst 160/160/240/640, capacity 1,000/1,000/1,000/6,400, loss 4 after 60 / 20 after 120) and [`ManaBurstEntity.calculateBurstVelocity`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaBurstEntity.java) (0.4 × 0.5 = 0.2 blocks/tick).
>
> Names and chapter taglines: the `botania.tagline.*` strings in the Botania lang file. No pack script changes any of these; the pack's only flower recipe change found so far is the floating → normal reversal.

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has the 13 generating flower block entities (plus the `FluidGeneratorBlockEntity` base) with their petal-apothecary recipes; `config/ProjectE/pregenerated_emc.json` gives each of the five documented flowers EMC 16, and `config/ftbquests/quests/chapters/` has no task for any of them.

## Related

- [[Flowers]] — the parent index and how flowers are made
- [[Spectrolus]] — wool and sheep, written up in full
- [[Producing Flowers]] — what the mana is for
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gates on several flowers
- [[Home]]

Back to [[Home]].
