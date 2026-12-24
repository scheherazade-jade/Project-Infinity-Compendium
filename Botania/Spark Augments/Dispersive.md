---
type: reference
title: Spark Augment: Dispersive
summary: "Spark Augment Dispersive: drains its pool into mana items held by nearby players."
keywords:
  - spark augment
  - dispersive
  - mana items
  - charge
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
item_id: botania:spark_upgrade_dispersive
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botania
  - mana
  - spark-augment
---

# Spark Augment: Dispersive

> [!abstract] In one line
> Spark Augment Dispersive: drains its pool into mana items held by nearby players.

The **Spark Augment: Dispersive** turns a Spark into a **personal mana charger**: instead of moving mana to other sparks, it drains the receiver under its Spark into **mana-containing items held by nearby players**. The Lexica's one-liner: *"allows a Spark to drain the Mana in its pool to charge nearby players' Mana-containing items."*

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
| Item id | `botania:spark_upgrade_dispersive` |
| Display name | Spark Augment: Dispersive |
| Upgrade type | `DISPERSIVE` |
| Recipe | 1 **Pixie Dust** + 1 **Manasteel Ingot** (`botania:manasteel_ingots`) + 1 **Rune of Water** → 1 (shapeless) |
| Effect | Drains its attached receiver into nearby players' mana items |
| Scan range | **12 blocks** (`SPARK_SCAN_RANGE`) around the Spark, alive players only |
| Transfer cap | **1,000 mana/tick** to one chosen item (**My inference**: 20,000/s) |
| Slots checked | Main inventory (including hotbar), armor, and Botania's accessory inventory — **not** offhand |
| Banner pattern | Dispersive Symbol (`botania:spark_dispersive`) |

## What it does

Every server tick, a Dispersive Spark (`ManaSparkEntity.tick`, `case DISPERSIVE`) runs this loop:

