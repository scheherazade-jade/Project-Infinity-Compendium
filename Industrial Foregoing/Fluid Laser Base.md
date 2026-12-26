---
type: reference
title: Fluid Laser Base
summary: "Industrial Foregoing's Fluid Laser Base: how Laser Drill work becomes fluid, which addons it accepts (only Efficiency has any effect), and the tier-6 drill and base setup for maximum output."
keywords:
  - fluid laser
  - fluid laser base
  - fluid_laser_base
  - laser drill
  - laser_drill
  - industrial foregoing
  - addons
  - efficiency addon
  - processing addon
  - speed addon
  - range addon
  - ifeu
  - ether gas
mod: Industrial Foregoing
mod_version: 1.20.1-3.5.28
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - mod/industrial-foregoing
  - machine
  - guide
---

# Fluid Laser Base

> [!abstract] In one line
> Industrial Foregoing's Fluid Laser Base: how Laser Drill work becomes fluid, which addons it accepts (only Efficiency has any effect), and the tier-6 drill and base setup for maximum output.

The **Fluid Laser Base** (`industrialforegoing:fluid_laser_base`, called the "Fluid Laser" in the pack's quest) produces a fluid when **Laser Drill** blocks (`industrialforegoing:laser_drill`) charge its progress bar. **Only an Efficiency addon does anything in the Base** — Speed is rejected, and Processing and Range are accepted but never read. On the drill side, a tier-6 Speed + Processing + Efficiency setup gives one drill cycle every 3 ticks and 7 base-progress points per cycle.

## On this page

- [[#At a glance]]
- [[#How the base turns drill work into fluid]]
- [[#Addons the Fluid Laser Base accepts]]
- [[#Laser Drill addons]]
- [[#Maximising output]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block | `industrialforegoing:fluid_laser_base` — **Fluid Laser Base**, Industrial Foregoing 3.5.28 |
| Work source | `industrialforegoing:laser_drill` — each successful `work()` adds +1 to the base's progress bar and costs the drill **1,000 FE** |
| Base progress | `FluidLaserBaseConfig.maxProgress = 20` in the pack; each base operation happens when the bar reaches its max and then resets to 0 |
| Base addons | **Efficiency** works; **Processing** and **Range** are accepted but have no effect; **Speed** is rejected; ifeu custom addons are rejected |
| Best base addon | `ifeu:efficiency_addon_6` — NBT `Efficiency:0.39999998f` → base max `floor(20 × 0.39999998f) = 7` steps (vs 20 with no addon) (**My inference**) |
| Base output tank | **32,000 mB** |
| Laser Drill addons | **Speed**, **Processing** and **Efficiency** accepted (one per type); **Range rejected**; ifeu custom addons rejected |
| Tier-6 drill result | maxProgress `floor(50 × 0.39999998f) = 19`; Speed 7/tick → **3 ticks per cycle**; Processing 7 → **7 `work()` calls per cycle** (**My inference** for tick count) |
| Tier-6 drill energy | 7 × 1,000 FE = **7,000 FE per cycle** (about **2,333 FE/t** per drill on a 3-tick cycle — **My inference**) |

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `com/buuz135/industrial/block/resourceproduction/tile/FluidLaserBaseTile.class` (output tank capacity 32,000 mB; `createEnergyStorage()` is `new EnergyStorageComponent(0, 4, 10)` and `setShowEnergy(false)`; progress bar `progressIncrease = 0`, `canIncrease` and `canReset` true, `onStart` recalculates `maxProgress` from the Efficiency augment, `onFinishWork` calls `onWork()`; `canAcceptAugment` rejects `AugmentTypes.SPEED` and delegates to `IndustrialMachineTile.canAcceptAugment`); `com/buuz135/industrial/block/resourceproduction/tile/LaserDrillTile.class` (constructor passes `acceptsRangeUpgrades = false`; `getMaxProgress()` returns `LaserDrillConfig.maxProgress`; `work()` increments the target base's bar by 1 and returns `WorkAction(1.0f, LaserDrillConfig.powerPerOperation)` when the target is an `ILaserBase` and the drill has energy, otherwise `WorkAction(1.0f, 0)`). Pack: `config/industrialforegoing/machine-resource-production.toml` (`[MachineResourceProductionConfig.FluidLaserBaseConfig] maxProgress = 20`; `[MachineResourceProductionConfig.LaserDrillConfig] maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`); `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` (tier-6 addon NBT). **My inference:** 20 × 0.39999998f floors to 7 and 50 × 0.39999998f floors to 19 in Java float arithmetic; tick count from 19 divided by 7 per tick.

## How the base turns drill work into fluid

The base has one `ProgressBarComponent` (called `work`) with **`progressIncrease = 0`**, so the base never advances its own bar — only Laser Drills do. Each time a Laser Drill completes a cycle its `work()` increments this bar by 1 (if the drill has 1,000 FE and has found the base as its `ILaserBase` target). The base itself does not consume energy.

When the bar's progress reaches `maxProgress`, the next tick resets it to **0** and runs `onWork()` **once**:

- The lens slot must contain a matching catalyst (a coloured Laser Lens).
- `onWork()` filters the `laser_drill_fluid` recipes by catalyst, the base's mining depth and biome, and — if the recipe names an entity — a valid `LivingEntity` in the base's area with **more than 5 HP**; it hits that entity for 5 damage and fills the output tank with the recipe's fluid.
- For an entity-less recipe it fills the output directly.

Because `onWork()` runs at most once per tick and the bar resets to 0 on completion, the base can produce at most **one operation per tick**; base progress beyond `maxProgress` on a firing tick is discarded by the reset (**My inference** from the reset code). Keep the output tank drained — a full tank does not stop `onWork()` from consuming the progress.

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `FluidLaserBaseTile.class` constructor (progress bar `setProgressIncrease(0)`, `setOnStart` lambda sets `maxProgress = floor(FluidLaserBaseConfig.maxProgress × Efficiency value)`, `setOnFinishWork` = `this::onWork`); `FluidLaserBaseTile.onWork()` and `lambda$onWork$10` (lens slot check; filters `LASER_DRILL_FLUID_TYPE` by catalyst and `getValidRarity(biome, miningDepth)`; entity branch finds `LivingEntity` in the box, requires health > 5.0, deals 5 damage, then fills the recipe output; `EMPTY` entity fills directly); `LaserDrillTile.work()` (`target` must be an `ILaserBase`, `hasEnergy(powerPerOperation)`, then `getBar().setProgress(getBar().getProgress() + 1)` and returns `WorkAction(1.0f, powerPerOperation)`). `titanium-1.20.1-3.8.37.jar` → `com/hrznstudio/titanium/component/progress/MultiProgressBarHandler.class` (`update()` calls `onStart()` when `progress == 0`, then `tickBar()`; `tickBar()` resets to 0 and calls `onFinishWork` when `progress >= maxProgress` for `increaseType = true`) and `ProgressBarComponent.class`. Pack config `FluidLaserBaseConfig.maxProgress = 20`. See [[Ether Gas]] for the concrete lens/mob recipes and output amounts.

## Addons the Fluid Laser Base accepts

Addon slots take **one addon of each augment type**. `FluidLaserBaseTile.canAcceptAugment` refuses **Speed** up front and then defers to `IndustrialMachineTile.canAcceptAugment`, which accepts the standard Industrial Foregoing types **Efficiency**, **Processing** and **Range**.

| Addon type | Tier-6 item (this pack) | Can go in the Fluid Laser Base? | Effect in the Base |
|---|---|---|---|
| **Speed** | `ifeu:speed_addon_6` (NBT `Speed:7.0f`) | **No — rejected** | `FluidLaserBaseTile.canAcceptAugment` returns false for any item with the SPEED augment type |
| **Efficiency** | `ifeu:efficiency_addon_6` (NBT `Efficiency:0.39999998f`) | **Yes** | Sets the base bar's max progress to `floor(20 × value)`; tier 6 gives **7** progress steps (vs 20 with no addon) |
| **Processing** | `ifeu:processing_addon_6` (NBT `Processing:7.0f`) | Yes (one per type) | **No effect** — `FluidLaserBaseTile` never reads the PROCESSING augment |
| **Range** | `industrialforegoing:range_addon*` | Yes (one per type) | **No effect** — the base never reads the RANGE augment |
| ifeu custom addons | `ifeu:thread_addon_*`, `apple_addon_*`, `heal_addon_*`, `chance_addon_*`, `silk_addon_*` | No | They use `IFEUAugmentTypes`, not the standard SPEED / EFFICIENCY / PROCESSING / RANGE types that `IndustrialMachineTile.canAcceptAugment` checks |

**Practical answer:** put **Efficiency tier 6** in the Fluid Laser Base. It is the only base addon that changes output. Do not put Speed (it cannot be inserted); Processing and Range can be inserted but do nothing there.

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `FluidLaserBaseTile.canAcceptAugment` (checks `AugmentWrapper.hasType(stack, AugmentTypes.SPEED)` → false, else `super`); `IndustrialMachineTile.canAcceptAugment` (accepts one each of SPEED, EFFICIENCY, `ProcessingAddonItem.PROCESSING`, `RangeAddonItem.RANGE`; returns false for anything else); `FluidLaserBaseTile.lambda$new$2` (the only augment read is EFFICIENCY: `maxProgress = (int) Math.floor((float) FluidLaserBaseConfig.maxProgress * efficiencyValue)`); no RANGE or PROCESSING references in `FluidLaserBaseTile.class`. `ifeu-1.20.1-2.5.000.jar` → `ModSpeedAddonItem` extends `SpeedAddonItem`, `ModEfficiencyAddonItem` extends `EfficiencyAddonItem`, `ModProcessingAddonItem` extends `ProcessingAddonItem` (so the ifeu tier 3–6 items carry the standard augment types); `IFEUAddonItem` / `ModThreadAddonItem` use `IFEUAugmentTypes` instead; `ifeu.mixins.json` has no Fluid Laser Base or Laser Drill mixin. Pack: `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` outputs `ifeu:efficiency_addon_6` with `{TitaniumAugment:{Efficiency:0.39999998f}}`, `ifeu:processing_addon_6` with `{TitaniumAugment:{Processing:7.0f}}`, `ifeu:speed_addon_6` with `{TitaniumAugment:{Speed:7.0f}}`.

## Laser Drill addons

A **Laser Drill** (`industrialforegoing:laser_drill`) extends `IndustrialAreaWorkingTile` with `acceptsRangeUpgrades = false`, so its Range addon is rejected. Its accepted addons are **Speed**, **Efficiency** and **Processing** (one each). The addons are applied by `IndustrialWorkingTile`:

| Addon | Tier-6 item | Tier-6 NBT | Effect in the Laser Drill |
|---|---|---|---|
| **Speed** | `ifeu:speed_addon_6` | `Speed:7.0f` | Working-bar `progressIncrease` becomes `(int) 7.0 = 7` per tick |
| **Efficiency** | `ifeu:efficiency_addon_6` | `Efficiency:0.39999998f` | Working-bar `maxProgress` becomes `floor(50 × 0.39999998f) = 19` (from `LaserDrillConfig.maxProgress = 50`) |
| **Processing** | `ifeu:processing_addon_6` | `Processing:7.0f` | `work()` runs `1 + (int)(7.0 − 1) = 7` times at the end of each cycle, each call costing 1,000 FE |
| **Range** | any | — | **Rejected** — `acceptsRangeUpgrades = false` in the `LaserDrillTile` constructor |

The drill's working bar is a countdown (`setIncreaseType(false)`): it starts at its `maxProgress` and subtracts `progressIncrease` each tick; when it reaches 0 or less, the tile resets it and runs the finish work. With all three tier-6 addons (your current setup): maxProgress = **19**, Speed = **7** per tick, so 19 → 12 → 5 → −2 and the cycle completes on the **3rd tick** (**My inference**); Processing then calls `work()` **7** times, each adding +1 to the Fluid Laser Base bar and consuming **1,000 FE** (7,000 FE per cycle, about **2,333 FE/t** per drill).

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `LaserDrillTile` constructor (`IndustrialAreaWorkingTile(..., RangeType.BEHIND, false, LaserDrillConfig.powerPerOperation, ...)`); `IndustrialAreaWorkingTile.canAcceptAugment` (Range only if `acceptsRangeUpgrades`; otherwise delegates to `IndustrialWorkingTile.canAcceptAugment`); `IndustrialWorkingTile` constructor (`ProgressBarComponent` initialized `progress = maxProgress = getMaxProgress()`, `setIncreaseType(false)`, `setOnFinishWork`, `setOnTickWork`); `IndustrialWorkingTile.lambda$new$1` (Speed → `progressIncrease = (int) speedValue`); `IndustrialWorkingTile.lambda$new$0` (calls `work()` once, then `(int)(Processing value − 1)` more times, extracting `WorkAction.getEnergyConsumed()` after each; sets bar max from Efficiency and resets progress to `maxProgress × workAmount`); `IndustrialWorkingTile$1` (custom progress bar); `titanium-1.20.1-3.8.37.jar` → `ProgressBarComponent.tickBar` (countdown branch subtracts `progressIncrease`). Pack: `config/industrialforegoing/machine-resource-production.toml` (`LaserDrillConfig.maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`); `add_dissolution_chamber.js` tier-6 NBT values. **My inference:** 19 down by 7 per tick finishes on the 3rd tick; 7,000 FE ÷ 3 ticks ≈ 2,333 FE/t.

## Maximising output

1. **Fluid Laser Base:** install **Efficiency tier 6** (`ifeu:efficiency_addon_6`). It lowers the base's required progress from 20 to **7** steps — a **2.857×** speed-up at the same drill rate (**My inference**). Do not install Speed (rejected); Processing and Range add nothing.
2. **Laser Drills:** your **Speed tier 6 + Processing tier 6 + Efficiency tier 6** is already the maximum standard setup — one cycle every 3 ticks, 7 `work()` calls (7 base progress) per cycle, 7,000 FE per cycle per drill. Range cannot be added to drills. IFEU custom addons (Thread etc.) cannot be added either.
3. **Match the drill cycle to the base bar:** with base Efficiency tier 6 the bar needs **7** progress, and one tier-6 drill supplies exactly **7** per 3-tick cycle — so one drill completes one base operation per cycle (about one operation every 3 ticks, **My inference**). Extra drills add base progress faster, up to the base's one-operation-per-tick cap, but the bar resets to 0 on firing, so bursts that push it past 7 on the same tick waste the excess (**My inference** — stagger or limit drills rather than assuming every drill adds full throughput).
4. **Keep the recipe running:** the base needs a matching **Laser Lens** in its lens slot, the correct depth/biome, and (for mob recipes) a living target with more than 5 HP in its area; keep it alive (a [[Stasis Chamber]] heals it) and keep the **32,000 mB** output tank drained.
5. **Pick the recipe:** the base's addons change speed, not the amount per operation. For Ether Gas, the pack's **Piglich + blue lens** recipe gives **25 mB** per operation versus **10 mB** for **Wither + purple lens** — see [[Ether Gas]].

> [!info] Sourced
> Arithmetic is based on `FluidLaserBaseConfig.maxProgress = 20` and `LaserDrillConfig.maxProgress = 50` in `config/industrialforegoing/machine-resource-production.toml`, the tier-6 NBT values in `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`, and the addon formulas in `FluidLaserBaseTile`, `IndustrialWorkingTile` and `ProgressBarComponent` listed above. Ether Gas amounts and lens/mob recipes are sourced in [[Ether Gas]].

## Project Infinity notes

- **Pack config values:** `FluidLaserBaseConfig.maxProgress = 20`; `LaserDrillConfig.maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`.
- **Tier-6 addons are ifeu items.** The pack removes the addon's own high-tier recipes in `kubejs/server_scripts/recipe_change/remove_recipes.js` (lines 316–329) and supplies its own tier 3–6 recipes in `kubejs/server_scripts/mods_recipes/industrialforegoing/add_kubejs.js` and `add_dissolution_chamber.js`; the tier-6 recipes set `Speed:7.0f`, `Processing:7.0f` and `Efficiency:0.39999998f`. There are no higher tiers in the pack.
- **No IFEU machine hooks.** `ifeu.mixins.json` only patches `block.MixinMachineFrameItem`, `entity.MixinHydroponicBedTile`, `entity.MixinStasisChamberTile`, `item.MixinAugmentWrapper`, `screen.MixinSlotsScreenAddon` and `slot.MixinUpdatableSlotItemHandler` — none touches the Fluid Laser Base or Laser Drill. The ifeu `Thread`, `Apple`, `Heal`, `Chance` and `Silk` addons are not accepted by either machine.

> [!info] Sourced
> Pack: `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/recipe_change/remove_recipes.js` lines 315–329; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_kubejs.js`; `add_dissolution_chamber.js`. IFEU jar: `ifeu.mixins.json`; `net/yxiao233/ifeu/api/item/{ModSpeedAddonItem,ModEfficiencyAddonItem,ModProcessingAddonItem,IFEUAddonItem,ModThreadAddonItem}.class`.

## Sources

| Source | Supports |
|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | `FluidLaserBaseBlock`, `FluidLaserBaseTile` / `$1`, `LaserDrillTile`, `FluidLaserBaseConfig`, `LaserDrillConfig`, `IndustrialMachineTile`, `IndustrialWorkingTile` / `$1`, `IndustrialAreaWorkingTile`, `RangeManager`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem`, lang, patchouli resource-production entries |
| `titanium-1.20.1-3.8.37.jar` (local instance) | `ProgressBarComponent` (`tickBar`, `setMaxProgress`), `MultiProgressBarHandler` (`update`: `onStart` at progress 0, finish/reset at max), `AugmentWrapper` |
| `ifeu-1.20.1-2.5.000.jar` (local instance) | `ModSpeedAddonItem`, `ModEfficiencyAddonItem`, `ModProcessingAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `MixinAugmentWrapper`, `ifeu.mixins.json` |
| Pack 0.0.53.3 files (local Prism instance) | `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js` |

Specific files and classes read for **[[Fluid Laser Base]]**:

- Industrial Foregoing jar: `com/buuz135/industrial/block/resourceproduction/FluidLaserBaseBlock.class`; `.../tile/FluidLaserBaseTile.class`, `$1`; `.../tile/LaserDrillTile.class`; `com/buuz135/industrial/block/tile/{IndustrialMachineTile,IndustrialWorkingTile,IndustrialWorkingTile$1,IndustrialAreaWorkingTile,RangeManager}.class`; `com/buuz135/industrial/item/addon/{AddonItem,SpeedAddonItem,EfficiencyAddonItem,ProcessingAddonItem,RangeAddonItem}.class`; `assets/industrialforegoing/lang/en_us.json`; patchouli `resource_production/{fluid_laser_base,laser_drill}.json`.
- Titanium jar: `com/hrznstudio/titanium/component/progress/{ProgressBarComponent,MultiProgressBarHandler}.class`.
- IFEU jar: `net/yxiao233/ifeu/api/item/{ModSpeedAddonItem,ModEfficiencyAddonItem,ModProcessingAddonItem,IFEUAddonItem,ModThreadAddonItem,IFEUAugmentTypes}.class`; `net/yxiao233/ifeu/mixin/item/MixinAugmentWrapper.class`; `ifeu.mixins.json`; `assets/ifeu/lang/en_us.json`.
- Pack: `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/server_scripts/recipe_change/remove_recipes.js`.

> [!warning] Not observed in a running world
> The addon acceptance, progress formulas, tick counts and FE rates come from the 3.5.28 Industrial Foregoing, 3.8.37 Titanium and 1.20.1-2.5.000 ifeu jar bytecode plus the pack config; none was measured with a running Fluid Laser Base and drills.

## Related

- [[Ether Gas]] — lens/mob recipes, depth/biome conditions and output amounts for the Fluid Laser Base
- [[Stasis Chamber]] — keeps the Wither/mob alive and still while the base drains it
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
