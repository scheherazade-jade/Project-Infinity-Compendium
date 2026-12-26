---
type: reference
title: Wireless Crafting Terminal
summary: "The Wireless Crafting Terminal (ae2:wireless_crafting_terminal) is AE2's portable Crafting Terminal; AE2WTLib 15.3.3-forge gives it the Trash screen (27 temporary slots whose contents are deleted when the screen closes) and the Wireless Terminal Settings screen (Enable Pick Block, Craft if Missing, Restock, Magnet, Pickup to ME System), plus the Magnet Card and its filters."
keywords:
  - wireless crafting terminal
  - wireless crafting terminal trash
  - wireless crafting terminal settings
  - trash can
  - trash
  - terminal settings
  - wireless terminal settings
  - enable pick block
  - craft if missing
  - restock
  - magnet
  - magnet card
  - magnet filter
  - pickup to me system
  - pickup to me
  - wct
  - ae2wtlib
  - ae2 wireless terminals
  - wireless terminal
  - quantum bridge card
  - universal terminal
  - ae2
mod: Applied Energistics 2
mod_version: 15.4.12
mod_id: ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - mod/ae2
  - mod/ae2wtlib
  - ae2
  - guide
---

# Wireless Crafting Terminal

> [!abstract] In one line
> The **Wireless Crafting Terminal** (`ae2:wireless_crafting_terminal`) is AE2's portable Crafting Terminal; **AE2WTLib 15.3.3-forge** supplies the screen this pack uses, including the **Trash** button (a 27-slot delete screen) and the **Wireless Terminal Settings** button (Enable Pick Block, Craft if Missing, Restock, Magnet and Pickup to ME System).

The item and its recipes are **Applied Energistics 2 15.4.12** (`ae2:wireless_crafting_terminal`, "Wireless Crafting Terminal"). The screen and its two sub-screens — **Trash** and **Wireless Terminal Settings** — come from **AE2WTLib 15.3.3-forge** (`ae2wtlib`, display name "AE2WTLib"; the CurseForge project *Applied Energistics 2 Wireless Terminals*), which hooks AE2's WCT item and swaps its menu for the AE2WTLib WCT menu.

## On this page

