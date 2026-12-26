---
type: reference
title: Stasis Chamber
summary: "How Industrial Foregoing's Stasis Chamber works — the 3×3×3 box above it, the 1,000 FE operation that freezes mobs, slows players and heals both, the 50-tick AI release and the addons the pack adds."
keywords:
  - stasis chamber
  - stasis_chamber
  - industrial foregoing
  - freeze
  - hold mobs
  - no ai
  - noai
  - heal
  - heal addon
  - ifeu
  - wither
  - ether gas
  - working area
  - range addon
  - speed addon
  - efficiency addon
  - processing addon
  - boss bar
mod: Industrial Foregoing
mod_version: 1.20.1-3.5.28
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/industrial-foregoing
  - machine
  - guide
---

# Stasis Chamber

> [!abstract] In one line
> How Industrial Foregoing's Stasis Chamber works — the 3×3×3 box above it, the 1,000 FE operation that freezes mobs, slows players and heals both, the 50-tick AI release and the addons the pack adds.

The **Stasis Chamber** (`industrialforegoing:stasis_chamber`) is an Industrial Foregoing machine block. While it has power and a mob is in the **3×3×3 cube directly above it**, it freezes the mob (sets its `NoAI` flag), hides the Wither's and Ender Dragon's boss bars, and rolls a small heal for every mob and player in that box. A mob's AI comes back 50 ticks after the last freeze update.

## On this page

