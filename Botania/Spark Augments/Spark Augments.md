---
type: index
title: Spark Augments
summary: "The four Botania Spark Augments, one per Spark: ids, runes, effects and Spark rules."
keywords:
  - spark augment
  - spark
  - spark tinkerer
  - botania
  - index
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botania
  - mana
  - spark-augment
---

# Spark Augments

> [!abstract] In one line
> The four Botania Spark Augments, one per Spark: ids, runes, effects and Spark rules.

Botania adds **exactly four Spark Augments** — item upgrades applied to a **Spark** entity. A Spark can carry **one** Augment at a time, and the four split the jobs between them: drain a pool into a player's mana items, pull mana from other pools into its own, push its own pool out to other sparks, or opt out of the pull/push network while still feeding blocks that draw from sparks.

| Augment | Item id | Rune | Effect | Note |
|---|---|---|---|---|
| **Spark Augment: Dispersive** | `botania:spark_upgrade_dispersive` | Rune of Water | Drains its attached pool into nearby players' mana items | [[Dispersive]] |
| **Spark Augment: Dominant** | `botania:spark_upgrade_dominant` | Rune of Fire | Pulls mana from nearby un-augmented sparks on Mana Pools into its own pool | [[Dominant]] |
| **Spark Augment: Recessive** | `botania:spark_upgrade_recessive` | Rune of Earth | Pushes mana from its pool into nearby un-augmented or Dispersive sparks | [[Recessive]] |
| **Spark Augment: Isolated** | `botania:spark_upgrade_isolated` | Rune of Air | Stops interaction with Dominant and Recessive sparks, while still feeding blocks served by the spark network | [[Isolated]] |

## On this page

