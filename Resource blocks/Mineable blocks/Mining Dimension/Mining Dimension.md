---
type: world
title: Mining Dimension
summary: "Just Another Mining Dimension's three mining dimensions."
keywords:
  - mining dimension
  - jamd
  - world
  - mining
mod: Just Another Mining Dimension
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - world/mining-dimension
---

# Mining Dimension

> [!abstract] In one line
> Just Another Mining Dimension's three mining dimensions.

The three mining dimensions added by **Just Another Mining Dimension** (JAMD).

## Entries

Nothing unique is catalogued here yet. Blocks that also generate in the Overworld keep their note in [[Overworld]] instead of being duplicated:

- [[Lava Crystal Ore]] — all three variants are in the pack's `config/jamd/mining.json` ore list.

## How to get there

> [!info] Sourced
> JAMD adds three portal items — **Mining Portal**, **Nether Mining Portal** and **End Mining Portal** — each leading to a matching dimension (Mining, Nether Mining, End Mining). The pack's quest book gives a quest for each one in **"The Beginning"**, right after the "Welcome" quest chain.
>
> Source: [ForgeBase — Just Another Mining Dimension](https://forgebase.johnhalls.com/projectinfinity/mods/just-another-mining-dimension).

## Ore generation

> [!info] Sourced
> The pack's `config/jamd/mining.json` carries an Overworld-style ore list that includes all three Lava Crystal Ore variants at 15 / 25 / 20 placement attempts per chunk. The Nether and End mining configs do **not** list lava crystal ore.

### Is there a depth for Lava Crystal Ore?

There is **no narrow depth band** here. The Mining Dimension is a standard-height world — `min_y = -64`, `height = 384`, so Y −64 to 319 — and JAMD feeds the pack's height settings straight into vanilla placement modifiers. That makes the anchors resolve like this:

| Variant | Height range in `config/jamd/mining.json` | Resolves to | Where it actually appears |
|---|---|---|---|
| Base ("compressed") | `above_bottom -60` → `below_top -30` | Y −124 → 350 | Whole column |
| Stone | `above_bottom 0` → `below_top 200` | Y −64 → 120 | **Y −64 to 120** |
| Obsidian | `above_bottom -30` → `below_top 0` | Y −94 → 320 | Whole column |

Practical reading:

- If you want **any** Lava Crystal Ore, mine anywhere. Two of the three variants cover the full column.
- If you specifically want the **stone variant** — the one that smelts into a Lava Crystal — mine between **bedrock and Y 120**. Above Y 120 it never appears.
- For **crystal yield**, the **base variant** is the best target: it drops 1–2 crystals directly and about 3.3 per block with Fortune III. See [[Lava Crystal Ore#Efficient farming]].
- The mod's in-game guide claims Y 0–4 / 6–10 / 12–20 for the three variants. Those numbers do not match the files that generate the ore, in the Mining Dimension or the Overworld. See [[Lava Crystal Ore]].

> [!note] Sourced, but not tested in a world
> JAMD's own `dimension_type/mining.json` sets `min_y: -64` and `height: 384`; its `MinecraftOreCompact`/`OresCodec` pass the config's modifiers to vanilla's `PlacementModifier` codec, so `above_bottom`/`below_top` resolve exactly as they do in the Overworld. The pack values are from `config/jamd/mining.json`, quoted in the [ForgeBase JAMD guide](https://forgebase.johnhalls.com/projectinfinity/mods/just-another-mining-dimension). The Y numbers above are calculated from those files, not observed in game. **Game files (0.0.53.3 instance, checked 2026-12-23):** `config/jamd/mining.json` lists all three `armorplus:ore_lava_crystal*` entries and `nether.json` / `end.json` list none; `mods/jamd-forge-3.4.2+mc1.20.1.jar` `data/jamd/dimension_type/mining.json` has `height: 384` (with `min_y: -64`).

Back to [[Mineable blocks]] · [[Home]].
