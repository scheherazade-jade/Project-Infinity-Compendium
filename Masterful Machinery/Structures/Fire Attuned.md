---
type: structure
title: Fire Attuned
summary: "Two-tier 2×2×2 Masterful Machinery multiblock: controller recipe, both layouts, ports and the recipes it runs, including Terrasteel to Life Essence."
keywords:
  - fire attuned
  - fire attuned controller
  - fire_attuned_controller
  - fire_attuned_structure1
  - fire_attuned_structure2
  - multiblock
  - structure
  - tier 1
  - tier 2
  - masterful machinery
  - life essence
  - terrasteel
mod: Masterful Machinery
mod_version: 3-1.20.1-0.1.36.9
controller: mm:fire_attuned_controller
tiers: 2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
---

# Fire Attuned

> [!abstract] In one line
> Two-tier 2×2×2 Masterful Machinery multiblock: controller recipe, both layouts, ports and the recipes it runs, including Terrasteel to Life Essence.

The **Fire Attuned** machine is a two-tier Masterful Machinery multiblock — a 2×2×2 shell, one of the smallest in the pack. Its headline recipe for Blood Magic is **Terrasteel Ingots and FE into Life Essence fluid** (the method is on [[Blood from Terrasteel]]); it also runs the pack's lava, Infused Lava Crystal, Ether Gas and late-game fluid recipes.

| Fact | Value |
|---|---|
| Controller | `mm:fire_attuned_controller` — "Fire Attuned Machine Controller", type `mm:machine` |
| Tier 1 structure | `mm:fire_attuned_structure1` — "Fire Attuned Tier 1" |
| Tier 2 structure | `mm:fire_attuned_structure2` — "Fire Attuned Tier 2" |
| Size | 2×2 footprint, two layers tall (8 positions including the controller) |
| Ports | 1 item input, 1 item output, 1 energy input, 1 fluid input, 1 fluid output |
| Quests | Masterful Machinery quest 3 "Fire Attuned Tier 1" → quest 4 "Fire Attuned Tier 2"; Blood Magic quest 48 "The second best blood generator" |

## On this page