1. Finds all **alive players** in a **12-block box** centred on the Spark.
2. Builds a list of that player's `ManaItem` stacks from `player.getInventory().items`, `player.getInventory().armor`, and `BotaniaAPI.getAccessoriesInventory(player)`.
3. Keeps an item only if the item has Botania's `ManaItem` capability and `canReceiveManaFromItem(new ItemStack(botania:spark))` is true.
4. For each kept item, computes how much it could take right now: `min(pool mana, min(1000, item max mana − item mana))`.
5. If any player has an eligible item, shuffles the **players**, picks one, then takes **one** arbitrary entry from that player's item map. It moves `min(pool mana, that item's room capped at 1,000)` from the receiver into the item and subtracts the same from the receiver.

So the practical limits:

- It moves mana **from the attached receiver into player items** — it never pushes to another spark and never fills a pool.
- It serves **one item per tick**. A player with several eligible items, or several nearby players, does not get all of them charged simultaneously; the chosen player is random and the chosen item is arbitrary.
- The per-tick cap is **1,000 mana** (the same `TRANSFER_RATE` constant used for spark links), not 1,000 per item.
- It does not need the pool to be full: the gas-pedal check (`receiverWasFull`) only sends a network notification; the drain branch runs every tick whenever the pool has mana.

### What gets charged

In base Botania the items that pass `canReceiveManaFromItem` are:

| Item | Receives from a Dispersive Spark? | Why |
|---|---|---|
| **Mana Tablet** | Yes, unless the creative variant | `canReceiveManaFromItem` returns `!isStackCreative` |
| **Band of Mana** | Yes | Always true |
| **Greater Band of Mana** | Yes | Inherits Band of Mana's `ManaItemImpl` |
| **Mana Mirror** | **No** | `canReceiveManaFromItem` always false |
| **Terra Shatterer** | **No** | The check is `!otherStack.is(botania:terra_pick_blacklist)` and **`botania:spark` is in that tag** |
| Any modded item with Botania's `ManaItem` capability | Depends on its own `canReceiveManaFromItem` | Capability-driven, not a hard-coded list |

The Lexica's own examples are the **Mana Tablet** and **Band of Mana**, which matches the table. The offhand slot is not scanned, so a mana item must be in the main inventory, armor or accessories to be charged.

## Recipe

Shapeless, unchanged by Project Infinity:

| Ingredient | Count |
|---|---|
| Pixie Dust | 1 |
| Any Manasteel Ingot (`botania:manasteel_ingots`) | 1 |
| Rune of Water | 1 |

**Rune of Water** is crafted on the **Runic Altar** for **5,200 mana** and yields **2**. Its ingredients are Mana Dust (`botania:mana_dusts`), any Manasteel Ingot, Bone Meal, Sugar Cane and **Mana String** — the pack overrides the mod's Fishing Rod with `botania:mana_string` in `kubejs/data/botania/recipes/runic_altar/water.json`.

**Pixie Dust** is an **Alfheim elven trade**: 1 Mana Pearl → 1 Pixie Dust. The [[Elven Gateway Core]] is therefore part of the chain.

## Using it

- Right-click an **unaugmented Spark** with the Augment. A Spark can carry only one Augment; click again with another and nothing happens until the old one is removed.
- Remove the Augment by **sneak-right-clicking the Spark with a Wand of the Forest** — the Augment drops and the Spark becomes plain. Breaking the block under the Spark drops the Spark **and** its Augment.
- The **Spark Tinkerer** can swap Augments on adjacent sparks by redstone pulse; see [[Spark Augments]] for its rules.
- Like all Augments, each one is also a **Loom banner-pattern item** (Dispersive Symbol).

> [!warning] Guide vs code — "Mana Pools only"
> The Lexica says Augments can only be applied to Sparks on Mana Pools (`botania.page.sparkUpgrades0`), and `SparkAttachable`'s Javadoc repeats it. `ManaSparkEntity.interact` only checks that the Spark's upgrade is `NONE`; there is no Mana Pool check in this build. See the callout on [[Spark Augments]]. **My inference:** use it on a Mana Pool as documented; the code will accept any unaugmented spark with a receiver.

## Project Infinity notes

- **Botania 1.20.1-456-FORGE** ships in 0.0.53.3; the Dispersive recipe is the mod's own (ForgeBase's 0.0.53.3 page lists it as **Mod recipe**), and no pack KubeJS script changes it.
- **Rune of Water is pack-changed** (Mana String instead of Fishing Rod) — see the recipe above.
- **Quest 55 "Spark Augments"** accepts any one of the four Augments, Dispersive included, and rewards 1 Terrasteel Ingot + 1 Apotheotic Coin.
- **ProjectE:** no EMC entry for `botania:spark_upgrade_dispersive`.
- The pack's FAQ (`07.faq_mana_transport_botania.md`) describes the four Augments collectively and recommends Recessive for pushing mana; it does not add a Dispersive-specific change.

> [!info] Sourced
> Mechanics: [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) — `case DISPERSIVE` at L111 (player scan, inventory/armor/accessories loop, `canReceiveManaFromItem`, `TRANSFER_RATE`, player shuffle and single-item pick, `receiveMana(-manaToPut)`), `TRANSFER_RATE = 1000` at L57. Range: [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java#L21) `SPARK_SCAN_RANGE = 12`. Mana-item rules: [`ManaTabletItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaTabletItem.java) (`canReceiveManaFromItem`), [`BandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/BandOfManaItem.java), [`GreaterBandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/GreaterBandOfManaItem.java), [`TerraShattererItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraShattererItem.java), [`ManaMirrorItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaMirrorItem.java), tag [`terra_pick_blacklist.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/tags/items/terra_pick_blacklist.json) (contains `botania:spark`). Recipe: [`spark_upgrade_dispersive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dispersive.json); rune: [`runic_altar/water.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/runic_altar/water.json) (mod default) and the pack override `kubejs/data/botania/recipes/runic_altar/water.json`; Pixie Dust: [`elven_trade/pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json). Lexica: [`spark_upgrades.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/spark_upgrades.json), `botania.page.sparkUpgrades0` and `botania.page.sparkUpgrades1` in [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json). Pack: 0.0.53.2 zip (`replace_items.js`, `botania.snbt`, `ftbquestlocalizer/lang/en_us.json`, `pregenerated_emc.json`, FAQ guide), with 0.0.53.3 main-branch and ForgeBase checks on 16 Dec 2026.

## Sources

| Source | Supports |
|---|---|
| [`ManaSparkEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaSparkEntity.java) | Dispersive tick loop, 1,000 cap, single item per tick, removal and application rules |
| [`SparkHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/mana/spark/SparkHelper.java) | 12-block scan range |
| `ManaItem` implementations and `terra_pick_blacklist.json` | Which items can be charged |
| [`spark_upgrade_dispersive.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/spark_upgrade_dispersive.json), `runic_altar/water.json`, `elven_trade/pixie_dust.json` | Recipe, rune and Pixie Dust sources |
| [ForgeBase — Spark Augment: Dispersive](https://forgebase.johnhalls.com/projectinfinity/items/botania/spark_upgrade_dispersive) | Pack recipe unchanged at 0.0.53.3 |
| Project Infinity 0.0.53.2 pack zip | Rune override, quests, EMC, FAQ |

## Related

- [[Spark Augments]] — the family, the Spark, the Tinkerer and the Mana Pools callout
- [[Dominant]] — pulls mana from plain pool sparks into its pool
- [[Recessive]] — pushes its pool out to other sparks
- [[Isolated]] — opts out of Dominant/Recessive interactions
- [[Elven Gateway Core]] — Pixie Dust and the Alfheim gate
- [[Mana generation]] — mana pools and transport
- [[Home]]

Back to [[Home]].
