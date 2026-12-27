---
type: block
subtype: machine
title: Porcelain Crucible
summary: "Ex Deorum lava crucible: the nine pack heat sources, heat values and melting times."
keywords:
  - porcelain crucible
  - ex deorum
  - lava
  - crucible
  - heat source
  - melting
mod: Ex Deorum
mod_version: "1.53"
block_id: exdeorum:porcelain_crucible
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/ex-deorum
  - crucible
---

# Porcelain Crucible

> [!abstract] In one line
> Ex Deorum lava crucible: the nine pack heat sources, heat values and melting times.

The **Porcelain Crucible** (`exdeorum:porcelain_crucible`) is Ex Deorum's **lava crucible**: place it directly on top of a heat source, put cobblestone, stone, gravel or netherrack into it, and it melts them into lava. Ex Deorum's own heat list is not what this pack uses — Project Infinity 0.1 removes the mod's default heat sources and registers **nine** of its own.

## On this page

- [[#At a glance]]
- [[#Heat sources in this pack]]
- [[#Rules and pitfalls]]
- [[#Making it]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block id | `exdeorum:porcelain_crucible` |
| Mod / version | Ex Deorum 1.53 |
| Crucible kind | **Lava crucible** (`LavaCrucibleBlockEntity`) — melts solids into lava |
| Heat needed | **Yes** — the block **directly below** must be one of the nine heat sources; no heat means nothing melts |
| Heat check | Block state at `pos.below()`, applied every **10 ticks (0.5 s)** |
| Heat effect | Speed only — a higher heat value melts faster; every heat value above 0 runs the same recipes |
| Inputs | `#forge:cobblestone`, `#forge:stone`, `#forge:gravel` → **250 mB lava** each; `#forge:netherrack` → **500 mB lava** each |
| Solid buffer | **1,000** units — 4 stone-group items or 2 netherrack |
| Lava tank | **4,000 mB** |

## Heat sources in this pack

`overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js` calls `exdeorum.removeDefaultHeatSources()` and then registers exactly these nine blocks:

| Heat source | Block id | Heat value | Time per 250 mB item | Time per netherrack (500 mB) |
|---|---|---:|---:|---:|
| Torch (standing) | `minecraft:torch` | 1 | 125 s | 250 s |
| Fire | `minecraft:fire` | 3 | 42 s | 83.5 s |
| Campfire | `minecraft:campfire` | 3 | 42 s | 83.5 s |
| Lava | `minecraft:lava` | 8 | 16 s | 31.5 s |
| Soul Fire | `minecraft:soul_fire` | 15 | 8.5 s | 17 s |
| Magma Block | `minecraft:magma_block` | 25 | 5 s | 10 s |
| Blazing Crystal Block (Powah) | `powah:blazing_crystal_block` | 70 | 2 s | 4 s |
| Block of Uranium (Mekanism) | `mekanism:block_uranium` | 100 | 1.5 s | 2.5 s |
| Soul Lava (AllTheModium) | `allthemodium:soul_lava` | 150 | 1 s | 2 s |

> [!info] Sourced
> Heat ids and values: pack 0.0.53.3 `overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js`. The hot block is read from `getBlockPos().below()` in [`LavaCrucibleBlockEntity.java` L38-L42](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/LavaCrucibleBlockEntity.java#L38-L42); a state with no heat recipe returns `0` ([`CrucibleHeatRecipeCache.java` L38-L56](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/recipe/cache/CrucibleHeatRecipeCache.java#L38-L56)). `PORCELAIN_CRUCIBLE` is registered through `addDefaultLavaCrucible` in [`DefaultMaterials.java` L151](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/material/DefaultMaterials.java#L151).

> [!info] Sourced — how the times are derived
> **My inference** (arithmetic on constants, not a measured rate): inserting an item adds its recipe's output amount to `solids` (`result.getAmount()`); every 10 ticks the crucible removes `min(solids, heat value)` from `solids` and adds the same amount to the lava tank. The times above are `ceil(amount ÷ heat value) × 0.5 s` — the exact number of 10-tick intervals. Sources: [`AbstractCrucibleBlockEntity.java` L73-L74](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/AbstractCrucibleBlockEntity.java#L73-L74), [L207](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/AbstractCrucibleBlockEntity.java#L207), [L359-L384](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/AbstractCrucibleBlockEntity.java#L359-L384); generated `lava_crucible/{cobblestone,stone,gravel,netherrack}.json`.

## Rules and pitfalls

- **Directly below only.** The heat block must occupy the block space immediately under the crucible (`pos.below()`). An air gap or any non-listed block gives heat 0, and the crucible pauses with its solids still inside.
- **The defaults are gone.** `removeDefaultHeatSources()` removes every `exdeorum`-namespace heat recipe before the nine are added, so Ex Deorum's default lantern, soul lantern, soul torch, soul campfire and wall-torch entries do not work here. In particular, a **wall torch** (`minecraft:wall_torch`) is a separate block id from a standing torch (`minecraft:torch`), and only standing torches are on the list.
- **Campfire works lit or unlit.** The pack uses `setCrucibleHeatValue(Block, int)`, which builds a single-block predicate matching every state of `minecraft:campfire`; there is no `lit=true` filter. The mod's default JSON defined only lit campfires — the pack's replacement does not.
- **No minimum heat tier.** The code uses the heat value directly as the melting rate after checking it is above zero; no recipe demands a particular heat level. A torch melts everything, just slowly.

> [!info] Sourced
> The block-only predicate and removal of defaults are in [`ExDeorumKubeJsBindings.java` L52-L89](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/compat/kubejs/ExDeorumKubeJsBindings.java#L52-L89) (`setCrucibleHeatValueForBlock` → `BlockPredicate.singleBlock`; `removeDefaultHeatSources` removes `crucible_heat_source` recipes in the `exdeorum` namespace) and [`BlockPredicate.java` L157-L180](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/recipe/BlockPredicate.java#L157-L180) (`SingleBlockPredicate.possibleStates` returns every state of the block). The tick loop and "skip if no heat" check are in [`AbstractCrucibleBlockEntity.java` L359-L371](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/AbstractCrucibleBlockEntity.java#L359-L371).

> [!warning] Source conflict — the Oak Crucible quest text
> The pack's "Crucible" quest for the **Oak Crucible** says *"The Crucible turns Leaves, Saplings etc. into Water. Check JEI for valid heat sources."* In Ex Deorum 1.53, wooden crucibles are **water crucibles** whose `getMeltingRate()` always returns **4** — they never read the block below. Only lava crucibles (the Porcelain Crucible included) call `RecipeUtil.getHeatValue(...)`. So an oak/wooden crucible needs no heat source despite that line, and the pack's "Heat" quest hangs off the Porcelain Crucible quest instead.
> Sources: quest text from pack 0.0.53.3 `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.welcome.quest19.description1`) and `config/ftbquests/quests/chapters/welcome.snbt` (quest 15 "Crucible" → quest 16 "Heat"); code from [`WaterCrucibleBlockEntity.java` L47-L50](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/WaterCrucibleBlockEntity.java#L47-L50) and [`LavaCrucibleBlockEntity.java` L38-L42](https://github.com/thedarkcolour/ExDeorum/blob/22247c9cab7b6b4b35a8a10111041f4484252981/src/main/java/thedarkcolour/exdeorum/blockentity/LavaCrucibleBlockEntity.java#L38-L42).

## Making it

- **Porcelain Clay Ball:** shapeless **1 Clay Ball + 1 Bone Meal** (`exdeorum:porcelain_clay_ball`).
- **Unfired Porcelain Crucible:** shaped from **7 Porcelain Clay Balls** — `P P` / `P P` / `PPP`.
- **Porcelain Crucible:** smelt the Unfired Porcelain Crucible for **200 ticks (10 s)**, 0.1 XP. The pack also adds an Ender IO alloy-smelting recipe for the same result.

> [!info] Sourced
> Recipes: Ex Deorum 1.53 generated `recipes/porcelain_clay_ball.json`, `unfired_porcelain_crucible.json` and `porcelain_crucible.json`; the pack's `remove_recipes.js` does not touch them. The Ender IO alloy-smelting alternative and the mod recipe summary are on [ForgeBase — Ex Deorum guide](https://forgebase.johnhalls.com/projectinfinity/mods/ex-deorum).

## Sources

| Source | Supports |
|---|---|
| [Pack 0.0.53.3 zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js` — nine heat sources and values; quest files; exdeorum configs |
| [ExDeorum 1.53 source (`22247c9c`)](https://github.com/thedarkcolour/ExDeorum/tree/22247c9cab7b6b4b35a8a10111041f4484252981) | Crucible block/block-entity code, heat recipe cache, KubeJS bindings, `DefaultMaterials`, generated crucible recipes |
| [ForgeBase — Ex Deorum guide](https://forgebase.johnhalls.com/projectinfinity/mods/ex-deorum) | Pack version 1.53; recipe summary; Ender IO alloy smelting alternative; config notes |
| [ForgeBase — Soul Lava](https://forgebase.johnhalls.com/projectinfinity/items/allthemodium/soul_lava) | `allthemodium:soul_lava` in 0.0.53.3 |

## Related

- [[Tips]] — short answer: heat sources for the Porcelain Crucible
- [[Home]]

Back to [[Home]].
