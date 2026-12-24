---
type: block
subtype: pipe
title: Universal Pipe
summary: "Flowline universal pipe: items, fluids and energy on one side-switchable pipe; no chemicals."
keywords:
  - flowline
  - universal pipe
  - item
  - fluid
  - energy
  - upgrades
mod: Flowline
mod_version: 0.3.38+1.20.1
block_id: flowline:universal_pipe
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipe
  - upgrades
---

# Universal Pipe

> [!abstract] In one line
> Flowline universal pipe: items, fluids and energy on one side-switchable pipe; no chemicals.

**Universal Pipe** (`flowline:universal_pipe`) moves **items, fluids and energy at once**. Each side can switch its three channels on and off. It is a filter-capable pipe — for items and fluids, not energy — and on an **Extract** side it accepts **Speed, Stack, Filter and Knozy**; on an **Insert** side it accepts **Filter only**. It does **not** move chemicals.

## On this page

- [[#What upgrades it can take]]
- [[#Effects on the Universal Pipe]]
- [[#Other pipes]]
- [[#Recipe]]
- [[#Related]]

## What upgrades it can take

Every side has **6 upgrade slots**. Sides start as Insert; make a side Extract with sneak + right-click using the Flowline Wrench. Right-click the side with an upgrade (or use the six-slot rack in the side's screen) to install it. Each slot holds one upgrade and duplicates are allowed.

| Upgrade | Extract side | Insert side | Counts added per upgrade | Effect on a Universal Pipe |
|---|---|---|---|---|
| **Speed Upgrade** | **Yes** | No | Speed +1 | Start interval −4 ticks (never below 1), shared by all channels on the side |
| **Stack Upgrade** | **Yes** | No | Stack +1 | Raises every enabled channel's per-operation amount at once: items, fluid and energy |
| **Filter Upgrade** | **Yes** | **Yes** | Filter +1 | +9 filter rule entries; applies to item and fluid channels, not energy |
| **Knozy Upgrade** | **Yes** | No | Speed +1, Stack +1, Filter +1 | All three at once in one slot |
| **Dual Upgrade** | No | No | — | **Turned off in this version** — no side accepts it and it has no recipe |

**One rack serves all three channels.** A Universal Pipe side has one `SideConfig` and one six-slot rack: Speed count, Stack count and Filter count are shared by its item, fluid and energy channels. Channel toggles are separate (items = bit 1, fluids = bit 2, energy = bit 4; all on by default) and do not change what fits in the rack.

Usable Extract-side set: **Speed, Stack, Filter and Knozy**, up to 6 total in any mix. Insert side: **Filter only**, adding 9 insert-filter entries per Filter Upgrade (for the item and fluid channels). Switching Extract → Insert returns non-Filter upgrades to the player or drops them; Filter Upgrades stay. Breaking the pipe drops everything. Curved ends of a Universal Pipe use the same rack and rules.

## Effects on the Universal Pipe

### Speed — starting interval

Pack settings: `startInterval = 25`, `minInterval = 1`, `speedReduction = 4`; working operations shorten the wait by 2 ticks down to 1, empty operations double it up to 100. Because the rack is shared, one Speed count sets the side's starting interval for all enabled channels.

| Speed count (Speed + Knozy) | Starting interval (**My inference**: `max(1, 25 − 4 × count)`) |
|---|---|
| 0 | 25 ticks |
| 1 | 21 ticks |
| 2 | 17 ticks |
| 3 | 13 ticks |
| 4 | 9 ticks |
| 5 | 5 ticks |
| 6 | 1 tick |

### Stack — amount per operation for each channel

Stack count = Stack Upgrades + Knozy Upgrades; the same count indexes the item, fluid and energy lists. Note the energy column for Universal Pipe: the config comment says a Universal Pipe moves the ticks since its last operation at once, so its energy budget is the energy list value multiplied by the elapsed ticks (otherwise energy pipes work every tick).

| Stack count | Items per operation | Fluid per operation (mB) | Energy rate (FE/t) |
|---|---|---|---|
| 0 | 32 | 4,000 | 32,000 |
| 1 | 128 | 8,000 | 64,000 |
| 2 | 512 | 16,000 | 256,000 |
| 3 | 1,024 | 64,000 | 1,024,000 |
| 4 | 4,096 | 128,000 | 2,048,000 |
| 5 | 8,192 | 256,000 | 4,096,000 |
| 6 | 12,800 | 1,024,000 | 16,384,000 |

### Filter — item and fluid rules

Base **9** rules per side, **+9** per Filter or Knozy Upgrade, so **18 / 27 / 36 / 45 / 54 / 63** rules at Filter counts 1–6 (**My inference**: 9 + 9 × count). The same capacity is shared by item and fluid rules: on a Universal Pipe a rule with the fluid flag is a fluid rule (`FilterEntry.isFluidRule` returns true for `PipeType.UNIVERSAL && fluid`), and other entries are item rules. Fluid rules do not filter items and item rules do not filter fluids. Energy has no filter stage, so energy transfers ignore the rules. Allow and Block rules apply on both Extract and Insert sides. The Filter Card copies a side's rules without copying upgrades.

### Knozy

One Knozy Upgrade counts as 1 Speed + 1 Stack + 1 Filter. Six Knozy Upgrades give Speed count 6 (1-tick start), Stack count 6 (items 12,800/op, fluid 1,024,000 mB/op, energy 16,384,000 FE/t) and Filter count 6 (63 rules).

### Dual Upgrade

**Not usable in Project Infinity 0.0.53.3.** Flowline 0.3.38 keeps the item and code path but disables it by default (`UpgradeType.dualEnabled` is false unless JVM property `flowline.dualUpgrade` is set), disables its recipe with `forge:false`, and its tooltip says *"Turned off in this version: no side takes it and an installed one does nothing."* The pack sets no such property and the 0.0.53.3 recipe dump has no recipe for it.

> [!note] If it were enabled
> Universal Pipe is filter-capable (`PipeType.UNIVERSAL.hasFilter()` is true because it moves items and fluids), so an Extract side would accept one Dual Upgrade, letting that side also insert what its filter allows (allowed items or fluids go in, everything else is pulled out; with no rules it only extracts). Flowline's game test asserts a Universal Pipe takes it; it would be refused on Insert sides and a second Dual Upgrade would be refused on the same side.

## Other pipes

Universal Pipe does **not** carry chemicals (`PipeType.UNIVERSAL` has `chemicals = false`); use [[Chemical Pipe]] for Mekanism chemicals. It connects to blocks exposing item, fluid or energy capabilities and to other Universal Pipes.

## Recipe

Shapeless, **3× Universal Pipe**:

- 1× [[Item Pipe]]
- 1× [[Fluid Pipe]]
- 1× [[Energy Pipe]]
- 1× any diamond gem

The pack marks this recipe changed because the diamond uses the gem tag; the ingredients and output match the mod's `flowline:universal_pipe` recipe.

> [!info] Sourced
> `flowline-0.3.38-1.20.1.jar` — Patchouli guide `tools/upgrades.json`, `basics/pipes.json`, `filters/rules.json`, `curved/curved_ends.json`; decompiled `PipeType.UNIVERSAL` (`hasFilter()` true, `hasChannels()` true, `chemicals = false`), `SideConfig` (channels, shared counts), `SideUpgrades.accepts` / `sync`, `UpgradeType`, `Pacing` (`start`, `itemsPerOperation`, `fluidPerOperation`, `energyPerTick`), `FlowlineConfig` (energy comment: universal pipes move the ticks since their last operation at once), `FilterEntry.isFluidRule`, `CompiledFilter`, `PipeBlockEntity`, `PipeBlock`, and game tests in `PipeGameTests` (`universalChannelCanBeSwitchedOff`, `universalFluidRulesOnlyAffectFluids`) and `DualUpgradeGameTests` ("universal pipe takes it"). Pack values: `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 (`startInterval 25`, `minInterval 1`, `speedReduction 4`, `itemAmounts [32,128,512,1024,4096,8192,12800]`, `fluidAmounts [4000,8000,16000,64000,128000,256000,1024000]`, `energyAmounts [32000,64000,256000,1024000,2048000,4096000,16384000]`, `baseFilterSlots 9`, `filterSlotsPerUpgrade 9`). Recipe: [ForgeBase — Universal Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/universal_pipe), [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline). Guide mirror: [Upgrades](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades). Not tested in a running game.

## Related

- [[Flowline]] — shared upgrade rules, all upgrade items and the full effect tables
- [[Item Pipe]] · [[Fluid Pipe]] · [[Energy Pipe]] · [[Chemical Pipe]]
- [[Home]]

Back to [[Home]].
