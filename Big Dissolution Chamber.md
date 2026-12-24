---
type: reference
title: Big Dissolution Chamber
summary: "Industrial Foregoing: Extra Upgrades' 3×3×3 Big Dissolution Chamber — the only machine that uses Addon: Thread, how its thread count gates parallel dissolution recipes, and the six thread tiers' +4 threads each."
keywords:
  - big dissolution chamber
  - big_dissolution_chamber
  - ifeu
  - industrial foregoing extra upgrades
  - thread addon
  - thread_addon
  - addon: thread
  - thread tier
  - dissolution chamber
  - multiblock
  - threads
  - parallel processing
  - how to get
  - uncraftable
  - give command
  - multiblock layout
mod: Industrial Foregoing: Extra Upgrades
mod_version: 1.20.1-2.5.000
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - mod/industrial-foregoing
  - machine
  - guide
---

# Big Dissolution Chamber

> [!abstract] In one line
> Industrial Foregoing: Extra Upgrades' 3×3×3 Big Dissolution Chamber — the only machine that uses Addon: Thread, how its thread count gates parallel dissolution recipes, and the six thread tiers' +4 threads each.

The **Big Dissolution Chamber** (`ifeu:big_dissolution_chamber`) is a **3×3×3 multiblock** added by **Industrial Foregoing: Extra Upgrades** (`ifeu`). It runs `industrialforegoing:dissolution_chamber` recipes up to a configurable number of **threads** at once. The mod's **Addon: Thread** is used by this machine and no other: it raises the thread count by **4 per tier**.

## On this page

