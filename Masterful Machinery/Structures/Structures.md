---
type: index
title: Structures
summary: "Index of documented Masterful Machinery structures."
keywords:
  - structures
  - masterful machinery
  - index
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
---

# Structures

> [!abstract] In one line
> Index of documented Masterful Machinery structures.

The Masterful Machinery multiblocks documented in this vault.

| Structure | Tiers | Purpose | Note |
|---|---|---|---|
| [[Mechanical Empowerer]] | 1, 2 | Bulk conversion; the pack's Lava Crystal mass-production machine | Tier 1 is the efficient one for crystals |
| [[Fire Attuned]] | 1, 2 | Terrasteel + FE → Life Essence fluid (the LP route); also lava, Infused Lava Crystals, Ether Gas and late-game fluids | Tier 2 is 26.7× the LP per tick at the same LP per Terrasteel; both are 2×2×2 |

## How structures are written in the pack

The pack defines each machine in `kubejs/server_scripts/mods_recipes/masterfull_machinery/`. A structure has:

- a **controller** id (the block you place),
- a **layout** of layers, each layer a grid of keyed blocks and ports,
- a name, and the tier it belongs to.

The `Mechanical Empowerer` example is at `.../mechanical_empowerer/mechanical_empowerer_layout.js`; its recipes are in the sibling `..._recipes_tier1.js` and `..._recipes_tier2.js` files. `Fire Attuned` is `.../fire_attuned/fire_attuned_layout.js` with `fire_attuned_recipes_1.js` and `fire_attuned_recipes_2.js`.

> [!note] My inference
> The `C` character in an MM layer marks the controller's position. It is not listed in the structure's key table, which fits that reading.

Back to [[Masterful Machinery]] · [[Home]].
