---
type: block
subtype: storage
title: Compressed Lava Crystal Block
summary: "81 Lava Crystals block, storage only, with properties."
keywords:
  - compressed lava crystal
  - block
  - armorplus
  - storage
mod: ArmorPlus
mod_version: 1.20.1-20.2.3
block_id: armorplus:compressed_lava_crystal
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

# Compressed Lava Crystal Block

> [!abstract] In one line
> 81 Lava Crystals block, storage only, with properties.

81 crystals in one block. In Project Infinity 0.1 it is storage and nothing else.

| Fact | Value |
|---|---|
| Block ID | `armorplus:compressed_lava_crystal` |
| Made from | 9 × [[Block of Lava Crystal]] (3×3 shaped) |
| Decrafts to | 9 × Block of Lava Crystal |
| Hardness | 5 |
| Blast resistance | 1000 |
| Light emitted | 8 |
| Pickaxe needed | Diamond |
| Drops | Itself |

> [!info] Sourced
> Registration: `ModBlocks.java`. Properties: `APLavaBlock.java` — hardness 5, blast resistance 1000, light 8, red map colour, correct tool required. Tier and self-drop: `ModBlockTagProvider.java`, `ModBlockLootTableProvider.java`. ArmorPlus branch `1.20.1`. **Game files (local 0.0.53.3 instance, checked 2026-12-23):** `mods/armorplus-1.20.1-20.2.3.jar` carries the same `compressed_lava_crystal.json` and `block_lava_crystal_to_item.json` recipes, and no `kubejs` script references `armorplus:compressed_lava_crystal`.

## How to make it

- **Craft:** 9 Block of Lava Crystal in a 3×3 grid → 1 Compressed Lava Crystal Block (`armorplus:crafting/shaped/storage/compressed_lava_crystal`).
- **Decraft:** 1 Compressed Lava Crystal Block → 9 Block of Lava Crystal (`armorplus:crafting/shapeless/storage/block_lava_crystal_to_item`).

Source: [ForgeBase — Compressed Lava Crystal Block](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/compressed_lava_crystal).

## What it is for

> [!warning] Storage only in this pack
> The 0.0.53.2 recipe dump lists exactly one use: decrafting back into 9 blocks. No machine or late-game recipe asks for the plain compressed block. Build it to store crystals compactly or as a light source, not as a progression material.

The infused version is different — [[Compressed Infused Lava Crystal Block]] is an ingredient in Avaritia's Neutronium Collector.

## Related

- [[Block of Lava Crystal]] — the block this is made from
- [[Lava Crystal Ore]] — the root of the chain
- [[Compressed Infused Lava Crystal Block]]

Back to [[Overworld]] · [[Mineable blocks]] · [[Home]].
