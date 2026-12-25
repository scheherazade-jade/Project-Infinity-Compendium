---
type: reference
title: Axes
summary: "Every axe in Project Infinity 0.1 by mod: durability, mining speed, attack stats and special abilities, including battle axes."
keywords:
  - axe
  - axes
  - battle axe
  - tree feller
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - axe
---

# Axes

> [!abstract] In one line
> Every axe in Project Infinity 0.1 by mod: durability, mining speed, attack stats and special abilities, including battle axes.

Conventions are on [[Tools#How to read a tool's stats]]. **Attack dmg** is the attribute modifier (`baseline + tier attack bonus`), the tooltip is **+1**, and **Attacks/s** = `4.0 + attack-speed modifier` (vanilla axe baselines vary by material; see the table). Tier rows are in [[Tools#Tier tables at a glance]]. Arithmetic from a baseline is **My inference**.

## On this page

- [[#Minecraft (vanilla)]]
- [[#Advanced Netherite]]
- [[#AE2]]
- [[#Allthemodium]]
- [[#ArmorPlus battle axes]]
- [[#Blood Magic]]
- [[#Botania and MythicBotany]]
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

Axe baselines are per material (damage, speed modifier) from `Items`.

| Axe | Baseline | Bonus | Attack dmg | Tooltip | Attacks/s | Durability | Mining speed |
|---|---|---:|---:|---:|---:|---:|---:|
| Wooden Axe | 6.0 / −3.2 | 0.0 | 6.0 | 7.0 | 0.8 | 59 | 2.0 |
| Stone Axe | 7.0 / −3.2 | 1.0 | 8.0 | 9.0 | 0.8 | 131 | 4.0 |
| Iron Axe | 6.0 / −3.1 | 2.0 | 8.0 | 9.0 | 0.9 | 250 | 6.0 |
| Diamond Axe | 5.0 / −3.0 | 3.0 | 8.0 | 9.0 | 1.0 | 1561 | 8.0 |
| Golden Axe | 6.0 / −3.0 | 0.0 | 6.0 | 7.0 | 1.0 | 32 | 12.0 |
| Netherite Axe | 5.0 / −3.0 | 4.0 | 9.0 | 10.0 | 1.0 | 2031 | 9.0 |

Every vanilla axe has the standard shield-disabling hit; none has another special ability.

## Advanced Netherite

Axe baselines: Netherite-Iron 5.0, Netherite-Gold 6.0, Netherite-Emerald 6.0, Netherite-Diamond 7.0; speed **−3.0**; bonuses 4/4/5/5.

| Axe | Attack dmg | Tooltip | Mining speed (×factor) | Durability | Enchant |
|---|---:|---:|---:|---:|---:|
| Netherite-Iron Axe | 9.0 | 10.0 | 1.0 × 12 | 2281 | 15 |
| Netherite-Gold Axe | 10.0 | 11.0 | 1.0 × 20 | 2313 | 25 |
| Netherite-Emerald Axe | 11.0 | 12.0 | 1.0 × 29 | 2651 | 20 |
| Netherite-Diamond Axe | 12.0 | 13.0 | 1.0 × 39 | 3092 | 15 |

**Correction (2026-12-25):** an earlier revision said axes take part in the additional-drops perk when the config option is on. They do not: `config/advancednetherite-common.toml` defines additional drops only for hoes (crop drops), pickaxes (ore drops) and swords (mob drops), and `AdvancedAxeItem.addTooltips` is empty. **Special ability:** none — Advanced Netherite axes have stats only.

> [!info] Sourced
> `advancednetherite-forge-2.1.3-1.20.1.jar`: `ModItems` (`AdvancedAxeItem`), `ModToolTiers`, `Config$ToolProperties`, `config/advancednetherite-common.toml`.

## AE2

Quartz Axe: `AxeItem(tier, 6.0, −3.1)` (Iron tier, bonus 2.0) → 8.0 (tooltip 9.0), 0.9/s. Fluix Axe: same baseline, bonus 2.4 → 8.4 (9.4), 0.9/s; durability 750, speed 7.2.

**Special ability:** none beyond the tier stats.

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar`: `QuartzAxeItem`, `FluixAxeItem` (AxeItem 6.0, −3.1), `QuartzToolType$1`, `FluixToolType$1`.

## Allthemodium

All tiers: harvest 5, durability 15000, speed 10.0, bonus 11.0, enchant 85.

| Axe | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---:|---:|---:|---:|
| Allthemodium Axe | 6.0 | 17.0 | 18.0 | 5.0 |
| Vibranium Axe | 11.0 | 22.0 | 23.0 | 5.0 |
| Unobtainium Axe | 20.0 | 31.0 | 32.0 | 5.4 |
| Allthemodium Alloy Axe | 39.0 | 50.0 | 51.0 | 9.0 |

**What makes it special:** the **Allthemodium Alloy Axe** is **indestructible** — its tooltip reads "Indestructible" and `canBeDepleted()` returns false. The Allthemodium, Vibranium and Unobtainium axes have no special ability besides their stats.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `ToolTiers`, `ModRegistry` axe lambdas (Allthemodium 6.0/1.0, Vibranium 11.0/1.0, Unobtainium 20.0/1.4, Alloy 39.0/5.0).

## ArmorPlus battle axes

ArmorPlus has no plain axe; its axe-type tool is the **Battle Axe** (`APToolType.BATTLE_AXE`: damage **4.0**, speed **−3.0**). The constructor passes `tier.getAttackDamageBonus() + 4.0` to `AxeItem`, which adds the tier bonus again → `2 × bonus + 4.0` (**My inference**).

| Battle Axe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Coal Battle Axe | 0.0 | 4.0 | 5.0 | 60 | 2.0 | 10 |
| Redstone Battle Axe | 1.0 | 6.0 | 7.0 | 250 | 6.0 | 60 |
| Lapis Battle Axe | 1.0 | 6.0 | 7.0 | 250 | 6.0 | 60 |
| Emerald Battle Axe | 3.0 | 10.0 | 11.0 | 1561 | 8.0 | 60 |
| Enriched Obsidian Battle Axe | 2.0 | 8.0 | 9.0 | 5200 | 6.0 | 30 |
| Infused Lava Battle Axe | 3.0 | 10.0 | 11.0 | 3000 | 10.0 | 60 |
| Guardian Battle Axe | 5.0 | 14.0 | 15.0 | 6000 | 14.0 | 70 |
| Super Star Battle Axe | 5.0 | 14.0 | 15.0 | 6000 | 14.0 | 70 |
| Ender Dragon Battle Axe | 5.0 | 14.0 | 15.0 | 6000 | 14.0 | 70 |
| Slayer's Battle Axe | 7.0 | 18.0 | 19.0 | 9001 | 20.0 | 100 |

All attack at **1.0/s**. **Special ability:** none — the battle axes have stats only.

> [!info] Sourced
> `armorplus-1.20.1-20.2.3.jar`: `APBattleAxeItem`, `APToolType` (BATTLE_AXE 4.0 / −3.0), `APToolProperties`.

## Blood Magic

**Sentient Axe** (`bloodmagic:soulaxe`) — the highest base attack of the five Sentient tools (attack modifier **8 + will bonus**), attack speed −3.0 inactive or −2.9 active. It attunes to one Demon Will aspect carried in your inventory for a **level 1–7** bonus (right-click or your first hit recalculates), adds the cached mining bonus on axe blocks, and drops Monster Souls of its aspect on kills; Corrosive withers targets, Vengeful adds movement speed in the main hand and Steadfast grants Absorption on kill. Full tables are on [[Sentient tools]].

> [!info] Sourced
> [[Sentient tools]] — `ItemSentientAxe.java`, `BMItemTier.java`.

## Botania and MythicBotany

| Axe | Item id | Notes |
|---|---|---|
| Manasteel Axe | `botania:manasteel_axe` | Manasteel tier; 60 mana per durability |
| Elementium Axe | `botania:elementium_axe` | Elementium tier; sidegrade |
| Terra Truncator | `botania:terra_axe` | Terrasteel; fells whole trees (`TERRA_TRUNCATOR`) |
| Alf Truncator | `mythicbotany:alfsteel_axe` | Alfsteel; 4,600 durability, 200 mana per durability |

**What makes them special:**

- **Terra Truncator** — fells a whole tree from the log you break: a breadth-first search up to **32 blocks**, with leaves limited to **3 steps** from the trunk, breaking **10 blocks per tick**. It stops while you are sneaking or carrying an active **Stone of Temperance**. There is no separate mana cost: each log or leaf costs durability, paid at 100 mana per point when you carry mana. With a **Ring of Loki** cursor set, sneaking also makes it break at every stored cursor.
- **Elementium Axe** — decapitates: a finishing blow on a Zombie or Skeleton variant, Creeper, Piglin or player can leave a head or skull. Unlike ordinary axes it accepts **Looting**, which raises the chance.
- **Manasteel Axe** — right-click places a sapling from your inventory.
- **Alf Truncator** — MythicBotany's tier above the Terra Truncator (4,600 durability, 200 mana per durability point). It extends `TerraTruncatorItem`, so it keeps the same whole-tree felling ability and rules (sneaking or an active Stone of Temperance stops it).

> [!info] Sourced
> `Botania-1.20.1-456-FORGE.jar`: `BotaniaAPIImpl$ItemTier`, `TerraTruncatorItem`, lexicon `entries/tools/{terra_axe,elf_gear,mana_gear}.json` and lang `botania.page.*`; `MythicBotany-1.20.1-4.0.4.jar` `AlfsteelAxe`; [[Mana spending tools]].

## Cyclic

Axe baselines in the registration: Sandstone, Crystal and Emerald **5.0 / −3.0**; Copper and Amethyst **6.0 / −3.1**. Attack modifier = baseline + tier bonus (**My inference**).

| Axe | Baseline | Bonus | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---|---:|---:|---:|---:|---:|
| Sandstone Axe | 5.0 / −3.0 | 0.5 | 5.5 | 6.5 | 1.0 | 151 |
| Copper Axe | 6.0 / −3.1 | 1.5 | 7.5 | 8.5 | 0.9 | 190 |
| Amethyst Axe | 6.0 / −3.1 | 2.1 | 8.1 | 9.1 | 0.9 | 255 |
| Emerald Axe | 5.0 / −3.0 | 4.5 | 9.5 | 10.5 | 1.0 | 1593 |
| Crystal Axe | 5.0 / −3.0 | 10.5 | 15.5 | 16.5 | 1.0 | 6244 |

**Special ability:** none — Cyclic axes have stats only.

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `ItemRegistry` axe lambdas (`AxeItem(ToolMats.X, 5.0/−3.0 or 6.0/−3.1)`), `MaterialRegistry$ToolMats`.

## Draconic Evolution

Energy-powered, durability **0**. `EquipCfg` defaults: `axeDamageMultiplier` **9.0**, `axeSwingSpeedMultiplier` **1.0**; harvest speed base 10/15/25/50; energy harvest 256/block, energy attack 1024. **What makes it special:** it takes the Draconium, Wyvern, Draconic and Chaotic module tiers (AOE, Damage, Energy, Mining Stabilizer, the tree-harvest modules and more), opened with the **Tool Modules** key (Shift+C by default). Modules: [[Draconic Evolution]], [[Armor and weapon upgrades#Draconic Evolution]].

> [!info] Sourced
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `EquipCfg`, `ModularAxe`, lang `item.draconicevolution.item_*_{aoe,energy,damage,mining_stability,tree_harvest}`; `config/brandon3055/DraconicEvolution.cfg`.

## Ender Dragon Loot and ifeu

| Axe | Tier | Baseline | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---|---:|---:|---:|---:|---:|
| Dragon Axe | Dragon (4/2785/11.0/5.0/20) | 1.0 / −2.8 | 6.0 | 7.0 | 1.2 | 2785 |
| Dragon Star Axe | Dragon Star (5/4096/18.0/7.0/25) | 5.0 / −3.0 | 12.0 | 13.0 | 1.0 | 4096 |

**Special ability:** none — the Dragon and Dragon Star axes add only the flavour tooltip ("A powerful axe resonating with void power.").

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonAxeItem` (`AxeItem(tier, 1.0, −2.8)`), `DragonPicaxeItem$1`; `ifeu-1.20.1-2.5.000.jar`: `IFEUTiers.DRAGON_STAR`, `IFEUContents` lambda `static$12` (AxeItem, 5.0, −3.0).

## Just Dire Things

`BaseAxe(tier, 7.0, −2.5)` → attack modifier 7.0 + bonus, **1.5/s**, durability = tier uses.

| Axe | Attack dmg | Tooltip | Durability | Abilities (registered) |
|---|---:|---:|---:|---|
| Ferricore Axe | 9.5 | 10.5 | 500 | Tree Feller, Leaf Breaker |
| Blazegold Axe | 10.0 | 11.0 | 1440 | Tree Feller, Leaf Breaker, Auto Smelter, Lava Repair |
| Celestigem Axe | 11.0 | 12.0 | 1561 | Tree Feller, Leaf Breaker, Auto Smelter, Drops Teleporter |
| Eclipse Alloy Axe | 12.0 | 13.0 | 2561 | Tree Feller, Leaf Breaker, Auto Smelter, Drops Teleporter, Instant Break |

**What the abilities do.** Installed in a smithing table; Shift-right-click a held axe opens its settings, and the bind key (**V**) switches the tool on or off:

- **Tree Feller** (passive) — breaking a piece of wood also breaks adjacent matching wood blocks, so a whole tree comes down in one swing (chopping a whole tree takes a little longer than one block).
- **Leaf Breaker** (active) — right-click a leaves block to break the adjacent leaf blocks too.
- **Hammer** (passive) — breaks an area around the block you mine (3×3 → 7×7 by tier; see [[Pickaxes#Just Dire Things]]).
- **Auto Smelter** (passive), **Drops Teleporter** (bind an inventory with Shift-right-click; drops teleport there), **Lava Repair** (drop in lava), **Instant Break** (instant, energy scales with hardness) — as on [[Pickaxes#Just Dire Things]].

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `FerricoreAxe`, `BlazegoldAxe`, `CelestigemAxe`, `EclipseAlloyAxe` constructors (`BaseAxe(GooTier, 7.0, −2.5)` + `registerAbility`), `GooTier`, lang `justdirethings.ability.*` and `justdirethings.*.detailtext`, patchouli `entries/upgrade_{treefeller,leafbreaker,hammer,...}.json`.

## Mekanism Tools

Axe damage/speed per material from the material defaults; modifier = axe damage + tier bonus.

| Axe | Baseline (dmg / speed) | Bonus | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---|---:|---:|---:|---:|---:|
| Bronze Axe | 7.0 / −3.0 | 2.0 | 9.0 | 10.0 | 1.0 | 375 |
| Lapis Lazuli Axe | 4.0 / −2.9 | 1.0 | 5.0 | 6.0 | 1.1 | 128 |
| Osmium Axe | 8.0 / −3.3 | 4.0 | 12.0 | 13.0 | 0.7 | 1024 |
| Refined Glowstone Axe | 6.0 / −2.9 | 2.0 | 8.0 | 9.0 | 1.1 | 384 |
| Refined Obsidian Axe | 7.0 / −2.9 | 8.0 | 15.0 | 16.0 | 1.1 | 4096 |
| Steel Axe | 7.0 / −3.0 | 3.0 | 10.0 | 11.0 | 1.0 | 500 |

**Special ability:** none beyond the tier stats.

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `BaseMekanismMaterial` (`getAxeDamage`, `getAxeAtkSpeed`), material defaults, `ItemMekanismAxe`.

## Mystical Agriculture and Mystical Adaptations

`BaseAxeItem(tier)` is `AxeItem(tier, 6.0, −3.0)` → 6.0 + bonus, 1.0/s.

| Axe | Bonus | Attack dmg | Tooltip | Durability | Mining speed |
|---|---:|---:|---:|---:|---:|
| Inferium Axe | 4.0 | 10.0 | 11.0 | 2000 | 9.0 |
| Prudentium Axe | 6.0 | 12.0 | 13.0 | 2800 | 11.0 |
| Tertium Axe | 10.0 | 16.0 | 17.0 | 4000 | 14.0 |
| Imperium Axe | 14.0 | 20.0 | 21.0 | 6000 | 19.0 |
| Supremium Axe | 21.0 | 27.0 | 28.0 | infinite* | 25.0 |
| Awakened Supremium Axe | 26.0 | 32.0 | 33.0 | infinite* | 30.0 |
| Insanium Axe | 31.0 | 37.0 | 38.0 | infinite* | 35.0 |

\* **Infinite durability** on Supremium, Awakened Supremium and Insanium: tier uses −1 → `maxDamage` −1 → `canBeDepleted()` false → the axe can never take damage (see [[Tools#How to read a tool's stats]]).

**What makes them special:**

- **Infinite durability (Supremium, Awakened Supremium, Insanium).** The tier's `getUses()` is −1, so the item's `maxDamage` is −1 and vanilla `ItemStack.hurt` returns false; no durability bar and no Unbreakable enchantment needed. Inferium–Imperium use 2000 / 2800 / 4000 / 6000 durability. **Sourced.**
- **Augments at the Tinkering Table.** Each Essence axe is `ITinkerable` and accepts the `TOOL` and `AXE` augment types; **1 slot** on Inferium–Supremium, **2 slots** on Awakened Supremium and Insanium. **Mining AOE I–V** applies to axes as well as pickaxes and shovels — 3×3 at I up to 11×11 at V, min gear tiers 2 / 3 / 4 / 5 / 6, and sneaking negates it; Mining AOE V (11×11) is Mystical Adaptations and needs **Insanium** (tinkerable tier 6).
- **Woodcutter** (Mystical Adaptations, GEAR TIER 6, axe type) — **Insanium axe only**: breaks an entire tree (lang: "Breaks an entire tree."; `WoodcutterAugment.onBlockStartBreak`).
- **Repair.** Essence tools can be repaired in an Anvil with their Essence Ingot (mod guide).

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `ModItemTier` (SUPREMIUM/AWAKENED_SUPREMIUM uses −1), `ModItems` (slots 1, or 2 for Awakened Supremium), `EssenceAxeItem` (TYPES `TOOL`, `AXE`), `ModAugments` (`MiningAOEAugment` tiers 2–5, ranges 1–4), guide text `book.mysticalagriculture.entry.mining_aoe_augment`; `Cucumber-1.20.1-7.0.16.jar` `BaseAxeItem` (6.0, −3.0); `mysticaladaptations-1.20.1-1.0.1.jar` `ModItemTier.INSANIUM` (uses −1), `ModItems` (Insanium axe slots 2, tinkerable tier 6), `WoodcutterAugment` (tier 6, `AugmentType.AXE`), `ModAugments` (Mining AOE V, tier 6, range 5), lang `augment.mysticaladaptations.woodcutter.description`.

## NeoECOAE

Axes are registered in `NEItems` on the `NEToolTier` tiers (Aluminum 2/250/6.0/2.0/14; Aluminum Alloy 2/500/6.0/2.0/14; Tungsten 3/1700/8.0/3.0/10; Black Tungsten Alloy 4/2500/9.9/4.0/15), with the vanilla axe constructor family. Exact constructor arguments were not re-read; use the tier table. **Special ability:** none beyond the tier stats.

> [!info] Sourced
> `neoecoae-20.5.10.jar`: `NEToolTier`, `NEItems`.

## ProjectE

`PEAxe` baseline **5.0**, speed **−3.0** → DM 8.0 (tooltip 9.0), RM 9.0 (10.0); 1.0/s. Chargeable; charge modifiers 12 / 14; durability 0 (never takes damage). **Right-click** calls `ToolHelper.stripLogsAOE`, stripping logs in an area around the clicked block that grows with the current charge (`WorldHelper.getBroadBox(pos, direction, charge)`); charge also adds to mining speed.

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `EnumMatterType`, `PEAxe` (AxeItem 5.0, −3.0), `ToolHelper`.

## Re-Avaritia

Constructor baselines (attack, speed modifier): Blaze **10.0 / −10.0**, Crystal **25.0 / −25.0**, Infinity **100.0 / −50.0**; tier bonuses 25 / 50 / 100. The classes override attributes.

| Axe | Item id | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---|---:|---:|---:|
| Blaze Bush Axe | `avaritia:blaze_axe` | 35.0 | 36.0 | −6.0 |
| Crystal Axe | `avaritia:crystal_axe` | 75.0 | 76.0 | −21.0 |
| Nature's Ruin (`infinity_axe`) | `avaritia:infinity_axe` | 200.0 | 201.0 | −46.0 |

**What makes them special:**

- **Nature's Ruin** (`infinity_axe`) — **indestructible** (`IUndamageable`; `isDamageable` returns false). **Sneak-right-click** toggles its **Range Break** mode (lang `tooltip.avaritia.tool.infinity_axe_range = Range Break`); while active, mining calls `ToolUtils.destroyTree` (fells the tree) within the `axe_break_range` config. Its lang description is "Desolate nature!".
- **Blaze Bush Axe** — sneak-right-click toggles **Smelt**; while active, breaking a log drops a piece of **Refined Coal** instead of the log. The item description reads "Burn the forest, and the wood turns into charcoal." It is switchable (`ISwitchable`).
- **Crystal Axe** — hitting a player who is blocking with a shield disables the shield (event 30) and damages it by 2, with a use cooldown. Description: "Breaks rocks, shatters shields."

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar`: `ModToolTiers`; `BlazeAxeItem`, `CrystalAxeItem`, `InfinityAxeItem` constructors; lang `infinity_axe` etc.

## Redstone Arsenal

**Flux Axe** (`redstone_arsenal:flux_axe`): `FluxAxeItem(tier, 6.5, −3.0)` → attack modifier 9.0 (tier bonus 2.5), tooltip 10.0, 1.0/s; durability 0, 800,000 FE, 10,000 FE/t; Quelled / Empowered modes. Its attack damage applies only while it has FE (`hasEnergy`); Quelled / Empowered is the FE mode switch (`IMultiModeFluxItem`).

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `ModItems` (`FluxAxeItem(tier, 6.5, −3.0)`), `FluxAxeItem` (`IMultiModeFluxItem`).

## Thermal Extra

Standard axe baseline **5.0 / −3.0** (`AxeItemCoFH(tier, 5.0, −3.0)` in `ToolSetObject`). Attack modifier = 5.0 + bonus (**My inference**).

| Axe | Bonus | Attack dmg | Tooltip | Durability | Mining speed | Harvest |
|---|---:|---:|---:|---:|---:|---:|
| Signalum Axe | 3.5 | 8.5 | 9.5 | 1751 | 8.5 | 4 |
| Lumium Axe | 3.5 | 8.5 | 9.5 | 1751 | 8.5 | 4 |
| Enderium Axe | 4.5 | 9.5 | 10.5 | 1961 | 9.5 | 5 |
| Soul Infused Axe | 3.5 | 8.5 | 9.5 | 1751 | 8.5 | 4 |
| Twinite Axe | 5.0 | 10.0 | 11.0 | 2001 | 10.0 | 4 |
| Shellite Axe | 5.5 | 10.5 | 11.5 | 2001 | 10.5 | 4 |
| Dragonsteel Axe | 6.0 | 11.0 | 12.0 | 2001 | 11.0 | 4 |
| Abyssal Axe | 6.5 | 11.5 | 12.5 | 2001 | 11.5 | 4 |

**Special ability:** none — the Thermal Extra axes have stats only.

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `ThermalExtraTiers`, `ExtraTier`, `ToolSetObject` (`lambda$new$0` AxeItemCoFH(tier, 5.0, −3.0)).

## Twilight Forest and Cataclysm

- **Twilight Forest** axes: Ironwood Axe, Steeleaf Axe, Knightmetal Axe ("Extra damage to unarmored targets"), Diamond Minotaur Axe and Gold Minotaur Axe (tooltip "Extra damage while charging"; `MinotaurAxeItem` uses `AxeItem`).
- **Cataclysm** Black Steel Axe (`cataclysm:black_steel_axe`), Black Steel tier (3/750/8.0/2.0/25).

**Special ability:** none — the plain Ironwood, Steeleaf and Black Steel axes have stats only (the Minotaur axes' tooltips are in the list above).

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar`: `twilightforest.item.MinotaurAxeItem`, lang `item.twilightforest.knightmetal_axe.desc`, `minotaur_axe.desc`; `L_Enders_Cataclysm-3.31.jar` `Tooltier`.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Tiers, baselines, abilities | Primary mod files via `javap` / `unzip`; not measured in game |
| `net.minecraft.world.item.Items`, `AxeItem`, `DiggerItem`, `Tiers` | Vanilla figures | Primary decompiled game classes |
| `config/advancednetherite-common.toml`, `config/cyclic.toml`, `config/brandon3055/DraconicEvolution.cfg` | Pack config readings | Primary pack files |
| [[Sentient tools]], [[Mana spending tools]], [[Armor and weapon upgrades]] | Blood Magic, Botania, upgrade chains | Vault notes |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Armor and weapon upgrades]]

Back to [[Home]].
