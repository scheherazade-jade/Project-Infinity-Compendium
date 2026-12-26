---
type: reference
title: Soul Laser Base
summary: "Industrial Foregoing: Souls — how the Soul Laser Base drains a Warden for 2 souls per Laser Drill-driven operation, how to get souls out via Soul Pipes to Soul Surges or into AE2 for the pack's Infinity Cell and Singularity recipes, and which addons it accepts."
keywords:
  - soul laser base
  - soul_laser_base
  - industrialforegoingsouls
  - soul pipe
  - soul_network_pipe
  - soul surge
  - soul_surge
  - warden souls
  - warden soul
  - warden
  - laser drill
  - addons
  - efficiency addon
  - processing addon
  - range addon
  - speed addon
  - soulplied energistics
  - ifsoulsdisks
  - me souls storage cell
  - souls storage cell
  - soul storage cell
  - molecularmanipulator
  - matter fabrication
  - infinity cell
  - singularity
mod: Industrial Foregoing: Souls
mod_version: 1.20.1-1.0.4
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/industrial-foregoing
  - machine
  - guide
---

# Soul Laser Base

> [!abstract] In one line
> Industrial Foregoing: Souls — how the Soul Laser Base drains a Warden for 2 souls per Laser Drill-driven operation, how to get souls out via Soul Pipes to Soul Surges or into AE2 for the pack's Infinity Cell and Singularity recipes, and which addons it accepts.

The **Soul Laser Base** (`industrialforegoingsouls:soul_laser_base`) is the soul-producing machine of **Industrial Foregoing: Souls**, supplied to this pack by the Forge 1.20.1 backport **`soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar`** (mod id `industrialforegoingsouls`, version 1.0.4; it also bundles **Soulplied Energistics**, the AE2 integration). The base has **no energy storage of its own**: an Industrial Foregoing **Laser Drill** moves its progress bar, and each completed operation drains a **Warden** inside a fixed 3×3×3 box for **2 souls**. Souls leave only through the block's **top face** — into **Soul Pipes** for **Soul Surge** machine acceleration, or into an **AE2** network through a **Storage Bus** on top.

## On this page

