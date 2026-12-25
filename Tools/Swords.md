---
type: reference
title: Swords
summary: "Every sword in Project Infinity 0.1 by mod: attack damage, attack speed, durability and special abilities."
keywords:
  - sword
  - swords
  - blade
  - melee
  - attack damage
  - katana
  - morning star
  - soul render
  - crystal sword
  - infinity sword
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - sword
---

# Swords

> [!abstract] In one line
> Every sword in Project Infinity 0.1 by mod: attack damage, attack speed, durability and special abilities.

All pages in this set follow the same stat conventions; see [[Tools#How to read a tool's stats]]. In the tables, **Attack dmg** is the attribute modifier (`baseline + tier attack bonus`); the number on the game tooltip is **+1** (the player's base 1). **Attacks/s** is `4.0 + the attack-speed modifier`. Values derived from a constructor baseline plus a tier bonus are **My inference** (vanilla arithmetic).

## On this page

- [[#Minecraft (vanilla)]]
- [[#Advanced Netherite]]
- [[#ArmorPlus]]
- [[#Allthemodium]]
- [[#AE2]]
- [[#Blood Magic]]
- [[#Botania and MythicBotany]]
- [[#Cataclysm]]
- [[#Cyclic]]
- [[#Draconic Evolution]]
- [[#Ender Dragon Loot and ifeu]]
- [[#EnderIO]]
- [[#Just Dire Things]]
- [[#Mekanism Tools]]
- [[#Mystical Agriculture and Mystical Adaptations]]
- [[#NeoECOAE]]
- [[#ProjectE]]
- [[#Re-Avaritia]]
- [[#Redstone Arsenal]]
- [[#Thermal Extra]]
- [[#Twilight Forest]]
- [[#Aether Dragon]]
- [[#Sources]]

## Minecraft (vanilla)

Vanilla sword baseline **3** and speed modifier **−2.4** (`SwordItem`); every tier adds its attack bonus.

| Sword | Tier bonus | Attack dmg | Tooltip | Durability | Enchant |
|---|---:|---:|---:|---:|---:|
| Wooden Sword | 0 | 3 | 4 | 59 | 15 |
| Stone Sword | 1 | 4 | 5 | 131 | 5 |
| Iron Sword | 2 | 5 | 6 | 250 | 14 |
| Diamond Sword | 3 | 6 | 7 | 1561 | 10 |
| Golden Sword | 0 | 3 | 4 | 32 | 22 |
| Netherite Sword | 4 | 7 | 8 | 2031 | 15 |

All vanilla swords attack at **1.6/s**. Netherite is a smithing upgrade of diamond (see [[Armor and weapon upgrades#Minecraft (vanilla)]]). No vanilla sword has a special ability beyond the standard sweep attack.

## Advanced Netherite

Sword baselines from the mod registration: Netherite-Iron **3**, Netherite-Gold **4**, Netherite-Emerald **4**, Netherite-Diamond **5**; speed **−2.4**; tier bonuses 4.0 / 4.0 / 5.0 / 5.0.

| Sword | Attack dmg | Tooltip | Attacks/s | Durability | Enchant | Special |
|---|---:|---:|---:|---:|---:|---|
| Netherite-Iron Sword | 7 | 8 | 1.6 | 2281 | 15 | + chance of extra mob drops |
| Netherite-Gold Sword | 8 | 9 | 1.6 | 2313 | 25 | + chance of extra mob drops |
| Netherite-Emerald Sword | 9 | 10 | 1.6 | 2651 | 20 | + chance of extra mob drops |
| Netherite-Diamond Sword | 10 | 11 | 1.6 | 3092 | 15 | + chance of extra mob drops |

**Special ability — additional mob drops.** The sword tooltip lists a chance for an extra drop: an Ender Pearl from Endermen, a Gold Ingot from Piglins, Gold Nugget(s) from Zombified Piglins and a Phantom Membrane from Phantoms. The `additional_drops.enableAdditionalMobDrops` option in `config/advancednetherite-common.toml` is **true** in this pack.

> [!info] Sourced
> `advancednetherite-forge-2.1.3-1.20.1.jar`: `com.autovw.advancednetherite.core.ModItems` (sword baselines 3/4/4/5, −2.4), `ModToolTiers` (level, durability, attack bonus, enchantability), `AdvancedSwordItem`, lang keys `tooltip.advancednetherite.sword.additional_*`; `config/advancednetherite-common.toml` `[common.additional_drops]`.

## ArmorPlus

ArmorPlus builds a sword as `SwordItem(tier, (int)(tier.getAttackDamageBonus() + APToolType.SWORD.getDmg()), APToolType.SWORD.getAttackSpeed())`; `APToolType.SWORD` has damage **2.0** and speed **−1.5** (2.5 attacks/s). The resulting attack modifier is `floor(tier bonus + 2.0) + tier bonus` (**My inference** from the bytecode).

| Sword | Tier bonus | Attack dmg | Tooltip | Attacks/s | Durability | Enchant |
|---|---:|---:|---:|---:|---:|---:|
| Coal Sword | 0.0 | 2 | 3 | 2.5 | 60 | 10 |
| Redstone Sword | 1.0 | 4 | 5 | 2.5 | 250 | 60 |
| Lapis Sword | 1.0 | 4 | 5 | 2.5 | 250 | 60 |
| Emerald Sword | 3.0 | 8 | 9 | 2.5 | 1561 | 60 |
| Enriched Obsidian Sword | 2.0 | 6 | 7 | 2.5 | 5200 | 30 |
| Infused Lava Sword | 3.0 | 8 | 9 | 2.5 | 3000 | 60 |
| Elder's Spike (Guardian Sword) | 5.0 | 12 | 13 | 2.5 | 6000 | 70 |
| King's Bone (Super Star Sword) | 5.0 | 12 | 13 | 2.5 | 6000 | 70 |
| The Dragon Slayer (Ender Dragon Sword) | 5.0 | 12 | 13 | 2.5 | 6000 | 70 |
| The Forbidden Blade (Slayer Sword) | 7.0 | 16 | 17 | 2.5 | 9001 | 100 |

ArmorPlus also has **battle axes** (in [[Axes]]) and maces; the swords have no on-hit ability in this list beyond their stats.

> [!info] Sourced
> `armorplus-1.20.1-20.2.3.jar`: `com.sofodev.armorplus.registry.item.tool.APSwordItem` (baseline = tier bonus + `APToolType.SWORD.getDmg()`, f2i), `APToolType` (SWORD 2.0 / −1.5), `APToolProperties` (the tier table), lang `item.armorplus.*_sword` names.

## Allthemodium

All four Allthemodium tiers share the same `ForgeTier` values: harvest level **5**, durability **15000**, mining speed **10.0**, attack bonus **11.0**, enchantability **85**. Sword baselines are set per tier in `ModRegistry`: Allthemodium **4 / +1.5**, Vibranium **10 / +2.8**, Unobtainium **16 / +3.2**, Alloy **35 / +5.0** (attack-damage modifier / attack-speed modifier). Attack modifier = baseline + **11**; the tooltip adds one more.

| Sword | Baseline | Attack dmg | Tooltip | Attacks/s (code figure) |
|---|---:|---:|---:|---:|
| Allthemodium Sword | 4 | 15 | 16 | 5.5 |
| Vibranium Sword | 10 | 21 | 22 | 6.8 |
| Unobtainium Sword | 16 | 27 | 28 | 7.2 |
| Allthemodium Alloy Blade (`alloy_sword`) | 35 | 46 | 47 | 9.0 |

Atk speed figures are the raw `4.0 + modifier`; see the tier table note — these are extreme values from the code. Allthemodium tools also carry custom `isCorrectToolForDrops`/`getDestroySpeed` overrides for their tiers. **What makes it special:** the **Allthemodium Alloy Blade** (`AlloySword`) is **indestructible** — its tooltip reads "Indestructible" and `canBeDepleted()` returns false. The other Allthemodium swords have no special ability.

> [!info] Sourced
> `allthemodium-1.20.1-47.1.25-2.5.8.jar`: `com.thevortex.allthemodium.material.ToolTiers` (ForgeTier(5,15000,10.0,11.0,85) for all four); `com.thevortex.allthemodium.registry.ModRegistry` lambdas for `allthemodium_sword` (4, 1.5), `vibranium_sword` (10, 2.8), `unobtainium_sword` (16, 3.2), `alloy_sword` (35, 5.0); `AlloySword`.

## AE2

The quartz tools use the **Iron** tier exactly; Fluix multiplies Iron's uses by 3, speed and bonus by 1.2 (durability 750, speed 7.2, **attack bonus 2.4**, harvest 2, enchant 14). Sword baseline **3**, speed **−2.4**.

| Sword | Attack bonus | Attack dmg | Tooltip | Durability | Attacks/s |
|---|---:|---:|---:|---:|---:|
| Certus Quartz Sword | 2.0 | 5 | 6 | 250 | 1.6 |
| Nether Quartz Sword | 2.0 | 5 | 6 | 250 | 1.6 |
| Fluix Sword | 2.4 | 5.4 | 6.4 | 750 | 1.6 |

The quartz swords are smithing-upgraded to Fluix (`quartz_sword` tag → Fluix Block + Fluix Upgrade Template); see [[Armor and weapon upgrades#Smaller sets and single items]]. **Special ability:** none beyond the tier stats.

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar`: `appeng.items.tools.quartz.QuartzToolType$1` (delegates every method to `Tiers.IRON`), `appeng.items.tools.fluix.FluixToolType$1` (uses ×3, speed ×1.2, bonus ×1.2), `QuartzSwordItem` (3, −2.4), `FluixSwordItem` (3, −2.4).

## Blood Magic

The **Sentient Sword** (`bloodmagic:soulsword`) has attack modifier **5 + will bonus**, speed **−2.4**, durability **520**, tier harvest 4, efficiency 6.0, attack bonus 2.0, enchantability 50. Its damage, speed and aspect effects scale with Demon Will level 1–7 and are fully tabulated on [[Sentient tools]].

**What makes it special:** the Sentient Sword is Blood Magic's will collector. It totals one Demon Will aspect carried in your inventory into a **level 1–7** (16 → 4,000 will) and caches that level's bonus damage and attack speed; **right-click** (or your first hit) recalculates. On top of the level bonuses, the attuned aspect sets a rider: **Corrosive** adds Wither on hit, **Destructive** trades speed for the highest damage, **Vengeful** adds movement speed while the sword is in your main hand, and **Steadfast** grants Absorption on kill. Kills with the sword drop Monster Souls of the attuned aspect, and Looting rolls extra souls. Full tables are on [[Sentient tools]].

> [!info] Sourced
> [[Sentient tools]] — `ItemSentientSword.java`, `BMItemTier.java`, `SentientTooltipHelper.java`.

## Botania and MythicBotany

| Sword | Item id | Tier | Notes |
|---|---|---|---|
| Manasteel Sword | `botania:manasteel_sword` | Manasteel (bonus 2.0, 300 dur) | baseline 3 / −2.4; 60 mana per durability point |
| Elementium Sword | `botania:elementium_sword` | Elementium (bonus 2.0, 720 dur) | same; Elementium sidegrade |
| Terra Blade | `botania:terra_sword` | Terrasteel (bonus 4.0, 2300 dur) | full-strength swing fires a green mana beam (100-mana burst, 33 mana/hit); 100 mana per durability |
| Thundercaller | `botania:thunder_sword` | Terrasteel | upgraded Terra Blade; 60 mana per durability; chains lightning |
| Starcaller | `botania:star_sword` | Terrasteel | upgraded Terra Blade; 120 mana per durability |
| Alf Blade | `mythicbotany:alfsteel_sword` | Alfsteel | extends the Terra Blade; 4,600 durability; 200 mana per durability |

All Botania tiers and the mana-cost rules are on [[Mana spending tools#Terra tools and durability-priced gear]] and [[Mana spending tools#MythicBotany's mana tools in this pack]].

**What makes them special:**

- **Terra Blade** — at full swing the sword fires a green mana beam that deals as much as a melee hit (a 100-mana burst, 33 mana per hit); the swing itself costs durability, paid at 100 mana per point. The lexicon puts its raw power on par with a Netherite Sword.
- **Thundercaller** — the Terra Blade upgrade that trades the ranged beam for a **chain of lightning**: an attack in a crowd zaps nearby hostile mobs as well as the target. 60 mana per durability point.
- **Starcaller** — the other Terra Blade upgrade: each swing **summons a falling star** at the point you are looking at, damaging whatever stands there. 120 mana per durability point.
- **Elementium Sword** — while held, it increases the chance a **Pixie** spawns when you are hit (even with no Elementium armour worn) and strengthens any Pixies spawned.
- **Manasteel Sword** — the plain Manasteel tier: 60 mana per durability point, no special ability.
- **Alf Blade** — MythicBotany's smithing upgrade of the Terra Blade: 4,600 durability, 200 mana per durability point.

> [!info] Sourced
> `Botania-1.20.1-456-FORGE.jar`: `BotaniaAPIImpl$ItemTier` (Manasteel 300/6.2/2.0/3/20; Elementium 720/6.2/2.0/3/20; Terrasteel 2300/9.0/4.0/4/26), `ManasteelSwordItem` (3, −2.4), `TerraBladeItem`, `StarcallerItem`, `ThundercallerItem`, lexicon `entries/tools/{terra_sword,mana_gear,elf_gear}.json` and lang `botania.page.*`; `MythicBotany-1.20.1-4.0.4.jar` `AlfsteelSword`; [[Mana spending tools]].

## Cataclysm

**Black Steel Sword** (`cataclysm:black_steel_sword`) uses the Black Steel tier (level 3, durability 750, speed 8.0, attack bonus 2.0, enchant 25; baseline standard 3 / −2.4). Cataclysm's named weapons have their own tooltip abilities:

| Weapon | Ability (lang tooltip) |
|---|---|
| Soul Render | Rush of Render; sneak-use summons Phantom Halberds in a spiral |
| The Incinerator | Hold right-click 3 s to charge; release summons a flame strike in the direction you face (items may be lost in the explosion) |
| The Annihilator | Higher critical damage; two-handed charge 2 s for AOE damage |
| The Immolator | Critical damage to targets with Blazing Brand; two-handed 2 s charge summons a Flame strike |
| Final Fractal | Deals 3% of the target's maximum health as additional damage |
| Zweiender | Deals 200% damage when attacking from behind |

> [!info] Sourced
> `L_Enders_Cataclysm-3.31.jar`: `com.github.L_Ender.cataclysm.items.Tooltier` (Black Steel 3/750/8.0/2.0/25, etc.), lang `item.cataclysm.*.desc` strings; existing Cataclysm sections of [[Armor and weapon upgrades#Cataclysm (L_Ender's Cataclysm)]].

## Cyclic

Six material swords (`amethyst`, `copper`, `crystal`, `emerald`, `netherbrick`, `sandstone`) use Cyclic's computed tiers (see [[Tools#Tier tables at a glance]]) and the standard sword baseline 3 / −2.4. Attack modifier = 3 + tier bonus; **My inference** from the `SwordItem(tier, 3, −2.4)` registrations.

| Sword | Tier bonus | Attack dmg | Tooltip | Durability |
|---|---:|---:|---:|---:|
| Netherbrick Sword | 1.0 | 4 | 5 | 141 |
| Sandstone Sword | 0.5 | 3.5 | 4.5 | 151 |
| Copper Sword | 1.5 | 4.5 | 5.5 | 190 |
| Amethyst Sword | 2.1 | 5.1 | 6.1 | 255 |
| Emerald Sword | 4.5 | 7.5 | 8.5 | 1593 |
| Crystal Sword (`crystal_sword`) | 10.5 | 13.5 | 14.5 | 6244 |

Three special swords are unique items: **Sword of Evasion** (`cyclic:sword_ender`) — unbreakable, block to fire an Ender Pearl; **Sword of Decay** (`cyclic:sword_slowness`) — unbreakable, block to fire a Slowness splash potion; **Sword of Atrophy** (`cyclic:sword_weakness`) — unbreakable, block to fire a Weakness splash potion. The six plain material swords have no special ability.

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar`: `MaterialRegistry$ToolMats` (computed ForgeTier definitions), `ItemRegistry` lambdas (`SwordItem(tier, 3, −2.4)`), lang `item.cyclic.sword_*.guide`/`.tooltip`.

## Draconic Evolution

Wyvern, Draconic and Chaotic swords are modular, energy-powered tools. `EquipCfg` internal defaults (pack config sets −99 = use default) give:

| Tier | Base attack dmg | Base swing speed | Enchant | Sword damage × | Sword swing × | Harvest speed |
|---|---:|---:|---:|---:|---:|---:|
| Draconium | 1.125 | 1.125 | 12 | 7.0 | 1.6 | 10.0 |
| Wyvern | 1.25 | 1.25 | 15 | 7.0 | 1.6 | 15.0 |
| Draconic | 1.75 | 1.5 | 25 | 7.0 | 1.6 | 25.0 |
| Chaotic | 2.5 | 2.0 | 35 | 7.0 | 1.6 | 50.0 |

The sword's damage and swing speed are the base values × the multipliers (config comments: "applied to the base attack damage/speed"); durability is **0** — the tools are powered by OP energy (energy harvest 256 per block, energy attack 1024 per damage unit). They carry **modules** in the Draconium, Wyvern, Draconic and Chaotic tiers: **Damage** (+attack damage), **Energy** (capacity and transfer), **AOE** (an attack radius covering a 100° arc in the direction you look) and the shared tool/armour modules. Hold the sword and press the **Tool Modules** key (Shift+C by default). Full module list and the fusion chain: [[Draconic Evolution]] and [[Armor and weapon upgrades#Draconic Evolution]].

> [!info] Sourced
> `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`: `com.brandon3055.draconicevolution.init.EquipCfg` (defaults in comments: draconium/wyvern/draconic/chaotic damage, swing speed, harvest speed, enchantability, multipliers, energyHarvest 256, energyAttack 1024), `items.equipment.ModularSword`, `DETier` (uses 0), lang `item.draconicevolution.item_*_{damage,energy,aoe}` and `item_prop.draconicevolution.attack_aoe.*`; `config/brandon3055/DraconicEvolution.cfg` (−99 values).

## Ender Dragon Loot and ifeu

| Sword | Tier | Attack bonus | Baseline | Attack dmg | Tooltip | Attacks/s | Durability |
|---|---|---:|---:|---:|---:|---:|---:|
| Dragon Sword (`ender_dragon_loot:dragon_sword`) | Dragon (4/2785/11.0/5.0/20) | 5.0 | 3 / −2.8 | 8 | 9 | 1.2 | 2785 |
| Dragon Star Sword (`ifeu:dragon_star_sword`) | Dragon Star (5/4096/18.0/7.0/25) | 7.0 | 3 / −2.4 | 10 | 11 | 1.6 | 4096 |

The Dragon Sword is slower than a vanilla sword (−2.8 rather than −2.4). Both are smithing/crafting upgrades of the vanilla sword chain — see [[Armor and weapon upgrades#Ender Dragon Loot]]. **Special ability:** none — the Dragon and Dragon Star swords add only the flavour tooltip ("A powerful blade resonating with void power.").

> [!info] Sourced
> `ender_dragon_loot-1.20.1.jar`: `DragonSwordItem` (constructor passes 3, −2.8), `DragonPicaxeItem$1` (tier: 2785 uses, 11.0 speed, 5.0 bonus, level 4, enchant 20); `ifeu-1.20.1-2.5.000.jar`: `IFEUTiers.DRAGON_STAR` (5/4096/18.0/7.0/25), `IFEUContents` lambda `static$15` (SwordItem, 3, −2.4).

## EnderIO

**The Ender** (`enderio:dark_steel_sword`) uses the Dark Steel tier (3/2000/8.0/3.0/25); constructor `SwordItem(tier, 3, −2.4)` → attack modifier 6, tooltip 7, 1.6 attacks/s, durability 2000. **What makes it special:** it has a **7% chance on kill** to drop the victim's head as a skull (`DarkSteelSwordItem.hurtEnemy` → `getSkull`; a killed player drops a player head carrying their SkullOwner name).

> [!info] Sourced
> `EnderIO-1.20.1-6.2.18-beta-all.jar`: `com.enderio.armory.common.init.ArmoryItems` (DARK_STEEL_TIER ForgeTier(3, 2000, 8.0, 3.0, 25); `dark_steel_sword` lang "The Ender"), `DarkSteelSwordItem` (3, −2.4).

## Just Dire Things

Swords are `SwordItem(tier, 3, −2.0)` → attack modifier **3 + bonus**, attacks/s **2.0** (speed modifier −2.0), durability = tier uses. Abilities are installed at a smithing table and toggled with a hotkey; the full upgrade list is in [[Armor and weapon upgrades#Just Dire Things]].

| Sword | Tier bonus | Attack dmg | Tooltip | Durability | Abilities (registered on the item) |
|---|---:|---:|---:|---:|---|
| Ferricore Sword | 2.5 | 5.5 | 6.5 | 500 | Mob Scanner |
| Blazegold Sword | 3.0 | 6 | 7 | 1440 | Mob Scanner, Lava Repair, Cauterize Wounds, Auto Smoker |
| Celestigem Sword | 4.0 | 7 | 8 | 1561 | Mob Scanner, Cauterize Wounds, Drops Teleporter, Auto Smoker |
| Eclipse Alloy Sword | 5.0 | 8 | 9 | 2561 | Mob X-Ray, Cauterize Wounds, Drops Teleporter, Auto Smoker |

**What the abilities do** (installed in a smithing table; Shift-right-click a held sword to configure it):

- **Mob Scanner** (active) — marks nearby enemies with particles you can see through blocks.
- **Mob X-Ray** (active, Eclipse Alloy) — replaces the Mob Scanner: applies the **Glowing** effect to every nearby living entity, mobs and passive animals alike.
- **Cauterize Wounds** (active, right-click) — heals you instantly for some durability, with a cooldown.
- **Drops Teleporter** — Shift-right-click an inventory to bind it; mob drops teleport straight into it.
- **Auto Smoker** — cooked mob drops come out cooked (beef becomes steak); costs durability.
- **Lava Repair** — drop the sword in lava to repair it.

Ability names as in the lang: `MOBSCANNER` "Mob Scanner", `GLOWING` "Mob X-Ray", `CAUTERIZEWOUNDS` "Cauterize Wounds", `DROPTELEPORT` "Drops Teleporter", `SMOKER` "Auto Smoker", `LAVAREPAIR` "Lava Repair".

> [!info] Sourced
> `Forge-justdirethings-1.2.1.jar`: `com.direwolf20.justdirethings.common.items.tools.FerricoreSword`/`BlazegoldSword`/`CelestigemSword`/`EclipseAlloySword` (constructor `BaseSword(GooTier, 3, −2.0)` + `registerAbility` calls), `GooTier`, lang `justdirethings.ability.*` and `justdirethings.*.detailtext`, patchouli `entries/upgrade_{mobscanner,glowing,cauterizewounds,dropteleport,smoker,lavarepair}.json`.

## Mekanism Tools

Sword baseline from `BaseMekanismMaterial`: damage **3.0**, speed **−2.4**; `SwordItem(tier, 3, −2.4)`, tier bonus appended.

| Sword | Tier bonus | Attack dmg | Tooltip | Durability | Enchant |
|---|---:|---:|---:|---:|---:|
| Bronze Sword | 2.0 | 5 | 6 | 375 | 10 |
| Lapis Lazuli Sword | 1.0 | 4 | 5 | 128 | 32 |
| Osmium Sword | 4.0 | 7 | 8 | 1024 | 14 |
| Refined Glowstone Sword | 2.0 | 5 | 6 | 384 | 20 |
| Refined Obsidian Sword | 8.0 | 11 | 12 | 4096 | 18 |
| Steel Sword | 3.0 | 6 | 7 | 500 | 16 |

All attack at **1.6/s**. **Special ability:** none beyond the tier stats. Paxes are in [[Paxels and multi-tools]].

> [!info] Sourced
> `MekanismTools-1.20.1-10.4.16.80.jar`: `mekanism.tools.common.material.BaseMekanismMaterial` (`getSwordDamage()` 3.0, `getSwordAtkSpeed()` −2.4), material defaults (`BronzeMaterialDefaults` etc. via `m_6609_`/`m_6624_`/`m_6631_`/`m_6604_`/`getCommonEnchantability`), `ItemMekanismSword`.

## Mystical Agriculture and Mystical Adaptations

Cucumber's `BaseSwordItem(tier)` is `SwordItem(tier, 3, −2.4)` → attack modifier 3 + bonus, 1.6 attacks/s.

| Sword | Tier | Bonus | Attack dmg | Tooltip | Durability | Enchant |
|---|---|---:|---:|---:|---:|---:|
| Inferium Sword | Inferium | 4.0 | 7 | 8 | 2000 | 12 |
| Prudentium Sword | Prudentium | 6.0 | 9 | 10 | 2800 | 14 |
| Tertium Sword | Tertium | 9.0 | 12 | 13 | 4000 | 16 |
| Imperium Sword | Imperium | 13.0 | 16 | 17 | 6000 | 18 |
| Supremium Sword | Supremium | 20.0 | 23 | 24 | infinite* | 20 |
| Awakened Supremium Sword | Awakened Supremium | 25.0 | 28 | 29 | infinite* | 22 |
| Insanium Sword | Insanium (Adaptations) | 30.0 | 33 | 34 | infinite* | 24 |

\* **Infinite durability** on Supremium, Awakened Supremium and Insanium: the tier's `getUses()` is **−1**, so `maxDamage` is −1, `canBeDepleted()` is false and the sword can never take damage (see [[Tools#How to read a tool's stats]]). **Sourced** — not an inference.

**What makes them special:**

- **Infinite durability (Supremium, Awakened Supremium, Insanium).** Tier uses −1 → `maxDamage` −1 → vanilla `ItemStack.hurt` returns false; no durability bar, no Unbreakable enchantment needed. Inferium–Imperium use 2000 / 2800 / 4000 / 6000 durability.
- **Augments at the Tinkering Table.** Each Essence sword is `ITinkerable` and accepts the `WEAPON` and `SWORD` augment types; **1 slot** on Inferium–Supremium, **2 slots** on Awakened Supremium and Insanium. Applicable augments:
  - **Attack AOE I–IV** — 3×3 (I, minimum gear tier 3), 5×5 (II, tier 4), 7×7 (III, tier 5), 9×9 (IV, tier 6; Mystical Adaptations, so **Insanium** only); the mod guide describes the Attack AOE augment as increasing the sword's attack radius by up to 6 blocks.
  - **Strength I–IV** — Strength I (tier 3), II (tier 4), III (tier 5; Strength III is the highest in Mystical Agriculture), IV (tier 6; Mystical Adaptations). Gives the mob-effect Strength.
- **Repair.** Essence tools can be repaired in an Anvil with their Essence Ingot (mod guide).

> [!info] Sourced
> `MysticalAgriculture-1.20.1-7.0.24.jar`: `com.blakebr0.mysticalagriculture.lib.ModItemTier` (SUPREMIUM/AWAKENED_SUPREMIUM uses −1), `ModItems` (slots 1, or 2 for Awakened Supremium), `EssenceSwordItem` (TYPES `WEAPON`, `SWORD`), `ModAugments` (`AttackAOEAugment` tiers 3–5 ranges 1–3; `StrengthAugment` tiers 3–5), guide text `book.mysticalagriculture.entry.{attack_aoe_augment,essence_tools}`; `Cucumber-1.20.1-7.0.16.jar` `BaseSwordItem` (3, −2.4); `mysticaladaptations-1.20.1-1.0.1.jar` `ModItemTier.INSANIUM` (6, −1, 35.0, 30.0, 24), `ModItems` (Insanium slots 2, tinkerable tier 6), `ModAugments` (`attack_aoe_iv` tier 6 range 4; `strength_iv` tier 6), lang `augment.mysticaladaptations.{attack_aoe_iv,strength_iv}.description`.

## NeoECOAE

`SwordItem(tier, 3, −2.4)`; attack modifier = 3 + tier bonus.

| Sword | Tier | Bonus | Attack dmg | Tooltip | Durability | Attacks/s |
|---|---|---:|---:|---:|---:|---:|
| Aluminum Sword | Aluminum | 2.0 | 5 | 6 | 250 | 1.6 |
| Aluminum Alloy Sword | Aluminum Alloy | 2.0 | 5 | 6 | 500 | 1.6 |
| Tungsten Sword | Tungsten | 3.0 | 6 | 7 | 1700 | 1.6 |
| Black Tungsten Alloy Sword | Black Tungsten Alloy | 4.0 | 7 | 8 | 2500 | 1.6 |

**Special ability:** none — the NeoECOAE swords have stats only.

> [!info] Sourced
> `neoecoae-20.5.10.jar`: `cn.dancingsnow.neoecoae.all.NEToolTier` (tier values), `NEItems` lambdas (SwordItem, 3, −2.4).

## ProjectE

ProjectE tools are energy/damage-free of durability (the tier reports **0** uses and **0** enchantability; `isBookEnchantable`/`canApplyAtEnchantingTable` return false). The sword constructor passes baseline **9**, speed **−2.4**, then the tier's `attackDamage` bonus is added (`EnumMatterType` attackDamage 3.0 Dark Matter, 4.0 Red Matter). **Charge** (IItemCharge) adds to mining speed/damage: `getDestroySpeed` returns base + `chargeModifier` × charge (chargeModifier 12 / 14). Modes exist for Red Matter weapons: Red Katar (`rm_katar`) — Slay Hostile / Slay All; Red Morningstar (`rm_morning_star`) — Standard / 3x Tallshot / 3x Wideshot / 3x Longshot.

**What makes them special:** no durability — the sword instead has a **Charge** bar, and the charge adds directly to its attack damage and to its sweep hit box (`ChargeAttributeCache` / `getAttributeModifiers`, `getSweepHitBox` inflated by charge). Its **extra-function** key runs an area attack: the Dark Matter Sword hits hostile mobs only, the **Red Matter Sword** switches between **Slay Hostile** and **Slay All** (every entity in range), the **Red Katar** has the same two modes and the **Red Morningstar** has Standard / 3x Tallshot / 3x Wideshot / 3x Longshot for reach.

| Sword | Tier | Attack dmg | Tooltip | Attacks/s | Charge modifier |
|---|---|---:|---:|---:|---:|
| Dark Matter Sword | Dark Matter | 12 | 13 | 1.6 | 12 |
| Red Matter Sword | Red Matter | 13 | 14 | 1.6 | 14 |

> [!info] Sourced
> `ProjectE-1.20.1-PE1.0.1.jar`: `moze_intel.projecte.gameObjs.EnumMatterType` (attackDamage 3.0/4.0, efficiency 14.0/16.0, chargeModifier 12.0/14.0, harvestLevel 4/5; `m_6609_` returns 0, `m_6601_` returns 0), `gameObjs.items.tools.PESword` (SwordItem(tier, 9, −2.4)), `PETool`, `ToolHelper` (`getDestroySpeed` base + chargeModifier × charge), lang `mode.projecte.pick.*`, `mode.projecte.katar.*`, `mode.projecte.morning_star.*`, `key.projecte.charge`, `key.projecte.mode`.

## Re-Avaritia

Re-Avaritia's tools pass extreme constructor baselines; each class also overrides `getAttributeModifiers` with a "Weapon modifier" (confirmed on the pickaxe classes). The tier values are Blaze (uses 7777, speed 25.0, bonus 25.0, ench 77), Crystal (8888, 50.0, 50.0, 888) and Infinity (9999, 100.0, 100.0, 9999). Sword baselines (`SwordItem(tier, int, float)`): Blaze **0 / 0.0**, Crystal **0 / 0.0**, Infinity **900 / 0.0** → attack modifier = baseline + tier bonus; attack speed = 4.0/s.

| Sword | Item id | Attack dmg (base + bonus) | Tooltip | Abilities |
|---|---|---:|---:|---|
| Blaze Skull Sword | `avaritia:blaze_sword` | 25 | 26 | right-click fireball; "Beheads skeletons and scorches them black" |
| Crystal Sword | `avaritia:crystal_sword` | 50 | 51 | right-click **Blade Slash** (entity `avaritia:blade_slash`; config `blade_slash_radius`, `blade_slash_damage`) |
| Sword of the Cosmos (`infinity_sword`) | `avaritia:infinity_sword` | 1000 | 1001 | left-click sweep attack (`ToolUtils.sweepAttack`); right-click toggles **kill mode** (`infinity_sword_kill`, tooltip "Kill all you can see"); config `isSwordAttackEndless`, `sword_attack_range`, `sword_range_damage`, `is_sword_attack_lightning`, `is_sword_attack_explode` |

**What makes them special:**

- **Blaze Skull Sword** — right-click fires a fireball (`Fire Ball`); the item description reads "Beheads skeletons and scorches them black."
- **Crystal Sword** — right-click fires **Blade Slash**, an `avaritia:blade_slash` entity; `blade_slash_radius` and `blade_slash_damage` set its reach and damage. Description: "Blades cut through, shadows vanquish foes."
- **Sword of the Cosmos** — the endgame sword, **indestructible** (`IUndamageable`; `isDamageable` returns false). Left-click sweeps an area (`ToolUtils.sweepAttack`); sneak-right-click toggles **Slaughter** (lang `infinity_sword_kill`), whose tooltip reads "Kill all you can see." The config sets the sweep: `isSwordAttackEndless`, `sword_attack_range`, `sword_range_damage`, `is_sword_attack_lightning`, `is_sword_attack_explode`.

> [!info] Sourced
> `Re-Avaritia-forge-1.20.1-1.4.5.jar`: `committee.nova.mods.avaritia.init.registry.ModToolTiers` (BLAZE/CRYSTAL/INFINITY ForgeTier values), `common.item.tools.blaze.BlazeSwordItem` (SwordItem(BLAZE, 0, 0.0), `fire_ball`), `crystal.CrystalSwordItem` (SwordItem(CRYSTAL, 0, 0.0), `blade_slash`), `infinity.InfinitySwordItem` (SwordItem(INFINITY, 900, 0.0), `onLeftClickEntity`, `infinity_sword_kill`), `InfinityPickaxeItem.getAttributeModifiers` ("Weapon modifier"); lang `tooltip.avaritia.*`, config keys `avaritia.*`.

## Redstone Arsenal

The Flux-Infused tier: harvest 4, durability **0** (energy tool), speed 8.0, **attack bonus 2.5**, enchant 18. Sword baseline `FluxSwordItem(tier, 4, −2.4)` → attack modifier 6.5, tooltip 7.5, 1.6 attacks/s; 800,000 FE buffer, 10,000 FE/t transfer. Two modes: **Quelled** (0) / **Empowered** (1) (`info.redstone_arsenal.mode.0/1`). The class spawns the `FluxSlash` entity (empowered ranged effect) and is FE-powered. **Empowered** is the state that fires the `FluxSlash` (on left-click) and spends FE (`useEnergy`); **Quelled** turns it off.

> [!info] Sourced
> `redstone_arsenal-1.20.1-8.0.1.24.jar`: `init.registries.ModItems` (MATERIAL_FLUX_METAL ItemTierCoFH(4, 0, 8.0, 2.5, 18); register locals 800000, 10000; `lambda$register$10` FluxSwordItem(tier, 4, −2.4)), `common.item.FluxSwordItem` (FluxSlash reference), `IMultiModeFluxItem`, `lang` `info.redstone_arsenal.mode.0/1`.

## Thermal Extra

Eight metals — Signalum, Lumium, Enderium, Soul Infused, Twinite, Shellite, Dragonsteel, Abyssal — each has a sword (`thermal_extra:<metal>_sword`), built on CoFH's `SwordItemCoFH` with baseline **3** and a per-material speed argument (constructor takes a float speed; see `ToolSetObject`). Tier attack bonuses are 3.5 / 3.5 / 4.5 / 3.5 / 5.0 / 5.5 / 6.0 / 6.5, so attack modifier = 3 + bonus (**My inference**).

| Sword | Bonus | Attack dmg | Tooltip | Tier (dur / speed / harvest / ench) |
|---|---:|---:|---:|---|
| Signalum Sword | 3.5 | 6.5 | 7.5 | 1751 / 8.5 / 4 / 14 |
| Lumium Sword | 3.5 | 6.5 | 7.5 | 1751 / 8.5 / 4 / 14 |
| Enderium Sword | 4.5 | 7.5 | 8.5 | 1961 / 9.5 / 5 / 15 |
| Soul Infused Sword | 3.5 | 6.5 | 7.5 | 1751 / 8.5 / 4 / 14 |
| Twinite Sword | 5.0 | 8 | 9 | 2001 / 10.0 / 4 / 16 |
| Shellite Sword | 5.5 | 8.5 | 9.5 | 2001 / 10.5 / 4 / 16 |
| Dragonsteel Sword | 6.0 | 9 | 10 | 2001 / 11.0 / 4 / 16 |
| Abyssal Sword | 6.5 | 9.5 | 10.5 | 2001 / 11.5 / 4 / 16 |

**Special ability:** none — the Thermal Extra swords have stats only.

> [!info] Sourced
> `ThermalExtra-3.3.3-1.20.1.jar`: `mrthomas20121.thermal_extra.init.ThermalExtraTiers` (static register calls), `util.ExtraTier` (fields level, uses, speed, attackDamageBonus, enchantmentValue), `item.ToolSetObject` (`lambda$new$4` SwordItemCoFH(tier, int 3, float)), lang items.

## Twilight Forest

Fiery, Knightmetal, Ice and Glass swords pass `SwordItem(tier, 3, −2.4)`; the other Twilight swords use the same baseline family.

| Sword | Tier (dur / speed / bonus / harvest / ench) | Attack dmg | Tooltip | Ability |
|---|---|---:|---:|---|
| Ironwood Sword | Ironwood (512/6.5/2.0/2/25) | 5 | 6 | — |
| Steeleaf Sword | Steeleaf (131/8.0/3.0/3/9) | 6 | 7 | — |
| Knightmetal Sword | Knightmetal (512/8.0/3.0/3/8) | 6 | 7 | + extra damage to **armored** targets |
| Fiery Sword | Fiery (1024/9.0/4.0/4/10) | 7 | 8 | burns targets |
| Giant's Sword (`giant_sword`) | Giant (1024/4.0/1.0/1/5) | 4 | 5 | — |
| Glass Sword | Glass (1/1.0/36.0/0/30) | 39 | 40 | creative mode only |
| Ice Sword | Ice (32/1.0/3.5/0/5) | 6.5 | 7.5 | — |

All attack at 1.6/s. Upgrades/reaches: Ironwood/Steeleaf/Knightmetal/Fiery come from the Twilight loot progression; Fiery can be made from iron gear + Fiery Vials — see [[Armor and weapon upgrades#Twilight Forest]].

> [!info] Sourced
> `twilightforest-1.20.1-4.3.2508-universal.jar`: `twilightforest.util.TwilightItemTier` (ForgeTier values), `item.FierySwordItem`, `KnightmetalSwordItem`, `IceSwordItem`, `GlassSwordItem`, `GiantSwordItem` (SwordItem(tier, 3, −2.4)), lang `item.twilightforest.*.desc`.

## Aether Dragon

| Sword | Item id | Tier | Attack dmg | Tooltip | Ability |
|---|---|---|---:|---:|---|
| Crystalite Sword | `aether_dragon:crystalitesword` | Crystalite (uses 500, speed 2.0, bonus 6.0, lvl 3, ench 20) | 9 | 10 | Active: Regeneration V, cooldown 14 s |
| Spirit Sword | `aether_dragon:spiritsword` | — (a `ShieldItem` with 800 durability) | — | — | Active: Slow Falling + Regeneration + Jump Boost, cooldown 2 s |

Crystalite sword is `SwordItem(tier, 3, −2.4)` → 9 modifier, 1.6/s. The Spirit Sword is a shield-shaped item despite its name.

> [!info] Sourced
> `aether_dragon-1.4.3.jar`: `com.aetherdragon.item.AetherTier` (uses, speed, damage, level, enchantmentValue; constructor 500, 2.0, 6.0, 3, 20), `CrystaliteSwordItem` (SwordItem(tier, 3, −2.4)), `SpiritSwordItem` (extends ShieldItem; durability 800); lang `tooltip.aether_dragon.crystalitesword`, `tooltip.aether_dragon.spiritsword`.

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 Prism instance `mods/` jars (read 24 Dec 2026) | Every tier, baseline, ability list and tooltip in this note | Primary mod files, read with `javap`/`unzip`; not measured in game |
| `net.minecraft.world.item.Tiers`, `SwordItem`, `DiggerItem`, `Items` (client 1.20.1 srg jar) | Vanilla tiers and sword baseline/speed | Primary decompiled game classes |
| Pack files: `config/advancednetherite-common.toml`, `config/brandon3055/DraconicEvolution.cfg` | Advanced Netherite drop perks; Draconic Evolution −99 defaults | Primary pack files |
| [[Sentient tools]], [[Mana spending tools]], [[Armor and weapon upgrades]] | Blood Magic, Botania, upgrade chains | Vault notes |
| [Minecraft Wiki — Sword](https://minecraft.wiki/w/Sword) | Vanilla attack-speed convention | Community wiki |

## Related

- [[Tools]] — index and tier tables
- [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]] · [[Wrenches and utility tools]]
- [[Armor and weapon upgrades]]

Back to [[Home]].