- [[#At a glance]]
- [[#Getting one and opening it]]
- [[#The screen and its buttons]]
- [[#Trash can]]
- [[#Terminal settings]]
- [[#Magnet Card, filters and the magnet modes]]
- [[#Upgrades, range and power]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Question | Short answer |
|---|---|
| What is it? | `ae2:wireless_crafting_terminal` — **Wireless Crafting Terminal**, AE2's portable Crafting Terminal (AE2 15.4.12) |
| What draws the screen? | **AE2WTLib 15.3.3-forge** (`ae2wtlib`): `WCTMenu` + `WCTScreen`; the Wireless Universal Terminal's crafting view uses the same screen and buttons |
| **Trash button** | Trash-can icon, tooltip **Trash** → a separate screen titled **Trash** with a **27-slot (3×9) grid** above your inventory. Anything left in that grid when the screen closes is deleted and the grid is never saved to the terminal; no confirmation, no undo. |
| **Settings button** | Wrench icon, tooltip **Wireless Terminal Settings** → five tick boxes: **Enable Pick Block**, **Craft if Missing**, **Restock**, then under **Magnet Settings**: **Magnet**, **Pickup to ME System** |
| Where settings live | On the terminal item's NBT — `pick_block`, `craft_if_missing`, `restock`, `magnet_settings` — per terminal; each box saves the moment you click it |
| Magnet boxes need | A **Magnet Card** (`ae2wtlib:magnet_card`) in one of the WCT's 2 upgrade slots; without it the two magnet boxes do nothing and the Magnet Filter button is hidden |
| Getting one | Shaped `ae2:wireless_receiver` / `ae2:crafting_terminal` / `ae2:dense_energy_cell`, or shapeless `ae2:wireless_terminal` + `minecraft:crafting_table` + `ae2:calculation_processor`; both recipes are untouched by the pack |
| Link and power | Link at an **ME Wireless Access Point**; works within its range while the terminal and access point are powered; **1,600,000 AE** internal battery, recharged in an AE2 **Charger** |

> [!info] Sourced
> `ae2wtlib-15.3.3-forge.jar` → `META-INF/mods.toml` (mod id `ae2wtlib`, version `15.3.3-forge`, display name "AE2WTLib"); `assets/ae2/screens/wtlib/{wireless_crafting_terminal,trash,wireless_terminal_settings,magnet}.json`; `assets/ae2wtlib/lang/en_us.json` (`Trash`, `Wireless Terminal Settings`, `Magnet Filter`, the five tick-box labels); `de/mari_023/ae2wtlib/wct/{WCTScreen,WCTMenu,WCTMenuHost,TrashMenu,TrashScreen,WirelessTerminalSettingsScreen}.class`; `de/mari_023/ae2wtlib/wct/magnet_card/{MagnetHandler,MagnetMode,MagnetHost}.class`; `de/mari_023/ae2wtlib/AE2wtlibEvents.class`, `AE2wtlibTags.class`, `UpgradeHelper.class`. AE2WTLib source, tag `15.3.3-forge` (commit `c8d3396`, GitHub `Mari023/AE2WirelessTerminalLibrary`) → `WCTScreen.java`, `WCTMenu.java`, `WCTMenuHost.java`, `TrashMenu.java`, `TrashScreen.java`, `WirelessTerminalSettingsScreen.java`, `AE2wtlibEvents.java`, `AE2wtlibForge.java`, `MagnetHandler.java`, `MagnetMode.java`, `MagnetHost.java`, `UpgradeHelper.java`, `AE2wtlibTags.java`. `appliedenergistics2-forge-15.4.12.jar` → `appeng/items/tools/powered/WirelessCraftingTerminalItem.class`, `data/ae2/recipes/network/{wireless_crafting_terminal,upgrade_wireless_crafting_terminal}.json`, guide `assets/ae2/ae2guide/items-blocks-machines/wireless_terminals.md`. Pack: `config/ae2/common.json`, `config/de/mari_023/ae2wtlib.json5`, `kubejs/` (no WCT, Magnet Card or Quantum Bridge Card recipe change). Full source list in [[#Sources]].

## Getting one and opening it

- **Recipes (AE2 15.4.12, both kept by the pack).**
  - Shaped: `ae2:wireless_receiver` / `ae2:crafting_terminal` / `ae2:dense_energy_cell` stacked vertically → 1× `ae2:wireless_crafting_terminal`.
  - Shapeless: `ae2:wireless_terminal` + `minecraft:crafting_table` + `ae2:calculation_processor` → 1× `ae2:wireless_crafting_terminal` (the upgrade from the plain Wireless Terminal).
  - Pack check: no KubeJS script removes or replaces either recipe. The only pack scripts that name the WCT are the Universal Terminal uncrafter (returns `ae2:wireless_crafting_terminal` when a Universal Terminal containing the crafting terminal is uncrafted on a grindstone) and the creative-bin blacklist.
- **Linking.** Put the WCT in the link slot (top-right, marked with a terminal icon) of an **ME Wireless Access Point** on the target network. Its tooltip then shows **Linked** instead of **Unlinked**. AE2's guide: wireless terminals must be within range of a Wireless Access Point to function, and the access point needs a channel.
- **Opening.** Right-click while holding the WCT, or press AE2's **Open Wireless Terminal** key (`key.ae2.wireless_terminal`) with the WCT anywhere in your inventory. AE2WTLib's locator also finds it worn in a Curios slot (it adds the WCT to the `curios:curio` tag) and opens the same screen. If the terminal is unlinked, unpowered or out of range, AE2 reports **Unlinked**, **Device Not Powered** or **Out of Range**; if it leaves range or its network loses power while the menu is open, the menu stops being valid and AE2 closes it.
- **Universal Terminal.** The WCT is one of the terminals that AE2WTLib's **Wireless Universal Terminal** (`ae2wtlib:wireless_universal_terminal`) can hold. When the Universal Terminal's current terminal is the crafting terminal, the same WCT screen — settings, Magnet Filter and Trash buttons included — is what opens, and the settings are stored on the Universal Terminal's own item tag.

## The screen and its buttons

The WCT screen is AE2's **Crafting Terminal** screen with AE2WTLib's additions layered on:

- **From AE2's Crafting Terminal:** the ME storage list with search and sort / view-mode / type-filter / terminal-height buttons; the hammer button for the autocrafting status; the **3×3 crafting grid and result slot** that refill from ME storage (AE2's guide warns about shift-clicking the output); and the two buttons that empty the crafting grid into network storage or your inventory.
- **From AE2WTLib:** four armour slots and an off-hand slot down the left edge; a player preview; an upgrade panel (the WCT's **2 upgrade slots**) and a **singularity slot** on the right; and **three icon buttons in a row near the bottom-right** of the player-inventory area:
  1. **Wrench icon — Wireless Terminal Settings.** AE2WTLib's `Icon.MAGNET` constant points at AE2's `WRENCH` sprite (32, 64 in AE2's icon sheet). Tooltip: **Wireless Terminal Settings**. See [[#Terminal settings]].
  2. **Magnet-filter icon — Magnet Filter.** Shown only when a Magnet Card is installed. Tooltip: **Magnet Filter**. See [[#Magnet Card, filters and the magnet modes]].
  3. **Trash-can icon — Trash.** Tooltip: **Trash**. See [[#Trash can]].
- **On the Universal Terminal**, AE2WTLib adds its "open next Terminal" cycle button to the left toolbar.
- **Crafting grid persistence:** the WCT's crafting grid is stored on the terminal stack under the NBT key `craftingGrid`, and the pack's `config/ae2/client.json` leaves `clearGridOnClose` at `false`, so closing the screen does not empty the grid.

> [!info] Sourced — screen
> AE2WTLib jar → `assets/ae2/screens/wtlib/wireless_crafting_terminal.json` (`wirelessTerminalSettingsButton` right 84 / bottom 111, `magnetCardMenuButton` right 66 / bottom 111, `trashButton` right 48 / bottom 111; armour, off-hand, crafting-grid and singularity slots; `universal_terminal_with_viewcells.json` for the upgrade panel and singularity slot); `assets/ae2wtlib/lang/en_us.json`. AE2WTLib source tag `15.3.3-forge` → `WCTScreen.java` (`IconButton`s for settings → `new WirelessTerminalSettingsScreen(this)`, magnet filter → `openMagnetMenu()`, trash → `openTrashMenu()`; `setMagnetModeText()` hides the magnet filter button for `INVALID`/`NO_CARD`); `terminal/Icon.java` (`MAGNET = new Icon(32, 64, 16, 16, AE2_TEXTURE)`); `WCTMenuHost.java` (`craftingGrid` saved in `readFromNbt`/`saveChanges`). AE2 15.4.12 → `appeng/client/gui/Icon.java` (`WRENCH(32, 64)`); `appeng/client/gui/me/items/CraftingTermScreen.java` (`clearGridOnClose`); guide `assets/ae2/ae2guide/items-blocks-machines/terminals.md` (crafting-terminal UI, grid-clearing buttons, shift-click warning); `appeng/items/tools/powered/WirelessTerminalItem.java` (`getUpgrades` = 2 slots). Pack → `config/ae2/client.json` (`clearGridOnClose: false`).

## Trash can

**The Trash button opens a delete screen, not a storage slot.** What it does, in order:

1. Click the trash-can button on the WCT screen (tooltip **Trash**). The server opens AE2WTLib's `TrashMenu` and the client shows `TrashScreen`.
2. The screen is titled **Trash** and has a **3×9 grid of 27 slots** at the top, your player inventory and hotbar underneath, and a back tab (the WCT item icon) at the top right that returns to the terminal.
3. **Moving an item into the Trash grid removes it from your inventory but does not delete it yet.** While the screen is open the item sits in a temporary inventory and you can still take it back out.
4. **Anything still in the Trash grid when the screen closes is destroyed — permanently.** That includes pressing Escape or using the back tab. There is no confirmation prompt and no code path that returns the items.
5. **Reopening Trash always starts empty.** The trash is not stored on the terminal item and is not shared between terminals.

**Why it is a void:** the 27 slots belong to an in-memory `AppEngInternalInventory(this, 27)` created inside the `WCTMenuHost` that the Trash screen's menu builds when it opens. That host's NBT read/write (`readFromNbt` / `saveChanges`) saves only `viewcells`, `singularity` and `craftingGrid` — the trash inventory is never read from or written to the item. When the menu closes, the server drops the menu and its host, and the trash inventory with them.

> [!warning] Shift-clicking while the Trash screen is open
> **My inference** from AE2's code: `AEBaseMenu.quickMoveStack` treats every non-player slot in the open menu as a valid shift-click destination, and the 27 `AppEngSlot`s are the only non-player slots in `TrashMenu`. Shift-clicking a stack from your inventory on the Trash screen should therefore move it into the Trash grid, where it is deleted when the screen closes. Take the items back out (or use the back tab) if you do not want to lose them.

- **What it does not do:** the Trash screen never withdraws from or deletes anything in the ME network — it only voids what you put in its own slots; and it is not the wired Crafting Terminal's screen or AE2's Matter Condenser. Only the WCT screen (including the Universal Terminal's crafting view) has the button; AE2WTLib's other wireless terminal screens (pattern encoding, pattern access) do not.

> [!info] Sourced — trash
> AE2WTLib jar → `assets/ae2/screens/wtlib/trash.json` (`AE2WTLIB_TRASH` at left 8 / top 18 with grid `BREAK_AFTER_9COLS`; player inventory below; title `gui.ae2wtlib.trash` = "Trash"; `back` widget); `assets/ae2/screens/wtlib/wireless_crafting_terminal.json` (`trashButton` right 48 / bottom 111); `assets/ae2wtlib/lang/en_us.json`. AE2WTLib source tag `15.3.3-forge` → `WCTScreen.java` (trash button → `getMenu().openTrashMenu()`), `WCTMenu.java` (`openTrashMenu()` → `MenuOpener.open(TrashMenu.TYPE, getPlayer(), getLocator())`), `WCTMenuHost.java` (`private final AppEngInternalInventory trash = new AppEngInternalInventory(this, 27)`; `INV_TRASH` = `ae2wtlib:wct_trash`; `readFromNbt`/`saveChanges` handle only `viewcells`, `singularity`, `craftingGrid`), `TrashMenu.java` (one `AppEngSlot` per trash slot plus `createPlayerInventorySlots(playerInventory)`), `TrashScreen.java` (only the back button); `wct/WETScreen.java` / `wat/WATScreen.java` (no trash button). AE2 15.4.12 source → `appeng/menu/implementations/MenuTypeBuilder.java` (`open`: `locator.locate(player, hostInterface)` creates a fresh `WCTMenuHost` from the item each time, so the Trash menu's trash inventory is a new, empty one), `appeng/menu/AEBaseMenu.java` (`quickMoveStack`, `stillValid`), `appeng/util/inv/AppEngInternalInventory.java`.

## Terminal settings

The **Wireless Terminal Settings** screen (wrench-icon button on the WCT screen) holds five tick boxes, all **off by default**:

| Tick box | NBT key on the terminal | What it does |
|---|---|---|
| **Enable Pick Block** | `pick_block` | Turns world pick-block into an ME pull: middle-clicking a block whose item you are not carrying takes half a stack of it from the ME network and puts it in your hotbar (details below). |
| **Craft if Missing** | `craft_if_missing` | When pick-block finds none of that item in ME storage, opens the craft-amount screen for it (pre-filled with 1) if the network has a pattern. Greyed out and unusable unless **Enable Pick Block** is ticked. |
| **Restock** | `restock` | Shows "held + in ME" totals on your inventory item stacks, and tops up the item you right-click a block with or finish using to half a stack from ME (or banks the excess). |
| **Magnet** (under **Magnet Settings**) | `magnet_settings` (bit 0) | With a Magnet Card: pulls dropped items inside a box extending 16 blocks from you into your inventory (or into ME if the box below is also on). |
| **Pickup to ME System** (under **Magnet Settings**) | `magnet_settings` (bit 1) | With a Magnet Card: items you pick up go straight into ME storage instead of your inventory, subject to the Insert Filter. |

**How the settings screen works**

- It is a sub-screen of the WCT screen; the back tab (the WCT item icon) returns to the terminal.
- **Every tick box saves immediately when clicked.** `WirelessTerminalSettingsScreen.save()` writes all five values to the opened terminal item's tag and sends the whole tag to the server (`TerminalSettingsPacket`), which sets it on that terminal stack. There is no Apply button and no config file: the values are per terminal and travel with the item.
- The last two boxes sit under the **Magnet Settings** heading and share the `magnet_settings` byte (`MagnetMode`: 0 = Off, 1 = Pickup to Inventory, 2 = Magnet Off with Pickup to ME, 3 = Pickup to ME). Without a Magnet Card the game reads the mode as `NO_CARD`, so neither box does anything; clicking a box still writes the byte to the item, and that stored mode takes effect once a card is installed.
- Hotkeys: **Toggle Restock** (`key.ae2.ae2wtlib_restock`) flips `restock` and prints "Restock: On/Off"; **Toggle Magnet Card** (`key.ae2.ae2wtlib_magnet`) cycles the magnet mode; **Stow stack in hand into ME System** (`key.ae2.ae2wtlib_stow`) is separate from these settings.

**Enable Pick Block — the details**

- **Trigger:** middle-click (the pick-block key) while looking at a block, when the matching item is **not already anywhere in your inventory** — vanilla pick-block finds nothing and calls AE2WTLib instead. It does not fire in Creative or Spectator.
- **What happens on the server:** AE2WTLib needs a linked, in-range ME network behind a crafting terminal (the WCT, or a Universal Terminal with the crafting terminal). It picks the hotbar slot that `Inventory.getSuitableHotbarSlot()` returns; the stack in that slot (if any) must be **fully insertable into the ME network**, otherwise nothing happens. It takes `max(1, maxStackSize / 2)` of the looked-at block's item from ME — **32 for a 64-stack item** — puts that in the hotbar slot, and selects that slot.
- If the network has none of the item, nothing happens — unless **Craft if Missing** is also ticked.
- This is the **world** pick-block key. Middle-clicking an entry in the terminal's item list is AE2's own "pick block" shortcut (it opens the craft-amount screen for craftable items) and is not affected by this setting.

**Craft if Missing — the details**

- The tick box is greyed out (inactive) until **Enable Pick Block** is ticked; the server also checks `pick_block` first and returns if it is off.
- When pick-block finds zero of the item in ME storage, and the network's crafting service has at least one pattern producing that item, AE2WTLib opens AE2's **Craft Amount** menu with that item and amount **1** pre-filled. You choose the amount and submit the craft; it does not start an autocraft by itself.
- If the network has no pattern for the item, nothing happens.

**Restock — the details**

- **What it changes on screen:** while Restock is on and the crafting terminal is in range, item stacks in your inventory with a count other than 1 show the total you hold **plus** the amount available in the ME network in place of their own count. The server sends the available amount for each item type in your inventory every tick, and the client renders count + stored.
- **What tops the stack up:** two events top the item you are using up to **half its max stack** (`max(maxStackSize / 2, 1)` — 32 for 64-stack items):
  - right-clicking a block while holding the item (`PlayerInteractEvent.RightClickBlock`);
  - finishing using an item, such as eating (`LivingEntityUseItemEvent.Finish`).
- If the stack is below the target, the missing amount is withdrawn from the ME network; if it is above the target, the excess is inserted back into the network. It is **half a stack, not a full stack**, and it does not run in Creative. There are no other triggers — it is not a general "refill every stack after every change" effect.

The **Magnet** and **Pickup to ME System** boxes are covered in [[#Magnet Card, filters and the magnet modes]].

> [!info] Sourced — settings
> AE2WTLib jar → `assets/ae2/screens/wtlib/wireless_terminal_settings.json` (checkboxes `pickBlock` top 25, `craftIfMissing` top 41, `restock` top 57, `magnet` top 83, `pickupToME` top 98; `magnet_settings_title` at top 73); `assets/ae2wtlib/lang/en_us.json` (`Enable Pick Block`, `Craft if Missing`, `Restock`, `Magnet`, `Pickup to ME System`, `Restock: `, `On`/`Off`); `de/mari_023/ae2wtlib/wct/WirelessTerminalSettingsScreen.class`. AE2WTLib source tag `15.3.3-forge` → `WirelessTerminalSettingsScreen.java` (`save()` writes `pick_block`, `craft_if_missing`, `restock`, `magnet_settings` and sends `TerminalSettingsPacket`; `craftIfMissing.active = pickBlock.isSelected()`); `AE2wtlibTags.java` (NBT key names); `networking/c2s/TerminalSettingsPacket.java` (`host.getItemStack().setTag(buf.readNbt())`); `AE2wtlibEvents.java` (`pickBlock(ServerPlayer, ItemStack)`: `max(1, getMaxStackSize() / 2)`, `getSuitableHotbarSlot()`, simulated insert of the old stack, `CraftAmountMenu.open(player, locator, what, 1)`, `setCount` and hotbar selection; `restock(...)`: `max(getMaxStackSize() / 2, 1) - count`, extract/insert, `UpdateRestockPacket`); `AE2wtlibForge.java` (`PlayerInteractEvent.RightClickBlock` at `LOWEST` priority; `LivingEntityUseItemEvent.Finish`); `MagnetHandler.java` (`sendRestockAble(player, terminal)` and `sendRestockAble(player)`); `mixin/RestockRender.java` (count decoration replaced when count != 1, restock on and in range); `mixin/MinecraftMixin.java` (world pick-block; skipped in instabuild, spectator, or when `findSlotMatchingItem` found the item); `hotkeys/RestockHotkeyAction.java`; `UpgradeHelper.java`. AE2 15.4.12 source → `appeng/menu/me/crafting/CraftAmountMenu.java`. Pack → `kubejs/server_scripts/` (no script touches these settings; they live in item NBT).

## Magnet Card, filters and the magnet modes

- **Magnet Card** (`ae2wtlib:magnet_card`, "Magnet Card" — "Magnet upgrade for the Wireless Crafting Terminal"). Recipe: shaped 3×3 — top row `minecraft:redstone_block`, `ae2:annihilation_plane`, `minecraft:lapis_block`; middle row `minecraft:iron_block`, `ae2:advanced_card`, `minecraft:iron_block`; bottom row three `minecraft:iron_block` → 1× Magnet Card. A WCT can hold **one**, using one of its 2 upgrade slots. The pack does not change the recipe.
- **Without the card** `MagnetHandler.getMagnetMode` returns `NO_CARD`: the **Magnet** and **Pickup to ME System** boxes have no effect, the **Toggle Magnet Card** hotkey does nothing, and the **Magnet Filter** button is hidden.
- **With the card**, the **Magnet Filter** button appears on the WCT screen. It opens the **Magnet Filter** screen (`MagnetMenu` / `MagnetScreen`), which has two 3×9 grids of 27 config slots each:
  - **Pickup Filter** (top) and **Insert Filter** (bottom), each with a **Whitelist/Blacklist** toggle;
  - **Copy to Pickup** copies the Insert Filter into the Pickup Filter; **Copy to Insert** copies the Pickup Filter into the Insert Filter; **Switch Filters** swaps the two;
  - an **empty filter matches everything**, whichever mode it is in;
  - filters and modes are stored on the terminal item's NBT (`pickupConfig`, `insertConfig`, `pickupMode`, `insertMode`); an unset mode reads as Blacklist.
- **What the two boxes do:**
  - **Magnet** — each tick, for every dropped, alive item entity inside a box extending `magnetCardRange` blocks from the player's bounding box (`getBoundingBox().inflate(...)`; mod default 16.0, and the pack's `config/de/mari_023/ae2wtlib.json5` sets 16.0), if the stack matches the **Pickup Filter** in its mode and the entity does not carry the `PreventRemoteMovement` persistent tag, AE2WTLib calls `playerTouch(player)` on it — the vanilla pickup attempt. It is paused while you are **sneaking**. It runs from the WCT's item tick, so the WCT must be in your inventory or Curio slot and in range.
  - **Pickup to ME System** — AE2WTLib listens for `EntityItemPickupEvent`; when the box is on, the WCT is in range and the stack matches the **Insert Filter**, the stack is inserted into ME storage instead of your inventory. If the whole stack cannot be inserted (filter refuses or ME is full), whatever could not be inserted continues as a normal pickup. This applies to **any** pickup — magnet-pulled or picked up by hand.
- **Modes and hotkey cycle** (`magnet_settings` byte):

| Magnet box | Pickup to ME System box | Byte | Hotkey message |
|---|---|---|---|
| off | off | 0 | Off |
| on | off | 1 | Pickup to Inventory |
| on | on | 3 | Pickup to ME |
| off | on | 2 | Magnet Off, Pickup to ME |

  - The **Toggle Magnet Card** hotkey (`key.ae2.ae2wtlib_magnet`) cycles **Off → Pickup to Inventory → Pickup to ME → Magnet Off, Pickup to ME → Off**, showing the mode on the action bar as "Magnet Card: …".

> [!info] Sourced — magnet
> AE2WTLib jar → `assets/ae2wtlib/lang/en_us.json` (`magnetcard.desc.{off,inv,me,me_no_magnet}`, `magnetcard.hotkey`, `pickup_filter`/`insert_filter`, `whitelist`/`blacklist`, `copy_pickup`, `copy_insert`, `switch`, `gui.ae2wtlib.Magnet` = "Magnet Filter"); `assets/ae2/screens/wtlib/magnet.json`; `data/ae2wtlib/recipes/magnet_card.json`; `data/curios/tags/items/curio.json`. AE2WTLib source tag `15.3.3-forge` → `mixin/CraftingTerminalItemMixin.java` (`inventoryTick` → `MagnetHandler.handle`; `curioTick` → `inventoryTick`); `MagnetHandler.java` (`handle`, `handleMagnet`: `player.isShiftKeyDown()` guard, `player.getBoundingBox().inflate(AE2wtlibConfig.INSTANCE.magnetCardRange())`, `getPickupFilter().matchesFilter(...)`, `Platform.preventRemoteMovement` checks the `PreventRemoteMovement` persistent tag, `entityItemNearby.playerTouch(player)`; `saveMagnetMode` / `getMagnetMode` gate on the Magnet Card); `MagnetMode.java` (byte ids 0/1/2/3; `magnet()` = bit 0, `pickupToME()` = bit 1); `MagnetHost.java` (`ConfigInventory.configTypes(27)` × 2; `pickupMode`/`insertMode` booleans default false → BLACKLIST; `copyUp`/`copyDown`/`switchInsertPickup`); `MagnetMenu.java` / `MagnetScreen.java` (two 27-slot grids, mode toggles, copy and switch buttons); `AE2wtlibEvents.java` (`insertStackInME`); `AE2wtlibForge.java` (`EntityItemPickupEvent` handler cancels the pickup when the stack is fully inserted); `AE2wtlibConfig.java` (`magnetCardRange = 16.0`); `hotkeys/MagnetHotkeyAction.java`; `UpgradeHelper.java` (`Upgrades.add(MAGNET_CARD, WIRELESS_CRAFTING_TERMINAL, 1)`). AE2 15.4.12 source → `appeng/util/prioritylist/IPartitionList.java` (`matchesFilter`: an empty list always returns true). Pack → `config/de/mari_023/ae2wtlib.json5` (`magnetCardRange: 16.0`); `kubejs/` (no Magnet Card recipe change).

## Upgrades, range and power

- **Upgrade slots:** 2 (AE2's `WirelessTerminalItem.getUpgrades` returns `UpgradeInventories.forItem(stack, 2, …)`). AE2WTLib registers three cards for the WCT: **Energy Card** (max 2), **Quantum Bridge Card** (max 1) and **Magnet Card** (max 1) — any two fit in the 2 slots.
- **Energy Card** (`ae2:energy_card`): each card adds 1 to the max-power multiplier (`1 + cards`) and raises the charge rate (`800 + 800 × cards`). Base battery **1,600,000 AE** (`config/ae2/common.json` `battery.wirelessTerminal`), so two cards give 3× = **4,800,000 AE** (**My inference** — arithmetic on the 1.6M base). Recharge in an AE2 **Charger**.
- **Quantum Bridge Card** (`ae2wtlib:quantum_bridge_card`, max 1 — "Allows wireless terminals to connect to a quantum bridge, allowing for unlimited range"; recipe `ae2:fluix_pearl`, gap, `ae2:fluix_pearl` on the top row and `ae2:wireless_receiver` below): put a **Quantum Entangled Singularity** in the WCT's singularity slot with the same frequency as a **Quantum Network Bridge** whose grid is the one the WCT is linked to. `WTMenuHost.isQuantumLinked()` then passes while the bridge's grid equals the terminal's linked grid and that grid is powered; the bridge is looked up in the player's current dimension (so a Quantum Network Bridge of that frequency must be loaded there). Range checking accepts the terminal **anywhere — outside access-point range and in another dimension**. While it relies on the bridge (no access point in range) it drains **22.5 AE/t** (the bridge's 22 + the terminal's 0.5) and tops the WCT's battery up from the network while leaving at least half the network's stored power.
- **Access-point range:** an active **ME Wireless Access Point** on the same dimension and within range of the player is needed unless the terminal is quantum-linked. With the pack's AE2 defaults (`wirelessBaseRange` 16.0, `wirelessBoosterRangeMultiplier` 1.0, `wirelessBoosterExp` 1.5) the range is **16 + n^1.5 blocks**, where n is the number of Wireless Boosters in the access point — 16 blocks with none. The access point needs a channel.
- **Power drain:** while the terminal screen is open and within access-point range, the WCT's own battery drains at `wirelessTerminalDrainMultiplier × distance to the nearest usable access point` = **distance in blocks AE/t** at the pack's multiplier 1.0 — for example 10 blocks away = 10 AE/t (**My inference** — the formula is sourced; the multiplication is arithmetic).

> [!info] Sourced — upgrades, range and power
> AE2 15.4.12 source → `appeng/items/tools/powered/WirelessTerminalItem.java` (`getUpgrades` = 2, `getChargeRate`, `onUpgradesChanged` sets max-power multiplier, `getLinkedGrid`, `checkPreconditions`, `accessPoint` tag, `LINKABLE_HANDLER`); `appeng/items/tools/powered/WirelessCraftingTerminalItem.java`; `appeng/core/definitions/AEItems.java` (`ENERGY_CARD` = `new EnergyCardItem(p, 1)`; `WIRELESS_CRAFTING_TERMINAL` = `new WirelessCraftingTerminalItem(AEConfig.instance().getWirelessTerminalBattery(), p.stacksTo(1))`); `appeng/items/materials/EnergyCardItem.java`; `appeng/api/upgrades/Upgrades.java` (`getEnergyCardMultiplier`); `appeng/api/implementations/menuobjects/ItemMenuHost.java` (`drainPower` extracts from the item); `appeng/helpers/WirelessTerminalMenuHost.java` (`rangeCheck`, `getWapSqDistance`, `onBroadcastChanges`, `checkWirelessRange`, `drainPower`); `appeng/core/AEConfig.java` (`wireless_getDrainRate`, `wireless_getMaxRange`, `getWirelessTerminalBattery`); `appeng/blockentity/networking/WirelessAccessPointBlockEntity.java` (`getRange`, `getBoosters`); `appeng/menu/AEBaseMenu.java` (`setValidMenu`, `stillValid`). AE2 jar → guide `assets/ae2/ae2guide/items-blocks-machines/{wireless_terminals,wireless_access_point}.md`. AE2WTLib source tag `15.3.3-forge` → `UpgradeHelper.java` (Energy Card max 2, Quantum Bridge Card max 1, Magnet Card max 1 for the WCT); `terminal/WTMenuHost.java` (`isQuantumLinked`, `getQuantumBridge`, `recharge`, `setPowerDrainPerTick` → 22.5 when not in access-point range, `rangeCheck`); `terminal/ItemWT.java` (`getQEFrequency`, `getQuantumBridge`, `hasQuantumUpgrade`, `findQuantumBridge`); `wct/WCTMenuHost.java`; `mixin/CraftingTerminalItemMixin.java` (`curioTick`). AE2WTLib jar → `data/ae2wtlib/recipes/quantum_bridge_card.json`; `assets/ae2wtlib/lang/en_us.json` (`quantum_bridge_card.desc`). Pack → `config/ae2/common.json` (`battery.wirelessTerminal: 1600000`; `wireless`: `wirelessBaseCost 8.0`, `wirelessBaseRange 16.0`, `wirelessBoosterRangeMultiplier 1.0`, `wirelessBoosterExp 1.5`, `wirelessTerminalDrainMultiplier 1.0`; `"channels": "default"`).

## Sources

| Source | Supports |
|---|---|
| `ae2wtlib-15.3.3-forge.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml` (mod id `ae2wtlib`, version `15.3.3-forge`, display name "AE2WTLib"); `assets/ae2/screens/wtlib/{wireless_crafting_terminal,trash,wireless_terminal_settings,magnet}.json`; `assets/ae2wtlib/lang/en_us.json`; `de/mari_023/ae2wtlib/wct/{WCTScreen,WCTMenu,WCTMenuHost,TrashMenu,TrashScreen,WirelessTerminalSettingsScreen}.class`; `de/mari_023/ae2wtlib/wct/magnet_card/{MagnetHandler,MagnetMode,MagnetHost}.class`; `de/mari_023/ae2wtlib/wct/magnet_card/config/{MagnetMenu,MagnetScreen}.class`; `de/mari_023/ae2wtlib/AE2wtlibEvents.class`, `AE2wtlibForge.class`, `AE2wtlibTags.class`, `UpgradeHelper.class`, `client/AE2wtlibClient.class`; `de/mari_023/ae2wtlib/hotkeys/{RestockHotkeyAction,MagnetHotkeyAction,StowHotkeyAction}.class`; `data/ae2wtlib/recipes/{magnet_card,quantum_bridge_card}.json`; `data/curios/tags/items/curio.json` |
| AE2WTLib source, tag `15.3.3-forge` (commit `c8d33960a4487620fc8b4137d0ae097609284679`, GitHub `Mari023/AE2WirelessTerminalLibrary`) | `WCTScreen.java`, `WCTMenu.java`, `WCTMenuHost.java`, `TrashMenu.java`, `TrashScreen.java`, `WirelessTerminalSettingsScreen.java`, `MagnetHandler.java`, `MagnetMode.java`, `MagnetHost.java`, `MagnetMenu.java`, `MagnetScreen.java`, `AE2wtlibEvents.java`, `AE2wtlibForge.java`, `AE2wtlibTags.java`, `AE2wtlibConfig.java`, `UpgradeHelper.java`, `CraftingTerminalHandler.java`, `terminal/{WTMenuHost,ItemWT}.java`, `hotkeys/{RestockHotkeyAction,MagnetHotkeyAction,StowHotkeyAction}.java`, `mixin/{CraftingTerminalItemMixin,MinecraftMixin,RestockRender}.java`, `client/AE2wtlibClient.java`, `wut/{WUTHandler,ItemWUT}.java` |
| `appliedenergistics2-forge-15.4.12.jar` + AE2 source, tag `forge/v15.4.12` (commit `5a544ce4aa4d51a1e92a21d316bb89c4a5f4a75a`) | Jar → guide `assets/ae2/ae2guide/items-blocks-machines/{wireless_terminals,wireless_access_point,terminals}.md`; `data/ae2/recipes/network/{wireless_crafting_terminal,upgrade_wireless_crafting_terminal}.json`; `assets/ae2/lang/en_us.json`; `appeng/client/gui/Icon.class`. Source → `appeng/items/tools/powered/{WirelessCraftingTerminalItem,WirelessTerminalItem}.java`; `appeng/helpers/WirelessTerminalMenuHost.java`; `appeng/api/implementations/menuobjects/ItemMenuHost.java`; `appeng/core/AEConfig.java`; `appeng/blockentity/networking/WirelessAccessPointBlockEntity.java`; `appeng/menu/{AEBaseMenu,MenuOpener}.java`; `appeng/menu/implementations/MenuTypeBuilder.java`; `appeng/menu/me/crafting/CraftAmountMenu.java`; `appeng/client/gui/me/items/CraftingTermScreen.java`; `appeng/util/inv/AppEngInternalInventory.java`; `appeng/util/prioritylist/IPartitionList.java`; `appeng/core/definitions/AEItems.java`; `appeng/items/materials/EnergyCardItem.java`; `appeng/api/upgrades/Upgrades.java` |
| Pack 0.0.53.3 files (local instance) | `config/ae2/common.json` (`battery.wirelessTerminal: 1600000`; `wireless` block: `wirelessBaseCost 8.0`, `wirelessBaseRange 16.0`, `wirelessBoosterRangeMultiplier 1.0`, `wirelessBoosterExp 1.5`, `wirelessTerminalDrainMultiplier 1.0`; `"channels": "default"`); `config/ae2/client.json` (`clearGridOnClose: false`); `config/de/mari_023/ae2wtlib.json5` (`magnetCardRange: 16.0`); `kubejs/server_scripts/` (no removal or replacement for the WCT, Magnet Card or Quantum Bridge Card; `mods_recipes/ae2wtlib/wireless_universal_terminal_uncrafter.js` and `scripts/world_interaction_scripts/wireless_universal_terminal_uncrafter.js` only) |

## Related

- [[Applied Energistics]] — AE2 hub
- [[Channels and large networks]] — wireless options, access points and the Quantum Network Bridge
- [[Subnets]] — how an ME network is laid out behind the terminal
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
