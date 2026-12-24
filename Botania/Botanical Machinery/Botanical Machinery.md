---
type: mod
title: Botanical Machinery
summary: "Botanical Machinery 1.20.1-3.0.10 overview: Botania automation addon machines and the pack's tier ladder."
keywords:
  - botanical machinery
  - botania addon
  - machines
  - mana pool
  - runic altar
  - apothecary
  - tier
mod: Botanical Machinery
mod_version: 1.20.1-3.0.10
mod_id: botanicalmachinery
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-14
tags:
  - mod/botania
  - botanical-machinery
  - automation
---

# Botanical Machinery

> [!abstract] In one line
> Botanical Machinery 1.20.1-3.0.10 overview: Botania automation addon machines and the pack's tier ladder.

Botanical Machinery (by MelanX) is the Botania addon that turns Botania's hand-fed blocks into machines: an apothecary with a GUI, a hopper-fed runic altar, a mechanical mana pool, a one-block Alfheim market and more. **It is not part of Botania** — it is a separate mod with its own blocks, recipes and config, and the pack treats it that way.

Project Infinity 0.1 ships **1.20.1-3.0.10**, and the pack folds it into the quest chapter **"Botanical Machinery + Extra"** (`botanic.snbt`, Production group, 74 quests; the 0.0.53.3 instance has 43 chapter files), whose icon is the [[Mechanical Apothecary]].

## On this page

