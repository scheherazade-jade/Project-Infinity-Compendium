---
type: mod
title: Masterful Machinery
mod: Masterful Machinery
mod_version: 3-1.20.1-0.1.36.9
mod_id: mm
pack: Project Infinity 0.1
pack_version: 0.0.53.2
verified: 2026-12-12
tags:
  - mod/masterful-machinery
---

# Masterful Machinery

Masterful Machinery (MM) is the pack's framework for **custom multiblock machines**. You place a **controller**, build the structure around it, feed it through **ports**, and it runs the processes the pack's scripts define. In Project Infinity 0.1 it ships as **3-1.20.1-0.1.36.9**.

This folder documents the machines and the methods that matter here:

- **[[Structures]]** — the multiblocks themselves, starting with [[Mechanical Empowerer]]
- **[[Methods]]** — what they produce, starting with [[Lava Crystals]]

## How a machine works

1. **Place the controller.** It is the machine's brain and its interface.
2. **Build the structure around it.** JEI shows the layout; the controller lists any missing blocks if the shape is wrong.
3. **Add ports** for items, fluids and energy. The pack's layouts often allow ports anywhere on the shell.
4. **Press Assemble** in the controller screen, or let it detect the completed structure.

> [!info] Sourced
> Controller screens report *not formed*, *idle*, *running* or *paused by redstone*; the controller lists missing blocks when assembly fails. Source: [ForgeBase — Masterful Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/masterful-machinery).

## Ports

MM has ports for items, fluids, energy, Mekanism gas, infusion, pigment, slurry, Botania mana, PneumaticCraft air and Create rotation. Each port has an **Auto I/O** panel where every side cycles **Off → Auto input → Auto output**, plus **Lock** and **Dump** (shift-click Dump deletes contents permanently).

An **Input Gateway** can be built into the shell in place of casing, or placed next to an input port, and routes piped items, fluids, energy and chemicals to the machine's inputs.

> [!info] Sourced
> Port types, Auto I/O, Lock/Dump and Input Gateway: [ForgeBase — Masterful Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/masterful-machinery).

## Controller settings

- **Recipe order** — Default, Avoid Same Recipe, or Round Robin.
- **Redstone** — Ignored, With Signal, or Without Signal.
- **Parallel** — shows running recipes against the machine's maximum; the same recipe runs once at a time.
- **Sound** — mute while keeping particles.
- **Link** — the Network Linker binds a controller to an AE2 network; once linked, only the owner's team can open or break it.

> [!info] Sourced
> Same ForgeBase guide.

## In the pack

- MM has its own quest chapter, **"Masterful Machinery"**, in the Production group: chapter 23 of 42, with 35 quests.
- Most machines are tier ladders: you build Tier 1, then upgrade the structure for Tier 2, and so on. The **Mechanical Empowerer** is a two-tier ladder.
- The pack adds its own controller recipes; do not trust the mod's default recipe from an outside wiki.

Sources: [ForgeBase — Masterful Machinery guide](https://forgebase.johnhalls.com/projectinfinity/mods/masterful-machinery) · [Mechanical Empowerer Controller recipe](https://forgebase.johnhalls.com/projectinfinity/items/mm/mechanical_empowerer_controller) · [pack 0.0.53.2 files](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip).

## Related

- [[Structures]] · [[Mechanical Empowerer]]
- [[Methods]] · [[Lava Crystals]]
- [[Home]]
