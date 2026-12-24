---
type: reference
title: Malachite Spark
summary: "Malachite Spark: 25,000 mana/tick, first upgrade tier, Runic Altar recipe."
keywords:
  - malachite spark
  - spark
  - tier 2
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:malachite_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Malachite Spark

> [!abstract] In one line
> Malachite Spark: 25,000 mana/tick, first upgrade tier, Runic Altar recipe.

The **Malachite Spark** (`botanicalextramachinery:malachite_spark`) is the first upgrade over the Base Spark: **25,000 mana/tick** — 25× a Botania Spark — and the entry point to the mod's Malachite tier. It is crafted on the **Runic Altar** from a Base Spark, the four elemental runes, Rune of Mana, and the Malachite tier materials.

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
| Item id | `botanicalextramachinery:malachite_spark` |
| Display name | Malachite Spark |
| Entity / item class | `EntityMalachiteManaSpark` / `ItemMalachiteManaSpark` |
| Transfer rate | **25,000 mana/tick** (`SparkTier.malachiteSpark`) |
| Per second (**My inference**) | 500,000/s |
| Tooltip | `Transfers 25.000 mana` |
| Recipe | Runic Altar, **50,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** (Botania recipe type; the Extra Machinery tiered Runic Altars can also run it) — **50,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Water | 1 |
| Rune of Fire | 1 |
| Rune of Earth | 1 |
| Rune of Air | 1 |
| Rune of Mana | 1 |
| Base Spark | 1 |
| Malachite Block (`malachite_ingot_block`) | 1 |
| Malachite ingot (`malachite_ingot`) | 1 |
| Malachite Dragonstone Block (`malachite_dragonstone_block`) | 1 |

The **Rune of Water** recipe is changed by Project Infinity: it uses **Mana String** instead of the mod's Fishing Rod (`kubejs/data/botania/recipes/runic_altar/water.json`). The other four runes are not overridden by the pack. The spark recipe itself is the mod's own (**Mod recipe** on ForgeBase at 0.0.53.3) and no KubeJS script changes it.

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: same Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At its **25,000/tick** rate:

- A **Recessive** Augment lets it push up to 25,000 mana/tick **per target** (`min(25,000 × targets, source mana)`), limited by each target's free space.
- A **Dispersive** Augment uses its own `getSparkItem()` (the Malachite Spark item) and caps each chosen item at `min(25,000, missing mana)` per tick, one item per tick.
- A **Dominant** Augment registers donors at one per tick; the donor's own rate governs that link.
- An **Isolated** Augment builds no lists and keeps it out of Dominant/Recessive links.
- **Extra-machine caveat:** an Extra spark attached to an `ExtraBotanicalTile` other than the Greenhouse does not push mana out, and none pushes into a Greenhouse; see [[Spark Varieties]].

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Malachite Spark item. There is no offhand-dye placement; dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Malachite Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest removes the Augment first, then the spark.
- Breaking the block drops the Malachite Spark item and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; recipe unchanged by the pack (ForgeBase 0.0.53.3: **Mod recipe**).
- **Quest chain:** second quest, depends on the Base Spark quest; asks for 1 Malachite Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:malachite_spark`.
- **Uses:** ingredient in the mod's **Saffron Spark** Runic Altar recipe and in the pack's **Creative Mana Battery** (`creative_mana_batterie.js`).
- **Pack FAQ:** listed as one of the seven stronger sparks in `07.faq_mana_transport_botania.md`.

> [!info] Sourced
> Entity and item: [`EntityMalachiteManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityMalachiteManaSpark.java), [`ItemMalachiteManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemMalachiteManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L17). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `src/main/resources/data/botanicalextramachinery/recipes/runic_altar/malachite_spark.json` in the repo and the 1.3.0.7 jar; Lexica page in [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`replace_items.js` water rune rule, `botania.snbt`, `pregenerated_emc.json`, `creative_mana_batterie.js`, FAQ). ForgeBase: [Malachite Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/malachite_spark).

## Sources

| Source | Supports |
|---|---|
| [`EntityMalachiteManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityMalachiteManaSpark.java), `LibXServerConfig.java` | 25,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/malachite_spark.json` | Recipe and 50,000 mana cost |
| 0.0.53.3 pack zip | Quest chain, no EMC, Creative Mana Battery use, Rune of Water override |
| [ForgeBase — Malachite Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/malachite_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Base Spark]] — previous tier and recipe ingredient
- [[Saffron Spark]] — next tier, made from this spark
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