- [[#The shared recipe]]
- [[#The Spark itself]]
- [[#Applying an augment]]
- [[#How sparks move mana]]
- [[#Spark Tinkerer]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## The shared recipe

All four are **shapeless** recipes with the same two base ingredients and one elemental rune:

| Ingredient | Count |
|---|---|
| **Pixie Dust** | 1 |
| Any **Manasteel Ingot** (`botania:manasteel_ingots`) | 1 |
| Elemental rune — Water, Fire, Earth or Air, matching the Augment | 1 |

Pixie Dust is an **elven trade** (1 Mana Pearl → 1 Pixie Dust), so the Augments sit behind the [[Elven Gateway Core]]. Each rune is a **Runic Altar** recipe costing **5,200 mana** and yielding **2** runes, with Mana Dust (`botania:mana_dusts`) and any Manasteel Ingot as two of the five ingredients:

| Rune | Other Runic Altar ingredients | Pack change |
|---|---|---|
| **Rune of Water** | Bone Meal, Sugar Cane, **Mana String** | Pack override: Mana String replaces the mod's Fishing Rod |
| **Rune of Fire** | Nether Brick, Gunpowder, Nether Wart | None |
| **Rune of Earth** | Stone, Coal Block, any Mushroom (brown or red) | None |
| **Rune of Air** | Any wool carpet, Feather, String | None |

The four Augment recipes themselves are **unchanged by the pack**; ForgeBase's item pages for 0.0.53.3 list all four as the mod's own recipes.

## The Spark itself

Every Augment goes on a **Spark** (`botania:spark`). Its recipe is the one pack-rewritten item in this system:

```
 P
BNB
 P
```

| Symbol | Ingredient |
|---|---|
| **P** | Any petal (`botania:petals`) |
| **B** | Blaze Powder |
| **N** | **Iron Nugget** — the pack replaces the mod's Gold Nugget |
| Result | 1 Spark |

| Fact | Value |
|---|---|
| Item id | `botania:spark` |
| Mana transfer per link | **1,000 mana/tick** (20,000/s) |
| Scan range | **12 blocks** (`SPARK_SCAN_RANGE = 12`, a ±12 box around the spark) |
| Network colour | Default **white**; dye sets a colour. Sparks of different colours never interact. |
| Placement | Right-click the top of a block that accepts a spark (`SparkAttachable`) — in base Botania a Mana Pool, Terrestrial Agglomeration Plate or Mana Enchanter |
| Dyeing | Right-click a spark with dye, or place it with dye in the offhand; one dye is consumed |
| Invisibility | Right-click with Phantom Ink |
| Inspect links | Right-click the spark with a Wand of the Forest |
| Remove augment | **Sneak-right-click** the spark with a Wand of the Forest — drops the Augment and leaves a plain Spark |
| Remove spark | Sneak-right-click a plain Spark with a Wand of the Forest, or break the block under it; the Spark (and its Augment, if any) drops |

## Applying an augment

1. Right-click a **Spark** with the Augment item. The Spark must have **no Augment** (`NONE`); clicking one that already has one does nothing.
2. The Augment is consumed and the Spark's upgrade is set. One Augment per Spark, and it cannot be swapped by hand — strip the old one with the Wand of the Forest first (or use a Spark Tinkerer).
3. Breaking the block under an augmented Spark drops the Spark and its Augment separately.

> [!warning] Source conflict — "Mana Pools only"
> The Lexica's Spark Augments entry says Augments **can only be applied to Sparks that lie on Mana Pools** (`botania.page.sparkUpgrades0`), and the `SparkAttachable` Javadoc repeats that a Spark needs a `ManaPool` at the same position to have upgrades. In the shipped build, `ManaSparkEntity.interact` applies an Augment whenever the Spark's upgrade is `NONE`; there is **no Mana Pool check** in the click handler. **My inference:** the pool-only line is the documented rule, not an enforced gate in this build; Dominant does still require a `ManaPool` on its source sparks, while Recessive does not require its targets to be Mana Pools. Treat Mana Pools as the supported setup.

## How sparks move mana

A Spark has no single universal "send to nearby sparks" behaviour — what moves depends on the upgrade type:

| Upgrade | Transfer lists built |
|---|---|
| **None (plain)** | No automatic pool-to-pool list. Blocks that want mana (Terrestrial Agglomeration Plate, Mana Enchanter) call `registerTransfer` on nearby pool sparks while active, which makes those pool sparks feed the block's own spark on demand. |
| **Dispersive** | No spark-to-spark links; it drains its own attached receiver directly into players' mana items. |
| **Dominant** | Builds an **inbound** list: nearby same-colour sparks whose upgrade is `NONE` and whose attached receiver is a `ManaPool`. |
| **Recessive** | Builds an **outgoing** list: nearby same-colour sparks whose upgrade is `NONE` or `DISPERSIVE`. |
| **Isolated** | Builds neither list; excluded from being a Dominant source or a Recessive target. |

**Transfer maths** (`TRANSFER_RATE = 1000`):

- **Outgoing** (Recessive, and registered plain pool sparks): the source offers `min(1,000 × links, its current mana)`, split across valid targets up to each target's `getAvailableSpaceForMana()`. That is up to **1,000 mana/tick per link**.
- **Inbound** (Dominant): the receiving spark takes `min(1,000 × links, its own available space)` from its sources, sorted **lowest current mana first**, each source limited by its own mana. Again up to **1,000 mana/tick per link**.
- Targets or sources that are full, empty, dead, on another colour or no longer attached are filtered out.

## Spark Tinkerer

The **Spark Tinkerer** (`botania:spark_changer`, class `SparkTinkererBlock`) is the automation block for Augments.

| Fact | Value |
|---|---|
| Recipe | `ESE` / `SRS` — 2 Elementium Ingots (`botania:elementium_ingots`), 2 Livingrock, 1 Redstone |
| Storage | One Augment; stack size 1; right-click with an Augment inserts it, right-click again retrieves it |
| Connection | Scans only the **four horizontal neighbours** for an attached spark; it does not look up or down |
| Redstone | On a **rising edge**, randomly picks a connected spark whose upgrade differs and swaps its Augment with the one stored |
| Automation | Hoppers and other automation can insert and extract the stored Augment |
| Comparator output | `0` empty, `2` Dispersive, `3` Dominant, `4` Recessive, `5` Isolated |

> [!info] Sourced
> The four Augments, their names and ids: `SparkUpgradeType.java`, `SparkAugmentItem.java`, `BotaniaItems.java#L304-L308` and the item strings in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Recipes: [`spark_upgrade_dispersive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dispersive.json), [`spark_upgrade_dominant.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dominant.json), [`spark_upgrade_recessive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_recessive.json), [`spark_upgrade_isolated.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_isolated.json), [`spark.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark.json), [`spark_changer.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_changer.json); rune recipes in [`runic_altar/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar); Pixie Dust elven trade in [`pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json). Mechanics: [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) (`TRANSFER_RATE` L57, `tick` L90, Dispersive branch L111, Dominant branch L176, `updateTransfers` L266, `dropAndKill` L322, `interact` L338, `filterTransfers` L412, `setUpgrade` L484), [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java#L21) (`SPARK_SCAN_RANGE = 12`), [`SparkBaseEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/SparkBaseEntity.java#L39) (default network colour 0 / white), [`ManaSparkItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaSparkItem.java), [`SparkTinkererBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/SparkTinkererBlock.java) and [`SparkTinkererBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/SparkTinkererBlockEntity.java). Lexica text: [`sparks.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/sparks.json), [`spark_upgrades.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_upgrades.json), [`spark_changer.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_changer.json) and the `botania.page.spark*` / `botania.page.sparkChanger*` strings in `en_us.json`. The pool-only rule is `botania.page.sparkUpgrades0` and the Javadoc in [`SparkAttachable.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkAttachable.java). Banner patterns: `SparkAugmentItem.getBannerPattern` and `data/botania/tags/banner_pattern/pattern_item/spark_*.json`.

## Project Infinity notes

- The pack ships **Botania 1.20.1-456-FORGE**; the four Augments and the Spark Tinkerer are present and unchanged ([[Sources]] checks the 0.0.53.3 Botania version).
- **Spark recipe changed:** the pack swaps **Gold Nugget → Iron Nugget** in `botania:spark` (`kubejs/server_scripts/recipe_change/replace_items.js`, still present on the 0.0.53.3 main branch). ForgeBase marks the Spark recipe "Changed by the pack".
- **Augment recipes unchanged:** ForgeBase's 0.0.53.3 item pages list all four Augments as "Mod recipe"; no KubeJS recipe script in the pack touches `spark_upgrade_*`. The only related pack recipe override is **Rune of Water** (`kubejs/data/botania/recipes/runic_altar/water.json`), which changes the Fishing Rod to **Mana String**.
- **Botania quest 55 "Spark Augments"** accepts **any one** of the four as its task (an `itemfilters:or` of all four). It rewards 1 Terrasteel Ingot and 1 Apotheotic Coin. **Quest 42 "Sparks"** asks for 2 Sparks and states the 1,000 mana/tick (20,000/s) transfer rate and 12-block radius. **Quest 80 "Mana Collector"** says extracting the collector's mana most likely needs a **Recessive Spark Augment**.
- The pack's KubeJS FAQ (`07.faq_mana_transport_botania.md`) recommends a **Recessive** Augment on the main Mana Pool or mana battery to push mana to other pools automatically, and lists the four Botania Augments alongside Botanical Extra Machinery's stronger spark tiers.
- **ProjectE:** `botania:spark` has **EMC 1,580** in the 0.0.53.2 `pregenerated_emc.json` (unchanged in 0.0.53.3 per [[Sources]]); none of the four Augments or the Spark Tinkerer has an EMC entry.
- **Also:** each Augment is a Loom banner-pattern item — the Dispersive, Dominant, Recessive and Isolated Symbols.

## Sources

| Source | Supports |
|---|---|
| [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) | Advance logic, transfer rates and lists, interaction, removal drops, filter rules |
| [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java) | 12-block spark scan range |
| [`ManaSparkItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaSparkItem.java), [`SparkBaseEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/SparkBaseEntity.java) | Placement, dye offhand, network colour, attachment position |
| [`SparkTinkererBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/SparkTinkererBlock.java), [`SparkTinkererBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/SparkTinkererBlockEntity.java) | Tinkerer insertion, redstone swap, adjacency, comparator output |
| [`SparkUpgradeType.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkUpgradeType.java), [`SparkAugmentItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/SparkAugmentItem.java) | Four types, banner patterns |
| Generated recipes `spark*.json` and `runic_altar/*.json`, `elven_trade/pixie_dust.json` | Crafting ingredients and yields |
| Lexica `mana/sparks.json`, `mana/spark_upgrades.json`, `mana/spark_changer.json` and `en_us.json` | In-game text, taglines, item names, the Mana Pools rule |
| Project Infinity 0.0.53.2 pack zip | `replace_items.js`, `runic_altar/water.json`, quests 42/55/80, EMC, FAQ guide |
| [ForgeBase — Spark](https://forgebase.johnhalls.com/projectinfinity/items/botania/spark) and the four Augment / Spark Tinkerer item pages | Pack recipes at 0.0.53.3: Spark changed to Iron Nugget; Augments and Tinkerer unchanged |

## Related

- [[Dispersive]] — Augment: charges nearby players' mana items
- [[Dominant]] — Augment: pulls mana from plain pool sparks
- [[Recessive]] — Augment: pushes its pool out to other sparks
- [[Isolated]] — Augment: opts out of Dominant/Recessive interactions
- [[Mana generation]] — where sparks fit in the mana transport ceiling
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gate
- [[Home]]

Back to [[Home]].
