---
type: block
subtype: storage
title: Block of Infused Lava Crystal
summary: "9 Infused Lava Crystals storage block: id, recipe and properties."
keywords:
  - infused lava crystal
  - block
  - armorplus
  - storage
mod: ArmorPlus
mod_version: 1.20.1-20.2.3
block_id: armorplus:block_infused_lava_crystal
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

# Block of Infused Lava Crystal

> [!abstract] In one line
> 9 Infused Lava Crystals storage block: id, recipe and properties.

Nine **Infused Lava Crystals** in one block. The infused crystal is the one that goes into weapons and armour, so this is the storage step for progression material, not just decoration.

| Fact | Value |
|---|---|
| Block ID | `armorplus:block_infused_lava_crystal` |
| Made from | 9 × Infused Lava Crystal (3×3 shaped) |
| Decrafts to | 9 × Infused Lava Crystal |
| Hardness | 5 |
| Blast resistance | 1000 |
| Light emitted | 8 |
| Pickaxe needed | Diamond |
| Drops | Itself |

> [!info] Sourced
> Registration: `ModBlocks.java`. Properties: `APLavaBlock.java` (hardness 5, blast 1000, light 8, red map colour, correct tool required). Tier and self-drop: `ModBlockTagProvider.java`, `ModBlockLootTableProvider.java`. ArmorPlus branch `1.20.1`. **Game files (local 0.0.53.3 instance, checked 2026-12-23):** `mods/armorplus-1.20.1-20.2.3.jar` carries the same `block_infused_lava_crystal.json`, `infused_lava_crystal_to_item.json`, `compressed_infused_lava_crystal.json` and `smithing/infused_lava_crystal.json` recipes.

## On this page

- [[#How to make Infused Lava Crystal]]
- [[#How to make the block]]
- [[#What it is for]]
- [[#Related]]

## How to make Infused Lava Crystal

1. Mine [[Lava Crystal Ore]] or craft Lava Crystal (9 shards, or the Powah energizing recipe).
2. **Throw the Lava Crystal item into lava.** It becomes Infused Lava Crystal, keeping the whole stack size.
3. Optional: craft the crystals into this block, then into [[Compressed Infused Lava Crystal Block]].

> [!info] Sourced — how the lava step actually works
> `LavaCrystalItem.java` checks the dropped item entity every tick: if it is inside lava and is not already infused, it spawns an Infused Lava Crystal stack of the same size and removes the original. Both the plain and infused crystals are `fireResistant`, so they do not burn away while you do it.
>
> That mechanic is **not** a crafting or smelting recipe, which is why the pack's recipe dump only shows block ↔ crystal recipes for the infused form. It will not appear as a normal recipe in JEI.

## How to make the block

- **Craft:** 9 Infused Lava Crystal in a 3×3 grid → 1 Block of Infused Lava Crystal (`armorplus:crafting/shaped/storage/block_infused_lava_crystal`).
- **Decraft:** 1 block → 9 Infused Lava Crystal (`armorplus:crafting/shapeless/storage/infused_lava_crystal_to_item`).
- **Compress:** 9 blocks → 1 [[Compressed Infused Lava Crystal Block]] (`armorplus:crafting/shaped/storage/compressed_infused_lava_crystal`).

Source: [ForgeBase — Block of Infused Lava Crystal](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/block_infused_lava_crystal).

## What it is for

The **block itself** is storage, light (level 8) and the compressed block's ingredient. The **crystals** are the progression item: ForgeBase counts 46 recipes in this pack that use Infused Lava Crystal, including:

- **Crystaltine Ingot** (Extended Crafting, pack-added recipe) — alongside Infused Frost Crystal and Infused Frost-Lava Crystal.
- **Smithing upgrades** — Slayer, Super Star, Ender Dragon and Guardian gear each take one Infused Lava Crystal in the smithing table.
- **Infused Frost-Lava Crystal** — smithing Infused Frost Crystal with 2 Infused Lava Crystal.
- Three quests in **"ProjectE Philo Stone"** ask for Infused Lava Crystal (one for 2, plus follow-ups for 1).

Source: [ForgeBase — Infused Lava Crystal](https://forgebase.johnhalls.com/projectinfinity/items/armorplus/infused_lava_crystal).

## Related

- [[Lava Crystal Ore]]
- [[Compressed Infused Lava Crystal Block]]
- [[Block of Lava Crystal]] — the uninfused storage block

Back to [[Overworld]] · [[Mineable blocks]] · [[Home]].
