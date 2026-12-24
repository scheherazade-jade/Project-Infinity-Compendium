---
type: reference
title: Hoes
summary: "Every hoe in Project Infinity 0.1 by mod: tiers, attack stats and any special abilities."
keywords:
  - hoe
  - hoes
  - farming
  - tilling
  - farm
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - guide
  - tools
  - hoe
---

# Hoes

> [!abstract] In one line
> Every hoe in Project Infinity 0.1 by mod: tiers, attack stats and any special abilities.

Conventions are on [[Tools#How to read a tool's stats]]. **Attack dmg** is the attribute modifier (`baseline + tier attack bonus`), the tooltip is **+1**, and **Attacks/s** = `4.0 + attack-speed modifier`. Tier rows are in [[Tools#Tier tables at a glance]]. Arithmetic from a baseline is **My inference**.

## On this page

- [[#Minecraft (vanilla)]]
- [[#Advanced Netherite]]
- [[#AE2]]
- [[#Allthemodium]]
- [[#Cyclic]]
- [[#Ender Dragon Loot and ifeu]]
- [[#Just Dire Things]]
- [[#Mekanism Tools]]
- [[#Mystical Agriculture and Mystical Adaptations]]
- [[#NeoECOAE]]
- [[#ProjectE]]
- [[#Re-Avaritia]]
- [[#Redstone Arsenal]]
- [[#Thermal Extra]]
- [[#Twilight Forest, Cataclysm, Botania and Blood Magic]]
- [[#Sources]]

## Minecraft (vanilla)

Each vanilla hoe passes its own damage baseline so that the tier bonus cancels it: the attack modifier is 0 for every hoe (tooltip **1**).

| Hoe | Baseline (dmg / speed) | Attack dmg | Tooltip | Attacks/s | Durability | Mining speed |
|---|---|---:|---:|---:|---:|---:|
| Wooden Hoe | 0.0 / −3.0 | 0 | 1 | 1.0 | 59 | 2.0 |
| Stone Hoe | −1.0 / −2.0 | 0 | 1 | 2.0 | 131 | 4.0 |
| Iron Hoe | −2.0 / −1.0 | 0 | 1 | 3.0 | 250 | 6.0 |
| Diamond Hoe | −3.0 / 0.0 | 0 | 1 | 4.0 | 1561 | 8.0 |
| Golden Hoe | 0.0 / −3.0 | 0 | 1 | 1.0 | 32 | 12.0 |
| Netherite Hoe | −4.0 / 0.0 | 0 | 1 | 4.0 | 2031 | 9.0 |

## Advanced Netherite

Hoe baselines: Netherite-Iron −4, Netherite-Gold −4, Netherite-Emerald −5, Netherite-Diamond −5; speed modifier 0.0; bonuses 4/4/5/5 → attack modifier 0 for all four (tooltip 1), **4.0 attacks/s**. Extra crop drops: `additional_drops.enableAdditionalCropDrops` is true in `config/advancednetherite-common.toml`.

| Hoe | Durability | Enchant | Mining speed (×factor) |
|---|---:|---:|---:|
| Netherite-Iron Hoe | 2281 | 15 | 1.0 × 12 |
| Netherite-Gold Hoe | 2313 | 25 | 1.0 × 20 |
| Netherite-Emerald Hoe | 2651 | 20 | 1.0 × 29 |
| Netherite-Diamond Hoe | 3092 | 15 | 1.0 × 39 |

> [!info] Sourced
> `advancednetherite-forge-2.1.3-1.20.1.jar`: `ModItems` (`AdvancedHoeItem(tier, −4/−4/−5/−5, 0.0)`), `ModToolTiers`, `Config$ToolProperties`, lang `tooltip.advancednetherite.hoe.additional_crop_drops`; `config/advancednetherite-common.toml`.

## AE2

Quartz Hoe and Fluix Hoe: `HoeItem(tier, −2, −1.0)` → 3.0/s. Quartz tier bonus 2.0 → modifier 0 (tooltip 1); Fluix bonus 2.4 → modifier 0.4 (tooltip 1.4).

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar`: `QuartzHoeItem`, `FluixHoeItem` (HoeItem(tier, −2, −1.0)).

## Allthemodium

All tiers: harvest 5, durability 15000, speed 10.0, bonus 11.0, enchant 85.

| Hoe | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---:|---:|---:|---:|
| Allthemodium Hoe | 0 | 11 | 12 | 5.5 |
| Vibranium Hoe | 1 | 12 | 13 | 5.5 |
| Unobtainium Hoe | 2 | 13 | 14 | 5.5 |

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ToolTiers`, `ModRegistry` hoe lambdas (Allthemodium 0/1.5, Vibranium 1/1.5, Unobtainium 2/1.5).

## Cyclic

`HoeItem(tier, −4, 0.0)` for every Cyclic material (4.0 attacks/s). Attack modifier = −4 + tier bonus (**My inference**).

| Hoe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Netherbrick Hoe | 1.0 | −3.0 | −2.0 | 141 | 9.0 |
| Sandstone Hoe | 0.5 | −3.5 | −2.5 | 151 | 3.0 |
| Copper Hoe | 1.5 | −2.5 | −1.5 | 190 | 5.0 |
| Amethyst Hoe | 2.1 | −1.9 | −0.9 | 255 | 6.2 |
| Emerald Hoe | 4.5 | 0.5 | 1.5 | 1593 | 16.0 |
| Crystal Hoe | 10.5 | 6.5 | 7.5 | 6244 | 32.0 |

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `ItemRegistry` hoe lambdas (`HoeItem(ToolMats.X, −4, 0.0)`), `MaterialRegistry$ToolMats`.

## Ender Dragon Loot and ifeu

| Hoe | Tier | Baseline | Attack dmg | Tooltip | Attacks/s |
|---|---|---:|---:|---:|---:|
| Dragon Hoe | Dragon (4/2785/11.0/5.0/20) | 0 / −2.8 | 5 | 6 | 1.2 |
| Dragon Star Hoe | Dragon Star (5/4096/18.0/7.0/25) | −4 / 0.0 | 3 | 4 | 4.0 |

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonHoeItem` (`HoeItem(tier, 0, −2.8)`); `ifeu-1.20.1-2.5.000.jar`: `IFEUTiers.DRAGON_STAR`, `IFEUContents` lambda `static$13` (`HoeItem(tier, −4, 0.0)`).

## Just Dire Things

`BaseHoe` constructor: baseline −2, speed −1.0 → attack modifier = −2 + bonus, **3.0/s**.

| Hoe | Attack dmg | Tooltip | Durability | Abilities (registered) |
|---|---:|---:|---:|---|
| Ferricore Hoe | 0.5 | 1.5 | 500 | — |
| Blazegold Hoe | 1.0 | 2.0 | 1440 | Lava Repair, Hammer |
| Celestigem Hoe | 2.0 | 3.0 | 1561 | Drops Teleporter, Hammer |
| Eclipse Alloy Hoe | 3.0 | 4.0 | 2561 | Drops Teleporter, Hammer |

**What the abilities do.** Installed in a smithing table; Shift-right-click a held hoe to configure it. **Hammer** breaks an area around the block you mine (3×3 → 7×7 by tier); **Drops Teleporter** (bind an inventory with Shift-right-click) sends drops there; **Lava Repair** repairs the hoe if dropped in lava. See [[Pickaxes#Just Dire Things]].

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `FerricoreHoe` (BaseHoe(GooTier, −2, −1.0); no ability calls), `BlazegoldHoe`, `CelestigemHoe`, `EclipseAlloyHoe` (`registerAbility` HAMMER / DROPTELEPORT / LAVAREPAIR), lang `justdirethings.*.detailtext`, patchouli `entries/upgrade_{hammer,dropteleport,lavarepair}.json`.

## Mekanism Tools

`getHoeDamage()` returns **−attackDamageBonus** and `getHoeAtkSpeed()` returns **bonus − 3.0**; with the tier bonus re-added the modifier is 0 (tooltip 1) and attacks/s = 1 + bonus (**My inference**).

| Hoe | Bonus | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---:|---:|---:|---:|---:|
| Bronze Hoe | 2.0 | 0 | 1 | 3.0 | 375 |
| Lapis Lazuli Hoe | 1.0 | 0 | 1 | 2.0 | 128 |
| Osmium Hoe | 4.0 | 0 | 1 | 5.0 | 1024 |
| Refined Glowstone Hoe | 2.0 | 0 | 1 | 3.0 | 384 |
| Refined Obsidian Hoe | 8.0 | 0 | 1 | 9.0 | 4096 |
| Steel Hoe | 3.0 | 0 | 1 | 4.0 | 500 |

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `BaseMekanismMaterial` (`getHoeDamage()`, `getHoeAtkSpeed()`), material defaults, `ItemMekanismHoe`.

## Mystical Agriculture and Mystical Adaptations

Cucumber `BaseHoeItem(tier)` is `HoeItem(tier, −1, −2.0)` → 2.0/s; modifier = −1 + bonus.

| Hoe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Inferium Hoe | 4.0 | 3.0 | 4.0 | 2000 | 9.0 |
| Prudentium Hoe | 6.0 | 5.0 | 6.0 | 2800 | 11.0 |
| Tertium Hoe | 10.0 | 9.0 | 10.0 | 4000 | 14.0 |
| Imperium Hoe | 14.0 | 13.0 | 14.0 | 6000 | 19.0 |
| Supremium Hoe | 21.0 | 20.0 | 21.0 | unbreakable* | 25.0 |
| Awakened Supremium Hoe | 26.0 | 25.0 | 26.0 | unbreakable* | 30.0 |
| Insanium Hoe | 31.0 | 30.0 | 31.0 | unbreakable* | 35.0 |

\*uses −1. Each Essence hoe has one augment slot; the **Tilling AOE** augments widen the farmland area it creates (up to 9×9; sneak while using it negates the area) — see [[Armor and weapon upgrades#Mystical Agriculture and Mystical Adaptations]].

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `ModItemTier`, `EssenceHoeItem`, guide text `book.mysticalagriculture.entry.tilling_aoe_augment`; `Cucumber-1.20.1-7.0.16.jar` `BaseHoeItem` (HoeItem(tier, −1, −2.0)); `mysticaladaptations-1.20.1-1.0.1.jar` `ModItemTier.INSANIUM`.

## NeoECOAE

`HoeItem(tier, 0, −3.0)` → 1.0/s; attack modifier = bonus.

| Hoe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Aluminum Hoe | 2.0 | 2 | 3 | 250 | 6.0 |
| Aluminum Alloy Hoe | 2.0 | 2 | 3 | 500 | 6.0 |
| Tungsten Hoe | 3.0 | 3 | 4 | 1700 | 8.0 |
| Black Tungsten Alloy Hoe | 4.0 | 4 | 5 | 2500 | 9.9 |

> [!info] Sourced
> `neoecoae-20.5.10.jar`: `NEToolTier`, `NEItems` hoe lambdas.

## ProjectE

`PEHoe`: `HoeItem(matter, (int) −matter.getAttackDamageBonus(), matter.getMatterTier())` → attack modifier 0 (tooltip 1); attack-speed modifier = matter tier (Dark Matter 0, Red Matter 1) → **4.0 / 5.0 attacks/s**. Chargeable; durability 0.

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `PEHoe` constructor, `EnumMatterType` (`getMatterTier()` returns `ordinal()`), `ToolHelper`.

## Re-Avaritia

| Hoe | Item id | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---|---:|---:|---:|---:|
| Soul Hoe (Blaze) | `avaritia:blaze_hoe` | −10 / +10.0 | 15 | 16 | 14.0 |
| Crystal Hoe | `avaritia:crystal_hoe` | 0 / −25.0 | 50 | 51 | −21.0 |
| Eternal Fertility (`infinity_hoe`) | `avaritia:infinity_hoe` | −50 / 0.0 | 50 | 51 | 4.0 |

The Infinity Hoe is **Eternal Fertility** (`ISwitchable`, `IUndamageable`).

**What makes them special:**

- **Eternal Fertility** (`infinity_hoe`) — right-click toggles its **Range** mode (lang `tooltip.avaritia.tool.infinity_hoe_sow`); switchable (`ISwitchable`) and indestructible (`IUndamageable`). Description: "Earth Resurrection!"
- **Soul Hoe** (Blaze) — description "Power of soul, all things grow."
- **Crystal Hoe** — description "One swing, life blooms; another, time flows."

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar`: `ModToolTiers`; `BlazeHoeItem`, `CrystalHoeItem`, `InfinityHoeItem` constructors; lang `infinity_hoe`, `tooltip.avaritia.*`.

## Redstone Arsenal

**Flux Hoe** (`redstone_arsenal:flux_hoe`): `FluxHoeItem(tier, 2.5?, …, 800000, 10000)` — constructor passes −3 (damage baseline) to `HoeItemCoFH`; durability 0 (FE tool), 800,000 FE buffer, 10,000 FE/t; Quelled / Empowered modes.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems` flux_hoe registration, `FluxHoeItem` (`IMultiModeFluxItem`), lang `info.redstone_arsenal.mode.0/1`.

## Thermal Extra

Hoe for each of the eight metals (`thermal_extra:<metal>_hoe`), on the `ExtraTier` tiers (Signalum 4/1751/8.5/3.5/14; Lumium same; Enderium 5/1961/9.5/4.5/15; Soul Infused 4/1751/8.5/3.5/14; Twinite 4/2001/10.0/5.0/16; Shellite 4/2001/10.5/5.5/16; Dragonsteel 4/2001/11.0/6.0/16; Abyssal 4/2001/11.5/6.5/16). Built from CoFH's `HoeItemCoFH`; exact baseline not re-read.

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `ThermalExtraTiers`, `ToolSetObject` hoe registration.

## Twilight Forest, Cataclysm, Botania and Blood Magic

- **Twilight Forest**: Ironwood Hoe, Steeleaf Hoe (Ironwood and Steeleaf tiers).
- **Cataclysm**: Black Steel Hoe (`cataclysm:black_steel_hoe`), Black Steel tier.
- **Botania**: Manasteel Hoe (`botania:manasteel_hoe`) has no special ability; Elementium Hoe (`botania:elementium_hoe`) instantly moistens the farmland it tills, with or without water nearby.
- **Blood Magic**: no hoe; its farming-style tool is the **Sentient Scythe** → [[Sickles and scythes]].

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar` item registry; `L_Enders_Cataclysm-3.31.jar` `Tooltier`; `Botania-1.20.1-456-FORGE.jar` registration and lexicon `entries/tools/elf_gear.json` + lang `botania.page.elfGear7b`; [[Sentient tools]].

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Tier values, constructor baselines, abilities | Primary mod files via `javap` / `unzip`; not measured in game |
| `net.minecraft.world.item.Items`, `HoeItem`, `DiggerItem`, `Tiers` | Vanilla figures | Primary decompiled game classes |
| `config/advancednetherite-common.toml`, `config/cyclic.toml`, `config/brandon3055/DraconicEvolution.cfg` | Pack config readings | Primary pack files |
| [[Armor and weapon upgrades]], [[Mana spending tools]] | Upgrade chains and Botania mana rules | Vault notes |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Armor and weapon upgrades]]

Back to [[Home]].
