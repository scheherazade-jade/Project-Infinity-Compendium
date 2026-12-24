---
type: mod
title: Flowline
summary: "Flowline 0.3.38+1.20.1 overview: item, fluid, energy, chemical and universal pipes, filters and upgrades."
keywords:
  - flowline
  - pipes
  - item pipe
  - fluid pipe
  - energy pipe
  - upgrades
  - knozyy
  - mod
mod: Flowline
mod_version: 0.3.38+1.20.1
mod_id: flowline
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipes
  - upgrades
---

# Flowline

> [!abstract] In one line
> Flowline 0.3.38+1.20.1 overview: item, fluid, energy, chemical and universal pipes, filters and upgrades.

**Flowline** (`flowline`, **0.3.38+1.20.1** in Project Infinity 0.1, by Knozyy) is the pack's configurable pipe mod: item, fluid, energy, chemical and universal pipes with per-side filters, distribution modes and upgrades. It has five pipe types, and every one of them accepts upgrades on the same general terms — the differences are which rules a side can filter and what each upgrade raises.

## On this page

- [[#The five pipe types]]
- [[#Shared upgrade rules]]
- [[#The upgrade items]]
- [[#Recipes in Project Infinity 0.0.53.3]]
- [[#Sources]]
- [[#Related]]

## The five pipe types

| Pipe | Block id | Moves | Filter rules | Upgrades on an Extract side | Upgrades on an Insert side |
|---|---|---|---|---|---|
| [[Item Pipe]] | `flowline:item_pipe` | Items | Yes — item rules | Speed, Stack, Filter, Knozy | Filter only |
| [[Fluid Pipe]] | `flowline:fluid_pipe` | Fluids | Yes — fluid rules | Speed, Stack, Filter, Knozy | Filter only |
| [[Energy Pipe]] | `flowline:energy_pipe` | Energy (FE) | **No** filter | Speed, Stack, Knozy (Filter is accepted but does nothing) | Filter is accepted but does nothing |
| [[Chemical Pipe]] | `flowline:chemical_pipe` | Mekanism chemicals | Yes — chemical rules | Speed, Stack, Filter, Knozy | Filter only |
| [[Universal Pipe]] | `flowline:universal_pipe` | Items, fluids and energy (not chemicals) | Yes — item and fluid rules | Speed, Stack, Filter, Knozy | Filter only |

**The Dual Upgrade is not available in this version.** It has no recipe, the mod's default is off, the tooltip says it is turned off, and no side accepts it. See [Dual Upgrade](#dual-upgrade) below.

## Shared upgrade rules

- **Six upgrade slots per side.** A pipe has six faces and each face has its own six-slot rack — a block pipe therefore has 36 upgrade slots in total, not 6. Each slot holds one upgrade; duplicates are allowed (the disabled Dual Upgrade is the only one limited to one).
- **Extract sides take the real upgrades; Insert sides take Filter only.** Every side starts as **Insert**. Sneak + right-click a side with the **Flowline Wrench** to make it **Extract**; the wrench cycles Insert → Extract → disconnected. Speed, Stack and Knozy are refused on Insert sides. Filter is accepted on both.
- **Installing:** right-click the pipe side connected to a block with the upgrade item, or put the upgrade in the side's six-slot rack in its screen (right-click the side with a non-tool item). Clicking the upgrade onto a pipe-to-pipe face does nothing — the side must lead to a block.
- **Switching Extract → Insert ejects non-Filter upgrades.** When a side is switched from Extract back to Insert, every Speed, Stack, Knozy or Dual Upgrade in that side's rack is returned to the player or dropped; Filter Upgrades stay. Breaking a pipe drops every upgrade.
- **Curved pipe ends use the same rules.** A curved end anchored to a chest, tank or machine is a pipe side with the same screen and a six-slot upgrade rack, and accepts upgrades by the same `SideUpgrades.accepts` test as a block pipe side.
- **Universal pipe racks are shared across its channels.** A Universal Pipe side has one `SideConfig` and one rack; its items, fluids and energy channels share the same Speed/Stack/Filter counts. Energy has no filter, so Universal filter rules only affect its item and fluid channels.
- **Energy Pipe has no filter at all.** `PipeType.ENERGY.hasFilter()` is false: no filter panel, no rule list, no capacity. Filter Upgrades placed there are accepted by the slot check but change nothing.

## The upgrade items

| Upgrade | Item id | Counts as | Where it fits | Craft |
|---|---|---|---|---|
| **Speed Upgrade** | `flowline:speed_upgrade` | 1 Speed | Extract sides only | 4 gold ingots, 2 Sugar, 2 Redstone, 1 Clock |
| **Stack Upgrade** | `flowline:stack_upgrade` | 1 Stack | Extract sides only | 4 iron ingots, 2 Redstone, 2 Chests, 1 Diamond |
| **Filter Upgrade** | `flowline:filter_upgrade` | 1 Filter | Extract **and** Insert sides | 4 iron ingots, 4 Paper, 1 Comparator |
| **Knozy Upgrade** | `flowline:knozy_upgrade` | 1 Speed + 1 Stack + 1 Filter | Extract sides only | Shapeless: Speed + Stack + Filter + Netherite Ingot |
| **Dual Upgrade** | `flowline:dual_upgrade` | — | **Nowhere in this version** | None (recipe disabled) |

**Knozy is three upgrades in one slot.** Each Knozy adds 1 to the Speed count, 1 to the Stack count and 1 to the Filter count. It is accepted on Extract sides of every pipe type; on an Energy Pipe its Filter count has nothing to act on, leaving it as a 1 Speed + 1 Stack chip.

### What each count does

- **Speed count** lowers the side's **start interval** by **4 ticks** per Speed or Knozy, never below **1 tick**.
- **Stack count** picks the side's per-operation amount from the config list — items, fluids, energy and chemicals each have their own list.
- **Filter count** adds **9 filter entries** per Filter or Knozy, on top of the side's **9** base entries.
- On an Insert side, **Filter** entries filter outgoing items into that block (the "insert filter"); Speed, Stack and Knozy have no meaning there.

### Speed — starting interval

Pack settings: `startInterval = 25`, `minInterval = 1`, `speedReduction = 4` (`defaultconfigs/flowline-server.toml`). Alongside that, each operation that moves something shortens the current wait by `accelerationStep = 2` ticks down to 1, and each operation that moves nothing doubles it (`idleBackoffFactor = 2.0`) up to `maxIdleInterval = 100`. Speed therefore shortens the wait a side starts at and returns to after idling; a side that keeps working accelerates to 1 tick with or without Speed upgrades.

| Speed count (Speed + Knozy) | Starting interval (**My inference**: `max(1, 25 − 4 × count)`) |
|---|---|
| 0 | 25 ticks |
| 1 | 21 ticks |
| 2 | 17 ticks |
| 3 | 13 ticks |
| 4 | 9 ticks |
| 5 | 5 ticks |
| 6 | 1 tick |

> [!warning] Guide text vs pack config
> Flowline's in-game guide's *Pacing* page says an Extract side starts at **30 ticks** and accelerates down to **5 ticks**. That matches the mod's own code defaults (`startInterval 30`, `minInterval 5`). Project Infinity 0.0.53.3 ships **25** and **1** in `defaultconfigs/flowline-server.toml`, and also lowers the item per-operation list. Follow the pack values in the tables here; check the world's `serverconfig/flowline-server.toml` if a world predates the pack update.

### Stack — amount per operation

The Stack count (number of Stack Upgrades + number of Knozy Upgrades) indexes these pack lists; entry 0 is used with no Stack upgrades and the last entry is reused for any higher count (**My inference** from `Pacing.pick`; six slots cap the count at 6 anyway).

| Stack count | Items per operation | Fluid per operation (mB) | Energy (FE/t) | Chemical per operation (mB) |
|---|---|---|---|---|
| 0 | 32 | 4,000 | 32,000 | 8,000 |
| 1 | 128 | 8,000 | 64,000 | 16,000 |
| 2 | 512 | 16,000 | 256,000 | 64,000 |
| 3 | 1,024 | 64,000 | 1,024,000 | 128,000 |
| 4 | 4,096 | 128,000 | 2,048,000 | 256,000 |
| 5 | 8,192 | 256,000 | 4,096,000 | 512,000 |
| 6 | 12,800 | 1,024,000 | 16,384,000 | 1,024,000 |

1,000 mB = 1 bucket, so the top fluid figure is 1,024 buckets per operation (**My inference**).

### Filter — rule entries

Pack settings: `baseFilterSlots = 9`, `filterSlotsPerUpgrade = 9`. Capacity = 9 + 9 × (Filter + Knozy count).

| Filter count (Filter + Knozy) | Rule entries |
|---|---|
| 0 | 9 |
| 1 | 18 |
| 2 | 27 |
| 3 | 36 |
| 4 | 45 |
| 5 | 54 |
| 6 | 63 |

Rules work as an allow list and a block list: a stack matching any **Block** rule never passes; if there are **Allow** rules it must match one; with only Block rules everything else passes. On Item, Fluid, Chemical and Universal pipes the filter capacity is per side; on Universal pipes item and fluid rules share the same capacity and do not affect energy. The **Filter Card** (`flowline:filter_card`) copies a side's rules (sneak + right-click to copy, right-click another side to paste, sneak + use in air to clear); it copies only rules, never upgrades, mode or settings.

### Dual Upgrade

The **Dual Upgrade** (`flowline:dual_upgrade`) exists as an item and has a tooltip, but is **disabled in Flowline 0.3.38**: its recipe is gated behind `forge:false`, `UpgradeType.DUAL.enabled()` is false unless the JVM system property `flowline.dualUpgrade` is set, its tooltip reads *"Turned off in this version: no side takes it and an installed one does nothing"*, and the pack sets no such property. **No pipe in Project Infinity 0.0.53.3 accepts it and it has no crafting recipe.**

The code's disabled feature, for reference: a Dual Upgrade on an Extract side of a filter-capable pipe (Item, Fluid, Chemical or Universal) would let that side also insert what its filter allows — allowed items go in, everything else is pulled out, and with no rules it only extracts. It is refused on Insert sides, on Energy Pipes (no filter), and a second Dual Upgrade is refused on the same side. See [[Item Pipe]] for its effect on the pipe you asked about.

## Recipes in Project Infinity 0.0.53.3

The pack marks 10 Flowline recipes as changed: it uses ingredient tags — **any iron ingot**, **any gold ingot**, **any diamond gem**, **any netherite ingot** — in the same shapes the mod ships. Filter Card and Guide Book are the mod recipes unchanged. ForgeBase's 0.0.53.3 recipe pages give:

| Result | Method | Ingredients |
|---|---|---|
| Item Pipe ×8 | Shaped `I G I / R C R / I G I` | 4 any iron ingot, 2 any gold ingot, 2 Redstone, 1 Hopper |
| Fluid Pipe ×8 | Shaped `I G I / R C R / I G I` | 4 any iron ingot, 2 any gold ingot, 2 Redstone, 1 Bucket |
| Energy Pipe ×8 | Shaped `I G I / R C R / I G I` | 4 any iron ingot, 2 any gold ingot, 2 Redstone, 1 Block of Redstone |
| Chemical Pipe ×8 | Shaped `I G I / R C R / I G I` | 4 any iron ingot, 2 any gold ingot, 2 Redstone, 1 Basic Pressurized Tube (Mekanism) |
| Universal Pipe ×3 | Shapeless | 1 Item Pipe, 1 Fluid Pipe, 1 Energy Pipe, 1 any diamond gem |
| Speed Upgrade | Shaped `G S G / R C R / G S G` | 4 any gold ingot, 2 Sugar, 2 Redstone, 1 Clock |
| Stack Upgrade | Shaped `I R I / C D C / I R I` | 4 any iron ingot, 2 Redstone, 2 Chests, 1 any diamond gem |
| Filter Upgrade | Shaped `I P I / P C P / I P I` | 4 any iron ingot, 4 Paper, 1 Comparator |
| Knozy Upgrade | Shapeless | 1 Speed Upgrade, 1 Stack Upgrade, 1 Filter Upgrade, 1 any netherite ingot |
| Dual Upgrade | — | **No recipe in 0.0.53.3** (mod recipe disabled with `forge:false`) |
| Flowline Wrench | Shaped `I _ I / _ S _ / _ S _` | 2 any iron ingot, 2 Stick |
| Filter Card | Shaped `P R P / P H P / P P P` | 7 Paper, 1 Redstone, 1 Hopper |

`_` in the Wrench shape marks an empty slot. Rows marked "Shaped" read left-to-right, top-to-bottom.

## Sources

> [!info] Sourced
> Primary source is the mod jar shipped by the pack: `flowline-0.3.38-1.20.1.jar` (CurseForge project 1718165, file 10129425, MIT). Its Patchouli guide (`data/flowline/patchouli_books/guide/en_us/entries/tools/upgrades.json`, `basics/pipes.json`, `filters/rules.json`, `sides/pacing.json`, `curved/curved_ends.json`) and the decompiled classes `UpgradeType`, `UpgradeItem`, `SideUpgrades`, `PipeType`, `SideConfig`, `Pacing`, `PipeBlockEntity`, `PipeBlock`, `PipeMenu`, `CurvedEnd`, `FilterEntry`, `CompiledFilter`, `FlowlineConfig`, `EnergyTransfer`, `ItemTransfer` and `FluidTransfer` supply the slot counts, acceptance tests, effect maths and Dual Upgrade state. Pack values come from `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 and the instance's `config/flowline-client.toml`; the pack's recipe dump (via ForgeBase) gives the tag-based recipes. Flowline has no public source repository; the [CurseForge page](https://www.curseforge.com/minecraft/mc-mods/flowline) is the project page and the [PiglinMine guide mirror](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades) reproduces the in-game guide. Nothing here was measured in a running world.
>
> - [ForgeBase — Flowline](https://forgebase.johnhalls.com/projectinfinity/mods/flowline) (0.0.53.3 ships 0.3.38+1.20.1; 10 recipes changed; pack config list)
> - [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline) and item pages: [Item Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/item_pipe), [Fluid Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/fluid_pipe), [Energy Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/energy_pipe), [Chemical Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/chemical_pipe), [Universal Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/universal_pipe), [Speed Upgrade](https://forgebase.johnhalls.com/projectinfinity/items/flowline/speed_upgrade), [Stack Upgrade](https://forgebase.johnhalls.com/projectinfinity/items/flowline/stack_upgrade), [Filter Upgrade](https://forgebase.johnhalls.com/projectinfinity/items/flowline/filter_upgrade), [Knozy Upgrade](https://forgebase.johnhalls.com/projectinfinity/items/flowline/knozy_upgrade), [Dual Upgrade](https://forgebase.johnhalls.com/projectinfinity/items/flowline/dual_upgrade)
> - [Project Infinity 0.1 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) — `overrides/defaultconfigs/flowline-server.toml`, `overrides/config/flowline-client.toml`
> - Full source list: [[Sources]]

## Related

- [[Item Pipe]] · [[Fluid Pipe]] · [[Energy Pipe]] · [[Chemical Pipe]] · [[Universal Pipe]]
- [[Alchemical Reaction Chamber]] — the pack machine with worked Flowline item-pipe feeding and extraction examples
- [[Home]]

Back to [[Home]].
