---
type: reference
title: Spark Augment: Recessive
summary: "Spark Augment Recessive: pushes its pool's mana into nearby non-augmented or Dispersive sparks."
keywords:
  - spark augment
  - recessive
  - distributor
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
item_id: botania:spark_upgrade_recessive
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botania
  - mana
  - spark-augment
---

# Spark Augment: Recessive

> [!abstract] In one line
> Spark Augment Recessive: pushes its pool's mana into nearby non-augmented or Dispersive sparks.

The **Spark Augment: Recessive** makes a Spark a **mana distributor**: it pushes mana out of the pool under its Spark into nearby **un-augmented or Dispersive** sparks, until its own pool is empty. The Lexica: *"makes a Spark distribute all of the Mana in its pool into any nearby non-augmented or Dispersive Sparks' pools, until its own is completely empty."*

## On this page

- [[#At a glance]]
- [[#What it does]]
- [[#Recipe]]
- [[#Using it]]
- [[#Pitfalls]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Item id | `botania:spark_upgrade_recessive` |
| Display name | Spark Augment: Recessive |
| Upgrade type | `RECESSIVE` |
| Recipe | 1 **Pixie Dust** + 1 **Manasteel Ingot** (`botania:manasteel_ingots`) + 1 **Rune of Earth** → 1 (shapeless) |
| Effect | Pushes mana from its own receiver into nearby un-augmented or Dispersive sparks |
| Range | **12 blocks** (`SPARK_SCAN_RANGE`) — same colour network only |
| Target filter | Upgrade is `NONE` or `DISPERSIVE`; receiver exists, is not full, and `areIncomingTranfersDone()` is false |
| Transfer cap | Up to **1,000 mana/tick per target link** (**My inference**: 20,000/s per link) |
| Stops when | Its own receiver is empty, or every valid target is full/inactive |
| Banner pattern | Recessive Symbol (`botania:spark_recessive`) |

## What it does

`ManaSparkEntity.updateTransfers` for `RECESSIVE`:

1. Scans for same-network sparks in a **±12-block box** (`SparkHelper.SPARK_SCAN_RANGE = 12`) and shuffles them.
2. Adds every other spark whose upgrade is **not** `DOMINANT`, **not** `RECESSIVE` and **not** `ISOLATED` — leaving only **`NONE`** and **`DISPERSIVE`** — to its **outgoing** list.
3. `filterTransfers` removes dead/removed sparks, different-network sparks, sparks with no receiver, full receivers, and targets whose `areIncomingTranfersDone()` is true.

On each tick, the outgoing transfer loop computes `manaTotal = min(1,000 × outgoing count, its own current mana)` and divides it across the valid targets, capped by each target's `getAvailableSpaceForMana()`. The mana is subtracted from the Recessive receiver and added to each target. That gives up to **1,000 mana/tick per target link**, and with several targets the total output can be `1,000 × targets` per tick while the source pool has mana.

It does **not** send to Dominant, Recessive or Isolated sparks. A Dispersive spark is a valid target: a Recessive pool can feed a Dispersive pool, which then drains into nearby players' mana items.

**Targets are not required to be Mana Pools by the code.** The source code's target check is on the spark's upgrade and receiver state, not on `instanceof ManaPool`; the Lexica describes the normal setup as Sparks' pools. A spark on another receiver that satisfies the checks (for example an active block that accepts spark transfers) can still be a target.

## Recipe

Shapeless, unchanged by Project Infinity:

| Ingredient | Count |
|---|---|
| Pixie Dust | 1 |
| Any Manasteel Ingot (`botania:manasteel_ingots`) | 1 |
| Rune of Earth | 1 |

**Rune of Earth** is crafted on the **Runic Altar** for **5,200 mana** and yields **2**. Its ingredients are Mana Dust (`botania:mana_dusts`), any Manasteel Ingot, Stone, Coal Block and **any Mushroom** (brown or red). The pack does not override this rune recipe.

**Pixie Dust** is an **Alfheim elven trade** (1 Mana Pearl → 1 Pixie Dust); see [[Elven Gateway Core]].

## Using it

- Right-click an **unaugmented Spark** with the Augment. One Augment per Spark; it cannot be swapped onto an already-augmented Spark by hand.
- Remove the Augment by **sneak-right-clicking the Spark with a Wand of the Forest** — the Augment drops and the Spark becomes plain. Breaking the block drops the Spark and its Augment.
- The **Spark Tinkerer** can swap Augments on adjacent sparks by redstone pulse; see [[Spark Augments]].
- Each Augment is also a **Loom banner-pattern item** (Recessive Symbol).

> [!warning] Guide vs code — "Mana Pools only"
> The Lexica says Augments can only be applied to Sparks on Mana Pools (`botania.page.sparkUpgrades0`), and `SparkAttachable`'s Javadoc repeats it. `ManaSparkEntity.interact` only checks that the Spark's upgrade is `NONE`; there is no Mana Pool check in this build. See the callout on [[Spark Augments]].

## Pitfalls

- **A Recessive will not push into a Dominant, Recessive or Isolated spark.** Only `NONE` and `DISPERSIVE` targets are eligible.
- **Its own pool must hold the mana.** If the pool under the Recessive has 0 mana there is nothing to distribute; if every eligible target is full or inactive, the mana stays where it is.
- **A newly placed target may wait for a refresh (My inference).** Unlike Dominant, which calls `updateTransfers` every tick while its pool is not full, Recessive only rebuilds its target list on its first tick and when the network is notified (an upgrade/colour change, a removal, or a spark's pool going full → not-full). If a freshly placed target is ignored, a network event such as re-dyeing or toggling the augment should refresh the list.

## Project Infinity notes

- **Botania 1.20.1-456-FORGE** ships in 0.0.53.3; ForgeBase's 0.0.53.3 page lists the Recessive recipe as the mod's own (**Mod recipe**), and no pack KubeJS script changes it.
- **Quest 55 "Spark Augments"** accepts any one of the four Augments, Recessive included, and rewards 1 Terrasteel Ingot + 1 Apotheotic Coin.
- **Quest 80 "Mana Collector"** tells the player that extracting the Mana Collector's mana will *"most likely need a Recessive Spark Augment"* — the collector acts as storage that receives mana from flowers and interacts with sparks.
- The pack's KubeJS FAQ (`07.faq_mana_transport_botania.md`) recommends a **Recessive** Augment on the main Mana Pool or mana battery so it pushes mana to other pools automatically.
- **ProjectE:** no EMC entry for `botania:spark_upgrade_recessive`.

> [!info] Sourced
> Mechanics: [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) — `updateTransfers` L266 (`case RECESSIVE` target filter), `tick` L90 (outgoing loop: `manaTotal`, per-target share, `getAvailableSpaceForMana`, `areIncomingTransfersDone`), `filterTransfers` L412, `TRANSFER_RATE = 1000` L57; default-branch refresh only on full → not-full. Range: [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java#L21). Recipe: [`spark_upgrade_recessive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_recessive.json); rune: [`runic_altar/earth.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/earth.json); Pixie Dust: [`elven_trade/pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json). Lexica: [`spark_upgrades.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_upgrades.json), `botania.page.sparkUpgrades3` in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Pack: 0.0.53.2 zip (`quests/chapters/botania.snbt`, `ftbquestlocalizer/lang/en_us.json`, `kubejs/assets/kubejs/guides/kubejs/guide/faq/07.faq_mana_transport_botania.md`, `pregenerated_emc.json`); 0.0.53.3 checks via main branch and ForgeBase on 16 Dec 2026.

## Sources

| Source | Supports |
|---|---|
| [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) | Recessive target filter, outgoing loop, per-link cap, refresh behaviour |
| [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java) | 12-block scan range and same-colour network |
| [`spark_upgrade_recessive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_recessive.json), `runic_altar/earth.json`, `elven_trade/pixie_dust.json` | Recipe, rune and Pixie Dust sources |
| [ForgeBase — Spark Augment: Recessive](https://forgebase.johnhalls.com/projectinfinity/items/botania/spark_upgrade_recessive) | Pack recipe unchanged at 0.0.53.3 |
| Project Infinity 0.0.53.2 pack zip | Quest 55, quest 80 Mana Collector text, FAQ, EMC check |

## Related

- [[Spark Augments]] — the family, the Spark, the Tinkerer and the Mana Pools callout
- [[Dispersive]] — valid Recessive target; charges nearby players' mana items
- [[Dominant]] — pulls mana from plain pool sparks into its pool
- [[Isolated]] — keeps a spark out of Dominant/Recessive interactions
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gate
- [[Mana generation]] — mana storage and transport
- [[Home]]

Back to [[Home]].
