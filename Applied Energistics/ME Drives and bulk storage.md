---
type: reference
title: ME Drives and bulk storage
summary: "How to upgrade ME Drives to ExtendedAE's 20-slot ME Extended Drive in place, how storage buses and hoppers move cells in and out, which bulk storage cells lock to the first item (and which do not), and how many unique items Project Infinity registers."
keywords:
  - me drive
  - me extended drive
  - ex_drive
  - drive upgrade
  - expatternprovider
  - extendedae
  - 20 cells
  - storage bus
  - storage bus on a drive
  - insert cells
  - hopper
  - bulk storage cell
  - mega bulk item storage cell
  - megacells
  - bulk_item_cell
  - universal bulk storage cell
  - universalbulkcell
  - universal_bulk_cell
  - partition
  - cell workbench
  - idle drain
  - unique items
  - item count
  - ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/extendedae
  - mod/megacells
  - mod/universalbulkcell
  - ae2
  - storage
  - guide
---

# ME Drives and bulk storage

> [!abstract] In one line
> How to upgrade ME Drives to ExtendedAE's 20-slot ME Extended Drive in place, how storage buses and hoppers move cells in and out, which bulk storage cells lock to the first item (and which do not), and how many unique items Project Infinity registers.

This note answers the storage questions that come up when building large AE2 storage in Project Infinity 0.1: replacing placed **ME Drives** with **ME Extended Drives**, putting **cells into a drive through a Storage Bus**, the pack's two **bulk storage cells**, and a count of the **unique items** in the pack so a drive wall can be sized.

Nothing on this page was measured in a running world. The numbers come from the 0.0.53.3 jars, pack files, the local instance's launch log and the ForgeBase 0.0.53.3 item index; arithmetic is labelled **My inference**.

## On this page

