---
type: reference
title: Hammers and excavators
summary: "Area-digging tools in Project Infinity 0.1: Thermal Extra hammers and excavators, Redstone Arsenal, ProjectE hammers, Ex Deorum crop hammers and others."
keywords:
  - hammer
  - excavator
  - area mining
  - 3x3
  - ex deorum
  - ore hammer
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - hammer
---

# Hammers and excavators

> [!abstract] In one line
> Area-digging tools in Project Infinity 0.1: Thermal Extra hammers and excavators, Redstone Arsenal, ProjectE hammers, Ex Deorum crop hammers and others.

Conventions are on [[Tools#How to read a tool's stats]]. **Attack dmg** = `baseline + tier attack bonus`; tooltip **+1**; **Attacks/s** = `4.0 + attack-speed modifier`. Arithmetic is **My inference**. Tier rows are in [[Tools#Tier tables at a glance]].

## On this page

- [[#Thermal Extra]]
- [[#Redstone Arsenal]]
- [[#ProjectE]]
- [[#Ex Deorum hammers]]
- [[#AllTheOres ore hammers]]
- [[#Industrial Foregoing Infinity Hammer]]
- [[#Other hammers]]
- [[#Sources]]

## Thermal Extra

Every Thermal Extra metal has a **hammer** (3×3 mining) and an **excavator** (3×3 digging): `thermal_extra:<metal>_hammer` and `thermal_extra:<metal>_excavator`, for Signalum, Lumium, Enderium, Soul Infused, Twinite, Shellite, Dragonsteel, Abyssal. They use CoFH's `HammerItem` / `ExcavatorItem` classes on the `ExtraTier` tiers.

**What makes them special:** the hammer breaks a **3×3** plane of blocks around the one you mine (CoFH `AreaEffectMiningItemWrapper` radius 1) and its attacks **disable shields** (`canDisableShield` true); the excavator digs a **3×3** area (radius 1) — the area-digging counterparts of the pickaxe and shovel, one pair per metal in the same tier progression as the rest of Thermal Extra. Both have **4× the tier's durability** (`tier.getUses() × 4`), so e.g. Signalum/Lumium/Soul Infused = 7,004, Enderium = 7,844 and Twinite–Abyssal = 8,004. Attack baselines: hammer **4.0** damage / **−3.4** speed (**0.6/s**), excavator **2.0** damage / **−3.2** speed (**0.8/s**).

| Metal | Tier (harvest / durability / speed / bonus / enchant) |
|---|---|
| Signalum | 4 / 1751 / 8.5 / 3.5 / 14 |
| Lumium | 4 / 1751 / 8.5 / 3.5 / 14 |
| Enderium | 5 / 1961 / 9.5 / 4.5 / 15 |
| Soul Infused | 4 / 1751 / 8.5 / 3.5 / 14 |
| Twinite | 4 / 2001 / 10.0 / 5.0 / 16 |
| Shellite | 4 / 2001 / 10.5 / 5.5 / 16 |
| Dragonsteel | 4 / 2001 / 11.0 / 6.0 / 16 |
| Abyssal | 4 / 2001 / 11.5 / 6.5 / 16 |

The durability column above is the **tier** durability; the CoFH hammer/excavator item multiplies it by 4.

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `init.ThermalExtraTiers`, `util.ExtraTier`, `item.ToolSetObject` (registers axe, pickaxe, hoe, shovel, sword, excavator, hammer, knife, sickle per material; selects the `(Tier, Properties)` constructors of CoFH `HammerItem`/`ExcavatorItem`); `cofh_core` `HammerItem` (uses ×4, defaults 4.0 / −3.4, radius 1, `canDisableShield` true, `AreaEffectMiningItemWrapper.Type.HAMMER`) and `ExcavatorItem` (uses ×4, defaults 2.0 / −3.2, radius 1, `Type.EXCAVATOR`).

## Redstone Arsenal

| Tool | Item id | Baseline (dmg / speed) | Tier bonus | Attack dmg | Tooltip | Attacks/s | FE |
|---|---|---:|---:|---:|---:|---:|---:|
| Flux-Infused Hammer | `redstone_arsenal:flux_hammer` | 6.0 / −3.4 | 2.5 | 8.5 | 9.5 | 0.6 | 800,000 |
| Flux-Infused Excavator | `redstone_arsenal:flux_excavator` | 3.0 / −3.0 | 2.5 | 5.5 | 6.5 | 1.0 | 800,000 |

Both are FE-powered (durability 0, 10,000 FE/t transfer), with Quelled / Empowered modes. The hammer fires the `FluxHammerShockwave` entity; the excavator is the digging counterpart. **Empowered** is the state that spends FE for the flux effect (`useEnergy`), and **Quelled** turns that effect off.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `init.registries.ModItems` lambdas (`FluxHammerItem(tier, 6.0, −3.4, …)`, `FluxExcavatorItem(tier, 3.0, −3.0, …)`, 800000 / 10000), `FluxHammerItem` (shockwave), `IMultiModeFluxItem`.

## ProjectE

`PEHammer` extends `PETool` with baseline **10.0**, speed **−3.0** and the `MINEABLE_WITH_PE_HAMMER` tag; attack modifier = 10.0 + matter bonus (3.0 DM / 4.0 RM), 1.0/s. Chargeable; `getDestroySpeed` = base + chargeModifier × charge (12 / 14).

**What makes it special:** ProjectE's area hammer has no durability — it runs on its **Charge** bar, and charge adds the charge modifier (12 Dark Matter / 14 Red Matter) to its mining speed. It mines everything tagged `MINEABLE_WITH_PE_HAMMER` at harvest tier 4 (DM) or 5 (RM).

| Hammer | Attack dmg | Tooltip | Attacks/s |
|---|---:|---:|---:|
| Dark Matter Hammer | 13.0 | 14.0 | 1.0 |
| Red Matter Hammer | 14.0 | 15.0 | 1.0 |

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `PEItems` (DARK_MATTER_HAMMER, RED_MATTER_HAMMER), `gameObjs.items.tools.PEHammer` (10.0, −3.0, `MINEABLE_WITH_PE_HAMMER`), `EnumMatterType`, `ToolHelper`.

## Ex Deorum hammers

Ex Deorum's skyblock **hammers** break blocks through hammer recipes. Six tiers (`wooden_hammer`, `stone_hammer`, `golden_hammer`, `iron_hammer`, `diamond_hammer`, `netherite_hammer`) and their **compressed** variants (`compressed_*_hammer`). `HammerItem` extends `DiggerItem(1.0f, −2.8f, tier, null)` on the vanilla `Tiers`, so the stats follow the vanilla tool family; `CompressedHammerItem` extends `HammerItem`.

| Hammer | Tier | Attack dmg | Tooltip | Durability | Attacks/s |
|---|---|---:|---:|---:|---:|
| Wooden Hammer | Wood (0) | 1.0 | 2.0 | 59 | 1.2 |
| Stone Hammer | Stone (1) | 2.0 | 3.0 | 131 | 1.2 |
| Iron Hammer | Iron (2) | 3.0 | 4.0 | 250 | 1.2 |
| Golden Hammer | Gold (0) | 1.0 | 2.0 | 32 | 1.2 |
| Diamond Hammer | Diamond (3) | 4.0 | 5.0 | 1561 | 1.2 |
| Netherite Hammer | Netherite (4) | 5.0 | 6.0 | 2031 | 1.2 |

Each compressed hammer mirrors its base tier; the compressed wooden hammer is a valid furnace fuel (`getBurnTime` 200). Tags: `exdeorum:hammers`, `exdeorum:compressed_hammers`.

**What makes it special:** the Ex Deorum hammer is the skyblock grinding tool. Put it in a crafting grid with a block and the `exdeorum:hammer` recipe runs: cobblestone, diorite, granite or andesite becomes **gravel** (`hammer/gravel.json`), gravel becomes **sand** (`hammer/sand.json`), and other recipes crush basalt, deepslate, sandstone, prismarine and more. It also works as an ordinary digger.

> [!info] Sourced
> `exdeorum-1.53.jar`: `thedarkcolour.exdeorum.item.HammerItem` (extends `DiggerItem(1.0f, −2.8f, tier, null)`), `CompressedHammerItem` (`getBurnTime` 200), item registration (vanilla `Tiers`), `data/exdeorum/tags/items/hammers.json`, hammer recipes `data/exdeorum/recipes/hammer/*.json`.

## AllTheOres ore hammers

Five ore hammers: **bronze, copper, invar, iron, platinum** (`alltheores:<metal>_hammer`). `OreHammer` extends `Item` (not a digger): it is a crafting hammer that carries durability and behaves as a crafting remainder while used in hammer recipes (the tool stays in the grid and takes damage).

> [!info] Sourced
> `alltheores-*.jar`: `com.thevortex.alltheores.items.tools.OreHammer` (extends `Item`, `hasCraftingRemainingItem` / `getCraftingRemainingItem`, `damageItem`), item registration.

## Industrial Foregoing Infinity Hammer

`industrialforegoing:infinity_hammer` — one of the three Infinity tools (with the Infinity Drill and Infinity Trident). It has seven tiers — Poor, Common, Uncommon, Rare, Epic, Legendary, Artifact — and its energy storage/charge values in `config/jei/blacklist.json` are: Common 4,000,000; Uncommon 16,000,000; Rare 80,000,000; Epic 480,000,000; Legendary 3,360,000,000; Artifact 9,223,372,036,854,775,807.

Abilities from the Patchouli book (`entries/tools/infinity_hammer.json`): area-of-effect mining, **Beheading** that improves per tier, and right-clicking the ground to shatter a cone of blocks.

> [!info] Sourced
> `industrialforegoing-1.20.1-3.5.28.jar` (or the local file name): `infinity_hammer` registration, `assets/industrialforegoing/patchouli_books/industrial_foregoing/en_us/entries/tools/infinity_hammer.json`; `config/jei/blacklist.json` (energy per tier).

## Other hammers

| Item | Mod | Note |
|---|---|---|
| Hulk Hammer | Mutant Monsters | `mutantmonsters:hulk_hammer` — right-click on the top face of a block sends a **seismic wave** in the direction you face (up to 8 blocks; 25-tick cooldown, 1 durability). Breaking a block costs 2 durability and hits cost 1. It is a weapon/tool item, not a pickaxe, axe or shovel. |
| Stygian Hammer | Woot Revived | `woot_revived:stygian_hammer` — a **crafting hammer**: it extends `Item` (not a miner) and returns itself as a crafting remainder (`hasCraftingRemainingItem` / `getCraftingRemainingItem`), so it stays in the grid as a reusable tool. |
| Framed Hammer | FramedBlocks | `framedblocks:framed_hammer` — building/camo tool; hitting a FramedBlocks prism with it toggles the prism offset (lang message). |

> [!info] Sourced
> Local instance lang files (`mutantmonsters`, `woot_revived`, `framedblocks`).

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Tiers, constructors, abilities | Primary mod files via `javap` / `unzip`; not measured in game |
| `config/jei/blacklist.json` | Industrial Foregoing Infinity tool energy tiers | Pack/mod config |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]

Back to [[Home]].
