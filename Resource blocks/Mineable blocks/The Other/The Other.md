---
type: world
title: The Other
summary: "Allthemodium's The Other dimension world page."
keywords:
  - the other
  - allthemodium
  - world
  - mineable
mod: Allthemodium
dimension: allthemodium:the_other
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - world/the-other
---

# The Other

> [!abstract] In one line
> Allthemodium's The Other dimension world page.

Allthemodium's hostile dimension, `allthemodium:the_other` — the destination of a Teleport Pad placed in the Nether. Blocks that only generate here go in this folder.

## Entries

Nothing catalogued yet. Two ores generate here through Allthemodium's biome modifiers: **Allthemodium Ore** (`allthemodium:allthemodium_ore`) and **Other Vibranium Ore** (`allthemodium:other_vibranium_ore`), both attached to the `#allthemodium:mining_features/other_features` biome tag.

## How to get there

> [!info] Sourced
> Craft a **Teleport Pad** (`allthemodium:teleport_pad`), place it in the **Nether**, then **shift right-click** it with both hands empty. The mod's guide (`otherdim.json`) says: *"To teleport to the dimension use the Teleport Pad in the Nether."* The pad's interaction code reads the dimension the pad is placed in and sends the player to a fixed target per dimension (table below).
>
> In this pack the Teleport Pad is **not** made with the mod's own recipe — `kubejs/server_scripts/recipe_change/remove_recipes.js` removes `allthemodium:teleport_pad` by output, and `kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js` adds this KubeJS 3×3 recipe (`create3x3`, pattern `012 / 345 / 678`):
>
> | | Column 1 | Column 2 | Column 3 |
> |---|---|---|---|
> | Row 1 | Netherite Pressure Plate | Allthemodium Nugget | Netherite Pressure Plate |
> | Row 2 | Allthemodium Nugget | Eye of Abyss | Allthemodium Nugget |
> | Row 3 | Netherite Pressure Plate | Allthemodium Nugget | Netherite Pressure Plate |
>
> - **Netherite Pressure Plate** — `cyclic:netherite_pressure_plate`, Cyclic's own recipe: 2× `forge:nuggets/netherite` side by side (`data/cyclic/recipes/netherite_pressure_plate.json`).
> - **Allthemodium Nugget** — `allthemodium:allthemodium_nugget`, 9 per Allthemodium Ingot (`data/allthemodium/recipes/allthemodium_nugget_from_ingot.json`). Allthemodium Ore drops Raw Allthemodium (silk touch drops the ore), which smelts or blasts to an ingot; the ore generates in the Overworld's `minecraft:deep_dark` biome and in Allthemodium's `allthemodium:mining` dimension and The Other. The **AllTheModium** chapter's first quest (task: one Allthemodium Ingot) rewards 4 Allthemodium Nuggets — the exact number the pad needs.
> - **Eye of Abyss** — `cataclysm:abyss_eye`, L_Ender's Cataclysm's own recipe: 4 Crying Obsidian (corners), 4 Obsidian (edges) and 1 Ender Eye (centre) (`data/cataclysm/recipes/abyss_eye.json`). The pack's KubeJS does not remove or rewrite it.
>
> Source: `mods/allthemodium-1.20.1-47.1.25-2.5.8.jar` — `assets/allthemodium/patchouli_books/allthemodium_book/en_us/entries/dimensions/{otherdim,teleport_pad}.json`, `com/thevortex/allthemodium/blocks/TeleportPad.class` (decompiled bytecode), `data/allthemodium/{recipes/teleport_pad.json,loot_tables/blocks/allthemodium_ore.json,recipes/allthemodium_nugget_from_ingot.json}`, `data/allthemodium/forge/biome_modifier/allthemodium/{allthemodium,dim_ores/ore_allthemodium,the_other/{allthemodium,vibranium}}.json`; the pack files named above; `mods/L_Enders_Cataclysm-3.31.jar` `data/cataclysm/recipes/abyss_eye.json`; `mods/Cyclic-1.20.1-1.13.7.jar` `data/cyclic/recipes/netherite_pressure_plate.json`.

### Where each pad sends you

`TeleportPad.transferPlayer` switches on the pad's current dimension id. The quest book's text matches the Nether row (*"Place in the Nether to go to the 'other' dimension"*).

| Pad placed in | Destination | Dimension id |
|---|---|---|
| Overworld | Allthemodium's Mining Dimension | `allthemodium:mining` |
| Nether | **The Other** | `allthemodium:the_other` |
| The End | The Beyond (the quest text calls it the "void dimension") | `allthemodium:the_beyond` |
| The Other | Nether | `minecraft:the_nether` |
| The Beyond | The End | `minecraft:the_end` |

> [!info] Sourced, with one inference
> The table is read from `TeleportPad.class` bytecode (`com.thevortex.allthemodium.blocks.TeleportPad`, decompiled with `javap`) in `allthemodium-1.20.1-47.1.25-2.5.8.jar`. **My inference:** the two branches in that bytecode that depend on `TweakProxy.packMode()` never fire in this pack — `TweakProxy.packMode()` returns the `allthetweaks` config value if that mod is loaded and `0` otherwise, and `mods/` has no `allthetweaks` jar.
>
> On arrival the pad scans down from Y 256 in the same x/z column for an existing Teleport Pad and lands on it; if it finds none, it lands at the same coordinates. In that case the arrival block is replaced with a Teleport Pad only when it is non-air and can be destroyed by the player (`canEntityDestroy`); air is left alone. A 20-tick cooldown stops an immediate re-teleport.

### What The Other is like

- The dimension type sets `ultrawarm: true`, `has_skylight: true`, `fixed_time: 18000`, `bed_works: true`, `respawn_anchor_works: true`, `piglin_safe: true`, `coordinate_scale: 1`, `min_y: -64`, `height: 384`. Its biomes are `allthemodium:the_other`, `allthemodium:soul_sand_valley`, `allthemodium:crimson_forest`, `allthemodium:warped_forest`, `allthemodium:basalt_deltas`, `allthemodium:desert` and `allthemodium:desert_hills`.
- The mod's guide describes it as *"a very hostile dimension"* with underground cities, dungeons and ancient pyramids.

Back to [[Mineable blocks]] · [[Home]].
