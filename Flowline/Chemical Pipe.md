---
type: block
subtype: pipe
title: Chemical Pipe
summary: "Flowline Mekanism chemical pipe: moves gases and slurries; upgrades per side."
keywords:
  - flowline
  - chemical pipe
  - mekanism
  - gas
  - slurry
  - upgrades
mod: Flowline
mod_version: 0.3.38+1.20.1
block_id: flowline:chemical_pipe
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipe
  - upgrades
  - mekanism
---

# Chemical Pipe

> [!abstract] In one line
> Flowline Mekanism chemical pipe: moves gases and slurries; upgrades per side.

**Chemical Pipe** (`flowline:chemical_pipe`) is Flowline's Mekanism chemical pipe, added only when Mekanism is installed (it is in Project Infinity 0.0.53.3). It moves Mekanism gases, infuse types, pigments and slurries. It is a filter-capable pipe: on an **Extract** side it accepts **Speed, Stack, Filter and Knozy**, and on an **Insert** side it accepts **Filter only**.

## On this page

- [[#What upgrades it can take]]
- [[#Effects on the Chemical Pipe]]
- [[#Other pipes]]
- [[#Recipe]]
- [[#Related]]

## What upgrades it can take

Every side has **6 upgrade slots**. Sides start as Insert; make a side Extract with sneak + right-click using the Flowline Wrench. Right-click the side with an upgrade (or use the six-slot rack in the side's screen) to install it. Each slot holds one upgrade and duplicates are allowed.

| Upgrade | Extract side | Insert side | Counts added per upgrade | Effect on a Chemical Pipe |
|---|---|---|---|---|
| **Speed Upgrade** | **Yes** | No | Speed +1 | Start interval −4 ticks (never below 1) |
| **Stack Upgrade** | **Yes** | No | Stack +1 | Chemical millibuckets per operation from the chemical list |
| **Filter Upgrade** | **Yes** | **Yes** | Filter +1 | +9 chemical filter rule entries |
| **Knozy Upgrade** | **Yes** | No | Speed +1, Stack +1, Filter +1 | All three at once in one slot |
| **Dual Upgrade** | No | No | — | **Turned off in this version** — no side accepts it and it has no recipe |

Usable Extract-side set: **Speed, Stack, Filter and Knozy**, up to 6 total in any mix. Insert side: **Filter only**, adding 9 chemical insert-filter entries per Filter Upgrade. Switching Extract → Insert returns non-Filter upgrades to the player or drops them; Filter Upgrades stay. Breaking the pipe drops everything.

## Effects on the Chemical Pipe

### Speed — starting interval

Pack settings: `startInterval = 25`, `minInterval = 1`, `speedReduction = 4`; working operations shorten the wait by 2 ticks down to 1, empty operations double it up to 100.

| Speed count (Speed + Knozy) | Starting interval (**My inference**: `max(1, 25 − 4 × count)`) |
|---|---|
| 0 | 25 ticks |
| 1 | 21 ticks |
| 2 | 17 ticks |
| 3 | 13 ticks |
| 4 | 9 ticks |
| 5 | 5 ticks |
| 6 | 1 tick |

### Stack — chemical per operation

Stack count = Stack Upgrades + Knozy Upgrades. The value is picked from the pack's `amounts.chemicalAmounts` list:

| Stack count | Chemical per operation |
|---|---|
| 0 | 8,000 mB |
| 1 | 16,000 mB |
| 2 | 64,000 mB |
| 3 | 128,000 mB |
| 4 | 256,000 mB |
| 5 | 512,000 mB |
| 6 | 1,024,000 mB |

### Filter — chemical rules

Base **9** rules per side, **+9** per Filter or Knozy Upgrade, so **18 / 27 / 36 / 45 / 54 / 63** rules at Filter counts 1–6 (**My inference**: 9 + 9 × count). On a Chemical Pipe every filter entry is a chemical rule (`FilterEntry.isChemicalRule` is true for `PipeType.CHEMICAL`). The in-game guide says a chemical rule matches a chemical by its **id** (click a Mekanism tank in the inventory to fill it in), its **mod**, or a **name pattern**; tags, data and durability do not apply. Allow and Block work on both Extract and Insert sides. The Filter Card copies a side's rules without copying upgrades.

### Knozy

One Knozy Upgrade counts as 1 Speed + 1 Stack + 1 Filter. Six Knozy Upgrades give Speed count 6 (1-tick start), Stack count 6 (1,024,000 mB/op) and Filter count 6 (63 rules).

### Dual Upgrade

**Not usable in Project Infinity 0.0.53.3.** Flowline 0.3.38 keeps the item and code path but disables it by default (`UpgradeType.dualEnabled` is false unless JVM property `flowline.dualUpgrade` is set), disables its recipe with `forge:false`, and its tooltip says *"Turned off in this version: no side takes it and an installed one does nothing."* The pack sets no such property and the 0.0.53.3 recipe dump has no recipe for it.

> [!note] If it were enabled
> Chemical Pipe is filter-capable (`PipeType.CHEMICAL.hasFilter()` is true), so an Extract side would accept one Dual Upgrade, letting that side also insert what its filter allows (matching chemical goes in, everything else is pulled out; with no rules it only extracts). It would be refused on Insert sides and a second Dual Upgrade would be refused on the same side.

## Other pipes

Chemical Pipe is the **only** Flowline pipe that moves chemicals: [[Universal Pipe]] moves items, fluids and energy, but `PipeType.UNIVERSAL` has `chemicals = false`. Use Chemical Pipe for Mekanism gases, infuses, pigments and slurries.

## Recipe

Shaped, **8× Chemical Pipe**:

```
I G I
R C R
I G I
```

`I` = any iron ingot · `G` = any gold ingot · `R` = Redstone · `C` = Basic Pressurized Tube (`mekanism:basic_pressurized_tube`).

The mod's recipe has a `forge:mod_loaded` condition for Mekanism. The pack marks this recipe changed because it uses tag ingredients rather than only `minecraft:iron_ingot` and `minecraft:gold_ingot`; the shape and output match the mod's `flowline:chemical_pipe` recipe. No Project Infinity recipe uses Chemical Pipe as an ingredient.

> [!info] Sourced
> `flowline-0.3.38-1.20.1.jar` — Patchouli guide `tools/upgrades.json`, `basics/pipes.json` and `filters/chemical_rules.json`; decompiled `SideUpgrades.accepts` / `sync`, `UpgradeType`, `PipeType.CHEMICAL` (`hasFilter()` true, `chemicals = true`), `SideConfig`, `Pacing` (`start`, `chemicalPerOperation`), `FlowlineConfig`, `FilterEntry.isChemicalRule`, `PipeBlockEntity`, `PipeBlock`. Pack values: `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 (`startInterval 25`, `minInterval 1`, `speedReduction 4`, `chemicalAmounts [8000,16000,64000,128000,256000,512000,1024000]`, `baseFilterSlots 9`, `filterSlotsPerUpgrade 9`). Recipe: [ForgeBase — Chemical Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/chemical_pipe), [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline). Guide mirror: [Upgrades](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades). Not tested in a running game.

## Related

- [[Flowline]] — shared upgrade rules, all upgrade items and the full effect tables
- [[Item Pipe]] · [[Fluid Pipe]] · [[Energy Pipe]] · [[Universal Pipe]]
- [[Mekanism]] — the mod the Chemical Pipe works with
- [[Home]]

Back to [[Home]].