- [[#The machines]]
- [[#What the pack changes]]
- [[#The tier ladder]]
- [[#Where to start]]
- [[#Still to write]]
- [[#Sources]]
- [[#Related]]

## The machines

| Machine | Id | Job | Mana buffer in this pack |
|---|---|---|---|
| [[Mechanical Apothecary]] | `botanicalmachinery:mechanical_apothecary` | Runs any `botania:petal_apothecary` recipe from water, a seed and up to 16 ingredients | **None** — water only |
| Mechanical Runic Altar | `botanicalmachinery:mechanical_runic_altar` | A Runic Altar that accepts hopper input | 250,000 |
| Mechanical Daisy | `botanicalmachinery:mechanical_daisy` | A Floating Pure Daisy on an Elementium platform; processes 8 blocks at once and handles fluids | **None** |
| Mechanical Mana Pool | `botanicalmachinery:mechanical_mana_pool` | Stores mana and does mana infusion; catalysts go in its inventory | 100,000 |
| Mechanical Brewery | `botanicalmachinery:mechanical_brewery` | A Botanical Brewery that receives mana from sparks | 100,000 |
| Alfheim Market | `botanicalmachinery:alfheim_market` | Elf trades without building an Alfheim portal | 100,000 |
| Industrial Agglomeration Factory | `botanicalmachinery:industrial_agglomeration_factory` | Terrestrial Agglomeration without the stabilising platform | 1,000,000 |
| Mana Battery | `botanicalmachinery:mana_battery` | Mana storage; a `mana_battery_creative` variant has its own quest in EndGame | 10,000,000 |
| Mechanical Mana Infuser | `botanicalmachinery:mechanical_mana_infuser` | No recipe in this pack — see below | 5,000,000 in the config |

The capacities are the pack's `config/botanicalmachinery/server.json5` values. The two machines without a row there — the Apothecary and the Daisy — have no mana buffer in their code either; the Apothecary's tile explicitly opts out of the mana capabilities.

> [!info] Sourced
> Machine roster and one-line jobs: [ForgeBase — Botanical Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery). Mana capacities and the per-machine `WorkingDurationMultiplier` values: `overrides/config/botanicalmachinery/server.json5` in the [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip). The Apothecary's missing mana buffer is also visible in its code — `manaCap = 0` and `actAsMana() → false` — and the Daisy's tile has no mana references.

## What the pack changes

- **The Mana Infuser line has no recipes.** `recipe_change/remove_recipes.js` removes `botanicalmachinery:mechanical_mana_infuser`, the four Extramachinery Infusers (`botanicalextramachinery:{base,upgraded,advanced,ultimate}_mana_infuser`) and `botanicalextramachinery:catalyst_mana_infinity`; `config/jei/blacklist.json` hides the Mechanical one. The blocks still exist in the mods' registries, but nothing in this pack crafts them.
- **Every machine speed multiplier is 1.** `WorkingDurationMultiplier` is 1 for all eight entries the pack configures, so the mod's own timings are the pack's timings.
- **The mana capacities are fixed** at the values in the table above, not the mod's defaults.
- **The pack's own apothecary recipes run here too.** The three rewritten `botania:petal_apothecary` recipes — Hydroangeas, Pure Daisy and MythicBotany's Wither Aconite — are the same recipe type the [[Mechanical Apothecary]] runs, so it makes all three.
- **One other recipe is changed or added.** ForgeBase counts one changed/added recipe for Botanical Machinery and names the Creative Mana Battery as the example; the mod's removed recipe is the Mechanical Mana Infuser. The Extramachinery Infuser line is removed separately (four block recipes plus its Infinity catalyst), so that line cannot be built either.

> [!info] Sourced
> `overrides/kubejs/server_scripts/recipe_change/remove_recipes.js` (Mana Infuser entry), `overrides/config/jei/blacklist.json`, `overrides/config/botanicalmachinery/server.json5` (multipliers and capacities), and `overrides/kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js` (the three apothecary recipes). Recipe-change count: [ForgeBase — Botanical Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery).

## The tier ladder

The pack also ships **Botanical Extra Machinery Reforged** (`botanicalextramachinery`, **1.3.0.7**). It adds Base, Upgraded, Advanced and Ultimate versions of the **Apothecary**, **Mana Pool**, **Pure Daisy**, **Orechid**, **Runic Altar**, **Alfheim Market** and **Industrial Agglomeration Factory**, plus a **Greenhouse**.

> [!warning] Correction — 2026-12-14
> This note previously gave the version as **1.3.0.5**, taken from ForgeBase's summary line. The pack has shipped **1.3.0.7** since 0.0.53.0: `mods_info.md` records `1.3.0.5` → `1.3.0.7` in 0.0.53.0, ForgeBase's release table lists `botanicalextramachinery-1.3.0.7.jar` for 0.0.53.0–0.0.53.3, and the 0.0.53.3 instance ships that jar.

Each line climbs the same four tiers, and each tier is crafted from the one before it. The Basic Apothecary is built from the [[Mechanical Apothecary]] plus a Greater Band of Mana, malachite ingots and Malachite Dragonstone Blocks — so the mechanical block is the gate to the whole apothecary chain.

The four apothecary tiers, from the pack's `config/botanicalextramachinery/server.json5`:

| Tier | Id | Water storage | Crafts at a time | Config `craftTime` |
|---|---|---|---|---|
| Base | `botanicalextramachinery:base_apothecary` | **16,000 mB** | **4** | 4 |
| Upgraded | `botanicalextramachinery:upgraded_apothecary` | **32,000 mB** | **8** | 8 |
| Advanced | `botanicalextramachinery:advanced_apothecary` | **64,000 mB** | **16** | 16 |
| Ultimate | `botanicalextramachinery:ultimate_apothecary` | **128,000 mB** | **32** | 32 |

All four use `workingDuration: 2`; the config describes `craftTime` as the crafting-speed increase factor. They are water machines like the Mechanical Apothecary, not mana machines.

> [!info] Sourced
> [ForgeBase — Botanical Extra Machinery Reforged](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) for the tier list and the Basic Apothecary recipe; the pack's `mods_info.md` and ForgeBase's release table for version 1.3.0.7 (the 0.0.53.3 instance ships `botanicalextramachinery-1.3.0.7.jar`); `overrides/config/botanicalextramachinery/server.json5` for the water, craft-count and `craftTime` values.

## Where to start

The chapter opens with an **Elementium Ingot** quest; every machine quest comes after it and the book does not force an order between the machines. For the apothecary line the order is forced anyway: Mechanical Apothecary → Base → Upgraded → Advanced → Ultimate Apothecary.

Start with the [[Mechanical Apothecary]] if the goal is flowers in bulk. It is one of only two machines in the mod that need no mana (the Daisy is the other), and every tier above it is built from it.

## Still to write

The other machines have no notes yet. The ones that matter most for a Botania farm are the **Mechanical Runic Altar** (runes are in almost every flower recipe) and the **Mechanical Mana Pool** (infusion and catalysts). The Mechanical Daisy is the odd one: it replaces a pure-daisy platform rather than a crafting step.

## Sources

| Source | Supports |
|---|---|
| [Botanical Machinery source, branch `1.20.x`](https://github.com/ChaoticTrials/BotanicalMachinery/tree/1.20.x) | Apothecary code, recipe, catalyst tag, timings |
| [ForgeBase — Botanical Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-machinery) | Version 1.20.1-3.0.10 in the pack; machine roster; quest chapter; mana capacities; recipe-change count |
| [ForgeBase — Botanical Extra Machinery Reforged](https://forgebase.johnhalls.com/projectinfinity/mods/botanical-extra-machinery-reforged) | Tier ladder; Basic Apothecary recipe (summary says version 1.3.0.5; release table and pack say 1.3.0.7 — corrected 2026-12-14) |
| [ForgeBase — Mechanical Apothecary](https://forgebase.johnhalls.com/projectinfinity/items/botanicalmachinery/mechanical_apothecary) | Mod recipe unchanged; the block as an ingredient of the Basic Apothecary |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `botanicalmachinery/server.json5`, `botanicalextramachinery/server.json5`, `remove_recipes.js`, `jei/blacklist.json`, `add_pedestal_craft.js`, `botanic.snbt` |

## Related

- [[Mechanical Apothecary]] — the first machine, written up in full
- [[Flowers]] — the recipes it runs
- [[Mana generation]] — what the flowers feed
- [[Home]]
