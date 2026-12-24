---
type: reference
title: Tools and Gear
summary: "Drills and augments, AIOTs, batteries, rings, Teleport Staff, Leaf Blowers, sacks, goggles and the Water Bowl."
keywords:
  - drill
  - aiot
  - battery
  - ring
  - teleport staff
  - leaf blower
  - sack
  - goggles
mod: Actually Subtractions (Actually Additions backport)
mod_version: 1.2.14.20+mc1.20.1
mod_id: actuallyadditions
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-21
tags:
  - mod/actuallyadditions
  - tools
  - gear
---

# Tools and Gear

> [!abstract] In one line
> Drills and augments, AIOTs, batteries, rings, Teleport Staff, Leaf Blowers, sacks, goggles and the Water Bowl.

Handheld items, armour-adjacent gadgets, rings, sacks and utility items from Actually Additions. Battery capacities live on [[Power Generation and Oil]] because they are part of the energy system; the Atomic Reconstructor's lenses are on [[Crystals and Lenses]].

## On this page

- [[#Drills]]
- [[#AIOTs (All-In-One Tools)]]
- [[#Batteries (item summary)]]
- [[#Rings]]
- [[#Teleport Staff]]
- [[#Leaf Blowers]]
- [[#Sacks]]
- [[#Goggles, Water Bowl and Worms]]
- [[#Other handheld items]]
- [[#Sources]]
- [[#Related]]

## Drills

| Fact | Value |
|---|---|
| Item | `actuallyadditions:drill_light_blue` is the base item; all 16 colour variants are the same `DrillItem` class (`drill_<colour>`) |
| Crafting | Base drill: shaped `D D D / C R C / I I I` — 3 diamond (D), 2 Advanced Coil (C), 1 Drill Core (R), 3 Enori Crystal (I). **Drill Core:** shaped `I C I / C R C / I C I` — 4 Enori Crystal, 4 Basic Coil, 1 Restonia Crystal. Other colours: shapeless any drill + any dye (`copy_nbt_shapeless`, so charge, upgrades and NBT survive). |
| Energy | **250,000 FE** buffer, 1,000 FE/t charge/discharge |
| Tool tier | Netherite-equivalent harvest (`HARVEST_LEVEL = 4`, `Tiers.NETHERITE`); mines blocks in `#actuallyadditions:mineable/drill` plus the config whitelist |
| Base mining speed | 8.0 (+8 for Speed I, +16 total for Speed II, +25 total for Speed III; see upgrades) |
| Base energy | **100 FE per block** |
| Attack | +8 attack damage while charged (otherwise +0.1); +1.5 attack speed |
| Upgrade slots | **5**; sneak-right-click opens the upgrade GUI |

**Drill upgrades** (each takes one of the 5 slots; all effects stack, costs add):

| Upgrade | Energy per block | Mining speed effect | Other effect |
|---|---:|---|---|
| **Speed Augment** | +50 | +8 (8 → 16) | Requires Speed as base for II/III |
| **Speed Augment II** | +75 | +16 total (8 → 24) | Also needs Speed installed |
| **Speed Augment III** | +175 | +25 total (8 → 33) | Also needs Speed + Speed II installed |
| **Silk Touch Augment** | +100 | — | Adds Silk Touch while breaking |
| **Fortune Augment I** | +40 | — | Adds Fortune I |
| **Fortune Augment II** | +80 (with Fortune I) | — | Adds Fortune III; also needs Fortune I installed |
| **Area Augment I (3×3)** | +10 | ×0.5 efficiency | Breaks a 3×3 plane around the mined block unless sneaking |
| **Area Augment II (5×5)** | +30 | ×0.35 efficiency | Needs Area I installed; breaks 5×5 plane; also breaks one extra block above on side faces |
| **Block Placing Augment** | — | — | Right-click a hotbar slot while holding the augment to store it; then right-click with the drill to place from that hotbar slot without switching |

- Area breaking: centred on the block you hit, plane perpendicular to that face; each broken block costs the per-block energy; only blocks with destroy speed ≤ the centre block's hardness + 5 are broken. Sneak disables the area break (single block).
- The Fortune/Silk Touch enchantment is added temporarily in `onBlockStartBreak` and removed afterwards; they are not permanent item enchantments. Silk Touch takes priority over Fortune if both are installed.
- Drills have `defaultDurability(0)` — they do not wear out; they run on FE.
- `itemsSettings."Drill Extra Whitelist"` in the pack is `[""]`, so only the tag's blocks are mineable beyond what the tier allows.

> [!info] Sourced
> [`DrillItem.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/DrillItem.java) (`ENERGY_USE = 100`, `ItemEnergy(..., 250000, 1000)`, `getEnergyUsePerBlock`, `getEfficiencyFromUpgrade`, `breakBlocks`, `ContainerDrill.SLOT_AMOUNT = 5`), [`ItemDrillUpgrade.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemDrillUpgrade.java), `ContainerDrill.java`, `ActuallyItems.java` registrations; recipes `drill_core.json`, `drill_light_blue.json`, `drill_coloring/*.json`, `drill_upgrade_*.json`; pack `Drill Extra Whitelist = [""]`.

## AIOTs (All-In-One Tools)

The **All-In-One Tool** combines an axe, pickaxe, sword, shovel and hoe of one material into one item.

- **Crafting:** shapeless the five matching tools (wooden, stone, iron, golden, diamond or netherite) → the AIOT of that tier.
- **Durability:** `tier.getUses() × 4` — **My inference** from vanilla tier values: Wood 236, Stone 524, Iron 1,000, Gold 128, Diamond 6,244, Netherite 8,124.
- **Actions:** axe dig/strip, hoe dig/till, pickaxe dig, shovel dig/flatten; it can accept sword-compatible enchantments at an enchanting table.
- **Use:** right-click behaves as an iron axe first, then an iron hoe; **sneak + right-click** behaves as an iron shovel (per the `useOn` code). Attack attributes: 4.0 damage, −2.0 speed from the `DiggerItem` constructor.
- AIOTs are in `#forge:mineable/paxel`? No — the pack's `tags.js` adds `compressium:dirt_1`…`dirt_9` to `actuallyadditions:mineable/aio`, so the AIOT can mine the Compressium dirt blocks in this pack. `fix_mining_common_ore_library.js` also lists stone/iron/diamond/netherite AIOTs in its paxel-tier table.

> [!info] Sourced
> [`AllInOneTool.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/AllInOneTool.java) (`tier.getUses() * 4`, `ACTIONS`, `useOn`, `canApplyAtEnchantingTable`), `ActuallyItems.java` AIOT registrations; recipes `wooden_aiot.json` … `netherite_aiot.json`; pack `tags.js` (`actuallyadditions:mineable/aio` compressium dirt 1–9) and `fix_mining_common_ore_library.js`. Vanilla tier-use figures are the standard 1.20.1 values; the ×4 is from the class.

## Batteries (item summary)

Full mechanics and recipes are on [[Power Generation and Oil]]. At a glance:

| Battery | Capacity | Transfer | Upgrade |
|---|---:|---:|---|
| Single Battery | 200,000 FE | 1,000 FE/t | Basic |
| Double Battery | 350,000 FE | 5,000 FE/t | from Single, keeps charge |
| Triple Battery | 600,000 FE | 10,000 FE/t | from Double, keeps charge |
| Quadruple Battery | 1,000,000 FE | 30,000 FE/t | from Triple, keeps charge |
| Quintuple Battery | 2,000,000 FE | 100,000 FE/t | from Quadruple, keeps charge |

All five are `ItemEnergy` items with a 1,000–100,000 FE/t charge/discharge rate; sneak-right-click toggles discharge mode. In discharge mode a battery in the player's inventory charges other FE items; in a Battery Box it pushes to other boxes' batteries.

> [!info] Sourced
> `ActuallyItems.java` lines 146–150; `ItemBattery.java`; `ItemEnergy.java`; recipes `single_battery.json`, `double_battery.json`, `triple_battery.json`, `quadruple_battery.json`, `quintuple_battery.json`.

## Rings

| Ring | Crafting | Energy | Effect |
|---|---|---:|---|
| **Ring of Magnetizing** (`ring_of_magnetizing`) | Shaped `R I B / I O I / B I R` — 2 Restonia Crystal (R), 4 Enori Crystal (I), 2 lapis lazuli (B), 1 Ring (O) | 200,000 FE, 1,000 FE/t | Pulls **item entities within 5 blocks** toward the holder while in the inventory and not sneaking. Costs **50 FE × stack count** per item pulled. Doesn't pull items tagged `PreventRemoteMovement`; does nothing while sneaking or in creative/spectator. **Sneak-right-click** toggles Discharge/active mode. |
| **Ring of Growth** (`ring_of_growth`) | Shaped `S I S / I O I / S I S` — 4 any seed (S), 4 Empowered Enori Crystal (I), 1 Ring (O) | 1,000,000 FE, 2,000 FE/t | Must be **held in the main hand** and the holder must not be sneaking. Every 30 ticks it scans the **7×7×7** cube around the player for `BonemealableBlock`/`IPlantable` (not GrassBlock), then applies up to **45** random ticks to random entries, spending **300 FE** per attempt (even if the block doesn't grow). Bone-meal-style growth without bone meal. |

Both need a **Ring** base: shaped `I G I / G D G / I G I` — 4 iron ingot (I), 4 gold ingot (G), 1 glowstone dust (D).

> [!info] Sourced
> [`ItemMagnetRing.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemMagnetRing.java) (`ItemEnergy(200000, 1000)`, range 5, `energyForItem = 50 * count`, `isShiftKeyDown` guard, `use` toggles on sneak), [`ItemGrowthRing.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemGrowthRing.java) (`ItemEnergy(1000000, 2000)`, `getMainHandItem() == stack`, `gameTime % 30`, range 3 around the player, 45 attempts, `energyUse = 300`); recipes `ring_of_magnetizing.json`, `ring_of_growth.json`, `ring.json`.

## Teleport Staff

- **Energy:** 250,000 FE, 1,000 FE/t.
- Raycasts up to **100 blocks** in the player's view; the target is the block position at the hit (or the endpoint on a miss). Cost is **200 + 200 × √(Manhattan distance to the target)** FE, rounded down to int; player cooldown **50 ticks**; plays the enderman teleport sound. Creative mode skips the cost/cooldown check after the affordability check.
- Crafting: shaped `_ F E / _ S _ / S B _` — 1 Empowered Diamatine Crystal (F), 1 Ender Pearl (E), 2 Ender Casing (S), 1 Single Battery (B).

> [!info] Sourced
> [`ItemTeleportStaff.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemTeleportStaff.java) (`ItemEnergy(250000, 1000)`, `player.pick(100, ...)`, `baseUse = 200`, `use = baseUse + (int)(baseUse * sqrt(distManhattan))`, `addCooldown(..., 50)`); recipe `teleport_staff.json`.

## Leaf Blowers

| Blower | Crafting | Area | Interval | What it breaks |
|---|---|---|---:|---|
| **Leaf Blower** (`leaf_blower`) | Shaped `_ F / I P / I C` — 1 flint (F), 2 Enori Crystal (I), 1 piston (P), 1 Advanced Coil (C) | 11×11×**3** around the player (range ±5 horizontal, ±1 vertical) | Every 3 ticks while use is held | `BushBlock` and `IForgeShearable` **except leaves** (`LeavesBlock` skipped) |
| **Advanced Leaf Blower** (`advanced_leaf_blower`) | Shaped `_ F / D P / D C` — 1 flint, 2 Diamatine Crystal (D), 1 piston, 1 Advanced Coil | 11×11×**11** around the player (range ±5 all axes) | Every tick while use is held | `BushBlock` and `IForgeShearable`, **including leaves** |

- Each update shuffles the candidate list and breaks **one** block with drops (`destroyBlock(pos, true)` + sets air). While using it the player holds the item like a bow; no energy is consumed from the player's inventory.
- Both implement `IDisplayStandItem` with a cost of **60 FE/t** when used from a Display Stand (it blows leaves around the stand).
- Crafting the pattern: `_ F` / `I P` / `I C` means the top row has empty-left/flint-right; the other rows as written.

> [!info] Sourced
> [`ItemLeafBlower.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemLeafBlower.java) (`rangeSides = 5`, `rangeUp = 1`/advanced `5`, `time % 3 == 0` unless advanced, `block instanceof BushBlock || block instanceof IForgeShearable`, `!(block instanceof LeavesBlock)` unless advanced, `world.destroyBlock(pos, true)`, `getUsePerTick` returns 60); recipes `leaf_blower.json`, `advanced_leaf_blower.json`.

## Sacks

| Sack | Crafting | Storage | Notes |
|---|---|---|---|
| **Traveler's Sack** (`travelers_sack`) | Shaped `S L S / S C S / L V L` — 4 string (S), 3 leather (L), 1 chest (C), 1 Void Crystal Block (V) | **28 slots** + 4-slot filter | Right-click opens its 28-slot storage; a **4-slot filter** controls what may be inserted; has an auto-insert toggle. Contents are stored in world data under the sack item's UUID, not on the item; right-clicking a block's inventory with the sack inserts matching items into it (per `Sack.useOn`). |
| **Void Sack** (`void_sack`) | Shapeless: 1 Traveler's Sack + any ender pearl + any obsidian + 1 Void Crystal Block | 1 deletion slot + 4-slot filter | Items matching the filter that enter the single slot are **deleted**. Right-click opens the void GUI. |

> [!info] Sourced
> [`Sack.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/Sack.java) (`use` opens `SackContainer` or `VoidSackContainer`, `useOn` disgorges into a block inventory), `SackContainer.java` (`SIZE = 28`, filter 4, autoInsert), `VoidSackContainer.java` (filter 4, single `SlotDeletion`), `sack/SackData.java` (`SIZE = 28`, saved by UUID), `sack/SackManager.java`; recipes `travelers_sack.json`, `void_sack.json`.

## Goggles, Water Bowl and Worms

- **Engineer's Goggles** (`engineers_goggles`): helmet, no durability/armour repair; shaped `_ R _ / I G I` — 1 Restonia Crystal (R), 2 iron bars (I), 1 any glass (G). No special effect by themselves.
- **Engineer's Infrared Goggles** (`engineers_goggles_advanced`): shaped `_ R _ / I G I` — 1 Empowered Restonia Crystal (R), 2 iron bars, 1 Engineer's Goggles (G). Wearing them on the head makes every entity within **8 blocks glow** (spectral mob outline).
- **Water Bowl** (`water_bowl`): use an empty bowl on a water source block to fill it (consumes the source, config `waterBowl = true`); use the bowl to place water and get the bowl back. While carried, if you move to a new block without sneaking, it spills (`waterBowlSpilling = true`).
- **Worms** (`worm`): tilling grass has a **5% chance** (`nextFloat() >= 0.95F`) to drop **1–2 worms** (config `tillingWorms = true`; `wormDeathTime = 0` means they do not die naturally). Right-click dirt, grass or farmland with a worm (and an empty/plantable block above) to place it. A worm every 50 ticks:
  - tills dirt/grass in its 3×3 area (55% chance per block; not the centre's farmland);
  - gives farmland in the 3×3 a 5% chance to random-tick a crop above (growth acceleration);
  - supplies water to farmland in a 3×3×2.5 area via `FarmlandWaterManager` (hydrates crops);
  - removes itself if the centre block stops being valid.

> [!info] Sourced
> [`ItemEngineerGoggles.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemEngineerGoggles.java) (range 8, `setGlowingTag(true)`), [`ItemWaterBowl.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemWaterBowl.java), [`Worm.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/Worm.java), [`EntityWorm.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/entity/EntityWorm.java), pack `actuallyadditions-common.toml` (`waterBowl`, `waterBowlSpilling`, `tillingWorms`, `wormDeathTime = 0`); recipes `engineers_goggles.json`, `engineers_goggles_advanced.json`.

## Other handheld items

| Item | Crafting | Use |
|---|---|---|
| **Handheld Filler** (`handheld_filler`) | Shaped `I P I / D C D / _ B _` — 2 Empowered Enori Crystal (I), 1 Palis Crystal (P), 2 Diamatine Crystal (D), 1 Advanced Coil (C), 1 Triple Battery (B) | Energy 500,000 FE, 1,000 FE/t. Sneak-use on a block to select its block state; then set two corners (use on the first, release on the second) to fill the cuboid with that block, replacing replaceables. Each placed block costs **1,500 FE** and one matching item from the player's inventory. While selected it fills one block per tick. |
| **Crafting Table On A Stick** (`crafter_on_a_stick`) | Shapeless: 1 crafting table + any `#minecraft:signs` | Right-click opens a 3×3 crafting grid anywhere. |
| **Player Probe** (`player_probe`) | Shaped `A _ A / A I A / R H R` — 4 iron bars (A), 1 iron helmet (I), 2 Empowered Restonia Crystal (R), 1 wither skeleton skull (H) | Right-click a non-sneaking player to record them; right-click a Player Interface to bind it. If the target sneaks while probed, the probe clears itself and tells them they were probed. |
| **Item Filter** (`filter`) | Shaped `I I I / I Q I / I I I` — 8 iron bars, 1 Black Quartz | Right-click opens a **24-slot** filter configuration. Put the configured filter item in an Advanced Item Relay or Ranged Collector filter slot to match those items with NBT/damage/mod modes. |
| **Bat's Wing** (`bats_wing`) | No recipe — bat drop | Bats killed by a player have a `nextInt(15) <= looting * 2` chance (1/15 at Looting 0) to drop `nextInt(2 + looting) + 1` wings (**1–2** at Looting 0, **1–12** at Looting 10). A sword renamed **"the bat bat"** adds +3 to the Looting value for this roll. Used for **Wings of the Bats**. |
| **Ender Star** (`ender_star`) | Shapeless: 1 Nether Star + 1 Dragon's Breath + 1 Black Quartz + 1 Prismarine Shard | Ingredient for Wings of the Bats. |
| **Wings of the Bats** (`wings_of_the_bats`) | Shaped `W N W / W D W / W N W` — 6 Bat's Wings (W), 2 Diamatine Crystal Block (N), 1 Ender Star (D) | Labelled `(WIP)`; its flight handler is disabled in code (`if (false && ...)`), so it does **not** grant flight in this version. |
| **Laser Wrench**, **Phantom Connector**, **Player Probe**, **Water Bowl**, **Item Tag** | See recipes on [[Laser Relays]]/[[Phantomfaces]] | **Item Tag** has its use code commented out in this port; its recipe exists but it does not open a GUI. |
| **Booklet / Manual** | Shapeless: 1 Canola Seeds + 1 Paper | The in-game manual ([[In-game Manual]]). |

> [!info] Sourced
> [`Filler.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/Filler.java) (`ItemEnergy(500000, 1000)`, `energyUse = 1500`, `removeFittingItem`), [`ItemCrafterOnAStick.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemCrafterOnAStick.java), [`ItemPlayerProbe.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemPlayerProbe.java), [`ItemFilter.java`](https://github.com/MelnCat/ActuallyAdditions/blob/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13/src/main/java/de/ellpeck/actuallyadditions/mod/items/ItemFilter.java) + `ContainerFilter.SLOT_AMOUNT = 24`, `ItemWingsOfTheBats.java` (`onEntityDropEvent`, `if (false && ...)` living tick), `BatLootModifier.java` (`nextInt(15) <= looting * 2`, `nextInt(2 + looting) + 1`), `ItemTag.java` (use code commented out); recipes named above. `"the bat bat"` name logic is in `ItemWingsOfTheBats.onEntityDropEvent`.

## Sources

> [!info] Sourced
> - `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` — `data/actuallyadditions/recipes/{drill_*,aiot,ring*,teleport_staff,leaf_blower,advanced_leaf_blower,travelers_sack,void_sack,engineers_goggles*,handheld_filler,crafter_on_a_stick,player_probe,filter,wings_of_the_bats,ender_star}.json`, `lang/en_us.json`
> - [MelnCat/ActuallyAdditions at `da2c776`](https://github.com/MelnCat/ActuallyAdditions/tree/da2c776ea3ce78f1e5c0156f09d9bec7676b2e13) — `mod/items/*.java`, `sack/*`, `misc/apiimpl/farmer` for the farmer not used here, `mod/lootmodifier/BatLootModifier.java`
> - Project Infinity 0.0.53.3 pack zip — `overrides/config/actuallyadditions-common.toml`, `overrides/kubejs/server_scripts/tags.js`, `overrides/kubejs/server_scripts/scripts/world_interaction_scripts/fix_mining_common_ore_library.js`
> - [ForgeBase — Actually Subtractions](https://forgebase.johnhalls.com/projectinfinity/mods/actually-subtractions)
> - Full source list: [[Sources]]

## Related

- [[Getting Started]] · [[Crystals and Lenses]] · [[Power Generation and Oil]] · [[Machines and Automation]]
- [[Laser Relays]] · [[Phantomfaces]] · [[Crops and Food]] · [[Project Infinity Changes]]
- [[Home]]

Back to [[Home]].
