---
type: reference
title: Mazarine Spark
summary: "Mazarine Spark: 5,000,000 mana/tick, final tier, Infinity Mana Catalyst ingredient."
keywords:
  - mazarine spark
  - spark
  - tier 7
  - infinity mana catalyst
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:mazarine_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Mazarine Spark

> [!abstract] In one line
> Mazarine Spark: 5,000,000 mana/tick, final tier, Infinity Mana Catalyst ingredient.

The **Mazarine Spark** (`botanicalextramachinery:mazarine_spark`) is the final and fastest tier: **5,000,000 mana/tick** — 5,000× a Botania Spark. It is crafted on the **Runic Altar** from an Aureate Spark, four sin runes, Rune of Mana and the Mazarine tier materials. It is the spark asked for by the pack's **Infinity Mana Catalyst** recipe.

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
| Item id | `botanicalextramachinery:mazarine_spark` |
| Display name | Mazarine Spark |
| Entity / item class | `EntityMazarineManaSpark` / `ItemMazarineManaSpark` |
| Transfer rate | **5,000,000 mana/tick** (`SparkTier.mazarineSpark`) |
| Per second (**My inference**) | 100,000,000/s |
| Tooltip | `Transfers 5.000.000 mana` |
| Recipe | Runic Altar, **2,500,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** — **2,500,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Envy | 1 |
| Rune of Greed | 1 |
| Rune of Sloth | 1 |
| Rune of Gluttony | 1 |
| Rune of Mana | 1 |
| Aureate Spark | 1 |
| Mazarine Block (`mazarine_ingot_block`) | 1 |
| Mazarine ingot (`mazarine_ingot`) | 1 |
| Mazarine Dragonstone Block (`mazarine_dragonstone_block`) | 1 |

The pack does not change this spark recipe or its runes. ForgeBase flags the recipe as **Mod recipe** at 0.0.53.3; the pack's changed list contains recipes *using* the spark, not the spark's own recipe.

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At **5,000,000/tick**:

- **Recessive:** up to 5,000,000 mana/tick per target, limited by source mana and target space.
- **Dispersive:** up to `min(5,000,000, item's missing mana)` per tick to one chosen item; passes the Mazarine Spark item to `canReceiveManaFromItem`.
- **Dominant:** donor registration path; the donor's own rate governs the link.
- **Isolated:** builds no lists and stays out of Dominant/Recessive links.
- **Extra-machine caveat:** Extra sparks attached to an `ExtraBotanicalTile` other than the Greenhouse do not push mana out, and none pushes into a Greenhouse — see [[Spark Varieties]].

At this tier the per-tick cap exceeds a standard Botania Mana Pool's **1,000,000** capacity many times over; the actual transfer is bounded by the source's stored mana and the target's available space (**My inference**).

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Mazarine Spark item; no offhand-dye on placement — dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Mazarine Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest strips the Augment first, then removes the spark.
- Breaking the block drops the Mazarine Spark and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; the Runic Altar recipe itself is unchanged by the pack.
- **Quest chain:** final (seventh) quest, depends on the Aureate Spark quest; asks for 1 Mazarine Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:mazarine_spark`.
- **Uses:** the pack's **Infinity Mana Catalyst** recipe (`infinity_mana_catalyst.js`, recipe id `botanicalextramachinery:catalyst_mana_infinity`, Extended Crafting shaped table) uses Mazarine Spark as key A. The pack removes the mod's own `catalyst_mana_infinity` recipe and adds this replacement. The mod's own recipe also used 4 Mazarine Sparks + 4 Mazarine Dragonstone Blocks + 1 Basic catalyst.
- **Pack FAQ:** listed as the last of the seven stronger sparks in `07.faq_mana_transport_botania.md`.

> [!info] Sourced
> Entity and item: [`EntityMazarineManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityMazarineManaSpark.java), [`ItemMazarineManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemMazarineManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L22). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `runic_altar/mazarine_spark.json` in the repo and 1.3.0.7 jar; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`botania.snbt`, `pregenerated_emc.json`, `infinity_mana_catalyst.js`, `remove_recipes.js`, FAQ). ForgeBase: [Mazarine Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/mazarine_spark) and [Infinity Mana Catalyst](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/catalyst_mana_infinity) verified 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [`EntityMazarineManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityMazarineManaSpark.java), `LibXServerConfig.java` | 5,000,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/mazarine_spark.json`, `catalyst_mana_infinity.json` | Recipe, 2,500,000 mana cost, catalyst use |
| 0.0.53.3 pack zip | Quest chain, no EMC, Infinity Mana Catalyst replacement |
| [ForgeBase — Mazarine Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/mazarine_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Aureate Spark]] — previous tier and recipe ingredient
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
