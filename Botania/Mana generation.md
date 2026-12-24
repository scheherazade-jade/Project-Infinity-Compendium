---
type: reference
title: Mana generation
summary: "What limits a mana farm: spreader transport ceiling, flower production ceiling and five farm designs."
keywords:
  - mana generation
  - mana farm
  - spreader
  - elven spreader
  - gaia spreader
  - design
  - rates
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-14
tags:
  - mod/botania
  - mana
  - guide
---

# Mana generation

> [!abstract] In one line
> What limits a mana farm: spreader transport ceiling, flower production ceiling and five farm designs.

A design note, not a block. The question it answers is *what actually limits a fast mana farm*, and the answer is almost never the flower. Every generator has two ceilings — how fast it **produces** mana, and how fast the **spreader** takes it away — and the transport one usually arrives first. This page collects the numbers, then five designs built on them.

The per-flower constants are on [[Generating Flowers]]; the flower-by-flower pages live beside it. Nothing here was measured in game: the arithmetic is mine, the constants are the mod's.

## On this page

- [[#The transport ceiling]]
- [[#The production ceiling]]
- [[#Five designs]]
- [[#Multipliers and rules]]
- [[#The AE2 and machinery route]]
- [[#Caveats]]
- [[#Sources]]
- [[#Related]]

## The transport ceiling

A Mana Spreader fires a burst and cannot fire again until that burst has landed, so its throughput is **burst ÷ flight time**:

| | Regular | Elven | Gaia |
|---|---|---|---|
| Mana per burst | **160** | **240** | **640** |
| Burst speed | **0.2 blocks/tick** | 0.25 | 0.4 |
| Spreader capacity | 1,000 | 1,000 | 6,400 |
| Mana loss starts | after **60 ticks** | after 80 | after 120 |
| Loss rate | **4/tick** | 4/tick | 20/tick |
| Free distance before loss | **12 blocks** | 20 blocks | 48 blocks |

At 20 ticks per second and 0.2 blocks/tick, a regular burst needs **5 ticks per block**. That gives a short-range throughput of roughly:

| Distance to pool | 1 block | 2 blocks | 3 blocks | 6 blocks |
|---|---|---|---|---|
| Regular spreader | ~640/s | ~320/s | ~213/s | ~107/s |
| Gaia spreader | ~5,120/s | ~2,560/s | ~1,707/s | ~853/s |

**My estimate** — real numbers will be lower, because the burst also has to be accepted by the pool and the flower refills the spreader at its own pace. The lesson survives any correction: **put the pool against the flower**, and use Gaia spreaders when a single flower makes more than a few hundred mana a second.

## The production ceiling

| Flower | Pays per operation | Its own buffer | Sustained (my inference) |
|---|---|---|---|
| **Endoflame** | 0.75 × fuel burn ticks (coal 1,200) | 300 | 30/s while burning |
| **Hydroangeas** | ~20 per water block | 150 | 10/s in rain, 6.7/s dry — **dies after 1 h** |
| **Thermalily** | 600 per lava | 750 | 20/s for 30 s, then **~4/s** averaged |
| **Munchdew** | 160 per leaf | 10,000 | 40/s while it has leaves, then 80 s idle |
| **Entropinnyum** | 6,500 per TNT | 6,500 | one buffer per TNT, buffer must be **empty** |
| **Kekimurus** | 1,800 per cake slice | 9,001 | **450/s** |
| **Gourmaryllis** | food value² × 70 × streak | 18,144 | **2,016/s** on steak, **3,024/s** at value 12 |
| **Narslimmus** | 1,200 × 2^size (size 4 = 19,200) | 19,200 | the drain decides, not the flower |
| **Spectrolus** | 1,200 per wool, 5,000 per sheep | 16,000 | 1,200 per item, no cooldown |
| **Dandelifeon** | 60 × cell age (max 6,000) | 50,000 | up to one buffer per 10-tick simulation |
| **Rafflowsia** | 2,000 → 638,554 by streak | 638,554 | one payout per 2 s at the top |
| **Shulk Me Not** | 75,000 per shulker pair | 75,000 | one buffer per pair, buffer must be **empty** |
| **Rosa Arcana** | 50 per XP point | 6,000 | **1,000/s** from a player; 50 per orb point |

> [!info] Sourced
> Spreaders: [`ManaSpreaderBlock.Variant`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/mana/ManaSpreaderBlock.java) and [`ManaBurstEntity.calculateBurstVelocity`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaBurstEntity.java). Flower values: the 13 classes listed on [[Generating Flowers]]. Each flower's buffer is its `getMaxMana()`.

## Five designs

### 1. The cake bank — the reliable engine

**Kekimurus, 450/s each, 9,001 buffer.** One cake is 12,600 mana over **28 s** (7 slices at 4 s). Cake is 3 milk, 2 sugar, 1 egg and 3 wheat, so the farm is the project, not the mana: **one cake every 28 s per flower** (14 s on Enchanted Soil). Three flowers ≈ 1,350/s and a cake every 9 s. Put 2 regular spreaders per flower at point-blank range, or one Gaia spreader per three flowers.

### 2. The slime reactor — the highest sustained ceiling

**Narslimmus, 19,200 per size-4 slime, checked every 5 ticks.** The flower can out-produce any pipe, so the design is all drain: one Gaia spreader at ~2,500/s empties a 19,200 buffer in ~8 s, which is ~2,500/s per flower. Build four flowers and their spreaders and you have a 10,000/s bank. The catch is the supply: only slimes flagged as **natural spawns in a slime chunk** count, so this needs a real slime farm, and big slimes are worth 8× a size-1.

### 3. The glutton — the best food-to-mana rate

**Gourmaryllis, food value² × 70 × streak, 18,144 buffer.** Because the value is squared, cheap food is a trap: bread is 1,750, steak is 4,480, value 12 is 10,080 before the streak. The cooldown is 10 ticks per food point, so the rate is **12.6 × food value per tick** at a maxed streak — ~2,016/s on steak, 3,024/s at the cap. Build a **7-distinct-food rotation** to hold the 1.8 multiplier, feed **single items only**, and keep the buffer drained (one Gaia spreader covers it).

### 4. The burst vault — fill a pool on demand

When the job is a 1,000,000 pool filled between builds rather than a trickle, take one big payout per event:

- **Entropinnyum** — 6,500 per TNT, in air, fuse 1, buffer empty. A TNT duper plus one Gaia spreader.
- **Shulk Me Not** — 75,000 per shulker plus its levitating target, buffer empty. Requires a shulker farm; the payout is the largest single event after Rafflowsia.
- **Rafflowsia** — up to 638,554 per Botania flower at the 48-flower streak, one per 2 s. The `STREAK_OUTPUTS` table is the mod's own best fit to **what those flowers cost to make**, so treat this as a converter with a margin, not free mana, and budget an automated apothecary ([[Mechanical Apothecary]]).
- **Dandelifeon** — up to one 50,000 buffer per 10-tick simulation (5 ticks on Enchanted Soil), from cells aged up to 100. The cost is the cell engineering and the redstone signal, not the fuel.

### 5. The XP loop — the odd one out

**Rosa Arcana, 50 per XP point.** A player standing on it loses 1 XP/tick and the flower gains **1,000/s**; a mob farm's orbs pay `value × 50` each. It also disenchants enchanted items into orbs, which is a second use for dungeon loot. The 6,000 buffer fills in 6 s, so pair it with a spreader and a reason to keep standing still.

## Multipliers and rules

- **Enchanted Soil doubles most flowers** — the flower ticks twice per game tick. **Hydroangeas opts out**; **Dandelifeon** halves its simulation step from 10 to 5 ticks instead.
- **One flower binds one spreader; one spreader can be bound by many flowers.** A bank sharing one spreader is a designed bottleneck.
- **Bursts bleed after the free distance** (12/20/48 blocks). Long runs cost mana *and* rate.
- **Loaded chunks only.** Flowers and spreaders in unloaded chunks do nothing, and Dandelifeon additionally needs a redstone signal.
- **Size the generation to the sink.** 10,000/s into one slow consumer is wasted buffer.
- **Some flowers void whole stacks.** Gourmaryllis and Spectrolus discard the entire item entity — one payment for a stack of 64. Feed singles.
- **Pools hold 1,000,000** (10,000 diluted), and **Sparks** move mana between pools — but they are no longer the storage ceiling: see the machinery route below for 10,000,000 and 256,000,000 options.

## The AE2 and machinery route

Three mods sit between Botania and a farm. Two of them only store and automate; **the third adds a real generator**. That distinction matters, because the quest book's **"Botanical Machinery + Extra"** chapter (74 quests) presents all three together.

| Mod | What it adds | Generation? |
|---|---|---|
| **Applied Botanics (Fork)** 1.5.2 | **ME Mana Storage Cells** (the 1k cell is the pack's quest item), portable cells, the **Fluix Mana Pool**, and a **Mana P2P Tunnel** — mana as an AE2-stored resource | **No** |
| **Botanical Machinery** 1.20.1-3.0.10 | Mechanical Mana Pool (100,000; catalysts go in its inventory), Mechanical Apothecary, Mechanical Runic Altar (250,000), Mechanical Brewery (100,000; spark-fed), Mechanical Daisy, Alfheim Market (100,000), Industrial Agglomeration Factory (1,000,000), and the **Mana Battery (10,000,000)** | **No** |
| **Botanical Extra Machinery Reforged** 1.3.0.7 (`botanicalextramachinery`) | Tiered machines, sparks, catalysts, **mana storage cells at 1M / 4M / 16M / 64M / 256M**, and the **Greenhouse** — a machine mana source | **Yes — the Greenhouse** |

> [!warning] Correction — 2026-12-14
> Botanical Extra Machinery Reforged is **1.3.0.7** in this pack, not 1.3.0.5. The pack moved to 1.3.0.7 in 0.0.53.0 (`mods_info.md`) and the 0.0.53.3 instance ships `botanicalextramachinery-1.3.0.7.jar`; ForgeBase's summary line still says 1.3.0.5 although its release table says 1.3.0.7.

### The Greenhouse: a flower in a box

`botanicalextramachinery:greenhouse` is the one generation machine in the set. A Botania flower goes into its slot to choose the mode; you feed it that flower's fuel **as items** and supply **energy**. It stores **1,000,000 mana** and **1,000,000 FE**, and every interaction costs **2,000 FE**.

| Flower in the machine | Fuel it takes | Mana per unit |
|---|---|---|
| Entropinnyum | TNT | 6,500 |
| **Kekimurus** | one full cake | **7,200** |
| Munchdew | foliage | 160 |
| Narslimmus | slime ball | 100 |
| Rafflowsia | flower | 100 |
| Rosa Arcana | experience point | 50 |
| Wither Aconite | nether star | **1,200,000** (needs a mana storage tier upgrade) |

Read those against the real flowers, because the machine is a **convenience, not an upgrade**:

- a real Kekimurus gets **12,600** from a cake (7 slices × 1,800); the Greenhouse gets **7,200**.
- a real Narslimmus gets **1,200 × 2^size** from a live natural slime — 19,200 at size 4; the Greenhouse gets **100 per slime ball**, a fraction of it, but it takes an item instead of a mob.
- a real Rafflowsia climbs to **638,554** per flower; the Greenhouse gets **100**.
- Entropinnyum, Munchdew and Rosa Arcana pay **the same per item** as their flowers.

So the Greenhouse is the turnkey route: no placed flower, no mob pen, no 16-colour cycle — feed it items and power and it runs. Its ceiling is **energy and fuel supply**, with 2,000 FE as the toll on every interaction. The one entry that buys something a flower cannot is **Wither Aconite** at 1,200,000 per nether star, and that needs a mana storage upgrade installed first.

**My caveat:** the config's `sleep = 20` looks like an interaction delay (20 ticks), but I have not verified that, so treat the per-unit values as solid and any per-second rate as unmeasured.

> [!warning] A source conflict on Narslimmus
> The pack's quest text lists *"Slime Blocks or Slime Balls — 3,600 / 400 Mana"*. The machine's own config has `GreenhouseSettings.Flowers.narslimmus = 100` for **one slime ball**, with no slime-block entry at all. The config is what the machine runs on; the quest text is stale. **My inference.**

### What each mod changes for a fast farm

- **Storage stops being the constraint.** A Mana Battery is **10,000,000**, and a top cell is **256,000,000** — enough to absorb the Rafflowsia payout (638,554) or a stack of shulker kills without a pool wall.
- **Transport can leave the spreader model.** Applied Botanics' Fluix Mana Pool and Mana P2P Tunnel move mana as an AE2 resource, a different answer to the burst-throughput ceiling than "more Gaia spreaders". **I have not tested how each accepts mana** — check the machine page before designing around it.
- **The automation is the real gift.** The **Mechanical Apothecary** is what makes the Rafflowsia loop practical, since it produces the flowers Rafflowsia eats; the Runic Altar, Daisy, Brewery and Industrial Agglomeration Factory automate the rest of Botania's hands-on crafting.
- **The Mana Infuser line is deliberately gone.** The config carries a `mechanicalManaInfuser` capacity of **5,000,000**, and Extra Machinery has base, upgraded, advanced and ultimate infusers — but the pack's `remove_recipes.js` deletes **all five Infuser recipes** plus `catalyst_mana_infinity`. Whatever those machines do, you cannot build them here.

> [!info] Sourced
> Mod versions and machine lists: ForgeBase's [Applied Botanics](https://forgebase.johnhalls.com/projectinfinity/mods/applied-botanics), [Botanical Machinery](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery) and [Botanical Extra Machinery Reforged](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) pages, read from the running pack (the Botanical Extra Machinery Reforged version is corrected to 1.3.0.7 from the pack's `mods_info.md` and the 0.0.53.3 jar; ForgeBase's summary says 1.3.0.5). Capacities: `overrides/config/botanicalmachinery/server.json5` in the 0.0.53.2 pack zip (`alfheimMarket` 100,000; `industrialAgglomerationFactory` 1,000,000; `manaBattery` 10,000,000; `mechanicalBrewery` 100,000; `mechanicalManaPool` 100,000; `mechanicalRunicAltar` 250,000; `mechanicalManaInfuser` 5,000,000). Greenhouse: `overrides/config/botanicalextramachinery/server.json5` — `energyCapacity` 1,000,000, `energyCost` 2,000, `manaStorage` 1,000,000, `sleep` 20, and the `Flowers` block quoted above; the item id and quest text are in `config/ftbquests/quests/chapters/botanic.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json`. Removed recipes: `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` — `botanicalmachinery:mechanical_mana_infuser`, `botanicalextramachinery:{base,upgraded,advanced,ultimate}_mana_infuser`, `botanicalextramachinery:catalyst_mana_infinity`. Cell tiers: `overrides/kubejs/data/botanicalextramachinery/recipes/cells/mana_storage_cell_{1,4,16,64,256}m.json`.

## Caveats

The rates and distances above are arithmetic on the mod's constants — burst size, burst speed, cooldowns and counters — not measurements. Every real farm is slower: a spreader's pingback, the pool's intake and the flower's own tick all shave the numbers. Treat the ordering (*drain first, then add flowers*) as the durable part.

> [!info] Sourced
> Enchanted Soil: [`SpecialFlowerBlockEntity.commonTick`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) calls `tickFlower()` a second time on special soil; `HydroangeasBlockEntity.isOvergrowthAffected()` returns `false`; `DandelifeonBlockEntity.OVERGROWN_SPEED = SPEED / 2`. Pool sizes: `ManaPoolBlockEntity` (1,000,000; 10,000 diluted) — see [[Elven Gateway Core]]. Sparks: the `botania.tagline.Sparks` string, *"Simple and fast short-range Mana transporters"*.

## Sources

| Source | Supports |
|---|---|
| [`ManaSpreaderBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/mana/ManaSpreaderBlock.java) | Burst sizes, capacities, loss start and rate, speed multiplier |
| [`ManaBurstEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaBurstEntity.java) | `calculateBurstVelocity` — 0.4 × 0.5 blocks/tick |
| The 13 generating classes | Every production constant, linked from [[Generating Flowers]] |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | The Enchanted Soil double tick and `isOvergrowthAffected` |
| Project Infinity 0.0.53.2 pack zip | Nothing in the pack changes these values; no flower recipe is rewritten except the floating reversal |

## Related

- [[Generating Flowers]] — the 13 flowers and their per-flower constants
- [[Gourmaryllis]] — the food flower, written up in full
- [[Spectrolus]] — wool, sheep and a no-cooldown flower
- [[Flowers]] — how flowers are made and filed
- [[Elven Gateway Core]] — pools, mana costs and the Alfheim gate
- [[Home]]

Back to [[Home]].
