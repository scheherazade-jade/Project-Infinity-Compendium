---
type: reference
title: Honeycomb
summary: "How to get honeycomb in the pack: vanilla bees, the Mystical Agriculture Honey crop, ProjectE EMC and chest loot."
keywords:
  - honeycomb
  - bees
  - hive
  - mystical agriculture
  - honey
  - emc
  - wax
  - candle
item_id: minecraft:honeycomb
mod: Minecraft
mod_version: 1.20.1
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - items
  - honeycomb
  - guide
---

# Honeycomb

> [!abstract] In one line
> How to get honeycomb in the pack: vanilla bees, the Mystical Agriculture Honey crop, ProjectE EMC and chest loot.

**Honeycomb** (`minecraft:honeycomb`) is the vanilla bee product and the pack's candle, waxing and sealing ingredient. Project Infinity leaves it alone: no `kubejs` script mentions honeycomb and no pack recipe adds or removes it. Everything below is either vanilla Minecraft 1.20.1 or a recipe already shipped in the 0.0.53.3 instance.

## On this page

- [[#At a glance]]
- [[#1. Bees: shearing a full nest or hive (vanilla)]]
- [[#2. Mystical Agriculture: the Honey crop]]
- [[#3. Cyclic Melter → Solidifier: a net-neutral loop]]
- [[#4. ProjectE EMC]]
- [[#5. Loot and reward tables]]
- [[#6. What is not a source]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Route | Renewable | Yield | Gate |
|---|---|---|---|
| **Bee nest or beehive + shears** (vanilla) | Yes | **3 honeycomb** per harvest | A nest or hive at honey level 5 |
| **Mystical Agriculture Honey crop** | Yes | **3 Honey Essence → 6 honeycomb** | Honey Seeds (Tier 2) and farmland |
| **ProjectE EMC** | From EMC | **16 EMC** per honeycomb | ProjectE transmutation available |
| **Blood Magic chest loot** | Loot | **2–5 honeycomb** from one table | `decent_alchemy` chest |
| **Tier 2 Seed Bag** (quest reward) | Reward | **Honey Seeds**, not honeycomb | Mystical Agriculture quest 14 |

**Short version:** find a bee nest, shear it once it reaches honey level 5 — that is 3 honeycomb and the simplest source. Once you have a few, the Mystical Agriculture Honey crop is the renewable farm. The Cyclic Melter/Solidifier honeycomb loop is **net-neutral** (6 in → 6 out); see §3.

## 1. Bees: shearing a full nest or hive (vanilla)

### Finding bees and nests

Naturally generated **bee nests** (`minecraft:bee_nest`) grow on the side of an **oak, birch, mangrove or cherry tree**, hold **2–3 bees**, and always face south. The pack does not change that generation. Java Edition chance per tree in the vanilla biomes:

| Biome | Chance per tree |
|---|---:|
| Meadow | 100% |
| Plains · Sunflower Plains · Cherry Grove | 5% |
| Flower Forest | 2% |
| Mangrove Swamp | 1% |
| Forest · Birch Forest · Old Growth Birch Forest | 0.2% |

If there is no nest nearby, you can grow one. Oak, birch and cherry saplings grown with a **flower within 2 blocks (including diagonally) on the same Y level** have a **5%** chance to grow with a bee nest holding 2–3 bees — in any biome and any dimension, with any flower (including wither roses, chorus flowers and flowering azaleas). **Mangrove propagules** have a **1%** chance and need no flower.

### Moving a nest and housing the bees

- A nest or hive holds up to **3 bees**. Bees enter from any unobstructed side, top or bottom, but leave only from the front.
- **Break a bee nest with Silk Touch** to pick it up with its bees still inside; nearby bees do not become angry. Without Silk Touch the bee nest drops **nothing** and its bees come out angry, together with nearby bees. A crafted **beehive** drops itself even without Silk Touch, but its bees leave (and anger nearby bees).
- **Craft a beehive** (once you have honeycomb) from **6 planks + 3 honeycomb** in a 3×3 grid — the vanilla recipe for `minecraft:beehive`, a moved-home version of the nest.
- Two adult bees **breed** if you give each a flower; the parents then have a 5-minute cooldown and the baby takes 20 minutes to grow (flower feeds speed it by 10% each use). Bees usually range up to about **22 blocks** from their nest or hive to find flowers or attack.

### Filling it and harvesting

- A bee that has nectar flies into its nest or hive and converts it for about **2 minutes**. When it leaves, the block's **honey level** goes up by **1**, with a **1%** chance of **2**, up to a maximum of **5**. A full block shows honey dripping and stops accepting more. At level 5 there are two harvests:
  - **Shears** used on a nest or hive at honey level 5 → **3 honeycomb**, the honey level resets to 0, and the shears lose 1 durability. A **dispenser holding shears directly facing** the block does the same harvest.
  - **Glass bottle** used at level 5 → **1 honey bottle**, and the level also resets to 0. This is the same Honey Bottle the Honey Agglomeratio recipe below needs.
- **Avoiding angry bees:** put a lit **campfire** (or fire) within **5 blocks below** the nest or hive with an unobstructed smoke path. Smoke may pass through at most one solid block, and only if it is directly above the campfire; in Java a carpet on top of the campfire still lets the smoke through. Harvesting without the fire angers the bees inside and they attack you.
- A **redstone comparator** beside the block outputs a signal whose strength equals the honey level, 0–5 — useful for dispensing or shearing automatically only when full.

> [!info] Sourced — vanilla 1.20.1
> The 3-honeycomb drop, the honey-level-5 requirement, the reset to 0 and the shears damage are in the vanilla `BeehiveBlock` bytecode in `client-1.20.1-20230612.114412-srg.jar`: the shears branch calls `dropItem(new ItemStack(Items.HONEYCOMB, 3))` and then sets `honey_level` to 0. The 1-point / 1%-2-point increments capped at 5 are in `BeehiveBlockEntity`. Generation, the sapling rule, the 2-minute conversion, the 5-block campfire rule, the dispenser harvest, the 3-bee limit and the comparator output are on [Minecraft Wiki — Bee Nest](https://minecraft.wiki/w/Bee_Nest), [Minecraft Wiki — Beehive](https://minecraft.wiki/w/Beehive) and [Minecraft Wiki — Bee](https://minecraft.wiki/w/Bee), read 23 Dec 2026. The 5% sapling rule and the no-flower mangrove rule are on Bee Nest § Post-generation; the 22-block range and breeding percentages are on Bee § Breeding.

## 2. Mystical Agriculture: the Honey crop

The mod ships a **Honey** resource crop, `mysticalagriculture:honey`: **Tier 2**, material **Honey Agglomeratio**. This is the renewable route once the first honeycomb is in hand.

### Making the first Honey Seeds

The pack sets `seedCraftingRecipes = false` in `config/mysticalagriculture-common.toml`, which disables the mod's own crafting-table seed recipes. It adds its own tiered seed recipes in `kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js`. Honey Seeds sit in the **Tier 2** set:

```text
Honey Seeds (1)
H P H
P S P
H P H
```

H = **Honey Agglomeratio ×4** · P = **Prudentium Essence ×4** · S = **`kubejs:tier2_crafting_seed`** · → 1 × `mysticalagriculture:honey_seeds`

**Honey Agglomeratio** is the mod's 2×2 recipe:

```text
B C
C B
```

B = **honey bottle ×2** · C = **honeycomb ×2** · → 1 × `mysticalagriculture:honey_agglomeratio` (shaped recipes also accept the mirrored arrangement)

The two custom crafting seed tiers are:

```text
Tier 1 Crafting Seed          Tier 2 Crafting Seed
S I S                         S P S
I B I                         P T P
S I S                         S P S
```

**Tier 1:** S = Prosperity Shard ×4 · I = Inferium Essence ×4 · B = Prosperity Seed Base → 1 × `kubejs:tier1_crafting_seed`.
**Tier 2:** S = Prosperity Shard ×4 · P = Prudentium Essence ×4 · T = a Tier 1 Crafting Seed → 1 × `kubejs:tier2_crafting_seed`.

Counted up, the first Honey Seeds cost **8 honeycomb + 8 honey bottles** at the Honey Seeds step (four Agglomeratios), plus **8 Prudentium Essence, 8 Prosperity Shards, 4 Inferium Essence and 1 Prosperity Seed Base** through the seed chain. The honeycomb here is the thing you are trying to make — so start with bees, then switch to the crop.

> [!info] Sourced
> `ModCrops.class` in `MysticalAgriculture-1.20.1-7.0.24.jar` builds `HONEY` as `CropTier.TWO`, `CropType.RESOURCE`, material `mysticalagriculture:honey_agglomeratio`. The Honey Seeds pattern and the Tier 1 / Tier 2 Crafting Seed patterns are `seedtiercrafting2(...)` and the `create3x3(...)` calls in `add_seeds_crafts.js`. Honey Agglomeratio is `data/mysticalagriculture/recipes/honey_agglomeratio.json`. `seedCraftingRecipes = false` is in `config/mysticalagriculture-common.toml`. The ingredient totals are **My inference** (addition of the recipe counts above).

### Growing it and turning it into honeycomb

- Plant Honey Seeds on **any block extending `FarmBlock`** — the rules are on [[01. Mystical Agriculture|Mystical Agriculture]]. Like every Mystical Agriculture crop, it checks `instanceof FarmBlock`, not the dirt tag.
- A mature Honey crop drops **1–2 Honey Essence** and **1–2 Honey Seeds** (the second of each rides the farmland's secondary-drop chance; `secondarySeedDrops = true` in the pack), plus a 10% chance of a Fertilized Essence. The seeds make the crop self-sustaining.
- **3 Honey Essence** anywhere in one horizontal row of a crafting table (`EEE`, shaped without mirroring) → **6 honeycomb**. That is the main conversion; a mature crop drops 1–2 Honey Essence at a time, so it takes a few crops to gather 3.
- **1 Honey Essence + 1 glass bottle** → **1 honey bottle** (the mod's own shapeless recipe), if you want bottles without waiting on glass bottles at a nest.
- **Reprocessor:** 1 Honey Seed → 2 Honey Essence (the mod's `seed/reprocessor/honey.json`), a way to trade spare seeds for essence.
- **Quest reward:** the "Growing & Speed up Growth Tier 2" quest (Mystical Agriculture chapter, quest id `49BA104F2E73D3D0`) rewards one roll of the **Tier 2 Seed Bag** (`reward_tables/Tier2_Seed Bag.snbt`). Its reward list includes `mysticalagriculture:honey_seeds`; the bag is one random roll (`loot_size: 1`), so Honey Seeds are possible, not guaranteed.
- **Bulk at endgame — Essenceforge Tier 4:** the pack's `mm:essenceforge_tier4_tier2_seeds` process checks **one of each of its 27 listed Tier 2 seeds** — Honey Seeds among them — and in 20 ticks outputs **1,024 Honey Essence** (and 1,024 of every other listed Tier 2 essence). The seeds are catalysts, not consumed; the craft costs 2,147,483,647 FE and 125 mB Ether Gas per listed seed (3,375 mB total). See [[Experience farms#The endgame multiplier: Essenceforge Tier 4]] for the full Essenceforge rules.

> [!info] Sourced
> Honey Essence → honeycomb: `data/mysticalagriculture/recipes/essence/minecraft/honeycomb.json` (3 Essence in a row → 6 honeycomb, `cucumber:shaped_no_mirror`); Honey Essence → honey bottle: `essence/minecraft/honey_bottle.json`. Crop drops: `MysticalCropBlock.getDrops` bytecode in `MysticalAgriculture-1.20.1-7.0.24.jar`. Tier 2 Seed Bag: `config/ftbquests/quests/reward_tables/Tier2_Seed Bag.snbt` and `chapters/mystical_agriculture.snbt` (`table_id: 2427872771413920777L`). Essenceforge: `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js` (`tier2Seeds` 27 entries, `gasPerSeed[1] = 125`, 20 ticks, 1,024 output); the catalyst rule and energy cost are on [[Experience farms]].

## 3. Cyclic Melter → Solidifier: a net-neutral loop

The Cyclic **Melter** and **Solidifier** have honeycomb recipes, but the only fluid in the `forge:wax` tag in this pack is `cyclic:wax` itself (`data/forge/tags/fluids/wax.json` in the Cyclic jar). The ways to make `cyclic:wax` are melting honeycomb, honeycomb blocks or candles — `melter/melt_candle.json` gives 100 mB per candle, and a vanilla candle costs 1 honeycomb + 1 string — so the candle route loses honeycomb and the round-trip cannot increase the total.

| Machine | Recipe | Energy |
|---|---|---:|
| `cyclic:melter` | 1 honeycomb → **250 mB `cyclic:wax`** | 50 RF/t × 40 ticks = **2,000 RF** |
| `cyclic:melter` | 1 honeycomb block → **1,000 mB `cyclic:wax`** | 50 RF/t × 120 ticks = **6,000 RF** |
| `cyclic:solidifier` | 1 honeycomb + **500 mB `forge:wax`** → **3 honeycomb** | 200 RF/t × 40 ticks = **8,000 RF** |

- **Single-comb route: 3 → 3.** Melt **2 honeycomb** → 500 mB wax (2 × 2,000 = 4,000 RF), then the solidifier consumes **1 honeycomb** + 500 mB → **3 honeycomb** (8,000 RF). 3 honeycomb in, 3 out; 12,000 RF spent. No gain.
- **Honeycomb-block route: 6 → 6.** Craft 4 honeycomb → **honeycomb block** (vanilla 2×2, or Thermal Press packing with the 2×2 packing die for 400 FE), melt the block → 1,000 mB wax (6,000 RF), then two solidifier runs consume **2 honeycomb** + 1,000 mB → **6 honeycomb** (2 × 8,000 = 16,000 RF). That is 6 honeycomb in (4 in the block + 2 consumed in the solidifier) and 6 out; 22,000 RF spent. No gain.

The energy totals and in/out counts are **My inference** (arithmetic on the JSON values). Cyclic's solidifier also makes **beehives** (1 chest + 1 honeycomb + 1 stick + 100 mB `forge:honey` → 3 beehives) and bee nests from honeycomb — honeycomb sinks, not sources. The **Cyclic Crusher**'s `crusher/redstone_wax.json` carries a honeycomb bonus entry, but its `"percent": 0`, so no honeycomb drops from it.

> [!info] Sourced
> `data/cyclic/recipes/melter/wax_comb.json` (1 honeycomb → 250 mB wax), `melter/wax.json` (1 honeycomb block → 1,000 mB), `melter/melt_candle.json` (1 candle → 100 mB), `solidifier/honeycomb.json` (1 honeycomb + 500 mB `forge:wax` → 3 honeycomb); `data/forge/tags/fluids/wax.json` (only `cyclic:wax`); `solidifier/solidifier_honeyhive.json`; `crusher/redstone_wax.json`; Thermal Press packing: `data/thermal/recipes/machines/press/packing2x2/press_honeycomb_packing.json` (4 honeycomb + die → 1 block, 400 FE). Vanilla 2×2 and block-from-honeycomb are the vanilla recipes; the vanilla candle recipe is 1 string + 1 honeycomb on the [Minecraft Wiki — Candle](https://minecraft.wiki/w/Candle).

## 4. ProjectE EMC

If you have ProjectE's transmutation table or a condenser, honeycomb is directly purchasable with EMC. The pack's pre-generated EMC table sets:

| Item | EMC |
|---|---:|
| `minecraft:honeycomb` | **16** |
| `minecraft:honeycomb_block` | **64** |
| `minecraft:honey_bottle` | **48** |
| `mysticalagriculture:honey_agglomeratio` | **126** |

No entry in `config/ProjectE/custom_emc.json` overrides honeycomb, so the 16 EMC value above is the one in effect: 16 EMC buys one honeycomb once ProjectE transmutation is available.

> [!info] Sourced
> `config/ProjectE/pregenerated_emc.json` (`minecraft:honeycomb: 16`, `minecraft:honeycomb_block: 64`, `minecraft:honey_bottle: 48`, `mysticalagriculture:honey_agglomeratio: 126`); `config/ProjectE/custom_emc.json` (no honeycomb entry).

## 5. Loot and reward tables

- **Blood Magic chest loot (`decent_alchemy`).** The Blood Magic jar defines `data/bloodmagic/loot_tables/chests/standard_dungeon/decent_alchemy.json`; it has an entry for **2–5 honeycomb**, weight 5, quality −1. This is a possible roll from a Blood Magic dungeon chest, not a guaranteed drop.
- **Tier 2 Seed Bag** — see §2 above: the Mystical Agriculture quest grants Honey Seeds as a possible bag roll.

> [!info] Sourced
> `BloodMagic-1.18-1.20.1-3.3.8-50.jar` → `data/bloodmagic/loot_tables/chests/standard_dungeon/decent_alchemy.json` (uniform count 2–5, weight 5, quality −1), listed in `GeneratorLootTable$BMLootTables.class`.

## 6. What is not a source

These appear in recipe lists but do not make honeycomb from anything else:

- **Thermal Centrifuge** — 1 honeycomb → **100 mB `cofh_core:honey`** (+0.15 XP). **NuclearCraft Extractor** — 1 honeycomb → **100 mB `cofh_core:honey`** (power 0.5×, time 0.5×, radiation 1.0). Both consume honeycomb.
- **Thermal Press** — packing 4 honeycomb + 2×2 die → honeycomb block (400 FE); unpacking a block + unpacking die → 4 honeycomb (400 FE). Storage only.
- **Vanilla and mod crafting uses** — candles, beehives, waxed copper, Apotheosis's cobweb and rectifier recipes, Blood Magic's flask passivity, Cyclic's lamp and waxed redstone, and `mysticalagriculture:honey_agglomeratio` all consume honeycomb rather than make it.
- **Botany Pots `croparia/seed/honeycomb.json`** exists in the BotanyPots jar, but its load condition requires Croparia items and **Croparia is not installed** in 0.0.53.3; it cannot load, and it drops Croparia's own `croparia:fruit_honeycomb`, not `minecraft:honeycomb`.
- **Outer End `azure_beehive`** has a recipe conditioned on `buzzier_bees`, which is **not installed** in 0.0.53.3 — it does not load.
- **Quest reward table `common`** lists honeycomb (`random_bonus: 3`, `weight: 7.0f`), but no quest chapter in the pack references that table's id, so I found no quest that hands it out.

## Sources

| Source | Supports |
|---|---|
| [Minecraft Wiki — Beehive](https://minecraft.wiki/w/Beehive) | 3 honeycomb per shearing, honey level 0–5, reset to 0, dispenser harvest, campfire within 5 blocks below, comparator output, beehive crafting |
| [Minecraft Wiki — Bee Nest](https://minecraft.wiki/w/Bee_Nest) | Natural generation (2–3 bees, oak/birch/mangrove/cherry, biome chances), sapling post-generation (5% / 1% mangrove), 3-bee limit, Silk Touch behaviour |
| [Minecraft Wiki — Bee](https://minecraft.wiki/w/Bee) | Nectar conversion (~2 min), honey level +1 with 1% chance of +2, 22-block range, breeding cooldown and baby growth time |
| [Minecraft Wiki — Candle](https://minecraft.wiki/w/Candle) | Vanilla candle recipe: String + Honeycomb (used in the Cyclic candle → wax note) |
| Vanilla 1.20.1 client jar (`client-1.20.1-20230612.114412-srg.jar`) | `BeehiveBlock` shears branch: `Items.HONEYCOMB ×3`, honey level reset; `BeehiveBlockEntity`: honey increment 1 (1% 2) capped at 5 |
| `MysticalAgriculture-1.20.1-7.0.24.jar` | `ModCrops.class` (`HONEY`: Tier 2, resource, `honey_agglomeratio`), `MysticalCropBlock.getDrops`, recipes `essence/minecraft/honeycomb.json`, `essence/minecraft/honey_bottle.json`, `honey_agglomeratio.json`, `seed/reprocessor/honey.json` |
| Pack 0.0.53.3 files (local Prism instance) | `config/mysticalagriculture-common.toml` (`seedCraftingRecipes = false`, `secondarySeedDrops = true`, `fertilizedEssenceChance = 0.1`); `kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js` (Honey Seeds + tier seed recipes); `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`; `config/ftbquests/quests/chapters/mystical_agriculture.snbt` and `reward_tables/Tier2_Seed Bag.snbt`; `config/ProjectE/pregenerated_emc.json` and `custom_emc.json` |
| `Cyclic-1.20.1-1.13.7.jar` | `melter/wax_comb.json`, `melter/wax.json`, `solidifier/honeycomb.json`, `solidifier/solidifier_honeyhive.json`, `data/forge/tags/fluids/wax.json`, `crusher/redstone_wax.json` |
| `Thermal` / `NuclearCraft` / `BloodMagic` / `BotanyPots` / `TheOuterEnd` jars | Centrifuge and Extractor honey recipes; Blood Magic `decent_alchemy` chest table; inactive Croparia and Outer End recipes; BNP pack-jar file list |

## Related

- [[01. Mystical Agriculture|Mystical Agriculture]] — where Mystical Agriculture crops can be planted; the parent crop system
- [[Foods]] — Honey Bottle and Honey Apple food entries
- [[01. Light producing blocks|Light producing blocks]] — candles, candle cakes and the Cyclic Lamp use honeycomb
- [[Experience farms]] — the Essenceforge Tier 4 bulk seed-to-essence process
- [[Tips]] — shorter practical answers
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
