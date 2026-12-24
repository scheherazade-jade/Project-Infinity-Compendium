---
type: reference
title: Mana spending tools
summary: "Botania mana carriers and the tools, weapons, baubles and relics that spend mana: costs, discounts and pack notes."
keywords:
  - mana spending
  - mana tablet
  - ring
  - staff
  - terra blade
  - bauble
  - relic
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - mana
  - guide
---

# Mana spending tools

> [!abstract] In one line
> Botania mana carriers and the tools, weapons, baubles and relics that spend mana: costs, discounts and pack notes.

Botania's mana-using items come in two halves: the **carriers** that hold mana for you, and the **tools, weapons, baubles and relics** that spend it. This page covers both: where each item draws its mana from, what it charges per use, which discounts apply, and what Project Infinity changes.

Blocks and flowers that consume mana are elsewhere: [[Mana generation]] covers pools, spreaders, spark transport and the machinery storage route, and [[Producing Flowers]] covers the functional flowers. This page is a code-and-pack reading, not a set of in-game measurements; arithmetic on the constants is labelled **My inference**.

## On this page

- [[#How a mana cost is paid]]
- [[#Mana carriers]]
- [[#Mana Blaster]]
- [[#Rods]]
- [[#Terra tools and durability-priced gear]]
- [[#Building and utility items]]
- [[#Baubles and relics]]
- [[#MythicBotany's mana tools in this pack]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## How a mana cost is paid

- **Where it comes from.** A mana request collects every `ManaItem` in the **main inventory and offhand**, then every `ManaItem` in Botania's **accessory inventory** (worn bands, for example). It walks that list in order and takes from each eligible source until the cost is covered. An item never pays itself. The exact request is all-or-nothing: if the eligible items cannot cover the full cost, no mana is taken. (The partial helper, used by the Shifting Crust's area step, takes what it can.)
- **Carriers are sources, not spenders.** The Mana Tablet, Band of Mana, Greater Band of Mana and Mana Mirror all expose `canExportManaToItem = true`; a tool can draw from whichever appears first in the combined list. The Terra Shatterer is the exception: it can receive mana but has `canExportManaToItem = false`, so it is a sink only.
- **Two prices for a request.** `requestManaExact` charges full price. `requestManaExactForTool` applies the armour-set discount and the Unbreaking discount first (below). Rods, Manasteel, Elementium and Terrasteel tools and bows, armour durability and the Terra tools use the tool price. The **Mana Blaster, Astrolabe, Hand of Ender, Ring of Loki, all the baubles and all the relics call the full-price helper** — Manaweave or Terrasteel discounts do not reduce them. The Mana Mirror is a carrier, not a request.
- **Discounts stack as a sum.** The final price is `cost × max(0, 1 − discount)`. Only the helmet or hood of each set implements the discount, and only while the full four-piece set is worn.

| Full armour set | Tool/rod discount | Other effect |
|---|---:|---|
| **Manasteel** | **10%** | — |
| **Elementium** | **10%** | Elementium pieces also carry the pixie spawn chance attribute; that is separate from the set discount |
| **Terrasteel** | **20%** | Full set sends **10 mana every 10 ticks** to a mana item and regenerates health while hungry |
| **Manaweave** | **40%** | **Proficiency** with rods while the full set is worn |

- **Unbreaking** on the requesting tool adds **+5% discount per level** to `...ForTool` requests. It also still does its vanilla saves: in `ToolCommons`, a durability point is absorbed as long as the discounted check passes, and the mana is actually taken only on the `1/(Unbreaking + 1)` roll. So Unbreaking both lowers the price and skips the payment (**My inference** from the code).
- **Proficiency** is a Manaweave-full-set flag; it changes a rod's numbers, not its listed mana cost — except that the faster rods spend that cost more often. The rod table marks each effect.

> [!info] Sourced — payment
> [`ManaItemHandlerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/impl/mana/ManaItemHandlerImpl.java) — `getManaItems`, `getManaAccesories`, `requestManaExact`, `requestManaForTool`, `getFullDiscountForTools` (armour discount + `unbreaking * 0.05F`), `hasProficiency`. [`ToolCommons.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/ToolCommons.java) — `damageItemIfPossible`. [`ManasteelHelmItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/armor/manasteel/ManasteelHelmItem.java), [`ElementiumHelmItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/armor/elementium/ElementiumHelmItem.java), [`TerrasteelHelmItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/armor/terrasteel/TerrasteelHelmItem.java), [`ManaweaveHelmItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/armor/manaweave/ManaweaveHelmItem.java) — the 0.1/0.1/0.2/0.4 discounts, full-set conditions and Manaweave proficiency.

## Mana carriers

| Item | Item id | Capacity | How it works |
|---|---|---:|---|
| **Mana Tablet** | `botania:mana_tablet` | **500,000** | Carried in the inventory; other items draw from it for their cost. Toss it in a Mana Pool to move mana in or out; the pool transfers **1,000 × (1 + bellows) mana/tick** — 1,000/tick (20,000/s) with no Bellows. Sneak-right-click the pool with a Wand of the Forest (or use a dispenser) toggles fill/empty. Dropped tablets never despawn. Recipe: 8 Livingrock + a Mana Pearl, or 8 Livingrock + a Mana Diamond gem. |
| **Band of Mana** | `botania:mana_ring` | **500,000** | The Mana Tablet made wearable as a trinket; same capacity and rules. Crafted from a Mana Tablet + Manasteel Ingots with a mana-preserving upgrade recipe (the old Tablet's mana is added to the ring, capped at the new maximum). |
| **Greater Band of Mana** | `botania:mana_ring_greater` | **2,000,000** | Four times the Band of Mana; worn in an accessory slot. Band + one Terrasteel Ingot, again preserving the stored mana. |
| **Mana Mirror** | `botania:mana_mirror` | **the bound pool** (1,000,000 standard; 10,000 diluted) | Sneak-right-click a Mana Pool to bind it. While in the inventory, the mirror reads the pool's mana each tick; items that request mana can draw from the mirror, and the mirror removes the same amount from the bound pool. It cannot be filled by a pool, by other items, or by a Dispersive Spark, and it never exports except to inventory items. If the pool chunk is unloaded or the pool is gone, the mirror displays 0 until it finds the pool again. |

The **Band of Aura** and **Greater Band of Aura** are the passive top-up for a Mana Tablet or Band of Mana (not spenders): the Band sends 5 mana every 50 ticks and the Greater every 10 ticks to a mana item that accepts it. The Terrasteel helmet does the same at 10 mana every 10 ticks while the full set is worn.

> [!info] Sourced — carriers
> [`ManaTabletItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaTabletItem.java) — `MAX_MANA = 500000`. [`BandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/BandOfManaItem.java) — `MAX_MANA = 500000`; [`GreaterBandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/GreaterBandOfManaItem.java) — `MAX_MANA * 4`. [`ManaUpgradeRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/ManaUpgradeRecipe.java) — copies mana from all mana items in the crafting grid; [`ShapelessManaUpgradeRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/ShapelessManaUpgradeRecipe.java). [`ManaMirrorItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaMirrorItem.java) — binding, backlog, pool sync; `canReceiveManaFromPool`/`canReceiveManaFromItem` false, `canExportManaToItem` true. [`ManaPoolBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/mana/ManaPoolBlockEntity.java) — `1000 * (bellowCount + 1)` transfer per tick. Lexica: [`mana_tablet.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/mana_tablet.json), [`mana_mirror.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/mana/mana_mirror.json), [`mana_ring.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/baubles/mana_ring.json). Recipes: generated `mana_tablet.json`, `mana_tablet_alt.json`, `mana_ring.json`, `mana_ring_greater.json`, `mana_mirror.json`.

## Mana Blaster

The **Mana Blaster** (`botania:mana_gun`) is a portable Mana Spreader. It fires a burst from your position and bearing, drawing the burst's mana from the carriers in your inventory.

| Fact | Value |
|---|---|
| Base cost per shot | **120 mana** |
| Cooldown | **30 ticks**; Haste reduces it to `max(2, 30 − 8 × (amplifier + 1))` — Haste I 22 ticks, Haste II 14, Haste III 6, Haste IV+ 2 |
| Lens effects on cost | **Potency** doubles the burst's max mana to 240; **Velocity** makes it ×0.75 (90); **Messenger** makes it ÷5 (24). Other lenses change flight or effect, not the base cost |
| Burst | Starts with 120 mana; loss starts after 60 ticks at 4 mana/tick (before lenses); loses mana to distance like a spreader burst |
| Drawing rule | `requestManaExact` — **no armour-set, Unbreaking or Manaweave discount** |
| Clip | Lens Clip holds **6 lenses**; sneak-right-click in the air cycles the active slot |

> [!info] Sourced — Mana Blaster
> [`ManaBlasterItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaBlasterItem.java) — `COOLDOWN = 30`, `getBurstProps` (`maxMana = 120`, `ticksBeforeManaLoss = 60`, `manaLossPerTick = 4F`), Haste formula, `requestManaExact`. [`PotencyLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/PotencyLens.java), [`VelocityLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/VelocityLens.java), [`MessengerLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/MessengerLens.java). Lexica [`mana_blaster.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/mana_blaster.json). Recipe: generated `mana_gun.json`.

## Rods

All thirteen Botania rods call **`requestManaExactForTool`**, so the Manasteel, Elementium, Terrasteel and Manaweave discounts apply to every price below. The default is the **player-held** use; a Livingwood Avatar uses its own mana buffer and differs on some rods.

| Rod (item id) | Mana cost | What it does | Manaweave proficiency |
|---|---:|---|---|
| **Rod of the Lands** (`botania:dirt_rod`) | **75** per Dirt | Places Dirt; also supplies Dirt to the Rod of the Shifting Crust and Astrolabe at 75 per block | none |
| **Rod of the Depths** (`botania:cobble_rod`) | **150** per Cobblestone | Places Cobblestone; supplies it to the Shifting Crust/Astrolabe at 150 per block | none |
| **Rod of the Highlands** (`botania:skydirt_rod`) | **75** on the ground; **150** in mid-air | Lands' ground placement, plus placing Dirt three blocks ahead in the air (no entities in the target block) | none |
| **Rod of the Seas** (`botania:water_rod`) | **75** per use | Places a Water block; also fills a cauldron and water-fillable items such as buckets | none |
| **Rod of the Skies** (`botania:tornado_rod`) | **350** per launch | Launches you upward and gives a brief fall-damage grace period; also boosts Elytra gliding | upward speed **1.6** vs 1.25; larger Elytra boost |
| **Rod of the Molten Core** (`botania:smelt_rod`) | **30 per completed smelt** in this build (see callout) | While held, smelts a targeted block through the vanilla smelting recipe (e.g. cobble → stone → smooth stone); 32-block reach | smelt time **6 ticks** vs 10 |
| **Rod of the Hells** (`botania:fire_rod`) | **900** per ring | Summons a burning flame ring around the clicked block; also burns its caster | cooldown **600 ticks** vs 1,200 |
| **Rod of the Plentiful Mantle** (`botania:divining_rod`) | **3,000** per pulse | Highlights nearby ores through walls for the client | search radius **20** vs 15 blocks |
| **Rod of the Unstable Reservoir** (`botania:missile_rod`) | **120** per missile | While held, launches homing missiles at random targets; no target, no cost | fires every tick vs every 2 ticks (2,400/s vs 1,200/s) (**My inference**) |
| **Rod of the Bifrost** (`botania:rainbow_rod`) | **750** per bridge | Creates a rainbow bridge along your look direction; one bridge per rod at a time | length **160** vs 100 blocks; lasts **960** vs 600 ticks |
| **Rod of the Shifting Crust** (`botania:exchange_rod`) | **40** per block at hardness ≤ 10; otherwise `floor(20 + 3 × hardness)` | Swaps blocks for the selected block from your inventory (or a provider rod); area use replaces one block per tick | radius **5** vs 3 (11×11×11 vs 7×7×7); Stone of Temperance flattens one axis to 0 |
| **Rod of the Terra Firma** (`botania:terraform_rod`) | **55 × blocks changed** | While held, flattens terrain to your altitude every 10 ticks; doesn't work below sea level | radius **22** vs 16 blocks |
| **Rod of the Shaded Mesa** (`botania:gravity_rod`) | **2** per use | Grabs a mob or item you aim at; release to drop or punch to throw | thrown items **2.25** vs 1.5 blocks/tick |

> [!warning] Rod of the Molten Core — declared cost vs deducted cost
> `MoltenCoreRodItem` declares `COST = 300` and `COST_PER_TICK = COST / TIME = 30`. Each tick only *checks* 30 mana; on the tick the block changes it calls `requestManaExactForTool(stack, player, COST_PER_TICK, true)` once. The documented total of 300 is never deducted in this build; the code takes **30 per smelted block**. **My inference from reading the source; not tested in game.**

> [!info] Sourced — rods
> Source: [`rod/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod) — [`LandsRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/LandsRodItem.java) (`COST = 75`), [`DepthsRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/DepthsRodItem.java) (`150`), [`HighlandsRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/HighlandsRodItem.java) (`COST * 2`), [`SeasRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/SeasRodItem.java) (`75`), [`SkiesRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/SkiesRodItem.java) (`350`, `FLY_TIME = 20`, `FALL_MULTIPLIER = 3`), [`MoltenCoreRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/MoltenCoreRodItem.java) (`TIME = 10`, `COST = 300`), [`HellsRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/HellsRodItem.java) (`900`, `COOLDOWN = 1200`), [`PlentifulMantleRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/PlentifulMantleRodItem.java) (`3000`, radius 15/20), [`UnstableReservoirRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/UnstableReservoirRodItem.java) (`COST_PER = 120`), [`BifrostRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/BifrostRodItem.java) (`MANA_COST = 750`, `TIME = 600`, length 100/160), [`ShiftingCrustRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/ShiftingCrustRodItem.java) (`COST = 40`, hardness formula, range), [`TerraFirmaRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/TerraFirmaRodItem.java) (`COST_PER = 55`), [`ShadedMesaRodItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/rod/ShadedMesaRodItem.java) (`COST = 2`). Lexica text and recipes: generated `*_rod.json` under `data/botania/recipes/` and [`en_us.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/lang/en_us.json).

## Terra tools and durability-priced gear

### Terra Shatterer

The **Terra Shatterer** (`botania:terra_pick`) is both a mana sink and a mana store.

| Rank | Stored mana needed | Active ability (clicked face) |
|---|---:|---|
| D | 0 | none |
| C | **10,000** | a 3-block column (or a single block from a top/bottom face) |
| B | **1,000,000** | **3×3** |
| A | **10,000,000** | **5×5** |
| S | **100,000,000** | **7×7** |
| SS | **1,000,000,000** | **9×9** |

- **Filling it:** toss it on an outputting Mana Pool to fill it; like any mana item it can receive from the pool, but it **cannot export mana** anywhere. Crafting it with a charged Mana Tablet also transfers that mana into the tool through the mana-upgrade recipe. Max is `Integer.MAX_VALUE`.
- **Rank** is only the stored-mana threshold; it does not change mining speed. Toggle the ability with **sneak-right-click**; only ranks C+ have one. With the ability on, it drains **1 mana/tick at C, 2 at B, 3 at A, 4 at S and 5 at SS** while you are not swinging, so a tool sitting at a threshold can drop a rank. A **Ring of Thor** adds one rank to the area and spreads it on all three axes; the **Stone of Temperance** caps the area at level 2.
- **Mining cost:** each block broken costs durability; `MANA_PER_DAMAGE = 100` mana pays that durability when the mana is available (through `ToolCommons`). Its inherited passive repair uses the Manasteel pickaxe's 120, not 200 (see the table).

### Durability-priced gear

Tools and armour in the Manasteel family can **pay durability with mana from your inventory**: when a point of damage is taken, the tool is spared if the discounted cost can be covered (with the Unbreaking roll described above). Separately, damaged pieces **repair themselves 1 durability/tick** for twice the per-point rate, if the player has that much mana.

| Item family | Mana per durability point | Passive repair, per durability |
|---|---:|---:|
| Manasteel pickaxe, axe, shovel, hoe, sword | **60** | **120** |
| Manasteel shears | **30** | **60** |
| Elementium tools (inherit Manasteel) | same — **60** (shears **30**) | same — 120 / 60 |
| Manasteel / Elementium / Terrasteel armour | **70** | **140** |
| Manaweave Cowl | **30** | **60** |
| Other Manaweave pieces | **70** (inherited) | **140** |
| Livingwood Bow | **40** | **80** |
| Crystal Bow | **200** per shot/damage point (**100** with Infinity) | **80** (inherited from Livingwood Bow) |
| Terra Blade | **100** | **200** |
| Terra Truncator | **100** | **200** |
| Terra Shatterer | **100** | **120** (inherited from Manasteel pickaxe) |
| Starcaller / Thundercaller | **120** / **60** | 240 / 120 |
| Glass Pick (Vitreous Pickaxe) | **160** | **120** (inherited from Manasteel pickaxe) |

- **Terra Blade:** a full-strength swing fires a green mana beam (100-mana burst, 33 mana per hit); the burst is created with its own mana and does not charge the player. The swing itself costs durability, paid at 100 mana.
- **Terra Truncator:** fells a tree in a breadth-first search up to 32 blocks (leaves are limited to 3 steps), 10 blocks/tick; sneak or the Stone of Temperance disables it. Each log/leaf costs durability, paid at 100 mana. It has no separate mana cost.
- **Terra Blade and Truncator** extend the Manasteel sword/axe and inherit their repair. **Terra Shatterer** extends the Manasteel pickaxe; its repair uses the pickaxe's hard-coded 60 × 2 = 120, not `getManaPerDamage() * 2`.
- **Crystal Bow** conjures an arrow when it can see 200 mana (100 with Infinity); it still hurts the bow for 1 durability, and the durability is what spends the mana. With Infinity + Unbreaking the payment is halved and then rolled again (**My inference** on the stacking).
- **Manaweave** has a lower repair cost on the Cowl only (30); the other three pieces inherit Manasteel's 70. Its 40% discount applies to tool and rod requests (including tool self-repair); armour passive repair is a separate, undiscounted call.

> [!info] Sourced — tools and durability
> [`TerraShattererItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraShattererItem.java) — `LEVELS`, `MANA_PER_DAMAGE = 100`, `inventoryTick` rank drain, area maths, `ManaItemImpl`. [`TerraBladeItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraBladeItem.java) — 100-mana burst, 33 per hit, `hurtAndBreak`. [`TerraTruncatorItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraTruncatorItem.java) — `BLOCK_RANGE = 32`, `LEAF_BLOCK_RANGE = 3`, `BLOCK_SWAP_RATE = 10`, `MANA_PER_DAMAGE = 100`. [`ToolCommons.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/ToolCommons.java) — `damageItemIfPossible`. Manasteel/Elementium/Manaweave/Terrasteel classes under [`equipment/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment) — per-tool constants, `inventoryTick` repairs, `ManaweaveHelmItem.getManaPerDamage` (30), `ManaweaveArmorItem` inheritance (70). [`LivingwoodBowItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/bow/LivingwoodBowItem.java), [`CrystalBowItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/bow/CrystalBowItem.java) (`ARROW_COST = 200`), [`VitreousPickaxeItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/VitreousPickaxeItem.java) (160), [`StarcallerItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/StarcallerItem.java) (120), [`ThundercallerItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/ThundercallerItem.java) (inherits 60). Lexica [`terra_pick.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/terra_pick.json), [`terra_sword.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/terra_sword.json), [`terra_axe.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/terra_axe.json), [`mana_gear.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/mana_gear.json), [`manaweave.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/manaweave.json), [`livingwood_bow.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/livingwood_bow.json), [`crystal_bow.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/tools/crystal_bow.json).

## Building and utility items

| Item | Cost | Notes |
|---|---:|---|
| **Worldshaper's Astrolabe** (`botania:astrolabe`) | **320 × side length** per placement: **960** (3×3), **1,600** (5×5), **2,240** (7×7), **2,880** (9×9), **3,520** (11×11) | Uses full-price `requestManaExact`, so no armour discount. Blocks also come from your inventory or from provider items (Rod of the Lands 75/Dirt, Rod of the Depths 150/Cobblestone, Hand of Ender 5/block); those providers charge their own cost on top. |
| **Hand of Ender** (`botania:ender_hand`) | **250** for your own Ender Chest; **5,000** for another player's Ender Chest; **5** per block supplied to the Shifting Crust/Astrolabe | Full-price helper. The other-player mode is enabled in this pack (`enderPickpocket = true`). |
| **Ring of Loki** (`botania:loki_ring`) | Per block placed at each cursor: **1, 1, 2, 2, 3, 4, 5, 7, 9, 10** for 1–10 cursors; **N** for N > 10 | Full-price helper. Also lets the Terra Shatterer and Terra Truncator act at all stored cursors (`breakOnAllCursors`), where the tools pay their own costs. |
| **Lens Clip** (`botania:clip`) | — | Capacity only: stores 6 lenses for a Mana Blaster; no mana cost of its own. |

> [!info] Sourced — utility items
> [`AstrolabeItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/AstrolabeItem.java) — `BASE_COST = 320`, default size 3, size cycle 3→11 by +2, `size * BASE_COST`, `requestManaExact`. [`EnderHandItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/EnderHandItem.java) — 250 / 5,000 / 5. [`RingOfLokiItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/relic/RingOfLokiItem.java) — cursor cost formula and `breakOnAllCursors`. [`ManaBlasterItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaBlasterItem.java) — `CLIP_SLOTS = 6`. Pack config [`botania-common.toml`](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) — `enderPickpocket = true`.

## Baubles and relics

These all call the full-price helper, so no armour-set or Unbreaking discount applies.

| Item (id) | Trigger | Mana cost | Notes |
|---|---|---:|---|
| **Flugel Tiara** (`botania:flight_tiara`) | Flying | **35/tick** while flying; **105/tick** when the flight bar is empty and an Eye of the Flugel is carried | 1,200-tick flight bar; recovers 1 per 2 ticks while not flying (slower while gliding); dash/glide; see the quest conflict below |
| **Eye of the Flugel** (`botania:flugel_eye`) | Sneak-right-click bound spot, hold use 40 ticks | **10 × distance** blocks | Teleports to the bound location in the same dimension; carrying it also allows a Tiara to fly on an empty bar at 105/tick |
| **Sojourner's Sash** (`botania:travel_belt`) | Moving forward | **1 mana per 10 ticks** while the boost is moving you; 1 mana must be available for the step-height/jump check | 0.65 step-height bonus; jump boost needs 1 mana available |
| **Ring of Chordata** (`botania:water_ring`) | In water or a bubble | **3/tick** | Conduit Power + Dolphin's Grace while paid; Stone of Temperance suppresses Dolphin's Grace |
| **Ring of the Mantle** (`botania:mining_ring`) | Each attack swing | **5 per swing** | Haste II while mana is available; the effect drops when mana runs out |
| **Invisibility Cloak** (`botania:invisibility_cloak`) | Worn | **2/tick** | Continuous invisibility while it can pay |
| **Third Eye** (`botania:third_eye`) | Mobs within 24 blocks | **2 per mob** per glowing refresh (12-tick glow) | Walks every mob in range each tick; cost scales with mob count |
| **Tainted Blood Pendant** (`botania:blood_pendant`) | Worn | Per-tick share of the brew's cost: `manaCost ÷ duration ÷ (1 + amplifier) × 2.5`, rounded up; fractional costs are charged probabilistically | **My inference**: e.g. a Speed brew (4,000 over 1,800 ticks, level II) is 3/tick; Regeneration (7,000 over 500 ticks, level II) is 18/tick |
| **Charm of the Diva** (`botania:diva_charm`) | Player damages a mob (60% chance to try) | **250** on a successful charm | Nearby hostile mobs are turned on the charmed target; 20-block range |
| **Benevolent Goddess' Charm** (`botania:goddess_charm`) | Explosion within 8 blocks of the wearer | **1,000** per protected explosion | Prevents block damage, not entity damage; the first nearby wearer who can pay covers it |
| **Fruit of Grisaia** (`botania:infinite_fruit`) | While eating | **500/tick** | Restores 2 hunger / 2.4 saturation every 5 ticks; use duration 32 ticks; right-player check |
| **Key of the King's Law** (`botania:king_key`) | While holding use | **150 per sword**, up to **20** per hold (3,000 total) | Each sword is one tick's spawn; stops when mana runs out |
| **Ring of Thor** (`botania:thor_ring`) | Passive | — | Not a spender: Terra Shatterer gains +1 rank and a three-dimensional area |
| **Ring of Odin** (`botania:odin_ring`) | Passive | — | Not a spender: +20 max health and several damage immunities |

> [!warning] Quest 65 vs the code — Flugel Tiara cost
> Project Infinity's quest 65 says the Tiara flies for *"1,400 mana per second"*. Botania 1.20.1-456's `FlugelTiaraItem` uses `COST = 35` per tick while flying, which is **700 mana/s** (35 × 20); the overkill cost with an Eye of the Flugel is 105/tick, **2,100/s**. The quest figure matches neither. **My inference** from the quest text and the source; not measured in game.

> [!info] Sourced — baubles and relics
> [`FlugelTiaraItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/FlugelTiaraItem.java) — `COST = 35`, `COST_OVERKILL = 105`, `MAX_FLY_TIME = 1200`, regen, flight-bar rules. [`EyeOfTheFlugelItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/relic/EyeOfTheFlugelItem.java) — `pointDistanceSpace(...) * 10`, 40-tick use. [`SojournersSashItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/SojournersSashItem.java) — `COST = 1`, `COST_INTERVAL = 10`. [`RingOfChordataItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/RingOfChordataItem.java) (3), [`RingOfTheMantleItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/RingOfTheMantleItem.java) (5), [`InvisibilityCloakItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/InvisibilityCloakItem.java) (2), [`ThirdEyeItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/ThirdEyeItem.java) (2), [`TaintedBloodPendantItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/TaintedBloodPendantItem.java), [`CharmOfTheDivaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/CharmOfTheDivaItem.java) (250), [`BenevolentGoddessCharmItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/BenevolentGoddessCharmItem.java) (1,000), [`FruitOfGrisaiaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/relic/FruitOfGrisaiaItem.java) (500), [`KeyOfTheKingsLawItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/relic/KeyOfTheKingsLawItem.java) (150, cap 20), [`RingOfLokiItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/relic/RingOfLokiItem.java). Lexica under [`baubles/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/baubles), [`ender/flight_tiara.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/ender/flight_tiara.json), [`alfhomancy/`](https://github.com/VazkiiMods/Botania/tree/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/alfhomancy). Pack quest text: `config/ftbquests/quests/chapters/botania.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` in the 0.0.53.3 zip.

## MythicBotany's mana tools in this pack

MythicBotany 1.20.1-4.0.4 is shipped in Project Infinity and extends the same mana system. See [[Armor and weapon upgrades]] for the Alfsteel upgrade path and the per-piece armour bonuses.

| Item | Item id | Mana cost | Notes |
|---|---|---:|---|
| **Alf Blade / Alf Shatterer / Alf Truncator** | `mythicbotany:alfsteel_sword`, `alfsteel_pick`, `alfsteel_axe` | **200** per durability point | 4,600 durability; extend Botania's Terra Blade / Terra Shatterer / Terra Truncator; the pick keeps the Shatterer's rank mechanics |
| **Alfsteel armour** | `mythicbotany:alfsteel_helmet`, `alfsteel_chestplate`, `alfsteel_leggings`, `alfsteel_boots` | **100** per durability point | 5,200 durability; full set inherits the Terrasteel helm's 20% discount; the helm also sends 10 mana every 10 ticks to a mana item |
| **Greatest Band of Mana** | `mythicbotany:mana_ring_greatest` | — (carrier) | **4,000,000** capacity, worn; extends Band of Mana |
| **Cursed Ring of Andwari** | `mythicbotany:cursed_andwari_ring` | up to **500/tick** from inventory mana items | `requestMana` (partial) every tick; also poisons every 20 ticks. The cleansed Ring of Andwari is a different, non-draining item |

> [!info] Sourced — MythicBotany
> MythicBotany 4.0.4 source ([`noeppi-noeppi/MythicBotany`](https://github.com/noeppi-noeppi/MythicBotany), `master`): [`AlfsteelPick.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/AlfsteelPick.java), [`AlfsteelSword.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/AlfsteelSword.java), [`AlfsteelAxe.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/AlfsteelAxe.java), [`AlfsteelArmor.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/AlfsteelArmor.java), [`AlfsteelHelm.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/AlfsteelHelm.java), [`GreatestManaRing.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/alftools/GreatestManaRing.java), [`ItemAndwariRingCursed.java`](https://github.com/noeppi-noeppi/MythicBotany/blob/master/src/main/java/mythicbotany/bauble/ItemAndwariRingCursed.java). Pack config: `overrides/config/mythicbotany.json5` in the [0.0.53.3 zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) — `alftools.durability.{armor,pickaxe,axe,sword}.{max_durability,mana_per_durability}` (armor 5,200/100; tools 4,600/200).

## Project Infinity notes

- **Botania 1.20.1-456-FORGE** is the build in 0.0.53.3 (unchanged in that release).
- **Config:** `config/botania-common.toml` sets `enderPickpocket = true` (Hand of Ender other-player chests work) and `relics = true`; `harvestLevels.boreLens = 3` is unrelated to the tools here but is the pack's Bore Lens tier.
- **Quests:** the Botania chapter has tasks for the Mana Tablet (quest 27, *Mana transfer between pools*), Band of Mana (29), Greater Band of Mana (30), Manasteel armour and tools (33–34), Terrasteel Tools (49, optional; asks for the Terra Blade, Terra Shatterer and Terra Truncator), Flugel Tiara (65), Mana Mirror (67), and the relics — Eye of the Flugel (69), Key of the King's Law (70), Fruit of Grisaia (71), Ring of Loki (72), Ring of Thor (73), Ring of Odin (74). Quest 75 also has the AE2 note that right-clicking with a Mana Tablet sets an AE2 filter to mana.
- **Pack-added relic recipes:** `kubejs/server_scripts/mods_recipes/botania/add.js` adds six shaped recipes that turn a **Dice of Fate** into any one of `infinite_fruit`, `king_key`, `flugel_eye`, `thor_ring`, `odin_ring` or `loki_ring`, all with `.noShrink()` — the die is not consumed. Quest 68 still describes the original right-click roll of six relics.
- **Rune of Water override:** the pack replaces the Fishing Rod in `runic_altar/water.json` with Mana String. Among the items here, the Rod of the Depths, Rod of the Seas, Ring of Chordata and Benevolent Goddess' Charm use Rune of Water, so their recipes pass through that change. No KubeJS recipe script targets the tool, rod, Band, Tablet or Mirror items themselves; the Mana Tablet, Terra Truncator and Crystal Bow appear elsewhere only as ingredients in Extended Crafting endgame recipes.
- **No in-game measurements:** every cost is taken from the Botania 1.20.1-456 source, the pack files and the Lexica; nothing in this page was measured in a running game.

> [!info] Sourced — Project Infinity
> 0.0.53.3 pack zip (`overrides/config/botania-common.toml`, `kubejs/server_scripts/mods_recipes/botania/add.js`, `kubejs/data/botania/recipes/runic_altar/water.json`, `config/ftbquests/quests/chapters/botania.snbt`, `kubejs/assets/ftbquestlocalizer/lang/en_us.json`). Quests and localised text read from those files on 23 Dec 2026. ForgeBase's [Botania tweaks page](https://forgebase.johnhalls.com/projectinfinity/tweaks/botania) lists the Rune of Water change (and marks Mana Diamond, Manasteel Ingot and Rune of Earth as pack-changed recipes).

## Sources

| Source | Supports |
|---|---|
| [`ManaItemHandlerImpl.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/impl/mana/ManaItemHandlerImpl.java) | Payment order, exact/partial requests, discount stack, proficiency |
| [`ManaTabletItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaTabletItem.java), [`BandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/BandOfManaItem.java), [`GreaterBandOfManaItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/bauble/GreaterBandOfManaItem.java), [`ManaMirrorItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaMirrorItem.java) | Carrier capacities and transfer rules |
| [`ManaBlasterItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/ManaBlasterItem.java) + lens classes | Blaster cost, cooldown, lens modifiers, clip |
| `common/item/rod/*.java` | All thirteen rod costs, cooldowns and proficiency effects |
| [`TerraShattererItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraShattererItem.java), [`TerraBladeItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraBladeItem.java), [`TerraTruncatorItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/terrasteel/TerraTruncatorItem.java), [`ToolCommons.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/equipment/tool/ToolCommons.java) | Terra ranks, area and drain; durability-paid tools |
| `common/item/equipment/armor/{manasteel,elementium,terrasteel,manaweave}/*.java` | Set discounts, proficiency, repair rates |
| `common/item/equipment/bauble/*.java`, `common/item/relic/*.java`, `common/item/AstrolabeItem.java`, `common/item/EnderHandItem.java` | Bauble/relic/utility costs |
| Botania Lexica entries under `assets/botania/patchouli_books/lexicon/en_us/entries/` | Item descriptions and taglines |
| 0.0.53.3 pack zip | `botania-common.toml`, `botania.snbt`, `ftbquestlocalizer/lang/en_us.json`, `add.js`, `runic_altar/water.json` |
| [ForgeBase — Botania tweaks](https://forgebase.johnhalls.com/projectinfinity/tweaks/botania) · [item pages](https://forgebase.johnhalls.com/projectinfinity/items/botania/mana_tablet) | Pack-changed recipe list; sample item pages mark the tool recipes as mod recipes |
| [`noeppi-noeppi/MythicBotany`](https://github.com/noeppi-noeppi/MythicBotany) + `mythicbotany.json5` | Alfsteel, Greatest Band of Mana, Cursed Ring of Andwari |

## Related

- [[Mana generation]] — pools, spreaders, transport and the machinery storage route
- [[Elven Gateway Core]] — pool capacity and the Alfheim gate
- [[Spark Augments]] — Dispersive charging and what does not accept it
- [[Armor and weapon upgrades]] — upgrade paths, Terra Shatterer ranks, Alfsteel
- [[Flowers]] — generating and producing flowers
- [[Home]]

Back to [[Home]].
