---
type: reference
title: Phantomfaces
summary: "Phantom Itemface, Liquiface, Energyface, Redstoneface, Placer and Breaker, binding and Range Boosters."
keywords:
  - phantomface
  - phantom connector
  - remote access
  - range booster
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - automation
  - phantomface
---

# Phantomfaces

> [!abstract] In one line
> Phantom Itemface, Liquiface, Energyface, Redstoneface, Placer and Breaker, binding and Range Boosters.

A **Phantomface** is a remote-access block. You bind it to another block with a **Phantom Connector**, and from then on it acts as a remote copy of that block's inventory, fluid handler, energy capability or redstone signal — or, for the Placer and Breaker, operates on the bound block directly. It is how this mod reaches chests, tanks, cables and machines that are not adjacent to a pipe.

| Block | Id | What it exposes / does | Default range |
|---|---|---|---:|
| **Phantom Itemface** | `actuallyadditions:phantom_itemface` | Proxies the bound block's item handler | 16 |
| **Phantom Liquiface** | `actuallyadditions:phantom_liquiface` | Proxies the bound block's fluid handler | 16 |
| **Phantom Energyface** | `actuallyadditions:phantom_energyface` | Proxies the bound block's FE capability | 16 |
| **Phantom Redstoneface** | `actuallyadditions:phantom_redstoneface` | Outputs the bound block's weak/strong redstone signal on all six sides | 16 |
| **Phantom Breaker** | `actuallyadditions:phantom_breaker` | Breaks the bound block, loot into its 9 slots | 3 |
| **Phantom Placer** | `actuallyadditions:phantom_placer` | Uses its items on the bound block from a chosen side | 3 |
| **Range Booster** | `actuallyadditions:phantom_booster` | Placed directly above a Phantomface/Placer/Breaker; doubles range per booster (max 3) | — |

Range is checked as **distance² ≤ range²**, so a Phantomface at exactly 16 blocks works; with 1, 2 and 3 Range Boosters stacked directly on top of it the range is 32, 64 and 128 blocks for the faces, and 6, 12 and 24 for the Placer/Breaker.

> [!info] Sourced
> [`TileEntityPhantomface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomface.java) (`RANGE = 16`, `upgradeRange` loops i = 0..2 over blocks at `pos.above(1 + i)` and doubles while they are `PHANTOM_BOOSTER`, `isBoundThingInRange` uses `distSqr <= range * range`), [`TileEntityPhantomPlacer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomPlacer.java) (`RANGE = 3`); `ActuallyBlocks.java` registrations.

## On this page

