---
type: reference
title: Experience farms
summary: "Where XP comes from and how to farm it: mob-farm collection, AE2 and Woot, Experience crop, Essenceforge, storage and sinks."
keywords:
  - experience
  - xp farm
  - bottles o enchanting
  - mob farm
  - woot
  - essenceforge
  - xp solidifier
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-20
tags:
  - guide
  - experience
  - mob-farm
---

# Experience farms

> [!abstract] In one line
> Where XP comes from and how to farm it: mob-farm collection, AE2 and Woot, Experience crop, Essenceforge, storage and sinks.

A design note, not a block. It answers three questions for Project Infinity 0.1: **where experience comes from**, **which routes can be automated**, and **where the XP should be kept or spent**. The spawner half of a mob farm — Apotheosis stats, the Insane AE2 Addons Mob Farm, Woot — is on [[04. Mob spawners|Mob spawners]]; this page covers the XP half and the non-mob routes.

Nothing on this page was measured in a running world. The numbers come from the mod sources, the 0.0.53.3 jars and pack files; arithmetic is labelled **My inference**.

> [!info] Sourced — one XP point is 20 mB of any liquid XP
> Every liquid-experience system in the pack uses **20 mB per XP point**: one bucket (1,000 mB) is **50 XP**, and a 32,000 mB tank holds **1,600 XP**. The fluids are all in the `forge:experience` fluid tag — `mob_grinding_utils:fluid_xp`, `cyclic:xpjuice`, `enderio:xp_juice`, `justdirethings:xp_fluid`, `industrialforegoing:essence`, `pneumaticcraft:memory_essence`, `sophisticatedcore:xp_still` and `cofh_core:experience`. Sources: Mob Grinding Utils [`TileEntitySinkTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySinkTank.java) (20 mB / 1 XP per tick) and [`TileEntityAbsorptionHopper.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityAbsorptionHopper.java) (`xpAmount × 20`); EnderIO [`ExperienceUtil.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/util/ExperienceUtil.java) (`EXP_TO_FLUID = 20`); Cyclic `TileExpPylon.class` (`FLUID_PER_EXP = 20`); Just Dire Things' Experience Holder guide (`20mb per 1 experience point`); Industrial Foregoing `MobCrusherTile.class` (`experience × 20`); PneumaticCraft [`MiscEventHandler.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/event/MiscEventHandler.java) (`registerXPFluid(…, 20)`); and the `data/forge/tags/fluids/experience.json` tag files in the 0.0.53.3 jars.

## On this page

