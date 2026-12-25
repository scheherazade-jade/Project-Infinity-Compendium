---
type: reference
title: NeoECOAE ECO Storage System
summary: "Neo ECO AE Extension's ECO Storage System is a scalable AE2 storage multiblock; the L9 tier is its top controller (256 MiB cells, 1,000,000,000 AE energy cells), costs one channel for the whole formed multiblock, and can later migrate to an infinite storage domain."
keywords:
  - neoecoae
  - neo eco ae extension
  - eco storage system
  - storage system l9
  - l9 storage multiblock
  - eco drive
  - storage interface
  - eco item storage cell 256m
  - eco fluid storage cell 256m
  - energy cell l9
  - infinite storage
  - multiblock
  - ae2 storage
  - channels
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/neoecoae
  - ae2
  - guide
  - storage
  - multiblock
---

# NeoECOAE ECO Storage System

> [!abstract] In one line
> The **ECO Storage System** is Neo ECO AE Extension's (`neoecoae` 20.5.10) scalable AE2 storage multiblock; the **L9 Storage Multiblock** is its top tier, built around the `neoecoae:storage_system_l9` controller, using ECO Drives + 256 MiB cells, matching L9 Energy Cells, a Storage Interface and Casing — and the whole formed multiblock costs just **1 channel**.

It is one of NeoECOAE's three major multiblocks (with the Computation System and Crafting System) and is the mod's replacement for a wall of ME Drives: one structure stores items, fluids and other supported resources, buffers AE in its own Energy Cells, and exposes everything to the ME network through the Storage Interface.

## On this page

