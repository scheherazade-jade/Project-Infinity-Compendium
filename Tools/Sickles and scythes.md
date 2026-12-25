---
type: reference
title: Sickles and scythes
summary: "Harvest tools in Project Infinity 0.1: Mystical Agriculture scythes and sickles, Thermal Extra sickles, the Flux Sickle, the Sentient Scythe and Cyclic's specialty scythes."
keywords:
  - sickle
  - scythe
  - harvest
  - farming
  - reaper
  - area harvest
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - sickle
---

# Sickles and scythes

> [!abstract] In one line
> Harvest tools in Project Infinity 0.1: Mystical Agriculture scythes and sickles, Thermal Extra sickles, the Flux Sickle, the Sentient Scythe and Cyclic's specialty scythes.

Conventions are on [[Tools#How to read a tool's stats]]. **Attack dmg** = `baseline + tier attack bonus`; tooltip **+1**; **Attacks/s** = `4.0 + attack-speed modifier`. Arithmetic is **My inference**. Tier rows are in [[Tools#Tier tables at a glance]].

## On this page

- [[#Mystical Agriculture scythes and sickles]]
- [[#Mystical Adaptations]]
- [[#Thermal Extra]]
- [[#Redstone Arsenal Flux Sickle]]
- [[#Blood Magic Sentient Scythe]]
- [[#Cyclic scythes]]
- [[#Sources]]

## Mystical Agriculture scythes and sickles

Each tier has a **scythe** and a **sickle** (`mysticalagriculture:<tier>_scythe` / `<tier>_sickle`); two diamond tools also exist (`diamond_scythe`, `diamond_sickle`).

- `BaseScytheItem` extends `SwordItem` with baseline **4.0**, speed **−2.8** (1.2/s) and a range field.
- `BaseSickleItem` extends `DiggerItem` with baseline **4.0**, speed **−3.0** (1.0/s), the `MINEABLE_WITH_SICKLE` tag and a range field.
- Registered **ranges**: Inferium 3, Prudentium 4, Tertium 5, Imperium 6, Supremium 7, Awakened Supremium 8.
- Attack modifier = 4.0 + tier bonus.

**What makes them special:** the scythe and sickle are area harvesters. Each has a **range** — 3 at Inferium rising to 8 at Awakened Supremium and 9 at Insanium — and higher tiers have a greater area of effect. Using the scythe (right-click) or sickle on a crop harvests every fully grown crop in the area around it; the scythe leaves the crops in the ground, and it is also a sword-shaped weapon with an increased attack AOE (1.2/s, a `SwordItem`). The sickle is the digger-shaped one (1.0/s). Augments do not change the sweep: no augment in the pack targets SICKLE or SCYTHE (slots and evidence are under the table). The area is shown by the `ModTooltips.TOOL_AREA` tooltip.

| Scythe / Sickle | Tier | Bonus | Attack dmg | Tooltip | Scythe attacks/s | Sickle attacks/s | Range |
|---|---|---:|---:|---:|---:|---:|---:|
| Inferium | 2000 dur / 9.0 speed / harvest 3 | 4.0 | 8.0 | 9.0 | 1.2 | 1.0 | 3 |
| Prudentium | 2800 / 11.0 / 3 | 6.0 | 10.0 | 11.0 | 1.2 | 1.0 | 4 |
| Tertium | 4000 / 14.0 / 4 | 10.0 | 14.0 | 15.0 | 1.2 | 1.0 | 5 |
| Imperium | 6000 / 19.0 / 4 | 14.0 | 18.0 | 19.0 | 1.2 | 1.0 | 6 |
| Supremium | −1 / 25.0 / 5 | 21.0 | 25.0 | 26.0 | 1.2 | 1.0 | 7 |
| Awakened Supremium | −1 / 30.0 / 5 | 26.0 | 30.0 | 31.0 | 1.2 | 1.0 | 8 |

The Supremium, Awakened Supremium and Insanium rows have tier uses **−1** → `maxDamage` −1 → `canBeDepleted()` false: those scythes and sickles have **infinite durability** and cannot be damaged (see [[Tools#How to read a tool's stats]]). **Sourced** — the same −1 tier value and vanilla checks as the other Essence tools.

**Augment slots.** Scythes and sickles implement `ITinkerable` and accept the `TOOL`/`WEAPON`/`SICKLE` or `SCYTHE` augment types, with **1 slot** on Inferium–Supremium and **2 slots** on Awakened Supremium and Insanium; however no augment in Mystical Agriculture or Mystical Adaptations targets `SICKLE` or `SCYTHE` (the AOE augments are pickaxe/axe/shovel, hoe- and sword-only), so the sweep is fixed by the item's built-in range. `ModTooltips.TOOL_AREA` shows that range. The scythe's right-click harvests every fully grown crop in the range and leaves the crops in the ground; the sickle is the digger-shaped version.

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `lib.ModItemTier` (SUPREMIUM/AWAKENED_SUPREMIUM uses −1), `common.items.tools.EssenceScytheItem` / `EssenceSickleItem` (TYPES include `SICKLE`/`SCYTHE`), `ModItems` scythe/sickle registrations (range 3–8; slots 1, or 2 for Awakened Supremium), lang `item.mysticalagriculture.*_scythe`; `Cucumber-1.20.1-7.0.16.jar`: `BaseScytheItem` (extends `SwordItem`, 4.0 / −2.8, `attackDamage` 4.0), `BaseSickleItem` (extends `DiggerItem`, 4.0 / −3.0, `ModTags.MINEABLE_WITH_SICKLE`), `ITinkerable`, guide text `book.mysticalagriculture.entry.{scythes,sickles}`; augment type lists from every `com/blakebr0/mysticalagriculture/augment/*` class and Mystical Adaptations `ModAugments`.

## Mystical Adaptations

Adds **Insanium Sickle** and **Insanium Scythe** (`mysticaladaptations:insanium_sickle`, `insanium_scythe`) on the Insanium tier (harvest 6, uses −1, speed 35.0, attack bonus 30.0, enchant 24) → attack modifier 4.0 + 30.0 = 34.0 (tooltip 35.0). Same 1.2 / 1.0 attacks/s as the base classes, **range 9**, tinkerable tier 6 with **2 augment slots**, and **infinite durability** (uses −1 → `maxDamage` −1 → cannot be damaged).

> [!info] Sourced
> `mysticaladaptations-1.20.1-1.0.1.jar`: `ModItemTier.INSANIUM`, `ModItems$12`/`ModItems$13` (sickle/scythe: range 9, tinkerable tier 6, 2 slots), item registration, item lang.

## Thermal Extra

One **sickle** per metal: `thermal_extra:<metal>_sickle` for Signalum, Lumium, Enderium, Soul Infused, Twinite, Shellite, Dragonsteel, Abyssal, on the `ExtraTier` tiers (values in [[Tools#Tier tables at a glance]]). Built from CoFH's `SickleItem` class (the `(Tier, Properties)` constructor).

**What makes it special:** a CoFH **area sickle** — `AreaEffectMiningItemWrapper` type `SICKLE` with `radius` 2 and `height` 0 (a 5×5 harvest area around the block), working on the `cofh:MINEABLE_WITH_SICKLE` tag. It has **4× the tier's durability** (`tier.getUses() × 4`; e.g. Signalum = 7,004) and a baseline of **2.5** attack damage / **−2.6** speed (**1.4/s**).

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `ToolSetObject` (`SickleItem(Tier, Properties)`), `ThermalExtraTiers`, `ExtraTier`; `cofh_core` `SickleItem` (uses ×4, defaults 2.5 / −2.6, radius 2, `AreaEffectMiningItemWrapper.Type.SICKLE`).

## Redstone Arsenal Flux Sickle

**Flux-Infused Sickle** (`redstone_arsenal:flux_sickle`): `FluxSickleItem(tier, 3.5, −2.6, …)` → attack modifier 3.5 + 2.5 = **6.0** (tooltip 7.0), **1.4/s**; durability 0 (FE: 800,000 buffer, 10,000 FE/t); Quelled / Empowered modes; sweeps a hit box on left-click. **Empowered** is the state that spends FE for the sweep; **Quelled** turns it off.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems` lambda (`FluxSickleItem(tier, 3.5, −2.6, …)`), `FluxSickleItem` (`IMultiModeFluxItem`, sweep hit box).

## Blood Magic Sentient Scythe

`bloodmagic:soulscythe` — the will-attuned **Sentient Scythe** (made from an iron hoe): attack modifier **4 + will bonus**, attack speed −3.0 inactive or −2.9 active, durability 520. It attunes to one Demon Will aspect carried in your inventory for a **level 1–7** bonus (right-click or your first hit recalculates; right-clicking in air also acts as a hoe without tilling), adds the cached **+1…+6 mining bonus** on hoe blocks, and drops Monster Souls of its aspect on kills; the aspect riders apply as on the sword. Full tables are on [[Sentient tools]].

> [!info] Sourced
> [[Sentient tools]] — `ItemSentientScythe.java`.

## Cyclic scythes

Four utility scythes with data-tag-driven areas (no tier; `ScytheHarvestItem`, `ScytheForageItem`, `ScytheLeavesItem`, `ScytheBrushItem`, each with a configurable `RADIUS`):

| Item | Name | Guide text |
|---|---|---|
| `cyclic:scythe_harvest` | Garden Scythe | "Harvest the area on use. Sneak to harvest a smaller area. Uses the same logic as the Harvester block." |
| `cyclic:scythe_forage` | Scythe of Foraging | "Forage growing resources, using: minecraft:flowers, minecraft:corals, forge:mushrooms, forge:vines, forge:cactus, forge:crop_blocks" |
| `cyclic:scythe_leaves` | Tree Scythe | "Harvests all nearby leaves on use, using the minecraft:leaves block data tag" |
| `cyclic:scythe_brush` | Brush Scythe | "Harvest weeds based on data tag." |

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `item.equipment.ScytheHarvestItem` / `ScytheForageItem` / `ScytheLeavesItem` / `ScytheBrushItem` (static `RADIUS` config), lang `item.cyclic.scythe_*.guide`.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Tiers, baselines, ranges, guides | Primary mod files via `javap` / `unzip`; not measured in game |
| [[Sentient tools]], [[Armor and weapon upgrades]] | Blood Magic table, augment system | Vault notes |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]

Back to [[Home]].
