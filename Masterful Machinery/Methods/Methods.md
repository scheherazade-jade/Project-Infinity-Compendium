---
type: index
title: Methods
summary: "Index of documented Masterful Machinery methods with machine, tier and output."
keywords:
  - methods
  - masterful machinery
  - index
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
---

# Methods

> [!abstract] In one line
> Index of documented Masterful Machinery methods with machine, tier and output.

Documented Masterful Machinery production methods in Project Infinity 0.1. Each page is a recipe plus the machine and infrastructure it needs.

| Method | Machine | Tier | Output per operation | Why use it |
|---|---|---|---|---|
| [[Lava Crystals]] | [[Mechanical Empowerer]] | 1 or 2 | 64 (T1) / 256 (T2) | The pack's only bulk Lava Crystal recipe; renewable once Fire Essence is farmed |
| [[Blood from Terrasteel]] | [[Fire Attuned]] | 1 or 2 | 30,000 mB (T1) / 200,000 mB (T2) Life Essence | 5,000 LP per Terrasteel Ingot and 5 FE per LP at both tiers; Tier 2 is 26.7× the LP per tick |

## Adding a method

1. Find the process in `kubejs/server_scripts/mods_recipes/masterfull_machinery/<machine>/`.
2. Record inputs, output, FE, ticks and the structure id.
3. Note the per-item economics, not just the batch size — a bigger batch can be worse per unit.
4. Link the structure page and this index.

Back to [[Masterful Machinery]] · [[Home]].