- [[#At a glance]]
- [[#The three tiers and L9]]
- [[#Structure components]]
- [[#Storage Interface and channels]]
- [[#L9 infinite storage domain]]
- [[#Recipe and pack notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| What is it? | The **ECO Storage System** from **Neo ECO AE Extension** (`neoecoae`), a modular multiblock storage extension for an AE2 network. The **L9** version uses `neoecoae:storage_system_l9` ("ECO - L9 Extensible Storage Subsystem Controller"). |
| Tiers | **L4**, **L6**, **L9**. The controller determines the whole system's tier; controller, Energy Cells and storage cells come in matching tiers. |
| L9 capacity | **256 MiB per storage cell** (L4 16 MiB, L6 64 MiB); each `eco_drive` holds one storage cell. |
| L9 energy | **1,000,000,000 AE per L9 Energy Cell** (L4 10,000,000 AE, L6 100,000,000 AE). |
| Channel cost | **1 channel for the whole formed multiblock.** Every storage block entity extends `NEBlockEntity`, whose node has `GridFlags.MULTIBLOCK` + `REQUIRE_CHANNEL` and an `IGridMultiblock` service; AE2 counts a multiblock once. (My inference from the AE2 multiblock pathing rule; the flags are sourced.) |
| How it joins the network | Through the **Storage Interface** (`neoecoae:storage_interface`); the guide says once formed it automatically connects and stored items/fluids are visible from any terminal. |
| Extent | Scalable/modular: the pack quest text says expandable up to **15 blocks long** with up to **11 cell slots**; add more drive columns and matching energy columns to expand. |
| L9 bonus | An L9 host can migrate to the **infinite storage domain** once it has at least **12 eligible L9 matrices** in the host and **64 Infinite Storage Components** in its component slot. |
| How to get the L9 controller | Integrated Working Station recipe progression L4 → L6 → L9; L9 needs the L6 controller, 16× `ae2:drive`, 64× `neoecoae:energized_superconductive_ingot`, 64× `neoecoae:superconducting_processor` and 640,000 energy. |

> [!info] Sourced
> `neoecoae-20.5.10.jar` → `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md` (tiers, structure steps, components, cells, Bulk Compression Storage, infinite domain); `assets/neoecoae/lang/en_us.json` (`ECO - L9 Extensible Storage Subsystem Controller`, `ECO - LD Storage Matrix Drive`, `Storage Interface`, `Storage System Heat Sink`, `ECO - LT9 High Density Energy Cell`, `Storage Casing`); recipes `data/neoecoae/recipes/{storage_system_l4,storage_system_l6,storage_system_l9,eco_drive,storage_interface,storage_vent,storage_casing,energy_cell_l9,eco_item_storage_cell_256m,eco_fluid_storage_cell_256m}.json`; `cn/dancingsnow/neoecoae/blocks/entity/NEBlockEntity.class` (`MULTIBLOCK` + `REQUIRE_CHANNEL` + `IGridMultiblock`). Pack: `config/ftbquests/quests/chapters/neo_eco_ae2.snbt` + `kubejs/assets/ftbquestlocalizer/lang/en_us.json` quests 47–50 (tier/capacity/energy, 15-block/11-cell-slot extent, cells list).

## The three tiers and L9

| Tier | Controller | Cell capacity | Energy per Energy Cell |
|---|---|---|---:|
| L4 | `neoecoae:storage_system_l4` | 16 MiB per cell | 10,000,000 AE |
| L6 | `neoecoae:storage_system_l6` | 64 MiB per cell | 100,000,000 AE |
| L9 | `neoecoae:storage_system_l9` | **256 MiB per cell** | **1,000,000,000 AE** |

- The controller determines the tier of the entire system. **Energy Cell tier must match the controller tier** (`energy_cell_l4`, `energy_cell_l6`, `energy_cell_l9`).
- **L9 storage cells:** `neoecoae:eco_item_storage_cell_256m` and `neoecoae:eco_fluid_storage_cell_256m` are the documented item/fluid 256 MiB cells; the pack quest text additionally lists ECO Chemical, FE, Mana and Omni cells (including Complex Omni and Quantum Omni) up to 256 MB. The guide also documents compatibility storage matrices for AE2 Omni Cells and AE2 Lightning Tech. Each **ECO Drive holds exactly one storage cell**.
- **L9 Energy Cells** are the 1B AE tier; each column of drives on the structure gets matching energy cells above/below and a heat sink between.
- L9 is the tier that also unlocks the **infinite storage domain** migration (below); L4/L6 cannot use that.

> [!info] Sourced — tiers and cells
> `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md` (Tiers table; Storage Cells; Bulk Compression Storage; Compatibility Storage Matrices); `assets/neoecoae/lang/en_us.json`; `data/neoecoae/recipes/storage_system_l{4,6,9}.json`, `data/neoecoae/recipes/energy_cell_l9.json`, `eco_item_storage_cell_256m.json`, `eco_fluid_storage_cell_256m.json`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` `ftbquests.chapter.neo_eco_ae2.quest47.description*`.

## Structure components

- **Controller** — `neoecoae:storage_system_l9` (L9; core of the multiblock, place it facing outward, determines the tier).
- **ECO Drive** — `neoecoae:eco_drive` (holds one ECO storage cell; drives extend in a horizontal row from the controller's right side).
- **Energy Cells** — `neoecoae:energy_cell_l9` (internal AE buffer; tier must match the controller).
- **Storage Interface** — `neoecoae:storage_interface` (connects the system to your ME network; placed at the back-left of the controller).
- **Heat Sink** — `neoecoae:storage_vent` (required for thermal management; in the middle of the back of each drive column).
- **Casing** — `neoecoae:storage_casing` (forms the structural frame).

**Building steps (guide):**

1. Place the Controller facing outward.
2. Build the structural frame with Storage Casing around the controller (excluding the right side and back-right side).
3. Place the Storage Interface at the back-left of the controller.
4. Add ECO Drives in a horizontal row extending from the controller's right side.
5. For each vertical column of drives on the right side, place one Energy Cell above, one Heat Sink in the middle and one Energy Cell below on the back of the drives.
6. Complete the remaining frame with Casing.

The structure is extensible: adding drives and matching energy columns increases capacity. The guide's interactive scene is `assets/neoecoae/ae2guide/scenes/store_min.nbt`.

> [!info] Sourced — structure
> `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md` ("Structure Components", "Building the Structure", "Usage"); `assets/neoecoae/lang/en_us.json` block names.

## Storage Interface and channels

- The **Storage Interface** joins the multiblock to the ME network; the guide says a formed system automatically connects and all stored items/fluids become accessible from connected terminals.
- Its GUI has a communication mode: **Storage** (default; exposes local matrices to the ME network), **Input** (moves network stock into the host), **Output** (moves host stock into other network storage). Its 27 resource filters allow everything when empty and otherwise match complete resource keys; left-click a sample to set, right-click to clear. **Ignore Creative Storage Input** defaults on (Input only); **Exclude Storage Bus Containers** defaults on (both directions). The GUI also shows energy storage and capacity percentage.
- **Channel cost:** every block entity in the structure extends `NEBlockEntity`, whose main node carries `GridFlags.MULTIBLOCK` + `REQUIRE_CHANNEL` and an `IGridMultiblock` service. AE2's `PathingCalculation` counts a `MULTIBLOCK` node once, so a formed storage system costs **1 channel** no matter how many drives/cells it holds. This is the big contrast with the 4,752 ME Drives in [[ME Drives and bulk storage]] (4,752 channels).

> [!info] Sourced — interface and channel
> `storage_system.md` ("Usage" section; interface modes, filters, switches, GUI); `cn/dancingsnow/neoecoae/blocks/entity/NEBlockEntity.class` (node flags and `IGridMultiblock`); `appliedenergistics2-forge-15.4.12.jar` `appeng/me/pathfinding/PathingCalculation.class` (multiblock channel counting); `storage_interface` recipe JSON.

## L9 infinite storage domain

The guide's **"Bulk Compression Storage (Bigger AE2)"** section describes an **infinite domain** reached by an L9 storage host:

- An **L9 host** can migrate from **Storage** mode when the host has at least **12 eligible L9 matrices** and **64 Infinite Storage Components** in its component slot. Missing original members pause domain access; removing the component requires restoring all stock to compatible normal matrices with enough capacity/type slots.
- The infinite domain accepts **nonempty storage cells as items**, preserving NBT without opening/expanding their inventories; before leaving infinite mode, extract storage cells that normal matrices cannot accept.
- **Bigger AE2 Digital Singularity cells** do not participate in finite-cell migration.
- The pack removes the mod's own infinite-cell recipes (`neoecoae:integrated_working_station/eco_infinite_cell_component` and `neoecoae:eco_infinite_item_cell` in `kubejs/server_scripts/recipe_change/remove_recipes.js`) and adds its own recipe in `kubejs/server_scripts/misc.js`: a 3×3 recipe giving **64× `neoecoae:eco_infinite_cell_component`** from `ae2omnicells:creative_ae_cell_long` plus an ultimate cryotheum fluid tank (the rest air).

> [!info] Sourced — infinite domain
> `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md` ("Bulk Compression Storage (Bigger AE2)" and following paragraphs); `kubejs/server_scripts/recipe_change/remove_recipes.js` (lines removing `neoecoae:integrated_working_station/eco_infinite_cell_component` and `neoecoae:eco_infinite_item_cell`); `kubejs/server_scripts/misc.js` (NeoEco 3×3 recipe giving 64 `eco_infinite_cell_component`); `cn/dancingsnow/neoecoae/blocks/entity/storage/{ECOInfiniteStorageModeController,ECOStorageInfiniteRestore}.class`.

## Recipe and pack notes

L9 progression is via **`neoecoae:integrated_working_station`**:

- **L4 controller:** 4× `storage_casing` + 4× `ae2:drive` + 16× `neoecoae:energized_superconductive_ingot` + 16× `neoecoae:superconducting_processor`, 16,000 energy.
- **L6 controller:** 1× `storage_system_l4` + 8× `ae2:drive` + 32× ingot + 32× processor, 160,000 energy.
- **L9 controller:** 1× `storage_system_l6` + 16× `ae2:drive` + 64× ingot + 64× processor, 640,000 energy.

Support blocks have their own recipes: `eco_drive` (storage casing + smart dense cable + AE2 drive + logic processor), `storage_interface` (storage casing + logic processor + singularity + AE2 interface), `storage_vent`, `storage_casing`, and Energy Cells (L9 upgrades from 8× L6 Energy Cells around a superconducting processor). No kubejs change to the storage-system or drive/interface recipes was found in the pack; the only NeoECOAE recipe removals relate to the infinite cell (above).

> [!info] Sourced — recipes
> `neoecoae-20.5.10.jar` `data/neoecoae/recipes/{storage_system_l4,storage_system_l6,storage_system_l9,eco_drive,storage_interface,storage_vent,storage_casing,energy_cell_l9}.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js` and `kubejs/server_scripts/misc.js` for the pack's infinite-cell changes.

## Sources

| Source | Supports |
|---|---|
| `neoecoae-20.5.10.jar` (local instance) | `assets/neoecoae/ae2guide/neoecoae_intro/storage_system.md`; `assets/neoecoae/ae2guide/scenes/store_min.nbt`; `assets/neoecoae/lang/en_us.json`; `data/neoecoae/recipes/{storage_system_l4,storage_system_l6,storage_system_l9,eco_drive,storage_interface,storage_vent,storage_casing,energy_cell_l9,eco_item_storage_cell_256m,eco_fluid_storage_cell_256m}.json`; `blocks/entity/NEBlockEntity.class`; `blocks/entity/storage/{ECOStorageSystemBlockEntity,ECODriveBlockEntity,ECOEnergyCellBlockEntity,ECOStorageVentBlockEntity,ECOInfiniteStorageModeController,ECOStorageInfiniteRestore}.class` |
| Pack `config/ftbquests/quests/chapters/neo_eco_ae2.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (local instance) | Quests 47–50: ECO Storage System description, tier capacities (L4 16MB / L6 64MB / L9 256MB), energy buffers (10M/100M/1B AE), 15-block/11-cell-slot extent, supported ECO cell list, each drive holds one cell |
| Pack kubejs (local instance) | `kubejs/server_scripts/recipe_change/remove_recipes.js` (infinite cell recipe IDs removed); `kubejs/server_scripts/misc.js` (NeoEco 3×3 recipe for 64 Infinite Storage Components) |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | `appeng/me/pathfinding/PathingCalculation.class` (multiblock channel counting); `appeng/me/GridNode.class` (`getMaxChannels`) |

## Related

- [[Channels and large networks]] — why one channel per multiblock matters; controller-face utilisation
- [[Applied Energistics]] — AE2 hub
- [[ME Drives and bulk storage]] — the 4,752-drive wall this replaces
- [[CrazyAE2Addons Wormhole]] — the pack's universal P2P tunnel
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