- [[#At a glance]]
- [[#Thread addon]]
- [[#How a cycle uses the thread count]]
- [[#Other addons and machines]]
- [[#Obtaining and building]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block | `ifeu:big_dissolution_chamber` — **Big Dissolution Chamber**, Industrial Foregoing: Extra Upgrades 1.20.1-2.5.000 |
| Structure | 3×3×3 multiblock of 27 `ifeu:big_dissolution_chamber` blocks; four-way rotation |
| Recipe type | `industrialforegoing:dissolution_chamber` |
| Default max thread | **8** (pack `config/ifeu/machine.toml`; the block tooltip prints this value) |
| Thread addon | `ifeu:thread_addon_1` … `thread_addon_6`; **+4 threads per tier** → 12 / 16 / 20 / 24 / 28 / 32 max threads for tiers 1–6 (**My inference**) |
| Progress | **100 ticks (5 s)** per cycle at progress increase 1 (a Speed addon shortens it) |
| Power | **180 FE/t** while processing; **10,000 FE** internal buffer |
| Tanks | **64,000 mB** input and **64,000 mB** output |
| Inputs / outputs | 8 input slots and 6 output slots |
| Pack recipe | The mod's `ifeu:shaped/big_dissolution_chamber` recipe is **removed** by the pack and the block is blacklisted in JEI |

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `META-INF/mods.toml` (mod id `ifeu`, version 1.20.1-2.5.000, display name "Industrial Foregoing: Extra Upgrades"); `assets/ifeu/lang/en_us.json` (`block.ifeu.big_dissolution_chamber`, `tooltip.ifeu.big_dissolution_chamber1`); `net/yxiao233/ifeu/common/block/BigDissolutionChamberBlock.class` (`getRotationType()` returns `FOUR_WAY`; item tooltip prints `BigDissolutionChamberConfig.maxThread`; `getRenderShape` shows the model only in the `m` structure state); `net/yxiao233/ifeu/common/state/BigDissolutionChamberStructure.class` (27 entries, offsets span x −1…+1, y 0…+2, z −2…0 around `core`); `net/yxiao233/ifeu/common/block/entity/BigDissolutionChamberEntity.class` (8 input slots, 6 output slots, two 64,000 mB tanks, `getMaxProgress()` returns `maxProgress`, `getTickPower()` returns `powerPerTick`); `net/yxiao233/ifeu/common/config/machine/BigDissolutionChamberConfig.class`. Pack: `config/ifeu/machine.toml` → `[MachineConfig.BigDissolutionChamberConfig]` `maxProgress = 100`, `powerPerTick = 180`, `maxStoredPower = 10000`, `maxInputTankSize = 64000`, `maxOutputTankSize = 64000`, `maxThread = 8`, `inputRule = 1`; `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581 (`ifeu:shaped/big_dissolution_chamber`); `config/jei/blacklist.json` line 4316 (`ifeu:big_dissolution_chamber`); no replacement recipe in `kubejs/`.

## Thread addon

**Addon: Thread** comes in six tiers, `ifeu:thread_addon_1` through `ifeu:thread_addon_6` ("Addon: Thread Tier 1" … "Addon: Thread Tier 6"). Their tooltip says *"Used for big machines to increase the number of single processing operations"* and *"Increase the number of simultaneous processing: %d"*, where `%d` is `4 × tier`.

The Big Dissolution Chamber computes its maximum output thread in `getMaxOutputThread()`:

`maxOutputThread = config.maxThread + 4 × thread addon tier`

The tier is 0 with no Thread addon and 1–6 for `thread_addon_1`–`thread_addon_6`. In this pack `maxThread = 8`, so the maximum thread is **12 / 16 / 20 / 24 / 28 / 32** for tiers 1–6 (**My inference** — arithmetic on the pack value).

- **Only one Thread addon fits.** `BigDissolutionChamberEntity.canAcceptAugment` sends ifeu addon items through `AugmentInventoryHelper.canAccept`, which refuses an addon whose `IFEUAugmentTypes` type is already installed. Installing a higher tier means replacing the lower tier, not adding to it.
- **With the pack's `inputRule = 1`,** each input slot is capped at the machine's current max thread (`config.maxThread + 4 × tier`), so a Thread addon raises how many copies an input slot can hold as well as the processing thread count.
- **Recipe source for the addons.** The six Thread addons are unchanged Industrial Foregoing Dissolution Chamber recipes in the ifeu jar (200 ticks); the pack's `kubejs/` does not remove or override them.

| Tier | Item | Gear / item (×2) | Fluid |
|---|---|---|---|
| 1 | `ifeu:thread_addon_1` | `forge:gears/gold` | 1,000 mB `industrialforegoing:latex` |
| 2 | `ifeu:thread_addon_2` | `forge:gears/diamond` | 2,000 mB `industrialforegoing:latex` |
| 3 | `ifeu:thread_addon_3` | `forge:gears/netherite` | 1,000 mB `industrialforegoing:pink_slime` |
| 4 | `ifeu:thread_addon_4` | `forge:gears/sculk` | 2,000 mB `industrialforegoing:pink_slime` |
| 5 | `ifeu:thread_addon_5` | `forge:nether_stars` | 1,000 mB `industrialforegoing:ether_gas` |
| 6 | `ifeu:thread_addon_6` | `ifeu:dragon_star` | 1,000 mB `ifeu:liquid_dragon_breath` |

Every tier also takes 2× `forge:dusts/redstone`, 2× `forge:glass_panes/colorless`, 1× `minecraft:echo_shard` and 1× `forge:ingots/netherite`, with `processingTime` 200 in the recipe JSON.

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `assets/ifeu/lang/en_us.json` (`item.ifeu.thread_addon_1..6`, `tooltip.ifeu.thread_addon_item_0`, `tooltip.ifeu.thread_addon_item_1`); `net/yxiao233/ifeu/api/item/ModThreadAddonItem.class` (`setAugmentType()` returns `IFEUAugmentTypes.THREAD`; tooltip passes `getTier() * 4`); `net/yxiao233/ifeu/api/item/IFEUAddonItem.class` (`getTier()`, `getType()`); `net/yxiao233/ifeu/api/item/IFEUAugmentTypes.class` (`THREAD`, `APPLE`, `SILK`, `HEAL`, `CHANCE`); `net/yxiao233/ifeu/common/block/entity/BigDissolutionChamberEntity.class` (`getMaxOutputThread()` calls `AugmentInventoryHelper.getAugmentTier(getAugmentInventory(), IFEUAugmentTypes.THREAD) * 4 + defaultMaxThread`; `canAcceptAugment`); `net/yxiao233/ifeu/common/utils/AugmentInventoryHelper.class` (`getAugmentTier`, `canAccept` = no addon of the same type already installed); `net/yxiao233/ifeu/api/components/IFEULockableInventoryBundle.class` (`updateFilter` lambdas use `4 × tier + BigDissolutionChamberConfig.maxThread` when `inputRule == 1`); `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`. Pack: `config/ifeu/machine.toml` (`maxThread = 8`, `inputRule = 1`); no `thread_addon` in `kubejs/`.

## How a cycle uses the thread count

At the end of a completed cycle, `onFinish` runs the matched recipe **`thread` times at once**: it drains `thread ×` the recipe's input fluid, shrinks every input stack by `thread`, and inserts `thread ×` the output item (plus `thread ×` output fluid, if the recipe has one).

The thread count actually used is `getCurThread(recipe)`, which starts at `getMaxOutputThread()` and lowers it to the smallest of:

- each non-empty input slot's stack count;
- `inputFluid` stored ÷ the recipe's input fluid amount;
- free `outputFluid` tank space ÷ the recipe's output fluid amount (when the recipe has a fluid output).

It is then capped by `getMaxOutputThread()` again in `onFinish`. In practice the Thread addon only pays off when the input slots, fluid tank and output tank can feed and collect that many copies at once.

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `BigDissolutionChamberEntity.class` (`getCurThread(DissolutionChamberRecipe)` bytecode: starts from `getMaxOutputThread()`, loops input slots taking `Math.min`, divides the input tank by the recipe input fluid, caps by free output-tank room when `outputFluid != null`; `lambda$onFinish$5` drains `inputFluid * thread`, calls `shrink(thread)` on every input stack, fills `outputFluid * thread`, and inserts an output stack of count `output.count * thread`; `canIncrease()` checks one recipe output fits).

## Other addons and machines

**The Big Dissolution Chamber is the only machine that uses Addon: Thread.** In the ifeu 1.20.1-2.5.000 jar, only `BigDissolutionChamberEntity` reads `IFEUAugmentTypes.THREAD` (via `getMaxOutputThread()`); its input bundle uses the same tier for input-slot capacity. No other ifeu block entity calls `getAugmentTier` for `THREAD`.

The other ifeu addon machines read their own types:

| Machine | ifeu addon type it reads | Accepts a Thread addon? |
|---|---|---|
| **Big Dissolution Chamber** | `THREAD` (+ its own `canAcceptAugment` path) | **Yes — the only machine that uses it** |
| Stasis Chamber (mixin) | `HEAL` | No — its `canAcceptAugment` accepts only the Heal type among ifeu addons |
| Precision Crafting Table | `CHANCE` | No — only the Chance type among ifeu addons |
| Platform Builder / `IFEUAreaWorkingTile` | `SILK` | No — accepts only Silk among ifeu addons |
| Simulated Hydroponic Bed and Hydroponic Bed (mixin) | `APPLE` | Physically its slot accepts any `IFEUAddonItem` (one per type), but only Apple is read, so Thread does nothing there (**My inference**) |

`BigDissolutionChamberEntity.canAcceptAugment` rejects the vanilla Processing addon and the ifeu Apple addon; other ifeu addon items go through the one-per-type check above.

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → scan of `net/yxiao233/ifeu/**/*.class` for `IFEUAugmentTypes`/`THREAD` references: `BigDissolutionChamberEntity` is the only block entity using `THREAD`, and `IFEULockableInventoryBundle` belongs to the same machine; `net/yxiao233/ifeu/mixin/entity/MixinStasisChamberTile.class` (`canAcceptAugment` → `IFEUAugmentTypes.HEAL`); `net/yxiao233/ifeu/common/block/entity/PrecisionCraftingTableEntity.class` (`canAcceptAugment` → `CHANCE`); `net/yxiao233/ifeu/api/block/entity/IFEUAreaWorkingTile.class` (`canAcceptAugment` → `SILK`, else false); `net/yxiao233/ifeu/common/block/entity/SimulatedHydroponicBedEntity.class` and `net/yxiao233/ifeu/mixin/entity/MixinHydroponicBedTile.class` (`canAcceptAugment` accepts any `IFEUAddonItem`; `getAugmentTier(..., APPLE)` is the only ifeu tier read); `BigDissolutionChamberEntity.canAcceptAugment` (rejects `ProcessingAddonItem` and `ModAppleAddonItem`).

## Obtaining and building

**In Project Infinity 0.0.53.3 there is no survival recipe for this block.** The pack removes the addon's own recipe in `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581 (`ifeu:shaped/big_dissolution_chamber`) and blacklists `ifeu:big_dissolution_chamber` in `config/jei/blacklist.json` line 4316. The pack changelog records *"removed recipe for ifeu big dissolution chamber"*. No KubeJS recipe, quest task/reward, or loot-table entry adding it back was found in the instance. Outside Creative, the only way to get it on an unmodified pack is an operator command such as `/give @s ifeu:big_dissolution_chamber`, or editing the pack to restore a recipe.

**The disabled jar recipe.** The addon's `data/ifeu/recipes/shaped/big_dissolution_chamber.json` is a **Fluid Crafting Table** (`ifeu:shaped`) recipe: 1,000 mB `ifeu:liquid_sculk_matter` plus this 3×3 grid (row-major in the JSON `inputs`):

| | | |
|---|---|---|
| `forge:plastic` | `industrialforegoing:simple_black_hole_tank` | `forge:plastic` |
| `industrialforegoing:dissolution_chamber` | `ifeu:ultimate_machine_frame` | `industrialforegoing:dissolution_chamber` |
| `forge:plastic` | `industrialforegoing:simple_black_hole_unit` | `forge:plastic` |

The `ifeu:machine_frame/ultimate` tag resolves only to `ifeu:ultimate_machine_frame`. To make the block craftable in a modified pack, re-add that recipe and remove the block from the JEI blacklist.

**Building the multiblock.** Clear a **3×3×3 air space** and place **one** `Big Dissolution Chamber` block on the ground at the **bottom-centre of the face nearest you**; the machine places the other 26 blocks itself, extending **2 blocks upward and 2 blocks away in the direction you face**. The block you place is the `core`; only the centre block (`m` structure state) renders the 3×3×3 model, while the other 26 are invisible structure blocks. Breaking any part clears the whole 27-block structure; the item drop is tied to breaking the `core` part.

> [!info] Sourced
> `ifeu-1.20.1-2.5.000.jar` → `net/yxiao233/ifeu/api/block/EnumPropertyTileBlock.class` (`setPlacedBy` lambda fills every non-`core` structure value with the matching state at `getBlockPos(pos, living.getDirection())` with flag 3; `canSurvive` lambda requires all 27 positions to be air; `preventDropFromOtherPart` clears all matching structure blocks and drops only for the default `CORE` value); `net/yxiao233/ifeu/api/block/IEnumProperty.class` (`rotateOffsetByFacing`); `net/yxiao233/ifeu/common/block/BigDissolutionChamberBlock.class` (`getRenderShape` returns MODEL only for `m`); `assets/ifeu/models/block/big_dissolution_chamber.json` (one box from −16 to 32 in x/y/z = a 3×3×3 model centred on the `m` block); `net/yxiao233/ifeu/common/recipe/ShapedRecipe.class` (`matches` maps `inputs[i]` to input slot `i`, row-major over 9 slots; `IFEURecipes` registers `ifeu:shaped` with `ShapedRecipe`); `net/yxiao233/ifeu/common/block/entity/FluidCraftingTableEntity.class` (checks `ShapedRecipe`); `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/tags/items/machine_frame/ultimate.json`; `data/ifeu/recipes/dissolution_chamber/fluid_crafting_table.json`. Pack: `kubejs/changelog.md` line 427; `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581; `config/jei/blacklist.json` line 4316; searches of `kubejs/`, `config/ftbquests/` and loot data found no other reference to `big_dissolution_chamber`.

## Project Infinity notes

- **Config.** `config/ifeu/machine.toml` → `[MachineConfig.BigDissolutionChamberConfig]` overrides the machine's values to `maxProgress = 100`, `powerPerTick = 180`, `maxStoredPower = 10000`, `maxInputTankSize = 64000`, `maxOutputTankSize = 64000`, `maxThread = 8`, `inputRule = 1`.
- **Block recipe removed.** The mod's `data/ifeu/recipes/shaped/big_dissolution_chamber.json` (an `ifeu:shaped` recipe with `ifeu:liquid_sculk_matter`, plastic ×4, simple black hole tank, two dissolution chambers, an `ifeu:machine_frame/ultimate` tag and a simple black hole unit) is removed by `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581, and `ifeu:big_dissolution_chamber` is in `config/jei/blacklist.json` line 4316. No replacement recipe for it was found in `kubejs/` in this instance.
- **Thread addon recipes remain.** The ifeu jar's six `thread_addon_*.json` dissolution-chamber recipes are present and untouched by KubeJS; they are the Tier 1–6 recipes in [[#Thread addon]].
- **Warning strings.** `kubejs/assets/kubejs/lang/ru_ru.json` carries two `tooltip.ifeu.big_dissolution_chamber_warning_*` strings (Russian only in this instance): not to use it for items with NBT such as real addons, and that AE2/RS patterns may be easier in multiples of 64.

> [!info] Sourced
> Pack: `config/ifeu/machine.toml`; `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581; `config/jei/blacklist.json` line 4316; `kubejs/assets/kubejs/lang/ru_ru.json` lines 248–249; grep of `kubejs/`. Jar: `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`.

## Sources

| Source | Supports |
|---|---|
| `ifeu-1.20.1-2.5.000.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; `BigDissolutionChamberBlock`, `BigDissolutionChamberEntity`, `BigDissolutionChamberStructure`, `BigDissolutionChamberConfig`; `EnumPropertyTileBlock`, `IEnumProperty`; `EnumPropertyIndustrialProcessingTile`, `EnumPropertyIndustrialMachineTile`, `IFEUAreaWorkingTile`; `ModThreadAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `AugmentInventoryHelper`, `IFEULockableInventoryBundle`; `ShapedRecipe`, `IFEURecipes`, `FluidCraftingTableEntity`; `SimulatedHydroponicBedEntity`, `PrecisionCraftingTableEntity`, `MixinHydroponicBedTile`, `MixinStasisChamberTile`; `assets/ifeu/blockstates/big_dissolution_chamber.json`; `assets/ifeu/models/block/big_dissolution_chamber.json`; `assets/ifeu/lang/en_us.json`; `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`; `data/ifeu/recipes/dissolution_chamber/fluid_crafting_table.json`; `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/tags/items/machine_frame/ultimate.json` |
| Pack 0.0.53.3 files (local Prism instance) | `config/ifeu/machine.toml`; `config/jei/blacklist.json` line 4316; `kubejs/server_scripts/recipe_change/remove_recipes.js` line 581; `kubejs/changelog.md` line 427; `kubejs/assets/kubejs/lang/ru_ru.json` lines 248–249; `kubejs/` and `config/ftbquests/` search for `big_dissolution` / `thread_addon` |

Specific files and classes read for **[[Big Dissolution Chamber]]**:

- IFEU jar: `META-INF/mods.toml`; `net/yxiao233/ifeu/common/block/BigDissolutionChamberBlock.class`; `net/yxiao233/ifeu/common/state/BigDissolutionChamberStructure.class`; `net/yxiao233/ifeu/common/block/entity/BigDissolutionChamberEntity.class`; `net/yxiao233/ifeu/common/config/machine/BigDissolutionChamberConfig.class`; `net/yxiao233/ifeu/api/block/entity/{EnumPropertyIndustrialProcessingTile,EnumPropertyIndustrialMachineTile,EnumPropertyMachineTile,IFEUAreaWorkingTile}.class`; `net/yxiao233/ifeu/api/block/{EnumPropertyTileBlock,IEnumProperty,RelativeBlockPos}.class`; `net/yxiao233/ifeu/api/item/{ModThreadAddonItem,IFEUAddonItem,IFEUAugmentTypes}.class`; `net/yxiao233/ifeu/common/utils/{AugmentInventoryHelper,InventoryComponentHelper}.class`; `net/yxiao233/ifeu/api/components/IFEULockableInventoryBundle.class`; `net/yxiao233/ifeu/common/recipe/ShapedRecipe.class`; `net/yxiao233/ifeu/common/registry/IFEURecipes.class`; `net/yxiao233/ifeu/common/block/entity/{FluidCraftingTableEntity,SimulatedHydroponicBedEntity,PrecisionCraftingTableEntity}.class`; `net/yxiao233/ifeu/mixin/entity/{MixinHydroponicBedTile,MixinStasisChamberTile}.class`; `assets/ifeu/blockstates/big_dissolution_chamber.json`; `assets/ifeu/models/block/big_dissolution_chamber.json`; `assets/ifeu/lang/en_us.json`; `data/ifeu/recipes/dissolution_chamber/thread_addon_{1..6}.json`; `data/ifeu/recipes/dissolution_chamber/fluid_crafting_table.json`; `data/ifeu/recipes/shaped/big_dissolution_chamber.json`; `data/ifeu/tags/items/machine_frame/ultimate.json`.
- Pack: `config/ifeu/machine.toml`; `config/jei/blacklist.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js`; `kubejs/changelog.md`; `kubejs/assets/kubejs/lang/ru_ru.json`; search of `kubejs/` and `config/ftbquests/` for `big_dissolution` and `thread_addon`.

> [!warning] Not observed in a running world
> The multiblock layout, threads, energy, tank sizes and addon acceptance come from the 1.20.1-2.5.000 ifeu jar bytecode and the pack's config, not from a placed machine in game.

## Related

- [[Stasis Chamber]] — Industrial Foregoing machine extended by the same `ifeu` addon (Heal addon)
- [[Ether Gas]] — fluid used in the Tier 5 Thread addon recipe
- [[Potion Brewer]] — another Industrial Foregoing machine guide
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
