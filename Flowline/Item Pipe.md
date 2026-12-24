---
type: block
subtype: pipe
title: Item Pipe
summary: "Flowline item pipe: filter-capable; all working upgrades on Extract, Filter only on Insert."
keywords:
  - flowline
  - item pipe
  - filter
  - upgrades
mod: Flowline
mod_version: 0.3.38+1.20.1
block_id: flowline:item_pipe
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-19
tags:
  - mod/flowline
  - pipe
  - upgrades
---

# Item Pipe

> [!abstract] In one line
> Flowline item pipe: filter-capable; all working upgrades on Extract, Filter only on Insert.

**Item Pipe** (`flowline:item_pipe`) is Flowline's item-carrying pipe. It is a filter-capable pipe: it accepts all of the working upgrades on an **Extract** side and **Filter Upgrades only** on an **Insert** side.

## On this page

- [[#What upgrades it can take]]
- [[#Effects on the Item Pipe]]
- [[#Recipe]]
- [[#Related]]

## What upgrades it can take

Every side has **6 upgrade slots**. Sides start as Insert; make a side Extract with sneak + right-click using the Flowline Wrench. Right-click the side with an upgrade (or use the six-slot rack in the side's screen) to install it. Each slot holds one upgrade and duplicates are allowed.

| Upgrade | Extract side | Insert side | Counts added per upgrade | Effect on an Item Pipe |
|---|---|---|---|---|
| **Speed Upgrade** | **Yes** | No | Speed +1 | Start interval −4 ticks (never below 1) |
| **Stack Upgrade** | **Yes** | No | Stack +1 | Items per operation from the item list |
| **Filter Upgrade** | **Yes** | **Yes** | Filter +1 | +9 filter rule entries |
| **Knozy Upgrade** | **Yes** | No | Speed +1, Stack +1, Filter +1 | All three at once in one slot |
| **Dual Upgrade** | No | No | — | **Turned off in this version** — no side accepts it and it has no recipe |

That makes the usable set on an Extract side **Speed, Stack, Filter and Knozy**, up to 6 total in any mix. On an Insert side the only accepted upgrade is **Filter**, which adds 9 insert-filter entries per Filter Upgrade. If a side is switched from Extract back to Insert, its non-Filter upgrades pop out into the player's inventory or drop; Filter Upgrades stay. Breaking the pipe drops everything.

## Effects on the Item Pipe

### Speed — starting interval

Pack settings: `startInterval = 25`, `minInterval = 1`, `speedReduction = 4`; working operations also shorten the wait by 2 ticks down to 1, and empty operations double it up to 100.

| Speed count (Speed + Knozy) | Starting interval (**My inference**: `max(1, 25 − 4 × count)`) |
|---|---|
| 0 | 25 ticks |
| 1 | 21 ticks |
| 2 | 17 ticks |
| 3 | 13 ticks |
| 4 | 9 ticks |
| 5 | 5 ticks |
| 6 | 1 tick |

### Stack — items per operation

Stack count = Stack Upgrades + Knozy Upgrades. The value is picked from the pack's `amounts.itemAmounts` list:

| Stack count | Items per operation |
|---|---|
| 0 | 32 |
| 1 | 128 |
| 2 | 512 |
| 3 | 1,024 |
| 4 | 4,096 |
| 5 | 8,192 |
| 6 | 12,800 |

### Filter — item rules

Base **9** rules per side, **+9** per Filter or Knozy Upgrade, so **18 / 27 / 36 / 45 / 54 / 63** rules at Filter counts 1–6 (**My inference**: 9 + 9 × count). Item rules can match item id, tags, NBT, mod, name pattern and durability; an Allow/Block list applies on both Extract and Insert sides. The Filter Card copies a side's rules without copying the upgrades themselves.

### Knozy

One Knozy Upgrade counts as 1 Speed + 1 Stack + 1 Filter at the same time. Six Knozy Upgrades in the six slots would give Speed count 6 (1-tick start), Stack count 6 (12,800 items/op) and Filter count 6 (63 rules).

### Dual Upgrade

The Dual Upgrade is **not usable in Project Infinity 0.0.53.3**. Flowline 0.3.38 has the item and its code path, but it is disabled by default (`UpgradeType.dualEnabled` is false unless the JVM property `flowline.dualUpgrade` is set), its recipe is disabled with `forge:false`, and the tooltip says *"Turned off in this version: no side takes it and an installed one does nothing."* The pack sets no such property. No recipe exists in the 0.0.53.3 recipe dump.

> [!note] If it were enabled
> Item Pipe is a filter-capable pipe (`PipeType.ITEM.hasFilter()` is true), so an Extract side would accept one Dual Upgrade. It would let that side also insert what its filter allows — matching items go into the block, everything else is pulled out, and with no rules it only extracts. It would be refused on Insert sides, a second Dual Upgrade would be refused on the same side, and it would still share the six slots with the other upgrades. This is code reading, not a working feature in this pack.

## Recipe

Shaped, **8× Item Pipe**:

```
I G I
R C R
I G I
```

`I` = any iron ingot · `G` = any gold ingot · `R` = Redstone · `C` = Hopper.

The pack marks this recipe changed because it uses the tag ingredients rather than only `minecraft:iron_ingot` and `minecraft:gold_ingot`; the shape and output match the mod's `flowline:item_pipe` recipe. Item Pipe is also the ingredient in the Guide Book recipe (Book + Item Pipe) and in Universal Pipe (Item + Fluid + Energy Pipe + diamond → 3).

> [!info] Sourced
> `flowline-0.3.38-1.20.1.jar` — Patchouli guide `tools/upgrades.json` ("Six upgrade slots per side… Insert sides only take Filter upgrades"), `basics/pipes.json`, `filters/rules.json`; decompiled `SideUpgrades.accepts` (Extract or Filter); `SideUpgrades.sync` (counts); `UpgradeType` (KNOZY = 1/1/1, DUAL disabled by default); `PipeType.ITEM` (`hasFilter()` true); `SideConfig` (`UPGRADE_SLOTS = 6`, `filterCapacity`); `Pacing` (`start`, `itemsPerOperation`); `FlowlineConfig`; `PipeBlockEntity` (slot layout, drops) and `PipeBlock` (mode change ejects non-Filter upgrades). Pack values: `overrides/defaultconfigs/flowline-server.toml` in Project Infinity 0.0.53.3 (`startInterval 25`, `minInterval 1`, `speedReduction 4`, `itemAmounts [32,128,512,1024,4096,8192,12800]`, `baseFilterSlots 9`, `filterSlotsPerUpgrade 9`). Recipe and tag change: [ForgeBase — Item Pipe](https://forgebase.johnhalls.com/projectinfinity/items/flowline/item_pipe), [ForgeBase — Flowline recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/flowline). Guide mirror: [Upgrades](https://piglinmine.com/mod/flowline/book/flowline/guide/tools/upgrades). Not tested in a running game.

## Related

- [[Flowline]] — shared upgrade rules, all upgrade items and the full effect tables
- [[Fluid Pipe]] · [[Energy Pipe]] · [[Chemical Pipe]] · [[Universal Pipe]]
- [[Alchemical Reaction Chamber]] — worked Item Pipe feeding and extraction examples on a real machine
- [[Home]]

Back to [[Home]].