- [[#At a glance]]
- [[#What one operation does]]
- [[#Working area and placement]]
- [[#Power, timing and addons]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block | `industrialforegoing:stasis_chamber` — Industrial Foregoing 3.5.28, Misc creative tab |
| Craft | shaped 3×3 `sss / gmg / ipi` — **soul sand** ×3 / **ghast tear**, **advanced machine frame**, **ghast tear** / **gold gear**, **piston**, **gold gear** → 1 Stasis Chamber |
| Power | **10,000 FE** buffer; **1,000 FE per operation**; runs with no redstone signal (default redstone mode IGNORE) |
| Working area | a fixed **3×3×3 cube directly above** the block: x ±1, y +1…+3, z ±1; **no Range Addon** |
| Per operation, mobs in the box | every `Mob`: `NoAI` on, `StasisChamberTime` written; **25 %** chance to heal **1 HP** (with the ifeu heal addon: `1 + 3 × tier` HP) |
| Per operation, players in the box | **Slowness** 25 ticks at amplifier **135**, plus **50 %** chance to heal 1 HP |
| Release | `NoAI` cleared **50 ticks (2.5 s)** after the last `StasisChamberTime` update |
| Timing | `maxProgress = 50`: first operation after 50 ticks, then one every **25 ticks (1.25 s)** while powered (**My inference** from the bar code — see [[#Power, timing and addons]]) |

## What one operation does

A completed operation calls `work()` once — or 2 / 3 times with a Processing Addon ([[#Power, timing and addons]]). When the machine holds at least `powerPerOperation` (1,000 FE):

**Mobs — every `Mob` whose hitbox intersects the working area:**
- `mob.setNoAi(true)` — the mob's AI is switched off, so it does not walk or attack while the flag is held.
- `mob.getPersistentData().putLong("StasisChamberTime", level.getGameTime())` — the timestamp the release handler reads.
- If `!mob.canChangeDimensions()` and the level is a `ServerLevel`: for **every player in the level** (`level.players()`), call `stopSeenByPlayer` when `disableBossBars` is true (the pack's setting) or `startSeenByPlayer` when it is false. In vanilla only the **Wither** and the **Ender Dragon** override `canChangeDimensions()` to return false, so those are the boss bars this affects.
- **25 %** chance (`nextBoolean()` twice) to `heal(1)` HP.

**Players — every `Player` in the working area:**
- `addEffect(new MobEffectInstance(MobEffects.MOVEMENT_SLOWDOWN, 25, 135))` — **Slowness** for 25 ticks at amplifier 135, refreshed every operation. That is effectively pinned in place (**My inference**).
- **50 %** chance (`nextBoolean()` once) to `heal(1)` HP.

With less than 1,000 FE stored, `work()` does nothing: no freeze, no Slowness, no heal. The code touches only `Mob` and `Player` entities — anything else in the box is ignored (the mod's own guide says "any entity"; the loops are `Mob` and `Player`).

**Release.** The mod's `ModuleMisc` registers a `LivingEvent.LivingTickEvent` handler filtered to `Mob`s carrying a `StasisChamberTime` tag. When `StasisChamberTime + 50 <= level.getGameTime()`, it calls `setNoAi(false)`. A mob's AI therefore returns **50 ticks (2.5 s)** after its last freeze update — when it leaves the box, the chamber is broken, or the chamber stops working. The tag is never removed: once the 50 ticks have passed, the handler calls `setNoAi(false)` on that mob every tick (so any later `NoAI` on that same mob is cleared — a quirk of the implementation).

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `com/buuz135/industrial/block/misc/tile/StasisChamberTile.class` (`work()`, `getWorkingArea()`, `createEnergyStorage()`, `getMaxProgress()`, lambdas `work$0`–`work$2`; read with `javap -p -c`); `com/buuz135/industrial/block/tile/{IndustrialWorkingTile,IndustrialWorkingTile$1,IndustrialAreaWorkingTile,IndustrialMachineTile}.class`; `com/buuz135/industrial/module/ModuleMisc.class` (`generateFeatures`: the `LivingTickEvent` handler, `StasisChamberTime + 50 <= gameTime` → `setNoAi(false)`); `com/buuz135/industrial/config/machine/misc/StasisChamberConfig.class` (defaults 50 / 1000 / 10000 / true); patchouli `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/misc/stasis_chamber.json` ("When provided with power this machine will freeze and heal any entity that are in its working area."). Vanilla names resolved with the Mojang 1.20.1 client mappings + Forge `joined.tsrg`: `m_21557_` = `setNoAi`, `m_6072_` = `canChangeDimensions`, `m_6452_` = `stopSeenByPlayer`, `m_6457_` = `startSeenByPlayer`, `m_5634_` = `heal`, `MobEffects.f_19597_` = `MOVEMENT_SLOWDOWN`; `WitherBoss` and `EnderDragon` override `canChangeDimensions()` to return false.

## Working area and placement

- The working area is `Shapes.box(-1, 0, -1, 2, 3, 2).move(x, y + 1, z)`: the **3×3×3 cube directly on top of the chamber** — block x −1…+1, y +1…+3, z −1…+1. The chamber's own block is not part of the box; a mob standing beside it is not touched.
- `StasisChamberTile` overrides `getWorkingArea()` with that fixed box, and its constructor passes `acceptsRangeUpgrades = false`, so `IndustrialAreaWorkingTile.canAcceptAugment` rejects **Range Addons**. The box cannot be enlarged.
- The block is rotatable four ways (`getRotationType()` = `FOUR_WAY`), but the box is axis-aligned around the block and does not depend on which way it faces.
- The base class's area-preview button in the GUI uses the same `getWorkingArea()`, so it shows exactly the cube that is frozen.
- For the **Wither** setup the chamber goes directly under it — the pack's Ether Gas quest says *"Put a Stasis Chamber under the wither so its not moving and destroys your Base"*. See [[Ether Gas]].

> [!info] Sourced
> `StasisChamberTile.getWorkingArea()` (bytecode: `Shapes.m_83048_(-1, 0, -1, 2, 3, 2)` then `m_83216_` moved to `pos.x`, `pos.y + 1`, `pos.z`); constructor passes `RangeManager.RangeType.TOP` and `iconst_0` for `acceptsRangeUpgrades`; `IndustrialAreaWorkingTile.canAcceptAugment` rejects `RangeAddonItem.RANGE` when `acceptsRangeUpgrades` is false; `StasisChamberBlock.getRotationType()` returns `FOUR_WAY`. Pack quest text: `config/ftbquests/quests/chapters/industrial_foregoing.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest30.description2`).

## Power, timing and addons

**Energy.** The machine has a **10,000 FE** buffer (`maxStoredPower`) and no per-tick cost: `work()` checks `hasEnergy(powerPerOperation)` (1,000 FE in the pack) and its returned `WorkAction` carries `energyConsumed = powerPerOperation`, which the tile extracts once after `work()`. Under 1,000 FE it does nothing. Redstone mode defaults to **IGNORE** (runs without a signal; the GUI's redstone button changes it).

**Progress bar.** The bar is a decreasing `ProgressBarComponent` (Titanium) created at `progress = maxProgress = 50`, which loses `progressIncrease` (default 1) per tick:

- At 0 the machine calls `work()` and the bar is set from the action's `workAmount`.
- A successful operation returns `workAmount = 0.5`, so the bar is reset to `floor(50 × 0.5) = 25` → the next operation is **25 ticks (1.25 s)** later. With the default 1,000 FE per operation that is **40 FE/t at steady state (My inference)**.
- No energy returns `workAmount = 1.0` and `energyConsumed = 0` → the bar resets to 50, so it retries every **50 ticks (2.5 s)**.
- The **first** operation comes 50 ticks after the bar starts full.

**Addons.** `IndustrialMachineTile.canAcceptAugment` accepts **one addon of each type** (a second of the same type is refused). The values are the items' `TitaniumAugment` NBT:

| Addon | Items (tier 1 / 2) | Stored value | Effect on the Stasis Chamber |
|---|---|---|---|
| **Speed** | `industrialforegoing:speed_addon_1` / `speed_addon_2` | Speed **2.0** / **3.0** | `progressIncrease` becomes 2 / 3 per tick instead of 1 — a shorter cycle |
| **Efficiency** | `industrialforegoing:efficiency_addon_1` / `efficiency_addon_2` | Efficiency **0.9** / **0.8** | bar max becomes `floor(50 × value)` = **45** / **40** |
| **Processing** | `industrialforegoing:processing_addon_1` / `processing_addon_2` | Processing **2.0** / **3.0** | runs `work()` **2** / **3** times per cycle (1 + (value − 1)), each paying 1,000 FE — so the effects, heal rolls and Slowness refresh 2 / 3 times per cycle |
| **Range** | `industrialforegoing:range_addon*` | — | **rejected** — `acceptsRangeUpgrades = false` |

The machine reads only the first addon of each type (`.getInstalledAugments(type).get(0)`).

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `IndustrialWorkingTile` (`new ProgressBarComponent(30, 20, getMaxProgress(), getMaxProgress())`, `setIncreaseType(false)`, `setOnFinishWork` = `lambda$new$0` which calls `work()` and extracts `WorkAction.getEnergyConsumed()`, `setOnTickWork` = `lambda$new$1` setting `progressIncrease` from the Speed augment; `getMaxProgress()` = 50; `createEnergyStorage()` = `new EnergyStorageComponent(maxStoredPower, 10, 20)` → capacity 10,000, the other two numbers are the GUI bar position); `StasisChamberTile.work()` returns `WorkAction(this, 0.5f, powerPerOperation)` when it has energy and `WorkAction(this, 1.0f, 0)` otherwise; `IndustrialMachineTile` constructor sets `RedstoneAction.IGNORE`; `canAcceptAugment` one-per-type; `SpeedAddonItem` `setType(SPEED, 1 + tier)` → 2.0 / 3.0; `EfficiencyAddonItem` `setType(EFFICIENCY, 1 − 0.1 × tier)` → 0.9 / 0.8; `ProcessingAddonItem` `setType(PROCESSING, 1 + tier)` → 2.0 / 3.0; `data/industrialforegoing/recipes/dissolution_chamber/*_addon_{1,2}.json` carry those NBT values. `titanium-1.20.1-3.8.37.jar` → `ProgressBarComponent.tickBar`, `MultiProgressBarHandler.update`. Patchouli `basics/addons.json`: Speed Tier 1 +1 / Tier 2 +2, Efficiency Tier 1 −10 % / Tier 2 −20 %, Processing Tier 1 +1 / Tier 2 +2 operations.

## Project Infinity notes

- **Config.** `config/industrialforegoing/machine-misc.toml` → `[MachineMiscConfig.StasisChamberConfig]` has `maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`, `disableBossBars = true` — the mod defaults. The file's comment above `powerPerOperation` says "Amount of Power Consumed per Tick", but the code charges it per operation.
- **Recipe.** The pack leaves `data/industrialforegoing/recipes/stasis_chamber.json` untouched (no KubeJS override or removal): shaped `sss / gmg / ipi` with 3 soul sand, 2 ghast tears, an `industrialforegoing:machine_frame/advanced` tag, a `forge:gears/gold` tag ×2 and a piston. Quest 26 in the *Industrial Foregoing* chapter asks for the block.
- **`ifeu` — Industrial Foregoing: Extra Upgrades.** The pack installs `ifeu-1.20.1-2.5.000.jar` ("Industrial Foregoing: Extra Upgrades"). Its `MixinStasisChamberTile` rewrites `StasisChamberTile.work()` with the same logic except that **the mob heal becomes `1 + 3 × heal-addon tier` HP** (tier 0 with no addon = 1 HP), and its `canAcceptAugment` accepts `ifeu:heal_addon_1` … `ifeu:heal_addon_6` ("Addon: Heal Tier 1–6", tooltip *"Used in the Stasis Chamber to restore mob's health"*). With a heal addon the per-trigger heal is **4 / 7 / 10 / 13 / 16 / 19 HP** for tiers 1–6 (**My inference** from the formula). Players in the box are unchanged (Slowness 25 / 135 plus 50 % 1 HP). Quest 46 asks for `ifeu:heal_addon_1`: *"With this Addon you can Heal mobs with the Stasis Chamber so they dont die"*.
- **Quest text conflict.** The pack's Stasis Chamber quest (quest 26) says *"With the Stasis Chamber you can hold mobs in one place so they dont move (but they will slowly lose health)"*. In 3.5.28 and in the ifeu mixin the chamber **never damages** a mob — the only health change is the heal roll above. Treat "slowly lose health" as wrong for this pack version.
- **Collections of Optimizations.** `config/collections_of_optimizations-common.toml` → `industrialforegoing.skipStasisTagChurn = true` lets the mod's `MixinModuleMisc` short-circuit the `StasisChamberTime` filter for mobs that lack the tag (so it does not create a ForgeData compound on every mob). Mobs that *do* carry the tag still reach the handler, so the AI release above works the same.
- **Used for Ether Gas.** The pack's Ether Gas quest says to put a Stasis Chamber under the Wither so it is "not moving and destroys your Base": the Wither is frozen by `NoAI`, and `disableBossBars = true` hides its boss bar from players. See [[Ether Gas]].

> [!info] Sourced
> Pack: `config/industrialforegoing/machine-misc.toml` (`[MachineMiscConfig.StasisChamberConfig]`, lines 14–23); `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (quests `5B6EC8BD14EAA0DF` = Stasis Chamber, `4DE479CF689A5A65` = Ether Gas, `59A3F536B6B19309` = heal addon) and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest26.description1`, `quest30.description2`, `quest46.description1`); no `stasis` in `kubejs/` except the localizer string. `ifeu-1.20.1-2.5.000.jar` → `META-INF/mods.toml`, `ifeu.mixins.json` (`entity.MixinStasisChamberTile`), `net/yxiao233/ifeu/mixin/entity/MixinStasisChamberTile.class` (`work()`: heal `1 + tier × 3`, `canAcceptAugment` for `IFEUAugmentTypes.HEAL`), `net/yxiao233/ifeu/api/item/{HealAddonItem,IFEUAddonItem}.class`, `net/yxiao233/ifeu/common/utils/AugmentInventoryHelper.class` (`getAugmentTier`), `assets/ifeu/lang/en_us.json`, `data/ifeu/recipes/dissolution_chamber/heal_addon_{1..6}.json`. `collections_of_optimizations-6.0.19-all.jar` → `com/misanthropy/collections_of_optimizations/mixin/industrialforegoing/MixinModuleMisc.class` (`coo$skipStasisTagChurn`: returns false only when `PersistentKeys.lacks(persistentData, "StasisChamberTime")`) and `.../core/PersistentKeys.class`.

> [!warning] Not observed in a running world
> The box shape, the 1,000 FE charge per operation, the 25 % / 50 % heal rolls, Slowness at amplifier 135, the boss-bar hiding and the 50-tick AI release all come from decompiled Industrial Foregoing, Titanium, ifeu and Collections of Optimizations bytecode plus the pack config. None of it was measured with the block placed in game.

## Sources

| Source | Supports |
|---|---|
| `industrial-foregoing-1.20.1-3.5.28.jar` (local 0.0.53.3 Prism instance) | `StasisChamberBlock`, `StasisChamberTile`, `StasisChamberConfig`, `IndustrialWorkingTile` / `$1`, `IndustrialAreaWorkingTile`, `IndustrialMachineTile`, `ModuleMisc`, `SpeedAddonItem` / `EfficiencyAddonItem` / `ProcessingAddonItem` / `RangeAddonItem`, patchouli `misc/stasis_chamber.json` and `basics/addons.json`, `data/industrialforegoing/recipes/stasis_chamber.json` and `dissolution_chamber/*_addon_{1,2}.json`, lang |
| `titanium-1.20.1-3.8.37.jar` (local instance) | `ProgressBarComponent` (`tickBar`), `MultiProgressBarHandler` (`update`), `EnergyStorageComponent` |
| `ifeu-1.20.1-2.5.000.jar` (local instance) | `MixinStasisChamberTile`, `HealAddonItem`, `IFEUAddonItem`, `AugmentInventoryHelper`, `assets/ifeu/lang/en_us.json`, `heal_addon_{1..6}` recipes |
| `collections_of_optimizations-6.0.19-all.jar` (local instance) | `MixinModuleMisc`, `PersistentKeys` |
| Minecraft 1.20.1 client mappings + Forge 47.4.29 jars (local Prism libraries) | `canChangeDimensions` = `m_6072_`, `startSeenByPlayer` = `m_6457_`, `stopSeenByPlayer` = `m_6452_`, `MOVEMENT_SLOWDOWN` = `f_19597_`; `WitherBoss` / `EnderDragon` `canChangeDimensions()` override; `Entity` / `LivingEntity` / `Mob` bytecode |
| Pack 0.0.53.3 files (local Prism instance) | `config/industrialforegoing/machine-misc.toml`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`; `config/collections_of_optimizations-common.toml` |

Specific files and classes read for **[[Stasis Chamber]]**:

- Industrial Foregoing jar: `com/buuz135/industrial/block/misc/StasisChamberBlock.class`; `com/buuz135/industrial/block/misc/tile/StasisChamberTile.class`; `com/buuz135/industrial/config/machine/misc/StasisChamberConfig.class`; `com/buuz135/industrial/block/tile/{IndustrialWorkingTile,IndustrialWorkingTile$1,IndustrialWorkingTile$WorkAction,IndustrialAreaWorkingTile,IndustrialMachineTile}.class`; `com/buuz135/industrial/module/ModuleMisc.class`; `com/buuz135/industrial/item/addon/{Speed,Efficiency,Processing,Range}AddonItem.class`; `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/misc/stasis_chamber.json` and `basics/addons.json`; `data/industrialforegoing/recipes/stasis_chamber.json`; `data/industrialforegoing/recipes/dissolution_chamber/{speed,efficiency,processing}_addon_{1,2}.json`; `assets/industrialforegoing/lang/en_us.json`.
- Titanium jar: `com/hrznstudio/titanium/component/progress/{ProgressBarComponent,MultiProgressBarHandler}.class`; `com/hrznstudio/titanium/component/energy/EnergyStorageComponent.class`.
- IFEU jar: `net/yxiao233/ifeu/mixin/entity/MixinStasisChamberTile.class`; `net/yxiao233/ifeu/api/item/{HealAddonItem,IFEUAddonItem}.class`; `net/yxiao233/ifeu/common/utils/AugmentInventoryHelper.class`; `assets/ifeu/lang/en_us.json`; `data/ifeu/recipes/dissolution_chamber/heal_addon_{1..6}.json`.
- Collections of Optimizations jar: `com/misanthropy/collections_of_optimizations/mixin/industrialforegoing/MixinModuleMisc.class`; `.../core/PersistentKeys.class`.
- Minecraft 1.20.1 / Forge jars: `net.minecraft.world.entity.{Entity,LivingEntity,Mob}`, `net.minecraft.world.entity.boss.wither.WitherBoss`, `net.minecraft.world.entity.boss.enderdragon.EnderDragon`, `net.minecraft.world.effect.MobEffects`; names resolved with the Mojang 1.20.1 client mappings and Forge `joined.tsrg`.
- Pack: the files listed in the Sources table above.

## Related

- [[Ether Gas]] — the pack's main use: keeping the Wither still under a Fluid Laser Base
- [[Mob spawners]] — the rest of Industrial Foregoing's mob machinery in the pack
- [[Experience farms]] — where the XP drops go when a frozen mob is killed
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
