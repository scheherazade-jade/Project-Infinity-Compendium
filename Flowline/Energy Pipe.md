---
type: block
subtype: pipe
title: Energy Pipe
summary: "Flowline FE pipe: no filter; Speed, Stack and Knozy on Extract only."
keywords:
  - flowline
  - energy pipe
  - fe
  - power
  - upgrades
mod: Flowline
mod_version: 0.3.38+1.20.1
block_id: flowline:energy_pipe
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipe
  - upgrades
---

# Energy Pipe

> [!abstract] In one line
> Flowline FE pipe: no filter; Speed, Stack and Knozy on Extract only.

**Energy Pipe** (`flowline:energy_pipe`) is Flowline's FE-carrying pipe. It is the odd one out for upgrades: it has **no filter**, so its real upgrades are **Speed, Stack and Knozy on an Extract side**; **nothing it accepts on an Insert side has any effect**.

## On this page

- [[#What upgrades it can take]]
- [[#Effects on the Energy Pipe]]
- [[#Recipe]]
- [[#Related]]

## What upgrades it can take

Every side has **6 upgrade slots**. Sides start as Insert; make a side Extract with sneak + right-click using the Flowline Wrench. Right-click the side with an upgrade (or use the six-slot rack in the side's screen) to install it. Each slot holds one upgrade and duplicates are allowed.

| Upgrade | Extract side | Insert side | Counts added per upgrade | Effect on an Energy Pipe |
|---|---|---|---|---|
| **Speed Upgrade** | **Yes** | No | Speed +1 | Start interval −4 ticks (never below 1) |
| **Stack Upgrade** | **Yes** | No | Stack +1 | FE/t from the energy list |
| **Filter Upgrade** | Accepted, **no effect** | Accepted, **no effect** | Filter +1 (unused) | Nothing — Energy Pipe has no filter panel, no rule list and no filter capacity display |
| **Knozy Upgrade** | **Yes** | No | Speed +1, Stack +1, Filter +1 | Works as 1 Speed + 1 Stack; its Filter count has nothing to act on |
| **Dual Upgrade** | No | No | — | **Turned off in this version**; Energy Pipe also fails the mod's filter check, so it would refuse it even if enabled |

Why Filter is listed as accepted-but-useless: `SideUpgrades.accepts` returns true for any Filter Upgrade (`cfg.mode == EXTRACT || upgrade == FILTER`), and it does not check whether the pipe has a filter for that case. `PipeType.ENERGY.hasFilter()` is false (`items`, `fluids` and `chemicals` are all false for `ENERGY`), so the filter panel is hidden, `EnergyTransfer` never reads a filter, and the Filter count only changes an unused capacity number. **Do not put Filter Upgrades in an Energy Pipe** — they take a slot and do nothing (**My inference** from the code path).

So the useful set on an Extract side is **Speed, Stack and Knozy**, up to 6 total. On an Insert side the only accepted upgrade is Filter, which does nothing. Switching Extract → Insert ejects non-Filter upgrades to the player or ground; Filter upgrades stay but remain useless. Breaking the pipe drops everything.

## Effects on the Energy Pipe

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

### Stack — FE per tick

Stack count = Stack Upgrades + Knozy Upgrades. The value is picked from the pack's `amounts.energyAmounts` list. Energy pipes work every tick while they have something to move, like a cable; the configured value is FE per tick.

| Stack count | Energy rate |
|---|---|
| 0 | 32,000 FE/t |
| 1 | 64,000 FE/t |
| 2 | 256,000 FE/t |
| 3 | 1,024,000 FE/t |
| 4 | 2,048,000 FE/t |
| 5 | 4,096,000 FE/t |
| 6 | 16,384,000 FE/t |

### Filter

Energy Pipe has **no filter** — `hasFilter()` is false, so there are no base 9 rules, no +9 per Filter Upgrade, no rule editor and no filter card copy target. Adding Filter or Knozy only increments an unused `filterCount`; there is no effect to list.

### Knozy

One Knozy Upgrade counts as 1 Speed + 1 Stack + 1 Filter. On an Energy Pipe only the Speed and Stack parts do anything, which still makes one Knozy worth a Speed and a Stack in a single slot — six Knozy Upgrades give Speed count 6 (1-tick start) and Stack count 6 (16,384,000 FE/t).

### Dual Upgrade

**Not usable in Project Infinity 0.0.53.3** (disabled by default, recipe gated behind `forge:false`, tooltip says it is turned off, pack sets no JVM property). Energy Pipe is additionally excluded by design: `PipeType.ENERGY.hasFilter()` is false and `SideUpgrades.accepts` refuses `DUAL` when the pipe has no filter; Flowline's own game test asserts *"energy pipe refuses it"*. So there is no circumstance in this version where an Energy Pipe takes a Dual Upgrade.

## Recipe

Shaped, **8× Energy Pipe**:

```
I G I
R C R
I G I
```

`I` = any iron ingot · `G` = any gold ingot · `R` = Redstone · `C` = Block of Redstone.

The pack marks this recipe changed because it uses tag ingredients rather than only `minecraft:iron_ingot` and `minecraft:gold_ingot`; the shape and output match the mod's `flowline:energy_pipe` recipe. Energy Pipe is an ingredient in Universal Pipe (Item + Fluid + Energy Pipe + diamond → 3).

> [!info] Sourced
> `flowline-0.3.38-1.20.1.jar` — Patchouli guide `tools/upgrades.json` and `basics/pipes.json`; decompiled `PipeType.ENERGY` (`hasFilter()` false), `SideUpgrades.accepts` (Filter accepted by the mode test; DUAL refused when no filter), `UpgradeType`, `SideConfig`, `Pacing` (`start`, `energyPerTick`), `EnergyTransfer` (reads no filter), `PipeScreen` (filter hidden when `hasFilter()` is false), `FlowlineConfig`, and game test `DualUpgradeGameTests.dualUpgradeGoesOnlyOnExtractSidesOfFilterablePipes` ("energy pipe refuses it"). Pack values: `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 (`startInterval 25`, `minInterval 1`, `speedReduction 4`, `energyAmounts [32000,64000,256000,1024000,2048000,4096000,16384000]`). Recipe: [ForgeBase — Energy Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/energy_pipe), [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline). Guide mirror: [Upgrades](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades). Not tested in a running game.

## Related

- [[Flowline]] — shared upgrade rules, all upgrade items and the full effect tables
- [[Item Pipe]] · [[Fluid Pipe]] · [[Chemical Pipe]] · [[Universal Pipe]]
- [[Home]]

Back to [[Home]].
