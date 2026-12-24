---
type: structure
title: Mechanical Empowerer
summary: "Two-tier multiblock: build, controller, ports, FE cost (400k or 40M per operation) and uses."
keywords:
  - mechanical empowerer
  - multiblock
  - structure
  - tier 1
  - tier 2
  - fe
  - masterful machinery
mod: Masterful Machinery
mod_version: 3-1.20.1-0.1.36.9
controller: mm:mechanical_empowerer_controller
tiers: 2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
---

# Mechanical Empowerer

> [!abstract] In one line
> Two-tier multiblock: build, controller, ports, FE cost (400k or 40M per operation) and uses.

A two-tier Masterful Machinery multiblock that bulk-converts materials by consuming a large amount of energy — 400,000 FE per operation at Tier 1, 40,000,000 FE at Tier 2. In this pack its headline use is turning redstone and Fire Essence into **64 or 256 Lava Crystals per operation**; the method is on [[Lava Crystals]].

| Fact | Value |
|---|---|
| Controller | `mm:mechanical_empowerer_controller` |
| Tier 1 structure | `mm:mechanical_empowerer_structure1` |
| Tier 2 structure | `mm:mechanical_empowerer_structure2` |
| Energy input | Required (ports in the layout) |
| Item ports | One input, one output |
| Quest | "Mechanical Empowerer Tier 1", then Tier 2 |

## On this page

- [[#Controller recipe]]
- [[#Tier 1 layout]]
- [[#Tier 2 layout]]
- [[#Running it]]
- [[#Related]]

## Controller recipe

The pack adds this recipe (it is not the mod's default):

| | | |
|---|---|---|
| Redstone Servo | Empowered Emeradic Crystal Block | RF Coil |
| Cobalt Block | Manasteel Ingot | Cobalt Block |
| RF Coil | Empowered Diamatine Crystal Block | Redstone Servo |

> [!info] Sourced
> Recipe id `minecraft:kjs/mm_mechanical_empowerer_controller`, from [ForgeBase — Mechanical Empowerer Controller](https://forgebase.johnhalls.com/projectinfinity/items/mm/mechanical_empowerer_controller).

## Tier 1 layout

Three layers, each a 7×3 slice. `C` is the controller; the digits are the key table below.

```text
Layer 1            Layer 2            Layer 3
 67776              11111              11111
 18881             2344435            1111111
 67776              11C11              11111
```

| Key | Block | Count in the layout |
|---|---|---|
| `1` | Dark Steel Block (`enderio:dark_steel_block`) | 28 |
| `3` | End Steel Block (`enderio:end_steel_block`) | 2 |
| `4` | Fake Mob Masher (`kubejs:fake_mob_masher`) | 3 |
| `6` | Technical Fan (`chisel_chipped_integration:technical_fan`) | 4 |
| `7` | Factory Blue Framed Circuit (`chisel_chipped_integration:factory_blue_framed_circuit`) | 6 |
| `8` | Energy input port | 3 positions |
| `2` | Item output port | 1 |
| `5` | Item input port | 1 |
| `C` | Mechanical Empowerer Controller | 1 |

## Tier 2 layout

Same shape, with two changes:

- The three Fake Mob Mashers (`4`) become **Infinity 4 Blocks** (`kubejs:infinity_4_block`).
- The middle layer gains a **Gigantic Fluid Port Input** (`mm:gigantic_fluid_port_input`) at `9`, replacing one Dark Steel Block.

```text
Layer 1            Layer 2            Layer 3
 67776              11911              11111
 18881             2344435            1111111
 67776              11C11              11111
```

Tier 2 therefore needs **27 Dark Steel Blocks** instead of 28, plus one Gigantic Fluid Port Input. The fluid port is part of the structure even though the Lava Crystal recipe does not use fluid.

> [!info] Sourced
> Both layouts: `kubejs/server_scripts/mods_recipes/masterfull_machinery/mechanical_empowerer/mechanical_empowerer_layout.js` in the [0.0.53.2 pack](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip). The pack uses `portsAnywhere(true)`, so port blocks can be moved around the shell; the counts above are what the layout itself places.

## Running it

- **Inputs** go in the item input port; **outputs** leave by the item output port; **energy** enters the energy input port.
- **Tier 1 processes mostly run for 4 ticks** (`const TICKS = 4`, line 5 of `mechanical_empowerer_recipes_tier1.js`); six recipes — the `createRecipe21` family, including the Lava Crystal batch — set `.ticks(1)` explicitly (line 157). **Every Tier 2 process runs for 1 tick** (`const TICKS = 1` in `..._tier2.js`). A one-tick recipe makes one batch per tick per parallel slot; a four-tick recipe one every four ticks.

> [!warning] Correction — 2026-12-23
> This page previously said every process runs for 1 tick. The 0.0.53.3 instance's `mechanical_empowerer_recipes_tier1.js` has `const TICKS = 4` (line 5) and only `createRecipe21` (line 157) hard-codes `.ticks(1)`; `..._tier2.js` has `const TICKS = 1`. The Lava Crystal recipe is one of the one-tick ones, so [[Lava Crystals]]' table is unaffected.

- The controller's **Parallel** readout shows how many processes run at once; the same recipe only runs once at a time.
- At **400,000 FE per operation** (Tier 1) or **40,000,000 FE** (Tier 2), this machine needs serious power. It is not an early-game build.
- Ports have Auto I/O, so a chest, hopper or AE2 interface can feed and drain it directly.

> [!info] Sourced
> Process definitions in `mechanical_empowerer_recipes_tier1.js` / `_tier2.js`; controller behaviour from the [ForgeBase Masterful Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/masterful-machinery).

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mechanical_empowerer_layout.js` (`mm:mechanical_empowerer_structure1` / `_structure2`, `portsAnywhere(true)`, layers and keys exactly as tabulated — including `kubejs:fake_mob_masher`, `kubejs:infinity_4_block` and `mm:gigantic_fluid_port_input`); controller recipe `create3x3(event, 'mm:mechanical_empowerer_controller', [...])` in `kubejs/server_scripts/mods_recipes/masterfull_machinery/ports_and_controllers.js` line 737.

## Related

- [[Lava Crystals]] — the method this machine exists for
- [[Structures]] · [[Masterful Machinery]]
- [[Home]]
