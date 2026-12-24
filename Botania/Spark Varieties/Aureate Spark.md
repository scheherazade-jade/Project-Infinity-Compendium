---
type: reference
title: Aureate Spark
summary: "Aureate Spark: 2,500,000 mana/tick, fifth tier, Runic Altar recipe."
keywords:
  - aureate spark
  - spark
  - tier 5
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:aureate_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Aureate Spark

> [!abstract] In one line
> Aureate Spark: 2,500,000 mana/tick, fifth tier, Runic Altar recipe.

The **Aureate Spark** (`botanicalextramachinery:aureate_spark`) is the fifth upgrade tier: **2,500,000 mana/tick** — 2,500× a Botania Spark. It is crafted on the **Runic Altar** from a Crimson Spark, three sin runes, Rune of Mana and the Aureate tier materials. Its only recipe use is as the ingredient for the final Mazarine Spark.

## On this page

- [[#At a glance]]
- [[#Recipe]]
- [[#What it does]]
- [[#Using it]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Item id | `botanicalextramachinery:aureate_spark` |
| Display name | Aureate Spark |
| Entity / item class | `EntityAureateManaSpark` / `ItemAureateManaSpark` |
| Transfer rate | **2,500,000 mana/tick** (`SparkTier.aureateSpark`) |
| Per second (**My inference**) | 50,000,000/s |
| Tooltip | `Transfers 2.500.000 mana` |
| Recipe | Runic Altar, **2,000,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** — **2,000,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Lust | 1 |
| Rune of Pride | 1 |
| Rune of Wrath | 1 |
| Rune of Mana | 1 |
| Crimson Spark | 1 |
| Aureate Block (`aureate_ingot_block`) | 1 |
| Aureate ingot (`aureate_ingot`) | 1 |
| Aureate Dragonstone Block (`aureate_dragonstone_block`) | 1 |

The pack does not change this spark recipe or its runes (ForgeBase 0.0.53.3 lists it as **Mod recipe**).

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At **2,500,000/tick**:

- **Recessive:** up to 2,500,000 mana/tick per target, limited by source mana and target space.
- **Dispersive:** up to `min(2,500,000, item's missing mana)` per tick to one chosen item; passes the Aureate Spark item to `canReceiveManaFromItem`.
- **Dominant:** donor registration path; the donor's own rate governs the link.
- **Isolated:** builds no lists and stays out of Dominant/Recessive links.
- **Extra-machine caveat:** Extra sparks attached to an `ExtraBotanicalTile` other than the Greenhouse do not push mana out, and none pushes into a Greenhouse — see [[Spark Varieties]].

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Aureate Spark item; no offhand-dye on placement — dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Aureate Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest strips the Augment first, then removes the spark.
- Breaking the block drops the Aureate Spark and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; Runic Altar recipe unchanged by the pack (ForgeBase 0.0.53.3: **Mod recipe**).
- **Quest chain:** sixth quest, depends on the Crimson Spark quest; asks for 1 Aureate Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:aureate_spark`.
- **Uses:** ingredient in the final **Mazarine Spark** Runic Altar recipe. No pack endgame script uses Aureate Spark itself (the EndGame scripts use Aureate's *dragonstone/ingot blocks*, not the spark); the pack FAQ lists it among the seven stronger sparks.

> [!info] Sourced
> Entity and item: [`EntityAureateManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityAureateManaSpark.java), [`ItemAureateManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemAureateManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L21). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `runic_altar/aureate_spark.json` in the repo and 1.3.0.7 jar; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`botania.snbt`, `pregenerated_emc.json`, FAQ, scripts searched for `aureate_spark`: no endgame recipe uses it). ForgeBase: [Aureate Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/aureate_spark) verified 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [`EntityAureateManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityAureateManaSpark.java), `LibXServerConfig.java` | 2,500,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/aureate_spark.json`, `mazarine_spark.json` | Recipe, 2,000,000 mana cost, Mazarine Spark ingredient use |
| 0.0.53.3 pack zip | Quest chain, no EMC, no endgame spark use |
| [ForgeBase — Aureate Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/aureate_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Crimson Spark]] — previous tier and recipe ingredient
- [[Mazarine Spark]] — next tier, made from this spark
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
