---
type: reference
title: Laser Relays
summary: "Energy, Fluid and Item Laser Relays: ranges, loss, modes, upgrades, Item Interfaces and the Laser Wrench."
keywords:
  - laser relay
  - laser wrench
  - item interface
  - range modifier
  - energy
  - fluid
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - logistics
  - laser-relay
  - items
  - fluids
---

# Laser Relays

> [!abstract] In one line
> Energy, Fluid and Item Laser Relays: ranges, loss, modes, upgrades, Item Interfaces and the Laser Wrench.

Laser Relays wire **energy, items and fluids** through the air over short links. Three relay families share one connection mechanic: place relays, link them with the **Laser Wrench**, and every block touching a relay in the same network can exchange the relay's resource through it. Links are capped by range (15 blocks, or 35 with a Range Modifier) and the relays must form a network of the same type.

| Relay | Block id | Resource | Buffer / throughput | Loss |
|---|---|---|---:|---:|
| **Energy Laser Relay** | `actuallyadditions:laser_relay` | FE | 1,000 FE per transfer | 5% |
| **Advanced Energy Laser Relay** | `actuallyadditions:laser_relay_advanced` | FE | 10,000 FE | 8% |
| **Extreme Energy Laser Relay** | `actuallyadditions:laser_relay_extreme` | FE | 100,000 FE | 10% |
| **Fluid Laser Relay** | `actuallyadditions:laser_relay_fluids` | Fluids | No buffer; passes fluid through handlers | — |
| **Item Laser Relay** | `actuallyadditions:laser_relay_item` | Items via Item Interfaces | No buffer; exposes network inventories | — |
| **Advanced Item Laser Relay** | `actuallyadditions:laser_relay_item_advanced` | Items via Item Interfaces | Priority +10 and two 12-slot filters | — |

**CF loss** is enabled in this pack (`machineSettings.laserRelayLoss = true`). For each transfer the mod uses the **higher** loss percentage of the two endpoints and the **lower** energy cap of the two endpoints; the receiver gets `theoretical − ceil(theoretical × loss%)`, and if the deduction would equal or exceed the amount it is skipped (0 deduction). A base relay therefore loses 5% of what it delivers, Advanced 8%, Extreme 10%; mixing an Advanced endpoint into a line raises the whole transfer to 8%.

> [!info] Sourced
> [`TileEntityLaserRelayEnergy.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayEnergy.java) (`CAP = 1000`, `getLossPercentage() = 5`, `highestLoss = Math.max(...)`, `lowestCap = Math.min(...)`, `calcDeduction` uses `Mth.ceil(received * loss / 100)` when `LASER_RELAY_LOSS` is true), [`TileEntityLaserRelayEnergyAdvanced.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayEnergyAdvanced.java) (`CAP = 10000`, 8%), [`TileEntityLaserRelayEnergyExtreme.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayEnergyExtreme.java) (`CAP = 100000`, 10%); pack `actuallyadditions-common.toml` `laserRelayLoss = true`.

## On this page

- [[#Connections, range and the wrench]]
- [[#Energy Laser Relays]]
- [[#Fluid Laser Relays]]
- [[#Item Laser Relays and Item Interfaces]]
- [[#Recipes]]
- [[#Sources]]
- [[#Related]]

## Connections, range and the wrench

- A relay links to another relay of the **same type** within **15 blocks** (Euclidean distance; default). Put a **Laser Relay Modifier: Range** in the relay's single upgrade slot to raise its range to **35 blocks**.
- **Laser Wrench:** right-click a relay to store its position, right-click a second relay of the same type within range to connect them; the same network/duplicate connection is rejected with a message. The jar's `laser_wrench_nbt` recipe is a shapeless wrench → wrench recipe that clears stored NBT; the tooltip says *"Place in Crafting Grid to clear storage!"*.
- Right-clicking a relay with a **compass** (the pack's `relayConfigurator = minecraft:compass`) cycles its **flow mode**: Both Directions → Only into adjacent Blocks → Only out of adjacent Blocks (tooltip names vary by relay type). Right-clicking with the configured **redstone torch** toggles its Redstone Mode.
- Relays auto-connect to adjacent blocks' capabilities: energy relays collect/push FE from energy-capable neighbours, fluid relays from fluid handlers, item relays from item handlers (except Item Interfaces and other relays). An adjacent block is served on the side facing the relay.
- **Range Modifier** recipe: shaped `G G C / R C R / C G G` — 4 Restonia Crystal (G), 4 Advanced Coil (C), 1 compass (R) → **2 modifiers**. **Invisibility Modifier** recipe: shaped `G G G / R C R / G G G` — 8 any `forge:glass/black` (G), 1 Void Crystal (R), 1 Advanced Coil (C) → **4 modifiers**; it hides the beam in the relay renderer. Both items are labelled WIP in the lang but are craftable; the range check reads the Range item from slot 0.

> [!info] Sourced
> [`TileEntityLaserRelay.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelay.java) (`MAX_DISTANCE = 15`, `MAX_DISTANCE_RANGED = 35`, `getMaxRange()` reads slot 0 for `LASER_UPGRADE_RANGE`), [`ItemLaserWrench.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemLaserWrench.java) (store/connect, same-type and `distanceSq <= range²`), [`ItemLaserRelayUpgrade.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemLaserRelayUpgrade.java), `RenderLaserRelay.java` (invisibility), `TileEntityLaserRelayEnergy.java` (mode enum), `TileEntityLaserRelayFluids.java` (mode enum), pack `relayConfigurator = "minecraft:compass"`. Recipes `laser_upgrade_range.json`, `laser_upgrade_invisibility.json`, `laser_wrench.json`, `laser_wrench_nbt.json`.

