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
verified: 2026-12-24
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

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `mekanism.tools.common.material.BaseMekanismMaterial` (`getPaxelDamage()` = `getAxeDamage() + 1`, `getPaxelMaxUses()` = `2 * getUses()`, `getPaxelEfficiency()` = `getSpeed()`, `getPaxelEnchantability()`), `material.VanillaPaxelMaterial`, `material.impl.vanilla.{Wood,Stone,Iron,Gold,Diamond,Netherite}PaxelMaterialDefaults` (`getPaxelDamage` returns 7 / 8 / 7 / 7 / 6 / 6), `mekanism.tools.common.item.ItemMekanismPaxel`.

## Just Dire Things paxels

`Celestigem Paxel` and `Eclipse Alloy Paxel` extend `BasePickaxe` with baseline **1 / −2.8** (1.2/s) and the full pickaxe + axe + shovel ability set.

| Paxel | Tier bonus | Attack dmg | Tooltip | Durability | Abilities |
|---|---:|---:|---:|---:|---|
| Celestigem Paxel | 4.0 | 5.0 | 6.0 | 1561 | Ore Scanner, Ore Miner, Sky Sweeper, Lawnmower, Tree Feller, Leaf Breaker, Auto Smelter, Hammer, Drops Teleporter |
| Eclipse Alloy Paxel | 5.0 | 6.0 | 7.0 | 2561 | X-Ray, Ore Miner, Sky Sweeper, Lawnmower, Tree Feller, Leaf Breaker, Auto Smelter, Hammer, Drops Teleporter, Instant Break |

**What makes them special:** these two carry the pickaxe, axe **and** shovel ability sets at once — Hammer (5×5 on Celestigem, 7×7 on Eclipse Alloy), Tree Feller + Leaf Breaker, Sky Sweeper + Lawnmower, Ore Miner (+ X-Ray on Eclipse Alloy), Auto Smelter, Drops Teleporter and Instant Break. See [[Pickaxes#Just Dire Things]] for what each ability does.

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `common.items.tools.CelestigemPaxel`, `EclipseAlloyPaxel` (constructor + `registerAbility` lists), `GooTier`.

## Mystical Agriculture paxels (Agradditions and Adaptations)

Mystical Agradditions adds a **paxel** for each Mystical Agriculture tier (`mysticalagradditions:<tier>_paxel`): Inferium, Prudentium, Tertium, Imperium, Supremium, Awakened Supremium; Mystical Adaptations adds `mysticaladaptations:insanium_paxel`. They count as pickaxe, axe and shovel and share the tier values (bonus 4 / 6 / 10 / 14 / 21 / 26 / 31; durability 2000 / 2800 / 4000 / 6000 / −1 / −1 / −1; speeds 9 / 11 / 14 / 19 / 25 / 30 / 35). Augmentable at the Tinkering Table — [[Armor and weapon upgrades#Mystical Agriculture and Mystical Adaptations]].

> [!info] Sourced
> `MysticalAgradditions-1.20.1-7.0.12.jar`: lang/book entry for paxels, six paxel item models; `mysticaladaptations-1.20.1-1.0.1.jar`: `insanium_paxel`; tier values from each jar's `ModItemTier`.

## Allthemodium Alloy Paxel

`AlloyPaxel` is a `DiggerItem(33.0f, 5.0f, ALLOY_TIER, tag, properties)` → attack modifier **33 + 11 = 44** (tooltip 45), **9.0 attacks/s** (code figure); durability 15000, speed 10.0, harvest 5, enchant 85.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ModRegistry` lambda `static$256` (`AlloyPaxel(33.0f, 5.0f, ALLOY_TIER, …)`), `ToolTiers.ALLOY_TIER`.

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

`spaxelhoe_thorium` (**Thorium Spaxel**) and `spaxelhoe_tough` (**Tough Spaxel**) use `PaxelItem` on the NuclearCraft `Tiers` enum: Thorium (harvest 7, durability 10000, speed 10.0, attack bonus 6.0, enchant 18), Tough (8, 10000, 12.0, 10.0, 22), QNP (9, 50000, 20.0, 14.0, 25).

> [!info] Sourced
> `NuclearCraft-1.20.1-1.2.40.jar`: `igentuman.nc.item.Tiers`, `PaxelItem`, item registration.

## Ender Dragon Loot Dragon Paxel

`ender_dragon_loot:dragon_paxel` — a paxel built on the Dragon tier (harvest 4, durability 2785, speed 11.0, attack bonus 5.0, enchant 20). `DragonPaxelItem` is a `TieredItem` whose tool checks cover pickaxe, axe and shovel blocks.

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonPaxelItem`, `DragonPaxelItem$1` (tier).

## Aether Dragon Salt Instrument

`aether_dragon:saltinstrument` — the lang tooltip says it "Can function as an axe, hoe, shovel, pickaxe, and sword". Stats were not read from its class.

> [!info] Sourced
> `aether_dragon-1.4.3.jar` lang `tooltip.aether_dragon.saltinstrument`; item registration.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Every paxel stat here | Primary mod files via `javap` / `unzip`; not measured in game |
| [[Tools and Gear]] | AIOT stats and behaviour | Vault note |
| [[Armor and weapon upgrades]] | Augment system | Vault note |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]

Back to [[Home]].
