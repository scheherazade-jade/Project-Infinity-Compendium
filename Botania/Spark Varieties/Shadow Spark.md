---
type: reference
title: Shadow Spark
summary: "Shadow Spark: 500,000 mana/tick, third upgrade tier, Runic Altar recipe."
keywords:
  - shadow spark
  - spark
  - tier 4
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:shadow_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Shadow Spark

> [!abstract] In one line
> Shadow Spark: 500,000 mana/tick, third upgrade tier, Runic Altar recipe.

The **Shadow Spark** (`botanicalextramachinery:shadow_spark`) is the third upgrade tier: **500,000 mana/tick** — 500× a Botania Spark. It is crafted on the **Runic Altar** from a Saffron Spark, four sin runes, Rune of Mana and the Shadow tier materials.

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
| Item id | `botanicalextramachinery:shadow_spark` |
| Display name | Shadow Spark |
| Entity / item class | `EntityShadowManaSpark` / `ItemShadowManaSpark` |
| Transfer rate | **500,000 mana/tick** (`SparkTier.shadowSpark`) |
| Per second (**My inference**) | 10,000,000/s |
| Tooltip | `Transfers 500.000 mana` |
| Recipe | Runic Altar, **500,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** — **500,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Envy | 1 |
| Rune of Greed | 1 |
| Rune of Sloth | 1 |
| Rune of Gluttony | 1 |
| Rune of Mana | 1 |
| Saffron Spark | 1 |
| Shadow Block (`shadow_ingot_block`) | 1 |
| Shadow ingot (`shadow_ingot`) | 1 |
| Shadow Dragonstone Block (`shadow_dragonstone_block`) | 1 |

The pack does not change this spark recipe or any of its five runes (ForgeBase 0.0.53.3 lists the spark recipe as **Mod recipe**).

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At **500,000/tick**:

- **Recessive:** up to 500,000 mana/tick per target, limited by source mana and target space.
- **Dispersive:** up to `min(500,000, item's missing mana)` per tick to one chosen item; passes the Shadow Spark item to `canReceiveManaFromItem`.
- **Dominant:** donor registration path; the donor's own rate governs the link.
- **Isolated:** builds no lists and stays out of Dominant/Recessive links.
- **Extra-machine caveat:** Extra sparks attached to an `ExtraBotanicalTile` other than the Greenhouse do not push mana out, and none pushes into a Greenhouse — see [[Spark Varieties]].

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Shadow Spark item; no offhand-dye on placement — dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Shadow Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest strips the Augment first, then removes the spark.
- Breaking the block drops the Shadow Spark and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; Runic Altar recipe unchanged by the pack (ForgeBase 0.0.53.3: **Mod recipe**).
- **Quest chain:** fourth quest, depends on the Saffron Spark quest; asks for 1 Shadow Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:shadow_spark`.
- **Uses:** ingredient in the mod's **Crimson Spark** recipe, the pack's **Creative Mana Battery** (`creative_mana_batterie.js`) and the **Creative Thruster** (`creative_thruster.js`, key E).
- **Pack FAQ:** listed among the seven stronger sparks in `07.faq_mana_transport_botania.md`.

> [!info] Sourced
> Entity and item: [`EntityShadowManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityShadowManaSpark.java), [`ItemShadowManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemShadowManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L19). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `runic_altar/shadow_spark.json` in the repo and 1.3.0.7 jar; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`botania.snbt`, `pregenerated_emc.json`, `creative_mana_batterie.js`, `creative_thruster.js`, FAQ). ForgeBase: [Shadow Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/shadow_spark) verified 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [`EntityShadowManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityShadowManaSpark.java), `LibXServerConfig.java` | 500,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/shadow_spark.json` | Recipe and 500,000 mana cost |
| 0.0.53.3 pack zip | Quest chain, no EMC, Creative Mana Battery/Creative Thruster uses |
| [ForgeBase — Shadow Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/shadow_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Saffron Spark]] — previous tier and recipe ingredient
- [[Crimson Spark]] — next tier, made from this spark
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