## Energy Laser Relays

- A machine that can output FE pushes into any adjacent relay; the relay distributes that energy to **every energy-capable block touching a relay in the same network**, except back out of the side it came in. It splits the incoming amount across receivers in need (amount per receiver = `maxTransfer ÷ receiver count`, or the whole amount if that is 0); each receiver's effective cap is the lower endpoint cap and the higher loss is applied to its share.
- Max per transfer is capped by the source's push and the relay caps above (1,000 / 10,000 / 100,000). The relays do not store energy beyond the transfer; `getEnergyStored()` returns 0 for the relay's exposed capability.
- **Modes:** `BOTH` passes energy through; `INPUT_ONLY` refuses to send energy from connected receivers (only accepts into the network); `OUTPUT_ONLY` refuses to accept energy from adjacent blocks (only sends out). Use the compass to cycle.

> [!info] Sourced
> `TileEntityLaserRelayEnergy.java`: `transmitEnergy`, `transferEnergyToReceiverInNeed`, `Mode` enum, `energyStorages` exposing receive-only capability with `getEnergyStored() = 0` and `getMaxEnergyStored() = getEnergyCap()`; `saveDataOnChangeOrWorldStart` finds adjacent energy-capable blocks.

## Fluid Laser Relays

- A single fluid relay type (`laser_relay_fluids`). It does not have a tank; it passes fluid between fluid handlers adjacent to relays in the same network. In **INPUT_ONLY** mode it actively pulls from each adjacent handler (`WorldUtil.doFluidInteraction(..., Integer.MAX_VALUE)`) every server tick; otherwise a neighbour filling into the relay triggers the network transfer (`fill` → `transmitFluid`), delivering the fluid to other handlers in the network.
- Same 15-block default range, 35 with Range Modifier, same compass modes (`BOTH`, `INPUT_ONLY`, `OUTPUT_ONLY`) and redstone torch.

> [!info] Sourced
> [`TileEntityLaserRelayFluids.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayFluids.java): `transmitFluid`, `transferFluidToReceiverInNeed`, `serverTick` `INPUT_ONLY` loop with `Integer.MAX_VALUE`; `TileEntityLaserRelay.java`.

## Item Laser Relays and Item Interfaces

Item Laser Relays do not move items by themselves. They define a network of inventories; an **Item Interface** touching a relay presents **all item handlers adjacent to every relay in that network as one combined inventory**, so pipes/hoppers/automation can insert and extract from the network.

- **Item Interface** (`actuallyadditions:item_interface`): must touch **exactly one** Item Laser Relay; if it touches two or zero, it has no connected relay and exposes no slots. Each slot is backed by an actual slot of an inventory somewhere else in the network; inserting into a slot inserts into that inventory, extracting takes from it. The interface rejects an insert/extract if the whitelist check fails.
- **What is in the combined inventory:** each adjacent inventory of each relay in the network appears slot-by-slot. Relays are sorted by **priority** (highest first; tie order is unspecified); each **Advanced Item Relay** adds **+10** to its priority on top of its configurable priority (right-click raises priority, sneak-right-click lowers it; shown in the relay's HUD).
- **Advanced Item Relay filters:** the Advanced Item Relay has two `FilterSettings` lists of **12 slots** each; the **left filter** applies to input (when the interface inserts) and the **right filter** to output (when the interface extracts). It has a Smart Allowlist button that copies all stacks from adjacent inventories into the relevant filter, and supports item filters, respect/ignore damage, NBT and mod mode.
- **Hopping Item Interface** (`actuallyadditions:hopping_item_interface`): shapeless craft of 1 Item Interface. It is a hopper-like version: on every 10 ticks it pulls up to **4 items** from the inventory **above** it and pushes up to **4 items** into the inventory it faces; every 20 ticks it can also vacuum item entities sitting above it. Filters/whitelists apply through its relay connection.
- **Item Filter** (`actuallyadditions:filter`): shaped `I I I / I Q I / I I I` — 8 iron bars + 1 Black Quartz. Right-click opens a **24-slot** filter configuration (`ContainerFilter.SLOT_AMOUNT = 24`) that can be placed inside filter lists (advanced relays, ranged collector, etc.); it stores its configured items in NBT and counts as one filter entry wherever it is slotted.

1. Place relays in a line within range and link them with the Laser Wrench.
2. Put an Item Interface adjacent to one relay (touching only that relay).
3. Point a hopper or pipe at the interface to insert; pull from the interface to extract. The interface's slots are the network's inventories sorted by relay priority.

> [!info] Sourced
> [`TileEntityLaserRelayItem.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayItem.java) (`handlersAround` from adjacent item capabilities, excludes Item Interfaces/relays; `getItemHandlersInNetwork`; priority field and `onCompassAction`), [`TileEntityLaserRelayItemAdvanced.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityLaserRelayItemAdvanced.java) (`leftFilter`/`rightFilter` 12 slots, `getPriority() = super + 10`, `isWhitelisted(stack, output)` picks right for output, left for input, smart whitelist buttons), [`TileEntityItemInterface.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityItemInterface.java) (connected relay lookup — two relays clears connection; `queryAndSaveData` sorts `GenericItemHandlerInfo` by descending priority; interface insert/extract delegate to real handlers with whitelist), [`TileEntityItemInterfaceHopping.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/tile/TileEntityItemInterfaceHopping.java) (every 10 ticks pull/push 4; 20 ticks pick up item entities above), [`ItemFilter.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemFilter.java); recipes `item_interface.json`, `hopping_item_interface.json`, `filter.json`, `laser_relay_item_advanced.json`.

