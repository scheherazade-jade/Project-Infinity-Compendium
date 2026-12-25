---
type: reference
title: Paxels and multi-tools
summary: "Tools that cover several categories at once: Mekanism and Mystical paxels, Just Dire Things paxels, the Allthemodium paxel, AIOTs, mattocks, spaxels and the Salt Instrument."
keywords:
  - paxel
  - paxels
  - aiot
  - mattock
  - spaxel
  - multitool
  - multi-tool
  - salt instrument
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - paxel
---

# Paxels and multi-tools

> [!abstract] In one line
> Tools that cover several categories at once: Mekanism and Mystical paxels, Just Dire Things paxels, the Allthemodium paxel, AIOTs, mattocks, spaxels and the Salt Instrument.

A **paxel** (or AIOT, mattock, spaxel) is one item that acts as several tool categories. Conventions are on [[Tools#How to read a tool's stats]]: **Attack dmg** is the attribute modifier (`baseline + tier bonus`), tooltip **+1**, **Attacks/s** = `4.0 + attack-speed modifier`. Arithmetic is **My inference**. Tier rows are in [[Tools#Tier tables at a glance]].

## On this page

- [[#Mekanism Tools paxels]]
- [[#Just Dire Things paxels]]
- [[#Mystical Agriculture paxels (Agradditions and Adaptations)]]
- [[#Allthemodium Alloy Paxel]]
- [[#Actually Additions AIOTs]]
- [[#Cyclic mattocks]]
- [[#NuclearCraft spaxels]]
- [[#Ender Dragon Loot Dragon Paxel]]
- [[#Aether Dragon Salt Instrument]]
- [[#Sources]]

## Mekanism Tools paxels

`PaxelItem` combines the tool actions of pickaxe, axe and shovel (`PAXEL_ACTIONS`). Formulas from `BaseMekanismMaterial`:

- `getPaxelMaxUses()` = **2 × tier uses**
- `getPaxelEfficiency()` = tier speed
- `getPaxelEnchantability()` = tier enchant
- `getPaxelDamage()` = **axe damage + 1** (material paxels); the vanilla-tier paxels return an explicit value

The paxel extends `AxeItem`, so the tier attack bonus is added to the paxel damage.

**Six material paxels** (`mekanismtools:<material>_paxel`):

| Paxel | Paxel damage | Bonus | Attack dmg | Tooltip | Durability (2×) | Efficiency |
|---|---:|---:|---:|---:|---:|---:|
| Bronze Paxel | 8.0 | 2.0 | 10.0 | 11.0 | 750 | 7.0 |
| Lapis Lazuli Paxel | 5.0 | 1.0 | 6.0 | 7.0 | 256 | 9.0 |
| Osmium Paxel | 9.0 | 4.0 | 13.0 | 14.0 | 2048 | 4.0 |
| Refined Glowstone Paxel | 7.0 | 2.0 | 9.0 | 10.0 | 768 | 15.0 |
| Refined Obsidian Paxel | 8.0 | 8.0 | 16.0 | 17.0 | 8192 | 12.0 |
| Steel Paxel | 8.0 | 3.0 | 11.0 | 12.0 | 1000 | 8.0 |

**Six vanilla-tier paxels** (`mekanismtools:wood_paxel`, `stone_paxel`, `iron_paxel`, `gold_paxel`, `diamond_paxel`, `netherite_paxel`):

| Paxel | Paxel damage | Bonus | Attack dmg | Tooltip | Durability (2×) | Efficiency |
|---|---:|---:|---:|---:|---:|---:|
| Wood Paxel | 7.0 | 0.0 | 7.0 | 8.0 | 118 | 2.0 |
| Stone Paxel | 8.0 | 1.0 | 9.0 | 10.0 | 262 | 4.0 |
| Iron Paxel | 7.0 | 2.0 | 9.0 | 10.0 | 500 | 6.0 |
| Gold Paxel | 7.0 | 0.0 | 7.0 | 8.0 | 64 | 12.0 |
| Diamond Paxel | 6.0 | 3.0 | 9.0 | 10.0 | 3122 | 8.0 |
| Netherite Paxel | 6.0 | 4.0 | 10.0 | 11.0 | 4062 | 9.0 |

**Special ability:** none beyond combining pickaxe, axe and shovel in one item (`PAXEL_ACTIONS`).

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `mekanism.tools.common.material.BaseMekanismMaterial` (`getPaxelDamage()` = `getAxeDamage() + 1`, `getPaxelMaxUses()` = `2 * getUses()`, `getPaxelEfficiency()` = `getSpeed()`, `getPaxelEnchantability()`), `material.VanillaPaxelMaterial`, `material.impl.vanilla.{Wood,Stone,Iron,Gold,Diamond,Netherite}PaxelMaterialDefaults` (`getPaxelDamage` returns 7 / 8 / 7 / 7 / 6 / 6), `mekanism.tools.common.item.ItemMekanismPaxel`.

## Just Dire Things paxels

`Celestigem Paxel` and `Eclipse Alloy Paxel` extend `BasePickaxe` with baseline **1 / −2.8** (1.2/s) and the full pickaxe + axe + shovel ability set.

| Paxel | Tier bonus | Attack dmg | Tooltip | Durability | Abilities |
|---|---:|---:|---:|---:|---|
| Celestigem Paxel | 4.0 | 5.0 | 6.0 | 1561 | Ore Scanner, Ore Miner, Sky Sweeper, Lawnmower, Tree Feller, Leaf Breaker, Auto Smelter, Hammer, Drops Teleporter |
| Eclipse Alloy Paxel | 5.0 | 6.0 | 7.0 | 2561 | X-Ray, Ore Miner, Sky Sweeper, Lawnmower, Tree Feller, Leaf Breaker, Auto Smelter, Hammer, Drops Teleporter, Instant Break |

**What makes them special:** these two carry the pickaxe, axe **and** shovel ability sets at once.

- **Hammer** — area mining: up to 5×5 on Celestigem, up to 7×7 on Eclipse Alloy (size toggled in settings).
- **Ore Miner** — vein-mines ore blocks connected to the one you break; **Ore Scanner** (Celestigem) marks nearby ores through blocks; **X-Ray** (Eclipse Alloy) replaces the scanner with a see-through ore view.
- **Tree Feller + Leaf Breaker** — fells the tree / breaks adjacent leaf blocks.
- **Sky Sweeper + Lawnmower** — clears gravity blocks above and cuts nearby grass and flowers.
- **Auto Smelter** — mined blocks drop smelted products; **Drops Teleporter** — Shift-right-click an inventory to bind it and drops teleport there; **Instant Break** (Eclipse Alloy) — breaks blocks instantly at a hardness-scaled energy cost.

Each is installed at a smithing table; Shift-right-click a held paxel to configure it and press **V** to toggle the tool. Full details: [[Pickaxes#Just Dire Things]].

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `common.items.tools.CelestigemPaxel`, `EclipseAlloyPaxel` (constructor + `registerAbility` lists), `GooTier`.

## Mystical Agriculture paxels (Agradditions and Adaptations)

Mystical Agradditions adds a **paxel** for each Mystical Agriculture tier (`mysticalagradditions:<tier>_paxel`): Inferium, Prudentium, Tertium, Imperium, Supremium, Awakened Supremium; Mystical Adaptations adds `mysticaladaptations:insanium_paxel`. They count as pickaxe, axe and shovel and share the tier values (bonus 4 / 6 / 10 / 14 / 21 / 26 / 31; durability 2000 / 2800 / 4000 / 6000 / −1 / −1 / −1; speeds 9 / 11 / 14 / 19 / 25 / 30 / 35).

**What makes them special:** `BasePaxelItem` acts as pickaxe, axe and shovel in one item, and its right-click **Use** tries the axe action first (stripping logs) and then the shovel action (paths/grass). **Supremium, Awakened Supremium and Insanium paxels have infinite durability**: the tier's `getUses()` is −1 → `maxDamage` −1 → `canBeDepleted()` false → cannot be damaged (see [[Tools#How to read a tool's stats]]). The paxel is `ITinkerable` with `TOOL`, `PICKAXE`, `SHOVEL` and `AXE` types: **1 slot** on Inferium–Supremium, **2 slots** on Awakened Supremium and Insanium. It can take **Mining AOE I–V** (3×3 → 11×11; sneak negates; V is tier 6 / Insanium only), **Pathing AOE I–IV** (3×3 → 9×9; sneaking), and the Insanium-only **Woodcutter** (tier 6, axe; fells a tree). Repair with the matching Essence Ingot.

> [!info] Sourced
> `MysticalAgradditions-1.20.1-7.0.12.jar`: `EssencePaxelItem` (TYPES `TOOL`, `PICKAXE`, `SHOVEL`, `AXE`; slots 1, or 2 for Awakened Supremium), `ModItems` paxel registrations, `ModItemTier` (Supremium/Awakened Supremium uses −1), lang/book entry for paxels; `Cucumber-1.20.1-7.0.16.jar` `BasePaxelItem`; `mysticaladaptations-1.20.1-1.0.1.jar`: `insanium_paxel`, `ModItems` (slots 2, tinkerable tier 6), `ModItemTier.INSANIUM` (uses −1), `WoodcutterAugment`.

## Allthemodium Alloy Paxel

`AlloyPaxel` is a `DiggerItem(33.0f, 5.0f, ALLOY_TIER, tag, properties)` → attack modifier **33 + 11 = 44** (tooltip 45), **9.0 attacks/s** (code figure); durability 15000, speed 10.0, harvest 5, enchant 85.

**What makes it special:** it is **indestructible** — tooltip "Indestructible", `canBeDepleted()` returns false — and it is a true multi-tool: pickaxe, axe (including log stripping), shovel (including path creation), hoe (tilling) and **shears** (it handles `IForgeShearable` entities and returns `DEFAULT_SHEARS_ACTIONS` from `canPerformAction`). Its `getDestroySpeed` multiplies the tier speed by **1.4×** on pickaxe blocks, **1.8×** on axe and shovel blocks, **1.9×** on hoe blocks and **3.0×** on glass. It is enchantable; `isCorrectToolForDrops` covers pickaxe, axe, shovel and hoe blocks at the Allthemodium tier.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ModRegistry` lambda `static$256` (`AlloyPaxel(33.0f, 5.0f, ALLOY_TIER, …)`), `ToolTiers.ALLOY_TIER`, `AlloyPaxel` (`m_41465_` false, tooltip `indestructible`, `getDestroySpeed`, `canPerformAction`, `m_6225_`, `m_6880_`).

## Actually Additions AIOTs

**AIOT** = All-In-One Tool: axe, hoe, pickaxe and shovel in one item, with sword-compatible enchantments. Durability is `tier.getUses() × 4`. Attack attributes: baseline **4.0**, speed **−2.0** (2.0 attacks/s) from the `DiggerItem` constructor.

| AIOT | Durability | Attack dmg | Tooltip |
|---|---:|---:|---:|
| Wooden AIOT | 236 | 4.0 | 5.0 |
| Stone AIOT | 524 | 5.0 | 6.0 |
| Iron AIOT | 1000 | 6.0 | 7.0 |
| Golden AIOT | 128 | 4.0 | 5.0 |
| Diamond AIOT | 6244 | 7.0 | 8.0 |
| Netherite AIOT | 8124 | 8.0 | 9.0 |

Six crystal AIOTs also exist: `actuallyadditions:paxel_crystal_{red,blue,light_blue,black,white,green}` — Restonia (red), Palis (blue), Diamatine (light blue), Void (black), Enori (white), Emeradic (green). Right-click behaves as an iron axe and then an iron hoe; sneak + right-click as an iron shovel.

> [!info] Sourced
> [[Tools and Gear]] — `AIOTItem`, `ModItems`, `booklet/ailments`/chapter text, lang names; `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`.

## Cyclic mattocks

`MattockItem(Tiers, Properties, int radius)` extends a `DiggerItem` with `(5.0f, −3.0f)` — equal parts pickaxe and shovel in a square area. Attack modifier = 5.0 + tier bonus (**My inference**), 1.0/s.

| Mattock | Item id | Vanilla tier | Area | Attack dmg | Tooltip | Durability |
|---|---|---|---|---:|---:|---:|
| Stone Mattock | `cyclic:mattock_stone` | Stone | 3×3 | 6.0 | 7.0 | 131 |
| Obsidian Mattock | `cyclic:mattock` | Diamond | 3×3 | 8.0 | 9.0 | 1561 |
| Netherite Mattock | `cyclic:mattock_nether` | Netherite | 5×3 | 9.0 | 10.0 | 2031 |

**What makes it special:** each swing breaks a square area — **3×3** on the Stone and Obsidian Mattocks, **5×3** on the Netherite Mattock — and treats dirt and stone blocks equally, so one mattock does pickaxe and shovel work at once. The tooltips read "3x3 mining; equal parts shovel and pickaxe" (Netherite: "5x3 mining; equal parts shovel and pickaxe").

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `item.equipment.MattockItem` (DiggerItem 5.0f, −3.0f), `ItemRegistry` lambdas (Tiers.STONE radius 1; Tiers.DIAMOND radius 1; Tiers.NETHERITE radius 2), lang `item.cyclic.mattock*.tooltip` and `.guide`.

## NuclearCraft spaxels

`spaxelhoe_thorium` (**Thorium Spaxel**) and `spaxelhoe_tough` (**Tough Spaxel**) use `PaxelItem` on the NuclearCraft `Tiers` enum: Thorium (harvest 7, durability 10000, speed 10.0, attack bonus 6.0, enchant 18), Tough (8, 10000, 12.0, 10.0, 22), QNP (9, 50000, 20.0, 14.0, 25). `PaxelItem.canPerformAction` exposes the pickaxe, axe and shovel actions; no other special ability.

> [!info] Sourced
> `NuclearCraft-1.20.1-1.2.40.jar`: `igentuman.nc.item.Tiers`, `PaxelItem`, item registration.

## Ender Dragon Loot Dragon Paxel

`ender_dragon_loot:dragon_paxel` — a paxel built on the Dragon tier (harvest 4, durability 2785, speed 11.0, attack bonus 5.0, enchant 20). `DragonPaxelItem` is a `TieredItem` whose tool checks cover pickaxe, axe and shovel blocks. **Special ability:** none beyond the three-tool behaviour and the flavour tooltip.

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonPaxelItem`, `DragonPaxelItem$1` (tier).

## Aether Dragon Salt Instrument

`aether_dragon:saltinstrument` — the lang tooltip says it "Can function as an axe, hoe, shovel, pickaxe, and sword". **Stats (read 25 Dec 2026):** `AetherTier(300 uses, 4.0 speed, 2.0 attack bonus, harvest 4, enchant 2)`; the item adds its own **+3.0 attack damage** (tooltip **+4.0**) and **−3.0 attack speed** (**1.0/s**). **What makes it special:** `canPerformAction` accepts the axe, hoe, shovel, pickaxe **and sword** tool-action sets, and `isCorrectToolForDrops` is true for axe, hoe, shovel and pickaxe blocks at harvest level 4; its `getDestroySpeed` returns a flat **4.0** for every block (it does not use the tier's 4.0 as a multiplier).

> [!info] Sourced
> `aether_dragon-1.4.3.jar`: `com.aetherdragon.item.SaltInstrumentItem` (`AetherTier(300, 4.0f, 2.0f, 4, 2)`, attribute modifiers +3.0 attack damage / −3.0 attack speed, `canPerformAction`, `isCorrectToolForDrops`, `getDestroySpeed` 4.0), lang `tooltip.aether_dragon.saltinstrument`.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Every paxel stat here | Primary mod files via `javap` / `unzip`; not measured in game |
| [[Tools and Gear]] | AIOT stats and behaviour | Vault note |
| [[Armor and weapon upgrades]] | Augment system | Vault note |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]

Back to [[Home]].
