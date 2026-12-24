---
type: block
subtype: storage
title: Block of Lava Crystal
summary: "9 Lava Crystals storage block: id, recipe, hardness, light and pickaxe."
keywords:
  - lava crystal
  - block
  - armorplus
  - storage
mod: ArmorPlus
mod_version: 1.20.1-20.2.3
block_id: armorplus:block_lava_crystal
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

# Block of Lava Crystal

> [!abstract] In one line
> 9 Lava Crystals storage block: id, recipe, hardness, light and pickaxe.

The 9-crystal storage block of [[Lava Crystal Ore|Lava Crystal]], and the first step towards the compressed form.

| Fact | Value |
|---|---|
| Block ID | `armorplus:block_lava_crystal` |
| Made from | 9 × Lava Crystal (3×3 shaped) |
| Decrafts to | 9 × Lava Crystal |
| Hardness | 5 |
| Blast resistance | 1000 |
| Light emitted | 8 |
| Pickaxe needed | Diamond |
| Drops | Itself (any pickaxe of diamond tier or better) |

> [!info] Sourced
> Registration: `ModBlocks.java`. Properties: `APLavaBlock.java` — a copy of stone's properties with a red map colour, `strength(5.0f, 1000.0f)`, light level 8, and `requiresCorrectToolForDrops()`. Tool tier and self-drop: `ModBlockTagProvider.java` (`needs_diamond_tool`) and `ModBlockLootTableProvider.java` (`dropSelf`). All on ArmorPlus branch `1.20.1`. **Game files (local 0.0.53.3 instance, checked 2026-12-23):** `mods/armorplus-1.20.1-20.2.3.jar` carries the same shaped/shapeless recipes (`crafting/shaped/storage/block_lava_crystal.json`, `crafting/shapeless/storage/lava_crystal_to_item.json`, `compressed_lava_crystal.json`), and no `kubejs` script references `armorplus:block_lava_crystal` or `armorplus:compressed_lava_crystal`.

## How to make it

- **Craft:** 9 Lava Crystal in a 3×3 grid → 1 Block of Lava Crystal (`armorplus:crafting/shaped/storage/block_lava_crystal`).
- **Decraft:** 1 Block of Lava Crystal → 9 Lava Crystal (`armorplus:crafting/shapeless/storage/lava_crystal_to_item`).
- **Compress:** 9 Block of Lava Crystal in a 3×3 grid → 1 [[Compressed Lava Crystal Block]] (`armorplus:crafting/shaped/storage/compressed_lava_crystal`).

Source: [ForgeBase — Block of Lava Crystal](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/block_lava_crystal).

## What it is for

- **Compact storage** — 9 crystals per block, 81 per compressed block.
- **Light and decoration** — it glows at light level 8 and has a red map colour, so it works as a dim lamp or a builder's block.
- **Intermediate for the compressed block.** The pack's 0.0.53.2 recipe dump gives the block only two recipe roles: compressing and decrafting.

> [!note] Not a late-game ingredient
> The **plain** Compressed Lava Crystal Block has no use in this pack beyond decrafting. Do not confuse it with [[Compressed Infused Lava Crystal Block]], which *is* used in the Neutronium Collector. Source: [ForgeBase — Compressed Lava Crystal Block](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/compressed_lava_crystal).

## Related

- [[Lava Crystal Ore]] — where the crystals come from
- [[Compressed Lava Crystal Block]]
- [[Block of Infused Lava Crystal]] · [[Compressed Infused Lava Crystal Block]]

Back to [[Overworld]] · [[Mineable blocks]] · [[Home]].
