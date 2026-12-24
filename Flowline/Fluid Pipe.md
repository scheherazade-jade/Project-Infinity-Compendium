---
type: block
subtype: pipe
title: Fluid Pipe
summary: "Flowline fluid pipe: fluid filter rules and upgrades per side."
keywords:
  - flowline
  - fluid pipe
  - filter
  - upgrades
mod: Flowline
mod_version: 0.3.38+1.20.1
block_id: flowline:fluid_pipe
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipe
  - upgrades
---

# Fluid Pipe

> [!abstract] In one line
> Flowline fluid pipe: fluid filter rules and upgrades per side.

**Fluid Pipe** (`flowline:fluid_pipe`) is Flowline's fluid-carrying pipe. It is a filter-capable pipe whose filter rules are fluid rules: on an **Extract** side it accepts **Speed, Stack, Filter and Knozy**, and on an **Insert** side it accepts **Filter only**.

## On this page

- [[#What upgrades it can take]]
- [[#Effects on the Fluid Pipe]]
- [[#Recipe]]
- [[#Related]]

## What upgrades it can take

Every side has **6 upgrade slots**. Sides start as Insert; make a side Extract with sneak + right-click using the Flowline Wrench. Right-click the side with an upgrade (or use the six-slot rack in the side's screen) to install it. Each slot holds one upgrade and duplicates are allowed.

| Upgrade | Extract side | Insert side | Counts added per upgrade | Effect on a Fluid Pipe |
|---|---|---|---|---|
| **Speed Upgrade** | **Yes** | No | Speed +1 | Start interval −4 ticks (never below 1) |
| **Stack Upgrade** | **Yes** | No | Stack +1 | Fluid millibuckets per operation from the fluid list |
| **Filter Upgrade** | **Yes** | **Yes** | Filter +1 | +9 fluid filter rule entries |
| **Knozy Upgrade** | **Yes** | No | Speed +1, Stack +1, Filter +1 | All three at once in one slot |
| **Dual Upgrade** | No | No | — | **Turned off in this version** — no side accepts it and it has no recipe |

Usable Extract-side set: **Speed, Stack, Filter and Knozy**, up to 6 total in any mix. Insert side: **Filter only**, adding 9 fluid insert-filter entries per Filter Upgrade. Switching Extract → Insert returns non-Filter upgrades to the player or drops them; Filter Upgrades stay. Breaking the pipe drops everything.

## Effects on the Fluid Pipe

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

### Stack — fluid per operation

Stack count = Stack Upgrades + Knozy Upgrades. The value is picked from the pack's `amounts.fluidAmounts` list; 1,000 mB = 1 bucket.

| Stack count | Fluid per operation |
|---|---|
| 0 | 4,000 mB (4 buckets) |
| 1 | 8,000 mB (8 buckets) |
| 2 | 16,000 mB (16 buckets) |
| 3 | 64,000 mB (64 buckets) |
| 4 | 128,000 mB (128 buckets) |
| 5 | 256,000 mB (256 buckets) |
| 6 | 1,024,000 mB (1,024 buckets) |

The bucket equivalents are **My inference** (mB ÷ 1,000).

### Filter — fluid rules

Base **9** rules per side, **+9** per Filter or Knozy Upgrade, so **18 / 27 / 36 / 45 / 54 / 63** rules at Filter counts 1–6 (**My inference**: 9 + 9 × count). On a Fluid Pipe every entry is a fluid rule (`FilterEntry.isFluidRule` is true for `PipeType.FLUID`). Allow and Block rules apply on both Extract and Insert sides. The Filter Card copies a side's rules without copying upgrades.

### Knozy

One Knozy Upgrade counts as 1 Speed + 1 Stack + 1 Filter. Six Knozy Upgrades give Speed count 6 (1-tick start), Stack count 6 (1,024,000 mB/op) and Filter count 6 (63 rules).

### Dual Upgrade

**Not usable in Project Infinity 0.0.53.3.** Flowline 0.3.38 keeps the item and code path but disables it by default (`UpgradeType.dualEnabled` is false unless JVM property `flowline.dualUpgrade` is set), disables its recipe with `forge:false`, and its tooltip says *"Turned off in this version: no side takes it and an installed one does nothing."* The pack sets no such property and the 0.0.53.3 recipe dump has no recipe for it.

> [!note] If it were enabled
> Fluid Pipe is filter-capable (`PipeType.FLUID.hasFilter()` is true), so an Extract side would accept one Dual Upgrade, letting that side also insert what its filter allows (matching fluid goes in, everything else is pulled out; with no rules it only extracts). It would be refused on Insert sides and a second Dual Upgrade would be refused on the same side.

## Recipe

Shaped, **8× Fluid Pipe**:

```
I G I
R C R
I G I
```

`I` = any iron ingot · `G` = any gold ingot · `R` = Redstone · `C` = Bucket.

The pack marks this recipe changed because it uses tag ingredients rather than only `minecraft:iron_ingot` and `minecraft:gold_ingot`; the shape and output match the mod's `flowline:fluid_pipe` recipe. Fluid Pipe is an ingredient in Universal Pipe (Item + Fluid + Energy Pipe + diamond → 3).

> [!info] Sourced
> `flowline-0.3.38-1.20.1.jar` — Patchouli guide `tools/upgrades.json` and `basics/pipes.json`; decompiled `SideUpgrades.accepts` / `sync`, `UpgradeType`, `PipeType.FLUID` (`hasFilter()` true, `filtersFluids()` true), `SideConfig` (`UPGRADE_SLOTS = 6`, `filterCapacity`), `Pacing` (`start`, `fluidPerOperation`), `FlowlineConfig`, `PipeBlockEntity`, `PipeBlock`, `FilterEntry.isFluidRule`. Pack values: `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 (`startInterval 25`, `minInterval 1`, `speedReduction 4`, `fluidAmounts [4000,8000,16000,64000,128000,256000,1024000]`, `baseFilterSlots 9`, `filterSlotsPerUpgrade 9`). Recipe: [ForgeBase — Fluid Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/fluid_pipe), [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline). Guide mirror: [Upgrades](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades). Not tested in a running game.

## Related

- [[Flowline]] — shared upgrade rules, all upgrade items and the full effect tables
- [[Item Pipe]] · [[Energy Pipe]] · [[Chemical Pipe]] · [[Universal Pipe]]
- [[Home]]

Back to [[Home]].
