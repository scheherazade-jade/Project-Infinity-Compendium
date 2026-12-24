---
type: reference
title: Crimson Spark
summary: "Crimson Spark: 1,000,000 mana/tick, fourth upgrade tier, Runic Altar recipe."
keywords:
  - crimson spark
  - spark
  - tier 5
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:crimson_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Crimson Spark

> [!abstract] In one line
> Crimson Spark: 1,000,000 mana/tick, fourth upgrade tier, Runic Altar recipe.

The **Crimson Spark** (`botanicalextramachinery:crimson_spark`) is the fourth upgrade tier: **1,000,000 mana/tick** — 1,000× a Botania Spark, and enough to empty a full standard Botania Mana Pool (1,000,000 mana) in one tick if the destination has room (**My inference**). It is crafted on the **Runic Altar** from a Shadow Spark, three sin runes, Rune of Mana and the Crimson tier materials.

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
| Item id | `botanicalextramachinery:crimson_spark` |
| Display name | Crimson Spark |
| Entity / item class | `EntityCrimsonManaSpark` / `ItemCrimsonManaSpark` |
| Transfer rate | **1,000,000 mana/tick** (`SparkTier.crimsonSpark`) |
| Per second (**My inference**) | 20,000,000/s |
| Tooltip | `Transfers 1.000.000 mana` |
| Recipe | Runic Altar, **1,000,000 mana** → 1 |
| Placement | Top of a `SparkAttachable` block |
| Augments | Accepts all four Botania [[Spark Augments]] |

## Recipe

**Runic Altar** — **1,000,000 mana**, output **1**:

| Ingredient | Count |
|---|---|
| Rune of Lust | 1 |
| Rune of Pride | 1 |
| Rune of Wrath | 1 |
| Rune of Mana | 1 |
| Shadow Spark | 1 |
| Crimson Block (`crimson_ingot_block`) | 1 |
| Crimson ingot (`crimson_ingot`) | 1 |
| Crimson Dragonstone Block (`crimson_dragonstone_block`) | 1 |

Note that this recipe uses **four** runes (Lust, Pride, Wrath, Mana), not five. The pack does not change this spark recipe or its runes (ForgeBase 0.0.53.3 lists it as **Mod recipe**).

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: Botania spark networks and 12-block scan box, same dye/Phantom Ink/Wand handling, and all four Botania Augments. At **1,000,000/tick**:

- **Recessive:** up to 1,000,000 mana/tick per target, limited by source mana and target space.
- **Dispersive:** up to `min(1,000,000, item's missing mana)` per tick to one chosen item; passes the Crimson Spark item to `canReceiveManaFromItem`.
- **Dominant:** donor registration path; the donor's own rate governs the link.
- **Isolated:** builds no lists and stays out of Dominant/Recessive links.
- **Extra-machine caveat:** Extra sparks attached to an `ExtraBotanicalTile` other than the Greenhouse do not push mana out, and none pushes into a Greenhouse — see [[Spark Varieties]].

## Using it

- **Place:** right-click the top face of a `SparkAttachable` block with the Crimson Spark item; no offhand-dye on placement — dye the placed spark afterwards.
- **Augment:** right-click an unaugmented Crimson Spark with a Botania Spark Augment; sneak-right-click with a Wand of the Forest strips the Augment first, then removes the spark.
- Breaking the block drops the Crimson Spark and its Augment.

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; Runic Altar recipe unchanged by the pack (ForgeBase 0.0.53.3: **Mod recipe**).
- **Quest chain:** fifth quest, depends on the Shadow Spark quest; asks for 1 Crimson Spark and rewards **1 Apotheotic Coin**.
- **ProjectE:** no EMC entry for `botanicalextramachinery:crimson_spark`.
- **Uses:** ingredient in the mod's **Aureate Spark** recipe, the pack's **Creative Mana Battery** (`creative_mana_batterie.js`) and the **Creative Vending Upgrade** (`creative_vending_upgrade.js`, key N).
- **Pack FAQ:** listed among the seven stronger sparks in `07.faq_mana_transport_botania.md`.

> [!info] Sourced
> Entity and item: [`EntityCrimsonManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityCrimsonManaSpark.java), [`ItemCrimsonManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemCrimsonManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L20). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipe: `runic_altar/crimson_spark.json` in the repo and 1.3.0.7 jar; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`botania.snbt`, `pregenerated_emc.json`, `creative_mana_batterie.js`, `creative_vending_upgrade.js`, FAQ). ForgeBase: [Crimson Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/crimson_spark) verified 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [`EntityCrimsonManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityCrimsonManaSpark.java), `LibXServerConfig.java` | 1,000,000/tick rate and item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick/augment behaviour and Extra machinery caveat |
| `runic_altar/crimson_spark.json` | Recipe and 1,000,000 mana cost |
| 0.0.53.3 pack zip | Quest chain, no EMC, Creative Mana Battery/Creative Vending Upgrade uses |
| [ForgeBase — Crimson Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/crimson_spark) | 0.0.53.3 recipe unchanged |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Shadow Spark]] — previous tier and recipe ingredient
- [[Aureate Spark]] — next tier, made from this spark
- [[Spark Augments]]
- [[Mana generation]]
- [[Home]]

Back to [[Home]].
