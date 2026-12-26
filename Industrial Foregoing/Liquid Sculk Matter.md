---
type: reference
title: Liquid Sculk Matter
summary: "Liquid Sculk Matter (ifeu:liquid_sculk_matter) from Industrial Foregoing: Extra Upgrades — 10 mB per Fluid Laser Base operation from a Warden with the Sculk Laser Lens, any biome, depth −64..256."
keywords:
  - liquid sculk matter
  - liquid_sculk_matter
  - sculk
  - sculk matter
  - warden
  - fluid laser base
  - laser drill
  - sculk laser lens
  - industrial foregoing
  - ifeu
mod: Industrial Foregoing: Extra Upgrades
mod_version: 1.20.1-2.5.000
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - mod/industrial-foregoing
  - fluid
  - guide
---

# Liquid Sculk Matter

> [!abstract] In one line
> Liquid Sculk Matter (`ifeu:liquid_sculk_matter`) is drained from a Warden by an Industrial Foregoing Fluid Laser Base with the Sculk Laser Lens at **10 mB per operation**, at any biome and depth −64..256.

**Liquid Sculk Matter** (`ifeu:liquid_sculk_matter`) is an Industrial Foregoing: Extra Upgrades fluid. Its Fluid Laser Base recipe drains a **Warden** (`minecraft:warden`) with the **Sculk Laser Lens** (`ifeu:laser_lens_sculk`) and produces **10 mB per operation**.

## On this page