- [[#At a glance]]
- [[#Upgrading ME Drives to ME Extended Drives]]
- [[#Cells through a Storage Bus]]
- [[#Bulk storage cells]]
- [[#How many unique items the pack has]]
- [[#Filling 4,752 drives — the arithmetic]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| Upgrade placed ME Drives to ME Extended Drives in place? | **Yes** — ExtendedAE's **Drive Upgrade** (`expatternprovider:drive_upgrade`). **Sneak + right-click** each ME Drive; it becomes an ME Extended Drive and keeps its settings and all its cells. One upgrade item is consumed per drive. The general block-swapping tools in the pack do not handle block entities. |
| Slots per drive | **ME Drive** (`ae2:drive`): **10**. **ME Extended Drive** (`expatternprovider:ex_drive`): **20** (`TileExDrive.getCellCount()` returns 20). |
| Insert cells into an Extended Drive through a Storage Bus? | **Yes**, the same as a normal ME Drive. Both expose their cell slots as a Forge item handler, and the Storage Bus wraps that handler; the Extended Drive simply has 20 slots. The bus sees the **cell items**, not the items stored inside the cells. |
| Does a MEGA Bulk Item Storage Cell auto-allocate to the first item? | **No.** It must be **partitioned** in a Cell Workbench first; an unpartitioned cell shows **Not Partitioned** and rejects every insert. It holds one item type per cell. |
| Which cell *does* auto-allocate? | **Universal Bulk Storage Cell** (`universalbulkcell:universal_bulk_cell`) — unpartitioned, it locks onto the first key inserted and holds one key type, with a 128-bit counter. |
| Unique items in the pack | **≈30.8k item IDs** (ForgeBase 0.0.53.3 index: 32,217 unique item/block IDs, of which 21,647 are block items listed twice and ≈1.4k are fluid-only blocks; **My inference** for the item-only figure). JEI registered **44,710** item + fluid ingredients before the pack hid duplicates; after that line it logs 25,820 ItemStack and 252 FluidStack ingredients removed (plus 5 ItemStacks removed a few seconds earlier). |
| 4,752 drives | **47,520** cell slots at 10 per drive; **95,040** at 20 per drive. Both exceed 32,217; only the extended drives leave comfortable room above the 44,710 JEI ingredient count (My inference). |

> [!info] Sourced
> `ExtendedAE-1.20-1.4.22-forge.jar` → `assets/expatternprovider/ae2guide/epp_intro/{extended_drive,upgrade_items}.md`; `assets/expatternprovider/lang/en_us.json`; `data/expatternprovider/recipes/{ex_drive,ex_drive_upgrade}.json`; `com/glodblock/github/extendedae/common/tileentities/TileExDrive.class`; `common/items/{ItemDriveUpgrade,ItemUpgrade}.class`; `common/blocks/BlockBaseGui.class`; `util/FCUtil.class`. `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/ae2guide/items-blocks-machines/{drive,storage_bus}.md`; `appeng/blockentity/storage/DriveBlockEntity*.class`; `appeng/blockentity/AEBaseInvBlockEntity.class`; `appeng/parts/storagebus/StorageBusPart.class`; `appeng/api/stacks/AEItemKey.class`. `megacells-forge-2.4.6-1.20.1.jar` → `gripe/_90/megacells/item/cell/{BulkCellItem,BulkCellInventory}.class`; `assets/megacells/lang/en_us.json`; `data/megacells/recipes/cells/standard/bulk_item_cell.json`. `universalbulkcell-1.1.1-1.20.1.jar` → `assets/universalbulkcell/lang/en_us.json`; `com/KYO297/UniversalBulkCell/Cell/{BulkCellItem,BulkCellInventory,UInt128}.class`; `META-INF/mods.toml`. Pack files: `kubejs/server_scripts/recipe_change/{replace_items,remove_recipes}.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/universal_bulk_storage_cell.js`; `defaultconfigs/ftbultimine/ftbultimine-server.snbt`; `config/expatternprovider-common.toml`. ForgeBase items index for 0.0.53.3 (<https://forgebase.johnhalls.com/projectinfinity/items>), read 25 Dec 2026. Local instance `logs/latest.log`, launch 25 Dec 2026 (JEI ingredient lines).

## Upgrading ME Drives to ME Extended Drives

The **ME Extended Drive** is ExtendedAE's upgrade of AE2's ME Drive. Its guide page puts it in one sentence: *"The ME Extended Drive is a ME Drive with a larger cell inventory. It can hold 20 storage cells."* The only functional difference is the slot count — `TileExDrive` extends AE2's `DriveBlockEntity` and overrides `getCellCount()` to return **20**; the base class sizes its cell inventory (`AppEngCellInventory`) and slot arrays from that method.

| Recipe | Pattern | Ingredients | Result |
|---|---|---|---|
| **ME Extended Drive** — `data/expatternprovider/recipes/ex_drive.json` | `C D C` / `F E F` | 1× `ae2:drive`, 2× glass cable (`ae2:glass_cable` tag), 2× fluix dust (`forge:dusts/fluix`), 1× `ae2:capacity_card` | 1× `expatternprovider:ex_drive` |
| **Drive Upgrade** — `data/expatternprovider/recipes/ex_drive_upgrade.json` | `C _ C` / `F E F` | 2× glass cable, 2× fluix dust, 1× `ae2:capacity_card` | 1× `expatternprovider:drive_upgrade` |

The pack does not override either recipe: `kubejs/server_scripts/recipe_change/remove_recipes.js` removes only `expatternprovider:cobblestone_cell` and `expatternprovider:water_cell` from ExtendedAE, and no kubejs script mentions `ex_drive` or `drive_upgrade`.

### The in-place upgrade: Drive Upgrade

**Sneak + right-click an ME Drive with a Drive Upgrade.** The ExtendedAE guide says: *"Sneak + Right-click these devices with the corresponding upgrade to turn them into their extended versions. All device settings and inventory will be kept."* Why it works and why sneak is needed:

- `ItemDriveUpgrade` registers AE2's `DriveBlockEntity.class` against `BlockExDrive` and `TileExDrive`. In `ItemUpgrade.useOn`, the targeted block entity's exact class is looked up in that map; if it matches, the block state is copied to the new block (properties carried over), the new block entity is created, and `FCUtil.replaceTile` performs the swap.
- `FCUtil.replaceTile` serialises the old block entity to NBT (`serializeNBT`), removes the old block, places the new block, adds the new block entity, and then calls `deserializeNBT` with the old NBT. That is what carries the cells and their contents across: the extended block entity reloads the same `inv` array into its 20-slot inventory, so the first 10 slots hold the old cells and slots 10–19 are empty.
- `ItemUpgrade.useOn` then shrinks the item stack by 1 — the upgrade is consumed, one per drive.
- A right-click without sneaking opens the drive's GUI (`BlockBaseGui.onActivated` opens the menu), so the item never gets its `useOn`; when the player is in alternate-use mode (sneaking), the block returns `PASS` and the upgrade item runs. This matches the guide's **Sneak + Right-click**.

**The general block-swapping tools in the pack do not preserve ME Drive block entities:**

- **Cyclic's Exchange Scepter** (`cyclic:replace_scepter`, "Building Scepter (exchange)") skips every position that has a block entity: `PacketSwapBlock` checks `level.getBlockEntity(pos) != null` and continues past it. It will not touch drives.
- **Building Gadgets 2**'s paste mode has a **Replace Blocks (WARNING: Voids Drops)** toggle in its screen text; it is not an in-place upgrade and does not carry the old drive's cells.
- **FTB Ultimine**'s right-click support in `ftbultimine-server.snbt` is limited to `right_click_axe`, `right_click_hoe`, `right_click_shovel` and `right_click_harvesting` (the last is `false`); it has no generic right-click-with-any-item mode, so it cannot apply Drive Upgrades in a batch.

So the practical route is **4,752 sneak + right-clicks**. For that many drives the upgrade materials are **4,752 Capacity Cards, 9,504 fluix dust and 9,504 glass cables** (Recipe counts × 4,752 — **My inference**).

## Cells through a Storage Bus

AE2's own ME Drive guide states the rule: *"It has 10 slots which each accept a cell. If for some reason you want to, you can push and pull the cells from its inventory with any item logistics like hoppers or ae2 busses."* The ME Extended Drive behaves identically — the difference is 10 slots versus 20:

- **Same inventory, same capability.** `TileExDrive` extends `DriveBlockEntity` and only overrides the slot count (20), the client sync and the menu methods. It inherits `DriveBlockEntity.getInternalInventory()` — an `AppEngCellInventory` sized by `getCellCount()` — and `AEBaseInvBlockEntity.getCapability`, which answers Forge's `ITEM_HANDLER` capability with `getExposedInventoryForSide(side).toItemHandler()`. Drives do not override `getExposedInventoryForSide`, so the whole cell inventory (20 slots on the extended drive) is exposed.
- **Same filter.** Both drives install `DriveBlockEntity.CellValidInventoryFilter`, which accepts an item only when `StorageCells.isCellHandled(stack)` is true. That covers any item with a registered storage-cell handler, so ordinary AE2 cells, MEGA cells and the Universal Bulk Storage Cell can all be inserted; non-cell items cannot.
- **How the Storage Bus sees it.** `StorageBusPart` first looks for AE2's `MEStorage` capability on the adjacent block (a drive does not provide it), then falls back to the registered external-storage strategies. For items, `ForgeExternalStorageStrategy.createItem` wraps the adjacent block's Forge `ITEM_HANDLER`. On a drive that is the cell-slot inventory above. There is no drive-specific branch in `StorageBusPart`; the addons in this pack that mix into `StorageBusPart` (CrazyAE2Addons, ExtendedAE Plus, Insane AE2 Addons, NeoECO AE) only add resource tracking, a channel card, an NBT filter or ECO storage filtering, none of which changes the drive path.

What the bus exposes is the **cells as items**: the 10 or 20 cell slots. It does not show the contents of those cells — the drive separately mounts each cell's storage to the network through its `IStorageProvider`. In practice, a Storage Bus on an ME Extended Drive can insert and extract cells exactly like one on an ME Drive, with 20 slots instead of 10.

> [!info] Sourced
> AE2 guide `assets/ae2/ae2guide/items-blocks-machines/drive.md` ("It has 10 slots which each accept a cell… any item logistics like hoppers or ae2 busses") and `storage_bus.md` (the bus turns the adjacent inventory into network storage). Code: `appeng/blockentity/storage/DriveBlockEntity.class` (constructor sizes `inv` from `getCellCount()`; `CellValidInventoryFilter` calls `StorageCells.isCellHandled`), `appeng/blockentity/AEBaseInvBlockEntity.class` (`getCapability` returns `getExposedInventoryForSide(side).toItemHandler()`), `appeng/parts/storagebus/StorageBusPart.class` (`PartAdjacentApi` on `Capabilities.STORAGE`, then `findExternalStorages` → `ForgeExternalStorageStrategy.createItem` on `ForgeCapabilities.ITEM_HANDLER`), `appeng/api/stacks/AEItemKey.class` (an AE item key carries an interned NBT tag and components). ExtendedAE: `TileExDrive.class` (`getCellCount()` → 20, `extends appeng.blockentity.storage.DriveBlockEntity`). Mixin method lists from `extendedae_plus-1.6.4.jar`, `insaneae2addons-3.2.5.jar`, `crazyae2addons-3.2.5-all.jar` and `neoecoae-20.5.10.jar`.

## Bulk storage cells

The pack has **two** bulk storage cells, and only one of them does the "leave it unallocated and it locks onto the first item" trick. Both hold **one key at a time**, so a full wall of 95,040 cells has room for at most 95,040 keys no matter which cell is used.

| | **MEGA Bulk Item Storage Cell** | **Universal Bulk Storage Cell** |
|---|---|---|
| Item id | `megacells:bulk_item_cell` | `universalbulkcell:universal_bulk_cell` |
| Mod | MEGA Cells 2.4.6-1.20.1 | Universal Bulk Cell 1.1.1 |
| Unpartitioned behaviour | **Rejects every insert** — tooltip **Not Partitioned**; `BulkCellInventory.insert` returns 0 immediately when the partition (`filterItem`) is null | **Locks onto the first key inserted** — tooltip *"Unpartitioned - will lock onto the first thing inserted"*; on the first modulating insert it sets `storageKey` and `filterKey` to that key and writes it to the config slot |
| Partitioning | Set one item in the Cell Workbench (`ICellWorkbenchItem`, 1-slot config); a Compression Card can widen it to a compression chain | Also accepts a Cell Workbench filter; a mismatched filter blocks insertion (*"Filter doesn't match cell contents! Insertion blocked!"*) |
| What it stores | Items (`AEItemKey`) only (`insert` returns 0 for non-item keys) | Any AE key type — the "Universal" cell is generic over `AEKey` (items, fluids and other keys) |
| Capacity | `BigInteger` counter; `insert` has no cap, and the network listing is clamped to **2^42 = 4,398,046,511,104** per key (`STACK_LIMIT`); tooltip shows **A lot.** once the clamped quantity reaches `Long.MAX_VALUE` | 128-bit counter (`UInt128`); full at **2^128 − 1 ≈ 3.4×10^38**; the network listing reports `min(count, Long.MAX_VALUE)` = **9,223,372,036,854,775,807** |
| Idle drain | **5.0 AE/t** per mounted cell (`getIdleDrain`) | **2,048.0 AE/t** per mounted cell (`getIdleDrain`) |
| How to get it in this pack | Shaped recipe (`aba` / `bcb` / `ddd`): 2× quartz vibrant glass, 3× sky dust, **1× `megacells:cell_component_1m`** (the pack's `replace_input` swaps the usual `megacells:bulk_cell_component` for a 1M cell component), 3× netherite ingot | **Not the mod's own recipe**: `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/universal_bulk_storage_cell.js` adds an Extended Crafting shaped-table recipe under the same id (`universalbulkcell:universal_bulk_cell`), and replaces the component recipe with a 9-item shapeless (three 256M OMNI components, `advanced_ae:quantum_storage_component`, `megacells:bulk_cell_component`, `appflux:core_256m`, `megacells:radioactive_cell_component`, `megacells:cell_component_256m`, `ae2omnicells:spent_nuclear_waste_component`) |

**So the "leave them unallocated and they sort themselves out" plan works with the Universal Bulk Storage Cell, not the MEGA one.** A wall of unpartitioned `megacells:bulk_item_cell` would store nothing at all: `BulkCellInventory.insert` checks the partition first (`filterItem == null` → return 0), and without a Compression Card requires the inserted key to equal the partition. On a MEGA cell the first item inserted only sets `storedItem` to the **already chosen partition**; it never chooses the partition for you. MEGA's own `BulkCellItem` tooltip reports **Not Partitioned** in that state.

Both cells sit in a normal drive slot (they register cell handlers) and are mounted like any other storage cell, so each one drawn in a drive adds its `getIdleDrain` to the drive's idle power.

> [!info] Sourced
> `megacells-forge-2.4.6-1.20.1.jar` → `gripe/_90/megacells/item/cell/BulkCellInventory.class` (`insert` returns 0 when `filterItem == null`; `storedItem = filterItem` on first modulating insert; non-compression inserts require `key.equals(filterItem)`; `STACK_LIMIT = Math.pow(2, 42)`; `getIdleDrain() = 5.0`; `getStatus`/tooltip logic), `BulkCellItem.class` (`getConfigInventory` 1 slot; tooltip strings), `assets/megacells/lang/en_us.json` (`Not Partitioned`, `Partitioned for`, `A lot.`), `data/megacells/recipes/cells/standard/bulk_item_cell.json`. `universalbulkcell-1.1.1-1.20.1.jar` → `assets/universalbulkcell/lang/en_us.json` (*"Unpartitioned - will lock onto the first thing inserted"*), `com/KYO297/UniversalBulkCell/Cell/BulkCellInventory.class` (`insert` sets `storageKey`/`filterKey` to the inserted key when empty; `getIdleDrain() = 2048.0`; `getAvailableStacks` uses `UInt128.longValue()`), `UInt128.class` (`insert`/`extract`/`isFull`/`longValue` returns `Long.MAX_VALUE` when not a long), `META-INF/mods.toml` (version 1.1.1). Pack: `kubejs/server_scripts/recipe_change/replace_items.js` (`megacells:bulk_item_cell`: `megacells:bulk_cell_component` → `megacells:cell_component_1m`), `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/universal_bulk_storage_cell.js`, `kubejs/server_scripts/recipe_change/remove_recipes.js` (neither bulk cell is removed).

## How many unique items the pack has

There is no single "unique item" number published by the pack, so here are the two usable counts:

- **Registered item/block IDs — ForgeBase 0.0.53.3 item index.** ForgeBase's item index says it is *"Everything Project Infinity 0.1 0.0.53.3 registers, as the running game reported it"*, and lists **53,867 rows** but only **32,217 unique IDs** across 449 pages. 21,647 IDs appear twice (they are the block items, listed both as item and as block) and 10,570 appear once. Of the unique IDs, about **1,421** are fluid-only blocks (`*_flowing`, `*_fluid_block`, `*_source` and the like), which leaves **≈30,800 item IDs** — **My inference** from that classification, not a registry measurement.
- **Item stack keys — the local instance's JEI log.** The 25 Dec 2026 launch log records JEI *"Adding 44710 ingredients"* / *"Added 44710 ingredients"*, followed by the pack's runtime removals (AlmostUnified duplicate hiding and the JEI config hides): 25,820 `ItemStack` ingredients and 252 `FluidStack` ingredients removed after that line (25,825 ItemStacks counting the earlier 5), which leaves about **18.6k ingredients** listed after hiding. The 44,710 count is **items + fluids combined** and counts stack variants, not just registry IDs; AE2 treats items with different NBT/components as separate keys (`AEItemKey` holds an interned tag and components), so **44,710 is the safer upper bound** for "distinct item keys a bulk cell might need to hold".

For sizing a bulk-cell wall, the useful bracket is therefore **≈30.8k item IDs, at most ≈44.7k item + fluid ingredient entries** before the pack hides anything. **My inference** — neither figure is a count of distinct AE2 `AEItemKey`s in the pack, because JEI's 44,710 also includes fluids and stack variants while 30.8k excludes fluid-only blocks.

> [!info] Sourced
> ForgeBase — Project Infinity 0.1 items index, <https://forgebase.johnhalls.com/projectinfinity/items> (pages 1–449, read 25 Dec 2026): header *"Everything Project Infinity 0.1 0.0.53.3 registers, as the running game reported it"*, *"Showing 1 to 120 of 53,867"*, and the item rows. Local instance `logs/latest.log` (launch 25 Dec 2026 04:44–04:45): `IngredientFilter: Adding 44710 ingredients`, `Added 44710 ingredients`, and the subsequent `Ingredients are being removed at runtime: …` lines (25,820 `net.minecraft.world.item.ItemStack` + 252 `net.minecraftforge.fluids.FluidStack`; a 5-ItemStack removal is logged earlier at 04:45:09). `appliedenergistics2-forge-15.4.12.jar` → `appeng/api/stacks/AEItemKey.class` (interned tag and components fields).

## Filling 4,752 drives — the arithmetic

| Setup | Slots | Against 32,217 unique item/block IDs | Against 44,710 JEI ingredients |
|---|---:|---:|---:|
| 4,752 ME Drives × 10 | **47,520** | +15,303 spare | +2,810 spare |
| 4,752 ME Extended Drives × 20 | **95,040** | +62,823 spare | +50,330 spare |

- **Every item type in the pack fits in 4,752 extended drives**, with about **50,000 cells to spare** even against the larger 44,710 ingredient count. Without upgrading, 47,520 still covers 44,710, but only by 2,810 — and that assumes one cell per stack variant, not just per registry ID. (**My inference** — multiplication and subtraction on the sourced counts above.)
- **Idle power scales with every mounted cell.** `DriveBlockEntity.updateState` sets the drive node's idle power to **2.0 AE/t** plus the sum of `getIdleDrain()` for every cell in its slots; the extended drive has 20 slots, so it sums 20 cells. The drain is added for a mounted cell whether it is empty or full (the handler is created for any valid cell), and for this arithmetic an empty slot adds nothing. Bottom line (**My inference**):
  - one full Extended Drive of MEGA Bulk Item Storage Cells: 2 + 20 × 5 = **102 AE/t**;
  - one full Extended Drive of Universal Bulk Storage Cells: 2 + 20 × 2,048 = **40,962 AE/t**;
  - all 4,752 extended drives full of MEGA bulk cells: 4,752 × 2 + 95,040 × 5 = **484,704 AE/t**;
  - all 4,752 extended drives full of Universal Bulk Cells: 4,752 × 2 + 95,040 × 2,048 = **194,651,424 AE/t** (≈194.7 million AE/t).
- **Channel load:** each drive is a channel-using device (`DriveBlockEntity` adds `GridFlags.REQUIRE_CHANNEL`), so 4,752 drives need 4,752 channels of controller capacity before any other device — this does not change when the drives are upgraded.
- The **self-allocating** part of the plan only applies to the Universal Bulk Storage Cell. With MEGA Bulk Item Storage Cells you would have to partition each of the 95,040 cells in a Cell Workbench to a chosen item first; an unpartitioned MEGA bulk cell stores nothing.

> [!info] Sourced
> `appeng/blockentity/storage/DriveBlockEntity.class` → `updateState` sets `setIdlePowerUsage(2.0 + Σ updateStateForSlot)`, `updateStateForSlot` returns `cell.getIdleDrain()` for every valid cell and `getMainNode()` has `GridFlags.REQUIRE_CHANNEL`; `getCellCount()` is overridden to 20 in `TileExDrive.class`. `getIdleDrain()` values: `megacells` `BulkCellInventory` = 5.0; `universalbulkcell` `BulkCellInventory` = 2048.0. The slot and power totals are **My inference** (arithmetic).

## Sources

| Source | Supports |
|---|---|
| `ExtendedAE-1.20-1.4.22-forge.jar` (local 0.0.53.3 instance) | `epp_intro/{extended_drive,upgrade_items}.md`; `data/expatternprovider/recipes/{ex_drive,ex_drive_upgrade}.json`; `TileExDrive.class` (`getCellCount()` = 20); `ItemDriveUpgrade.class` / `ItemUpgrade.class` (`useOn`, map hit, `shrink(1)`); `BlockBaseGui.class` (sneak returns `PASS`); `FCUtil.replaceTile` (old NBT → new block entity) |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | `drive.md` (10 slots; hoppers / AE2 busses), `storage_bus.md`; `DriveBlockEntity.class` (`CellValidInventoryFilter`, `updateState`, `getIdleDrain` summing); `AEBaseInvBlockEntity.class` (`ITEM_HANDLER` → `toItemHandler`); `StorageBusPart.class` (MEStorage capability, then `ForgeExternalStorageStrategy.createItem`); `AEItemKey.class` |
| `megacells-forge-2.4.6-1.20.1.jar` (local instance) | `BulkCellInventory.class`, `BulkCellItem.class`, lang tooltips, `bulk_item_cell.json` recipe |
| `universalbulkcell-1.1.1-1.20.1.jar` (local instance) | `BulkCellInventory.class`, `BulkCellItem.class`, `UInt128.class`, lang tooltips, `mods.toml` |
| Pack 0.0.53.3 files (local instance) | `config/expatternprovider-common.toml`; `kubejs/server_scripts/recipe_change/{replace_items,remove_recipes}.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/universal_bulk_storage_cell.js`; `defaultconfigs/ftbultimine/ftbultimine-server.snbt`; `Cyclic-1.20.1-1.13.7.jar` `PacketSwapBlock.class`; `buildinggadgets2-1.0.8.jar` lang (`Replace Blocks (WARNING: Voids Drops)`) |
| ForgeBase — Project Infinity 0.1 items index | <https://forgebase.johnhalls.com/projectinfinity/items> — 53,867 rows, 32,217 unique IDs, 0.0.53.3, read 25 Dec 2026 |
| Local instance `logs/latest.log` | Launch 25 Dec 2026: JEI 44,710 ingredients and the runtime removal counts |

## Related

- [[Applied Energistics]] — the AE2 hub: channels, power conversion, subnets
- [[Extended Pattern Provider]] — ExtendedAE's 36-slot pattern provider and the same upgrade-item mechanism
- [[Subnets]] — storage-bus pipe subnets
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
