---
type: reference
title: Spark Augment: Isolated
summary: "Spark Augment Isolated: opts a Spark out of the Dominant/Recessive network but still feeds blocks."
keywords:
  - spark augment
  - isolated
  - opt out
  - spark network
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
item_id: botania:spark_upgrade_isolated
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botania
  - mana
  - spark-augment
---

# Spark Augment: Isolated

> [!abstract] In one line
> Spark Augment Isolated: opts a Spark out of the Dominant/Recessive network but still feeds blocks.

The **Spark Augment: Isolated** opts a Spark **out** of the Dominant/Recessive redistribution network. It does not pull mana from other sparks and does not push its pool out to them, and other Dominant and Recessive sparks ignore it — but it is **still allowed to interact with blocks that receive mana from the spark network**, such as a Terrestrial Agglomeration Plate or Mana Enchanter. The Lexica: *"prevents a Spark from interacting with any Dominant or Recessive Sparks, but still allows it to interact with blocks that can receive their Mana from the Spark network."*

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
| Item id | `botania:spark_upgrade_isolated` |
| Display name | Spark Augment: Isolated |
| Upgrade type | `ISOLATED` |
| Recipe | 1 **Pixie Dust** + 1 **Manasteel Ingot** (`botania:manasteel_ingots`) + 1 **Rune of Air** → 1 (shapeless) |
| Effect | Cuts the spark off from Dominant and Recessive sparks; keeps block-directed transfers working |
| Range | No scan of its own; other sparks still scan the usual **12 blocks** for it and skip it |
| Transfer cap | None of its own; transfers are only whatever a receiving block registers |
| Stops when | Its pool is empty, or the requesting block is inactive/does not need mana |
| Banner pattern | Isolated Symbol (`botania:spark_isolated`) |

## What it does

In the source:

- **`updateTransfers` has no `ISOLATED` case.** An Isolated Spark builds no outgoing target list and no inbound source list.
- **Dominant ignores it.** `updateTransfers` for Dominant only adds nearby sparks whose upgrade is `NONE` and whose receiver is a `ManaPool`; an Isolated spark is neither.
- **Recessive ignores it.** `updateTransfers` for Recessive only adds sparks whose upgrade is `NONE` or `DISPERSIVE`; `ISOLATED` is explicitly excluded.
- **Its tick branch is the default one** (same as `NONE`): it only sends a network notification when its receiver goes full → not full.
- **Block-directed transfers still pass `filterTransfers`.** The outgoing filter's last keep-clause is `!(targetReceiver instanceof ManaPool)`. So a block that registers a nearby pool spark as its supplier — the Terrestrial Agglomeration Plate and Mana Enchanter do this with `registerTransfer` while they need mana — can still draw from a pool whose spark is Isolated, and an Isolated spark on the receiving block can still be fed by a plain pool spark. Mana Pools specifically do not receive an automatic transfer from an Isolated spark.

In practice, Isolated is the **"do not touch my pool"** augment: a nearby Recessive will not push mana into it, a nearby Dominant will not drain it, and it will not push its own mana to other pools — but machines and multiblocks that request mana directly through the spark network still work.

## Recipe

Shapeless, unchanged by Project Infinity:

| Ingredient | Count |
|---|---|
| Pixie Dust | 1 |
| Any Manasteel Ingot (`botania:manasteel_ingots`) | 1 |
| Rune of Air | 1 |

**Rune of Air** is crafted on the **Runic Altar** for **5,200 mana** and yields **2**. Its ingredients are Mana Dust (`botania:mana_dusts`), any Manasteel Ingot, **any wool carpet** (`minecraft:wool_carpets`), a Feather and String. The pack does not override this rune recipe.

**Pixie Dust** is an **Alfheim elven trade** (1 Mana Pearl → 1 Pixie Dust); see [[Elven Gateway Core]].

## Using it

- Right-click an **unaugmented Spark** with the Augment. One Augment per Spark; it cannot be swapped onto an already-augmented Spark by hand.
- Remove the Augment by **sneak-right-clicking the Spark with a Wand of the Forest** — the Augment drops and the Spark becomes plain. Breaking the block drops the Spark and its Augment.
- The **Spark Tinkerer** can swap Augments on adjacent sparks by redstone pulse; see [[Spark Augments]].
- Each Augment is also a **Loom banner-pattern item** (Isolated Symbol).

