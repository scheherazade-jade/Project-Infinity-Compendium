---
type: block
subtype: storage
title: Compressed Infused Lava Crystal Block
summary: "81 Infused Lava Crystals block: late-game ingredient, id and recipes."
keywords:
  - compressed infused lava crystal
  - block
  - armorplus
  - ingredient
mod: ArmorPlus
mod_version: 1.20.1-20.2.3
block_id: armorplus:compressed_infused_lava_crystal
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
tool: Diamond pickaxe
verified: 2026-12-23
tags:
  - resource-block
  - mineable-block
  - world/overworld
  - mod/armorplus
---

# Compressed Infused Lava Crystal Block

> [!abstract] In one line
> 81 Infused Lava Crystals block: late-game ingredient, id and recipes.

81 Infused Lava Crystals in one block — and, unlike the plain compressed block, an actual late-game ingredient.

| Fact | Value |
|---|---|
| Block ID | `armorplus:compressed_infused_lava_crystal` |
| Made from | 9 × [[Block of Infused Lava Crystal]] (3×3 shaped) |
| Decrafts to | 9 × Block of Infused Lava Crystal |
| Hardness | 5 |
| Blast resistance | 1000 |
| Light emitted | 8 |
| Pickaxe needed | Diamond |
| Drops | Itself |

> [!info] Sourced
> Registration: `ModBlocks.java`. Properties: `APLavaBlock.java` — hardness 5, blast resistance 1000, light 8, red map colour, correct tool required. Tier and self-drop: `ModBlockTagProvider.java`, `ModBlockLootTableProvider.java`. ArmorPlus branch `1.20.1`. **Game files (local 0.0.53.3 instance, checked 2026-12-23):** `mods/armorplus-1.20.1-20.2.3.jar` carries the same `compressed_infused_lava_crystal.json` and `block_infused_lava_crystal_to_item.json` recipes; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/neutron_collector.js` is the only `kubejs` script that references `armorplus:compressed_infused_lava_crystal`.

## How to make it

- **Craft:** 9 Block of Infused Lava Crystal in a 3×3 grid → 1 Compressed Infused Lava Crystal Block (`armorplus:crafting/shaped/storage/compressed_infused_lava_crystal`).
- **Decraft:** 1 → 9 blocks (`armorplus:crafting/shapeless/storage/block_infused_lava_crystal_to_item`).

The full chain: Lava Crystal → thrown in lava → Infused Lava Crystal → 9 per [[Block of Infused Lava Crystal]] → 9 blocks per compressed block.

Source: [ForgeBase — Compressed Infused Lava Crystal Block](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/compressed_infused_lava_crystal).

## What it is for

> [!info] Sourced
> **Neutronium Collector** (Avaritia, recipe changed by the pack): the compressed infused block is one of the ingredients in its Extended Crafting grid. ForgeBase's dump lists exactly two uses — that recipe and decrafting.

That makes this block the opposite of [[Compressed Lava Crystal Block]]: the plain one is storage only, this one is a gate on Avaritia progression. If you are working towards the Neutronium Collector, bank 81 infused crystals to a block rather than leaving them loose.

## Related

- [[Block of Infused Lava Crystal]]
- [[Compressed Lava Crystal Block]] — the plain version, storage only
- [[Lava Crystal Ore]] — the root of the chain

Back to [[Overworld]] · [[Mineable blocks]] · [[Home]].
