---
type: index
title: Spark Varieties
summary: "Botanical Extra Machinery Reforged's seven tiered sparks: rates, recipes and pack notes."
keywords:
  - spark varieties
  - base spark
  - malachite
  - saffron
  - shadow
  - crimson
  - aureate
  - mazarine
  - botanical extra machinery
mod: Botanical Extra Machinery Reforged
mod_version: 1.3.0.7
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/botanical-extramachinery
  - mana
  - spark
---

# Spark Varieties

> [!abstract] In one line
> Botanical Extra Machinery Reforged's seven tiered sparks: rates, recipes and pack notes.

**Botanical Extra Machinery Reforged** (`botanicalextramachinery`, **1.3.0.7** in this pack) adds **seven tiered Sparks** — Base, Malachite, Saffron, Shadow, Crimson, Aureate and Mazarine. They are drop-in, higher-bandwidth versions of Botania's Spark: each is a separate item and entity, placed on top of a `SparkAttachable` block, joins the same Botania spark networks and accepts Botania's [[Spark Augments]]. The Lexica entry *Sparks* says: *"With each new tier, the spark transfers more mana than the previous tier. There is also a basic sparks, which is analogous to a regular spark."*

## On this page

- [[#The seven]]
- [[#Shared mechanics]]
- [[#Augments on these sparks]]
- [[#The recipe chain]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## The seven

| Spark | Item id | Transfer rate | Per second (**My inference**) | Recipe | Note |
|---|---|---|---|---|---|
| **Base Spark** | `botanicalextramachinery:base_spark` | **1,000** mana/tick | 20,000/s | Crafted from a Botania Spark, or shaped from petals + Blaze Powder + Gold Nugget | [[Base Spark]] |
| **Malachite Spark** | `botanicalextramachinery:malachite_spark` | **25,000** mana/tick | 500,000/s | Runic Altar, 50,000 mana | [[Malachite Spark]] |
| **Saffron Spark** | `botanicalextramachinery:saffron_spark` | **100,000** mana/tick | 2,000,000/s | Runic Altar, 150,000 mana | [[Saffron Spark]] |
| **Shadow Spark** | `botanicalextramachinery:shadow_spark` | **500,000** mana/tick | 10,000,000/s | Runic Altar, 500,000 mana | [[Shadow Spark]] |
| **Crimson Spark** | `botanicalextramachinery:crimson_spark` | **1,000,000** mana/tick | 20,000,000/s | Runic Altar, 1,000,000 mana | [[Crimson Spark]] |
| **Aureate Spark** | `botanicalextramachinery:aureate_spark` | **2,500,000** mana/tick | 50,000,000/s | Runic Altar, 2,000,000 mana | [[Aureate Spark]] |
| **Mazarine Spark** | `botanicalextramachinery:mazarine_spark` | **5,000,000** mana/tick | 100,000,000/s | Runic Altar, 2,500,000 mana | [[Mazarine Spark]] |

**Where the rates come from:** each entity class reads one static field of `LibXServerConfig.SparkTier` (baseSpark 1,000, malachiteSpark 25,000, saffronSpark 100,000, shadowSpark 500,000, crimsonSpark 1,000,000, aureateSpark 2,500,000, mazarineSpark 5,000,000). The 0.0.53.3 pack's `config/botanicalextramachinery/server.json5` has **no `SparkTier` section**, so the mod defaults apply (**My inference**: LibX fills missing config entries from the declared field defaults; these values were not measured in game). Each spark item shows its rate in a green tooltip line, `Transfers <number> mana`; the pack's client config has `formattedNumberSuffix: false`, and the mod's `NumberFormatter` replaces commas with dots, so 25,000 displays as `25.000`.

**The rate is a cap, not a throughput promise.** Source mana and the target's available space bound every transfer, and a standard Botania Mana Pool holds **1,000,000** mana — so the Crimson, Aureate and Mazarine tiers can empty a full base Botania pool in a single tick if the destination has room (**My inference** from the cap and the pool capacity).

## Shared mechanics

All seven extend `EntityManaSparkPattern`, which extends Botania's `SparkBaseEntity` and implements Botania's `ManaSpark` interface. Each tier subclass is tiny: it sets `TRANSFER_RATE` from its config field, returns the matching item from `getSparkItem()`, and otherwise inherits the shared behaviour.

- **Placement:** right-click the **top** of a `SparkAttachable` block with the spark item. The block's `canAttachSpark(stack)` must be true and `getAttachedSpark()` null; the entity spawns at **x+0.5, y+1.25, z+0.5**. In base Botania the attachable blocks are Mana Pools, the Terrestrial Agglomeration Plate and the Mana Enchanter; Extra Machinery's mana machines implement it while `actAsMana()` is true.
- **No offhand-dye on placement.** The Extra spark items' `useOn` does not read the other hand (Botania's own `ManaSparkItem` does). Place the spark first, then right-click it with **Dye** to set its network colour. The default colour is **white**.
- **Same spark network:** colour dyed sparks interact only with the same colour. `SparkHelper.SPARK_SCAN_RANGE = 12`, so the scan box is ±12 blocks — the same as Botania. Dispersive also hardcodes a 12.0-block box.
- **Same tools:** a **Wand of the Forest** right-click shows network beams and a HUD (item, augment, colour); **sneak-right-click** removes the Augment first (dropping it and resetting the spark to plain), and another sneak-right-click on the plain spark removes the spark. Breaking the block under the spark drops the spark item and its Augment. **Phantom Ink** makes it invisible. `getPickResult()` returns the matching tier item.
- **Cross-mod spark links:** because these entities implement Botania's `ManaSpark`, `SparkHelper.getSparksAround` finds them alongside Botania's `ManaSparkEntity`, and Botania's pool `getAttachedSpark` / the **Spark Tinkerer** see them too. Botania sparks and Extra sparks of the same colour can transfer to each other and share one augment network.
- **Entity:** all seven entity types are fire-immune, size **0.2 × 0.5**, `clientTrackingRange(4)`, `updateInterval(10)`.
- **Lexica:** the mod adds a Lexica Botania entry called *Sparks* under its own `botania:botanicalextramachinery` category; its pages list the seven recipes in chain order.

## Augments on these sparks

All four Botania Augments work on these sparks — the code uses Botania's `SparkUpgradeType` and `SparkAugmentItem`, accepts an augment only when the spark's upgrade is `NONE`, and runs the DISPERSIVE / DOMINANT / default branches. The shared rules are on [[Spark Augments]]. Specifics for the Extra implementation:

- **Dispersive** uses this spark's `TRANSFER_RATE` instead of Botania's hardcoded 1,000: `min(TRANSFER_RATE, item max − item mana)` per chosen item, one item per tick, random eligible player. It passes **`getSparkItem()`** (for example the Base Spark item, not `botania:spark`) to `canReceiveManaFromItem`; `botania:spark` is on Botania's `terra_pick_blacklist` but the Extra spark items are not (and the pack adds no tag for them), so a Dispersive Extra spark can charge a **Terra Shatterer** (**My inference** from the tag and the check).
- **Recessive** builds the same outgoing list as Botania: nearby same-colour sparks whose upgrade is `NONE` or `DISPERSIVE`. Its outgoing loop uses `manaTotal = min(this spark's TRANSFER_RATE × targets, source mana)`, so each target can receive up to this tier's rate per tick, limited by its available space.
- **Dominant** differs from Botania's implementation: it puts candidate donors (`NONE` sparks whose attached receiver is a `ManaPool`) in a shuffled `transfersTowardsSelfToRegister` list and pops **one donor per tick**, calling `donor.registerTransfer(this)`. The donor then pushes mana through its **own** outgoing loop, so the **donor's** rate governs that link, not the Dominant spark's rate (**My inference** from that path). The donor must also pass the Extra-machine rule below.
- **Isolated** builds no transfer lists and is excluded from Dominant sources (`NONE` only) and Recessive targets (`ISOLATED` excluded), same as on a Botania spark; block-registered transfers to a non-`ManaPool` receiver still pass `filterTransfers`.

> [!warning] Extra-machinery transfer caveat
> The Extra spark's outgoing loop only transfers when **both**:
> `(!(receiver instanceof ExtraBotanicalTile) || receiver instanceof BlockEntityGreenhouse)` **and** `!(attachedReceiver instanceof BlockEntityGreenhouse)`.
>
> - An **Extra Spark attached to an Extra Machinery machine** (any `ExtraBotanicalTile` — its mana pools, altars, markets, etc.) will **not push mana out** through its outgoing transfers unless that machine is the **Greenhouse**.
> - **No** Extra spark sends mana **into** a **Greenhouse** as the target receiver.
> - Sparks attached to standard Botania blocks (a Mana Pool, etc.) are not `ExtraBotanicalTile` and are unaffected. Botania's own `ManaSparkEntity` does not contain this check, so a Botania Spark on an Extra machine behaves differently (**My inference** from comparing the two classes).
>
> This is a code-level rule in `EntityManaSparkPattern.tick` (L231); it was not tested in a running game.

## The recipe chain

Every step above Base Spark is a **Runic Altar** recipe making **1** spark; the previous tier's spark is always one of the ingredients.

| Spark | Runic Altar mana | Runes | Previous spark | Tier items |
|---|---|---|---|---|
| **Malachite Spark** | **50,000** | Water, Fire, Earth, Air, Mana | Base Spark | Malachite Block, Malachite ingot, Malachite Dragonstone Block |
| **Saffron Spark** | **150,000** | Spring, Summer, Autumn, Winter, Mana | Malachite Spark | Saffron Block, Saffron ingot, Saffron Dragonstone Block |
| **Shadow Spark** | **500,000** | Envy, Greed, Sloth, Gluttony, Mana | Saffron Spark | Shadow Block, Shadow ingot, Shadow Dragonstone Block |
| **Crimson Spark** | **1,000,000** | Lust, Pride, Wrath, Mana | Shadow Spark | Crimson Block, Crimson ingot, Crimson Dragonstone Block |
| **Aureate Spark** | **2,000,000** | Lust, Pride, Wrath, Mana | Crimson Spark | Aureate Block, Aureate ingot, Aureate Dragonstone Block |
| **Mazarine Spark** | **2,500,000** | Envy, Greed, Sloth, Gluttony, Mana | Aureate Spark | Mazarine Block, Mazarine ingot, Mazarine Dragonstone Block |

"X Block" is the item id `botanicalextramachinery:x_ingot_block`; the dragonstone block is `botanicalextramachinery:x_dragonstone_block`.

**Base Spark** has two crafting recipes:

- **Shapeless:** 1 Botania Spark → 1 Base Spark.
- **Shaped:** `P / BNB / P` — any petal (`botania:petals`) top and bottom, Blaze Powder left and right, **Gold Nugget** in the centre → 1 Base Spark.

The pack changes two runes used above: **Rune of Water** (Mana String instead of Fishing Rod) and **Rune of Winter** (EnderIO `cake_base` instead of Cake). The spark recipes themselves are the mod's own; ForgeBase's 0.0.53.3 changed-recipe list flags the shaped Base Spark recipe, but the ingredients it shows are identical to the mod's `base_spark.json` and no pack override was found — see [[Base Spark]].

## Project Infinity notes

- **Mod version:** Botanical Extra Machinery Reforged **1.3.0.7** in 0.0.53.3 (CurseForge lists the project as *Botanical Machinery Extra Reforked*; the 1.3.0.7 jar is file 10086839, uploaded 6 Dec 2026, and matches the source commit `fe7404f`). See [[Botanical Machinery]] for the machine tiers and the version-correction note.
- **Quest chain:** the *Botanic* chapter has one quest per spark, chained Base → Malachite → Saffron → Shadow → Crimson → Aureate → Mazarine; each quest asks for that spark and rewards **1 Apotheotic Coin**. There is no custom description text on these quests.
- **ProjectE:** only **Base Spark** has EMC — **1,580**, the same as `botania:spark`. Malachite through Mazarine have no EMC entries.
- **Pack endgame uses:** Base, Malachite, Saffron, Shadow and Crimson are ingredients in the **Creative Mana Battery**; Shadow is also in the **Creative Thruster**; Crimson is in the **Creative Vending Upgrade**; Mazarine is in the **Infinity Mana Catalyst**. Aureate is only used to craft Mazarine (and its quest). The mod's own recipes also use Saffron in **Speed Catalyst** and Mazarine in **Catalyst Mana Infinity** (the pack replaces the latter with its own recipe).
- **Pack FAQ:** `07.faq_mana_transport_botania.md` lists all seven as the later "stronger sparks with much higher transfer rates; these act as your high-bandwidth mana pipes", and says to check the tooltip on Botania blocks to see which accept a spark.
- **Changelog:** the latest entries fix Greenhouse flower duplication with the stack upgrade and restore tiered Pure Daisy slots; none lists a spark-rate change in the 1.3.0.x line.

> [!info] Sourced
> Source: [`BOLTMAGIC/Botanical-Machinery-Extra-Reforked`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked) at commit [`fe7404fcab680352ff6b51c5b725dfd26f44c1ab`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/tree/fe7404fcab680352ff6b51c5b725dfd26f44c1ab) (`gradle.properties`: `mod_version=1.3.0.7`) and the shipped [`botanicalextramachinery-1.3.0.7.jar`](https://www.curseforge.com/minecraft/mc-mods/botanical-machinery-extra-reforked/files/10086839). Shared behaviour: [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) (class L55, `TRANSFER_RATE` L59, `tick` L86, Dispersive L102, Dominant L160, outgoing loop and ExtraBotanicalTile/Greenhouse condition L231, `updateTransfers` L250, Recessive filter L270-L277, `interact` L318, `dropAndKill` L303, `filterTransfers` L398, `registerTransfer` L436), [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java#L14-L25) (`SparkTier` values), [`ExtraBotanicalTile.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/blocks/base/ExtraBotanicalTile.java) and [`BlockEntityGreenhouse.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/blocks/tiles/BlockEntityGreenhouse.java), [`ModEntities.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/ModEntities.java), [`TooltipHandler.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/events/TooltipHandler.java), and the seven `Item*ManaSpark.java` / `Entity*ManaSpark.java` classes. Recipes: `src/main/resources/data/botanicalextramachinery/recipes/` in the same repo and the jar's `data/botanicalextramachinery/recipes/` (`base_spark.json`, `base_spark_shapeless.json`, `runic_altar/{malachite,saffron,shadow,crimson,aureate,mazarine}_spark.json`, `catalyst_speed.json`, `catalyst_mana_infinity.json`). Lexica and names: [`sparks.json`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/botanicalextramachinery/sparks.json) and `assets/botanicalextramachinery/lang/en_us.json`. Pack: 0.0.53.3 zip (`config/botanicalextramachinery/server.json5` has no `SparkTier`; `client.json5` `formattedNumberSuffix: false`; `config/ftbquests/quests/chapters/botanic.snbt`; `config/ProjectE/pregenerated_emc.json`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/`; FAQ guide). ForgeBase: [mod guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged), [changed recipes](https://forgebase.johnhalls.com/projectinfinity/tweaks/botanical-extra-machinery-reforged) and the seven item pages, all verified for 0.0.53.3 on 13 Dec 2026.

## Sources

| Source | Supports |
|---|---|
| [`EntityManaSparkPattern.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/entities/manaSpark/EntityManaSparkPattern.java) | Shared tick loop, rate usage, augment paths, ExtraBotanicalTile/Greenhouse rule, placement-related interaction |
| [`LibXServerConfig.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/config/LibXServerConfig.java) | Seven default `SparkTier` rates |
| Seven `Entity*ManaSpark.java` / `Item*ManaSpark.java` | Per-tier entity/item binding and `TRANSFER_RATE` assignment |
| [`ModEntities.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/ModEntities.java), [`ExtraBotanicalTile.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/blocks/base/ExtraBotanicalTile.java) | Entity registration, attachable blocks, `actAsMana` |
| [`TooltipHandler.java`](https://github.com/BOLTMAGIC/Botanical-Machinery-Extra-Reforked/blob/fe7404fcab680352ff6b51c5b725dfd26f44c1ab/src/main/java/net/lmor/botanicalextramachinery/events/TooltipHandler.java), `lang/en_us.json` | Spark tooltip line, names, Lexica text |
| Recipe JSONs and the 1.3.0.7 jar | Recipes, mana costs, chain order |
| [ForgeBase — Botanical Extra Machinery Reforged](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) and [tweaks](https://forgebase.johnhalls.com/projectinfinity/tweaks/botanical-extra-machinery-reforged) | 0.0.53.3 recipe changes, spark item pages, quest data |
| 0.0.53.3 pack zip | Config values, quest chain, EMC, endgame uses, FAQ |

## Related

- [[Spark Augments]] — the four Botania Augments these sparks accept, plus Botania's base Spark rules
- [[Base Spark]] · [[Malachite Spark]] · [[Saffron Spark]] · [[Shadow Spark]] · [[Crimson Spark]] · [[Aureate Spark]] · [[Mazarine Spark]]
- [[Mana generation]] — mana pools, storage cells and the transport ceiling
- [[Botanical Machinery]] — the sibling mod's machines and the Extra Machinery version note
- [[Home]]

Back to [[Home]].