- [[#Binding with the Phantom Connector]]
- [[#The four faces]]
- [[#Phantom Breaker and Phantom Placer]]
- [[#Range Booster]]
- [[#Recipes quick reference]]
- [[#Sources]]
- [[#Related]]

## Binding with the Phantom Connector

1. Craft a **Phantom Connector**: shaped `Y E / E Y / S _` — 2 Ender Eye (Y), 2 any Ender Pearl (E), 1 stick (S). Rows read top-to-bottom; `_` is empty.
2. Right-click the block you want to access with the connector. It stores the block's position and dimension and prints *"<Block stored to this Connector!>"*.
3. Right-click the Phantomface with the connector. If the stored block is in the **same dimension**, the face binds to it and the connector clears.
4. If the bound block is out of range, in an unloaded chunk, the wrong type, or itself a Phantomface, the connection reports as obstructed; use the HUD/tooltip to see the stored block's coordinates and distance. The binding is cleared if the bound block turns into a Phantom Tile or matches the Phantomface's own position.

The connector also serves the **Laser Wrench** (stored relay position) and the **Player Probe** uses the same NBT keys, but the Phantom Connector only connects Phantomface blocks.

> [!info] Sourced
> [`ItemPhantomConnector.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemPhantomConnector.java) (`storeConnection`, `getStoredPosition`, `getStoredWorld`, `useOn` binds only when `tile instanceof IPhantomTile` and same dimension; clears on clear-storage recipes), `TileEntityPhantomface.hasBoundPosition`, `isCapabilitySupported`, tooltip strings `tooltip.actuallyadditions.phantom.*` in `en_us.json`; recipe `phantom_connector.json`.

## The four faces

### Phantom Itemface (`phantom_itemface`)

- Exposes the bound block's **item handler capability** to any block touching the Itemface, exactly as if the bound container were adjacent. `isCapabilitySupported` is true only for `ForgeCapabilities.ITEM_HANDLER`.
- `isBoundThingInRange` additionally checks that the bound block has an item handler on some side; an empty or wrong block disables it.
- Crafting: shaped `_ C _ / M E M / _ A _` — 1 chest (C), 2 Phantom Membrane (M), 1 Ender Casing (E), 1 Advanced Coil (A).

### Phantom Liquiface (`phantom_liquiface`)

- Proxies the bound block's **fluid handler capability** (tanks, pipes, machines with fluid capabilities).
- Also implements fluid sharing (`getMaxFluidAmountToSplitShare = Integer.MAX_VALUE`, `doesShareFluid = true`): it can push fluid from the bound handler to adjacent fluid handlers through the face's own sharing code.
- Crafting: shaped `B I B` — 2 buckets (B), 1 Phantom Itemface (I).

### Phantom Energyface (`phantom_energyface`)

- Proxies the bound block's **FE capability**. `isBoundThingInRange` checks for an energy capability on the bound block (and rejects a bound `TileEntityLaserRelayEnergy`).
- Implements energy sharing (`getEnergyToSplitShare = Integer.MAX_VALUE`, `doesShareEnergy = true`): it can push energy from the bound storage to adjacent energy receivers through the face.
- Crafting: shaped `_ R _ / R I R / _ R _` — 4 Empowered Restonia Crystal (R), 1 Phantom Itemface (I).

### Phantom Redstoneface (`phantom_redstoneface`)

- Every server tick it copies the bound block state's **weak signal** and **direct (strong) signal** for each of the six directions into its own output signal, so a redstone circuit at the Phantomface sees the bound block's signal.
- It has no item/fluid/energy capability; it is a redstone source (`isSignalSource`, `getSignal`, `getDirectSignal`).
- Crafting: shaped `D R D / R I R / D R D` — 4 redstone dust (D), 4 Empowered Restonia Crystal (R), 1 Phantom Itemface (I).

> [!info] Sourced
> [`TileEntityPhantomItemface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomItemface.java), [`TileEntityPhantomLiquiface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomLiquiface.java), [`TileEntityPhantomEnergyface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomEnergyface.java), [`TileEntityPhantomRedstoneface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomRedstoneface.java), `TileEntityPhantomface.getCapability` and `getComparatorStrength`; `BlockPhantom.java`; recipes named above.

## Phantom Breaker and Phantom Placer

Both are **bound block operators**: bind them with the Phantom Connector to the block you want to work on. They have **9 inventory slots**, **no energy** requirement, and a **~31-tick** cycle (the 30-tick timer plus the reload tick).

- **Phantom Breaker** (`phantom_breaker`): when bound and in range, breaks the bound block (if its destroy speed is ≥ 0), collects its drops into its 9 slots if they fit, and sets the block to air. It does not use a tool from its inventory. Crafting: shapeless **1 Auto-Breaker + 1 Phantom Itemface**.
- **Phantom Placer** (`phantom_placer`): takes the first filled slot among its 9 slots and uses it on the bound block **from the side selected in its GUI** (0–5 = UP/DOWN/NORTH/EAST/SOUTH/WEST). Crafting: shapeless **1 Auto-Placer + 1 Phantom Itemface**. Its default binding range is 3 blocks (doubled by Range Boosters above it to 6/12/24).
- Both respect redstone: they do nothing when redstone-powered unless in pulse mode, and fire once per pulse in pulse mode.

> [!info] Sourced
> [`TileEntityPhantomPlacer.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomPlacer.java) (`RANGE = 3`, 9 slots, `currentTime = 30`, `doWork()` breaks the bound block with `Block.getDrops` or `WorldUtil.useItemAtSide` on the configured `side`), [`TileEntityPhantomBreaker.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityPhantomBreaker.java) (`isBreaker = true`, 9 slots); recipes `phantom_breaker.json`, `phantom_placer.json`, `phantom_booster.json`; `BlockPhantom.shouldDropInventory` returns true for PLACER/BREAKER; ~31 ticks is 30-tick timer + reload (**My inference**).

## Range Booster

- Block id `actuallyadditions:phantom_booster`, crafting shaped `R D R / D C D / R D R` — 4 Restonia Crystal (R), 4 Diamatine Crystal (D), 1 Ender Casing (C).
- Place it **directly above** the Phantomface, Phantom Placer or Phantom Breaker. `upgradeRange` checks `pos.above(1)`, `above(2)`, `above(3)`: each Range Booster doubles the range, and the first non-booster stops the loop. Three boosters = ×8. Four or more has no further effect.
- The same formula is used by the Vertical Digger and Player Interface (they have their own base ranges of 2 and 32): see [[Machines and Automation]].

> [!info] Sourced
> `TileEntityPhantomface.upgradeRange` (3 max booleans from `pos.above(1 + i)`); recipe `phantom_booster.json`; pack config `actuallyadditions-common.toml` doesn't change the range.

## Recipes quick reference

| Result | Method | Ingredients |
|---|---|---|
| Phantom Connector | Shaped `Y E / E Y / S _` | 2 Ender Eye, 2 any Ender Pearl, 1 stick |
| **Phantom Itemface** | Shaped `_ C _ / M E M / _ A _` | 1 chest, 2 Phantom Membrane, 1 Ender Casing, 1 Advanced Coil |
| Phantom Liquiface | Shaped `B I B` | 2 buckets, 1 Phantom Itemface |
| Phantom Energyface | Shaped `_ R _ / R I R / _ R _` | 4 Empowered Restonia Crystal, 1 Phantom Itemface |
| Phantom Redstoneface | Shaped `D R D / R I R / D R D` | 4 redstone dust, 4 Empowered Restonia Crystal, 1 Phantom Itemface |
| Phantom Breaker | Shapeless | 1 Auto-Breaker + 1 Phantom Itemface |
| Phantom Placer | Shapeless | 1 Auto-Placer + 1 Phantom Itemface |
| Range Booster | Shaped `R D R / D C D / R D R` | 4 Restonia Crystal, 4 Diamatine Crystal, 1 Ender Casing |

Rows read left-to-right, top-to-bottom; `_` is empty.

> [!info] Sourced
> Jar `data/actuallyadditions/recipes/{phantom_connector,phantom_itemface,phantom_liquiface,phantom_energyface,phantom_redstoneface,phantom_breaker,phantom_placer,phantom_booster}.json`. Pack uses: Ender Casing is a quest item; `phantom_breaker` is an ingredient of the Caerium Miner in the pack's void-miner script ([[Project Infinity Changes]]).

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `recipes/phantom_*.json`, `assets/actuallyadditions/lang/en_us.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `TileEntityPhantom*.java`, `BlockPhantom.java`, `ItemPhantomConnector.java`
> - Project Infinity 0.0.53.3 pack zip — `kubejs/server_scripts/mods_recipes/extendedcrafting/voidminer/add_voidminer.js`, quest chapter `masterful_machinery.snbt`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions) and item pages `items/actuallyadditions/{phantom_itemface,phantom_liquiface,phantom_energyface,phantom_redstoneface,phantom_placer,phantom_breaker,phantom_booster,phantom_connector}`
> - Full source list: [[Sources]]

## Related

- [[Laser Relays]] · [[Machines and Automation]] · [[Project Infinity Changes]]
- [[Home]]

Back to [[Home]].
