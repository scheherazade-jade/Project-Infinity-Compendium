---
type: block
title: Crafting Core
summary: "Extended Crafting Combination Crafting: Core, pedestals in a 7x7 area, FE cost and the pack's uses."
keywords:
  - crafting core
  - extended crafting
  - combination crafting
  - pedestal
  - endgame
mod: Extended Crafting
mod_version: 1.20.1-6.2.0
block_id: extendedcrafting:crafting_core
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - mod/extended-crafting
  - combination-crafting
---

# Crafting Core

> [!abstract] In one line
> Extended Crafting Combination Crafting: Core, pedestals in a 7x7 area, FE cost and the pack's uses.

The **Crafting Core** (`extendedcrafting:crafting_core`) is the centre block of Extended Crafting's **Combination Crafting** system. There is no fixed multiblock: place a Crafting Core, put one item on it, put the remaining ingredients on **Pedestals** within a **7×7 area on the same Y level**, and feed the Core **FE**. It starts crafting by itself and replaces the centre item with the result.

## On this page

- [[#At a glance]]
- [[#Crafting it]]
- [[#Building the setup]]
- [[#How a recipe matches]]
- [[#Power, progress and completion]]
- [[#Automation]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block id | `extendedcrafting:crafting_core` |
| Mod | Extended Crafting: Expanded (pack modlist: *Extended Crafting: Expanded Reforked*), mod id `extendedcrafting`, version **1.20.1-6.2.0** |
| Role | Centre of Combination Crafting; runs `extendedcrafting:combination` recipes |
| Block entity | `CraftingCoreTileEntity` |
| Item storage | **1 slot**, slot limit **1 item** |
| Energy buffer | **5,000,000 FE** by default and in this pack |
| Pedestal scan | **7×7** horizontal square centred on the Core, **same Y only** (`x/z ±3`, `y ±0`) |
| Recipe slots | **1** centre item + up to **48** pedestal items |
| Default power rate | **500 FE/t** (`Combination Crafting.powerRate`); a recipe can set its own `powerRate` |
| Power connection | Forge Energy storage exposed on **every face** |
| Hardness / blast resistance | **5.0 / 10.0**, metal sound, requires the correct tool |
| Harvest | Pickaxe; `needs_stone_tool` (stone tier or better) |
| Drops | The block itself, plus the item stored in the Core, when broken |

## Crafting it

The recipe is the mod's own and is unchanged in Project Infinity.

```text
C A C
B I B
C S C
```

C = Black Iron Ingot ×4 · A = Elite Catalyst · B = Elite Component ×2 · I = **Black Iron Frame** · S = Black Iron Slate → **1 Crafting Core**

Recipe id: `extendedcrafting:crafting_core`.

**Pedestals** are made separately:

```text
 I
 I
IBI
```

I = Black Iron Ingot ×3 · B = Black Iron Block → **2 Pedestals** (`extendedcrafting:pedestal`).

> [!info] Sourced
> Recipes: [`crafting_core.json`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/data/extendedcrafting/recipes/crafting_core.json) and [`pedestal.json`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/data/extendedcrafting/recipes/pedestal.json); both are `minecraft:crafting_shaped` under a `cucumber:feature_flag` of `extendedcrafting:crafting_core`. ForgeBase's 0.0.53.3 dump shows the same recipes as **Mod recipe**: [Crafting Core](https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/crafting_core), [Pedestal](https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/pedestal). The [0.0.53.3 pack](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) modifies neither; its [Extended Crafting tweaks page](https://forgebase.johnhalls.com/projectinfinity/tweaks/extended-crafting) lists five rewritten, five added and eleven removed recipes, none of them these two. Hardness, blast resistance, sound and `requiresCorrectToolForDrops` come from `CraftingCoreBlock`'s constructor (`super(SoundType.METAL, 5.0F, 10.0F, true)`) and Cucumber's [`BaseBlock`](https://github.com/BlakeBr0/Cucumber/blob/09262b844e02ef5bba1c3382c2fb98c346b88b88/src/main/java/com/blakebr0/cucumber/block/BaseBlock.java); the pickaxe and stone-tool tags are in [`mineable/pickaxe.json`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/data/minecraft/tags/blocks/mineable/pickaxe.json) and [`needs_stone_tool.json`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/data/minecraft/tags/blocks/needs_stone_tool.json). Drops: loot tables in the repo plus `onRemove` dropping the Core's inventory.

## Building the setup

1. Place the **Crafting Core**.
2. Place **Pedestals** on the **same Y level** as the Core, inside the **7×7 square** centred on it (`x` and `z` from −3 to +3). The Core's own position cannot hold a pedestal, so there are **48 usable positions**.
3. Put the recipe's **centre item on the Core** and each **pedestal item on a Pedestal**, one item per block.
4. Supply **FE** to any face of the Core. The GUI shows the recipe's FE cost and rate; once the Core has power it progresses automatically.

- **Core item handling:** right-click the **top face** with an item to insert **one** item (one copy is taken from the held stack); right-click the top face again when occupied to **eject** the stored item as an item entity at the player's position — it does not swap. Right-click **any other side** to open the Core's GUI.
- **Pedestal item handling:** right-click an empty pedestal with an item to insert **one**; right-click an occupied pedestal to eject its item at the player's position. It does not swap either.
- Breaking the Core or a Pedestal drops whatever it holds.

> [!info] Sourced
> Pedestal scan: [`CraftingCoreTileEntity.getPedestalsWithItems`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java#L229-L257) streams `BlockPos.betweenClosedStream(pos.offset(-3, 0, -3), pos.offset(3, 0, 3))` and counts every `PedestalTileEntity` it finds. The mod's own guide (`book.extendedcrafting.entry.combination.page.1`) calls it "a 3 block radius ... and must be on the same Y level" — in code it is a **square**, so the corners at `(±3, ±3)` are included even though they are 4.24 blocks away by straight-line distance (**My inference** from the scan box). Item limits: `createInventoryHandler` sets `setDefaultSlotLimit(1)` for both `CraftingCoreTileEntity` and `PedestalTileEntity`. Interaction and drop code: [`CraftingCoreBlock.java` L50–L95](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/block/CraftingCoreBlock.java#L50-L95), [`PedestalBlock.java` L41–L75](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/block/PedestalBlock.java#L41-L75). The mod's guide text is in [`en_us.json` L194–L196](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/assets/extendedcrafting/lang/en_us.json#L194-L196).

## How a recipe matches

A Combination recipe has:

- one **`input`** ingredient, which must be the item in the **Crafting Core**;
- an **`ingredients`** list (1–48 entries), each matched by one item sitting on a **Pedestal**;
- a **`result`**;
- a required **`powerCost`** (total FE) and an optional **`powerRate`** (FE/t; if omitted it uses the config's `Combination Crafting.powerRate`, **500 FE/t** in this pack).

Matching is **shapeless** among the pedestals, but exact in count: every occupied pedestal's item must match one ingredient entry and there must be the same number of occupied pedestals as ingredient entries. Forge's `RecipeMatcher.findMatches` returns no match when `inputs.size() != tests.size()`. Empty pedestals do not take part (the Core builds its check inventory from the Core slot plus only pedestals that hold an item), so spare empty pedestals are harmless; an **extra occupied pedestal** whose item is not in the recipe stops the match. Ingredients that repeat in the recipe list (for example four Imperium Essence entries) mean four separate pedestals holding that item — pedestals hold one item each.

> [!info] Sourced
> [`CombinationRecipe.java` L88–L137](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/crafting/recipe/CombinationRecipe.java#L88-L137): `input` becomes `ingredients.get(0)`, each `ingredients` entry is added after it, `powerCost` is mandatory and `powerRate` falls back to `ModConfigs.CRAFTING_CORE_POWER_RATE`. Match calls `this.ingredients.get(0).test(input)` then Cucumber's [`ISpecialRecipe.matches`](https://github.com/BlakeBr0/Cucumber/blob/09262b844e02ef5bba1c3382c2fb98c346b88b88/src/main/java/com/blakebr0/cucumber/crafting/ISpecialRecipe.java), which delegates to Forge's [`RecipeMatcher.findMatches`](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/src/main/java/net/minecraftforge/common/util/RecipeMatcher.java) and rejects unequal list sizes. [`CraftingCoreTileEntity.java` L155–L215](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java#L155-L215) builds the check inventory from the Core item plus only occupied pedestals and caches the recipe until the items change. The mod ships **no** `extendedcrafting:combination` recipe JSONs of its own in `src/main/resources/data/extendedcrafting/recipes`.

## Power, progress and completion

The Core has a **5,000,000 FE** internal buffer and exposes it as Forge Energy storage on every face. There is no redstone trigger and no activation step: on every server tick, if the items form a valid recipe and the buffer holds more than 0 FE, the Core processes one step (`CraftingCoreTileEntity.tick`, L93–L140).

Each step (L217–L227):

1. `extract = powerRate`, reduced to the remaining `powerCost - progress` on the last step.
2. Take `extracted = min(extract, FE currently in the buffer)` from the buffer.
3. Add `extracted` to `progress`.
4. When `progress >= powerCost`, the craft **completes**.

What this means in practice:

- **Progress is measured in FE delivered, not ticks.** With enough power input to keep the buffer at least `powerRate` FE every tick, a craft takes `ceil(powerCost / powerRate)` ticks (**My inference** from the loop). If FE arrives more slowly, the craft takes proportionally longer; if the buffer is empty at the start of a tick, that tick does nothing and progress holds.
- **Progress stays while the recipe is valid and resets when it is not.** It is set back to 0 whenever no recipe matches. Swapping straight from one valid recipe to another without an invalid tick leaves `progress` where it was (**My inference** from the tick code — there is no per-recipe progress reset).
- **The buffer caps a single tick's contribution.** A recipe whose `powerRate` is larger than 5,000,000 FE/t cannot draw more than the buffer holds in one tick. For example, the pack's 10,000,000-cost/rate seed recipes need at least 2 ticks from a full buffer; its 900,000,000 recipe needs at least 180; its 1,000,000,000 recipe needs at least 200 (**My inference** — arithmetic on the 5,000,000 buffer and the recipe constants, assuming the buffer is refilled between ticks).
- **Completion consumes one item from every occupied pedestal** (the matched set) and puts the recipe result into the Core slot in place of the centre item; `progress` resets to 0. Smoke particles spawn at pedestals and END_ROD at the Core; during the final stretch (`progress > powerCost − powerRate × 40`) item particles fly from occupied pedestals toward the Core (cosmetic).

**GUI (right-click a non-top side):**

- energy bar and the Core's current `Pedestals: <N>` count — that count is **every pedestal in the 7×7 area**, occupied or not;
- `No recipe found.` when nothing matches, otherwise the result preview, `FE Cost: <number> FE`, `FE Rate: <number> FE/t`, a progress bar, and `Not enough power.` while stored FE is below the recipe's rate;
- hover the output slot for the result preview; JEI integration opens the recipe from the progress area.

Jade adds a tooltip line with the active recipe's output count and name. The stored item also renders as a bobbing, rotating item above the Core.

> [!info] Sourced
> Configuration: [`ModConfigs.java` L82–L92](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/config/ModConfigs.java#L82-L92) and the pack's `overrides/config/extendedcrafting-common.toml` — `enabled = true`, `powerCapacity = 5000000`, `powerRate = 500`. Buffer construction and tick loop: [`CraftingCoreTileEntity.java` L48–L140](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java#L48-L140) and [L217–L227](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java#L217-L227); the energy capability is returned on any side ([L75–L81](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java#L75-L81)), and Cucumber's [`BaseEnergyStorage`](https://github.com/BlakeBr0/Cucumber/blob/09262b844e02ef5bba1c3382c2fb98c346b88b88/src/main/java/com/blakebr0/cucumber/energy/BaseEnergyStorage.java) is constructed with capacity, max receive and max extract all equal to capacity. GUI text and values: [`CraftingCoreScreen.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/client/screen/CraftingCoreScreen.java) and `en_us.json` keys `screen.extendedcrafting.crafting_core.*`. Jade: [`JadeCompat.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/compat/JadeCompat.java). Renderer: [`CraftingCoreRenderer.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/client/tesr/CraftingCoreRenderer.java). The JEI recipe area is registered in [`JeiCompat.java` L228](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/compat/jei/JeiCompat.java#L228).

## Automation

- Both the Core and Pedestals expose an **item handler on every face** (Cucumber's `BaseInventoryTileEntity.getCapability` ignores the side for `ITEM_HANDLER`), with one slot of limit 1. Hoppers, pipes or an AE2 interface can insert the centre item into the Core and one ingredient into each pedestal, and extract them. The Core GUI has no machine input slots — only the player's inventory — so automation or the top-face right-click is how items go in.
- The Core's energy storage is likewise available on every face.
- **PackagedExCrafting's Combination Package Crafter** is the pack's automation machine for these recipes: the pack's quest describes it as a high-tier recipe type used to automate recipes from a Crafting Core, using **Marked Pedestals** in a 7×7 area around the crafter, requiring power, and ejecting crafted items into adjacent inventories. Its own recipe consumes a Crafting Core (see below).

> [!info] Sourced
> Item handler on all faces: [`BaseInventoryTileEntity.java`](https://github.com/BlakeBr0/Cucumber/blob/09262b844e02ef5bba1c3382c2fb98c346b88b88/src/main/java/com/blakebr0/cucumber/tileentity/BaseInventoryTileEntity.java); slot limit 1 in the Core and Pedestal handlers (`CraftingCoreTileEntity.createInventoryHandler`, `PedestalTileEntity.createInventoryHandler`). Combination Package Crafter quest text (`ftbquests.chapter.package_mod.quest2.*`) and task items (`packagedexcrafting:combination_crafter`, `packagedexcrafting:marked_pedestal`) from the 0.0.53.3 pack: `overrides/config/ftbquests/quests/chapters/package_mod.snbt` and `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Project Infinity notes

- **Mod in this pack:** the 0.0.53.3 modlist lists **Extended Crafting: Expanded Reforked** (by BOLT_M4G1C); its source is the `BOLTMAGIC/ExtendedCrafting` fork, whose `build.gradle` sets `version = '1.20.1-6.2.0'`, mod id `extendedcrafting`, display name `Extended Crafting: Expanded`. The [ForgeBase Extended Crafting page](https://forgebase.johnhalls.com/projectinfinity/mods/extended-crafting) header says 0.0.53.3 ships **6.2.0**. The Crafting Core, Pedestal and combination-recipe classes are unchanged from upstream BlakeBr0 `1.20` (`6.0.11`).
- **Pack config** (`overrides/config/extendedcrafting-common.toml`): `[Combination Crafting]` — `enabled = true`, `powerCapacity = 5000000`, `powerRate = 500`.
- **Crafting Core recipe and Pedestal recipe:** the mod's recipes, unchanged by the pack; the pack's [Extended Crafting tweaks page](https://forgebase.johnhalls.com/projectinfinity/tweaks/extended-crafting) does not list either as changed or removed.
- **Where the Core is used in the pack:** ForgeBase's recipe dump lists **one** use — the **Combination Package Crafter** (`packagedexcrafting:combination_crafter`), recipe id `packagedexcrafting:combination_crafter_ae`:

```text
E P E
R C R
B T B
```

E = Enhanced Ender Component ×2 · P = ME Packaging Component · R = Redstone Catalyst ×2 · C = **Crafting Core** · B = Black Iron Ingot ×2 · T = Crystaltine Catalyst → 1 Combination Package Crafter.

  The *Package Mod* quest **Combination Crafting** asks for one Combination Package Crafter and one Marked Pedestal; the *Extended Crafting* chapter has a separate quest task for a Pedestal (no Crafting Core task).
- **Combination recipes are all pack-added.** The mod's 1.20.1 source has no `extendedcrafting:combination` recipe JSONs; in 0.0.53.3 every combination recipe comes from KubeJS. The KubeJS file `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js` adds **39 tier-4 Mystical Agriculture seed recipes** through three helper functions (3 `mobseedcraftingtier4`, 26 `seedcraftingtier4_1`, 10 `seedcraftingtier4_2` calls; centre item `kubejs:tier4_crafting_seed`, 16–18 pedestal ingredients, `powerCost` and `powerRate` both **10,000,000**), plus the **Botania Creative Mana Pool** (`botania:mana_tablet` centre plus 48 pedestal ingredients, cost and rate **900,000,000**). `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/creative_mana_batterie.js` adds the **Creative Mana Battery** (`botanicalmachinery:mana_battery` centre plus 48 pedestal ingredients, cost and rate **1,000,000,000**).

> [!warning] Source conflict — Extended Crafting version
> The ForgeBase Extended Crafting guide's body text says *"This pack ships version 6.1.8"*, while the same site's page header says 0.0.53.3 ships **6.2.0**, the 0.0.53.3 modlist names a pack-author fork, and that fork's `build.gradle` says `1.20.1-6.2.0`. The 6.2.0 figure is the one used here; the 6.1.8 sentence appears to be stale text carried over from the earlier guide version (the page says it was written for 0.0.52.0 and also fits 0.0.52.1–0.53.3). No Crafting Core code differs between the fork and upstream `1.20`.

> [!info] Sourced
> Modlist and pack files: [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) (`modlist.html`, `overrides/config/extendedcrafting-common.toml`, the two KubeJS recipe scripts above, quest chapters and `en_us.json`). Version and display name: [`build.gradle`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/build.gradle) and [`mods.toml`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/resources/META-INF/mods.toml). Core uses and recipes: ForgeBase's [Crafting Core](https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/crafting_core) and [Combination Package Crafter](https://forgebase.johnhalls.com/projectinfinity/items/packagedexcrafting/combination_crafter) pages. The ForgeBase guide's 6.1.8 line is on its [Extended Crafting guide](https://forgebase.johnhalls.com/projectinfinity/mods/extended-crafting) page.

## Sources

| Source | Supports |
|---|---|
| [`CraftingCoreBlock.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/block/CraftingCoreBlock.java), [`CraftingCoreTileEntity.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/CraftingCoreTileEntity.java) | Block properties, right-click handling, 7×7 same-Y pedestal scan, 5,000,000 FE buffer, tick/progress loop, completion consumption, item/energy capabilities |
| [`PedestalBlock.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/block/PedestalBlock.java), [`PedestalTileEntity.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/tileentity/PedestalTileEntity.java) | One-slot pedestal, single-item interaction, drops |
| [`CombinationRecipe.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/crafting/recipe/CombinationRecipe.java), [`ModConfigs.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/config/ModConfigs.java) | Recipe shape, matching, `powerCost`/`powerRate`, defaults and config |
| [`CraftingCoreScreen.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/client/screen/CraftingCoreScreen.java), [`JadeCompat.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/compat/JadeCompat.java), [`CraftingCoreRenderer.java`](https://github.com/BOLTMAGIC/ExtendedCrafting/blob/bd79537293e1f28615daede62348deb6f0dcc99c/src/main/java/com/blakebr0/extendedcrafting/client/tesr/CraftingCoreRenderer.java) | GUI readings, Jade output line, floating item render |
| [Cucumber](https://github.com/BlakeBr0/Cucumber/tree/09262b844e02ef5bba1c3382c2fb98c346b88b88) (`ISpecialRecipe`, `BaseInventoryTileEntity`, `BaseEnergyStorage`, `BaseBlock`, `BaseItemStackHandler`) | Match helper, all-face item handler, energy storage defaults, block properties, slot limits |
| [Forge `RecipeMatcher`](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/src/main/java/net/minecraftforge/common/util/RecipeMatcher.java) | Equal-size, 1:1 shapeless matching |
| Mod recipes, tags, loot tables, guide (`crafting_core.json`, `pedestal.json`, `combination.json`, `en_us.json`) | Recipes, tool tags, drops, in-game guide wording |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | Pack config values, KubeJS combination recipes, quest tasks, modlist |
| [ForgeBase — Crafting Core](https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/crafting_core), [Pedestal](https://forgebase.johnhalls.com/projectinfinity/items/extendedcrafting/pedestal), [Combination Package Crafter](https://forgebase.johnhalls.com/projectinfinity/items/packagedexcrafting/combination_crafter), [Extended Crafting guide](https://forgebase.johnhalls.com/projectinfinity/mods/extended-crafting), [tweaks](https://forgebase.johnhalls.com/projectinfinity/tweaks/extended-crafting) | 0.0.53.3 recipes, uses, version header, pack recipe changes |

## Related

- [[Home]] — back to the compendium index

Back to [[Home]].
