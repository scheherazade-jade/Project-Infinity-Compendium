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

**What makes it special:** it has no durability — it runs on FE and stops only when the battery empties. The **5 upgrade slots** (Sneak-right-click opens the upgrade GUI) turn it into an area miner: **Area I** breaks a 3×3 plane around the block you hit, **Area II** a 5×5 plane (plus one extra block above on side faces); each broken block costs its per-block energy, and sneaking disables the area break. **Block Placing** stores a hotbar slot when you right-click the augment with it, then lets you right-click with the drill to place blocks from that slot without switching. **Silk Touch** and **Fortune** are applied temporarily while breaking (Silk Touch wins if both are installed) and **Speed I/II/III** raise mining speed from 8.0 to 16 / 24 / 33 at rising energy cost.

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

**What makes it special:** the bigger the tier, the bigger the area the drill mines in one use, and the higher tiers carry the huge energy buffers in the table. It can be charged from FE or run on **biofuel** (which it burns more efficiently than power); **Sneak + Right Click** opens its GUI to toggle charging or set the area, and **Shift + Right Click** cycles the mining area. Drops teleport back to you.

> [!info] Sourced
> `industrialforegoing-1.20.1-3.5.28.jar`: item registration `infinity_drill`, `assets/industrialforegoing/patchouli_books/.../entries/tools/infinity_drill.json`, `infinity_tools.json`; `config/jei/blacklist.json`.

## PneumaticCraft Jackhammer

`pneumaticcraft:jackhammer` extends `PressurizableItem` and runs on compressed air.

- **Drill bits** (`DrillBitItem$DrillBitType`): Iron bit, Compressed Iron bit, Diamond bit and Netherite bit. Better bits unlock more dig modes and dig faster; the Jackhammer does nothing useful without a bit installed.
- **Dig modes** (`DigMode`): **1 x 1**, **1 x 2**, **1 x 3**, **3 x 3 (cross)**, **3 x 3 (full)**, **Veinminer (ores/logs)** and **Veinminer (full)**. `getBreakPositions` builds each mode's block list; which modes you can pick depends on the bit.
- **Air**: `base_air_usage = 50` per block in `config/pneumaticcraft-common.toml`; `max_vein_miner_range = 10`.
- **Upgrades**: speed upgrade, volume upgrade (air storage grows as `2 × √U`), magnet upgrade (drops come to the mined block while vein mining), item life.
- **Sneak + Right-click** opens the setup GUI (drill bit, dig mode, enchantment book); **Sneak + Mouse Wheel** switches dig mode; a **Silk Touch** or **Fortune** enchanted book placed in the GUI applies its enchantment and can be swapped at will.

> [!info] Sourced
> `pneumaticcraft-repressurized-1.20.1-6.0.23.jar`: `JackHammerItem` (extends `PressurizableItem`; `getBreakPositions`, `DigMode`), `DrillBitItem$DrillBitType`, lang `pneumaticcraft.gui.tooltip.*` and `pneumaticcraft.message.jackhammer.mode.*`, patchouli `book/en_us/entries/tools/jackhammer.json`; `config/pneumaticcraft-common.toml` (`Jackhammer.base_air_usage` 50, `max_vein_miner_range` 10).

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

Modes: **Slow**, **Fast** and **Vein Mining** — `slowMode` and `fastMode` are on in this pack, `veinMining` is off (`gear.toml`). Mining speed comes from the mode, and each block costs `energyUsage` 10 J times the speed factor; 128 is the max vein-mining block count if it were enabled.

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

**What makes it special:** it is the module-driven step up from the Atomic Disassembler. Installed units change what it does: **Vein Mining** (ore deposits and rapid tree felling, with an Extended mode), **Blasting** (destroys nearby blocks in the target plane), **Excavation Escalation** (dig speed), **Silk Touch**, **Attack Amplification**, **Teleportation** (quick travel to nearby blocks) and **Energy** (capacity) — the same module system as the MekaSuit armour. It also performs axe, shovel, hoe and shears actions. See [[Mekanism]] and [[Armor and weapon upgrades#Mekanism]].

> [!info] Sourced
> `config/Mekanism/gear.toml` `[gear.meka_tool]`, `mekanism:meka_tool` item; `Mekanism-1.20.1-10.4.16.80.jar` `gear.mekatool.ItemMekaTool` (module constants `VEIN_MINING_UNIT`, `BLASTING_UNIT`, `EXCAVATION_ESCALATION_UNIT`, `SILK_TOUCH_UNIT`, `ATTACK_AMPLIFICATION_UNIT`, `TELEPORTATION_UNIT`, `ENERGY_UNIT`) and `assets/mekanism/lang/en_us.json` `description.mekanism.*`; [[Mekanism]].

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars and `config/` (24 Dec 2026) | Tool ids, config numbers, mode lists | Primary pack/mod files via `javap` / `unzip`; not measured in game |
| [[Tools and Gear]] | Actually Additions drill numbers and upgrades | Vault note |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Mekanism]]

Back to [[Home]].
