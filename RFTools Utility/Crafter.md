---
type: reference
title: Crafter (RFTools Utility)
summary: "The RFTools Utility Crafter: its 26 input-buffer and 4 output-buffer slots, what automation (AE2 import/export buses, pipes, hoppers) may insert into and extract from, and how the Ext / Int / ExtC craft mode decides where the result and the crafting remainder (bucket, spent infusion crystal) go."
keywords:
  - rftools crafter
  - rftoolsutility crafter
  - crafter
  - rftools utility
  - craft mode
  - extc
  - ext
  - int
  - input buffer
  - output buffer
  - import bus
  - export bus
  - fuzzy card
  - infusion crystal
  - crafting remainder
mod: RFTools Utility
mod_version: 1.20-6.0.11
mod_id: rftoolsutility
block_id: rftoolsutility:crafter1
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/rftoolsutility
  - automation
  - machine
  - guide
---

# Crafter (RFTools Utility)

> [!abstract] In one line
> The RFTools Utility Crafter: its 26 input-buffer and 4 output-buffer slots, what automation (AE2 import/export buses, pipes, hoppers) may insert into and extract from, and how the Ext / Int / ExtC craft mode decides where the result and the crafting remainder (bucket, spent infusion crystal) go.

RFTools Utility's **Crafter** is a machine that runs vanilla crafting recipes without a player. It is not a plain inventory: only the 4-slot **output buffer** can be pulled from by automation, and the 26-slot **input buffer** can only be pushed into. The per-recipe **craft mode** decides whether the craft's result and its crafting remainders (an empty bucket, a spent infusion crystal) land in the output buffer or stay inside the input buffer.

## On this page

