---
type: reference
title: Enchanting progression
summary: "The five enchanting stats, the shelf ladder to level 100, Infusion Enchanting and the utility blocks."
keywords:
  - enchanting
  - bookshelf
  - stats
  - level 100
  - infusion
  - hellshelf
  - endshelf
  - arcana
mod: Apotheosis
mod_version: 1.20.1-7.4.8
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/apotheosis
  - enchanting
  - guide
---

# Enchanting progression

> [!abstract] In one line
> The five enchanting stats, the shelf ladder to level 100, Infusion Enchanting and the utility blocks.

A guide note, not a block. It covers the Apotheosis **Enchantment module** in Project Infinity 0.1: the five stats the Enchanting Table reads, the shelf ladder from level 30 to 100, Infusion Enchanting, and the utility blocks around them. The spawner module is on [[Mob spawners]]; the enchantment bank is on [[Enchantment Library]].

Nothing here was measured in a running world. The numbers come from the mod's own guide (`apoth_chronicle` in `Apotheosis-1.20.1-7.4.8.jar`), the jar's `enchanting_stats` data files, the 7.4.8 source, and the 0.0.53.3 pack files. Arithmetic beyond those statements is labelled **My inference**.

## On this page

- [[#At a glance — the five stats]]
- [[#Lapis cost]]
- [[#The shelf ladder]]
- [[#Infusion Enchanting]]
- [[#The Enchanting Table info screen]]
- [[#Changes to vanilla enchanting in Apotheosis]]
- [[#Utility shelves and items]]
- [[#Related]]

## At a glance — the five stats

| Stat | What it does | Where it comes from |
|---|---|---|
| **Eterna** | Main stat. **1 Eterna = 2 maximum levels**; the table's ceiling is level 100 (50 Eterna) | Shelves; the table's Eterna is clamped to the highest `maxEterna` of any stat block (50) |
| **Quanta** | Variance. The final power is the base power × a random value between `1 − Quanta` and `1 + Quanta` | Skulls; the table starts with a base **15** |
| **Arcana** | Shifts the rarity weights. At **≥25%** you always get at least two enchantments; at **≥75%** always three | Candles and the Seashelf family, plus half the item's enchantability |
| **Rectification** | Raises the Quanta floor: with Rectification R, Min Power = `1 − (1 − R) × Quanta` | Amethyst Clusters and the Rectifier shelves |
| **Clues** | Each clue reveals one more enchantment in the info screen's preview window | Hellshelf of Sight (1), Hellshelf of Masterful Sight (2); the table starts with **1 clue** |

The **base power** is the level you spend enchanting; the **final power** is the value after Quanta and Rectification modify it, and the enchantments are chosen against it. The third table slot offers the item's full amount (`round(Eterna × 2)`); the other two slots roll a fraction of it (20–40% and 60–80%) — **Sourced** from `RealEnchantmentHelper.getEnchantmentCost` in the 7.4.8 source.

> [!info] Sourced — stats, base values and formulas
> Jar guide entries under `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/enchanting/table/`: `stats.json` (Eterna +2 levels per point; Quanta range `1 − Quanta` to `1 + Quanta`; Arcana 25% / 75% guarantees; Min Power `1 − (1 − R) × Quanta`; Clues), `power.json` (base power → final power), `infusion.json`, `info.json`, `seed.json`. Source: [`EnchantingStatRegistry.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/EnchantingStatRegistry.java) (`1F of Eterna = 2 Levels`, `1F == 1%` of Quanta and Arcana, `maxEterna` is the highest Eterna a block type may contribute, absolute max Eterna 50), [`ApothEnchantmentMenu.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/ApothEnchantmentMenu.java) (`TableStats.Builder`: base Quanta +15, base Arcana = enchantability / 2, base clue 1; Eterna caps are applied smallest cap first, each type adding until `min(cap, total + type contribution)`), and [`RealEnchantmentHelper.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/RealEnchantmentHelper.java) (table level = `round(eterna × 2)`; guaranteed 2nd / 3rd enchantment at Arcana ≥25 / ≥75).

## Lapis cost

Enchanting at the Apotheosis Enchantment Table requires **lapis lazuli** in the table's lapis slot, on top of the experience cost: **1 lapis for the first slot, 2 for the second and 3 for the third** (`slot + 1`). **Infusion Enchanting** uses only the third slot, so every infusion costs **3 lapis**. The lapis slot accepts the `forge:enchanting_fuels` tag. In creative mode the lapis is not consumed.

> [!info] Sourced — lapis cost
> [`ApothEnchantmentMenu.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/ApothEnchantmentMenu.java): `int cost = slot + 1;`; `clickMenuButton` refuses the enchantment unless the lapis slot holds at least `cost` lapis (`(lapis.isEmpty() || lapis.getCount() < cost) && !player.getAbilities().instabuild`) and shrinks the stack by `cost` after a successful enchant, skipped in creative; the lapis slot's `mayPlace` checks `Tags.Items.ENCHANTING_FUELS`. Infusion runs through the same handler on the third slot (`slot = 2`), so it costs 3 lapis.

## The shelf ladder

Valid shelf positions are vanilla's — a bookshelf sits 2 blocks away on one horizontal axis and at most 2 on the other, at table height or one block above, with an `#enchantment_power_transmitter` block (such as air) at shelf height between it and the table. The [Minecraft Wiki's bookshelf placement section](https://minecraft.wiki/w/Enchanting_mechanics#Bookshelf_placement) has the layout diagrams; Apotheosis reads stats from those same positions.

| Level | What gets you there | Recipe / requirement (from the jar) |
|---:|---|---|
| **30** | 15 bookshelves, the vanilla way | — |
| **45** | Add **Hellshelves** or **Seashelves** to the existing bookshelves | Hellshelf: 1.5 Eterna each, type cap 22.5 · Seashelf: 1.5 Eterna each, type cap 22.5 |
| **60** | Start **Infusion Enchanting** at level 45: infuse your shelves, then upgrade them (Glowing Hellshelf, Blazing Hellshelf, Crystalline Seashelf and Heart-Forged Seashelf are the tier with `maxEterna` 30) | Infused Hellshelf: Hellshelf → Eterna ≥22.5, Quanta ≥30, Arcana ≥0. Infused Seashelf: Seashelf → Eterna ≥22.5, Quanta ≥15, Arcana ≥10 |
| **70** | Craft a **Dormant Deepshelf** (6 deepslate + 3 books; recipe id `apotheosis:dormant_deepshelf`) and infuse it at a **level 60** table | Infused Deepshelf: Dormant Deepshelf → Deepshelf · Eterna ≥30, Quanta ≥40, Arcana ≥40 |
| **75** | Upgrade Deepshelves into **Echoing Deepshelves** or **Soul-Touched Deepshelves** | Deep Dark materials: Echo Shards (Ancient City) for Echoing; Sculk (Silk Touch) for Soul-Touched |
| **80** | Slay the **Warden** and craft **Echoing Sculkshelves** or **Soul-Touched Sculkshelves** | Warden Tendril + Sculk + Sculk Catalyst + the matching Deepshelf |
| **90** | A **level 80** table plus **Dragon's Breath** → infuse **Infused Dragon's Breath**; craft **Endshelves** or **Pearlescent Endshelves** | Infused Dragon's Breath: Dragon's Breath → Eterna ≥40, Quanta 15–25, Arcana ≥60 |
| **100** | Take a **Dragon Head** from the outer End and craft a **Draconic Endshelf** | A single Draconic Endshelf takes a level 90 table to level 100; it gives no other stat bonuses |

### Every shelf's stats

`maxEterna` is the ceiling that shelf type can contribute toward. Eterna caps are applied smallest cap first, so mixing types lets the larger-cap shelves add on top of what smaller-cap shelves already reached.

| Shelf | Block id | Eterna each | Max Eterna | Quanta | Arcana | Rectification | Clues |
|---|---|---:|---:|---:|---:|---:|---:|
| Hellshelf | `apotheosis:hellshelf` | 1.5 | 22.5 | 3 | — | — | — |
| Seashelf | `apotheosis:seashelf` | 1.5 | 22.5 | — | 2 | — | — |
| Infused Hellshelf | `apotheosis:infused_hellshelf` | 1.75 | 27 | 1.75 | — | — | — |
| Infused Seashelf | `apotheosis:infused_seashelf` | 1.75 | 27 | — | 1.75 | — | — |
| Glowing Hellshelf | `apotheosis:glowing_hellshelf` | 2 | 30 | 2 | 4 | — | — |
| Blazing Hellshelf | `apotheosis:blazing_hellshelf` | 4 | 30 | 5 | — | — | −1 |
| Crystalline Seashelf | `apotheosis:crystal_seashelf` | 2 | 30 | 4 | 2 | — | — |
| Heart-Forged Seashelf | `apotheosis:heart_seashelf` | 3 | 30 | — | 10 | −5 | — |
| Dormant Deepshelf | `apotheosis:dormant_deepshelf` | 1 | 15 | — | — | — | — |
| Deepshelf | `apotheosis:deepshelf` | 2.5 | 35 | 5 | 5 | — | — |
| Echoing Deepshelf | `apotheosis:echoing_deepshelf` | 2.5 | 37.5 | — | 15 | — | — |
| Soul-Touched Deepshelf | `apotheosis:soul_touched_deepshelf` | 2.5 | 37.5 | 15 | — | — | — |
| Echoing Sculkshelf | `apotheosis:echoing_sculkshelf` | 5 | 40 | 5 | 15 | — | 1 |
| Soul-Touched Sculkshelf | `apotheosis:soul_touched_sculkshelf` | 5 | 40 | 15 | 5 | 5 | — |
| Endshelf | `apotheosis:endshelf` | 2.5 | 45 | 5 | 5 | — | — |
| Pearlescent Endshelf | `apotheosis:pearl_endshelf` | 5 | 45 | 7.5 | 7.5 | — | — |
| Draconic Endshelf | `apotheosis:draconic_endshelf` | 10 | 50 | — | — | — | — |
| Hellshelf of Sight | `apotheosis:sightshelf` | — | — | — | — | — | 1 |
| Hellshelf of Masterful Sight | `apotheosis:sightshelf_t2` | — | — | — | — | — | 2 |
| Shelf of Seabound Rectification | `apotheosis:rectifier` | — | — | — | — | 10 | — |
| Shelf of Hellbound Rectification | `apotheosis:rectifier_t2` | — | — | — | — | 15 | — |
| Shelf of End-Fused Rectification | `apotheosis:rectifier_t3` | — | — | — | — | 25 | — |

The non-shelf stat blocks (also from the jar):

| Block | Quanta | Arcana | Rectification | Notes |
|---|---:|---:|---:|---|
| Candles (`minecraft:candle` etc.) | — | **1.25 per candle** | — | Every candle in a multi-candle block counts (`CandleBlockMixin`) |
| Basic skulls (tag `apotheosis:basic_skulls`) | **5** each | — | — | Skeleton skull, zombie head, creeper head (and wall variants) |
| Wither Skeleton Skull | **10** each | — | — | Also the wall variant |
| Amethyst Cluster | — | — | **1.5** each | — |
| Beeshelf (`apotheosis:beeshelf`) | 100 | — | — | −15 Eterna |
| Melonshelf (`apotheosis:melonshelf`) | −10 | — | — | −1 Eterna |
| Stoneshelf (`apotheosis:stoneshelf`) | — | −7.5 | — | −1.5 Eterna |

**My inference — the level arithmetic.** Eterna × 2 = max level, and the type caps apply smallest first:
- 15 Hellshelves × 1.5 = 22.5 → **level 45**; a 16th adds nothing (cap 22.5).
- Infused shelves cap at 27 Eterna → only level **54**, so the `maxEterna` 30 tier (Glowing/Blazing Hellshelf, Crystalline/Heart-Forged Seashelf) is what actually reaches Eterna 30 → **level 60**.
- Deepshelves: 14 × 2.5 = 35 → **level 70**; added after 15 Hellshelves, 5 more Deepshelves reach 35 (22.5 + 5 × 2.5).
- Echoing / Soul-Touched Deepshelves: 15 × 2.5 = 37.5 → **level 75**.
- Sculkshelves: 8 × 5 = 40 → **level 80**.
- Endshelves: 18 × 2.5 = 45 → **level 90**.
- Draconic Endshelf: one adds 10 to a table already at 45 (cap 50) → **level 100**.

> [!info] Sourced — shelf stats and recipes
> `data/apotheosis/enchanting_stats/*.json` in `Apotheosis-1.20.1-7.4.8.jar` (the per-block values above; `rectification`, `quanta` and `arcana` are per block, `clues` is an integer), `mixin/CandleBlockMixin.java` (`1.25F × candles`), and the jar recipes `data/apotheosis/recipes/{dormant_deepshelf,echoing_deepshelf,soul_touched_deepshelf,echoing_sculkshelf,soul_touched_sculkshelf,endshelf,sightshelf,sightshelf_t2,rectifier,rectifier_t2,rectifier_t3}.json` plus `data/apotheosis/recipes/enchanting/{infused_hellshelf,infused_seashelf,deepshelf,infused_breath}.json`. The shelf order follows the jar's guide entries `.../entries/enchanting/progression/levels1_30.json`, `levels30_60.json`, `levels60_80.json` and `levels80_100.json`. Shelf positions: [`ApothEnchantmentMenu.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/ApothEnchantmentMenu.java) (`gatherStats` iterates `EnchantmentTableBlock.BOOKSHELF_OFFSETS`; `canReadStatsFrom` requires a `BlockTags.ENCHANTMENT_POWER_TRANSMITTER` block between the table and the shelf), with the vanilla placement rules and layout diagrams on the [Minecraft Wiki](https://minecraft.wiki/w/Enchanting_mechanics#Bookshelf_placement).

> [!warning] Source conflict — pack quest "level 50"
> The pack's `nether_2` quest chapter contains the line "This shelf allows you to reach level 50 wich is needed to infuse them" (`kubejs/assets/ftbquestlocalizer/lang/en_us.json` in the 0.0.53.3 instance). The 7.4.8 data and guide say the Hellshelf/Seashelf tier caps at 22.5 Eterna (**level 45**) and the Infused Hellshelf recipe asks for Eterna 22.5. Which quest item the line refers to is not certain; the mod data puts the infusion gate at 45. **My inference:** the quest text is off by 5 or refers to a shelf's other stat.

### Blocks with no stat file — Botania's pylons and vanilla bookshelves

A block with no `enchanting_stats` file is not skipped. [`EnchantingStatRegistry.getEterna`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/EnchantingStatRegistry.java) falls back to vanilla `BlockState.getEnchantPowerBonus` (1 point of enchantment power = 1 Eterna), and `getMaxEterna` falls back to `IEnchantingBlock.getMaxEnchantingPower`, whose default is **15**. Vanilla bookshelves (1) and Botania's three pylons use that path: Botania's `PylonBlock.getEnchantPowerBonus` returns its variant's value.

| Block | Block id | Eterna each | Max Eterna |
|---|---|---:|---:|
| Bookshelf | `minecraft:bookshelf` | 1 | 15 |
| Mana Pylon | `botania:mana_pylon` | 8 | 15 |
| Natura Pylon | `botania:natura_pylon` | 15 | 15 |
| Gaia Pylon | `botania:gaia_pylon` | 15 | 15 |

No mod jar or `kubejs/data` file in the 0.0.53.3 pack gives the pylons an `enchanting_stats` entry (the only extra files are the four Avaritia blocks in `kubejs/data/avaritia/enchanting_stats/`), so their Eterna comes only from this fallback. Quanta, Arcana, Rectification and Clues are all 0 for them (`IEnchantingBlock` defaults). They go in the ordinary vanilla bookshelf positions described under [[#The shelf ladder]] — a Natura Pylon does **not** need a Mana Pool under it to count at a table; the pool-on-top rule is only for the Alfheim portal ([[Elven Gateway Core]]).

**My inference — what the pylons are worth at the table.** The builder keys its Eterna map by `maxEterna`, so the 15-cap group (bookshelves, Mana / Natura / Gaia Pylons, Dormant Deepshelf) is one pool:
- One **Natura Pylon** or **Gaia Pylon** alone reaches the cap: 15 Eterna → **level 30**.
- **Mana Pylons**: 8 each; one → 8 Eterna (level 16), two → 16 clamped to 15 → **level 30**.
- Pylons and bookshelves share the 15 cap, so 15 bookshelves plus a pylon is still 15; but the pylon's 15 counts toward the next cap: one Natura Pylon + 5 Hellshelves = 15 + 7.5 = 22.5 → **level 45** (the cap-15 pool feeds the cap-22.5 pool).

> [!info] Sourced — the enchant-power fallback
> [`EnchantingStatRegistry.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/EnchantingStatRegistry.java): `getEterna` returns the `statsPerBlock` entry when the block has a stat file, otherwise `state.getEnchantPowerBonus(world, pos)`; `getMaxEterna` falls back to `((IEnchantingBlock) block).getMaxEnchantingPower(...)`. [`IEnchantingBlock.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/api/IEnchantingBlock.java): `getMaxEnchantingPower` default `15F`, `getQuantaBonus` / `getArcanaBonus` / `getQuantaRectification` / `getBonusClues` default 0. Checked in `Apotheosis-1.20.1-7.4.8.jar` bytecode: `EnchantingStatRegistry.class`, `IEnchantingBlock.class`, `EnchantingStatRegistry$BlockStats.class`, `mixin/BlockMixin.class` (adds `IEnchantingBlock` to every block so the cast succeeds), `ApothEnchantmentMenu$TableStats$Builder.class` (`addEterna(float, float)` puts into a `Float2FloatMap` keyed by the max, `build` sorts the caps ascending and applies `min(cap, total + contribution)`; a cap ≤ 0 adds without clamping). Pylon values: [`PylonBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/PylonBlock.java) — `MANA(8f, …)`, `NATURA(15f, …)`, `GAIA(15f, …)` in `Variant`, and `getEnchantPowerBonus` returns `variant.enchantPowerBonus`; matches `Botania-1.20.1-456-FORGE.jar` `PylonBlock$Variant` bytecode. Pack check: every jar in the 0.0.53.3 instance `mods/` and every folder under `kubejs/data` searched for `enchanting_stats` — only Apotheosis's own 29 files and the four `kubejs/data/avaritia/enchanting_stats/*.json`; none names a Botania block. Recipes: the Natura Pylon is the Alfheim portal pylon on [[Elven Gateway Core]].

## Infusion Enchanting

A new crafting method performed at the Enchantment Table. Every recipe takes **one input item** and checks **three stat requirements** — a minimum for each stat and, optionally, a maximum (`max_requirements`, with `-1` meaning no maximum).

- Infusion uses **only the third table slot** and lets you **over-spend experience**.
- Put the input item in the table's slot. If the table's stats satisfy every minimum and stay inside every maximum, the third slot lights up; click it to infuse.

| Infusion recipe | Input → Output | Eterna | Quanta | Arcana |
|---|---|---|---:|---:|
| Infused Hellshelf | Hellshelf → Infused Hellshelf | ≥ 22.5 | ≥ 30 | ≥ 0 |
| Infused Seashelf | Seashelf → Infused Seashelf | ≥ 22.5 | ≥ 15 | ≥ 10 |
| Deepshelf | Dormant Deepshelf → Deepshelf | ≥ 30 | ≥ 40 | ≥ 40 |
| Infused Dragon's Breath | Dragon's Breath → Infused Dragon's Breath | ≥ 40 | 15–25 | ≥ 60 |
| Tome of Superior Scrapping | Tome of Scrapping → Tome of Superior Scrapping | ≥ 22.5 | 25–50 | ≥ 35 |
| Tome of Extraction | Tome of Superior Scrapping → Tome of Extraction | ≥ 30 | 25–75 | ≥ 45 |
| Library of Alexandria | Enchantment Library → Library of Alexandria | 50 exactly | 45–50 | 100 exactly |
| Trident | Inert Trident → Trident | 20–30 | 20–50 | ≥ 35 |
| Bottle o' Enchanting | Honey Bottle → Bottle o' Enchanting | ≥ 10, ≥ 30 or ≥ 50 (three recipes) | ≥ 25 | ≥ 25 |

> [!info] Sourced — infusion
> Jar guide entry `.../entries/enchanting/table/infusion.json`, `data/apotheosis/recipes/enchanting/*.json` in `Apotheosis-1.20.1-7.4.8.jar` (all rows in the table), and [`EnchantingRecipe.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/EnchantingRecipe.java) (`matches`: `stats ≥ requirements` and `stats ≤ max_requirements` where `max ≠ -1`; recipes are tried in descending Eterna requirement order).

## The Enchanting Table info screen

Place an item in the Enchantment Table and click the **question mark** in the top right:

- **Slot selector** — pick which of the three enchantment slots to inspect. Unavailable slots are greyed out; hovering shows the slot's level, **Min Power** and **Max Power**.
- **Enchantments window** — for that item and power level, lists every available enchantment with its level, rarity, chance of being selected and any exclusivities. Clues limit how many entries are revealed; once all are visible the text changes.
- **Power slider** — selects a simulated power level; it jumps to the middle of the chosen slot's range and can only move between that slot's Min Power and Max Power.
- **Rarity weights** — each rarity's weight; an enchantment's chance is its weight divided by the total pool. Arcana changes these weights (hover the Arcana bar in the table GUI to see the current weights).

> [!info] Sourced — info menu
> Jar guide entries `.../entries/enchanting/table/info.json` and `seed.json`; `EnchantmentInfoScreen` / `ApothEnchantmentMenu.Arcana` in the 7.4.8 source.

## Changes to vanilla enchanting in Apotheosis

- **Experience costs** — the Enchantment Table and the anvil charge the "optimal" amount of experience points instead of a flat cost of levels.
- **Enchantability** — an item's enchantability no longer adds to final power; it gives **Arcana equal to 50% of the enchantability**. Items with no explicit enchantability now default to **1** instead of vanilla's 0; items whose enchantability is 0 can never be enchanted.
- **Exclusivity** — Sharpness is no longer exclusive with other damage enchantments, and Protection is no longer exclusive with its subtypes. Protection points are rebalanced: each point gives **2.5% damage reduction, up to 85%** (vanilla 4%, 80%).
- **Shears and tridents** — shears can receive Unbreaking, Efficiency and Fortune; tridents can receive Sharpness, Looting and Piercing, and can be crafted from an Inert Trident.
- **Enchanting seed** — every enchant at an Enchantment Table changes your seed; anything seed-based (such as which enchantments a slot offers, or which enchantments a Tome of Scrapping picks) stays the same until the seed changes.
- **Enchantment categories** — **Masterwork** enchantments need at least 55 final power; **Twisted** need at least 45; **Corrupted** need at least 65 and count as curses.

> [!info] Sourced — changes
> Jar guide entries under `.../entries/enchanting/changes/`: `experience_costs.json`, `enchantability.json`, `protection.json`, `sharpness.json`, `shears.json`, `tridents.json`; and `.../entries/enchanting/enchantments/types.json` and `.../entries/enchanting/table/seed.json`.

## Utility shelves and items

- **Seashelf of Aquatic Filtration** (`apotheosis:filtering_shelf`) — up to **six single-enchantment books** can be inserted (the same way as a chiseled bookshelf; the shelf must sit in a valid bookshelf slot). Those enchantments then never appear at the table, and the shelf gains Eterna and Arcana depending on how many books are inserted. Recipe: 4 Prismarine Bricks + 3 Prismarine Brick Slabs + an Infused Seashelf.
- **Deepshelf of Arcane Treasures** (`apotheosis:treasure_shelf`) — enables **treasure enchantments** at the table. Most curses are treasure enchantments. The mod's recipe uses a Deepshelf, gold blocks, emerald blocks and diamonds; **this pack replaces the diamond input with `kubejs:infinity_1` (Infinity 1)**, so the shelf is late-game here.
- **Tomes** — `other_tome`, `helmet_tome`, `chestplate_tome`, `leggings_tome`, `boots_tome`, `weapon_tome`, `pickaxe_tome`, `fishing_tome`, `bow_tome`: a Tome can be enchanted like a book but accepts only the enchantments for its slot; once enchanted it becomes an enchanted book.
- **Tome of Scrapping** — combine with another item in an anvil (this destroys the item) → a book with half of its enchantments (rounded up), chosen based on your Enchanting Seed.
- **Tome of Superior Scrapping** — takes **all** enchantments, still destroys the item; made by infusing a Tome of Scrapping.
- **Tome of Extraction** — takes **all** enchantments and does **not** destroy the item; made by infusing a Tome of Superior Scrapping.
- **Anvil enchants** — **Unbreaking** can be applied to anvils (each level lowers the chance of the anvil taking damage). A **Splitting** anvil splits a multi-enchantment book into single-enchantment books; an **Obliteration** anvil turns one single-enchantment book into two books one level lower. For both, throw the book into the world and drop the anvil on top of it.
- **Cobwebs** — combine in an anvil with an item to remove **all** enchantments; **Prismatic Cobwebs** remove all **curses**.

> [!info] Sourced — utility items
> Jar guide entries under `.../entries/enchanting/utility/`: `filtering.json`, `treasure.json`, `scrapping.json`, `tomes.json`, and `.../entries/enchanting/anvil/`: `splitting.json`, `obliteration.json`, `unbreaking.json`; recipes `data/apotheosis/recipes/{filtering_shelf,treasure_shelf,cobweb}.json`; item names in `assets/apotheosis/lang/en_us.json`. Pack change: `kubejs/server_scripts/recipe_change/replace_items.js` in the local 0.0.53.3 instance calls `event.replaceInput({ output: 'apotheosis:treasure_shelf' }, 'minecraft:diamond', 'kubejs:infinity_1')`; the item name "Infinity 1" is from `kubejs/assets/kubejs/lang/en_us.json`, and ForgeBase's 0.0.53.3 recipe page for Deepshelf of Arcane Treasures lists Infinity 1 in the recipe.

## Related

- [[Apotheosis]] — the mod page and which modules are on in this pack
- [[Enchantment Library]] — where to bank the enchantments once you have them
- [[Enchantments]] — every enchantment loaded in the pack, with what each one does and its max level
- [[Mob spawners]] — the spawner module
