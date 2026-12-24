---
type: reference
title: Spark Augment: Dominant
summary: "Spark Augment Dominant: pulls mana from nearby un-augmented sparks' pools into its own."
keywords:
  - spark augment
  - dominant
  - mana pool
  - collector
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
item_id: botania:spark_upgrade_dominant
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botania
  - mana
  - spark-augment
---

# Spark Augment: Dominant

> [!abstract] In one line
> Spark Augment Dominant: pulls mana from nearby un-augmented sparks' pools into its own.

The **Spark Augment: Dominant** turns a Spark into a **mana collector**: it pulls mana out of nearby **un-augmented Sparks' Mana Pools** and puts it into the pool under its own Spark, until its own pool is full. The Lexica: *"makes a Spark pull Mana from nearby non-augmented Sparks' pools into its own, until the latter is full."*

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
| Item id | `botania:spark_upgrade_dominant` |
| Display name | Spark Augment: Dominant |
| Upgrade type | `DOMINANT` |
| Recipe | 1 **Pixie Dust** + 1 **Manasteel Ingot** (`botania:manasteel_ingots`) + 1 **Rune of Fire** → 1 (shapeless) |
| Effect | Pulls mana from nearby un-augmented sparks on Mana Pools into its own pool |
| Range | **12 blocks** (`SPARK_SCAN_RANGE`) — same colour network only |
| Source filter | Spark upgrade must be `NONE` **and** its attached receiver must be a `ManaPool` |
| Transfer cap | Up to **1,000 mana/tick per source link** (**My inference**: 20,000/s per link) |
| Stops when | Its own attached receiver is full (or no valid source has mana) |
| Banner pattern | Dominant Symbol (`botania:spark_dominant`) |

## What it does

`ManaSparkEntity.updateTransfers` for `DOMINANT`:

1. Every tick while its own receiver is **not full**, it scans for same-network sparks in a **±12-block box** (`SparkHelper.SPARK_SCAN_RANGE = 12`).
2. A nearby spark joins the **inbound** list only if its upgrade is **`NONE`** and `spark.getAttachedManaReceiver() instanceof ManaPool`.
   - Dispersive, Recessive, Isolated and other Dominant sparks are **not** sources.
   - A plain spark attached to a non-pool receiver (Terrestrial Agglomeration Plate, Mana Enchanter, etc.) is **not** a source; the check is specifically for `ManaPool`.
3. `filterTransfers` drops a source when it is removed, on another network, has no receiver, has **0 mana**, or when the Dominant receiver is full.
4. On each tick it computes `manaNeeded = min(1,000 × inbound count, its own available space)`, sorts the sources by their **current mana ascending** (lowest first), then draws from each source up to its share, limited by that source's current mana, and adds the total to its own receiver.

So a Dominant Spark is a **sink**, not a distributor: it empties plain pool sparks around it into its own pool. The transfer is capped at **1,000 mana/tick for each source link**; with several plain pool sparks in range, the total can rise as long as the destination pool still has room. It does not pull from another Dominant, Recessive, Dispersive or Isolated spark, and it cannot pull from a pool whose spark has been turned Recessive or Isolated.

## Recipe

Shapeless, unchanged by Project Infinity:

| Ingredient | Count |
|---|---|
| Pixie Dust | 1 |
| Any Manasteel Ingot (`botania:manasteel_ingots`) | 1 |
| Rune of Fire | 1 |

**Rune of Fire** is crafted on the **Runic Altar** for **5,200 mana** and yields **2**. Its ingredients are Mana Dust (`botania:mana_dusts`), any Manasteel Ingot, Nether Brick, Gunpowder and Nether Wart. The pack does not override this rune recipe.

**Pixie Dust** is an **Alfheim elven trade** (1 Mana Pearl → 1 Pixie Dust); see [[Elven Gateway Core]].

## Using it

- Right-click an **unaugmented Spark** with the Augment. One Augment per Spark; it cannot be swapped onto an already-augmented Spark by hand.
- Remove the Augment by **sneak-right-clicking the Spark with a Wand of the Forest** — the Augment drops and the Spark becomes plain. Breaking the block drops the Spark and its Augment.
- The **Spark Tinkerer** can swap Augments on adjacent sparks by redstone pulse; see [[Spark Augments]].
- Each Augment is also a **Loom banner-pattern item** (Dominant Symbol).

> [!warning] Guide vs code — "Mana Pools only"
> The Lexica says Augments can only be applied to Sparks on Mana Pools (`botania.page.sparkUpgrades0`), and `SparkAttachable`'s Javadoc repeats it. `ManaSparkEntity.interact` only checks that the Spark's upgrade is `NONE`; there is no Mana Pool check in this build. See the callout on [[Spark Augments]]. For Dominant the source requirement is sharper anyway: its own code explicitly requires each source's attached receiver to be a `ManaPool`.

## Project Infinity notes

- **Botania 1.20.1-456-FORGE** ships in 0.0.53.3; ForgeBase's 0.0.53.3 page lists the Dominant recipe as the mod's own (**Mod recipe**), and no pack KubeJS script changes it.
- **Quest 55 "Spark Augments"** accepts any one of the four Augments, Dominant included, and rewards 1 Terrasteel Ingot + 1 Apotheotic Coin.
- **ProjectE:** no EMC entry for `botania:spark_upgrade_dominant`.
- The pack's quest text summarises Dominant as: *"The Spark will try to take the mana from other Sparks pools to their own pool."*

> [!info] Sourced
> Mechanics: [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) — `case DOMINANT` at L176 (`updateTransfers` while not full), `updateTransfers` L266 (source filter `otherUpgrade == NONE` and `getAttachedManaReceiver() instanceof ManaPool`), `filterTransfers` L412 (inbound rules), inbound transfer loop in `tick` (`manaNeeded`, ascending sort by source mana, share calculation). `TRANSFER_RATE = 1000` at L57; range: [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java#L21). Recipe: [`spark_upgrade_dominant.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dominant.json); rune: [`runic_altar/fire.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/fire.json); Pixie Dust: [`elven_trade/pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json). Lexica: [`spark_upgrades.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_upgrades.json), `botania.page.sparkUpgrades2` in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Pack: 0.0.53.2 zip quest text, `replace_items.js`, `pregenerated_emc.json`; 0.0.53.3 checks via main branch and ForgeBase on 16 Dec 2026.

## Sources

| Source | Supports |
|---|---|
| [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) | Dominant source selection, refresh, pull loop, rate cap |
| [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java) | 12-block scan range and same-colour network |
| [`spark_upgrade_dominant.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dominant.json), `runic_altar/fire.json`, `elven_trade/pixie_dust.json` | Recipe, rune and Pixie Dust sources |
| [ForgeBase — Spark Augment: Dominant](https://forgebase.johnhalls.com/projectinfinity/items/botania/spark_upgrade_dominant) | Pack recipe unchanged at 0.0.53.3 |
| Project Infinity 0.0.53.2 pack zip | Quest 55 text, EMC check, pack scripts |

## Related

- [[Spark Augments]] — the family, the Spark, the Tinkerer and the Mana Pools callout
- [[Dispersive]] — charges nearby players' mana items
- [[Recessive]] — pushes its pool out to other sparks
- [[Isolated]] — keeps a spark out of Dominant/Recessive interactions
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gate
- [[Mana generation]] — mana storage and transport
- [[Home]]

Back to [[Home]].
