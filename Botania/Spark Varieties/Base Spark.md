---
type: reference
title: Base Spark
summary: "Base Spark: 1,000 mana/tick, first of seven tiers, converts from Botania's Spark."
keywords:
  - base spark
  - spark
  - tier 1
  - botanical extra machinery
  - mana
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
item_id: botanicalextramachinery:base_spark
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Base Spark

> [!abstract] In one line
> Base Spark: 1,000 mana/tick, first of seven tiers, converts from Botania's Spark.

The **Base Spark** (`botanicalextramachinery:base_spark`) is the first rung of Botanical Extra Machinery Reforged's seven-spark ladder and the only one that matches Botania's own Spark transfer rate: **1,000 mana/tick**. The mod's Lexica calls it *"a basic sparks, which is analogous to a regular spark."* It is still a separate item and entity from `botania:spark`, so it converts one-for-one but is placed from its own item.

## On this page

- [[#At a glance]]
- [[#What it does]]
- [[#Recipe]]
- [[#Using it]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Item id | `botanicalextramachinery:base_spark` |
| Display name | Base Spark |
| Entity / item class | `EntityBaseManaSpark` / `ItemBaseManaSpark` |
| Transfer rate | **1,000 mana/tick** (`SparkTier.baseSpark`) |
| Per second (**My inference**) | 20,000/s |
| Tooltip | `Transfers 1.000 mana` (mod formatter with dot separators) |
| Recipe | Shapeless: 1 Botania Spark → 1 Base Spark · Shaped: any petal / Blaze Powder / Gold Nugget / Blaze Powder / any petal → 1 Base Spark |
| Placement | Top of a `SparkAttachable` block (Mana Pool, Terrestrial Agglomeration Plate, Mana Enchanter, Extra Machinery mana machines) |
| Augments | Accepts all four Botania [[Spark Augments]] |

## What it does

It runs the shared `EntityManaSparkPattern` behaviour described on [[Spark Varieties]]: same spark networks, same 12-block scan range, dye/Phantom Ink/Wand of the Forest handling, and all four Botania Augments. Its only tier-specific value is its transfer rate — the same **1,000 mana/tick** as Botania's Spark — and its `getSparkItem()` returns the Base Spark item (so a Dispersive Augment uses the Base Spark item in the ManaItem check, and breaking the block drops a Base Spark, not a Botania Spark).

## Recipe

Two recipes make a Base Spark in 0.0.53.3:

1. **Shapeless** (mod recipe, `botanicalextramachinery:base_spark_shapeless`):

| Ingredient | Count |
|---|---|
| Botania Spark (`botania:spark`) | 1 |

2. **Shaped** (`botanicalextramachinery:base_spark`):

```
 P
BNB
 P
```

P = any petal (`botania:petals`) · B = Blaze Powder ×2 · N = **Gold Nugget** → 1 Base Spark.

The pack's `replace_items.js` swaps Gold Nugget → Iron Nugget in **`botania:spark`** only; it does not change this shaped recipe. The Lexica shows the shaped recipe for Base Spark.

> [!warning] Source note — "Changed by the pack" on the shaped recipe
> ForgeBase marks `botanicalextramachinery:base_spark` (shaped) as **Changed by the pack**, but the recipe it displays is the mod's own — any petal, Blaze Powder, Gold Nugget — matching `base_spark.json` in the 1.3.0.7 jar. Neither the 0.0.53.2 nor the 0.0.53.3 pack overrides contain a Base Spark recipe override or a script touching it. **My inference:** the flag is a recipe-dump artifact; follow JEI, where both recipes exist. The shapeless recipe is listed by ForgeBase as the mod recipe.

## Using it

- **Place:** right-click the top of an attachable block with the Base Spark item. This mod's item placement does **not** read an offhand dye; dye the placed spark afterwards.
- **Augment:** right-click the spark with a Botania Spark Augment while it has none. Sneak-right-click with a Wand of the Forest strips the Augment first, then removes the spark.
- **Extra-machine caveat:** an Extra spark attached to an Extra Machinery machine (an `ExtraBotanicalTile` other than the Greenhouse) does not push mana out through its outgoing transfers, and no Extra spark pushes into a Greenhouse. See the callout on [[Spark Varieties]].
- **Dispersive note:** the Dispersive check passes the Base Spark item (not `botania:spark`) to `canReceiveManaFromItem`; the Terra Shatterer blacklist only lists `botania:spark`, so a Dispersive Base Spark can charge a Terra Shatterer (**My inference** from the tag).

## Project Infinity notes

- **Botanical Extra Machinery Reforged 1.3.0.7** in 0.0.53.3; both Base Spark recipes are present. ForgeBase's 0.0.53.3 page lists the shapeless recipe as mod recipe and the shaped one as changed (see the callout above).
- **Quest chain:** first quest of the spark chain in the *Botanic* chapter (no dependency), asking for 1 Base Spark and rewarding **1 Apotheotic Coin**.
- **ProjectE:** EMC **1,580** — the same value as `botania:spark`.
- **Uses:** ingredient in the pack's **Creative Mana Battery** (`creative_mana_batterie.js`) and in the mod's **Malachite Spark** Runic Altar recipe.
- **Pack FAQ:** listed with the other seven sparks in `07.faq_mana_transport_botania.md` as a stronger spark; the pack's FAQ calls the group high-bandwidth mana pipes.

> [!info] Sourced
> Entity and item: [`EntityBaseManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityBaseManaSpark.java) (`SparkTier.baseSpark`, `TRANSFER_RATE = RATE`, `getSparkItem`), [`ItemBaseManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/Items/ItemBaseManaSpark.java), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L16). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java). Recipes: `base_spark_shapeless.json` and `base_spark.json` in the jar and repo; Lexica: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json). Pack: 0.0.53.3 zip (`replace_items.js`, `botania.snbt`, `pregenerated_emc.json`, `creative_mana_batterie.js`, FAQ). ForgeBase: [Base Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/base_spark), [tweaks](https://forgebase.johnhalls.com/projectinfinity/tweaks/botanical-extra-machinery-reforged).

## Sources

| Source | Supports |
|---|---|
| [`EntityBaseManaSpark.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityBaseManaSpark.java), `LibXServerConfig.java` | 1,000/tick rate, item mapping |
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared spark mechanics and Extra machinery transfer caveat |
| `base_spark.json`, `base_spark_shapeless.json`, Lexica `sparks.json` | Two recipes and Lexica wording |
| 0.0.53.3 pack zip | EMC 1,580, quest chain, Creative Mana Battery use, pack scripts |
| [ForgeBase — Base Spark](https://forgebase.johnhalls.com/projectinfinity/items/botanicalextramachinery/base_spark) | 0.0.53.3 recipe list and changed flag |

## Related

- [[Spark Varieties]] — full seven-tier comparison and shared rules
- [[Malachite Spark]] — the next tier, made from this spark
- [[Spark Augments]] — the four augments it accepts
- [[Mana generation]] — mana transport context
- [[Home]]

Back to [[Home]].
