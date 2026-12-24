---
type: reference
title: Drills
summary: "Powered mining tools in Project Infinity 0.1: Actually Additions drill, Industrial Foregoing Infinity Drill, PneumaticCraft Jackhammer, Mekanism Atomic Disassembler and Meka-Tool."
keywords:
  - drill
  - powered tools
  - jackhammer
  - atomic disassembler
  - meka-tool
  - infinity drill
  - FE
  - air
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - guide
  - tools
  - drill
---

# Drills

> [!abstract] In one line
> Powered mining tools in Project Infinity 0.1: Actually Additions drill, Industrial Foregoing Infinity Drill, PneumaticCraft Jackhammer, Mekanism Atomic Disassembler and Meka-Tool.

These tools do not use a `Tier` for durability; they run on FE (or air) and have upgrades, modes or modules. Tier stats for the materials they use are in [[Tools#Tier tables at a glance]]; conventions in [[Tools#How to read a tool's stats]].

## On this page

- [[#Actually Additions Drill]]
- [[#Industrial Foregoing Infinity Drill]]
- [[#PneumaticCraft Jackhammer]]
- [[#Mekanism Atomic Disassembler]]
- [[#Mekanism Meka-Tool]]
- [[#Sources]]

## Actually Additions Drill

The full upgrade table, colour variants and behaviour are in [[Tools and Gear#Drills]]. Summary:

- **Energy** 250,000 FE; **1,000 FE/t**; **100 FE per block** mined.
- **Harvest level 4** (`Tiers.NETHERITE`), **mining speed 8.0** — raised by Speed upgrades.
- **Attack**: +8 damage while charged (small bonus uncharged), attack speed +1.5.
- **5 upgrade slots**; upgrades: Speed I/II/III, Silk Touch, Fortune I/II, Area I/II, Block Placing.

> [!info] Sourced
> [[Tools and Gear#Drills]] — `ItemDrill`, `DrillUpgrade`, `DrillMode`, lang `item.actuallyadditions.drill_<colour>`.

## Industrial Foregoing Infinity Drill

`industrialforegoing:infinity_drill`, one of the seven-tier Infinity tools. Tiers: Poor, Common, Uncommon, Rare, Epic, Legendary, Artifact.

Energy storage per tier in `config/jei/blacklist.json`:

| Tier | Energy |
|---|---:|
| Common | 4,000,000 |
| Uncommon | 16,000,000 |
| Rare | 80,000,000 |
| Epic | 480,000,000 |
| Legendary | 3,360,000,000 |
| Artifact | 9,223,372,036,854,775,807 (Long.MAX_VALUE) |

From the Patchouli entries (`entries/tools/infinity_drill.json`, `infinity_tools.json`): the drill's mining area grows with its tier/charge; **Sneak + Right Click** opens the tool GUI (charge toggle, area setting); **biofuel** is more efficient; drops are teleported to the player; Shift + Right Click changes the mining area.

> [!info] Sourced
> `industrialforegoing-1.20.1-3.5.28.jar`: item registration `infinity_drill`, `assets/industrialforegoing/patchouli_books/.../entries/tools/infinity_drill.json`, `infinity_tools.json`; `config/jei/blacklist.json`.

## PneumaticCraft Jackhammer

`pneumaticcraft:jackhammer` extends `PressurizableItem` and runs on compressed air.

- **Drill bits** (`DrillBitItem$DrillBitType`): Iron bit, Compressed Iron bit, Diamond bit, Netherite bit — each unlocks more dig modes (1×1, 1×2, 1×3, 3×3, 3×3 full, vein mining).
- **Modes** are cycled through `DigMode`; `getBreakPositions` builds each mode's block list. Vein mining and a magnet harvest are among the modes.
- **Air**: `base_air_usage = 50` per block in `config/pneumaticcraft-common.toml`; `max_vein_miner_range = 10`.
- **Upgrades**: speed upgrade, volume upgrade (area grows as `2 × √U`), magnet upgrade, item life.
- Sneak + Right Click opens the setup GUI; sneak + mouse wheel cycles mode; accepts Silk Touch / Fortune books (lang upgrade help).

> [!info] Sourced
> `pneumaticcraft-repressurized-1.20.1-6.0.23.jar`: `JackHammerItem` (extends `PressurizableItem`; `getBreakPositions`, `DigMode`), `DrillBitItem$DrillBitType`, lang `pneumaticcraft.gui.tooltip.*`; `config/pneumaticcraft-common.toml` (`Jackhammer.base_air_usage` 50, `max_vein_miner_range` 10).

## Mekanism Atomic Disassembler

`mekanism:atomic_disassembler` — config `config/Mekanism/gear.toml`:

| Setting | Value |
|---|---:|
| Max energy | 1,000,000 J |
| Charge rate | 5,000 J/t |
| Energy per block | 10 J (× speed factor) |
| Energy per weapon hit | 2,000 J |
| Mining count | 128 |
| Slow mode / Fast mode | true / true |
| Vein mining | **false** (disabled in this pack) |
| Min / max damage | 4 / 20 |
| Attack speed | −2.4 (1.6/s) |

Modes: Slow, Fast, Vein Mining (off in this pack).

> [!info] Sourced
> `Mekanism-1.20.1-10.4.16.80.jar` / `MekanismTools`: `ItemAtomicDisassembler` registration; `config/Mekanism/gear.toml` `[gear.atomic_disassembler]`.

## Mekanism Meka-Tool

`mekanism:meka_tool` — the modular, fully upgraded Mekanism tool. Config `config/Mekanism/gear.toml`:

| Setting | Value |
|---|---:|
| Base energy capacity | 16,000,000 J |
| Charge rate | 100,000 J/t |
| Base efficiency | 4.0 |
| Base damage | 4 |
| Attack speed | −2.4 (1.6/s) |
| Energy per block | 10 J |
| Silk Touch | 100 J |
| Weapon hit | 2,000 J |
| Teleport | 1,000 J per 10 blocks; max reach 100 |
| Hoe / shovel / axe / shears | 10 J |
| Extended mining | true |

It takes **modules** (the same module system as the MekaSuit armour) — see [[Mekanism]] and [[Armor and weapon upgrades#Mekanism]].

> [!info] Sourced
> `config/Mekanism/gear.toml` `[gear.meka_tool]`, `mekanism:meka_tool` item; [[Mekanism]].

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars and `config/` (24 Dec 2026) | Tool ids, config numbers, mode lists | Primary pack/mod files via `javap` / `unzip`; not measured in game |
| [[Tools and Gear]] | Actually Additions drill numbers and upgrades | Vault note |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Mekanism]]

Back to [[Home]].