## Recipes

| Item | Crafting | Output |
|---|---|---|
| **Energy Laser Relay** | Shaped `O B O / R C R / O B O` — 4 obsidian, 2 Block of Redstone, 2 Restonia Crystal, 1 Advanced Coil | 4 |
| **Advanced Energy Laser Relay** | Shaped `_ I _ / X R X / _ I _` — 2 Enori Crystal (top/bottom), 2 Restonia Crystal (sides), 1 Energy Laser Relay | 1 |
| **Extreme Energy Laser Relay** | Shaped `_ I _ / X R X / _ I _` — 2 Empowered Diamatine Crystal, 2 Restonia Crystal, 1 Advanced Energy Laser Relay | 1 |
| **Fluid Laser Relay** | Atomic Reconstructor default lens: Energy Laser Relay → Fluid Laser Relay | 1 (2,000 FE) |
| **Item Laser Relay** | Atomic Reconstructor default lens: Fluid Laser Relay → Item Laser Relay | 1 (2,000 FE) |
| **Advanced Item Laser Relay** | Shapeless: 1 Item Laser Relay + 1 Advanced Coil + 1 Black Quartz | 1 |
| **Item Interface** | Shaped `O B O / R C R / O B O` — 4 Basic Coil (O), 2 redstone dust (B), 2 Restonia Crystal (R), 1 chest (C) | 1 |
| **Hopping Item Interface** | Shapeless: 1 Item Interface | 1 |
| **Item Filter** | Shaped `I I I / I Q I / I I I` — 8 iron bars, 1 Black Quartz | 1 |
| **Laser Wrench** | Shaped `C _ _ / _ S _ / _ _ S` — 1 Advanced Coil, 2 Enori Crystal | 1 |
| **Range Modifier ×2** | Shaped `G G C / R C R / C G G` — 4 Restonia Crystal, 4 Advanced Coil, 1 compass | 2 |
| **Invisibility Modifier ×4** | Shaped `G G G / R C R / G G G` — 8 any `forge:glass/black` (G), 1 Void Crystal (R), 1 Advanced Coil (C) | 4 |

`_` is an empty slot; rows read left-to-right, top-to-bottom. The Energy → Fluid → Item relay conversions form a cycle with the Reconstructor: you can turn any relay into any other family for 2,000 FE each (the three recipes in `data/actuallyadditions/recipes/laser/`).

> [!info] Sourced
> All recipes are the jar's `data/actuallyadditions/recipes/{laser_relay,laser_relay_advanced,laser_relay_extreme,laser/laser_relay,laser/laser_relay_fluids,laser/laser_relay_item,laser_relay_item_advanced,item_interface,hopping_item_interface,filter,laser_wrench,laser_upgrade_range,laser_upgrade_invisibility}.json`.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `recipes/laser*`, `recipes/laser/laser_relay*`, `recipes/item_interface.json`, `recipes/hopping_item_interface.json`, `recipes/filter.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — the `TileEntityLaserRelay*`, `TileEntityItemInterface*`, `ItemLaserWrench`, `ItemLaserRelayUpgrade`, `ItemFilter`, `RenderLaserRelay`, `WorldUtil` classes
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml` (`laserRelayLoss = true`, `relayConfigurator = "minecraft:compass"`, `redstoneConfigurator = "minecraft:redstone_torch"`)
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Getting Started]] · [[Machines and Automation]] · [[Phantomfaces]] · [[Project Infinity Changes]]
- [[Home]]

Back to [[Home]].