- [[#At a glance]]
- [[#What an XP point looks like]]
- [[#Route 1 — real-mob XP]]
- [[#Route 2 — digital kills (no entities)]]
- [[#Route 3 — the Mystical Agriculture Experience crop]]
- [[#Route 4 — bottles and conversions]]
- [[#Where the XP goes]]
- [[#What is not an XP farm]]
- [[#Which one to build?]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Route | Real mobs? | XP output | Gate |
|---|---|---|---|
| **Apotheosis spawner → Mob Masher → collector** | Yes | XP orbs; collector turns them into **20 mB/XP** fluid. A maxed spawner attempts **16 spawns/s** | Silk-Touched spawner, swab egg, Mob Masher, a collector |
| **Industrial Foregoing Mob Crusher** | Yes | **Essence** direct from the kill: `mob XP × 20 mB` (32,000 mB tank) | Mob Crusher + mobs + power; a Mob Duplicator can breed the mobs |
| **Insane AE2 Addons Mob Farm** | No | **XP Shards** (10 XP each); 16–64 simulated kills/s | Entropy Cradle controller, 5×5×8 Mob Farm, Mob Storage Cells |
| **Woot Revived + XP Upgrade** | No | **XP Shards** (9 XP) and **Splinters** (1 XP); 50–150% of the mob's XP | Mob Shard, Fake Spawner, factory, an XP Upgrade |
| **Mystical Agriculture Experience crop** | No — a crop | Experience Essence → droplets (**8–12 XP** each) | A Tier 4 seed, then a farm |
| **Essenceforge Tier 4** (endgame) | No | **1,024 Experience Essence per craft** (≈10,240 XP, My inference) | Tier 4 Essenceforge, one of every Tier 4 seed, 2.15 GFE + 8,550 mB Ether Gas per craft |

## What an XP point looks like

| Item / fluid | XP value | How it is made or used |
|---|---:|---|
| Liquid XP (`forge:experience`) | **20 mB = 1 XP** | The common fluid standard; 1,000 mB bucket = 50 XP |
| **Bottle o' Enchanting** | **3–11** (average 7.0) thrown | Glass bottle + Experience Droplet; bottled from liquid XP or Essence; thrown to release orbs |
| **Experience Droplet** (Mystical Agriculture) | **8–12** each | Use one for one orb; sneak-use the stack for one combined orb. 8 Experience Essence → 8 droplets |
| **Experience Capsule** (Mystical Agriculture) | up to **1,200** | Stacks to 1; captures XP orbs you pick up; the ingredient for Experience Seeds |
| **Solidified Experience** (Actually Additions) | **8** | Right-click to claim 8 XP (sneak-use the stack); drops occasionally from mobs |
| **XP Jelly Baby** (Mob Grinding Utils) | **50** | 1,000 mB Fluid XP + XP Mould Jelly Baby in the XP Solidifier; also 1 per Entity Spawner spawn |
| **XP Shard** (Insane AE2 Addons) | **10** | Produced by the Mob Farm; 2 shards + glass bottle → Bottle o' Enchanting |
| **Experience Shard / Splinter** (Woot Revived) | **9 / 1** | Right-click to claim; 9 splinters craft one shard |

> [!info] Sourced — item values
> Bottle o' Enchanting 3–11 XP, average 7.0: [Minecraft Wiki — Bottle o' Enchanting, revision 3939842](https://minecraft.wiki/w/Bottle_o%27_Enchanting?oldid=3939842). Experience Capsule 1,200 XP, stacks to 1: [`ExperienceCapsuleUtils.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/api/util/ExperienceCapsuleUtils.java) (`MAX_XP_POINTS = 1200`) and `ExperienceCapsuleItem.java` (`stacksTo(1)`). Droplet 8–12 XP: `ExperienceDropletItem.class` in `MysticalAgriculture-1.20.1-7.0.24.jar` (`Utils.randInt(8, 12)`). Solidified Experience 8 XP: `ItemSolidifiedExperience.class` (`SOLID_XP_AMOUNT = 8`). Jelly Baby 50 XP: `ModItems.class` in `mob_grinding_utils-1.20.1-1.1.0.jar` (registers `solid_xp_baby` with value 50) and `solidify/jelly_baby.json` (1,000 mB Fluid XP + mould). Insane AE2 Addons XP Shard 10 XP: its in-game `mob_farm.md` guide ("One shard is worth 10 experience points"). Woot shard/splinter 9/1 XP: `XpItem.class` in `woot-revived-20.1.1.11.jar` (`SHARD_XP = 9`, `SPLINTER_XP = 1`) and the guidebook `upgrades/xp.md`.

## Route 1 — real-mob XP

The spawner side (how fast it spawns, which spawner to build, and how to cage a mob) is on [[04. Mob spawners|Mob spawners]]. The XP-specific decisions are **what kills the mob** and **what catches the orbs**.

### The killer decides whether there is XP at all

- **Mob Masher** (`mob_grinding_utils:saw`) — the normal choice. It is redstone-powered, hits every living entity inside its own block every **10 ticks**, and does so through a fake player (`MGUFakePlayer`) holding an invisible sword. Because the fake player is the attacker, kills count as **player kills**: the mob drops XP orbs and Looting applies (the quest text says the same). Its six upgrade slots take up to 10 of each upgrade; **Sharpness, Smite and Bane of Arthropods add 10 enchantment levels per upgrade** (10 upgrades = level 100), **Looting and Fire Aspect add 1 level per upgrade**, and Beheading uses its own `beheadingValue` (10% head chance per upgrade per the quest text). See [[04. Mob spawners|Mob spawners]] for the funnel and the upgrade recipes.
- **Iron Spikes** — damage mobs on contact; the quest says they drop experience but do **not** count as player kills. You get vanilla XP orbs, but no Looting roll.
- **You, with a weapon** — still the simplest route. You get the XP and can wear the XP-boost gear below.
- **Mob Crusher** (Industrial Foregoing) — does its own kill and turns the mob's XP reward straight into Essence; it does not drop XP orbs in its default mode. See the collector table below.
- **Well of Suffering** (Blood Magic) kills with the ritual damage source for LP, not as a player; do not expect player-kill XP from it (My inference; the ritual is documented on [[03. Well of Suffering|Well of Suffering]]).

### Getting more XP per kill

| Effect | What it adds | Notes |
|---|---|---|
| **Looting** + Universal Enchants | Extra XP from the kill | The pack's `config/universalenchants-server.toml` sets `looting_boosts_xp = true` ("Looting also affects dropped experience points"). On a Mob Masher, Looting level = the number of Looting upgrades (max 10) — **My inference** that the fake player's sword receives the bonus |
| **EnderIO XP Boost** enchantment | Extra XP per kill | Code: `round(base XP × 2 × log10(level + 1))` added to the drop; it reads a real player's main-hand item (a FakePlayer is excluded), so it does **not** work in a Mob Masher. The pack's Apotheosis config sets its max level to 7 |
| **Solidified Experience drops** (Actually Additions) | Extra item XP per mob kill | With `doXpDrops = true` (the pack default), a mob has a `nextInt(10) <= looting × 2` chance to drop `nextInt(2 + looting) + 1` Solidified Experience (8 XP each). At Looting 0 that is 10% for 1–2 items; at Looting 10 the roll always passes and drops 1–12 items — **My inference** for Looting 10, direct from the code |
| **Cyclic Experience Boost** enchantment | Random extra XP from player kills and XP-dropping blocks | Max level 7 in the same config; the guide says the bonus scales with the enchantment level |
| **Apotheosis Knowledge potion** | **4× XP** | `config/apotheosis/potion.cfg`: `Knowledge XP Multiplier = 4` |

> [!info] Sourced
> Mob Masher loop, fake player, `count × 10` Sharpness/Smite/Bane, `count` Looting/Fire Aspect: `TileEntitySaw.class` in `mob_grinding_utils-1.20.1-1.1.0.jar` (and [`TileEntitySaw.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySaw.java)); quest text in `mob_grinding.snbt`. Looting XP: `overrides/config/universalenchants-server.toml` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Solidified Experience drop formula: `SolidXpLootModifier.class` in `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar` (`nextInt(10) <= looting * 2`, count `nextInt(2 + looting) + 1`) and `overrides/config/actuallyadditions-common.toml` (`doXpDrops = true`). XP Boost formula and FakePlayer check: `XPBoostHandler.class` in `EnderIO-1.20.1-6.2.18-beta-all.jar` (and [`XPBoostHandler.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/main/java/com/enderio/base/common/enchantment/XPBoostHandler.java)); max levels: `overrides/config/apotheosis/enchantments.cfg`. Cyclic Experience Boost text: `assets/cyclic/lang/en_us.json`. Knowledge potion: `overrides/config/apotheosis/potion.cfg`. The EnderIO fake-player exclusion is why the Mob Masher does not benefit from XP Boost.

### Catching the orbs

| Collector | Area / rate | Output | Notes |
|---|---|---|---|
| **Absorption Hopper** (Mob Grinding Utils) | **7×7×7** by default; up to 6 Radius Upgrades add +1 block each | **16,000 mB** Fluid XP; `XP orb × 20` mB | Collects items too; each side can be configured to output; the standard partner for a Mob Masher |
| **XP Vacuum** (EnderIO) | Range set in its GUI, **max 6 blocks** | **2,147,483,647 mB** XP Juice at 20 mB/XP | Pulls XP orbs into its tank |
| **Experience Pylon** (Cyclic) | One random orb per tick in the configured radius (**16** in this pack), box ±16 horizontally and −1…+2 vertically | **64,000,000 mB** Liquid Experience at 20 mB/XP | 'Searching/Idle' toggle in the GUI; right-click with a glass bottle: **11 XP (220 mB)** → Bottle o' Enchanting; sneak-right-click empty hand: up to **100 XP (2,000 mB)** → you. A crouching player standing on it is drained at 20 mB per XP point (chunks rise with level: 1, 10, 50, 200, or 900 points) |
| **Experience Holder** (Just Dire Things) | Area of effect; its **Collect Experience** button absorbs orbs even with redstone off | Stored XP, exposed as fluid at **20 mB/XP** (2,147,483,647 mB) | GUI transfers levels (+/−; Shift = 10, Ctrl = all); can hold nearby players at a target level with redstone; owner-only toggle; keeps XP when broken |
| **Experience Capsule** (Mystical Agriculture) | Your inventory | **1,200 XP** per capsule, one per slot | Any XP orb you pick up while a capsule is in your inventory fills capsules first; only the overflow goes to you. Use moves up to one level's worth from you into it; crouch-use refills you toward the next level (see the crop route) |
| **Mob Crusher** (Industrial Foregoing) | Mobs in its working area | **Essence**, not orbs | Kills the mob and fills its **32,000 mB** tank with `experience reward × 20 mB` Essence per kill |
| **Sewer** (Industrial Foregoing) | Working area | **8,000 mB** Essence tank | Turns XP orbs in its area into Essence at 20 mB/XP; it also drains up to `player level × 20 mB` from players in the area per operation |
| **Resourceful Furnace** (Industrial Foregoing) | Every smelt | **16,000 mB** Essence tank | Each smelted item adds `smelting recipe XP × 20` mB Essence — a trickle while smelting (My inference on the rate from the formula) |
| **XP Vacuum Augment + Vacuum Module** (Modular Routers) | Router's vacuum range | Bottles o' Enchanting at **7 XP per bottle**, or a fluid tank in a supported XP fluid (Memory Essence, Cyclic XP Juice, IF Essence or Sophisticated XP) at that fluid's own mB-per-XP ratio | Needs the augment on a Vacuum Module; guides say 7 XP/bottle is the average yield of a bottle |
| **Basic Magnet** (Simple Magnets) | **5 blocks** | Pulls XP orbs to you | The pack's tips chapter; a pickup helper, not a tank |

> [!info] Sourced
> Absorption Hopper: `TileEntityAbsorptionHopper.java` and the 0.0.53.3 quest text (`7×7×7`, 6 radius upgrades, 16,000 mB, `xpAmount × 20`). XP Vacuum: [`XPVacuumBlockEntity.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/machines/java/com/enderio/machines/common/blockentity/XPVacuumBlockEntity.java) (`getValue() * EXP_TO_FLUID`, tank `Integer.MAX_VALUE`) and [`VacuumMachineBlockEntity.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/machines/java/com/enderio/machines/common/blockentity/base/VacuumMachineBlockEntity.java) (`getMaxRange() = 6`). Cyclic pylon: `TileExpPylon.class` and `BlockExpPylon.class` in `Cyclic-1.20.1-1.13.7.jar`, plus `config/cyclic.toml` (`radius = 16`). Experience Holder: `ExperienceHolderBE.class`, `ExperienceHolderFluidTank.class` and `assets/justdirethings/patchouli_books/justdirethingsbook/en_us/entries/mach_experienceholder.json` in `Forge-justdirethings-1.2.1.jar`. Experience Capsule: [`ExperienceCapsuleHandler.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/handler/ExperienceCapsuleHandler.java) and [`ExperienceCapsuleItem.java`](https://github.com/BlakeBr0/MysticalAgriculture/blob/1.20/src/main/java/com/blakebr0/mysticalagriculture/item/ExperienceCapsuleItem.java). Mob Crusher and Sewer: `MobCrusherTile.class` and `SewerTile.class` in `industrial-foregoing-1.20.1-3.5.28.jar`; `machine-agriculture-husbandry.toml` (`tankSize = 32000`). Resourceful Furnace: `ResourcefulFurnaceTile.class` (`smelting XP × 20 mB`) and `machine-resource-production.toml` (`maxEssenceTankSize = 16000`). Modular Routers augment: `assets/modularrouters/patchouli_books/book/en_us/entries/augments/xp_vacuum.json` (7 XP per bottle). Simple Magnets: `tips_and_tricks.snbt` and its localizer string (5-block Basic Magnet).

### Banks, wallets and conversions

| Store or conversion | Form | Size / rate | How it moves |
|---|---|---|---|
| **XP Drain Singularity Tank** (Mob Grinding Utils) | Fluid XP | **32,000 mB** | Stand on top: **1 XP point per tick → 20 mB**; right-click with a bucket to fill it; pipe the fluid out. The Jumbo Tank holds **1,024 buckets** |
| **MGU XP Tap** | Fluid → orbs | 20 mB per XP, one orb every 3 ticks | Attach to the side of a tank holding Fluid XP; right-click to toggle |
| **MGU XP Solidifier** | Fluid → XP Jelly Baby (50 XP) | **16,000 mB** tank; 100 progress per Jelly Baby, +1 progress per tick per XP Speed Upgrade | 1,000 mB Fluid XP + XP Mould Jelly Baby → 1 Jelly Baby. Eat one for 50 XP (sneak eats the stack); 1 is also the Entity Spawner's fuel per spawn |
| **XP Obelisk** (EnderIO) | XP Juice | **2,147,483,647 mB**; accepts any `forge:experience` fluid | GUI buttons store/retrieve 1, 10 or all levels; Experience Rod: right-click a tank = tank → you, sneak-right-click = you → tank (20 mB/XP) |
| **Experience Rod** (EnderIO) | Player ↔ tank | 20 mB/XP | See above; needs a fluid handler blocked on a `forge:experience` fluid |
| **Memory Stick** (PneumaticCraft) | Player ↔ Memory Essence | **512,000 mB** (25,600 XP at 20 mB/XP, My inference) | Right-click stores 1 level; sneak-right-click retrieves 1 level; left-click toggles XP-orb auto-absorb; right-click a Fluid Tank to move Memory Essence between stick and tank |
| **Aerial Interface** (PneumaticCraft) | Player ↔ XP fluid | 20 mB/XP | With a Dispenser Upgrade it exposes the player's XP as a fluid handler; cycle the fluid type in its GUI |
| **Tome of Peritia** (Blood Magic) | Stored levels in an item | — | Sneak + use stores 1 level; use retrieves 1 level; hold use to repeat; can sit in a Curios slot |
| **Sophisticated Tank + XP Pump Upgrade** | XP fluid in a Tank Upgrade | Tank capacity | Pumps XP between the Tank Upgrade and the player (pump in/out, keep level, store all, take all); `sophisticatedcore:xp_bucket` is the bucket. The pack also adds the Storage XP Pump recipe |
| **Experience Solidifier / Solidified Experience** (Actually Additions) | Player or orbs → Solidified Experience (8 XP) | 8 XP per item | The block takes XP from a player (button amounts 1–64 items) or picks up XP orbs in an **11×11×11** box and turns every 8 XP into 1 Solidified Experience. **Caveat: in 0.0.53.3 no recipe makes the Experience Solidifier block** (ForgeBase recipe dump) — Solidified Experience itself still drops occasionally from mobs |
| **Thermal Crucible (pack recipe)** | Solidified Experience → Fluid XP | 1 item → **50 mB** `mob_grinding_utils:fluid_xp` | 50 mB is only **2.5 XP**, while the item is worth 8 XP — a lossy conversion (My inference) |
| **Cyclic Experience Pylon** | Orbs/player → Liquid Experience | 20 mB/XP; 64,000,000 mB | See the collector table; pump in or out |

> [!info] Sourced
> XP Drain tank: [`TileEntitySinkTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySinkTank.java) (20 mB per 1 XP per tick) and the 0.0.53.3 quest text (32 buckets; 1,024 buckets for the Jumbo Tank). XP Tap: `TileEntityXPTap.class` (drains 20 mB per XP and spawns orbs every 3 ticks). XP Solidifier and Jelly Baby: `TileEntityXPSolidifier.class`, `ModItems.class`, `solidify/jelly_baby.json`; 50 XP per Jelly Baby. XP Obelisk: [`XPObeliskBlockEntity.java`](https://github.com/Team-EnderIO/EnderIO/blob/1.20.1/src/machines/java/com/enderio/machines/common/blockentity/XPObeliskBlockEntity.java) and the `experience` fluid tag check. Experience Rod: `ExperienceRodItem.class` (sneak = player-to-block). PneumaticCraft Memory Stick: [`MemoryStickItem.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/1.20.1/src/main/java/me/desht/pneumaticcraft/common/item/MemoryStickItem.java) (512,000 mB tank; stick guide) and `XPFluidManager.java`. Aerial Interface: its `en_us.json` tooltip and `AerialInterfaceBlockEntity.java` (20 mB/XP via `XPFluidManager`). Tome of Peritia: `assets/bloodmagic/patchouli_books/guide/en_us/entries/utility/book_experience.json`. Sophisticated: `assets/sophisticatedcore/lang/en_us.json`, `data/sophisticatedbackpacks/recipes/xp_pump_upgrade.json`, and `kubejs/server_scripts/mods_recipes/sophisticatedstorage/add.js`. Actually Additions: `TileEntityXPSolidifier.class`, `ItemSolidifiedExperience.class`, `SolidXpLootModifier.class`, `config/actuallyadditions-common.toml` (`doXpDrops = true`), and [ForgeBase — Experience Solidifier](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/xp_solidifier) (no recipe). Thermal Crucible recipe: `kubejs/server_scripts/mods_recipes/thermal/add.js` (`thermal:solidified_experience_to_xp`).

## Route 2 — digital kills (no entities)

### Insane AE2 Addons Mob Farm

The Mob Farm multiblock (5×5×8, 182 blocks) consumes mob keys from the ME network and simulates the kill; no entity spawns. For the structure, speed cards and throughput, see [[04. Mob spawners#The digital mob generator — Insane AE2 Addons|Mob spawners#The digital mob generator — Insane AE2 Addons]]. The XP side is:

- **One XP Shard is 10 XP.** Every simulated kill inserts at least one shard. The formula in `MobFarmControllerBE.class` is `max(1, floor(mob XP × (Experience Upgrade Cards + 1) / 10))` shards per kill, so **0 cards = ×1, 4 cards = ×5** the XP. The quest text simply says each card multiplies the kill's XP.
- Shards go back into ME storage. Craft **2 XP Shards + 1 glass bottle → 1 Bottle o' Enchanting** (`xpshard_to_experience_bottle.json`); that spends 20 XP of shards on a 3–11 XP bottle.
- The **Auto Enchanter** (same mod) sits two blocks below an Enchanting Table, uses Apotheosis's enchanting logic when Apotheosis is installed, and pays the enchantment's XP cost from the network: **XP Shards first (10 XP each), then any `forge:experience` or `forge:xpjuice` fluid at 20 mB/XP**. The pack's `config/insaneae2addons-common.toml` sets the XP cost multiplier to **10** and leaves the feature enabled.
- The quest warns that the Mob Farm generates **very large amounts of XP Shards** and can fill the AE2 system quickly — give it dedicated storage or an output.

> [!info] Sourced
> `assets/insaneae2addons/ae2guide/insaneguide/{mob_farm,auto_enchanter}.md` in `insaneae2addons-3.2.5.jar`; `MobFarmControllerBE.class` and `MobLootSimulator.class` (shard formula, 20 ticks per kill cycle, `baseSpeed = 16`, `speedPerCard = 12`); `data/insaneae2addons/recipes/xpshard_to_experience_bottle.json` and `experience_upgrade_card.json`; `overrides/config/insaneae2addons-common.toml` (`[features.autoEnchanter] enabled = true`, `cost = 10`; `[features.mobFarm]` speeds). Quest text: `crazy_ae2.snbt` and its localizer strings.

### Woot Revived

Woot's factory simulates mob kills from a Fake Spawner and Vitality Fuel; the setup is on [[04. Mob spawners|Mob spawners]] and the Woot quest chapter. XP is opt-in:

- The five **XP Upgrades** — **XP I (copper)**, **XP II (iron)**, **XP III (gold)**, **XP IV (diamond)**, **XP V (netherite)** — make the factory drop **XP Shards** and **XP Splinters** alongside the loot, at **50% / 75% / 100% / 125% / 150%** of the mob's XP.
- An **Experience Shard is 9 XP** and an **Experience Splinter is 1 XP**. Right-click either to gain its XP; **9 splinters craft one shard**. The netherite upgrade uses 4 experience bottles + 4 netherite ingots + the diamond XP upgrade (the lower tiers use the previous tier and their ingot).
- With no XP Upgrade installed, Woot gives no XP shards — only its loot.

> [!info] Sourced
> `assets/woot_revived/guidebook/upgrades/xp.md` (50/75/100/125/150%; 9 XP shard, 1 XP splinter), `data/woot_revived/recipes/*xp_upgrade.json` and `xp_shard.json`, and `XpItem.class` in `woot-revived-20.1.1.11.jar` (right-click claim; shard 9, splinter 1).

### Hostile Neural Networks and Sanguine Neural Networks do not make XP

Hostile Neural Networks simulates kills into predictions and loot; it does not output XP orbs or shards. [[01. Sanguine Neural Networks|Sanguine Neural Networks]] turns a trained HNN model and FE into LP for a Blood Altar. Neither is an experience farm; see [[04. Mob spawners|Mob spawners]] for what they do produce.

## Route 3 — the Mystical Agriculture Experience crop

The **Experience** crop (`mysticalagriculture:experience`) is a **Tier 4 resource crop**. Its material — the item that defines its seed — is an **Experience Capsule holding 1,200 XP**, and its essence is **Experience Essence**. Where any Mystical Agriculture crop can be planted is on [[01. Mystical Agriculture|Mystical Agriculture]] (any block extending `FarmBlock`; the matching Tier 4 Essence Farmland is Imperium Farmland for the second-seed bonus).

### Getting the first seed

Two routes exist; the second is the one ForgeBase's recipe dump shows.

1. **Infusion Altar (mod recipe, in the 7.0.24 jar).** Input a **Prosperity Seed Base**, then four **Experience Essence** and four **full Experience Capsules** (the `crop_component` ingredient matches the material's `{Experience:1200}` NBT, so partly filled capsules do not count). Output: one **Experience Seed**. Cost: **4 × 1,200 = 4,800 XP** in capsules. The pack sets `seedCraftingRecipes = false`, which disables the mod's *crafting-table* seed recipes; the infusion recipe is a different recipe type and is not removed in `remove_recipes.js`.
2. **Extended Crafting combination (pack recipe `combination_mysticalagriculture:experience_seeds`).** Input a **Tier 4 Crafting Seed**; add **4 Imperium Essence**, **4 Starmetal Dust** and **8 Solidified Experience**; `powerCost` and `powerRate` are 10,000,000. Output: one **Experience Seed**. Eight Solidified Experience is 64 XP worth of item — far cheaper in XP than the infusion route (**My inference**), though it needs the Tier 4 Crafting Seed chain (`kubejs:tier4_crafting_seed`, crafted from the tier 1–3 seeds, Prosperity Shards and essences in `add_seeds_crafts.js`).

> [!info] Sourced
> Crop tier, type and material NBT: `ModCrops.class` in `MysticalAgriculture-1.20.1-7.0.24.jar` (`CropTier.FOUR`, `CropType.RESOURCE`, `experience_capsule` with `makeTag(1200)`). Ingredient NBT check: `CropComponentIngredient.class` (`NbtPredicate`). Infusion recipe: `data/mysticalagriculture/recipes/seed/infusion/experience.json`. Pack config: `overrides/config/mysticalagriculture-common.toml` (`seedCraftingRecipes = false`). Pack recipe: `overrides/kubejs/server_scripts/mods_recipes/extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js` (`seedcraftingtier4_1` with `actuallyadditions:solidified_experience`) — also listed by [ForgeBase — Experience Seeds](https://forgebase.johnhalls.com/projectinfinity/items/mysticalagriculture/experience_seeds). ForgeBase's recipe dump lists only the combination and Botany Pots recipes and does not list the mod's infusion recipe.

### Growing it, harvesting it and converting it to XP

- Like every resource crop, it **cannot be bonemealed**; **Fertilized Essence** works on it (it also drops at 10% from resource crops per the pack config), and **Growth Accelerators** speed it up.
- A mature crop drops **Experience Essence** and seeds. **8 Experience Essence → 8 Experience Droplets** (the 3×3 recipe leaves the centre empty), and one **Experience Droplet** releases **8–12 XP** when used (average **10 XP** — **My inference**). Sneak-use releases the whole stack as one larger orb. A **glass bottle + one droplet** makes a **Bottle o' Enchanting**.
- **Reprocessor:** one Experience Seed → **2 Experience Essence**.
- **Botany Pots:** `botanypots:mysticalagriculture/crop/experience` grows Experience Seeds in the `imperium` soil category, 3,600 growth ticks; drops 1 Experience Essence, plus 1% each for a seed and Fertilized Essence.
- **The arithmetic:** the standard infusion spends 4,800 XP to make one seed, and one harvest is about 10 XP of essence per crop — so the crop is **not** an XP multiplier by itself (My inference). Its reasons to exist are the renewable essence for the Mystical Agriculture **Enchanter** and the pack's much cheaper Extended Crafting seed recipe.

### The endgame multiplier: Essenceforge Tier 4

The pack's **Essenceforge Tier 4** (`mm:essenceforge_tier4_structure`) has one recipe per seed tier; the Tier 4 one (`mm:essenceforge_tier4_tier4_seeds`) checks for **one of every 38 Tier 4 seeds** — Experience Seeds among them — and in **20 ticks** produces **1,024 Experience Essence** (and 1,024 of every other Tier 4 essence). The recipe consumes **2,147,483,647 FE** and **8,550 mB of Ether Gas** (225 mB × 38 seeds) per craft. The seed inputs are marked `chance: 0.0` and the pack's quest text says "The seeds and cruxes are NOT consumed, as is indicated by the small x in the recipe" — they are catalysts, not fuel (My inference from the Masterful Machinery consume entry and `ChanceUtils`). No parallel recipes are allowed at this tier.

That is **1,024 Experience Essence per 20-tick craft** — one craft per second — i.e. **≈10,240 XP/s** at the droplet average of 10 XP (My inference). Once the 38 Tier 4 seeds are in the input port — the one-time Experience Seed among them — each craft costs no XP, only the FE and Ether Gas. This is an endgame machine: the energy per craft is over 2.1 GFE and the gas is 8.55 buckets per operation. Not tested in a running world.

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js` (the six tier recipes, 20 ticks, 1,024 output, 2,147,483,647 FE, `gasPerSeed[3] = 225`, `tier4Seeds` has 38 entries, `chance: 0.0` on seed inputs); `essenceforge_layout.js` (`mm:essenceforge_tier4_structure`); quest text `masterful_machinery.snbt` / localizer (quest 28: seeds and cruxes not consumed; quest 31: "Tier 4 processes entire seed tiers each craft" and no parallels). `ConsumeRecipeIngredientEntry.class` and `ChanceUtils.class` in `MasterfulMachinery-3-1.20.1-0.1.36.9.jar` (a 0 chance input is checked by `canProcess` but its `process` is skipped). Droplet and essence recipes: `MysticalAgriculture-1.20.1-7.0.24.jar` (`essence/minecraft/experience_droplet.json`, `experience_bottle.json`). Botany Pots: `data/botanypots/recipes/mysticalagriculture/crop/experience.json` in `BotanyPots-Forge-1.20.1-13.0.0.jar`.

## Route 4 — bottles and conversions

A **Bottle o' Enchanting** is the portable form of XP: throwing it releases 3–11 XP (average 7). Every route below makes or turns a bottle; the arithmetic shows which ones create XP and which only move it.

| Conversion | In → out | XP note |
|---|---|---|
| **Thermal Bottler** | Glass bottle + **250 mB** of any `forge:experience` fluid → 1 Bottle o' Enchanting | 250 mB is 12.5 XP; the bottle averages 7 XP when thrown → average loss of ~5.5 XP (My inference) |
| **Thermal Centrifuge** | 1 Bottle o' Enchanting → glass bottle + **250 mB** `cofh_core:experience` (400 FE) | Turns a bottle into 12.5 XP of fluid |
| **Mob Grinding Utils tank fill** | Right-click a Singularity Tank holding **≥ 220 mB** Fluid XP with a glass bottle → Bottle o' Enchanting, draining **200 mB** | 200 mB = 10 XP |
| **Cyclic Experience Pylon** | Right-click with a glass bottle: **220 mB** (11 XP) → 1 Bottle o' Enchanting | Sneak-right-click empty hand: 100 XP (2,000 mB) → player |
| **Insane AE2 Addons** | **2 XP Shards + 1 glass bottle** → 1 Bottle o' Enchanting | 20 XP of shards → a 3–11 XP bottle |
| **Industrial Foregoing Dissolution Chamber** | **250 mB Essence** → 1 Bottle o' Enchanting (5 ticks, no item input) | 12.5 XP of Essence → a 3–11 XP bottle |
| **Apotheosis infusion** | 1 honey bottle → **1 / 8 / 32** Bottles o' Enchanting at **Eterna 10 / 30 / 50** (Quanta 25, Arcana 25) | A third-slot infusion in an Apotheosis enchanting table; it still charges that slot's XP cost and 3 lapis. It converts honey into bottles; it is not a free XP source (My inference) |
| **MGU XP Solidifier** | **1,000 mB** Fluid XP + XP Mould Jelly Baby → 1 XP Jelly Baby (**50 XP**) | No loss: 1,000 mB at 20 mB/XP = 50 XP |
| **Pack Thermal Crucible** | 1 Solidified Experience → **50 mB** `mob_grinding_utils:fluid_xp` | 2.5 XP in fluid from an 8 XP item: loses 5.5 XP vs eating it (My inference) |

> [!info] Sourced
> Thermal: `data/thermal/recipes/machines/bottler/bottler_experience_bottle.json` and `centrifuge/centrifuge_experience_bottle.json` in `thermal_expansion-1.20.1-11.0.1.29.jar`; the `cofh_core:experience` tag is `data/forge/tags/fluids/experience.json` in `cofh_core-1.20.1-11.0.2.56.jar`. MGU bottle fill: `FillXPBottleEvent.class` in `mob_grinding_utils-1.20.1-1.1.0.jar` (220 mB check, 200 mB drain). Cyclic: `BlockExpPylon.class` (11 XP = 220 mB bottle; 100 XP = 2,000 mB hand). Insane AE2: `data/insaneae2addons/recipes/xpshard_to_experience_bottle.json`. Industrial Foregoing: `data/industrialforegoing/recipes/dissolution_chamber/xp_bottles.json`. Apotheosis: `data/apotheosis/recipes/enchanting/xp_bottle*.json` in `Apotheosis-1.20.1-7.4.8.jar`, [`ApothEnchantmentMenu.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/ench/table/ApothEnchantmentMenu.java) (`chargeExperience(player, getExpCostForSlot(level, slot))`, 3 lapis for the third slot) and [`ApothMiscUtil.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/util/ApothMiscUtil.java). MGU XP Solidifier: `solidify/jelly_baby.json` and `TileEntityXPSolidifier.class`. Thermal Crucible: `kubejs/server_scripts/mods_recipes/thermal/add.js`.

## Where the XP goes

- **Enchanting and anvils.** Apotheosis's enchanting table and anvil charge the "optimal" experience for the level rather than a flat number of levels, per its *Experience Costs* guide page; the third enchanting slot also costs 3 lapis. The **Auto Enchanter** (Insane AE2 Addons) automates enchanting and spends XP Shards first, then experience fluid from the ME network, at 20 mB/XP; the pack sets its cost multiplier to 10.
- **Industrial Foregoing Enchantment Applicator / Invoker** use **Essence** instead of player levels (the Invoker's book text says 3 buckets of Essence for a level-30 enchant).
- **Botania's Rosa Arcana** drinks XP for mana at **50 mana per XP point**; the Botanical Extra Machinery **Greenhouse** accepts Bottles of Experience for **1,350 mana** each (quest text — note that is more than the 3–11 XP a thrown bottle contains: 1,350 mana is 27 XP's worth at the flower's rate, My inference). See [[05. Rosa Arcana|Rosa Arcana]] and [[03. Mana generation|Mana generation]].
- **Mystical Agriculture's Enchanter** uses **Experience Essence** as its enchantment material, not raw XP.
- The Ultimate Challenges chapter has an XP task titled **"XP Levels: 3,000"** (`type: "xp"`, `value: 3000`).
- **Mending** in this pack is changed: `universalenchants-server.toml` says Mending no longer repairs items with XP; it repairs in the crafting grid instead, so XP orbs are not consumed by Mending.

> [!info] Sourced
> Apotheosis costs: `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/enchanting/changes/experience_costs.json` and `ApothEnchantmentMenu.java`. Auto Enchanter: `auto_enchanter.md` and `insaneae2addons-common.toml`. Industrial Foregoing: `assets/industrialforegoing/lang/en_us.json`. Botania: [[05. Rosa Arcana|Rosa Arcana]] and the `botanic` quest localizer string (`Greenhouse` — Rosa Arcana: Bottles of Experience — 1350 Mana). Ultimate Challenges task: `config/ftbquests/quests/chapters/ultimate_challenges.snbt` and its localizer string. Mending: `overrides/config/universalenchants-server.toml`.

## What is not an XP farm

- **Hostile Neural Networks** — predictions and loot, no XP. **Sanguine Neural Networks** — LP for a Blood Altar, no XP. See [[01. Sanguine Neural Networks|Sanguine Neural Networks]].
- **Well of Suffering** — kills for LP with ritual damage, not a player kill; it is a partner for a mob farm, not an XP source (My inference from the ritual and the vanilla player-kill rule on [Minecraft Wiki — Experience, revision 3918698](https://minecraft.wiki/w/Experience?oldid=3918698)).
- **Rosa Arcana / Greenhouse** — they spend XP on mana; see [[05. Rosa Arcana|Rosa Arcana]].
- **Draconic Evolution Stabilized Spawner** — no recipe in 0.0.53.3; see [[04. Mob spawners|Mob spawners]].
- **Experience Solidifier block** — the block exists, but no recipe makes it in 0.0.53.3 (ForgeBase); do not plan a farm around crafting one.

## Which one to build?

- **Early to mid game, one mob:** an Apotheosis spawner → **Mob Masher** (fill the Looting slot; Sharpness upgrades are 10 levels each) → **Absorption Hopper** for fluid XP, or stand next to the kill spot with **Experience Capsules** (1,200 XP each) and let them drink the orbs. Bank the orbs in an **XP Drain Singularity Tank** (stand on it) or an **XP Obelisk** / **Experience Holder**. The package is cheap and the spawner is the only part that needs a Silk Touch trip.
- **Leave it running:** **Cyclic Experience Pylon** (16-block orb radius, 64M mB — the largest simple collector), **EnderIO XP Vacuum** (6-block range) or **Just Dire Things Experience Holder** (area + player-level control), with a **Mob Masher** and a small killing chamber. Convert the fluid to **XP Jelly Babies** (50 XP) or bottles when you want to carry it.
- **Direct Essence without orbs:** **Industrial Foregoing Mob Crusher** turns each kill into Essence at 20 mB/XP; pair it with a **Mob Duplicator** if you want a closed loop.
- **No entities:** **Insane AE2 Addons Mob Farm** once the Entropy Cradle and Mob Cell research are done; it is the natural partner of the **Auto Enchanter**. **Woot Revived with XP V** if you already have the factory.
- **Crops:** make an Experience Seed with the pack's **Extended Crafting combination** (8 Solidified Experience) rather than spending 4,800 XP on capsules, unless you want the infusion route. Then grow it for essence — and, at endgame, point **Essenceforge Tier 4** at it: 1,024 Experience Essence per craft while the 38 Tier 4 seeds sit as catalysts.
- **Skip for XP:** Hostile Neural Networks, Sanguine Neural Networks, Well of Suffering, Rosa Arcana, and the uncraftable Experience Solidifier.

## Sources

| Source | Supports |
|---|---|
| [Project Infinity 0.1 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | Configs (`mysticalagriculture-common.toml`, `insaneae2addons-common.toml`, `universalenchants-server.toml`, `apotheosis/{enchantments,potion}.cfg`, `cyclic.toml`, `actuallyadditions-common.toml`, `industrialforegoing/machine-agriculture-husbandry.toml`, `machine-resource-production.toml`); scripts (`mods_recipes/thermal/add.js`, `mods_recipes/sophisticatedstorage/add.js`, `mods_recipes/mysticalagriculture/add_seeds_crafts.js`, `extendedcrafting/seed_crafting/tier4/add_crafting_core_recipes.js`, `masterfull_machinery/essenceforge/essenceforge_recipes_tier4.js`, `essenceforge_layout.js`); quest text in `mob_grinding.snbt`, `botanic.snbt`, `masterful_machinery.snbt`, `tips_and_tricks.snbt`, `ultimate_challenges.snbt`, `crazy_ae2.snbt` and their localizer strings |
| Local 0.0.53.3 instance jars | `MysticalAgriculture-1.20.1-7.0.24.jar`, `BotanyPots-Forge-1.20.1-13.0.0.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `Cyclic-1.20.1-1.13.7.jar`, `Forge-justdirethings-1.2.1.jar`, `industrial-foregoing-1.20.1-3.5.28.jar`, `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar`, `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`, `insaneae2addons-3.2.5.jar`, `woot-revived-20.1.1.11.jar`, `Apotheosis-1.20.1-7.4.8.jar`, `thermal_expansion-1.20.1-11.0.1.29.jar`, `cofh_core-1.20.1-11.0.2.56.jar`, `sophisticatedbackpacks-1.20.1-3.26.27.2293.jar`, `sophisticatedstorage-1.20.1-1.5.29.2277.jar`, `sophisticatedcore-1.20.1-1.5.47.2523.jar`, `modular-routers-12.1.1+mc1.20.1.jar`, `BloodMagic-1.18-1.20.1-3.3.8-50.jar`, `MasterfulMachinery-3-1.20.1-0.1.36.9.jar` |
| [Minecraft Wiki — Experience, revision 3918698](https://minecraft.wiki/w/Experience?oldid=3918698) | Mobs drop XP only when killed by a player or tamed wolf within 5 s; general XP rules |
| [Minecraft Wiki — Bottle o' Enchanting, revision 3939842](https://minecraft.wiki/w/Bottle_o%27_Enchanting?oldid=3939842) | Thrown bottle gives 3–11 XP (average 7.0) |
| [Minecraft Wiki — Zombie, revision 3952214](https://minecraft.wiki/w/Zombie?oldid=3952214) | Example: adult zombie 5 XP, baby 12 XP; used only as the example mob in arithmetic |
| Mod source (GitHub) | Apotheosis branch `1.20`: `ench/table/EnchantingRecipe.java`, `ApothEnchantmentMenu.java`, `util/ApothMiscUtil.java`; EnderIO branch `1.20.1`: `XPVacuumBlockEntity.java`, `XPObeliskBlockEntity.java`, `VacuumMachineBlockEntity.java`, `ExperienceRodItem.java`, `ExperienceUtil.java`; Mystical Agriculture branch `1.20`: `ExperienceCapsuleItem.java`, `ExperienceCapsuleHandler.java`, `api/crop/CropType.java`, `lib/ModCrops.java`, `lib/ModCorePlugin.java`; PneumaticCraft branch `1.20.1`: `MemoryStickItem.java`, `XPFluidManager.java`, `MiscEventHandler.java`, `AerialInterfaceBlockEntity.java`; Mob Grinding Utils branch `MC1.20.1-forge`: `TileEntitySinkTank.java`, `TileEntityAbsorptionHopper.java` |
| [ForgeBase — Experience Solidifier](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/xp_solidifier) · [Experience Seeds](https://forgebase.johnhalls.com/projectinfinity/items/mysticalagriculture/experience_seeds) · [Experience Essence](https://forgebase.johnhalls.com/projectinfinity/items/mysticalagriculture/experience_essence) · [Experience Capsule](https://forgebase.johnhalls.com/projectinfinity/items/mysticalagriculture/experience_capsule) · [Solidified Experience](https://forgebase.johnhalls.com/projectinfinity/items/actuallyadditions/solidified_experience) | 0.0.53.3 recipe dump: no recipe for Experience Solidifier or Solidified Experience; Experience Seeds has the Extended Crafting combination and the Botany Pots crop; the infusion recipe type is not in this dump |

Specific files read for this note are listed in [[Sources#Experience farms]].

## Related

- [[04. Mob spawners|Mob spawners]] — spawner stats, the digital Mob Farm and the no-mob simulators; the other half of every mob XP farm
- [[01. Mystical Agriculture|Mystical Agriculture]] — where the Experience crop can be planted; the Enchanter and the rest of the crop mod
- [[05. Rosa Arcana|Rosa Arcana]] — the Botania flower that spends XP on mana
- [[03. Mana generation|Mana generation]] — where XP-fed mana sits beside the other generators
- [[03. Well of Suffering|Well of Suffering]] — the Blood Magic ritual that kills mobs for LP, not XP
- [[09. Generating blood|Generating blood]] — LP values and the altar side of a mob farm
- [[01. Sanguine Neural Networks|Sanguine Neural Networks]] — HNN model → Blood Altar LP, not XP
- [[01. Masterful Machinery|Masterful Machinery]] — the Essenceforge multiblock and its methods
- [[Tips]] — shorter practical answers
- [[Sources]] — every source used in the vault
- [[Home]]

Back to [[Home]].