- [[#Controller recipe]]
- [[#Tier 1 layout]]
- [[#Tier 2 layout]]
- [[#Running it]]
- [[#What it runs]]
- [[#Related]]

## Controller recipe

The pack adds this recipe (it is not the mod's default). It is a 3×3 shaped recipe, read row by row:

| | | |
|---|---|---|
| Redstone Servo | Celestigem | RF Coil |
| Cobalt Block | Manasteel Ingot | Cobalt Block |
| RF Coil | Nitro Crystal | Redstone Servo |

Exact ids: `thermal:redstone_servo`, `justdirethings:celestigem`, `thermal:rf_coil`, `common_ore_library:cobalt_block`, `botania:manasteel_ingot`, `powah:crystal_nitro`.

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/ports_and_controllers.js` L725: `create3x3(event, 'mm:fire_attuned_controller', [...])`. `create3x3` in `kubejs/server_scripts/functions.js` L46 maps the nine entries to the pattern `012`/`345`/`678`. Display names: each mod's `en_us.json` in the 0.0.53.3 instance; the controller's own name is set in `kubejs/startup_scripts/masterfull_machinery/mm_controller_fire_attuned.js`.

## Tier 1 layout

Two 2×2 layers. `C` is the controller; the digits are the key table below.

```text
Layer 1            Layer 2
 34                 11
 2C                 56
```

| Key | Block | Count in the layout |
|---|---|---|
| `1` | Factory Blue Framed Circuit (`chisel_chipped_integration:factory_blue_framed_circuit`) | 2 |
| `2` | Item input port | 1 |
| `3` | Energy input port | 1 |
| `4` | Item output port | 1 |
| `5` | Fluid input port | 1 |
| `6` | Fluid output port | 1 |
| `C` | Fire Attuned Machine Controller | 1 |

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_layout.js` L4–L34 (`mm:fire_attuned_structure1`). The pack sets `portsAnywhere(true)`, so the port blocks can be moved around the shell; the counts above are what the layout itself places. Keys `2`–`6` are port placeholders (`portType` plus `input`), not fixed blocks.

## Tier 2 layout

Same shape, with one change: one of the two Factory Blue Framed Circuits becomes a **Neutronium Block** (`avaritia:neutron`).

```text
Layer 1            Layer 2
 34                 71
 2C                 56
```

| Key | Block | Count in the layout |
|---|---|---|
| `1` | Factory Blue Framed Circuit | 1 (was 2) |
| `7` | Neutronium Block (`avaritia:neutron`) | 1 |
| `2` | Item input port | 1 |
| `3` | Energy input port | 1 |
| `4` | Item output port | 1 |
| `5` | Fluid input port | 1 |
| `6` | Fluid output port | 1 |
| `C` | Fire Attuned Machine Controller | 1 |

Tier 2 therefore needs **1 Factory Blue Framed Circuit and 1 Neutronium Block** instead of 2 frames, plus the same controller and five ports. The Masterful Machinery chapter's Tier 2 quest (`quest 4`, id `11A1BCC8C45E26A9`) asks for the Neutronium Block, a `mm:gigantic_energy_port_input`, an item input port and an item output port.

> [!info] Sourced
> Same layout file L37–L70 (`mm:fire_attuned_structure2`); quest: `config/ftbquests/quests/chapters/masterful_machinery.snbt`.

## Running it

- **Items** enter by the item input port; **FE** enters by the energy input port; **recipes that consume a fluid** draw from the fluid input port; **fluid outputs** leave by the fluid output port; **item outputs** leave by the item output port.
- Because of `portsAnywhere(true)`, a port block can sit anywhere on the shell rather than only where the layout draws it. The machine needs one port of each of the five kinds above — the pack's Tier 1 quest lists all five ("Any … Input/Output Port").
- Ports have Auto I/O, so a hopper, pipe or AE2 interface can feed and drain them directly ([[Masterful Machinery#Ports]]).
- The controller lists missing blocks when the structure is incomplete; [[Masterful Machinery#How a machine works]] covers assembly.

## What it runs

Two script files hold the processes: `fire_attuned_recipes_1.js` for Tier 1 and `fire_attuned_recipes_2.js` for Tier 2. Tier 2 repeats each Tier 1 recipe as a larger, faster batch and adds two recipes of its own (Liquid Malic Acid and Neutronium Pellets). Outputs by tier:

| Output | Tier 1 | Tier 2 |
|---|---|---|
| **Life Essence** (`bloodmagic:life_essence_fluid`) | 6 Terrasteel → 30,000 mB, 150,000 FE, 40 ticks | 40 Terrasteel → 200,000 mB, 1,000,000 FE, 10 ticks — see [[Blood from Terrasteel]] |
| Infused Lava Crystal (`armorplus:infused_lava_crystal`) | 4 (4 Lava Crystal + 1,000 mB lava) | 40 (40 Lava Crystal + 10,000 mB lava) |
| Lava (`minecraft:lava`) | 32,000 mB (128 cobblestone) | 160,000 mB (640 cobblestone) |
| Ether Gas (`industrialforegoing:ether_gas`) | 2,000 or 10,000 mB (two routes) | 10,000 or 125,000 mB (two routes) |
| Liquid Sculk Matter (`ifeu:liquid_sculk_matter`) | 1,500 mB | 10,000 or 128,000 mB |
| Liquid Dragon Breath (`ifeu:liquid_dragon_breath`) | 1,200 mB | 10,000 mB |
| Quantum Infusion (`advanced_ae:quantum_infusion_source`) | 16,000 mB | 64,000 mB |
| Energized Crystal Dust (`neoecoae:energized_crystal_dust`) | 128 | 2,048 |
| Soul Lava (`allthemodium:soul_lava`) | 64,000 mB | 256,000 mB |
| Liquid Malic Acid (`ifeu:liquid_malic_acid`) + Apple Core (`ifeu:apple_core`) | — | 640 mB + 512 Apple Cores |
| Pile of Neutrons (`avaritia:neutron_pile`) | — | 50 |

> [!note] My inference
> The table is a summary of the two process scripts; inputs for the other recipes are omitted. The exact per-recipe inputs, energy and ticks are in `fire_attuned_recipes_1.js` and `fire_attuned_recipes_2.js`.

## Related

- [[Blood from Terrasteel]] — the Terrasteel-to-Life-Essence method and how the fluid becomes LP
- [[Lava Crystals]] — the [[Mechanical Empowerer]] method (the other documented multiblock)
- [[Structures]] · [[Masterful Machinery]]
- [[Home]]