- [[#At a glance]]
- [[#How the base makes souls]]
- [[#Getting souls out: Soul Pipes and Soul Surges]]
- [[#Souls in AE2 and crafting uses]]
- [[#Addons the Soul Laser Base accepts]]
- [[#Speeding up soul production]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block | `industrialforegoingsouls:soul_laser_base` — **Soul Laser Base** (`industrialforegoingsouls` 1.0.4 backport) |
| Craft | shaped 3×3 `ABA / CDC / GSG`: `forge:plastic` ×2, `minecraft:sculk_shrieker`, `minecraft:iron_bars` ×2, `industrialforegoing:machine_frame/advanced`, `forge:gears/diamond` ×2, `minecraft:sculk_catalyst` |
| Power | none — energy capacity **0**, energy bar hidden |
| Progress source | an Industrial Foregoing **Laser Drill** (`industrialforegoing:laser_drill`) whose working area finds the base as its `ILaserBase` target; each drill `work()` adds **+1** progress and costs the drill **1,000 FE** |
| Progress needed | **20** (`MAX_PROGRESS = 20`); an **Efficiency Addon** lowers it to `floor(20 × value)` — 18 / 16 / 14 / 12 / 10 / **7** for tiers 1–6 |
| Warden box | **3×3×3 blocks centred on the base**: x ±1, y −1…+1, z ±1; only `minecraft:warden` entities count |
| Per operation | the first Warden in the box loses **4 HP**; the base gains **2 souls** (`DAMAGE_PER_OPERATION = 4`, `SOULS_PER_OPERATION = 2`); `KILL_WARDEN = false` |
| Soul tank | **1,350** (`SOUL_STORAGE_AMOUNT`); the soul handler is exposed **only on the top face** (`Direction.UP`) |
| Addons | **4 augment slots**; **Efficiency** works; **Processing** and **Range** are accepted but do nothing; **Speed** is rejected |
| Getting souls out | **Soul Pipe** on top → **Soul Surge** on a machine; or **AE2 Storage Bus** on top → ME network (needs ME Souls Storage Cells) |
| Pack crafting use | Molecular Manipulator **Matter Fabrication**: **12,800 souls per Infinity Cell** (all 15 cells) and **6,400 souls** for the Singularity |

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `META-INF/mods.toml` (mod id `industrialforegoingsouls`, version `1.0.4`, `displayName = "Industrial Foregoing Souls"`, `authors = "Buuz135, Rid - backporter:Rerurate_514"`); `com/buuz135/industrialforegoingsouls/block/tile/SoulLaserBaseBlockEntity.class` (`createEnergyStorage()` = `new EnergyStorageComponent(0, 4, 10)`; `setShowEnergy(false)`; progress bar constructor `ProgressBarComponent(74, 42, 0, ConfigSoulLaserBase.MAX_PROGRESS)`, `setProgressIncrease(0)`, `canIncrease`/`canReset` both return `true`, `onFinishWork = this::onWork`, `onStart` no-op); `.../block/SoulLaserBaseBlock.class`; `.../capabilities/SLBSoulCap.class` (`getTankCapacity` = `ConfigSoulLaserBase.SOUL_STORAGE_AMOUNT`; `fill` = 0; `drain` → `useSoul`), `SoulLaserBaseBlockEntity.getCapability` (soul capability only when `direction == Direction.UP`); `.../config/ConfigSoulLaserBase.class`; `data/industrialforegoingsouls/recipes/soul_laser_base.json`. `industrial-foregoing-1.20.1-3.5.28.jar` → `LaserDrillTile.work()` (`getBar().setProgress(getBar().getProgress() + 1)`; `WorkAction(1.0f, LaserDrillConfig.powerPerOperation)` only when target is `ILaserBase` and `hasEnergy(1000)`). Config `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml` (`SOUL_STORAGE_AMOUNT = 1350`, `MAX_PROGRESS = 20`, `KILL_WARDEN = false`, `DAMAGE_PER_OPERATION = 4`, `SOULS_PER_OPERATION = 2`). Pack `kubejs/server_scripts/mods_recipes/omnisequence/well_research.js` (`SOUL_AMOUNT = 12800`; `soul(amount)` = `{'#t': 'industrialforegoingsouls:soul', '#': amount}`; Infinity Cell recipes and singularity use `ae_inputs`).

## How the base makes souls

The base's own progress bar has **`progressIncrease = 0`**, so it never moves on its own. It is stepped by Industrial Foregoing **Laser Drills**:

1. A Laser Drill's working area is a 3×3×3 box **2 blocks behind its facing** (it looks for an `ILaserBase` block entity there). In the normal IF layout the drill sits on top of the base, facing the base; it can also be up to 3 blocks above or offset diagonally within that box.
2. Each time the drill's own countdown bar completes a cycle, it calls `work()`. If the drill holds at least `LaserDrillConfig.powerPerOperation` (**1,000 FE** in the pack), `work()` adds **+1** to the Soul Laser Base's progress bar; with no energy it adds nothing.
3. When the base's bar reaches its `maxProgress`, the next base tick resets the bar to 0 and calls `onWork()` once.

`onWork()` does this:

- Builds the box `Shapes.box(-1, 0, -1, 2, 3, 2)` moved to `(base.x, base.y − 1, base.z)` — the **3×3×3 cube centred on the base block** (x −1…+1, y −1…+1, z −1…+1).
- Finds `LivingEntity` in the box whose entity type equals `EntityType.WARDEN`, and takes the **first** one.
- If its health is **> 4** (or `KILL_WARDEN` is true), it lowers health by `DAMAGE_PER_OPERATION` (4), adds `SOULS_PER_OPERATION` (2) to `soulAmount` and syncs the value.
- Recomputes the bar's max from the **Efficiency** addon (`floor(20 × Efficiency value)`, or 20 with none) for the next batch.

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `SoulLaserBaseBlockEntity.onWork()` (box constants `Shapes.box(-1, 0, -1, 2, 3, 2).move(x, y - 1, z)`; `getEntitiesOfClass(LivingEntity.class, box, e -> e.getType().equals(EntityType.WARDEN))`; health check `getHealth() > DAMAGE_PER_OPERATION || KILL_WARDEN`; `setHealth(getHealth() - DAMAGE_PER_OPERATION)`; `soulAmount += SOULS_PER_OPERATION`; then `updateMaxProgress()`), `updateMaxProgress()` (`Math.floor(MAX_PROGRESS × (EFFICIENCY installed ? AugmentWrapper.getType(stack, EFFICIENCY) : 1))` → `work.setMaxProgress`), `lambda$onWork$5` (Warden entity-type predicate). `industrial-foregoing-1.20.1-3.5.28.jar` → `LaserDrillTile` (`getWorkingArea()` = `Shapes.box(-1, 0, -1, 2, 3, 2).move(pos.x + dir.x × 2, pos.y + dir.y × 2 − 1, pos.z + dir.z × 2)` where `dir = facing.getOpposite()`; `findTarget()` scans that box for `ILaserBase`; `work()` gives +1 progress and returns `WorkAction(1.0f, LaserDrillConfig.powerPerOperation)` when it has energy; `getMaxProgress()` = `LaserDrillConfig.maxProgress`); `IndustrialWorkingTile` (countdown bar; `work()` once per cycle, more with Processing). `titanium-1.20.1-3.8.37.jar` → `ProgressBarComponent.tickBar` (resets to 0 and runs `onFinishWork` when `progress >= maxProgress`), `MultiProgressBarHandler.update`. Pack `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`; `config/industrialforegoing/machine-resource-production.toml` (`LaserDrillConfig.maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`).

### Two quirks of the pack's 1.0.4 backport

The jar the pack ships is **not** byte-for-byte the upstream 1.0.9 code on GitHub's `1.20` branch. In the backport's `SoulLaserBaseBlockEntity.onWork()`:

- **The lens slot is not checked.** Upstream requires `catalyst.getStackInSlot(0)` to be `ModuleCore.LASER_LENS[11]` — the **blue Laser Lens** (`industrialforegoing:laser_lens11`) — before draining. The backport never reads the `catalyst` inventory in `onWork`, so the machine runs with an empty lens slot. The mod's JEI page still shows the blue lens as the input (`JEIPlugin.registerRecipes` builds `SoulLaserRecipe(EntityType.WARDEN, new ItemStack(ModuleCore.LASER_LENS[DyeColor.BLUE.getId()].get()), SOULS_PER_OPERATION)`), so keep a blue lens in the slot to match the intended recipe; it is harmless.
- **The 1,350 tank cap is not enforced on the add path.** Upstream checks `soulAmount + SOULS_PER_OPERATION <= SOUL_STORAGE_AMOUNT`; the backport adds 2 souls unconditionally. The tank capacity reported to pipes/AE2 is still 1,350.
- It also uses `setHealth(health − 4)` instead of `hurt(generic, 4)`, so the Warden is not "hit" in the damage-event sense.

> [!info] Sourced
> Backport jar `SoulLaserBaseBlockEntity.class` bytecode: `onWork()` contains no `SidedInventoryComponent.getStackInSlot` call, no `LASER_LENS` / `ModuleCore` reference and no `SOUL_STORAGE_AMOUNT` comparison; it calls `LivingEntity.setHealth(float)` (`m_21153_`). `JEIPlugin.class` builds the single recipe with `ModuleCore.LASER_LENS[DyeColor.BLUE.getId()]`; `data/industrialforegoing/recipes/dissolution_chamber/laser_lens11.json` makes `industrialforegoing:laser_lens11` from 4 `forge:glass_panes` + `forge:dyes/blue` + 250 mB latex. Comparison: upstream [Industrial-Foregoing-Souls `1.20` branch `SoulLaserBaseBlockEntity.java`](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing-Souls/blob/1.20/src/main/java/com/buuz135/industrialforegoingsouls/block/tile/SoulLaserBaseBlockEntity.java) (version 1.0.9 in `gradle.properties`) checks the lens (`ModuleCore.LASER_LENS[11]`), checks the soul cap, and uses `first.hurt(first.damageSources().generic(), DAMAGE_PER_OPERATION)`.

### The Warden stops at 4 HP

With the pack's `KILL_WARDEN = false`, the base only drains while the Warden's health is **greater than 4**; the Warden is never killed (the backport sets its health directly). With a vanilla 500 HP Warden that is **124 batches = 248 souls** before draining stops at 4 HP (**My inference**: `ceil((500 − 4) / 4) = 124`). To keep production going, replace the Warden, or keep it healed — an Industrial Foregoing [[Stasis Chamber]] freezes mobs in its 3×3×3 box and has a 25 % chance per operation to heal 1 HP, which is faster than the base drains a Warden that has no healing (**My inference**). One placement that puts a Warden in both boxes: Stasis Chamber directly under the Warden, Soul Laser Base directly above it, Laser Drill above the base (**My inference** from the two box shapes).

## Getting souls out: Soul Pipes and Soul Surges

The base has no manual soul extraction; its soul handler (`ISoulHandler`) is only returned for the **top face** (`getCapability(SoulCapabilities.BLOCK, Direction.UP)`). Anything that pulls souls must touch the top:

- **Soul Pipe** (`industrialforegoingsouls:soul_network_pipe`, "Soul Pipe") placed **directly on top of the base** starts pulling souls. A pipe checks each neighbour's soul capability on the face touching it (`neighbor.getCapability(SoulCapabilities.BLOCK, direction.getOpposite())`); only the pipe above the base sees the base's tank, and the pipe visually connects (`PipeState.BLOCK`) only on that side.
- **AE2 Storage Bus** placed on **top of the base** (see [[#Souls in AE2 and crafting uses]]).

### Soul Pipe network

- Soul Pipes have no GUI or filter. Adjacent Soul Pipes, and any Soul Surge adjacent to a pipe/surge, join one **Titanium block network** (a `SoulNetwork`). The network is **shared by every Soul Surge connected to it**.
- Every pipe scans its six neighbours every 20 ticks and caches the soul handlers it finds. Each server tick, each pipe **drains up to 4 souls** (`TRANSFER_RATE = 4`) from its cached soul handlers into the network — so the pipe above the base pulls at most **4 souls/tick** from it, and the base also refills 2 souls per completed operation.
- The network buffer is **4 souls per network element** (`SOUL_AMOUNT_PER_PIPE = 4` × number of pipes + surges in the network, `SoulNetwork.getMaxSouls()`). When the buffer is full, pipes stop draining (the base keeps its souls).

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `SoulPipeBlockEntity` (constructor; `refreshAdjacentCache`: every 20 ticks clears caches, stores adjacent block entities and any `SoulCapabilities.BLOCK` capability queried with `direction.getOpposite()`; `serverTick`: if network `soulAmount < maxSouls`, iterate cached handlers, `drain(4, SIMULATE)`, `network.addSouls(level, drained)`, `drain(added, EXECUTE)`; `lambda$serverTick$0`); `SoulPipeBlock.getConnectionType` (neighbour `SoulPipeBlock`/`SoulSurgeBlock` → `PIPE`; neighbour `INetworkDirectionalConnection.canConnect` or neighbour BE with `SoulCapabilities.BLOCK` on the facing side → `BLOCK`; else `NO`); `SoulNetwork` (`getMaxSouls()` = `graph.getElements().size() × IFSoulsMachines.SOUL_AMOUNT_PER_PIPE`; `addSouls` clamps at max; `useSoul` subtracts 1); `SoulSurgeBlockEntity`/`SoulPipeBlockEntity` both extend `NetworkBlockEntity` and create `DefaultSoulNetworkElement`; `ConfigSoulLaserBase`/`IFSoulsMachines`. Pack config `SOUL_AMOUNT_PER_PIPE = 4`.

### Soul Surge

A **Soul Surge** (`industrialforegoingsouls:soul_surge`) is a small block placed **against a face of the machine you want to accelerate**. It has no GUI; it draws souls from the pipe network it is attached to and runs the target block's ticker extra times.

| Fact | Value |
|---|---|
| Placement | place it on the face of the target block: `FACING_ALL = clicked face`, and the target is the block on the opposite side (`pos.relative(facing.getOpposite())`), i.e. the block it was placed against |
| Network | must touch a Soul Pipe network (surge blocks connect to pipes and to each other on any non-target side); all surges in the network share the same `SoulNetwork` buffer |
| Soul cost | **1 soul** from the network each time the surge needs a new charge; a charge lasts **300 ticks (15 s)** (`SOUL_TIME = 300`) and counts down one per tick while it is accelerating a valid target |
| Effect | while charged and enabled, each tick it calls the target block entity's `BlockEntityTicker` **4 extra times** (`ACCELERATION_TICK = 4`) — on top of the normal tick (the mod README calls it "4 times faster") |
| Air target | if the block in front is air: accelerates `LivingEntity` in that block **4 extra ticks per tick** (`ENTITIES_ACCELERATION_TICK = 4`; skips entities in `industrialforegoingsouls:cant_accelerate`), and has a **3 %** chance per tick to run `blockState.randomTick` 4 extra times (`RANDOM_TICK_ACCELERATION_CHANCE = 0.03`, `BLOCK_ACCELERATION_TICK = 4`) |
| Off switch | **any redstone signal** turns it off (`ENABLED = false`); it then consumes no soul and accelerates nothing |
| Stacking | multiple Soul Surges can touch different faces of the same machine; each charges and accelerates independently |
| Not accelerated | blocks in `industrialforegoingsouls:cant_accelerate` (by default only `industrialforegoingsouls:soul_surge`), blocks in `forge:tick_acceleration_disallowed`, and the config `SOUL_SURGE_IGNORE_BLOCKS` list |
| Target requirements | a block-entity target must have a `BlockEntityTicker` (`state.getTicker(level, be.getType()) != null`); a block with no ticker is skipped (and the charge does not tick down) |

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `SoulSurgeBlockEntity.serverTick` (returns if `!ENABLED`; if `tickingTime <= 0` and network has souls → `network.useSoul(level)` and `tickingTime = ConfigSoulSurge.SOUL_TIME`; while `tickingTime > 0`: `cachedTargetPos = pos.relative(state.getValue(FACING_ALL).getOpposite())`; `block = level.getBlockState(target)`; if not air, not `SoulTags.Blocks.CANT_ACCELERATE`, not `SoulTags.Blocks.FORGE_CANT_ACCELERATE`, not in `ConfigSoulSurge.SOUL_SURGE_IGNORE_BLOCKS` → `be = level.getBlockEntity(target)`; if `be != null` and `ticker = block.getTicker(level, be.getType()) != null` → call `ticker.tick(...)` `ACCELERATION_TICK` times and `tickingTime--`; if `block.isAir()` → random-tick roll with `RANDOM_TICK_ACCELERATION_CHANCE` running `randomTick` `BLOCK_ACCELERATION_TICK` times, then for each `LivingEntity` in the block not in `SoulTags.Entities.CANT_ACCELERATE` call `entity.tick()` (`m_8119_`) `ENTITIES_ACCELERATION_TICK` times and `tickingTime--`); `SoulSurgeBlock.m_6861_` (neighbour change: `hasNeighborSignal(pos)` → `ENABLED = !powered`; connection state properties); `SoulSurgeBlock.m_5573_` (`FACING_ALL = clicked face`; `TOP_CONN` for pipe/surge behind); `SoulTags$Blocks`/`$Entities` (`industrialforegoingsouls:cant_accelerate`, `forge:tick_acceleration_disallowed`); `data/industrialforegoingsouls/tags/blocks/cant_accelerate.json` (`["industrialforegoingsouls:soul_surge"]`). Pack `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml` (`SOUL_TIME = 300`, `ACCELERATION_TICK = 4`, `ENTITIES_ACCELERATION_TICK = 4`, `BLOCK_ACCELERATION_TICK = 4`, `RANDOM_TICK_ACCELERATION_CHANCE = 0.03`, `SOUL_SURGE_IGNORE_BLOCKS` = the listed `projectexpansion:*_power_flower`, `solarflux:sp_*`, `avaritia:neutron_collector`, `mysticalagriculture:ultimate_*` blocks and both `industrialforegoingsouls` pipe/surge blocks). Pack quest text `ftbquests.chapter.industrial_foregoing.quest29.description1` ("put it on a side of a machine (you can put multiple on one machine)").

The practical acceleration setup is therefore: **Soul Pipe on top of the Soul Laser Base → pipes run to one or more Soul Surges → each surge placed on a face of the machine (or Laser Drill) to accelerate**. Because the surge accelerates the target's ticker, pointing a surge at a **Laser Drill** speeds up the drill's countdown, which in turn feeds the Soul Laser Base faster (**My inference**).

## Souls in AE2 and crafting uses

The backport bundles **Soulplied Energistics**: it registers souls with AE2 as a non-item `AEKeyType` (`industrialforegoingsouls:soul`), key `SoulKey`, display name **"Warden Souls"** (`soulkey.name`). It does not add a physical soul item.

### Storage Bus on top → ME network

- Place an **AE2 Storage Bus** on the **top face** of the Soul Laser Base. The backport registers an AE2 external-storage strategy for the soul key type on the base's `ISoulHandler`: the bus sees `Warden Souls` up to the tank amount (capacity **1,350** reported), can **extract** (`drain`), and cannot insert (`fill` returns 0). The base's item tooltip says `*Souls can be accessed from the AE2 Storage Bus on top*`.
- To store them in AE2 you need a cell that accepts the soul key type: **ME Souls Storage Cells** from the companion mod **`ifsoulsdisks`** (jar `ifsoulsdisks-1.0-SNAPSHOT.jar`):

| Item | Id | Craft |
|---|---|---|
| ME Souls Cell Housing | `ifsoulsdisks:souls_cell_housing` | shaped `QSQ / ECE / IDI`: `ae2:quartz_glass` ×2, `industrialforegoingsouls:soul_surge`, `forge:plastic` ×2, `minecraft:echo_shard`, `minecraft:iron_ingot` ×2, `minecraft:diamond` |
| 1k ME Souls Storage Cell | `ifsoulsdisks:souls_storage_cell_1k` | housing + `ae2:cell_component_1k` |
| 4k ME Souls Storage Cell | `ifsoulsdisks:souls_storage_cell_4k` | housing + `ae2:cell_component_4k` |
| 16k ME Souls Storage Cell | `ifsoulsdisks:souls_storage_cell_16k` | housing + `ae2:cell_component_16k` |
| 64k ME Souls Storage Cell | `ifsoulsdisks:souls_storage_cell_64k` | housing + `ae2:cell_component_64k` |
| 256k ME Souls Storage Cell | `ifsoulsdisks:souls_storage_cell_256k` | housing + `ae2:cell_component_256k` |

- The cells are `BasicStorageCell`s with `SoulAEKeyType`, **1 type** and the normal tier byte sizes; `SoulAEKeyType.getAmountPerByte()` is **1**, so a soul costs 1 byte and the one type costs `bytesPerType` = 8 / 32 / 128 / 512 / 2,048 extra bytes. Usable souls for the single type are therefore about **1,016 / 4,064 / 16,256 / 65,024 / 260,096** (**My inference** from `BasicStorageCell`/`BasicCellInventory` byte accounting). Idle drain is the usual 0.5 / 1 / 1.5 / 2 / 2.5 AE/t.

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `soulplied_energistics/SoulpliedEnergistics.class` (`initAppliedSouls`, `onItemTooltip` adds `industrialforegoingsouls.storage_bus` to the Soul Laser Base item); `AppliedHelper.class` (`init` registers `SoulExternalStorageStrategy` for `SoulAEKeyType.TYPE`; `runRegister` registers `SoulAEKeyType`, `GenericSlotCapacities` 16, `ContainerItemStrategy`); `SoulExternalStorageStrategy.class` and `$SoulLaserDrillMEStorage` (`createWrapper` calls `getCapability(SoulCapabilities.BLOCK, fromPos, fromSide)`; `getAvailableStacks` adds `SoulKey` × `getSoulInTank(i)`; `extract` → `drain`; `insert` → `fill`), `SLBSoulCap.fill` returns 0; `SoulAEKeyType.class` (`getAmountPerByte() = 1`); `assets/industrialforegoingsouls/lang/en_us.json` (`soulkey.name` = "Warden Soul", `industrialforegoingsouls.storage_bus`). `ifsoulsdisks-1.0-SNAPSHOT.jar` → `META-INF/mods.toml` (mod id `ifsoulsdisks`), `IFSoulsDisksItems.class`, `SoulsStorageCell.class` (calls `BasicStorageCell(props, tier.componentSupplier().get(), housing, tier.idleDrain(), tier.bytes()/1024, tier.bytes()/128, 1, SoulAEKeyType.TYPE)`), `data/ifsoulsdisks/recipes/*`. `appliedenergistics2-forge-15.4.12.jar` → `BasicStorageCell`, `StorageTier` (`SIZE_1K` 1024 bytes … `SIZE_256K` 262144), `BasicCellInventory`.

### AE2 Interface / Pattern Provider bridge

- The backport also attaches a soul handler (`InterfaceSoulCap`) to every `appeng.*` block entity that exposes AE2's **generic internal inventory** (the ME Interface's local storage, `InterfaceLogic`, and the Pattern Provider's return inventory, `PatternProviderReturnInventory`). A **Soul Pipe touching such an AE2 block** can drain souls out of its internal inventory (up to 4/tick like any soul handler).
- **Requesting souls with an item:** the backport registers a `ContainerItemStrategy` for the soul key: **any item whose id namespace is `industrialforegoingsouls`** (`soul_laser_base`, `soul_network_pipe`, `soul_surge`) reports itself as containing **5 Warden Souls** (`getContainedStack` → `GenericStack(SoulKey, 5)`); extraction/insertion on the item are 0. AE2's fake/config slot click handler (`AEBaseMenu.handleFakeSlotAction` → `ContainerItemStrategies.getEmptyingAction`) turns such an item into a generic-stack slot of 5 Warden Souls. In practice: put e.g. a **Soul Pipe** into an **AE2 Interface's config/filter slot** (or a pattern slot) to request `Warden Souls` from the ME network instead of an item; the interface's internal inventory then exposes those souls to a Soul Pipe, feeding your Soul Surge network. The tooltip on all three items reads `*Can be used to request Souls via an AE2 Interface*` (**My inference** on the GUI steps from the AE2 code; not tested in game).
- **No AE2 export bus for souls:** `SoulExportStrategy` exists in the jar but returns 0 and is **not registered** — AE2 cannot push souls into a block via an export bus; use a Soul Pipe from an AE2 Interface's internal inventory instead.

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `SoulpliedEnergistics.attachCapabilities` (for any block entity whose class name starts with `appeng.`, attaches `SoulpliedEnergistics$1` under `industrialforegoingsouls:ae2_soul`); `SoulpliedEnergistics$1.getCapability` (for `SoulCapabilities.BLOCK`, reads `appeng.capabilities.Capabilities.GENERIC_INTERNAL_INV` and returns `InterfaceSoulCap`); `InterfaceSoulCap` (`getSoulTanks` = generic inventory size; `getSoulInTank` = amount when the key is a `SoulKey`; `drain` = `extract(i, SoulKey, maxDrain, …)`); `SoulContainerStrategy` (`getContainedStack` returns `GenericStack(SoulKey.INSTANCE, 5)` for registry namespace `industrialforegoingsouls`; `extract`/`insert` return 0); `SoulExportStrategy` (not referenced by `AppliedHelper` or `SoulpliedEnergistics`); `assets/industrialforegoingsouls/lang/en_us.json` (`industrialforegoingsouls.can_be_used_filter` = "*Can be used to request Souls via an AE2 Interface*"). `appliedenergistics2-forge-15.4.12.jar` → `ContainerItemStrategies.getEmptyingAction` (wraps `getContainedStack` into an `EmptyingAction`), `AEBaseMenu.handleFakeSlotAction` (fake/config slots set from `EmptyingAction` → `GenericStack.wrapInItemStack`), `InterfaceLogic.getCapability` (exposes `GENERIC_INTERNAL_INV`), `PatternProviderReturnInventory`.

### What the pack uses souls for: Matter Fabrication

The pack's soul-consuming "crafting" is in **OmniSequence: Transfinite**'s **Matter Fabrication Well** (`molecularmanipulator:matter_fabrication` recipes). Those recipes have an `ae_inputs` list that the machine withdraws from its connected **ME network** as AE keys (items, fluids and souls):

| Recipe | Souls per craft | Source |
|---|---|---|
| Every Infinity Cell recipe (`kubejs:infinity_cell/*`, 15 recipes: Cobblestone, Water, Water Token, Lava, Lava Token, Gravel, Sand, Dust, Dirt, Prosperity Shard, Netherrack, Soul Sand, Blackstone, End Stone, Matter Ball) | **12,800** `industrialforegoingsouls:soul` | `well_research.js` `SOUL_AMOUNT = 12800` added to every recipe's `ae_inputs` |
| `kubejs:singularity` | **6,400** `industrialforegoingsouls:soul` | `well_research.js` `ae_inputs: [soul(6400)]` |

So to use souls for crafting: get them into your **ME network** (Storage Bus on top of the Soul Laser Base + ME Souls Storage Cells), then let the Matter Fabrication Well pull them as an AE input when you run those recipes. The soul cell housing is also an ingredient in two endgame Extended Crafting cells (`long_tier_creative_storage_cell.js`, `universal_bulk_storage_cell.js`), but those recipes use the **housing item**, not souls.

> [!info] Sourced
> Pack `kubejs/server_scripts/mods_recipes/omnisequence/well_research.js`: `const SOUL_AMOUNT = 12800`; `const soul = (amount) => ({ '#t': 'industrialforegoingsouls:soul', '#': amount })`; Infinity Cell loop builds `aeInputs = [EXTRA_FLUID, soul(SOUL_AMOUNT)].concat(cell.aeItems || [])` and pushes it into `ae_inputs`; the `kubejs:singularity` recipe has `ae_inputs: [soul(6400)]`. `omnisequence-transfinite-2.1.2-forge.jar` → `com/atir/molecularmanipulator/blockentity/MatterFabricationBlockEntity.class` and `MatterFabricationBatch.class` use `MEStorage`/`IStorageService`/`AEKey`; `crafting/ForgeRecipeCodecs.class` contains the `ae_inputs` codec; `assets/molecularmanipulator/lang/en_us.json` `guide.molecularmanipulator.fabrication.ae_input` = "AE input: %s × %s". Pack `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/long_tier_creative_storage_cell.js` line 108 and `universal_bulk_storage_cell.js` line 20 use `ifsoulsdisks:souls_cell_housing`. See [[Matter Fabrication Well]] and [[Applied Energistics]].

## Addons the Soul Laser Base accepts

The base extends Industrial Foregoing's `IndustrialMachineTile` (Titanium `MachineTile`), so it has the standard **4 augment slots** (`augments`, 4 slots, slot limit 1, input filter `isAugment(stack) && canAcceptAugment(stack)`), and `IndustrialMachineTile.canAcceptAugment` allows **one addon of each augment type**.

`SoulLaserBaseBlockEntity.canAcceptAugment` first returns **false for any SPEED item**, then defers to `IndustrialMachineTile.canAcceptAugment` (which accepts **SPEED**, **EFFICIENCY**, **PROCESSING** and **RANGE** if that type is not already installed, and rejects everything else). Result for this machine:

| Addon | Items in this pack | Can it go in? | Effect on the Soul Laser Base |
|---|---|---|---|
| **Speed** | `industrialforegoing:speed_addon_1/2` (Speed 2.0 / 3.0); `ifeu:speed_addon_3..6` (Speed 4.0–7.0); `kubejs:speed_addon_*` convert/rename to these | **No — rejected** | `canAcceptAugment` returns false for any SPEED item. The base's speed comes from the Laser Drill(s) feeding it, not from a Speed addon |
| **Efficiency** | `industrialforegoing:efficiency_addon_1/2` (Efficiency 0.9 / 0.8); `ifeu:efficiency_addon_3..6` (0.7 / 0.6 / 0.5 / 0.39999998); `kubejs:efficiency_addon_*` convert/rename to these | **Yes** (one) | `updateMaxProgress()` sets the bar's max to `floor(20 × value)`: **18 / 16 / 14 / 12 / 10 / 7** progress for tiers 1–6. It runs at the end of `onWork()`, so a newly inserted addon takes effect from the next completed batch |
| **Processing** | `industrialforegoing:processing_addon_1/2` (Processing 2.0 / 3.0); `ifeu:processing_addon_3..6` | Yes (one) | **No effect** — `SoulLaserBaseBlockEntity` never references PROCESSING; `onWork()` always adds **one** batch of 2 souls |
| **Range** | `industrialforegoing:range_addon0`–`range_addon11` | Yes (one) | **No effect** — the scan box is hard-coded 3×3×3 around the base and the class never reads RANGE |
| ifeu custom addons | `thread_addon_*`, `apple_addon_*`, `heal_addon_*`, `chance_addon_*`, `silk_addon_*` | **No** | They use `IFEUAugmentTypes`, not the standard SPEED / EFFICIENCY / PROCESSING / RANGE types `IndustrialMachineTile.canAcceptAugment` checks |

**Practical answer:** the only addon that changes anything in the Soul Laser Base is **Efficiency** — and the only sensible one to fit is the highest efficiency tier you have (**`ifeu:efficiency_addon_6`** in this pack → 7 progress instead of 20). Do **not** try Speed (it cannot be inserted); Processing and Range can be inserted but are wasted slots in this machine.

> [!info] Sourced
> `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `SoulLaserBaseBlockEntity.canAcceptAugment` (returns false when `AugmentWrapper.hasType(stack, AugmentTypes.SPEED)`, else `super.canAcceptAugment`); `updateMaxProgress` (the only augment read is EFFICIENCY via `AugmentWrapper.getType(...)`; `Math.floor(MAX_PROGRESS × value)`; no PROCESSING or RANGE references in the class). `industrial-foregoing-1.20.1-3.5.28.jar` → `IndustrialMachineTile.canAcceptAugment` (one each of SPEED, EFFICIENCY, `ProcessingAddonItem.PROCESSING`, `RangeAddonItem.RANGE`; `false` otherwise); `EfficiencyAddonItem` (`setType(EFFICIENCY, 1 − 0.1 × tier)`), `SpeedAddonItem` (`1 + tier`), `ProcessingAddonItem` (`1 + tier`), `RangeAddonItem`; `data/industrialforegoing/recipes/dissolution_chamber/*_addon_{1,2}.json`. `titanium-1.20.1-3.8.37.jar` → `MachineTile` constructor (`SidedInventoryComponent("augments", 180, 11, 4, 0)`, `setSlotLimit(1)`, input filter `AugmentWrapper.isAugment(stack) && canAcceptAugment(stack)`), `AugmentWrapper`, `AugmentTypes`. `ifeu-1.20.1-2.5.000.jar` → `ModEfficiencyAddonItem` (extends `EfficiencyAddonItem`), `ModSpeedAddonItem`, `ModProcessingAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `MixinAugmentWrapper.isAugment` (returns true for `IFEUAddonItem`). Pack `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js` (tier 6 outputs `ifeu:efficiency_addon_6` with `{TitaniumAugment:{Efficiency:0.39999998f}}`; `ifeu:processing_addon_6` `7.0f`; `ifeu:speed_addon_6` `7.0f`), `add_kubejs.js` (tiers 1–5 NBT conversions), `startup_scripts/kubejs/add_items.js` (`createAddon`), `kubejs/server_scripts/recipe_change/remove_recipes.js`.

## Speeding up soul production

The **Laser Drill** is where Speed, Efficiency and Processing addons go (a Speed addon cannot go in the base); a Laser Drill extends `IndustrialAreaWorkingTile` with `acceptsRangeUpgrades = false`, so it accepts **Speed**, **Efficiency** and **Processing** — one each — and rejects Range:

| Drill addon | Effect on the Laser Drill |
|---|---|
| **Speed** | working-bar `progressIncrease` becomes `(int) Speed value` per tick (tier 6: 7 per tick) |
| **Efficiency** | working-bar max becomes `floor(LaserDrillConfig.maxProgress × Efficiency value)` (tier 6: `floor(50 × 0.39999998f) = 19`, from 50) |
| **Processing** | `work()` runs `1 + (int)(Processing value − 1)` times at the end of each cycle; tier 6 calls it **7** times, each call adding +1 base progress and costing 1,000 FE |

- **Default rate (no addons):** drill bar 50 ticks → one `work()` per **50 ticks (2.5 s)**, 1,000 FE per call; base bar 20 → **50 s per 2-soul batch** (25 s/soul). With base Efficiency 6 (bar 7) → **17.5 s per 2-soul batch** (8.75 s/soul). (**My inference** from the config and bar code.)
- **Tier-6 drill:** max 19, Speed 7/tick → the countdown 19 → 12 → 5 → below 0 finishes on the **3rd tick**; Processing 7 calls `work()` 7 times → **7 base progress and 7,000 FE per 3-tick cycle** (**My inference**, same arithmetic as [[Fluid Laser Base]]).
- **Pairing:** base **Efficiency 6** needs **7** progress and one tier-6 drill gives **7** per cycle → one batch per 3-tick cycle (about **13.3 souls/s** while the drill is powered: 2 souls ÷ 3 ticks = 0.667 souls/tick — **My inference**). With base bar 20, 3 drill cycles (9 ticks) are needed per batch and the extra 1 progress is discarded when the bar resets (**My inference**).
- **More drills:** each Laser Drill that finds the base as its target adds its own +1 progress per `work()` call; several drills around/above the base can each feed it, but bursts that push progress past the max on a firing tick waste the excess (the bar resets to 0 — **My inference**).
- **Soul Surge the drills:** a Soul Surge aimed at a Laser Drill runs the drill's ticker 4 extra times per game tick, so 1 soul buys 300 ticks × 4 extra ticks of drill time (**My inference**). Do not expect a Surge on the Soul Laser Base itself to help — its own bar does not tick upward; only drill `work()` calls move it.
- **Keep the Warden alive:** see [[#The Warden stops at 4 HP]].

> [!info] Sourced
> `industrial-foregoing-1.20.1-3.5.28.jar` → `LaserDrillTile` constructor (`IndustrialAreaWorkingTile(..., RangeType.BEHIND, false, LaserDrillConfig.powerPerOperation, ...)`), `getMaxProgress()` (`LaserDrillConfig.maxProgress`), `work()`; `IndustrialAreaWorkingTile.canAcceptAugment` (Range only if `acceptsRangeUpgrades`); `IndustrialWorkingTile` constructor (`ProgressBarComponent(30, 20, getMaxProgress(), getMaxProgress())`, `setIncreaseType(false)`, `setOnFinishWork`, `setOnTickWork`), `lambda$new$0` (calls `work()`, then `(int)(Processing value − 1)` more times, extracting `WorkAction.getEnergyConsumed()` after each; then sets bar max from Efficiency and resets progress to `floor(maxProgress × workAmount)`), `lambda$new$1` (Speed → `progressIncrease`). Pack `config/industrialforegoing/machine-resource-production.toml` (`LaserDrillConfig.maxProgress = 50`, `powerPerOperation = 1000`, `maxStoredPower = 10000`); `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml` (`SOUL_TIME = 300`, `ACCELERATION_TICK = 4`, `MAX_PROGRESS = 20`, `DAMAGE_PER_OPERATION = 4`, `SOULS_PER_OPERATION = 2`). `titanium-1.20.1-3.8.37.jar` → `ProgressBarComponent.tickBar` (countdown branch subtracts `progressIncrease`). Arithmetic is **My inference**.

## Project Infinity notes

- **Pack config values** (`config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`):
  - `[IFSoulsMachines] SOUL_AMOUNT_PER_PIPE = 4`
  - `ConfigSoulSurge`: `SOUL_TIME = 300`, `ACCELERATION_TICK = 4`, `ENTITIES_ACCELERATION_TICK = 4`, `BLOCK_ACCELERATION_TICK = 4`, `RANDOM_TICK_ACCELERATION_CHANCE = 0.03`, `SOUL_SURGE_IGNORE_BLOCKS` = `projectexpansion:*_power_flower` (all 16), `solarflux:sp_1..8` and `sp_de.*` / `sp_avaritia.*`, `avaritia:neutron_collector`, `mysticalagriculture:ultimate_infinity_crop`, `ultimate_infinity_seeds`, `ultimate_crop`, `ultimate_seeds`, `industrialforegoingsouls:soul_network_pipe`, `industrialforegoingsouls:soul_surge`
  - `ConfigSoulLaserBase`: `SOUL_STORAGE_AMOUNT = 1350`, `MAX_PROGRESS = 20`, `KILL_WARDEN = false`, `DAMAGE_PER_OPERATION = 4`, `SOULS_PER_OPERATION = 2` (the mod's README default is 3; the pack sets 2)
- **Jar and version:** the pack ships `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` — CurseForge project **1352883** (`SoulpliedEnergistics-backport`), mod id `industrialforegoingsouls` 1.0.4, a Forge 1.20.1 backport of Industrial Foregoing: Souls + Soulplied Energistics; plus `ifsoulsdisks-1.0-SNAPSHOT.jar` (mod id `ifsoulsdisks`) for the ME Souls Storage Cells.
- **Quests:** `industrial_foregoing` chapter, quest 25 (task `industrialforegoingsouls:soul_laser_base`): *"With the Soul Laser Base you can drain a Warden for souls which are used to accelarate Machines"*; quest 29 depends on it and asks for `industrialforegoingsouls:soul_surge` + `industrialforegoingsouls:soul_network_pipe`: *"The Soul Surge is used to accelarate the machines put it on a side of a machine (you can put multiple on one machine)"* and *"Soul Pipes are used to transport the Souls"*. The preceding quest (24) asks for the Laser Drill, Fluid Laser Base and Ore Laser Base.
- **Pack recipe changes:** the soul surge recipe's piston is replaced with `allthemodium:unobtainium_gear` (`kubejs/server_scripts/recipe_change/replace_items.js` lines 516–520); the soul laser base recipe is unchanged. Soul Pipe recipe gives 8 from 6 `forge:stone` + 2 `forge:plastic` + 1 `minecraft:echo_shard`; soul surge recipe is `ABA / CBC / CPC` (A `forge:stone`, B `forge:plastic`, C `minecraft:echo_shard`, P the replaced piston).
- **AE2 + crafting:** the pack's only soul-consuming recipes are the OmniSequence `matter_fabrication` recipes in `well_research.js` (12,800 souls per Infinity Cell; 6,400 for `kubejs:singularity`) — see [[#Souls in AE2 and crafting uses]].
- **Addon items in the pack:** `kubejs:efficiency_addon_1..5`, `kubejs:speed_addon_1..5`, `kubejs:processing_addon_1..5` are custom placeholders (`startup_scripts/kubejs/add_items.js`, tag `industrialforegoing:addon`) that shapeless-convert to the corresponding `industrialforegoing` / `ifeu` addon with `TitaniumAugment` NBT (`add_kubejs.js`): Efficiency 0.9 / 0.8 / 0.7 / 0.6 / 0.5; tier 6 is `ifeu:efficiency_addon_6` with 0.39999998 (`add_dissolution_chamber.js`). The pack removes the mods' own high-tier addon recipes in `remove_recipes.js`.

> [!info] Sourced
> Pack files: `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`; `kubejs/server_scripts/recipe_change/replace_items.js` lines 516–520; `data/industrialforegoingsouls/recipes/{soul_laser_base,soul_network_pipe,soul_surge}.json`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt` (quest ids `4A9E8F1171C60460` and `6DCC301C875E60AE`); `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.industrial_foregoing.quest24.description2`, `quest25.description1`, `quest29.description1`, `quest29.description2`); `kubejs/server_scripts/mods_recipes/omnisequence/well_research.js`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/startup_scripts/kubejs/add_items.js`; `mods/.index/soulpliedenergistics-1-20-1-backport.pw.toml` (CurseForge project 1352883). `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` → `META-INF/mods.toml`; `ifsoulsdisks-1.0-SNAPSHOT.jar` → `META-INF/mods.toml`, recipes.

> [!warning] Not observed in a running world
> Everything above was read from the installed jars (bytecode via `javap -p -c` and JSON assets) and the pack's config/scripts on 25 Dec 2026; no Soul Laser Base, Laser Drill, Soul Surge or AE2 soul storage setup was placed or measured in a running world. Tick counts, soul rates and the "about 3 ticks per batch" figures are arithmetic (**My inference**) from the code and config.

## Sources

| Source | Supports |
|---|---|
| `soulplied_energistics_backport_forge_1.20.1-1.20.1-1.0.4.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml` (mod id `industrialforegoingsouls` 1.0.4, backporter Rerurate_514); `IndustrialForegoingSouls`; `SoulLaserBaseBlock`, `SoulLaserBaseBlockEntity` + `$1` + `$1$1`; `SoulPipeBlock`, `SoulPipeBlockEntity`; `SoulSurgeBlock`, `SoulSurgeBlockEntity`; `SoulNetwork`, `DefaultSoulNetworkElement`; `SoulCapabilities`, `ISoulHandler`, `SLBSoulCap`, `SoulCapabilityProvider`; `ConfigSoulLaserBase`, `ConfigSoulSurge`, `IFSoulsMachines`; `JEIPlugin`, `SoulLaserRecipe`, `SoulLaserCategory`; `SoulpliedEnergistics` + `$1`, `AppliedHelper`, `SoulAEKeyType`, `SoulKey`, `SoulContainerStrategy`, `SoulExternalStorageStrategy` + `$SoulLaserDrillMEStorage`, `SoulExportStrategy`, `InterfaceSoulCap`; recipes `soul_laser_base`, `soul_surge`, `soul_network_pipe`; tags; lang |
| `ifsoulsdisks-1.0-SNAPSHOT.jar` (local instance) | `META-INF/mods.toml` (mod id `ifsoulsdisks` 1.0-SNAPSHOT); `IFSoulsDisksItems`, `SoulsStorageCell`; recipes `souls_cell_housing` and `souls_storage_cell_{1k,4k,16k,64k,256k}`; lang |
| `appliedenergistics2-forge-15.4.12.jar` (local instance) | `BasicStorageCell`, `StorageTier`, `BasicCellInventory`, `ContainerItemStrategies` (`getEmptyingAction`), `AEBaseMenu.handleFakeSlotAction`, `InterfaceLogic` (`GENERIC_INTERNAL_INV`), `PatternProviderReturnInventory`, `WrappedGenericStack` |
| `industrial-foregoing-1.20.1-3.5.28.jar` (local instance) | `LaserDrillTile` (`work()`, `getWorkingArea()`, `findTarget()`, `getMaxProgress()`), `LaserDrillBlock`, `IndustrialMachineTile`, `IndustrialWorkingTile` + `$1`, `IndustrialAreaWorkingTile`, `LaserDrillConfig`, `ModuleCore.LASER_LENS`, `LaserLensItem`, addons `AddonItem`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem`, `data/industrialforegoing/recipes/dissolution_chamber/laser_lens11.json`, patchouli `basics/addons.json` |
| `titanium-1.20.1-3.8.37.jar` (local instance) | `ProgressBarComponent` (`tickBar`, `getProgressIncrease`, `setMaxProgress`), `MultiProgressBarHandler.update`, `MachineTile` (4-slot augment inventory), `AugmentWrapper`, `AugmentTypes`, `RotatableBlock` |
| `ifeu-1.20.1-2.5.000.jar` (local instance) | `ModEfficiencyAddonItem`, `ModSpeedAddonItem`, `ModProcessingAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `MixinAugmentWrapper` |
| `omnisequence-transfinite-2.1.2-forge.jar` (local instance) | `MatterFabricationBlockEntity`, `MatterFabricationBatch`, `MatterFabricationRecipe`, `ForgeRecipeCodecs` (`ae_inputs`), lang `guide.molecularmanipulator.fabrication.ae_input` |
| Pack 0.0.53.3 files (local Prism instance) | `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`; `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/omnisequence/well_research.js`; `kubejs/server_scripts/recipe_change/replace_items.js`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/startup_scripts/kubejs/add_items.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/{long_tier_creative_storage_cell,universal_bulk_storage_cell}.js`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json` |
| Upstream mod source (comparison only) | [Industrial-Foregoing-Souls `1.20` branch](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing-Souls/tree/1.20) `SoulLaserBaseBlockEntity.java` (1.0.9), README; [Soulplied-Energistics `master`](https://github.com/InnovativeOnlineIndustries/Soulplied-Energistics) source. The pack ships the 1.0.4 backport, so upstream is comparison only |

Specific files and classes read for **[[Soul Laser Base]]**:

- Souls backport jar: `IndustrialForegoingSouls`, `SoulLaserBaseBlock`, `SoulLaserBaseBlockEntity`, `SoulLaserBaseBlockEntity$1`, `SoulLaserBaseBlockEntity$1$1`, `SoulPipeBlock`, `SoulPipeBlockEntity`, `SoulSurgeBlock`, `SoulSurgeBlockEntity`, `SoulNetwork`, `DefaultSoulNetworkElement`, `SoulCapabilities`, `ISoulHandler`, `SLBSoulCap`, `SoulCapabilityProvider`, `ConfigSoulLaserBase`, `ConfigSoulSurge`, `IFSoulsMachines`, `JEIPlugin`, `SoulLaserRecipe`, `SoulLaserCategory`, `SoulpliedEnergistics`, `SoulpliedEnergistics$1`, `AppliedHelper`, `SoulAEKeyType`, `SoulKey`, `SoulContainerStrategy`, `SoulExternalStorageStrategy`, `SoulExternalStorageStrategy$SoulLaserDrillMEStorage`, `SoulExportStrategy`, `InterfaceSoulCap`, `SoulTags`, `SoulTags$Blocks`, `SoulTags$Entities`, `SoulTags` data; `data/industrialforegoingsouls/recipes/{soul_laser_base,soul_network_pipe,soul_surge}.json`, `data/industrialforegoingsouls/tags/blocks/cant_accelerate.json`, `assets/industrialforegoingsouls/lang/en_us.json`.
- `ifsoulsdisks` jar: `IFSoulsDisksItems`, `SoulsStorageCell`, `data/ifsoulsdisks/recipes/souls_cell_housing.json`, `.../souls_storage_cell_{1k,4k,16k,64k,256k}.json`, `assets/ifsoulsdisks/lang/en_us.json`.
- AE2 jar: `appeng/items/storage/BasicStorageCell`, `StorageTier`, `appeng/me/cells/BasicCellInventory`, `appeng/api/behaviors/ContainerItemStrategies`, `appeng/menu/AEBaseMenu`, `appeng/helpers/InterfaceLogic`, `appeng/helpers/patternprovider/PatternProviderReturnInventory`, `appeng/items/misc/WrappedGenericStack`.
- Industrial Foregoing jar: `LaserDrillTile`, `LaserDrillBlock`, `IndustrialMachineTile`, `IndustrialWorkingTile`, `IndustrialWorkingTile$1`, `IndustrialAreaWorkingTile`, `LaserDrillConfig`, `ModuleCore`, `LaserLensItem`, `AddonItem`, `SpeedAddonItem`, `EfficiencyAddonItem`, `ProcessingAddonItem`, `RangeAddonItem`, `data/industrialforegoing/recipes/dissolution_chamber/laser_lens11.json`, `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/basics/addons.json`.
- Titanium jar: `ProgressBarComponent`, `MultiProgressBarHandler`, `MachineTile`, `AugmentWrapper`, `AugmentTypes`, `RotatableBlock`.
- IFEU jar: `ModEfficiencyAddonItem`, `ModSpeedAddonItem`, `ModProcessingAddonItem`, `IFEUAddonItem`, `IFEUAugmentTypes`, `MixinAugmentWrapper`.
- OmniSequence jar: `MatterFabricationBlockEntity`, `MatterFabricationBatch`, `ForgeRecipeCodecs`, `MatterFabricationRecipe`, `assets/molecularmanipulator/lang/en_us.json`.
- Pack: `config/industrialforegoingsouls/industrialforegoing-souls-machines.toml`; `config/industrialforegoing/machine-resource-production.toml`; `kubejs/server_scripts/mods_recipes/omnisequence/well_research.js`; `kubejs/server_scripts/recipe_change/replace_items.js`; `kubejs/server_scripts/mods_recipes/industrialforegoing/add_dissolution_chamber.js`; `add_kubejs.js`; `kubejs/startup_scripts/kubejs/add_items.js`; `kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/long_tier_creative_storage_cell.js`; `universal_bulk_storage_cell.js`; `config/ftbquests/quests/chapters/industrial_foregoing.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.

## Related

- [[Fluid Laser Base]] — the same Laser Drill → laser base progress mechanic, the drill addon/tier-6 arithmetic, and the ore/fluid bases
- [[Stasis Chamber]] — freezes the Warden and can heal it while the base drains it
- [[Matter Fabrication Well]] — the multiblock whose matter fabrication recipes consume souls from the ME network
- [[Applied Energistics]] — AE2 hub: storage buses, cells and channels
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
