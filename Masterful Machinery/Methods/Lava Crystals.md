---
type: method
title: Lava Crystals
summary: "Bulk Lava Crystal recipe: Mechanical Empowerer plus redstone and Fire Essence, 64 or 256 per operation."
keywords:
  - lava crystal
  - mechanical empowerer
  - method
  - fire essence
  - bulk recipe
machine: Mechanical Empowerer
mod: Masterful Machinery
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
  - resource/lava-crystal
---

# Lava Crystals

> [!abstract] In one line
> Bulk Lava Crystal recipe: Mechanical Empowerer plus redstone and Fire Essence, 64 or 256 per operation.

The pack's bulk recipe for **Lava Crystals**: feed a [[Mechanical Empowerer]] redstone materials and Mystical Agriculture **Fire Essence**, and it returns 64 or 256 crystals per operation. It is the only mass-production recipe for the item in the pack's files.

## On this page

- [[#The recipe]]
- [[#Per-crystal economics]]
- [[#Setting it up]]
- [[#Keeping it fed]]
- [[#Compared with mining]]
- [[#Related]]

## The recipe

| Tier | Inputs | Energy | Time | Output |
|---|---|---|---|---|
| 1 | 64 Flux-Infused Gem + 64 Redstone + 64 Redstone Alloy Ingot + 64 Extended Crafting Redstone Ingot + 256 Fire Essence | 400,000 FE | 1 tick | **64 Lava Crystal** |
| 2 | 256 of each redstone item + 1,024 Fire Essence | 40,000,000 FE | 1 tick | **256 Lava Crystal** |

Exact item ids:

- `redstone_arsenal:flux_gem` — Flux-Infused Gem
- `minecraft:redstone`
- `enderio:redstone_alloy_ingot` — Redstone Alloy Ingot
- `extendedcrafting:redstone_ingot` — Extended Crafting Redstone Ingot
- `mysticalagriculture:fire_essence`

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/mechanical_empowerer/mechanical_empowerer_recipes_tier1.js` and `..._tier2.js` in the [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip). Tier 1 is `mm:mechanical_empowerer_structure1`, 1 tick, `EMPOWERED_ENERGY = 400000`, output 64. Tier 2 is `structure2`, 1 tick, `EMPOWERED_ENERGY = 40000000`, output 256.

## Per-crystal economics

| | Tier 1 | Tier 2 |
|---|---|---|
| Items per crystal | 1 of each redstone item + 4 Fire Essence | Same |
| FE per crystal | **6,250** | **156,250** |
| Batch | 64 | 256 |
| Speed | 1 batch/tick | 1 batch/tick |

> [!warning] Build Tier 1 for efficiency
> Tier 2 uses four times the materials for four times the output — the item ratio is identical — but **25× the energy per crystal**. Unless you are limited by machine throughput rather than power, Tier 1 is the one to run.

## Setting it up

1. **Craft the controller** using the pack's recipe on [[Mechanical Empowerer#Controller recipe|the structure page]].
2. **Build the Tier 1 structure.** It needs 28 Dark Steel Blocks, 2 End Steel Blocks, 3 Fake Mob Mashers, 4 Technical Fans and 6 Factory Blue Framed Circuits, plus the item ports, energy port and controller.
3. **Power it.** Each operation draws 400,000 FE in a single tick, so the energy buffer must be able to deliver that.
4. **Feed the input port** with 64 of each redstone item and 256 Fire Essence. The output port receives 64 crystals per operation.
5. **For Tier 2**, swap the Fake Mob Mashers for Infinity 4 Blocks, add a Gigantic Fluid Port Input, and feed four times the materials for 256 crystals.

## Keeping it fed

- **Fire Essence** is renewable. The pack crafts Fire Seeds from **Fire Agglomeratio + Inferium Essence + a tier-1 crafting seed** (`kubejs/server_scripts/mods_recipes/mysticalagriculture/add_seeds_crafts.js`), and the fire crop produces the essence.
- **Redstone** is the other bulk input. Any redstone farm will do, but note the batch needs **64 plain Redstone plus 64 Redstone Alloy Ingots, 64 EC Redstone Ingots and 64 Flux-Infused Gems** — four different redstone-family items, not 256 plain redstone.
- **Flux-Infused Gems** are the expensive part: one per crystal at Tier 1, so 64 per batch. Automate Redstone Arsenal's flux gem production before scaling this up.
- The machine accepts ports anywhere on the shell (`portsAnywhere(true)`), so hoppers, an AE2 interface or an Input Gateway can feed it directly.

> [!note] My inference
> The feeding advice is mine; the recipes and structure are the pack's.

## Compared with mining

- One Tier 1 batch (64 crystals) equals roughly **19 base-variant ores** at Fortune III (≈3.3 crystals each). The Empowerer instead consumes 256 redstone items and 256 Fire Essence.
- Mining is cheaper to start and needs no power; the Empowerer is better once redstone and Fire Essence are automated and you want crystals without leaving the base.
- The detailed per-ore strategy is on [[Lava Crystal Ore#Efficient farming]].

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `kubejs/server_scripts/mods_recipes/masterfull_machinery/mechanical_empowerer/mechanical_empowerer_recipes_tier1.js` line 407 `createRecipe21(...)` builds the Lava Crystal recipe with `.ticks(1)` (line 157), 64 of each redstone item, 256 Fire Essence, `armorplus:lava_crystal` ×64 and `EMPOWERED_ENERGY = 400000` (line 8); `..._tier2.js` line 398 `createRecipe22(...)` with `.ticks(1)` (line 159), 256 of each item, 1,024 Fire Essence and ×256 out, `EMPOWERED_ENERGY = 40000000` (line 7).

## Related

- [[Mechanical Empowerer]] — structure, ports and layout
- [[Methods]] · [[Masterful Machinery]]
- [[Lava Crystal Ore]] — the mining route
- [[Home]]
