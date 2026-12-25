---
type: index
title: Tools
summary: "Every tool category in Project Infinity 0.1, one page per category: stats by mod, attack values and special abilities."
keywords:
  - tools
  - pickaxe
  - shovel
  - sword
  - axe
  - hoe
  - paxel
  - hammer
  - excavator
  - sickle
  - scythe
  - drill
  - wrench
  - tool stats
  - tool tiers
  - durability
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - index
---

# Tools

> [!abstract] In one line
> Every tool category in Project Infinity 0.1, one page per category: stats by mod, attack values and special abilities.

This is the cross-mod tool reference for Project Infinity 0.1 (0.0.53.3). Each **tool category** has its own page: what the category is, which mods add tools to it, the stats of each tool and the special abilities it carries. The numbers were read from the mod jars in the local 0.0.53.3 instance (`mods/`), the pack's config files and the mods' own code; nothing here was measured in a running world. Arithmetic (attack values worked out from a constructor baseline plus the tier bonus) is marked **My inference**. Every tool entry states its features and special abilities; a tool with none beyond its stats says so.

## On this page

- [[#The categories]]
- [[#Signature abilities by tool]]
- [[#How to read a tool's stats]]
- [[#Tier tables at a glance]]
- [[#Special ability systems at a glance]]
- [[#Sources]]
- [[#Related]]

## The categories

| Category | Page | What it is |
|---|---|---|
| Swords | [[Swords]] | Melee weapons: every `SwordItem` (and the mod swords built on it) |
| Pickaxes | [[Pickaxes]] | `PickaxeItem` tools, including AIOTs and the modded "pickaxe" weapons |
| Shovels | [[Shovels]] | `ShovelItem` tools |
| Axes | [[Axes]] | `AxeItem` tools and battle axes |
| Hoes | [[Hoes]] | `HoeItem` tools |
| Paxels and multi-tools | [[Paxels and multi-tools]] | Tools that cover several categories: paxels, AIOTs, mattocks, spaxels, the Salt Instrument |
| Hammers and excavators | [[Hammers and excavators]] | Area-digging tools: hammers, excavators, Ex Deorum hammers, ore hammers |
| Sickles and scythes | [[Sickles and scythes]] | Harvest tools: Mystical Agriculture and Thermal Extra sickles/scythes, the Sentient Scythe, Cyclic scythes |
| Drills and powered tools | [[Drills]] | FE/air-powered mining tools: Actually Additions drill, Infinity Drill, Jackhammer, Atomic Disassembler, Meka-Tool |
| Ranged weapons | [[Ranged weapons]] | Bows, crossbows and tridents |
| Wrenches and utility tools | [[Wrenches and utility tools]] | Wrenches, shears and the small utility items |

## Signature abilities by tool

Most tools are stats. These are the named ones whose behaviour is something other than a bigger swing — the first stop when you want to know what an exotic tool actually does. Each category page carries the full description next to the tool's stats.

| Tool | Category page | What makes it special |
|---|---|---|
| Terra Shatterer (Botania) | [[Pickaxes#Botania and MythicBotany]] | Stores mana; **sneak-right-click** toggles its area ability — 3×3 at rank B (1,000,000 mana), 5×5 at A, 7×7 at S, 9×9 at SS. Rank doesn't change mining speed; the ability drains mana while on |
| Terra Blade / Thundercaller / Starcaller (Botania) | [[Swords#Botania and MythicBotany]] | Terra Blade: a full-strength swing fires a mana beam; Thundercaller: chain lightning in a crowd; Starcaller: calls a falling star on the point you look at |
| Terra Truncator (Botania) | [[Axes#Botania and MythicBotany]] | Fells a whole tree (up to 32 blocks, leaves 3 steps deep, 10 blocks per tick); sneaking or an active Stone of Temperance stops it |
| Elementium tool set (Botania) | [[Pickaxes#Botania and MythicBotany]], [[Shovels#Botania]], [[Axes#Botania and MythicBotany]], [[Hoes#Twilight Forest, Cataclysm, Botania and Blood Magic]], [[Ranged weapons#Botania]] | Pickaxe voids common blocks, shovel clears falling blocks above, axe decapitates (takes Looting), hoe moistens farmland, shears shear sheep in an area, sword boosts Pixies |
| Vitreous Pickaxe (Botania) | [[Pickaxes#Botania and MythicBotany]] | A cheap Silk Touch: glass drops as an item |
| Sentient tools (Blood Magic) | [[Pickaxes#Blood Magic]], [[Swords#Blood Magic]], [[Axes#Blood Magic]], [[Shovels#Blood Magic]], [[Sickles and scythes#Blood Magic Sentient Scythe]] | Attune to your carried Demon Will at level 1–7; **right-click** recalculates; the aspect sets bonus damage, attack speed and a rider (Wither, movement speed, absorption, or nothing extra) |
| Actually Additions Drill | [[Drills#Actually Additions Drill]] | 5 upgrade slots: Speed I–III, Silk Touch, Fortune I–II, Area I (3×3) / II (5×5), Block Placing; sneaking disables the area break |
| Infinity Drill / Hammer / Trident (Industrial Foregoing) | [[Drills#Industrial Foregoing Infinity Drill]], [[Hammers and excavators#Industrial Foregoing Infinity Hammer]], [[Ranged weapons#Industrial Foregoing]] | Seven tiers; area grows with tier; **Sneak + Right-click** opens the GUI; runs on biofuel; drops teleport to you; the hammer beheads and its right-click shatters a cone |
| Pneumatic Jackhammer | [[Drills#PneumaticCraft Jackhammer]] | Drill-bit tier unlocks dig modes: 1×1, 1×2, 1×3, 3×3 (cross), 3×3 (full), Veinminer (ores/logs), Veinminer (full); Silk Touch / Fortune books swap in its GUI |
| Atomic Disassembler | [[Drills#Mekanism Atomic Disassembler]] | Slow / Fast / Vein Mining modes (vein mining is off in this pack) |
| Meka-Tool | [[Drills#Mekanism Meka-Tool]] | Modules: Vein Mining (with Extended mode), Blasting (area), Excavation Escalation, Silk Touch, Attack Amplification, Teleportation, Energy |
| Just Dire Things tools | [[Pickaxes#Just Dire Things]] and the Just Dire Things section on each category page | Installable abilities in a smithing table: Hammer 3×3 → 7×7, Tree Feller, Ore Miner, Ore Scanner / X-Ray, Auto Smelter, Drops Teleporter, Sky Sweeper, Lawnmower, Instant Break, Lava Repair |
| Draconic Evolution tools | [[Pickaxes#Draconic Evolution]] and the Draconic Evolution section on each category page | OP-energy powered (durability 0); modules — AOE, Damage, Energy, Mining Stabilizer, Tree Harvester |
| Re-Avaritia tools | [[Swords#Re-Avaritia]], [[Pickaxes#Re-Avaritia]], [[Shovels#Re-Avaritia]], [[Axes#Re-Avaritia]], [[Hoes#Re-Avaritia]], [[Ranged weapons#Re-Avaritia and Avaritia Expand]] | Mode toggles: **Slaughter** (Sword of the Cosmos), **Range Dig** (World Breaker), **Range/Endest Pearl Attack** (Planet Eater), **Range Break** (Nature's Ruin), **Range** (Eternal Fertility), **Smelt**, **Fortune X / Silk Touch**; the Crystal Pickaxe mines Bedrock; Infinity-tier tools are **indestructible** (`IUndamageable`; Re-Avaritia's `ItemStackMixin` cancels `hurtAndBreak`) |
| ProjectE tools | [[Swords#ProjectE]], [[Pickaxes#ProjectE]], [[Shovels#ProjectE]], [[Hammers and excavators#ProjectE]], [[Hoes#ProjectE]] | No durability; a **Charge** bar adds to mining speed (and sword damage and sweep); the Extra Function key runs an area attack; modes include Slay Hostile / Slay All and 3x Tallshot / Wideshot / Longshot |
| Allthemodium Alloy tools | [[Shovels#Allthemodium]], [[Pickaxes#Allthemodium]], [[Axes#Allthemodium]], [[Swords#Allthemodium]], [[Paxels and multi-tools#Allthemodium Alloy Paxel]] | **Indestructible** (tooltip "Indestructible"; `canBeDepleted()` returns false). The Alloy Paxel is also a hoe and shears, with 1.4× / 1.8× / 1.9× / 3.0× speed multipliers |
| Mystical Agriculture Essence tools | [[Pickaxes#Mystical Agriculture and Mystical Adaptations]] and the Mystical Agriculture section on each category page | **Supremium, Awakened Supremium and Insanium tools have infinite durability** (tier uses −1 → cannot be damaged). Augments at the Tinkering Table: 1 slot on Inferium–Supremium, **2 slots on Awakened Supremium and Insanium**; **Mining AOE I–V** (3×3 → 11×11; pickaxe/axe/shovel/paxel), **Pathing AOE I–IV** (3×3 → 9×9; shovel/paxel), **Tilling AOE I–V** (3×3 → 11×11; hoe), **Attack AOE I–IV** (3×3 → 9×9; sword), **Woodcutter** (Insanium axe, fells a tree), Strength I–IV (sword) |
| Redstone Arsenal Flux tools | [[Hammers and excavators#Redstone Arsenal]] and the Redstone Arsenal section on each category page | FE-powered (800,000 FE); Quelled / Empowered mode — Empowered spends FE for the flux effect (Flux Slash, Shockwave, Flux Arrow) |
| Cyclic mattocks, scythes and swords | [[Paxels and multi-tools#Cyclic mattocks]], [[Sickles and scythes#Cyclic scythes]], [[Swords#Cyclic]] | Mattocks mine 3×3 (Netherite 5×3) across dirt and stone; special swords shoot an Ender Pearl or a slowness / weakness splash; scythes harvest areas by block tag |
| Cataclysm weapons | [[Swords#Cataclysm]], [[Pickaxes#Cataclysm]] | Right-click abilities: Infernal Forge AOE, Void Forge rune fan, Incinerator charged flame strike, Soul Render phantom halberds, Annihilator charged AOE |
| Twilight Forest specials | [[Ranged weapons#Twilight Forest]], [[Swords#Twilight Forest]] | Ender Bow teleports you to the arrow, Seeker Bow homes, Tri-Bow fires three arrows, Fiery Sword burns, Knightmetal hurts armoured targets |
| Actually Additions AIOT | [[Paxels and multi-tools#Actually Additions AIOTs]] | Axe, hoe, pickaxe and shovel in one; takes sword-compatible enchantments; right-click is an iron axe then hoe, sneak-right-click an iron shovel |

## How to read a tool's stats

- **Durability** is the tier's `getUses()`. A usage value of **−1** (Mystical Agriculture's Supremium, Awakened Supremium and Insanium tiers) gives the item `maxDamage` **−1**. Vanilla `Item.canBeDepleted()` is `maxDamage > 0`, so it is false; `ItemStack.isDamageableItem()` is false and `ItemStack.hurt` returns false without changing the item. The tool has **infinite durability** — no durability bar, no damage, and no Unbreakable enchantment needed. **Sourced** — `ModItemTier.SUPREMIUM`/`AWAKENED_SUPREMIUM` and Mystical Adaptations `ModItemTier.INSANIUM` return −1; `TieredItem` passes tier uses to `Item.Properties.defaultDurability`, and the vanilla checks are in `Item`/`ItemStack` (Forge 47.4.29). A mod can also make a tool indestructible by overriding those checks: Allthemodium's Alloy tools return false from `canBeDepleted()` and show "Indestructible"; Re-Avaritia's Infinity-tier tools implement `IUndamageable`, for which the mod's `ItemStackMixin` cancels `hurtAndBreak` (several also return false from `isDamageable()`).
- **Harvest level** is the tier's `getLevel()`: vanilla **0** wood/gold, **1** stone, **2** iron, **3** diamond, **4** netherite; modded tiers go to **5** and above. Forge sorts modded tiers with `TierSortingRegistry`.
- **Mining speed** is the tier's `getSpeed()` and is the speed multiplier against blocks the tool is correct for. A few mods multiply it again in the item class (Advanced Netherite does; see its section).
- **Attack damage** in the tables is the vanilla **attack-damage modifier**: `item baseline + tier.getAttackDamageBonus()`. The in-game tooltip adds the player's **1** base attack damage, so the number on screen is the table value **+ 1**. Where a mod's tool is not a plain vanilla constructor, the baseline is given and the arithmetic is marked **My inference**.
- **Attack speed** in attacks per second is `4.0 + the attack-speed modifier` (vanilla sword −2.4 → **1.6/s**, pickaxe −2.8 → **1.2/s**, shovel −3.0 → **1.0/s**).
- **Enchantability** is the tier's `getEnchantmentValue()`.
- Tiers below are the `Tier` the mod builds for its tools; every tool of that material shares the tier row.

## Tier tables at a glance

### Minecraft (vanilla 1.20.1)

From `net.minecraft.world.item.Tiers` in the 1.20.1 game jar.

| Tier | Harvest level | Durability | Mining speed | Attack bonus | Enchantability |
|---|---:|---:|---:|---:|---:|
| Wooden | 0 | 59 | 2.0 | 0.0 | 15 |
| Stone | 1 | 131 | 4.0 | 1.0 | 5 |
| Iron | 2 | 250 | 6.0 | 2.0 | 14 |
| Diamond | 3 | 1561 | 8.0 | 3.0 | 10 |
| Golden | 0 | 32 | 12.0 | 0.0 | 22 |
| Netherite | 4 | 2031 | 9.0 | 4.0 | 15 |

### Modded tiers

| Mod | Tier | Harvest | Durability | Speed | Attack bonus | Enchant | Note |
|---|---|---:|---:|---:|---:|---:|---|
| **Advanced Netherite** | Netherite-Iron | 4 | 2281 | 1.0 × 12 | 4.0 | 15 | `breaking_speed_multipliers` ×12 |
| | Netherite-Gold | 4 | 2313 | 1.0 × 20 | 4.0 | 25 | ×20 |
| | Netherite-Emerald | 4 | 2651 | 1.0 × 29 | 5.0 | 20 | ×29 |
| | Netherite-Diamond | 4 | 3092 | 1.0 × 39 | 5.0 | 15 | ×39 |
| **Allthemodium** | Allthemodium | 5 | 15000 | 10.0 | 11.0 | 85 | identical for all four tiers |
| | Vibranium | 5 | 15000 | 10.0 | 11.0 | 85 | |
| | Unobtainium | 5 | 15000 | 10.0 | 11.0 | 85 | |
| | Alloy | 5 | 15000 | 10.0 | 11.0 | 85 | |
| **ArmorPlus** | Coal | 1 | 60 | 2.0 | 0.0 | 10 | |
| | Redstone | 2 | 250 | 6.0 | 1.0 | 60 | |
| | Lapis | 2 | 250 | 6.0 | 1.0 | 60 | |
| | Emerald | 3 | 1561 | 8.0 | 3.0 | 60 | |
| | Obsidian | 3 | 5200 | 6.0 | 2.0 | 30 | |
| | Infused Lava | 4 | 3000 | 10.0 | 3.0 | 60 | |
| | Guardian | 4 | 6000 | 14.0 | 5.0 | 70 | |
| | Super Star | 4 | 6000 | 14.0 | 5.0 | 70 | |
| | Ender Dragon | 4 | 6000 | 14.0 | 5.0 | 70 | |
| | Slayer | 5 | 9001 | 20.0 | 7.0 | 100 | |
| **Thermal Extra** | Signalum | 4 | 1751 | 8.5 | 3.5 | 14 | |
| | Lumium | 4 | 1751 | 8.5 | 3.5 | 14 | |
| | Enderium | 5 | 1961 | 9.5 | 4.5 | 15 | |
| | Soul Infused | 4 | 1751 | 8.5 | 3.5 | 14 | |
| | Twinite | 4 | 2001 | 10.0 | 5.0 | 16 | |
| | Shellite | 4 | 2001 | 10.5 | 5.5 | 16 | |
| | Dragonsteel | 4 | 2001 | 11.0 | 6.0 | 16 | |
| | Abyssal | 4 | 2001 | 11.5 | 6.5 | 16 | |
| **Mystical Agriculture** | Inferium | 3 | 2000 | 9.0 | 4.0 | 12 | |
| | Prudentium | 3 | 2800 | 11.0 | 6.0 | 14 | |
| | Tertium | 4 | 4000 | 14.0 | 9.0 | 16 | |
| | Imperium | 4 | 6000 | 19.0 | 13.0 | 18 | |
| | Supremium | 5 | −1 | 25.0 | 20.0 | 20 | **infinite durability** (uses −1) |
| | Awakened Supremium | 5 | −1 | 30.0 | 25.0 | 22 | **infinite durability** |
| | Soulium | 0 | 400 | 5.0 | 3.0 | 15 | |
| **Mystical Adaptations** | Insanium | 6 | −1 | 35.0 | 30.0 | 24 | **infinite durability** |
| **Mekanism Tools** | Bronze | 2 | 375 | 7.0 | 2.0 | 10 | axe 7.0 / −3.0 |
| | Lapis Lazuli | 1 | 128 | 9.0 | 1.0 | 32 | axe 4.0 / −2.9 |
| | Osmium | 2 | 1024 | 4.0 | 4.0 | 14 | axe 8.0 / −3.3 |
| | Refined Glowstone | 3 | 384 | 15.0 | 2.0 | 20 | axe 6.0 / −2.9 |
| | Refined Obsidian | 4 | 4096 | 12.0 | 8.0 | 18 | axe 7.0 / −2.9 |
| | Steel | 3 | 500 | 8.0 | 3.0 | 16 | axe 7.0 / −3.0 |
| **Just Dire Things** | Ferricore | 2 | 500 | 7.0 | 2.5 | 15 | |
| | Blazegold | 3 | 1440 | 12.0 | 3.0 | 22 | |
| | Celestigem | 4 | 1561 | 10.0 | 4.0 | 18 | |
| | Eclipse Alloy | 5 | 2561 | 16.0 | 5.0 | 25 | |
| **Botania** | Manasteel | 3 | 300 | 6.2 | 2.0 | 20 | |
| | Elementium | 3 | 720 | 6.2 | 2.0 | 20 | |
| | Terrasteel | 4 | 2300 | 9.0 | 4.0 | 26 | |
| **AE2** | Certus / Nether Quartz tools | 2 | 250 | 6.0 | 2.0 | 14 | = `Tiers.IRON` exactly |
| | Fluix | 2 | 750 | 7.2 | 2.4 | 14 | IRON ×3 uses, ×1.2 speed and bonus |
| **Ender Dragon Loot** | Dragon | 4 | 2785 | 11.0 | 5.0 | 20 | |
| **ifeu** | Dragon Star | 5 | 4096 | 18.0 | 7.0 | 25 | |
| **NeoECOAE** | Aluminum | 2 | 250 | 6.0 | 2.0 | 14 | |
| | Aluminum Alloy | 2 | 500 | 6.0 | 2.0 | 14 | |
| | Tungsten | 3 | 1700 | 8.0 | 3.0 | 10 | |
| | Black Tungsten Alloy | 4 | 2500 | 9.9 | 4.0 | 15 | |
| **Re-Avaritia** | Blaze | 7777 | 7777 | 25.0 | 25.0 | 77 | |
| | Crystal | 8888 | 8888 | 50.0 | 50.0 | 888 | |
| | Infinity | 9999 | 9999 | 100.0 | 100.0 | 9999 | |
| **Redstone Arsenal** | Flux-Infused | 4 | 0 | 8.0 | 2.5 | 18 | energy tool: 800,000 FE buffer |
| **ProjectE** | Dark Matter | 4 | 0 | 14.0 | 3.0 | 0 | not enchantable |
| | Red Matter | 5 | 0 | 16.0 | 4.0 | 0 | charge modifier 12 / 14 |
| **Twilight Forest** | Ironwood | 2 | 512 | 6.5 | 2.0 | 25 | |
| | Fiery | 4 | 1024 | 9.0 | 4.0 | 10 | |
| | Steeleaf | 3 | 131 | 8.0 | 3.0 | 9 | |
| | Knightmetal | 3 | 512 | 8.0 | 3.0 | 8 | |
| | Giant | 1 | 1024 | 4.0 | 1.0 | 5 | |
| | Ice | 0 | 32 | 1.0 | 3.5 | 5 | |
| | Glass | 0 | 1 | 1.0 | 36.0 | 30 | |
| **Cataclysm** | Ancient Metal / Black Steel | 3 | 750 | 8.0 | 2.0 | 25 | |
| | Monstrosity | 4 | 2800 | 9.0 | 4.0 | 25 | |
| | Cursium / Ignitium / Scylla | 4 | 2800 | 9.0 | 2.0 | 16 | |
| **NuclearCraft** | Tough | 8 | 10000 | 12.0 | 10.0 | 22 | |
| | Thorium | 7 | 10000 | 10.0 | 6.0 | 18 | |
| | QNP | 9 | 50000 | 20.0 | 14.0 | 25 | |
| **EnderIO** | Dark Steel | 3 | 2000 | 8.0 | 3.0 | 25 | |
| **Aether Dragon** | Crystalite | 3 | 500 | 2.0 | 6.0 | 20 | |
| **Blood Magic** | Sentient | 4 | 520 | 6.0 | 2.0 | 50 | see [[Sentient tools]] |
| **Cyclic** | Netherbrick | 2 | 141 | 9.0 | 1.0 | 24 | arithmetic on vanilla tiers |
| | Sandstone | 1 | 151 | 3.0 | 0.5 | 16 | |
| | Copper | 1 | 190 | 5.0 | 1.5 | 12 | |
| | Amethyst | 2 | 255 | 6.2 | 2.1 | 24 | |
| | Emerald | 3 | 1593 | 16.0 | 4.5 | 23 | bonus from `cyclic.items.emerald.damage` |
| | Gem Obsidian (Crystal) | 4 | 6244 | 32.0 | 10.5 | 23 | bonus from `cyclic.items.obsidian.damage` |
| **Draconic Evolution** | Draconium / Wyvern / Draconic / Chaotic | — | 0 | 10 / 15 / 25 / 50 | 1.125 / 1.25 / 1.75 / 2.5 | 12 / 15 / 25 / 35 | energy tools; see page |

> [!info] Sourced — tier tables
> Minecraft: `client-1.20.1-20230612.114412-srg.jar` → `net.minecraft.world.item.Tiers` (static initialiser: level, uses, speed, attack bonus, enchant value). Modded tiers: each mod jar's tier class read with `javap -c` from the local 0.0.53.3 instance — Advanced Netherite `ModToolTiers` + `Config$ToolProperties`; Allthemodium `ToolTiers`; ArmorPlus `APToolProperties` / `APToolType`; Thermal Extra `ThermalExtraTiers` / `ExtraTier`; Mystical Agriculture `ModItemTier`, Mystical Adaptations `ModItemTier`, Mystical Agradditions `ModItemTier`; Mekanism Tools `BaseMekanismMaterial` and the six material-default classes; Just Dire Things `GooTier`; Botania `BotaniaAPIImpl$ItemTier`; AE2 `QuartzToolType$1` / `FluixToolType$1`; Ender Dragon Loot `DragonPicaxeItem$1`; ifeu `IFEUTiers`; NeoECOAE `NEToolTier`; Re-Avaritia `ModToolTiers`; Redstone Arsenal `ModItems.MATERIAL_FLUX_METAL`; ProjectE `EnumMatterType`; Twilight Forest `TwilightItemTier`; Cataclysm `Tooltier`; NuclearCraft `Tiers`; EnderIO `ArmoryItems.DARK_STEEL_TIER`; Aether Dragon `AetherTier`; Cyclic `MaterialRegistry$ToolMats` + `config/cyclic.toml`; Draconic Evolution `EquipCfg` (pack config `config/brandon3055/DraconicEvolution.cfg` holds −99, the "use internal default" marker); Blood Magic `BMItemTier` (see [[Sentient tools]]).

## Special ability systems at a glance

| Mod | System | Where |
|---|---|---|
| Just Dire Things | Installable **abilities** in a smithing table (Hammer, Tree Feller, Ore Miner, Auto Smelter, Flight and more) | Per-tool ability lists on its category pages; full upgrade list in [[Armor and weapon upgrades#Just Dire Things]] |
| Draconic Evolution | **Modules** (AOE, Damage, Energy, Mining Stabilizer, Tree Harvest, etc.) on Wyvern/Draconic/Chaotic tools | [[Draconic Evolution]] and [[Armor and weapon upgrades#Draconic Evolution]] |
| Botania / MythicBotany | Tools spend **mana** from carried mana items instead of only durability; Terra Shatterer ranks D–SS widen its area | [[Mana spending tools]] |
| Blood Magic | **Sentient** tools attune to Demon Will; levels 1–7 change damage, speed and effects | [[Sentient tools]] |
| Mystical Agriculture | **Infinite durability** from Supremium up (tier uses −1); **augments** installed at the Tinkering Table (1 slot, 2 on Awakened Supremium and Insanium); scythes and sickles have a fixed area range | [[Armor and weapon upgrades#Mystical Agriculture and Mystical Adaptations]] |
| Mekanism | MekaSuit-style **modules** on the Meka-Tool; Atomic Disassembler modes | [[Mekanism]] and [[Drills]] |
| ProjectE | **Charge** bar (adds to mining speed and damage) and **modes** (Standard / 3x Tallshot / 3x Wideshot / 3x Longshot) | [[Swords]], [[Pickaxes]] |
| Redstone Arsenal | **Quelled / Empowered** mode; FE-powered tools | [[Swords]], [[Pickaxes]], [[Hammers and excavators]] |
| Actually Additions | **Drill upgrades** (Speed, Fortune, Silk Touch, Area, Block Placing) and AIOTs | [[Tools and Gear]] |
| Re-Avaritia | Switchable modes: Kill all (sword), Hammer (pickaxe), Destroyer (shovel), Range (axe), Sow (hoe), Blade Slash (crystal sword) | [[Swords]] etc. |
| PneumaticCraft | Jackhammer **drill bits** unlock dig modes | [[Drills]] |

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 Prism instance `mods/` jars (`Project Infinity 0.1-0.0.52.1` folder, all 373 jars read 24 Dec 2026) | Every tier value, constructor baseline, ability list and tooltip quoted in this section | Primary mod files, read directly with `javap` / `unzip`; no in-game run |
| `net.minecraft.world.item.Tiers`, `DiggerItem`, `SwordItem`, `AxeItem`, `HoeItem`, `Items` (client 1.20.1 srg jar) | Vanilla tiers, baselines and attack/speed formulas | Primary decompiled game classes |
| Pack files in the instance: `config/cyclic.toml`, `config/Mekanism/gear.toml`, `config/pneumaticcraft-common.toml`, `config/brandon3055/DraconicEvolution.cfg`, `config/advancednetherite-common.toml` | Config readings | Primary pack files |
| Mod lang files in the jars (`assets/<mod>/lang/en_us.json`) | Display names and tooltip texts | Primary mod files |
| Existing vault notes: [[Mana spending tools]], [[Sentient tools]], [[Tools and Gear]], [[Armor and weapon upgrades]] | Botania, Blood Magic and Actually Additions tool detail | Vault notes, already verified |
| `MysticalAgriculture-1.20.1-7.0.24.jar` `ModItems`, `ModAugments`, `Essence*Item`, augment classes; `MysticalAdaptations-1.20.1-1.0.1.jar` `ModItems`, `ModAugments`, `ModItemTier` | Tool augment slots (1 / 2), tinkerable tiers and AOE augment sizes; infinite durability of Supremium+ | Primary mod files, `javap` (25 Dec 2026) |
| `allthemodium-1.20.1-47.1.25-2.5.8.jar` Alloy tool classes; `Re-Avaritia-forge-1.20.1-1.4.5.jar` Infinity tool classes + `IUndamageable` | Indestructible tools and Alloy Paxel behaviour | Primary mod files, `javap` (25 Dec 2026) |
| [Minecraft Wiki — Tool](https://minecraft.wiki/w/Tool) | Vanilla attack-speed and attack-damage conventions | Community wiki |

## Related

- [[Armor and weapon upgrades]] — the upgrade path for the same gear
- [[Vault map]]
- [[Home]]

Back to [[Home]].
