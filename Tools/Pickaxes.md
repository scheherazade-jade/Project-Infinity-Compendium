---
type: reference
title: Pickaxes
summary: "Every pickaxe in Project Infinity 0.1 by mod: mining speed, harvest level, durability, attack stats and special abilities."
keywords:
  - pickaxe
  - pickaxes
  - mining
  - harvest level
  - tier
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-24
tags:
  - guide
  - tools
  - pickaxe
---

# Pickaxes

> [!abstract] In one line
> Every pickaxe in Project Infinity 0.1 by mod: mining speed, harvest level, durability, attack stats and special abilities.

Pickaxe stats follow the conventions in [[Tools#How to read a tool's stats]]: **Attack dmg** is the attribute modifier (`baseline + tier attack bonus`), the tooltip is **+1**, and **Attacks/s** = `4.0 + attack-speed modifier` (vanilla pickaxe −2.8 → **1.2/s**). Arithmetic from a constructor baseline is **My inference**. Tier rows (durability, speed, bonus, harvest, enchant) are in [[Tools#Tier tables at a glance]].

## On this page

- [[#Minecraft (vanilla)]]
- [[#Advanced Netherite]]
- [[#AE2]]
- [[#Allthemodium]]
- [[#ArmorPlus]]
- [[#Blood Magic]]
- [[#Botania and MythicBotany]]
- [[#Cataclysm]]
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
- [[#Twilight Forest]]
- [[#Sources]]

## Minecraft (vanilla)

Vanilla pickaxe baseline **1** and speed modifier **−2.8**.

| Pickaxe | Attack dmg | Tooltip | Mining speed | Harvest | Durability | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Wooden Pickaxe | 1 | 2 | 2.0 | 0 | 59 | 15 |
| Stone Pickaxe | 2 | 3 | 4.0 | 1 | 131 | 5 |
| Iron Pickaxe | 3 | 4 | 6.0 | 2 | 250 | 14 |
| Diamond Pickaxe | 4 | 5 | 8.0 | 3 | 1561 | 10 |
| Golden Pickaxe | 1 | 2 | 12.0 | 0 | 32 | 22 |
| Netherite Pickaxe | 5 | 6 | 9.0 | 4 | 2031 | 15 |

All vanilla pickaxes attack at **1.2/s**.

## Advanced Netherite

Four pickaxes on the four Advanced Netherite tiers (all harvest 4, baseline 1, speed −2.8). Mining speed is multiplied by the tier's config factor.

| Pickaxe | Attack dmg | Tooltip | Mining speed (×factor) | Durability | Enchant | Special |
|---|---:|---:|---:|---:|---:|---|
| Netherite-Iron Pickaxe | 5 | 6 | 1.0 × 12 | 2281 | 15 | + chance of extra ore drops |
| Netherite-Gold Pickaxe | 5 | 6 | 1.0 × 20 | 2313 | 25 | + chance of extra ore drops |
| Netherite-Emerald Pickaxe | 6 | 7 | 1.0 × 29 | 2651 | 20 | + chance of extra ore drops |
| Netherite-Diamond Pickaxe | 6 | 7 | 1.0 × 39 | 3092 | 15 | + chance of extra ore drops |

**Extra ore drops.** `additional_drops.enableAdditionalOreDrops = true` in `config/advancednetherite-common.toml`; the pickaxe tooltip mentions a chance for an extra drop from the ore you mine (Iron, Gold, Emerald, Diamond ore).

> [!info] Sourced
> `advancednetherite-forge-2.1.3-1.20.1.jar`: `ModItems` registrations (`AdvancedPickaxeItem`), `ModToolTiers`, `Config$ToolProperties` (breaking-speed multipliers 12/20/29/39), `AdvancedUtil.getDestroySpeed`, lang `tooltip.advancednetherite.pickaxe.additional_*`; `config/advancednetherite-common.toml`.

## AE2

Quartz tools use `Tiers.IRON` exactly; Fluix = Iron uses ×3, speed ×1.2, bonus ×1.2. Pickaxe baseline 1 / −2.8.

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Attacks/s |
|---|---:|---:|---:|---:|---:|---:|
| Certus Quartz Pickaxe | 2.0 | 3 | 4 | 250 | 6.0 | 1.2 |
| Nether Quartz Pickaxe | 2.0 | 3 | 4 | 250 | 6.0 | 1.2 |
| Fluix Pickaxe | 2.4 | 3.4 | 4.4 | 750 | 7.2 | 1.2 |

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar`: `QuartzToolType$1`, `FluixToolType$1`, `QuartzPickaxeItem` (1, −2.8), `FluixPickaxeItem` (1, −2.8).

## Allthemodium

All four tiers share harvest 5, durability 15000, mining speed 10.0, **attack bonus 11.0**, enchant 85. Baseline / speed modifier per tier from `ModRegistry` (Allthemodium, Vibranium, Unobtainium, Alloy).

| Pickaxe | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---:|---:|---:|---:|
| Allthemodium Pickaxe | 2 | 13 | 14 | 5.0 |
| Vibranium Pickaxe | 7 | 18 | 19 | 6.0 |
| Unobtainium Pickaxe | 12 | 23 | 24 | 8.0 |
| Allthemodium Alloy Pickaxe (`alloy_pickaxe`) | 15 | 26 | 27 | 9.0 |

The Allthemodium `PickaxeItem` subclasses override `isCorrectToolForDrops`/`getDestroySpeed` (the alloy pick returns true for its tool check). These huge attack and attack-speed figures are the raw constructor arguments.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ToolTiers` (ForgeTier 5/15000/10.0/11.0/85), `ModRegistry` lambdas for `allthemodium_pickaxe` (2, 1.0), `vibranium_pickaxe` (7, 2.0), `unobtainium_pickaxe` (12, 4.0), `AlloyPick` (15, 5.0), `AlloyPick.m_8120_`; `AlloyPickaxe`.

## ArmorPlus

ArmorPlus pickaxe constructor passes `(int)(tier.getAttackDamageBonus() + APToolType.PICKAXE.getDmg())` with `APToolType.PICKAXE` damage **0.5** and speed **−2.8**; vanilla `PickaxeItem` then adds the tier bonus again. Attack modifier = `floor(bonus + 0.5) + bonus` (**My inference**).

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Coal Pickaxe | 0.0 | 0 | 1 | 60 | 2.0 | 10 |
| Redstone Pickaxe | 1.0 | 2 | 3 | 250 | 6.0 | 60 |
| Lapis Pickaxe | 1.0 | 2 | 3 | 250 | 6.0 | 60 |
| Emerald Pickaxe | 3.0 | 6 | 7 | 1561 | 8.0 | 60 |
| Enriched Obsidian Pickaxe | 2.0 | 4 | 5 | 5200 | 6.0 | 30 |
| Infused Lava Pickaxe | 3.0 | 6 | 7 | 3000 | 10.0 | 60 |
| Guardian Pickaxe | 5.0 | 10 | 11 | 6000 | 14.0 | 70 |
| Super Star Pickaxe | 5.0 | 10 | 11 | 6000 | 14.0 | 70 |
| Ender Dragon Pickaxe | 5.0 | 10 | 11 | 6000 | 14.0 | 70 |
| Slayer's Pickaxe | 7.0 | 14 | 15 | 9001 | 20.0 | 100 |

All attack at **1.2/s**.

> [!info] Sourced
> `armorplus-1.20.1-20.2.3.jar`: `com.sofodev.armorplus.registry.item.tool.APPickaxeItem` (baseline = tier bonus + `APToolType.PICKAXE.getDmg()`, f2i), `APToolType.PICKAXE` (0.5, −2.8), `APToolProperties` (tier table), lang item names.

## Blood Magic

**Sentient Pickaxe** (`bloodmagic:soulpickaxe`): attack modifier **3 + will bonus**, speed **−2.8**, durability **520**; tier harvest 4, efficiency 6.0, attack bonus 2.0, enchant 50. It is will-attuned — see [[Sentient tools]] for the level 1–7 tables.

> [!info] Sourced
> [[Sentient tools]] — `ItemSentientPickaxe.java`, `BMItemTier.java`.

## Botania and MythicBotany

| Pickaxe | Item id | Tier | Notes |
|---|---|---|---|
| Manasteel Pickaxe | `botania:manasteel_pick` | Manasteel (300 dur, speed 6.2, bonus 2.0, harvest 3) | 60 mana per durability point |
| Elementium Pickaxe | `botania:elementium_pickaxe` | Elementium (720 dur, speed 6.2, bonus 2.0, harvest 3) | Elementium sidegrade |
| Terra Shatterer | `botania:terra_pick` | Terrasteel (2300 dur, speed 9.0, bonus 4.0, harvest 4) | area mining with ranks D–SS |
| Vitreous Pickaxe | `botania:glass_pickaxe` | Manasteel-based special | takes the Manasteel pickaxe constructor with speed −1.0; built around a silk-touch hack for glass |
| Alf Shatterer | `mythicbotany:alfsteel_pick` | Alfsteel | extends the Terra Shatterer; 4,600 durability, 200 mana per durability |

Manasteel/Elementium pickaxes spend **60 mana per durability point**; the Terra Shatterer's cost and rank area table are on [[Mana spending tools#Terra tools and durability-priced gear]]. Alfsteel tools are on [[Mana spending tools#MythicBotany's mana tools in this pack]].

> [!info] Sourced
> `Botania-1.20.1-456-FORGE.jar`: `BotaniaAPIImpl$ItemTier` (Manasteel/Elementium/Terrasteel values), `ManasteelPickaxeItem`, `terra.TerraShattererItem` (rank area), `VitreousPickaxeItem` (constructor `ManasteelPickaxeItem(MATERIAL, props, −1.0f)`); `MythicBotany-1.20.1-4.0.4.jar` `AlfsteelPick`; [[Mana spending tools]].

## Cataclysm

**Black Steel Pickaxe** (`cataclysm:black_steel_pickaxe`) uses the Black Steel tier (harvest 3, durability 750, speed 8.0, bonus 2.0, enchant 25). Three Cataclysm weapons are pickaxes in code and say so in their tooltip:

| Item | Tooltip / ability |
|---|---|
| Infernal Forge | "When in your main hand, right click at a block to cause AOE damage" — "(FYI, this is a pickaxe)" |
| Brontes | "You Can throw it" — "(Also, this is a pickaxe)" |
| Void Forge | right-click a block to summon Void Runes in a fan shape — "(Still this is a pickaxe)" |

Also on the page: Black Steel Pickaxe, and the Black Steel tier's Monstrosity / Cursium / Ignitium / Scylla tiers (see [[Tools#Tier tables at a glance]]).

> [!info] Sourced
> `L_Enders_Cataclysm-3.31.jar`: `com.github.L_Ender.cataclysm.items.Tooltier` (tiers), lang `item.cataclysm.infernal_forge.desc`, `brontes.desc`, `void_forge.desc`, `black_steel_pickaxe`.

## Cyclic

Cyclic's pickaxes (`PickaxeItem(tier, 1, −2.8)`) use the computed Cyclic tiers in [[Tools#Tier tables at a glance]]; attack modifier = 1 + tier bonus (**My inference**).

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Netherbrick Pickaxe | 1.0 | 2 | 3 | 141 | 9.0 |
| Sandstone Pickaxe | 0.5 | 1.5 | 2.5 | 151 | 3.0 |
| Copper Pickaxe | 1.5 | 2.5 | 3.5 | 190 | 5.0 |
| Amethyst Pickaxe | 2.1 | 3.1 | 4.1 | 255 | 6.2 |
| Emerald Pickaxe | 4.5 | 5.5 | 6.5 | 1593 | 16.0 |
| Crystal Pickaxe (`crystal_pickaxe`) | 10.5 | 11.5 | 12.5 | 6244 | 32.0 |

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `MaterialRegistry$ToolMats`, `ItemRegistry` pickaxe lambdas (`PickaxeItem(ToolMats.X, 1, −2.8)`), `config/cyclic.toml`.

## Draconic Evolution

Wyvern, Draconic and Chaotic pickaxes are modular, energy-powered. `EquipCfg` internal defaults (pack config sets −99 = default):

| Tier | Base harvest speed | Pickaxe damage × | Pickaxe swing × | Energy |
|---|---:|---:|---:|---:|
| Draconium | 10.0 | 5.0 | 1.2 | energy harvest 256/block |
| Wyvern | 15.0 | 5.0 | 1.2 | |
| Draconic | 25.0 | 5.0 | 1.2 | |
| Chaotic | 50.0 | 5.0 | 1.2 | |

Durability **0**: the tools run on OP energy. Tool modules (AOE, Energy, Mining Stabilizer, Tree Harvest…) — see [[Draconic Evolution]] and [[Armor and weapon upgrades#Draconic Evolution]].

> [!info] Sourced
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `init.EquipCfg` (harvest speed defaults 10/15/25/50, `pickaxeDamageMultiplier` 5.0, `pickaxeSwingSpeedMultiplier` 1.2, energyHarvest 256, energyAttack 1024), `items.equipment.ModularPickaxe`; `config/brandon3055/DraconicEvolution.cfg`.

## Ender Dragon Loot and ifeu

| Pickaxe | Tier | Attack dmg | Tooltip | Durability | Mining speed | Harvest |
|---|---|---:|---:|---:|---:|---:|
| Dragon Pickaxe (`ender_dragon_loot:dragon_pickaxe`) | Dragon (4/2785/11.0/5.0/20) | 6 | 7 | 2785 | 11.0 | 4 |
| Dragon Star Pickaxe (`ifeu:dragon_star_pickaxe`) | Dragon Star (5/4096/18.0/7.0/25) | 8 | 9 | 4096 | 18.0 | 5 |

Both use the vanilla pickaxe baseline 1 / −2.8.

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonPicaxeItem$1` (tier), `DragonPicaxeItem` (1, −2.8); `ifeu-1.20.1-2.5.000.jar`: `IFEUTiers.DRAGON_STAR`, `IFEUContents` lambda `static$11` (PickaxeItem, 1, −2.8).

## Just Dire Things

`BasePickaxe(tier, 1, −2.8)` → attack modifier 1 + bonus, 1.2/s, durability = tier uses. Abilities are installed at a smithing table and toggled with a hotkey. Lang names: `ORESCANNER` "Ore Scanner", `OREMINER` "Ore Miner", `SMELTER` "Auto Smelter", `HAMMER` "Hammer", `LAVAREPAIR` "Lava Repair", `DROPTELEPORT` "Drops Teleporter", `OREXRAY` "X-Ray", `INSTABREAK` "Instant Break".

| Pickaxe | Attack dmg | Tooltip | Durability | Abilities (registered on the item) |
|---|---:|---:|---:|---|
| Ferricore Pickaxe | 3.5 | 4.5 | 500 | Ore Scanner, Ore Miner |
| Blazegold Pickaxe | 4 | 5 | 1440 | Ore Scanner, Ore Miner, Auto Smelter, Hammer, Lava Repair |
| Celestigem Pickaxe | 5 | 6 | 1561 | Ore Scanner, Ore Miner, Auto Smelter, Hammer, Drops Teleporter |
| Eclipse Alloy Pickaxe | 6 | 7 | 2561 | X-Ray, Ore Miner, Auto Smelter, Hammer, Drops Teleporter, Instant Break |

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `common.items.tools.FerricorePickaxe`, `BlazegoldPickaxe`, `CelestigemPickaxe`, `EclipseAlloyPickaxe` (constructor `BasePickaxe(GooTier, 1, −2.8)` + `registerAbility`), `GooTier`, lang `justdirethings.ability.*`, `assets/justdirethings/patchouli_books/justdirethingsbook/en_us/entries/tool_*.json`.

## Mekanism Tools

Pickaxe baseline **1.0**, speed **−2.8** from `BaseMekanismMaterial`; attack modifier = 1 + tier bonus.

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Bronze Pickaxe | 2.0 | 3 | 4 | 375 | 7.0 | 10 |
| Lapis Lazuli Pickaxe | 1.0 | 2 | 3 | 128 | 9.0 | 32 |
| Osmium Pickaxe | 4.0 | 5 | 6 | 1024 | 4.0 | 14 |
| Refined Glowstone Pickaxe | 2.0 | 3 | 4 | 384 | 15.0 | 20 |
| Refined Obsidian Pickaxe | 8.0 | 9 | 10 | 4096 | 12.0 | 18 |
| Steel Pickaxe | 3.0 | 4 | 5 | 500 | 8.0 | 16 |

All attack at **1.2/s**.

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `BaseMekanismMaterial` (`getPickaxeDamage()` 1.0, `getPickaxeAtkSpeed()` −2.8), material defaults, `ItemMekanismPickaxe`.

## Mystical Agriculture and Mystical Adaptations

Cucumber `BasePickaxeItem(tier)` is `PickaxeItem(tier, 1, −2.8)` → attack modifier 1 + bonus.

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Inferium Pickaxe | 4.0 | 5 | 6 | 2000 | 9.0 |
| Prudentium Pickaxe | 6.0 | 7 | 8 | 2800 | 11.0 |
| Tertium Pickaxe | 10.0 | 11 | 12 | 4000 | 14.0 |
| Imperium Pickaxe | 14.0 | 15 | 16 | 6000 | 19.0 |
| Supremium Pickaxe | 21.0 | 22 | 23 | unbreakable* | 25.0 |
| Awakened Supremium Pickaxe | 26.0 | 27 | 28 | unbreakable* | 30.0 |
| Insanium Pickaxe | 31.0 | 32 | 33 | unbreakable* | 35.0 |

\*uses −1. Augmentable at the Tinkering Table; augments include Mining AOE — see [[Armor and weapon upgrades#Mystical Agriculture and Mystical Adaptations]].

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `com.blakebr0.mysticalagriculture.lib.ModItemTier`, `EssencePickaxeItem`; `Cucumber-1.20.1-7.0.16.jar` `BasePickaxeItem` (1, −2.8); `mysticaladaptations-1.20.1-1.0.1.jar` `ModItemTier.INSANIUM`.

## NeoECOAE

`PickaxeItem(tier, 1, −2.8)` → attack modifier 1 + bonus, 1.2/s.

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Harvest |
|---|---:|---:|---:|---:|---:|---:|
| Aluminum Pickaxe | 2.0 | 3 | 4 | 250 | 6.0 | 2 |
| Aluminum Alloy Pickaxe | 2.0 | 3 | 4 | 500 | 6.0 | 2 |
| Tungsten Pickaxe | 3.0 | 4 | 5 | 1700 | 8.0 | 3 |
| Black Tungsten Alloy Pickaxe | 4.0 | 5 | 6 | 2500 | 9.9 | 4 |

> [!info] Sourced
> `neoecoae-20.5.10.jar`: `NEToolTier`, `NEItems` pickaxe lambdas (PickaxeItem(tier, 1, −2.8)).

## ProjectE

Pickaxe baseline **4.0**, speed **−2.8** (`PEPickaxe`); tier adds its attack bonus 3.0 (Dark Matter) / 4.0 (Red Matter) → attack modifier 7 / 8. The tool is chargeable (`IItemCharge`) and `ToolHelper.getDestroySpeed(base, matter, charge)` returns `base + chargeModifier × charge` (**My inference** from the bytecode); charge modifiers are 12 (DM) and 14 (RM). Pickaxe modes in the lang: **Standard**, **3x Tallshot**, **3x Wideshot**, **3x Longshot**. Tier durability reports 0 and enchantability 0; ProjectE tools return 0 from `damageItem` and refuse book/table enchanting.

| Pickaxe | Attack dmg | Tooltip | Attacks/s | Mining speed | Charge modifier |
|---|---:|---:|---:|---:|---:|
| Dark Matter Pickaxe | 7 | 8 | 1.2 | 14.0 | 12 |
| Red Matter Pickaxe | 8 | 9 | 1.2 | 16.0 | 14 |

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `EnumMatterType` (DM attackDamage 3.0, efficiency 14.0, chargeModifier 12.0, harvest 4; RM 4.0 / 16.0 / 14.0 / 5), `PEPickaxe` (4, −2.8), `ToolHelper.getDestroySpeed`, `PETool`, lang `mode.projecte.pick.*`.

## Re-Avaritia

Pickaxes pass extreme constructor baselines; the tool classes override `getAttributeModifiers` with a "Weapon modifier". Blaze **−10 / 0.0**, Crystal **−25 / 0.0**, Infinity **−50 / 0.0**; attack modifier = baseline + tier bonus (25 / 50 / 100), attack-speed modifier 0.0 → 4.0/s as coded.

| Pickaxe | Item id | Attack dmg | Tooltip | Abilities |
|---|---|---:|---:|---|
| Blaze Lava Pickaxe | `avaritia:blaze_pickaxe` | 15 | 16 | right-click toggles smelting (`smelt`) |
| Crystal Pickaxe | `avaritia:crystal_pickaxe` | 25 | 26 | `getDestroySpeed` 100.0; "This tool can mine Bedrock"; right-click switches Fortune X / Silk Touch |
| World Breaker (`infinity_pickaxe`) | `avaritia:infinity_pickaxe` | 50 | 51 | right-click toggles **Hammer** mode; `getDestroySpeed` 8888.0 hammer / 9999.0 normal; config `pickaxe_break_range` |

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar`: `ModToolTiers` (BLAZE/CRYSTAL/INFINITY), `common.item.tools.blaze.BlazePickaxeItem` (PickaxeItem(BLAZE, −10, 0.0), `smelt`), `crystal.CrystalPickaxeItem` (PickaxeItem(CRYSTAL, −25, 0.0), `getDestroySpeed` 100.0, lang `tooltip.avaritia.crystal_pickaxe` "This tool can mine Bedrock"), `infinity.InfinityPickaxeItem` (PickaxeItem(INFINITY, −50, 0.0), `getAttributeModifiers`, `getDestroySpeed`, hammer toggle); lang `infinity_pickaxe_hammer`, `enchant_*`.

## Redstone Arsenal

**Flux Pickaxe** (`redstone_arsenal:flux_pickaxe`): Flux-Infused tier (harvest 4, durability 0, speed 8.0, bonus 2.5, enchant 18); `FluxPickaxeItem(tier, 2, −2.8)` → attack modifier 4.5, tooltip 5.5, 1.2/s. 800,000 FE buffer, 10,000 FE/t transfer, FE-powered. Modes **Quelled** (0) / **Empowered** (1); the class declares `LOW_LIGHT_THRESHOLD = 5` and `REMOVE_RADIUS = 10`.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems` (MATERIAL_FLUX_METAL ItemTierCoFH(4, 0, 8.0, 2.5, 18); `FluxPickaxeItem(tier, 2, −2.8)`, 800000 / 10000), `common.item.FluxPickaxeItem` (constructor constants, `IMultiModeFluxItem`), lang `info.redstone_arsenal.mode.0/1`.

## Thermal Extra

Pickaxe baseline **1**, speed **−2.8** (`PickaxeItemCoFH(tier, 1, −2.8)` in `ToolSetObject`). Attack modifier = 1 + bonus (**My inference**).

| Pickaxe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Harvest | Enchant |
|---|---:|---:|---:|---:|---:|---:|---:|
| Signalum Pickaxe | 3.5 | 4.5 | 5.5 | 1751 | 8.5 | 4 | 14 |
| Lumium Pickaxe | 3.5 | 4.5 | 5.5 | 1751 | 8.5 | 4 | 14 |
| Enderium Pickaxe | 4.5 | 5.5 | 6.5 | 1961 | 9.5 | 5 | 15 |
| Soul Infused Pickaxe | 3.5 | 4.5 | 5.5 | 1751 | 8.5 | 4 | 14 |
| Twinite Pickaxe | 5.0 | 6.0 | 7.0 | 2001 | 10.0 | 4 | 16 |
| Shellite Pickaxe | 5.5 | 6.5 | 7.5 | 2001 | 10.5 | 4 | 16 |
| Dragonsteel Pickaxe | 6.0 | 7.0 | 8.0 | 2001 | 11.0 | 4 | 16 |
| Abyssal Pickaxe | 6.5 | 7.5 | 8.5 | 2001 | 11.5 | 4 | 16 |

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `ThermalExtraTiers`, `ExtraTier`, `ToolSetObject` (`lambda$new$1` PickaxeItemCoFH(tier, 1, −2.8)).

## Twilight Forest

| Pickaxe | Tier (dur / speed / bonus / harvest) | Attack dmg | Tooltip | Ability |
|---|---|---:|---:|---|
| Ironwood Pickaxe | Ironwood (512/6.5/2.0/2) | 3 | 4 | — |
| Steeleaf Pickaxe | Steeleaf (131/8.0/3.0/3) | 4 | 5 | — |
| Knightmetal Pickaxe | Knightmetal (512/8.0/3.0/3) | 4 | 5 | + extra damage to **armored** targets |
| Fiery Pickaxe | Fiery (1024/9.0/4.0/4) | 5 | 6 | — |
| Giant's Pickaxe (`giant_pickaxe`) | Giant (1024/4.0/1.0/8→1) | 9 | 10 | PickaxeItem(tier, 8, −3.5); `getDestroySpeed` has a 64.0 constant |
| Mazebreaker | Labyrinth reward | — | — | PickaxeItem(tier, 1, −2.8); `getDestroySpeed` has a 16.0 constant |

`GiantPickItem` implements the `GiantItem` marker interface; its baseline 8 with the Giant bonus 1 gives 9. All attack at 1.2/s except the Giant's Pickaxe (0.5/s).

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar`: `twilightforest.util.TwilightItemTier`, `item.GiantPickItem` (constructor PickaxeItem(tier, 8, −3.5); `getDestroySpeed`), `item.MazebreakerPickItem` (PickaxeItem(tier, 1, −2.8)), lang `item.twilightforest.knightmetal_pickaxe.desc`.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (read 24 Dec 2026) | Tiers, baselines, abilities, tooltips | Primary mod files via `javap` / `unzip`; not measured in game |
| `net.minecraft.world.item.Items`, `PickaxeItem`, `DiggerItem`, `Tiers` (1.20.1 srg jar) | Vanilla values | Primary decompiled game classes |
| `config/advancednetherite-common.toml`, `config/cyclic.toml`, `config/brandon3055/DraconicEvolution.cfg` | Pack config readings | Primary pack files |
| [[Sentient tools]], [[Mana spending tools]], [[Armor and weapon upgrades]] | Blood Magic, Botania, upgrade chains | Vault notes |
| [Minecraft Wiki — Pickaxe](https://minecraft.wiki/w/Pickaxe) | Vanilla pickaxe table | Community wiki |

## Related

- [[Tools]]
- [[Swords]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Armor and weapon upgrades]]

Back to [[Home]].
