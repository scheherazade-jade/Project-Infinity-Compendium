---
type: block
subtype: ore
title: Lava Crystal Ore
summary: "Three Lava Crystal Ore variants: generation heights, hardness, drops, silk touch and fortune."
keywords:
  - lava crystal ore
  - ore
  - armorplus
  - worldgen
  - drops
  - mining
mod: ArmorPlus
mod_version: 1.20.1-20.2.3
block_id: armorplus:ore_lava_crystal
block_ids:
  - armorplus:ore_lava_crystal
  - armorplus:ore_lava_crystal_stone
  - armorplus:ore_lava_crystal_obsidian
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
tool: Pickaxe
verified: 2026-12-23
tags:
  - resource-block
  - mineable-block
  - world/overworld
  - mod/armorplus
---

# Lava Crystal Ore

> [!abstract] In one line
> Three Lava Crystal Ore variants: generation heights, hardness, drops, silk touch and fortune.

Three ore blocks share the on-screen name **Lava Crystal Ore**. They are the only natural source of Lava Crystal in the pack; every Lava Crystal block ultimately needs crystals, and these ores are where they come from.

| | Base | Stone | Obsidian |
|---|---|---|---|
| Block ID | `armorplus:ore_lava_crystal` | `armorplus:ore_lava_crystal_stone` | `armorplus:ore_lava_crystal_obsidian` |
| Name in the mod's guide | Compressed *(My inference from ID → guide name)* | Stone | Obsidian |
| Hardness | 25 | 10 | 20 |
| Blast resistance | 2000 | 500 | 1000 |
| Light emitted | 8 | 0 | 4 |
| Pickaxe needed | Diamond | Iron | Diamond |
| Drops (no silk touch) | 1–2 Lava Crystal | 1–2 Lava Shard | 3–7 Lava Shard |
| In-game guide's Y band (stale) | Y 0–4 | Y 12–20 | Y 6–10 |
| Actual generation band | Whole column | Y −64–120 | Whole column |

> [!info] Sourced
> Block IDs and registration: ArmorPlus `ModBlocks.java`, branch `1.20.1`. Hardness, blast resistance and light: `Variant.java` (`STONE(10, 500, 0)`, `OBSIDIAN(20, 1000, 4)`, `ORIGINAL(25, 2000, 8)`). Tool tiers: `ModBlockTagProvider.java` (stone → `needs_iron_tool`; obsidian and base → `needs_diamond_tool`). Drops: `ModBlockLootTableProvider.java`. The guide's Y bands come from `blocks/ore_lava_crystal.json`; the actual bands come from the `worldgen/placed_feature` JSON. All read from <https://github.com/sokratis12GR/ArmorPlus/tree/1.20.1>. **Game files (local 0.0.53.3 instance, checked 2026-12-23):** `mods/armorplus-1.20.1-20.2.3.jar` carries the same `placed_feature` counts (15 / 25 / 20) and height anchors (`above_bottom` −60 / 0 / −30, `below_top` −30 / 200 / 0), the same loot tables (1–2 crystals, 1–2 shards, 3–7 shards) and the guide entry whose text still says Y 0–4 / 12–20 / 6–10; `config/jamd/mining.json` lists all three ores; `kubejs/server_scripts/mods_recipes/armorplus/add.js` holds the two smelting recipes; the two Empowerer scripts, the Powah energizing recipe and the extendedcrafting scripts (`crystaltine_ingot.js`, `neutron_collector.js`, `philosophers_stone.js`) are present; neither ProjectE EMC file has a `lava_crystal` entry.

## On this page