- [[#At a glance]]
- [[#Per-operation amount]]
- [[#Sculk Laser Lens]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Fluid | `ifeu:liquid_sculk_matter` — **Liquid Sculk Matter** |
| Source | **Fluid Laser Base** (`industrialforegoing:fluid_laser_base`), charged by `industrialforegoing:laser_drill` blocks |
| Catalyst | **Sculk Laser Lens** — `ifeu:laser_lens_sculk` in the base's lens slot |
| Entity | `minecraft:warden` in the base's drain area; it must have more than 5 HP and takes 5 damage per operation |
| **Output per operation** | **10 mB** `ifeu:liquid_sculk_matter` |
| Depth | −64 to 256 |
| Biome | Any — whitelist and blacklist are both empty |
| Rarity weight | 8 |
| Recipe id | `ifeu:laser_drill_fluid/liquid_sculk_matter` (in `ifeu-1.20.1-2.5.000.jar`; unchanged by the pack) |
| JEI | The bucket `ifeu:liquid_sculk_matter_bucket` is hidden in JEI (`config/jei/blacklist.json` line 4321) |

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json`: `type: industrialforegoing:laser_drill_fluid`; `catalyst: {item: ifeu:laser_lens_sculk}`; `entity: minecraft:warden`; `output: {Amount:10, FluidName: ifeu:liquid_sculk_matter}`; depth −64..256; empty biome whitelist/blacklist; weight 8. `assets/ifeu/lang/en_us.json` (`fluid_type.ifeu.liquid_sculk_matter` = "Liquid Sculk Matter", `item.ifeu.laser_lens_sculk` = "Sculk Laser Lens"). Pack: `config/jei/blacklist.json` line 4321; search of `kubejs/server_scripts/` found no `laser_drill_fluid` recipe for it and no removal.

## Per-operation amount

**10 mB per operation.** The Fluid Laser Base's `onWork()` fills the output tank with the matching recipe's `output` `FluidStack` once per completed progress bar. No Fluid Laser Base addon multiplies the output amount: Efficiency only reduces how many Laser Drill `work()` steps are needed per operation (see [[Fluid Laser Base]]). The base's **32,000 mB** output tank therefore holds **3,200 operations** of Liquid Sculk Matter if left full (**My inference**).

For each operation the Warden must be in the base's drain box with health **> 5 HP**; the base deals **5 damage** and fills the 10 mB. Keep the Warden healed and stationary — a [[Stasis Chamber]] heals and freezes it in the same area.

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` (`onWork()` / `lambda$onWork$10`: entity branch requires `LivingEntity` health > 5.0, deals 5 damage, then `output.fillForced(FluidStack.loadFluidStackFromNBT(recipe.output), EXECUTE)`; entity-less branch fills the recipe output directly; output tank capacity 32,000 mB) and its `$1` progress bar setup. `ifeu-1.20.1-2.5.000.jar` → `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json` (`Amount:10`). See [[Fluid Laser Base#Addons the Fluid Laser Base accepts]] for why Processing and Range do not change the amount and Speed is rejected.

## Sculk Laser Lens

The **Sculk Laser Lens** (`ifeu:laser_lens_sculk`) is made in an Industrial Foregoing **Dissolution Chamber**: 4× `forge:glass_panes/colorless`, 4× `minecraft:sculk` and **1,000 mB `industrialforegoing:ether_gas`**, 200 ticks → 1 Sculk Laser Lens.

It can also be made shapeless from any coloured Industrial Foregoing Laser Lens (`industrialforegoing:laser_lens0` … `laser_lens15`) plus 4× `minecraft:sculk`; adding white dye turns the Sculk Laser Lens into a white Laser Lens (`industrialforegoing:laser_lens0`).

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `data/ifeu/recipes/dissolution_chamber/laser_lens_sculk.json` (Dissolution Chamber, 4× glass panes tag, 4× sculk, 1,000 mB `industrialforegoing:ether_gas`, processingTime 200, output `ifeu:laser_lens_sculk`); `data/ifeu/recipes/laser_lens_sculk.json` (shapeless any `industrialforegoing:laser_lens0..15` + 4× sculk → `ifeu:laser_lens_sculk`); `data/ifeu/recipes/laser_lens0_sculk.json` (`ifeu:laser_lens_sculk` + `forge:dyes/white` → `industrialforegoing:laser_lens0`).

## Project Infinity notes

- **Fluid Laser route unchanged.** The pack does not add a KubeJS `laser_drill_fluid` recipe for Liquid Sculk Matter and does not remove the ifeu recipe; the only change is the JEI blacklist entry for its bucket (`config/jei/blacklist.json` line 4321).
- **Fire Attuned alternative.** The pack's Masterful Machinery Fire Attuned multiblock also makes Liquid Sculk Matter: **1,500 mB** per Tier 1 recipe, and **10,000 or 128,000 mB** for the Tier 2 recipes — see [[Fire Attuned]].
- **Other uses.** IFEU also consumes Liquid Sculk Matter in its Infuser (200 mB + amethyst shard → echo shard; 2,000 mB + obsidian → crying obsidian), Dissolution Chamber (8,000 mB in the ultimate machine frame recipe; 500 mB in the liquid dragon breath recipe) and Fluid Crafting Table (`dragon_star_block` 8,000 mB; enchanted golden apple 100 mB).

> [!info] Sourced
> Pack: `config/jei/blacklist.json` line 4321; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js` (1,500 mB Tier 1; 10,000 / 128,000 mB Tier 2); no `liquid_sculk_matter` recipe in `kubejs/server_scripts/recipe_change/remove_recipes.js` or `kubejs/server_scripts/mods_recipes/industrialforegoing/`. IFEU jar: `data/ifeu/recipes/infuser/{sculk,crying_obsidian}.json`; `data/ifeu/recipes/dissolution_chamber/{ultimate_machine_frame,liquid_dragon_breath}.json`; `data/ifeu/recipes/shaped/{dragon_star_block,enchanted_golden_apple}.json`.

## Sources

| Source | Supports |
|---|---|
| `ifeu-1.20.1-2.5.000.jar` (local 0.0.53.3 Prism instance) | `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json`; lens recipes `data/ifeu/recipes/dissolution_chamber/laser_lens_sculk.json`, `laser_lens_sculk.json`, `laser_lens0_sculk.json`; other fluid consumers `infuser/{sculk,crying_obsidian}.json`, `dissolution_chamber/{ultimate_machine_frame,liquid_dragon_breath}.json`, `shaped/{dragon_star_block,enchanted_golden_apple}.json`; `assets/ifeu/lang/en_us.json` |
| `industrial-foregoing-1.20.1-3.5.28.jar` (local instance) | `FluidLaserBaseTile` (`onWork`, `lambda$onWork$10`, 32,000 mB tank), `FluidLaserBaseTile$1`; `LaserDrillTile` |
| Pack 0.0.53.3 files (local Prism instance) | `config/jei/blacklist.json` line 4321; `config/industrialforegoing/machine-resource-production.toml` (`FluidLaserBaseConfig.maxProgress = 20`); `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js`; search of `kubejs/` for `liquid_sculk_matter` / `laser_drill_fluid` |

Specific files and classes read for **[[Liquid Sculk Matter]]**:

- IFEU jar: `data/ifeu/recipes/laser_drill_fluid/liquid_sculk_matter.json`; `data/ifeu/recipes/dissolution_chamber/laser_lens_sculk.json`; `data/ifeu/recipes/laser_lens_sculk.json`; `data/ifeu/recipes/laser_lens0_sculk.json`; `data/ifeu/recipes/infuser/{sculk,crying_obsidian}.json`; `data/ifeu/recipes/dissolution_chamber/{ultimate_machine_frame,liquid_dragon_breath}.json`; `data/ifeu/recipes/shaped/{dragon_star_block,enchanted_golden_apple}.json`; `assets/ifeu/lang/en_us.json`.
- Industrial Foregoing jar: `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` and `$1`; `com/buuz135/industrial/block/resourceproduction/tile/LaserDrillTile.class`.
- Pack: `config/jei/blacklist.json`; `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js`; search of `kubejs/`.

> [!warning] Not observed in a running world
> The 10 mB amount and the lens/recipe details come from the ifeu 1.20.1-2.5.000 jar JSON and the Fluid Laser Base bytecode, not from a placed Warden/Fluid Laser Base in game.

## Related

- [[Fluid Laser Base]] — base addons, charging speed and the drill setup
- [[Ether Gas]] — used to craft the Sculk Laser Lens; the Wither/Piglich Fluid Laser recipes
- [[Stasis Chamber]] — keeps the Warden alive and in place while it is drained
- [[Fire Attuned]] — the pack's multiblock alternative for making Liquid Sculk Matter
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
