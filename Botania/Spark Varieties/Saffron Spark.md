---
type: reference
title: Saffron Spark
summary: "Saffron Spark: 100,000 mana/tick, second upgrade tier, Runic Altar recipe."
keywords:
  - saffron spark
  - spark
  - tier 3
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:saffron_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Saffron Spark

> [!abstract] In one line
> Saffron Spark: 100,000 mana/tick, second upgrade tier, Runic Altar recipe.

The **Saffron Spark** (`botanicalextramachinery:saffron_spark`) is the second upgrade tier: **100,000 mana/tick** — 100× a Botania Spark. It is crafted on the **Runic Altar** from a Malachite Spark, the four seasonal runes, Rune of Mana and the Saffron tier materials.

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
| Item id | `botanicalextramachinery:saffron_spark` |
| Display name | Saffron Spark |
| Entity / item class | `EntitySaffronManaSpark` / `ItemSaffronManaSpark` |
| Transfer rate | **100,000 mana/tick** (`SparkTier.saffronSpark`) |
| Per second (**My inference**) | 2,000,000/s |
| Tooltip | `Transfers 100.000 mana` |
| Recipe | Runic Altar, **150,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** — **150,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Spring | 1 |
| Rune of Summer | 1 |
| Rune of Autumn | 1 |
| Rune of Winter | 1 |
| Rune of Mana | 1 |
| Malachite Spark | 1 |
| Saffron Block (`saffron_ingot_block`) | 1 |
| Saffron ingot (`saffron_ingot`) | 1 |
| Saffron Dragonstone Block (`saffron_dragonstone_block`) | 1 |

Project Infinity changes **Rune of Winter** (`replace_items.js`: EnderIO `cake_base` instead of Cake), so that rune's recipe differs from the mod's default. The spark recipe is the mod's own (**Mod recipe** on ForgeBase at 0.0.53.3) and no KubeJS script touches it.

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At **100,000/tick**:

- **Recessive:** up to 100,000 mana/tick per target, bounded by the source pool and target space.
- **Dispersive:** up to `min(100,000, item's missing mana)` per tick to one chosen item; uses the Saffron Spark item for `canReceiveManaFromItem`.
- **Dominant:** donor registration path; the donor's own rate sets the link rate.
- **Isolated:** no lists, excluded from Dominant/Recessive links.
- **Extra-machine caveat:** Extra sparks attached to an `ExtraBotanicalTile` other than the Greenhouse do not push mana out, and none pushes into a Greenhouse — see [[Spark Varieties]].

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Saffron Spark item; there is no offhand-dye on placement — dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Saffron Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest strips the Augment, then removes the spark.
- Breaking the block drops the Saffron Spark and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; the Runic Altar recipe is unchanged by the pack (ForgeBase 0.0.53.3: **Mod recipe**).
- **Quest chain:** third quest, depends on the Malachite Spark quest; asks for 1 Saffron Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:saffron_spark`.
- **Uses:** ingredient in the mod's **Shadow Spark** recipe and in its **Speed Catalyst** recipe (`catalyst_speed`: Basic catalyst, 2 iron ingots, 3 redstone blocks, 1 Saffron Spark); also in the pack's **Creative Mana Battery** (`creative_mana_batterie.js`).
- **Pack FAQ:** listed among the seven stronger sparks in `07.faq_mana_transport_botania.md`.

> [!info] Sourced
> Entity and item: [`EntitySaffronManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntitySaffronManaSpark.java), [`ItemSaffronManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemSaffronManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L18). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `runic_altar/saffron_spark.json` in the repo and 1.3.0.7 jar; catalyst: `catalyst_speed.json`; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`replace_items.js` winter rune rule, `botania.snbt`, `pregenerated_emc.json`, `creative_mana_batterie.js`, FAQ). ForgeBase: [Saffron Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/saffron_spark) verified 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [`EntitySaffronManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntitySaffronManaSpark.java), `LibXServerConfig.java` | 100,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/saffron_spark.json`, `catalyst_speed.json` | Recipe, 150,000 mana cost, catalyst use |
| 0.0.53.3 pack zip | Quest chain, no EMC, Creative Mana Battery use, Rune of Winter override |
| [ForgeBase — Saffron Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/saffron_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Malachite Spark]] — previous tier and recipe ingredient
- [[Shadow Spark]] — next tier, made from this spark
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