- [[#Where it generates]]
- [[#How to mine it]]
- [[#What the drops are worth]]
- [[#Efficient farming]]
- [[#What Lava Crystal is used for]]
- [[#Related]]

## Where it generates

> [!info] Sourced
> The ore is added to **Overworld biomes only** — the biome modifier targets `#minecraft:is_overworld` in the `underground_ores` step. Source: `data/armorplus/forge/biome_modifier/ore_lava_crystal*.json` on the `1.20.1` branch.

- **Overworld** — all three variants, all Overworld biomes.
- **Mining Dimension (Just Another Mining Dimension)** — all three variants are in the pack's `config/jamd/mining.json` ore list, so the same ores are available there. Source: [ForgeBase JAMD guide, config table](https://forgebase.johnhalls.com/projectinfinity/mods/just-another-mining-dimension).
- **Not** in the Nether, the End or the Hunting Dimension — there is no biome modifier or config entry for any of them.

### Depth chart

![[Lava Crystal Depth Chart.svg|720]]

*Base and Obsidian fill the column; Stone stops at Y 120. The dashed band is the mod guide's claimed 0–20 range, which the worldgen files do not follow.*

### Generation settings

| | Base | Stone | Obsidian |
|---|---|---|---|
| Placement attempts per chunk | 15 | 25 | 20 |
| Height range in the shipped JSON | `above_bottom -60` → `below_top -30` | `above_bottom 0` → `below_top 200` | `above_bottom -30` → `below_top 0` |
| That range in Overworld coordinates | Y −124 → Y 350 | Y −64 → Y 120 | Y −94 → Y 320 |
| Height band in the mod's guide | Y 0–4 | Y 12–20 | Y 6–10 |

> [!warning] The guide's Y bands are stale — the JSON is what generates
> The in-game guide claims Y 0–4 / 6–10 / 12–20. The `placed_feature` files that actually generate the ore use relative anchors that resolve far wider: **base and obsidian cover the whole column**, and **stone runs from bedrock to Y 120**. A `below_top` of −30 means 30 blocks **above** the build limit, which looks like a sign error in the mod's data — but it is the data the game runs, and JAMD feeds the same anchors through vanilla placement in the Mining Dimension.
>
> **My inference, from the code and data rather than an in-game test:** do not dig at Y 0–20 expecting a narrow band. Mine anywhere for the base and obsidian variants, or at or below Y 120 for the stone variant.
>
> Sources: `worldgen/placed_feature/ore_lava_crystal*.json`, the guide entry above, and JAMD's `MinecraftOreCompact` for the Mining Dimension.

## How to mine it

- **Silk Touch** drops the ore block itself; without it the block drops its crystal or shards.
- **Fortune** adds bonus drops the same way it does for vanilla ores.
- Bring a **diamond pickaxe**: the base and obsidian variants will not drop otherwise. The stone variant only needs iron.
- Carry **two picks**: Silk Touch for the stone variant, Fortune III for the base and obsidian variants. The next table shows why one enchantment is not best for all three.

## What the drops are worth

| Ore | Direct, no Fortune | Direct, Fortune III | Silk Touch + furnace | Best |
|---|---|---|---|---|
| Base | 1–2 Lava Crystal (avg 1.5) | **≈3.3 Lava Crystal** | 2 Lava Crystal | **Fortune III** |
| Stone | 1–2 Lava Shard (≈0.17 crystal) | ≈3.3 shards (≈0.37 crystal) | **1 Lava Crystal** | **Silk Touch** |
| Obsidian | 3–7 Lava Shard (≈0.56 crystal) | **≈11 shards (≈1.22 crystal)** | — (no recipe) | **Fortune III** |

> [!info] Sourced, with one calculation
> Direct drops: `ModBlockLootTableProvider.java` (base 1–2 crystals; stone 1–2 shards; obsidian 3–7 shards). Smelting recipes are pack additions in `kubejs/server_scripts/mods_recipes/armorplus/add.js`: `event.smelting('armorplus:lava_crystal', 'armorplus:ore_lava_crystal_stone')` and `event.smelting('2x armorplus:lava_crystal', 'armorplus:ore_lava_crystal')`. Shards convert 9:1 to crystals. The **Fortune III column is my arithmetic** using vanilla's ore-bonus formula (expected ×2.2 at Fortune III); it is an average, not a guarantee.

## Efficient farming

### Routes at a glance

```mermaid
flowchart LR
  B["Base ore<br/>1–2 crystals · Fortune III ≈3.3<br/>silk + smelt = 2"] --> C["Lava Crystal"]
  S["Stone ore<br/>1–2 shards · silk + smelt = 1"] --> SH["Lava Shard"]
  O["Obsidian ore<br/>3–7 shards"] --> SH
  SH -->|"9 = 1"| C
  E["Mechanical Empowerer<br/>64 per operation"] --> C
  P["Powah energizing<br/>1 per craft"] --> C
  C --> BL["Block of Lava Crystal"] --> CB["Compressed Lava Crystal Block"]
  C -->|"throw in lava"| I["Infused Lava Crystal"] --> IB["Block of Infused Lava Crystal"] --> ICB["Compressed Infused Lava Crystal Block"]
```

### Early and mid game: two picks, target the base variant

- **Base variant with Fortune III** is the best return per block: about **3.3 crystals per ore**, and it generates through the whole column in both the Overworld and the Mining Dimension.
- **Stone variant with Silk Touch + a furnace** is the only way to make it worthwhile: 1 crystal per block versus roughly a third of a crystal from Fortune III shards.
- **Obsidian variant with Fortune III** gives about 1.2 crystals per block in shards; never silk-touch it, because the block has no recipe.
- **Quarry the Mining Dimension.** All three variants are in `config/jamd/mining.json`; the base and obsidian variants are full-height, and the stone variant runs from bedrock to Y 120. See [[Mining Dimension]].

> [!tip] The single biggest mistake
> Mining the **stone** variant with Fortune instead of Silk Touch throws away about two-thirds of its value: 1–2 shards is 0.11–0.22 of a crystal, while smelting the block gives a whole one.

### Late game: bulk-craft them in the Mechanical Empowerer

The pack's only mass-production recipe I found in its files is a **Masterful Machinery** process. It turns redstone materials and Mystical Agriculture Fire Essence into crystals in batches:

| Tier | Inputs | Energy | Time | Output |
|---|---|---|---|---|
| 1 | 64 Flux-Infused Gem + 64 Redstone + 64 Redstone Alloy Ingot + 64 Extended Crafting Redstone Ingot + 256 Fire Essence | 400,000 FE | 1 tick | **64 Lava Crystal** |
| 2 | 256 of each redstone item + 1,024 Fire Essence | 40,000,000 FE | 1 tick | **256 Lava Crystal** |

Tier 1 is the efficient one: **6,250 FE per crystal**. Tier 2 is **156,250 FE per crystal** — 25× the energy for the same 4:1 material ratio — so build tier 2 only if you need the throughput.

Fire Essence is renewable: the pack crafts **Fire Seeds** from Fire Agglomeratio, Inferium Essence and a tier-1 crafting seed (`kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js`), and the crop supplies the essence. That makes the Empowerer a closed loop once the redstone supply is automated.

**Full method page: [[Lava Crystals]]** — machine layout, feeding and per-crystal costs.

> [!info] Sourced
> Recipe: `kubejs/server_scripts/mods_recipes/masterfull_machinery/mechanical_empowerer/mechanical_empowerer_recipes_tier1.js` and `..._tier2.js` in the 0.0.53.2 pack. Tier 1 uses `mm:mechanical_empowerer_structure1`, 1 tick, 400,000 FE, 64 out; tier 2 uses `structure2`, 1 tick, 40,000,000 FE, 256 out. Fire Seed recipe: `add_seeds_crafts.js`.

### Small-scale renewable: Powah energizing

One Lava Crystal per **50,000 FE** plus 5 items — Flux-Infused Gem, Redstone, Redstone Alloy Ingot, Extended Crafting Redstone Ingot and a Lava Bucket (`kubejs/data/powah/recipes/energizing/armorplus/lavacrystal.json`). It is fully automatable and needs no ore, but at one crystal per craft it is a trickle, not a bulk method.

### Dead ends worth knowing

- **No Lava Crystal crop.** The pack's Mystical Agriculture seed list has no Lava Crystal seed, so there is no farm for the item itself.
- **No EMC.** The pack's ProjectE config (`custom_emc.json`, `pregenerated_emc.json`, `mapping.toml`) has no `armorplus:lava_crystal` entry, so it cannot be bought or duplicated with EMC.
- **Obsidian ore does not smelt.** Its only use is the 3–7 shards.

Shards and crystals convert at 9:1 both ways:

- 9 × Lava Shard (3×3) → 1 × Lava Crystal — `armorplus:crafting/shaped/storage/lava_crystal`
- 1 × Lava Crystal → 9 × Lava Shard — `armorplus:crafting/shaped/storage/lava_shard_to_item`

> [!tip] The crystals are also fuel
> Lava Crystal burns for **20,000 ticks** in a furnace (100 items) and Infused Lava Crystal for **22,000** (110). Both are fire resistant, so the drop is not destroyed by the lava it is thrown into. Source: `LavaCrystalItem.java` (`burnTime = {20000, 22000}`, `fireResistant()`).

## What Lava Crystal is used for

- [[Block of Lava Crystal]] — 9 crystals per block.
- 9 Lava Shards (decraft).
- **Ultimate Gem** — 12 per craft (Extended Crafting shapeless table).
- **Philosopher's Stone** — one of its ingredients (ProjectE).
- **ME Infinity Cell** — 256 per craft (pack-added Applied Energistics recipe).
- Three quests in the **"ProjectE Philo Stone"** chapter ask for Lava Crystal: one for 2, plus follow-ups for 1 each.

Sources: [ForgeBase Lava Crystal page](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/lava_crystal) (recipes, uses, quests), read from the pack's 0.0.53.2 recipe dump.

## Related

- [[Block of Lava Crystal]] · [[Compressed Lava Crystal Block]]
- [[Block of Infused Lava Crystal]] · [[Compressed Infused Lava Crystal Block]]
- [[Overworld]] · [[Mining Dimension]] · [[Mineable blocks]]

Back to [[Mineable blocks]] · [[Home]].