- [[#At a glance]]
- [[#Slot layout]]
- [[#What automation can and cannot reach]]
- [[#Craft modes — Ext, Int and ExtC]]
- [[#Hooking it up to AE2]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | RFTools Utility **1.20-6.0.11** (`rftoolsutility-1.20-6.0.11.jar`); item handler classes come from mcjtylib **1.20-8.0.12** |
| Blocks | `rftoolsutility:crafter1` (2 recipes), `crafter2` (4 recipes), `crafter3` (8 recipes) — in-game names Crafter Tier 1/2/3 |
| Slots | 41 container slots (0–40) plus the player inventory: 9 recipe ghosts, 1 result preview, 26 input buffer, 4 output buffer, 1 filter module |
| Result of a craft | Goes to the **output buffer** (slots 36–39) in `Ext` and `ExtC`; stays in the **input buffer** (slots 10–35) in `Int` |
| Crafting remainder (bucket, crystal) | Goes to the **output buffer** only in `Ext`; stays in the **input buffer** in `Int` **and `ExtC`** |
| Automation insert | Input-buffer slots 10–35 only |
| Automation extract | Output-buffer slots 36–39 only |
| Filter module | Slot 40, takes `rftoolsutility:filter_module`; its filter applies to the GUI's input-buffer slots |

## Slot layout

`CrafterContainer.CONTAINER_FACTORY` defines the slots (`generic().in()` / `generic().out()` are the two `SlotDefinition` flags automation reads):

| Slots | Count | What it is | Automation insert | Automation extract |
|---|---|---|---|---|
| 0–8 | 9 | Recipe ghost grid (3×3) — the recipe the machine remembers | no | no |
| 9 | 1 | Recipe result preview (ghost output — shows the result, never holds a real item) | no | no |
| 10–35 | 26 | **Input buffer** — ingredients; also where `Int` results and `Int`/`ExtC` remainders are placed | **yes** | no |
| 36–39 | 4 | **Output buffer** — where `Ext`/`ExtC` results (and `Ext` remainders) are placed | no | **yes** |
| 40 | 1 | Filter module slot (`rftoolsutility:filter_module` only) | no | no |
| 41+ | 36 | Player inventory and hotbar (GUI only) | — | — |

The manual's page says *"There are 26 input slots (for ingredients) and 4 output slots"*.

## What automation can and cannot reach

The capability the Crafter gives other blocks is **`AutomationFilterItemHander`** (mcjtylib), a thin wrapper over the machine's `GenericItemHandler`:

- `insertItem(slot, …)` is refused unless `canAutomationInsert(slot)` — which is `ContainerFactory.isInputSlot(slot)` → `SlotDefinition.isInput()` (the `.in()` slots **10–35**).
- `extractItem(slot, …)` returns an empty stack unless `canAutomationExtract(slot)` — `ContainerFactory.isOutputSlot(slot)` → `SlotDefinition.isOutput()` (the `.out()` slots **36–39**).

So a pipe, hopper, AE2 **Import Bus** or AE2 **Storage Bus** on a Crafter can only ever pull from the 4 output-buffer slots; anything sitting in the 26 input-buffer slots cannot be extracted by automation at all.

Two GUI features do **not** restrict automation insertion: the **Remember** button (R, locks a buffer slot to the remembered item) and the **Filter Module** both act in `CrafterBaseTE.isItemValidForSlot`, while automation goes through `GenericItemHandler.isItemValid`, which returns `true` for every slot. They limit what the *player* can put in through the GUI.

## Craft modes — Ext, Int and ExtC

Each recipe has its own **craft mode**, chosen in the Crafter GUI (`Ext` / `Int` / `ExtC` choice). Changing it takes effect only after pressing **Apply** (the choice's own tooltip says *"press Apply after changing"*). A new recipe defaults to **Ext**.

The GUI tooltips (`assets/rftoolsutility/gui/crafter.gui`) describe the three choices:

| Choice | GUI tooltip | Where the craft **result** goes | Where each **crafting remainder** goes |
|---|---|---|---|
| **Ext** | "Result of crafting operation will go to output buffer" | Output buffer 36–39 (extractable) | Output buffer 36–39 (extractable) |
| **Int** | "Result of crafting operation will stay in input buffer" | Input buffer 10–35 (internal only) | Input buffer 10–35 (internal only) |
| **ExtC** | "Result of crafting operation will go to output buffer but remaining items (like buckets) will stay in input [buffer]" | Output buffer 36–39 (extractable) | **Input buffer 10–35 (internal only)** |

In the code, `CrafterBaseTE.craftOneItem` places the assembled result with `placeResult(craftMode, …)`, then places every non-empty stack from `recipe.getRemainingItems(workInventory)` with `placeResult(craftMode == EXTC ? INT : craftMode, …)`. `placeResult` inserts into slots **10–35** when the mode is `INT`, otherwise into **36–39** (`InventoryTools.insertItemRanged`). If any of those inserts does not fit, the whole craft is rolled back (`UndoableItemHandler.restore()`).

> [!warning] The ExtC symptom: result leaves, remainder is stuck
> With **ExtC**, what the recipe makes goes to the 4-slot output buffer (so an Import Bus pulls it normally) while the crafting remainder — an empty bucket, a spent infusion crystal — is put in the 26-slot input buffer, which no import bus, storage bus or pipe can extract from. Set the recipe to **Ext** if automation should collect the remainder. In **Int** nothing leaves by automation: the result is kept inside the input buffer for a later recipe in the same Crafter.

Leftovers in the input buffer are not lost: the Crafter consumes them like any other input if they match a later recipe's ingredient (`Ingredient.test` matches on item, so a damaged catalyst such as an infusion crystal still counts for a tag- or item-based ingredient).

## Hooking it up to AE2

- **Feed ingredients with an Export Bus** (or any pipe) on the Crafter: it can only insert into the input buffer (10–35).
- **Collect results with an Import Bus** on the Crafter: it can only extract from the output buffer (36–39).
- **Remainders that change each craft need the Fuzzy Card.** AE2's filter key is the whole item stack, damage included. The Infusion Crystal returned from a craft has its damage raised by 1 each time (see [[Mystical Agriculture#The Infusion Crystal]]), so it is a different AE2 key every craft. With a **Fuzzy Card** in the **Import Bus** — not the Export Bus — and its **Fuzzy Comparison** left on **Match Any** (the bus's default, `FuzzyMode.IGNORE_ALL`), every damage value matches the pristine crystal in the filter. The other modes compare damage: "Split Damaged Items" (`PERCENT_99`, break point 0) matches only the same damage, and the "Split Damage at 25/50/75%" modes match only the side of the damage split the filter entry falls in. Without the fuzzy card the filter matches exact damage only.
- **Do not put the same item in the Import Bus and the Export Bus of the same network.** The Import Bus puts what it pulls into the network's storage; the Export Bus takes from that same storage and pushes it out. With the same item in both filters the Export Bus immediately sends back out what the Import Bus just collected, so the item looks as if it was never imported. Put the recycled item in only one bus's filter, or keep the feed and the collection on different routes. See [[Subnets#Common mistakes]].
- A processing pattern's result has to be **inserted** into the ME network to complete the craft — an Import Bus on the Crafter's output side does that; a Storage Bus on the Crafter only sees storage. See [[Subnets#The result must enter the network]].

## Sources

> [!info] Sourced
> - `rftoolsutility-1.20-6.0.11.jar` → `assets/rftoolsutility/gui/crafter.gui` (the `internal` choicelabel bound to `craftMode`, its choices `Ext` / `Int` / `ExtC` and their tooltips, the `keep` choices, the `apply` button); `assets/rftoolsbase/patchouli_books/manual/en_us/entries/machines/crafter.json` ("There are 26 input slots (for ingredients) and 4 output slots", the Remember/Forget buttons, infusion bonus, Filter Module); `assets/rftoolsutility/lang/en_us.json` (`crafter1`–`crafter3` names and "handle up to 2 / 4 / 8 recipes"); `assets/rftoolsutility/models/block/crafter{1,2,3}.json` and `data/rftoolsutility/advancements/recipes/rftoolsutility/crafter{1,2,3}.json`.
> - Bytecode, `rftoolsutility-1.20-6.0.11.jar` → `mcjty/rftoolsutility/modules/crafter/blocks/CrafterContainer` (`CONTAINER_FACTORY`: `ghost` box 0–8, `ghostOut` slot 9, `generic().in()` box 10 (13 cols × 2 rows), `generic().out()` box 36 (2 × 2), `specific(FilterModuleItem)` slot 40, player slots from 41); `CrafterBaseTE` (`placeResult`: `INT` → 10–35 else 36–39 via `InventoryTools.insertItemRanged`; `craftOneItem`: result placed with `craftMode`, remainders placed with `craftMode == EXTC ? INT : craftMode`, rollback via `UndoableItemHandler.restore()`; `isItemValidForSlot`; `@Cap(ITEMS_AUTOMATION)` field `items`); `CrafterBlockTileEntity{1,2,3}` (constructor passes 2 / 4 / 8 recipes); `mcjty/rftoolsutility/modules/crafter/data/{CraftMode,CraftingRecipe}` (`CraftMode` enum EXT, INT, EXTC; a fresh `CraftingRecipe` starts at `CraftMode.EXT` and `KeepMode.ALL`; the mode is saved in the crafter's NBT as the `Int` byte).
> - Bytecode, `mcjtylib-1.20-8.0.12.jar` → `mcjty/lib/tileentity/GenericTileEntity` (`@Cap(type = ITEMS_AUTOMATION)` exposes `AutomationFilterItemHander`); `mcjty/lib/container/AutomationFilterItemHander` (`canAutomationInsert` → `ContainerFactory.isInputSlot`, `canAutomationExtract` → `ContainerFactory.isOutputSlot`); `mcjty/lib/container/ContainerFactory` (`isInputSlot` / `isOutputSlot` → `SlotDefinition.isInput()` / `isOutput()`); `mcjty/lib/container/GenericItemHandler` (`isItemValid` returns `true`; `getSlotLimit` 64).
> - Bytecode and guide, `appliedenergistics2-forge-15.4.12.jar` → `appeng/parts/automation/IOBusPart` (`getFilter` uses the `FUZZY_CARD` only when installed and reads `Settings.FUZZY_MODE`, registered with default `FuzzyMode.IGNORE_ALL`); `appeng/api/config/FuzzyMode` and `appeng/util/prioritylist/FuzzyPriorityList` / `FuzzySearch` / `KeyCounter` (the fuzzy comparison works on item damage); `appeng/parts/automation/ImportBusPart` ("pushes them into network storage") and `ExportBusPart` ("pulls items and fluids from network storage") — neither has a loop guard; guide pages `assets/ae2/ae2guide/items-blocks-machines/{import_bus,export_bus}.md`.

## Related

- [[Applied Energistics]] — the AE2 hub note
- [[Subnets]] — the import bus / export bus same-item loop is listed under [[Subnets#Common mistakes]]
- [[Mystical Agriculture]] — the Infusion Crystal: 1000 uses, returned damaged by 1 per craft
- [[Potion Brewer]] — another AE2 subnet automation build (Import Bus on the output face)
- [[Home]]
