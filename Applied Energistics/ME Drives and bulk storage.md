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
  - exchanging gadget
  - building gadgets 2
  - affect block entities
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
- [[#Partitioning a fluid cell]]
- [[#How many unique items the pack has]]
- [[#Filling 4,752 drives — the arithmetic]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| Upgrade placed ME Drives to ME Extended Drives in place? | **Yes**, two routes. **One at a time, keeps cells and settings:** ExtendedAE's **Drive Upgrade** (`expatternprovider:drive_upgrade`), **sneak + right-click** each ME Drive; one upgrade item per drive. **In bulk, empty drives only:** Building Gadgets 2's **Exchanging Gadget** with **Affect Block Entities** turned on swaps ME Drives for a sampled ME Extended Drive state in a shape; it copies only the block state (no cells, no priority) — see [[#Replacing empty drives in bulk with Building Gadgets 2's Exchanging Gadget]]. |
| Slots per drive | **ME Drive** (`ae2:drive`): **10**. **ME Extended Drive** (`expatternprovider:ex_drive`): **20** (`TileExDrive.getCellCount()` returns 20). |
| Insert cells into an Extended Drive through a Storage Bus? | **Yes**, the same as a normal ME Drive. Both expose their cell slots as a Forge item handler, and the Storage Bus wraps that handler; the Extended Drive simply has 20 slots. The bus sees the **cell items**, not the items stored inside the cells. |
| Does a MEGA Bulk Item Storage Cell auto-allocate to the first item? | **No.** It must be **partitioned** in a Cell Workbench first; an unpartitioned cell shows **Not Partitioned** and rejects every insert. It holds one item type per cell. |
| Do I need to fill all 63 Cell Workbench slots to partition a fluid cell? | **No.** A fluid cell holds up to 5 fluid types; one configured fluid slot is a full whitelist for that fluid (empty slots do not allow other fluids). The 63-slot grid is just the shared cell config UI. |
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

### Replacing empty drives in bulk with Building Gadgets 2's Exchanging Gadget

Once the drives are **empty**, the pack does have a bulk block swapper that works on block-entity blocks: **Building Gadgets 2's Exchanging Gadget** (`buildinggadgets2:gadget_exchanging`). It replaces blocks with a block state copied from a sample block, so it carries no cells or drive settings across — for empty ME Drives that is enough.

- **Copy the target state first.** Sneak + right-click a placed **ME Extended Drive** with the Exchanging Gadget: `GadgetExchanger.onShiftAction` stores `cleanBlockState(state)` on the gadget (`GadgetUtils.setBlockState`). `cleanBlockState` keeps the block's properties including `facing` and `spin`; its deny list only strips properties such as `waterlogged`, `lit`, `open` and age counters. Right-click without sneaking is the exchange (`onAction`).
- **Turn on "Affect Block Entities".** In the gadget's radial menu the setting `affecttiles` (**Affect Block Entities**, shown only for the Exchanging Gadget) defaults to off. `BaseMode.isExchangingValid` returns false for any block state where `hasBlockEntity()` is true unless that setting is on — and ME Drives and Extended Drives always have block entities. Without the toggle the gadget selects nothing.
- **Leave "Fuzzy" off** (the default). With Fuzzy off, `isExchangingValid` only accepts a candidate whose block state equals the block state under your crosshair, so pointing at an ME Drive selects only ME Drives with that exact state (including `facing`/`spin`) in the shape; cables and other blocks are skipped. Fuzzy on selects every non-air replaceable block in the shape.
- **What it costs and returns.** For each block, the exchange consumes the drops of the **new** state from your inventory (or bound inventory): the Extended Drive loot table gives 1× `expatternprovider:ex_drive`. It gives back the drops of the **old** state (`returnItems = true` for the Exchanging Gadget), so empty ME Drives come back as `ae2:drive` items. That is **4,752 Extended Drives** spent and **4,752 ME Drives** returned for 4,752 swaps (**My inference**).
- **No block-entity data is copied.** `ServerTickHandler.exchange` first replaces the old block with a `RenderBlock` ghost; when `RenderBlockBE` finishes, `setRealBlock` runs `level.setBlock(pos, Block.updateFromNeighbourShapes(targetBlock, level, pos), 3)` and the level creates a fresh `TileExDrive`. Drive priority, custom name and any cells are not carried over — a Drive Upgrade is the only route that keeps them. All replaced drives take the `facing`/`spin` of the sampled Extended Drive; an AE2 Drive does not connect to cables on its front face (`DriveBlockEntity.getGridConnectableSides` excludes the front), so use a sample with the same `facing`/`spin` as the drives you are replacing.
- **Shape and range.** The Exchanging Gadget's modes are **Surface**, **Vertical Column**, **Horizontal Row** and **Grid**. Surface builds a flat square on the face you click, with side `2 × (range ÷ 2) + 1`; the gadget range is clamped 1–15, so at range 14–15 one click covers a **15 × 15 = 225-block** square. 4,752 drives at 225 per click is at least **22 clicks** (**My inference**).
- **Energy.** `config/buildinggadgets2-common.toml` sets the Exchanging Gadget `maxPower = 500000` and `baseCost = 100` FE per exchanged block. One full charge covers 5,000 blocks; 4,752 exchanges cost **475,200 FE**, so one full charge is enough (**My inference**).
- **Linking to AE2.** Put the Exchanging Gadget in the link slot of an **ME Wireless Access Point** (`WirelessAccessPointMenu` calls the gadget's AE2 grid-linkable handler; `AE2Methods$LinkableHandler` stores the access point position as `boundPos`). With that link, `AE2Methods.checkAE2ForItems` pulls the Extended Drives from ME storage and `insertIntoAE2` inserts the returned ME Drives back into it — useful because 4,752 items do not fit in the player's 36 inventory slots.
- **The swap is not instant.** Each old block becomes a `RenderBlock` ghost for roughly 40 ticks (~2 s) before `setRealBlock` places the Extended Drive, and a 225-block Surface click is queued at 5 blocks per tick (`ServerTickHandler`: `min(max(floor(size / 300), size < 60 ? 1 : 5), 50)` per tick). The drive is offline while it is a ghost (**My inference**).

What still does **not** work on block entities:

- **Cyclic's Exchange Scepter** (`cyclic:replace_scepter`, "Building Scepter (exchange)") skips every position that has a block entity: `PacketSwapBlock` checks `level.getBlockEntity(pos) != null` and continues past it. It will not touch drives even when they are empty.
- **Building Gadgets 2 Copy/Paste**'s **Replace Blocks (WARNING: Voids Drops)** is a template paste, not the Exchanging Gadget's in-place swap.
- **FTB Ultimine**'s right-click support in `ftbultimine-server.snbt` is limited to `right_click_axe`, `right_click_hoe`, `right_click_shovel` and `right_click_harvesting` (the last is `false`); it has no generic right-click-with-any-item mode, so it cannot apply Drive Upgrades in a batch.
- Nothing in the pack removes the Exchanging Gadget's recipe (`buildinggadgets2:gadget_exchanging`: 4 iron ingots, 1 redstone, 2 diamonds, 2 lapis in `iri` / `dld` / `ili`; the pack's `buildinggadgets2:deny` tag adds no AE2 or ExtendedAE blocks).

If you use the one-at-a-time **Drive Upgrade** route instead, 4,752 drives need **4,752 sneak + right-clicks** and the materials are **4,752 Capacity Cards, 9,504 fluix dust and 9,504 glass cables** (Recipe counts × 4,752 — **My inference**).

> [!warning] Correction — 25 Dec 2026
> This note first said no bulk block swapper in the pack handles block entities. That was incomplete: Building Gadgets 2's **Exchanging Gadget** does exchange block-entity blocks once **Affect Block Entities** is enabled, but it copies only the block state, so it is an option for **empty** drives only. The Cyclic Exchange Scepter and FTB Ultimine checks above are unchanged.

### Using it on ME Drives: right-click opens the drive GUI

- **Why right-click opens the drive:** AE2's ME Drive block consumes a normal right-click to open its GUI before Building Gadgets 2's gadget action runs (`BaseGadget.m_7203_` acts on the right-click that survives the block interaction). **Left-click is never the gadget action** — BG2 gadgets use right-click. Sneak-right-click bypasses the drive GUI, but on the gadget that is the **sample** action (`onShiftAction`), or **Bind Inventory** if the `bind` setting is enabled.
- **Correct sequence on a drive wall:**
  1. Charge the gadget (it needs FE) and make sure **Bind Inventory** is off while sampling.
  2. **Sneak + right-click a placed ME Extended Drive** to copy the target block state. Use an Extended Drive, not a normal ME Drive; the copied state includes `facing` and `spin`.
  3. Hold the **Settings Menu** key (**default `G`**) and, in the radial menu, turn on **Affect Block Entities** and leave **Fuzzy** off (default); choose the shape/range.
  4. Look at the ME Drives, use the **Anchor** keybind (Controls → Building Gadgets 2 → Anchor; guide: *"lock in the block you're looking at"*) to pin the preview on the drive area, then **right-click air or a non-GUI block** to run the exchange. The anchor is the way around the drive GUI intercepting right-click; the guide says *"You can right click at any time to build the structure when it is anchored."* *(If you right-click the drive itself, its GUI opens again.)*
  5. Check the ghost preview: red overlay means missing Extended Drive items or FE; nothing selected usually means **Affect Block Entities** is still off.
- **If exchanging doesn't start:** verify FE, `affecttiles` on, Fuzzy off for an exact-state ME Drive wall, and enough `expatternprovider:ex_drive` items in inventory or the AE2-bound inventory. Undo with the Exchanging Gadget needs the original items (empty ME Drives return as `ae2:drive`).

> [!note] Personal note — Scheherazade
> **Confirmed in game, 25 Dec 2026:** the simplest fix is to **back away from the drive**. The Exchanging Gadget can target blocks beyond vanilla right-click interaction range, so walking backwards until you can no longer open the ME Drive's GUI (but can still see/target the drive with the gadget preview) lets right-click run the exchange directly — no anchor needed. The same should apply to any right-click-able block. The code supports this: `BaseGadget.m_7203_` traces with `VectorHelper.getLookingAt(player, stack)` up to `Config.RAYTRACE_RANGE` = **32 blocks** (pack `config/buildinggadgets2-common.toml` `rayTraceRange = 32`), while vanilla block interaction is only about 4.5 blocks — the gap between those two ranges is the window where the block's GUI cannot intercept the click.

> [!info] Sourced — using the Exchanging Gadget
> `buildinggadgets2-1.0.8.jar` → `common/items/BaseGadget.class` (`m_7203_` = right-click `use`: sneaking + `bind` → `bindToInventory`; sneaking → `onShiftAction`; otherwise `onAction`; returns PASS when looking at air with no anchor); guide entries `assets/buildinggadgets2/patchouli_books/buildinggadgets2book/en_us/entries/{exchanginggadget,basics,mech_anchor,mech_bindinv}.json` (Shift-right-click to set the block to exchange to; default settings key `g`; anchor then right-click anywhere; Bind Inventory shift-right-click); `client/KeyBindings.class` (settings/undo/anchor/range key mappings). 

> [!info] Sourced — Exchanging Gadget
> `buildinggadgets2-1.0.8.jar` → `assets/buildinggadgets2/lang/en_us.json` (`gadget_exchanging`, `buildinggadgets2.screen.affecttiles`, `Replace Blocks (WARNING: Voids Drops)`); `data/buildinggadgets2/recipes/gadget_exchanging.json`; `data/buildinggadgets2/tags/blocks/deny.json`; `common/items/{GadgetExchanger,BaseGadget}.class` (`onShiftAction` copies state; `onAction` → `BuildingUtils.exchange(level, player, list, hitPos, stack, true, true)`); `util/BuildingUtils.class` (`exchange`, `removeStacksFromInventory`, `giveItemToPlayer`, AE2 checks via `AE2Methods`); `common/events/{ServerTickHandler,ServerBuildList}.class` (`exchange`: consumes new-state drops, returns old-state drops, places `RenderBlock`, `setBlock(..., 3)`); `common/blockentities/RenderBlockBE.class` (`tickServer` → `setRealBlock`); `util/modes/BaseMode.class` (`isExchangingValid`: `hasBlockEntity()` + `affecttiles`; Fuzzy off compares to looking-at state); `util/modes/Surface.class` (`getSquareArea`); `util/GadgetUtils.class` (`isValidBlockState`, `cleanBlockState`, `DENY_PROPERTIES`); `util/GadgetNBT.class` (`getToolRange` 1..15, `getSetting`); `client/screen/ModeRadialMenu.class` (`affecttiles` toggle for `GadgetExchanger`); `integration/AE2Methods*.class` (IWirelessAccessPoint ME storage extract/insert); `api/gadgets/GadgetModes$2.class` (Surface, VerticalColumn, HorizontalRow, Grid). `appliedenergistics2-forge-15.4.12.jar` → `appeng/menu/implementations/WirelessAccessPointMenu.class` (linkable in/out slot calls `GridLinkables.link`), `appeng/api/features/GridLinkables.class`. Pack: `config/buildinggadgets2-common.toml` (`exchanging_gadget maxPower = 500000`, `baseCost = 100`; `rayTraceRange = 32`); `kubejs/server_scripts/tags.js` (`buildinggadgets2:deny` has no AE2 or ExtendedAE drive); `kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js` (gadget_exchanging recipe untouched).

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

## Partitioning a fluid cell

**You do not need to fill all 63 Cell Workbench slots.** A **64k ME Fluid Storage Cell** can hold up to **5 distinct fluid types** (the AE2 guide's fluid-cell limit; item cells are the ones with 63), and the Cell Workbench's 63-slot grid is just AE2's fixed config inventory shared by all cell types (`CellConfig.create` always makes 63 slots; the cell's `BasicCellInventory` clamps `maxItemTypes` to `getTotalTypes()` = 5).

- **Set one slot to the fluid and stop.** The partition filter is built from the **non-empty** config slots (`configInventory.keySet()`), and `BasicCellInventory.insert` calls `partitionList.matchesFilter(key, WHITELIST)`. Once at least one key is configured, the list is non-empty and any key not listed is rejected (`IPartitionList.matchesFilter` returns false for unlisted keys when the list is non-empty); empty slots are **not wildcards** and do not allow other fluids. Leaving the other 62 slots empty is the normal way to partition a fluid cell to one liquid.
- **How to put the fluid in the slot:** drag the fluid from JEI/REI, or **right-click the slot with a fluid container** (bucket/tank) — the workbench sets the fluid as the filter rather than the bucket/tank item. (The guide documents both.)
- **Capacity note:** a 64k fluid cell is 65,536 bytes; the guide's ratio is 8 buckets per byte, so it holds on the order of **524,288 buckets** of one fluid before type overhead (**My inference** from the guide's bytes/types rule). If "not too much" truly means small, the 1k/4k/16k fluid cells are the smaller tiers.
- **Alternative if you do not want a partitioned cell at all:** use a Storage Bus with a fluid filter on whatever fluid storage you prefer; but for a cell that only accepts your liquid, the one-slot Cell Workbench partition is already sufficient. (Fuzzy cards are not available on fluid cells per the guide.)

> [!info] Sourced — fluid cell partitioning
> `appliedenergistics2-forge-15.4.12.jar` → guides `assets/ae2/ae2guide/items-blocks-machines/{cell_workbench,storage_cells}.md` ("Fluid storage cells can hold up to 5 distinct types of fluids"; "Right-click with a fluid container … to set that fluid as a filter"; drag from JEI/REI); `appeng/items/storage/BasicStorageCell.class` (`getConfigInventory` → `CellConfig.create(keyType.filter(), stack)`); `appeng/items/contents/CellConfig.class` (`create` always uses 63 config slots); `appeng/me/cells/BasicCellInventory.class` (ctor builds partition list from `configInventory.keySet()`; `insert` rejects keys failing `partitionList.matchesFilter(key, WHITELIST)`; `maxItemTypes` = `min(getTotalTypes, 63)`); `appeng/util/prioritylist/IPartitionList.class` (`matchesFilter`: empty list → match; non-empty whitelist → only listed keys); `assets/ae2/ae2guide/ae2-mechanics/bytes-and-types.md` (8 buckets per byte for fluids).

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
- **Bulk swap cost (Exchanging Gadget):** 4,752 blocks × 100 FE = 475,200 FE (one full 500,000 FE charge) and 4,752 `expatternprovider:ex_drive` items consumed; 4,752 `ae2:drive` items returned; at least 22 clicks at the 15 × 15 Surface maximum (**My inference**).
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
| `buildinggadgets2-1.0.8.jar` (local instance) | `GadgetExchanger`, `BaseGadget`, `BuildingUtils`, `ServerTickHandler`, `ServerBuildList`, `RenderBlockBE`, `BaseMode`, `Surface`, `GadgetUtils`, `GadgetNBT`, `ModeRadialMenu`, `AE2Methods`, `GadgetModes$2`; `gadget_exchanging.json`; lang (`Affect Block Entities`); `deny.json` |
| `appliedenergistics2-forge-15.4.12.jar` — Wireless Access Point link slot | `WirelessAccessPointMenu.class` (linkable in/out slot → `GridLinkables.link`), `GridLinkables.class`, `RestrictedInputSlot$PlacableItemType` (`GRID_LINKABLE_ITEM`), lang (`ME Wireless Access Point`) |
| Pack 0.0.53.3 files (local instance) | `config/expatternprovider-common.toml`; `config/buildinggadgets2-common.toml` (`exchanging_gadget maxPower = 500000`, `baseCost = 100`); `kubejs/server_scripts/recipe_change/{replace_items,remove_recipes}.js`; `kubejs/server_scripts/tags.js` (`buildinggadgets2:deny`); `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/universal_bulk_storage_cell.js`; `defaultconfigs/ftbultimine/ftbultimine-server.snbt`; `Cyclic-1.20.1-1.13.7.jar` `PacketSwapBlock.class`; `buildinggadgets2-1.0.8.jar` lang (`Replace Blocks (WARNING: Voids Drops)`) and Exchanging Gadget classes listed above |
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