> [!warning] Guide vs code — "Mana Pools only"
> The Lexica says Augments can only be applied to Sparks on Mana Pools (`botania.page.sparkUpgrades0`), and `SparkAttachable`'s Javadoc repeats it. `ManaSparkEntity.interact` only checks that the Spark's upgrade is `NONE`; there is no Mana Pool check in this build. See the callout on [[Spark Augments]].

## Pitfalls

- **Isolated does not mean "everything is blocked."** Blocks that actively register the spark as their mana source (Terrestrial Agglomeration Plate, Mana Enchanter) can still draw from it; the augment specifically removes Dominant/Recessive pool-to-pool behaviour.
- **It does not drain or fill anything itself.** An Isolated spark on a Mana Pool will sit there; its pool only serves blocks that register a transfer.
- **One Augment per spark.** You cannot stack Isolated with Dispersive on the same Spark; use another Spark on another pool if you need both roles.
- **Only Dominant, Recessive and Isolated are excluded from each other's lists.** Dispersive's own behaviour is a player-item charge, not a spark-to-spark transfer; it is not blocked by an Isolated spark.

## Project Infinity notes

- **Botania 1.20.1-456-FORGE** ships in 0.0.53.3; ForgeBase's 0.0.53.3 page lists the Isolated recipe as the mod's own (**Mod recipe**), and no pack KubeJS script changes it.
- **Quest 55 "Spark Augments"** accepts any one of the four Augments, Isolated included, and rewards 1 Terrasteel Ingot + 1 Apotheotic Coin.
- **ProjectE:** no EMC entry for `botania:spark_upgrade_isolated`.
- The pack's quest text summarises Isolated as: *"Will stop all interactions with Dominant or Recessive Sparks"*; the pack's FAQ lists it with the other three Augments but gives no Isolated-specific build.

> [!info] Sourced
> Mechanics: [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) — `SparkUpgradeType` enum, `updateTransfers` L266 (Recessive excludes `ISOLATED`; Dominant only takes `NONE`), `filterTransfers` L412 (the `!(arecv instanceof ManaPool)` keep-clause), `tick` L90 default branch, `setUpgrade`/`setNetwork` L484-L491. Range: [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java#L21). Block registration: [`TerrestrialAgglomerationPlateBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/TerrestrialAgglomerationPlateBlockEntity.java) and [`ManaEnchanterBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/ManaEnchanterBlockEntity.java) (`registerTransfer`). Recipe: [`spark_upgrade_isolated.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_isolated.json); rune: [`runic_altar/air.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/air.json); Pixie Dust: [`elven_trade/pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json). Lexica: [`spark_upgrades.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_upgrades.json), `botania.page.sparkUpgrades4` in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Pack: 0.0.53.2 zip quest text, FAQ, `pregenerated_emc.json`; 0.0.53.3 checks via main branch and ForgeBase on 16 Dec 2026.

## Sources

| Source | Supports |
|---|---|
| [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) | Isolated no-list behaviour, exclusion from Dominant/Recessive, non-pool receiver keep-clause |
| [`TerrestrialAgglomerationPlateBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/TerrestrialAgglomerationPlateBlockEntity.java), [`ManaEnchanterBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/ManaEnchanterBlockEntity.java) | How blocks register transfer from nearby pool sparks |
| [`spark_upgrade_isolated.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_isolated.json), `runic_altar/air.json`, `elven_trade/pixie_dust.json` | Recipe, rune and Pixie Dust sources |
| [ForgeBase — Spark Augment: Isolated](https://forgebase.johnhalls.com/projectinfinity/items/botania/spark_upgrade_isolated) | Pack recipe unchanged at 0.0.53.3 |
| Project Infinity 0.0.53.2 pack zip | Quest 55, EMC check, pack scripts, FAQ |

## Related

- [[Spark Augments]] — the family, the Spark, the Tinkerer and the Mana Pools callout
- [[Dispersive]] — charges nearby players' mana items
- [[Dominant]] — pulls mana from plain pool sparks into its pool
- [[Recessive]] — pushes its pool out to other sparks
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gate
- [[Mana generation]] — mana storage and transport
- [[Home]]

Back to [[Home]].
