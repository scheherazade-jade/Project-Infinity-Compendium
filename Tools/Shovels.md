---
type: reference
title: Shovels
summary: "Every shovel in Project Infinity 0.1 by mod: durability, mining speed, attack stats and special abilities."
keywords:
  - shovel
  - shovels
  - spade
  - digging
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - shovel
---

# Shovels

> [!abstract] In one line
> Every shovel in Project Infinity 0.1 by mod: durability, mining speed, attack stats and special abilities.

Conventions are on [[Tools#How to read a tool's stats]]. **Attack dmg** is the attribute modifier (`baseline + tier attack bonus`); the tooltip is **+1**; **Attacks/s** = `4.0 + attack-speed modifier` (vanilla shovel −3.0 → **1.0/s**). Tier rows (durability, speed, bonus, harvest, enchant) are in [[Tools#Tier tables at a glance]]. Arithmetic from a baseline is **My inference**.

## On this page

- [[#Minecraft (vanilla)]]
- [[#Advanced Netherite]]
- [[#AE2]]
- [[#Allthemodium]]
- [[#ArmorPlus]]
- [[#Blood Magic]]
- [[#Botania]]
- [[#Cyclic]]
- [[#Draconic Evolution]]
- [[#Ender Dragon Loot and ifeu]]
- [[#Just Dire Things]]
- [[#Mekanism Tools]]
- [[#Mystical Agriculture and Mystical Adaptations]]
- [[#NeoECOAE]]
- [[#ProjectE]]
- [[#Re-Avaritia]]
- [[#Redstone Arsenal]]
- [[#Thermal Extra]]
- [[#Twilight Forest and Cataclysm]]
- [[#Sources]]

## Minecraft (vanilla)

Baseline **1.5**, speed modifier **−3.0**.

| Shovel | Attack dmg | Tooltip | Durability | Mining speed | Harvest | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Wooden Shovel | 1.5 | 2.5 | 59 | 2.0 | 0 | 15 |
| Stone Shovel | 2.5 | 3.5 | 131 | 4.0 | 1 | 5 |
| Iron Shovel | 3.5 | 4.5 | 250 | 6.0 | 2 | 14 |
| Diamond Shovel | 4.5 | 5.5 | 1561 | 8.0 | 3 | 10 |
| Golden Shovel | 1.5 | 2.5 | 32 | 12.0 | 0 | 22 |
| Netherite Shovel | 5.5 | 6.5 | 2031 | 9.0 | 4 | 15 |

All attack at **1.0/s**. No vanilla shovel has a special ability.

## Advanced Netherite

Shovel baselines: Netherite-Iron 1.5, Netherite-Gold 1.5, Netherite-Emerald 1.0, Netherite-Diamond 1.0; speed **−3.0**; bonuses 4/4/5/5. Mining speed = 1.0 × the tier's config multiplier.

| Shovel | Attack dmg | Tooltip | Mining speed (×factor) | Durability | Enchant |
|---|---:|---:|---:|---:|---:|
| Netherite-Iron Shovel | 5.5 | 6.5 | 1.0 × 12 | 2281 | 15 |
| Netherite-Gold Shovel | 5.5 | 6.5 | 1.0 × 20 | 2313 | 25 |
| Netherite-Emerald Shovel | 6.0 | 7.0 | 1.0 × 29 | 2651 | 20 |
| Netherite-Diamond Shovel | 6.0 | 7.0 | 1.0 × 39 | 3092 | 15 |

**Special ability:** none — there is no shovel perk; `config/advancednetherite-common.toml` defines additional drops only for pickaxes (ore), hoes (crops) and swords (mobs).

> [!info] Sourced
> `advancednetherite-forge-2.1.3-1.20.1.jar`: `ModItems` shovel registrations (`AdvancedShovelItem`), `ModToolTiers`, `Config$ToolProperties` (12/20/29/39).

## AE2

Quartz spades use the Iron tier; Fluix (×3 uses, ×1.2 speed and bonus). Baseline 1.5 / −3.0.

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Certus Quartz Spade | 2.0 | 3.5 | 4.5 | 250 | 6.0 |
| Nether Quartz Spade | 2.0 | 3.5 | 4.5 | 250 | 6.0 |
| Fluix Spade | 2.4 | 3.9 | 4.9 | 750 | 7.2 |

**Special ability:** none beyond the tier stats (Fluix is a durability, speed and damage sidegrade).

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar`: `QuartzSpadeItem` and `FluixSpadeItem` (ShovelItem(tier, 1.5, −3.0)), `QuartzToolType$1`, `FluixToolType$1`.

## Allthemodium

All tiers: harvest 5, durability 15000, speed 10.0, attack bonus 11.0, enchant 85. Shovel constructor values (attack baseline, speed modifier).

| Shovel | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---:|---:|---:|---:|
| Allthemodium Shovel | 1.0 | 12 | 13 | 5.5 |
| Vibranium Shovel | 2.0 | 13 | 14 | 5.5 |
| Unobtainium Shovel | 3.0 | 14 | 15 | 5.5 |
| Allthemodium Alloy Shovel | 13 | 24 | 25 | 9.0 |

**What makes it special:** the Allthemodium, Vibranium and Unobtainium shovels have no special ability. The **Allthemodium Alloy Shovel** is **indestructible** — its tooltip reads "Indestructible" and `canBeDepleted()` returns false, so it never takes damage despite the listed 15000 tier durability; it is enchantable.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ToolTiers`, `ModRegistry` lambdas (`allthemodium_shovel` (1.0, 1.5), `vibranium_shovel` (2.0, 1.5), `unobtainium_shovel` (3.0, 1.5), `AlloyShovel` (13, 5.0)).

## ArmorPlus

Shovel constructor: `ShovelItem(tier, tier.getAttackDamageBonus() + APToolType.SHOVEL.getDmg(), −3.0)`; `APToolType.SHOVEL` damage is **1.0** and speed **−3.0**. Vanilla adds the tier bonus again, so the modifier is `2 × bonus + 1.0` (**My inference**).

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Coal Shovel | 0.0 | 1.0 | 2.0 | 60 | 2.0 | 10 |
| Redstone Shovel | 1.0 | 3.0 | 4.0 | 250 | 6.0 | 60 |
| Lapis Shovel | 1.0 | 3.0 | 4.0 | 250 | 6.0 | 60 |
| Emerald Shovel | 3.0 | 7.0 | 8.0 | 1561 | 8.0 | 60 |
| Enriched Obsidian Shovel | 2.0 | 5.0 | 6.0 | 5200 | 6.0 | 30 |
| Infused Lava Shovel | 3.0 | 7.0 | 8.0 | 3000 | 10.0 | 60 |
| Guardian Shovel | 5.0 | 11.0 | 12.0 | 6000 | 14.0 | 70 |
| Super Star Shovel | 5.0 | 11.0 | 12.0 | 6000 | 14.0 | 70 |
| Ender Dragon Shovel | 5.0 | 11.0 | 12.0 | 6000 | 14.0 | 70 |
| Slayer's Shovel | 7.0 | 15.0 | 16.0 | 9001 | 20.0 | 100 |

**Special ability:** none — ArmorPlus shovels have stats only.

> [!info] Sourced
> `armorplus-1.20.1-20.2.3.jar`: `APShovelItem` (tier bonus + `APToolType.SHOVEL.getDmg()` into `ShovelItem`), `APToolType` (SHOVEL 1.0 / −3.0), `APToolProperties`.

## Blood Magic

**Sentient Shovel** (`bloodmagic:soulshovel`) — attack modifier **3 + will bonus**, attack speed −2.8 inactive or −2.9 active, durability 520. It attunes to one Demon Will aspect carried in your inventory for a **level 1–7** bonus (right-click or your first hit recalculates), adds the cached **+1…+6 mining bonus** on shovel blocks, and drops Monster Souls of its aspect on kills; the aspect riders apply as on the sword. Full tables are on [[Sentient tools]].

> [!info] Sourced
> [[Sentient tools]] — `ItemSentientShovel.java`, `BMItemTier.java`.

## Botania

Manasteel Shovel (`botania:manasteel_shovel`) and Elementium Shovel (`botania:elementium_shovel`), on the Manasteel (300 dura) and Elementium (720 dura) tiers, standard shovel baseline; they spend mana per durability point like the other Botania tools — see [[Mana spending tools]].

**Elementium Shovel** — breaking a gravity-affected block (gravel, sand, etc.) also destroys all matching blocks above and below it, so gravel no longer falls on you while mining. **Manasteel Shovel** has no special ability.

> [!info] Sourced
> `Botania-1.20.1-456-FORGE.jar`: `BotaniaAPIImpl$ItemTier`; item registration; lexicon `entries/tools/elf_gear.json` and lang `botania.page.*`; [[Mana spending tools]].

## Cyclic

`ShovelItem(tier, 1.5, −3.0)`; attack modifier = 1.5 + tier bonus (**My inference**).

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Netherbrick Shovel | 1.0 | 2.5 | 3.5 | 141 | 9.0 |
| Sandstone Shovel | 0.5 | 2.0 | 3.0 | 151 | 3.0 |
| Copper Shovel | 1.5 | 3.0 | 4.0 | 190 | 5.0 |
| Amethyst Shovel | 2.1 | 3.6 | 4.6 | 255 | 6.2 |
| Emerald Shovel | 4.5 | 6.0 | 7.0 | 1593 | 16.0 |
| Crystal Shovel | 10.5 | 12.0 | 13.0 | 6244 | 32.0 |

**Special ability:** none — Cyclic shovels have stats only.

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `MaterialRegistry$ToolMats`, `ItemRegistry` shove lambdas (`ShovelItem(ToolMats.X, 1.5, −3.0)`), `config/cyclic.toml`.

## Draconic Evolution

Energy-powered, durability **0**. `EquipCfg` defaults: `shovelDamageMultiplier` **5.5**, `shovelSwingSpeedMultiplier` **1.0**, harvest speeds 10 / 15 / 25 / 50 (Draconium → Chaotic); energy harvest 256 per block. **What makes it special:** it is a modular, OP-energy-digging tool that takes the Draconium, Wyvern, Draconic and Chaotic module tiers (AOE, Damage, Energy, Mining Stabilizer, tree-harvest modules and more), opened with the **Tool Modules** key (Shift+C by default). Modules and upgrade chain: [[Draconic Evolution]], [[Armor and weapon upgrades#Draconic Evolution]].

> [!info] Sourced
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `init.EquipCfg`, `ModularShovel`, lang `item.draconicevolution.item_*_{aoe,energy,damage,mining_stability,tree_harvest}`; `config/brandon3055/DraconicEvolution.cfg`.

## Ender Dragon Loot and ifeu

| Shovel | Tier | Baseline | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---|---:|---:|---:|---:|---:|
| Dragon Shovel | Dragon (4/2785/11.0/5.0/20) | 1.0 / −2.8 | 6.0 | 7.0 | 1.2 | 2785 |
| Dragon Star Shovel | Dragon Star (5/4096/18.0/7.0/25) | 1.5 / −3.0 | 8.5 | 9.5 | 1.0 | 4096 |

**Special ability:** none — the Dragon and Dragon Star shovels add only the flavour tooltip ("A powerful shovel resonating with void power.").

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonShovelItem` constructor `ShovelItem(tier, fconst_1=1.0, −2.8)`, `DragonPicaxeItem$1` tier; `ifeu-1.20.1-2.5.000.jar`: `IFEUTiers.DRAGON_STAR`, `IFEUContents` lambda `static$14` (ShovelItem, 1.5, −3.0).

## Just Dire Things

`BaseShovel(tier, 1.5, −3.0)` → attack modifier 1.5 + bonus, 1.0/s, durability = tier uses. Abilities installed at a smithing table (see [[Armor and weapon upgrades#Just Dire Things]]).

| Shovel | Attack dmg | Tooltip | Durability | Abilities (registered) |
|---|---:|---:|---:|---|
| Ferricore Shovel | 4.0 | 5.0 | 500 | Sky Sweeper, Lawnmower |
| Blazegold Shovel | 4.5 | 5.5 | 1440 | Sky Sweeper, Lawnmower, Auto Smelter, Hammer, Lava Repair |
| Celestigem Shovel | 5.5 | 6.5 | 1561 | Sky Sweeper, Lawnmower, Auto Smelter, Hammer, Drops Teleporter |
| Eclipse Alloy Shovel | 6.5 | 7.5 | 2561 | Sky Sweeper, Lawnmower, Auto Smelter, Hammer, Drops Teleporter, Instant Break |

**What the abilities do.** Installed in a smithing table; Shift-right-click a held shovel opens its settings, and the bind key (**V**) switches the tool on or off:

- **Sky Sweeper** (passive) — breaking a gravity-affected block such as gravel or sand also breaks the matching blocks above it automatically.
- **Lawnmower** (active) — cuts all nearby grass and flowers and drops their items on the ground.
- **Hammer** (passive) — breaks an area around the block you mine (3×3 → 7×7 by tier); **Auto Smelter**, **Drops Teleporter** and **Instant Break** work as on [[Pickaxes#Just Dire Things]].

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `common.items.tools.FerricoreShovel`, `BlazegoldShovel`, `CelestigemShovel`, `EclipseAlloyShovel` (constructor `BaseShovel(GooTier, 1.5, −3.0)` + `registerAbility`), `GooTier`, lang `justdirethings.ability.*` and `justdirethings.*.detailtext`, patchouli `entries/upgrade_{skysweeper,lawnmower,hammer,...}.json`.

## Mekanism Tools

Baseline **1.5**, speed **−3.0**.

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Bronze Shovel | 2.0 | 3.5 | 4.5 | 375 | 7.0 | 10 |
| Lapis Lazuli Shovel | 1.0 | 2.5 | 3.5 | 128 | 9.0 | 32 |
| Osmium Shovel | 4.0 | 5.5 | 6.5 | 1024 | 4.0 | 14 |
| Refined Glowstone Shovel | 2.0 | 3.5 | 4.5 | 384 | 15.0 | 20 |
| Refined Obsidian Shovel | 8.0 | 9.5 | 10.5 | 4096 | 12.0 | 18 |
| Steel Shovel | 3.0 | 4.5 | 5.5 | 500 | 8.0 | 16 |

**Special ability:** none beyond the tier stats.

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `BaseMekanismMaterial` (`getShovelDamage()` 1.5, `getShovelAtkSpeed()` −3.0), material defaults, `ItemMekanismShovel`.

## Mystical Agriculture and Mystical Adaptations

`BaseShovelItem(tier)` is `ShovelItem(tier, 1.5, −3.0)`.

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Inferium Shovel | 4.0 | 5.5 | 6.5 | 2000 | 9.0 |
| Prudentium Shovel | 6.0 | 7.5 | 8.5 | 2800 | 11.0 |
| Tertium Shovel | 10.0 | 11.5 | 12.5 | 4000 | 14.0 |
| Imperium Shovel | 14.0 | 15.5 | 16.5 | 6000 | 19.0 |
| Supremium Shovel | 21.0 | 22.5 | 23.5 | infinite* | 25.0 |
| Awakened Supremium Shovel | 26.0 | 27.5 | 28.5 | infinite* | 30.0 |
| Insanium Shovel | 31.0 | 32.5 | 33.5 | infinite* | 35.0 |

\* **Infinite durability** on Supremium, Awakened Supremium and Insanium: the tier's `getUses()` is **−1**, so `maxDamage` is −1, `canBeDepleted()` is false and the shovel can never take damage (see [[Tools#How to read a tool's stats]]).

**What makes them special:**

- **Infinite durability (Supremium, Awakened Supremium, Insanium).** The tier's uses value is −1, which becomes the item's `maxDamage`; vanilla `ItemStack.hurt` does nothing when `isDamageableItem()` is false, so these shovels have no durability bar and never break — no Unbreakable enchantment needed. Inferium, Prudentium, Tertium and Imperium use normal durability (2000 / 2800 / 4000 / 6000). **Sourced** — `ModItemTier` values and Forge 47.4.29 `TieredItem`/`Item`/`ItemStack`.
- **Augments at the Tinkering Table.** Every Essence shovel is `ITinkerable` and accepts the `TOOL` and `SHOVEL` augment types; it has **1 slot** on Inferium–Supremium and **2 slots** on Awakened Supremium and Insanium (the in-game guide says one slot, but the registrations pass 2 for those tiers). Applicable augments:
  - **Mining AOE I–V** — breaks a 3×3 (I), 5×5 (II), 7×7 (III), 9×9 (IV) or 11×11 (V) area around the block; sneaking negates the AOE. Minimum gear tiers: I = 2, II = 3, III = 4, IV = 5, V = 6; Mining AOE V (11×11) is added by Mystical Adaptations and therefore needs **Insanium** (tinkerable tier 6).
  - **Pathing AOE I–IV** — creates Path blocks in a 3×3 → 9×9 area when using the shovel on a block; the AOE is active while sneaking. Minimum gear tiers 1 / 2 / 3 / 4.
- **Repair.** Essence tools can be repaired in an Anvil with their corresponding Essence Ingot (mod guide).

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `ModItemTier` (SUPREMIUM and AWAKENED_SUPREMIUM uses −1), `ModItems` shovel registrations (slots 1, or 2 for Awakened Supremium), `EssenceShovelItem` (TYPES `TOOL`, `SHOVEL`), `ModAugments` (`MiningAOEAugment` tiers 2–5 ranges 1–4; `PathingAOEAugment` tiers 1–4 ranges 1–4), lang `book.mysticalagriculture.entry.{essence_tools,mining_aoe_augment,pathing_aoe_augment}`; `Cucumber-1.20.1-7.0.16.jar` `BaseShovelItem` (1.5, −3.0); `mysticaladaptations-1.20.1-1.0.1.jar` `ModItemTier.INSANIUM` (uses −1), `ModItems` (Insanium shovel slots 2, tinkerable tier 6), `ModAugments` (Mining AOE V, tier 6, range 5).

## NeoECOAE

`ShovelItem(tier, 1.5, −3.0)`.

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Harvest |
|---|---:|---:|---:|---:|---:|---:|
| Aluminum Shovel | 2.0 | 3.5 | 4.5 | 250 | 6.0 | 2 |
| Aluminum Alloy Shovel | 2.0 | 3.5 | 4.5 | 500 | 6.0 | 2 |
| Tungsten Shovel | 3.0 | 4.5 | 5.5 | 1700 | 8.0 | 3 |
| Black Tungsten Alloy Shovel | 4.0 | 5.5 | 6.5 | 2500 | 9.9 | 4 |

> [!info] Sourced
> `neoecoae-20.5.10.jar`: `NEToolTier`, `NEItems` shove lambdas.

## ProjectE

`PEShovel`: baseline **2.0**, speed **−3.0**; attack modifier = 2 + bonus (DM 3.0, RM 4.0). Chargeable; durability 0; enchant 0; charge modifiers 12 / 14 add to `getDestroySpeed` via `ToolHelper`.

| Shovel | Attack dmg | Tooltip | Attacks/s | Mining speed |
|---|---:|---:|---:|---:|
| Dark Matter Shovel | 5.0 | 6.0 | 1.0 | 14.0 |
| Red Matter Shovel | 6.0 | 7.0 | 1.0 | 16.0 |

**What makes it special:** no durability — the shovel carries a **Charge** bar, and charge adds the charge modifier (12 DM / 14 RM) to its mining speed. **Right-click** calls `ToolHelper.flattenAOE`, flattening the ground in an area around the clicked block; `FlatToolAOEData.getTargetPositions` uses ±charge blocks on each horizontal side (charge 1 = 3×3, up to charge 4 = 9×9).

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `EnumMatterType`, `PEShovel` (fconst_2 = 2.0, −3.0), `ToolHelper`, `PETool`.

## Re-Avaritia

Constructor baselines (attack, speed modifier): Blaze **−15.0 / +15.0**, Crystal **−25.0 / 0.0**, Infinity **0.0 / −50.0**; tier bonus 25 / 50 / 100. The classes override attributes; figures below are the constructor arithmetic as coded.

| Shovel | Item id | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---|---:|---:|---:|
| Blaze Fire Shovel | `avaritia:blaze_shovel` | 10 | 11 | 19.0 |
| Crystal Shovel | `avaritia:crystal_shovel` | 25 | 26 | 4.0 |
| Planet Eater (`infinity_shovel`) | `avaritia:infinity_shovel` | 100 | 101 | −46.0 |

**What makes them special:**

- **Planet Eater** (`infinity_shovel`) — **indestructible** (`IUndamageable`; `isDamageable` returns false). **Sneak-right-click** toggles **Destroyer** (lang "Range/Endest Pearl Attack"): while active, mining destroys an area set by `shovel_break_range`, and a normal **right-click** fires an **Endest Pearl** attack (`ToolUtils.pearlAttack`) on a short cooldown. It is switchable (`ISwitchable`).
- **Blaze Fire Shovel** — switchable (`ISwitchable`). **Sneak-right-click** toggles **Material conversion** (`blaze_shovel_trans`); while active, right-click on a block converts it to another block per the item's `TRANS_MAP`. Description: "Spell born from Nether."
- **Crystal Shovel** — while it is carried in the **hotbar**, it continuously applies **Haste III** and **Speed III** (4-tick duration, refreshed each tick) and removes **Slowness** and **Mining Fatigue** from the player. Description: "Rises like wind, falls to slow."

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar`: `ModToolTiers`; `blaze.BlazeShovelItem`, `crystal.CrystalShovelItem`, `infinity.InfinityShovelItem` constructors (float pair as listed); lang `tooltip.avaritia.*`; `InfinityShovelItem` interfaces `ISwitchable`, `IUndamageable`, `ImmortalDropItem`.

## Redstone Arsenal

**Flux Shovel** (`redstone_arsenal:flux_shovel`): `FluxShovelItem(tier, 2.5, −3.0)` → attack modifier 5.0 (tier bonus 2.5), tooltip 6.0, 1.0/s; durability 0, 800,000 FE, 10,000 FE/t; Quelled / Empowered modes. Its attack damage applies only while it has FE (`hasEnergy`); Quelled / Empowered is the FE mode switch (`IMultiModeFluxItem`).

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems` (MATERIAL_FLUX_METAL; `FluxShovelItem(tier, 2.5, −3.0)`), `FluxShovelItem` (`IMultiModeFluxItem`).

## Thermal Extra

Standard shovel baseline 1.5 / −3.0 (`ShovelItemCoFH(tier, 1.5, −3.0)` in `ToolSetObject`). Attack modifier = 1.5 + bonus (**My inference**).

| Shovel | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Harvest |
|---|---:|---:|---:|---:|---:|---:|
| Signalum Shovel | 3.5 | 5.0 | 6.0 | 1751 | 8.5 | 4 |
| Lumium Shovel | 3.5 | 5.0 | 6.0 | 1751 | 8.5 | 4 |
| Enderium Shovel | 4.5 | 6.0 | 7.0 | 1961 | 9.5 | 5 |
| Soul Infused Shovel | 3.5 | 5.0 | 6.0 | 1751 | 8.5 | 4 |
| Twinite Shovel | 5.0 | 6.5 | 7.5 | 2001 | 10.0 | 4 |
| Shellite Shovel | 5.5 | 7.0 | 8.0 | 2001 | 10.5 | 4 |
| Dragonsteel Shovel | 6.0 | 7.5 | 8.5 | 2001 | 11.0 | 4 |
| Abyssal Shovel | 6.5 | 8.0 | 9.0 | 2001 | 11.5 | 4 |

**Special ability:** none — the Thermal Extra shovels carry only the tier stats and modifiers shown.

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `ThermalExtraTiers`, `ExtraTier`, `ToolSetObject` (`lambda$new$3` ShovelItemCoFH(tier, 1.5)).

## Twilight Forest and Cataclysm

- **Twilight Forest** shovels: Ironwood Shovel, Steeleaf Shovel (Ironwood tier 2/512/6.5/2.0; Steeleaf 3/131/8.0/3.0).
- **Cataclysm** Black Steel Shovel (`cataclysm:black_steel_shovel`), Black Steel tier (3/750/8.0/2.0/25).

**Special ability:** none — neither the Twilight Forest nor the Cataclysm shovel has a tooltip or on-use ability.

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar` item registry; `L_Enders_Cataclysm-3.31.jar` `Tooltier` + item registry.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Tier values, constructor baselines, abilities | Primary mod files via `javap` / `unzip`; not measured in game |
| `net.minecraft.world.item.Items`, `ShovelItem`, `DiggerItem`, `Tiers` | Vanilla figures | Primary decompiled game classes |
| `config/advancednetherite-common.toml`, `config/cyclic.toml`, `config/brandon3055/DraconicEvolution.cfg` | Pack config readings | Primary pack files |
| [[Sentient tools]], [[Mana spending tools]], [[Armor and weapon upgrades]] | Blood Magic, Botania, upgrade chains | Vault notes |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Armor and weapon upgrades]]

Back to [[Home]].
