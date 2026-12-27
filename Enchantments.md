---
type: reference
title: Enchantments
summary: "Every enchantment loaded in Project Infinity 0.0.53.3 — what each one does, its pack max level, loot cap, rarity and availability — plus the pack's enchantment rules."
keywords:
  - enchantments
  - enchantment
  - all enchantments
  - list of enchantments
  - what does this enchantment do
  - max enchantment level
  - vanilla enchantments
  - apotheosis enchantments
  - cyclic enchantments
  - enderio enchantments
  - armorplus enchantments
  - twilight forest enchantments
  - reaper
  - vwooping
  - shared pain
  - capturing
  - holding
  - enchantment library
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-26
tags:
  - reference
  - enchanting
  - enchantments
---

# Enchantments

> [!abstract] In one line
> Every enchantment loaded in Project Infinity 0.0.53.3 — what each one does, its pack max level, loot cap, rarity and availability — plus the pack's enchantment rules.

Every enchantment registered in the 0.0.53.3 instance — **106** across twelve sources — and what it does. The register comes from the pack's Apotheosis config (`config/apotheosis/enchantments.cfg`), which writes a block for every loaded enchantment; the effects are the mods' own wording (`enchantment.<id>.desc` or `.guide` in each jar's `en_us.json`, or the mod's guide book), with code-level detail where the wording is terse or missing. Nothing here was measured in a running world.

## On this page

- [[#At a glance]]
- [[#How to read the tables]]
- [[#Minecraft]]
- [[#Apotheosis]]
- [[#Cyclic]]
- [[#EnderIO]]
- [[#ArmorPlus]]
- [[#Twilight Forest]]
- [[#Mystical Agriculture]]
- [[#MythicBotany]]
- [[#Draconic Evolution]]
- [[#Endless Biomes]]
- [[#Project Expansion]]
- [[#CoFH Core]]
- [[#Stale entries in the Apotheosis config]]
- [[#Pack-wide enchantment rules]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Source | Enchantments |
|---|---:|
| Minecraft (vanilla) | 39 |
| Apotheosis | 25 |
| Cyclic | 20 |
| EnderIO | 6 |
| ArmorPlus | 5 |
| Twilight Forest | 3 |
| Mystical Agriculture | 2 |
| Endless Biomes | 2 |
| MythicBotany | 1 |
| Draconic Evolution | 1 |
| Project Expansion | 1 |
| CoFH Core | 1 |
| **Total** | **106** |

For how to reach level 100 at the enchanting table, the shelf ladder and Infusion Enchanting, see [[02. Enchanting progression|Enchanting progression]]; for banking enchantments, see [[03. Enchantment Library|Enchantment Library]].

## How to read the tables

- **Max** — the level cap in this pack, from `Max Level` in `config/apotheosis/enchantments.cfg`. Where the pack cap differs from the enchantment's original maximum (recorded in the config's own comment), the original is shown as `(orig. N)`. Apotheosis sets many caps above vanilla and mod defaults — for example Protection 8 (orig. 4), Sharpness 9 (orig. 5), Unbreaking 8 (orig. 3), Holding 12 (orig. 4), Reaper 9 (orig. 5), Vwooping 6 (orig. 2) and Shared Pain 7 (orig. 3) — and one below: Cyclic's Block Reach is capped at 1 here (orig. 5).
- **Loot** — the highest level that can come from loot sources (`Max Loot Level`).
- **Rarity** — the Apotheosis rarity used for enchanting weight: `COMMON`, `UNCOMMON`, `RARE` or `VERY_RARE`.
- **Flags** — only shown when the config departs from the ordinary case (`Treasure=false`, `Discoverable=true`, `Lootable=true`, `Tradeable=true`, shown as `—`). `Treasure` is the config's "only available by loot sources" flag; `not discoverable`, `not lootable` and `not tradeable` are its three availability flags set to false. The config's comments define them: discoverable = obtainable via enchanting and enchanted loot items; lootable = enchanted books available via loot sources; tradeable = enchanted books available via villager trades.
- An em dash `—` in the Flags column means the enchantment uses the ordinary settings above.
- The tables are grouped by the mod that registers the enchantment, not by where it is applied; an enchantment's item slots are named in its description.

## Minecraft

**39** vanilla enchantments. The descriptions are the in-game description strings shipped in `cofh_core`'s language file (`enchantment.minecraft.*.desc`), except **Soul Speed** and **Swift Sneak**, which use the Minecraft Wiki ([Soul Speed](https://minecraft.wiki/w/Soul_Speed), [Swift Sneak](https://minecraft.wiki/w/Swift_Sneak)). Apotheosis replaces the vanilla damage and protection enchantments with its own classes and raises their caps; the Max column shows the pack value with the original cap in brackets where the config records a different one.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Protection** (`minecraft:protection`) | Reduces damage taken from most sources. | 8 (orig. 4) | 4 | COMMON | — |
| **Fire Protection** (`minecraft:fire_protection`) | Reduces damage taken from fire. | 9 (orig. 4) | 4 | UNCOMMON | — |
| **Feather Falling** (`minecraft:feather_falling`) | Reduces damage taken from falling. | 11 (orig. 4) | 4 | UNCOMMON | — |
| **Blast Protection** (`minecraft:blast_protection`) | Reduces damage taken from explosions. | 9 (orig. 4) | 4 | RARE | — |
| **Projectile Protection** (`minecraft:projectile_protection`) | Reduces damage taken from projectiles. | 11 (orig. 4) | 4 | UNCOMMON | — |
| **Respiration** (`minecraft:respiration`) | Extends underwater breathing time. | 7 (orig. 3) | 3 | RARE | — |
| **Aqua Affinity** (`minecraft:aqua_affinity`) | Removes the mining speed penalty when underwater. | 1 | 1 | RARE | — |
| **Thorns** (`minecraft:thorns`) | Damages attackers. | 5 (orig. 3) | 3 | VERY_RARE | — |
| **Depth Strider** (`minecraft:depth_strider`) | Increases underwater movement speed. | 7 (orig. 3) | 3 | RARE | — |
| **Frost Walker** (`minecraft:frost_walker`) | Freezes surface water, allowing traversal. | 7 (orig. 2) | 2 | RARE | Treasure |
| **Curse of Binding** (`minecraft:binding_curse`) | Prevents the item from being unequipped. | 1 | 1 | VERY_RARE | Treasure |
| **Soul Speed** (`minecraft:soul_speed`) | Increases movement speed on soul sand and soul soil, at the cost of slow durability loss on the boots. | 7 (orig. 3) | 3 | VERY_RARE | Treasure; not discoverable; not lootable; not tradeable |
| **Swift Sneak** (`minecraft:swift_sneak`) | Increases sneaking and crawling movement speed — 15% of walking speed per level. | 5 (orig. 3) | 3 | VERY_RARE | Treasure; not discoverable; not lootable; not tradeable |
| **Sharpness** (`minecraft:sharpness`) | Increases damage dealt. | 9 (orig. 5) | 5 | COMMON | — |
| **Smite** (`minecraft:smite`) | Increases damage dealt to Undead mobs. | 10 (orig. 5) | 5 | UNCOMMON | — |
| **Bane of Arthropods** (`minecraft:bane_of_arthropods`) | Slows and increases damage to Arthropod mobs. | 10 (orig. 5) | 5 | UNCOMMON | — |
| **Knockback** (`minecraft:knockback`) | Increases knockback strength. | 5 (orig. 2) | 2 | UNCOMMON | — |
| **Fire Aspect** (`minecraft:fire_aspect`) | Sets the target on fire. | 5 (orig. 2) | 2 | RARE | — |
| **Looting** (`minecraft:looting`) | Increases the amount of loot dropped by mobs. | 8 (orig. 3) | 3 | RARE | — |
| **Sweeping Edge** (`minecraft:sweeping`) | Increases sweep attack damage. | 8 (orig. 3) | 3 | RARE | — |
| **Efficiency** (`minecraft:efficiency`) | Increases mining speed. | 9 (orig. 5) | 5 | COMMON | — |
| **Silk Touch** (`minecraft:silk_touch`) | Mined blocks will generally drop themselves. | 1 | 1 | VERY_RARE | — |
| **Unbreaking** (`minecraft:unbreaking`) | Increases effective durability. | 8 (orig. 3) | 3 | UNCOMMON | — |
| **Fortune** (`minecraft:fortune`) | Increases the amount of certain block drops. | 8 (orig. 3) | 3 | RARE | — |
| **Power** (`minecraft:power`) | Increases arrow damage dealt. | 9 (orig. 5) | 5 | COMMON | — |
| **Punch** (`minecraft:punch`) | Increases arrow knockback strength. | 5 (orig. 2) | 2 | RARE | — |
| **Flame** (`minecraft:flame`) | Arrows set targets on fire. | 1 | 1 | RARE | — |
| **Infinity** (`minecraft:infinity`) | Regular arrows are not consumed. | 1 | 1 | VERY_RARE | — |
| **Luck of the Sea** (`minecraft:luck_of_the_sea`) | Increases fishing luck. | 8 (orig. 3) | 3 | RARE | — |
| **Lure** (`minecraft:lure`) | Reduces the amount of time to catch something. | 8 (orig. 3) | 3 | RARE | — |
| **Loyalty** (`minecraft:loyalty`) | The item returns after being thrown. | 9 (orig. 3) | 3 | UNCOMMON | — |
| **Impaling** (`minecraft:impaling`) | Increases damage dealt to Water-based mobs. | 10 (orig. 5) | 5 | RARE | — |
| **Riptide** (`minecraft:riptide`) | Thrown tridents carry the wielder under certain conditions. | 9 (orig. 3) | 3 | RARE | — |
| **Channeling** (`minecraft:channeling`) | Thrown tridents can cause lightning strikes under certain conditions. | 1 | 1 | VERY_RARE | — |
| **Multishot** (`minecraft:multishot`) | Three arrows are fired in a spread pattern; only one arrow is consumed. | 1 | 1 | RARE | — |
| **Quick Charge** (`minecraft:quick_charge`) | Decreases crossbow reloading time. | 5 (orig. 3) | 3 | UNCOMMON | — |
| **Piercing** (`minecraft:piercing`) | Arrows pass through multiple entities. | 8 (orig. 4) | 4 | COMMON | — |
| **Mending** (`minecraft:mending`) | Experience Orbs are consumed to repair the item. | 1 | 1 | RARE | Treasure |
| **Curse of Vanishing** (`minecraft:vanishing_curse`) | The item will disappear forever when the owner dies. | 1 | 1 | VERY_RARE | Treasure |

## Apotheosis

**25** Apotheosis enchantments. 22 are covered by its own guide entries (`apoth_chronicle` → *Enchantments*); **Bane of Illagers**, **Capturing** and **Infusion** come from its language file, the spawner guide entry and the 7.4.8 classes. Effects are the mod's own words; the numbers and slot details come from the 7.4.8 class bytecode.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Berserker's Fury** (`apotheosis:berserkers_fury`) | Chestplate. When hit by an entity you take extra damage and gain Resistance, Speed and Strength for 25 s (45 s cooldown); the extra damage and effect strength rise with level. | 3 | 3 | VERY_RARE | — |
| **Chainsaw** (`apotheosis:chainsaw`) | Axe. Breaking a tree block harvests the whole tree, using axe durability. | 1 | 1 | VERY_RARE | — |
| **Chromatic Aberration** (`apotheosis:chromatic`) | Shears. Sheared wool is changed to a random colour. | 1 | 1 | UNCOMMON | — |
| **Crescendo of Bolts** (`apotheosis:crescendo`) | Crossbow. Each level gives one extra shot per reload; extra shots cost no ammunition. | 5 | 5 | VERY_RARE | — |
| **Boon of the Earth** (`apotheosis:earths_boon`) | Pickaxe. Mining stone has a 1% chance per level to drop an ore block. | 5 (orig. 3) | 3 | VERY_RARE | — |
| **Endless Quiver** (`apotheosis:endless_quiver`) | Bow. Arrows of any type are never consumed — a direct upgrade to Infinity. | 1 | 1 | VERY_RARE | — |
| **Worker Exploitation** (`apotheosis:exploitation`) | Shears. Shearing damages the sheep for 2, but all wool drops are doubled (applied after Fortune); with Chromatic Aberration the extra wool is random-coloured too. | 1 | 1 | RARE | — |
| **Growth Serum** (`apotheosis:growth_serum`) | Shears. Sheep have a 50% chance to instantly regrow their wool. | 1 | 1 | VERY_RARE | — |
| **Icy Thorns** (`apotheosis:icy_thorns`) | Chestplate. Slows attackers; duration and strength scale with level. Exclusive with Thorns. | 5 (orig. 3) | 3 | RARE | — |
| **Infusion** (`apotheosis:infusion`) | Placeholder enchantment for Apotheosis's Infusion Enchanting; it does nothing and cannot be applied. | 1 | 1 | VERY_RARE | Treasure; not discoverable; not lootable; not tradeable |
| **Knowledge of the Ages** (`apotheosis:knowledge`) | Sword. Killed mobs drop experience instead of items — each item is converted to 25 × level XP; player drops are not converted. | 3 | 3 | RARE | — |
| **Life-Mending** (`apotheosis:life_mending`) | Any damageable item. Converts healing you receive into durability instead of health: 1, 2 or 4 durability per health point at levels I–III. Exclusive with Mending. | 3 | 3 | VERY_RARE | — |
| **Miner's Fervor** (`apotheosis:miners_fervor`) | Tools. Mines very fast but never instantly (speed is capped); the per-level boost is much higher than Efficiency. Exclusive with Efficiency. | 5 | 5 | RARE | — |
| **Nature's Blessing** (`apotheosis:natures_blessing`) | Hoe. Right-clicking crops with the hoe applies bonemeal at a durability cost of max(1, 6 − level) per use. | 7 (orig. 3) | 3 | RARE | — |
| **Obliteration** (`apotheosis:obliteration`) | Anvil enchantment. An obliteration anvil turns one single-enchantment book into two books, each one level lower. | 1 | 1 | RARE | — |
| **Rebounding** (`apotheosis:rebounding`) | Chestplate or leggings. Melee attackers within 2 blocks (squared distance ≤ 4 in code) are launched away from you; higher levels launch them farther. | 5 (orig. 3) | 3 | RARE | — |
| **Reflective Defenses** (`apotheosis:reflective`) | Shield. A blocked attack has a 1 in max(2, 7 − level) chance to reflect 15% × level of the blocked damage back as magic damage, costing shield durability. | 7 (orig. 5) | 5 | RARE | — |
| **Scavenger** (`apotheosis:scavenger`) | Sword. 2.5% chance per level to roll a killed mob's loot table a second time; stacks with Looting and works on bosses such as the Wither. | 3 | 3 | VERY_RARE | — |
| **Shield Bash** (`apotheosis:shield_bash`) | Shield. Melee hits with the shield deal 3.5 × level extra damage and cost extra shield durability; exclusive with Sharpness, Smite, Bane of Arthropods and Bane of Illagers. | 7 (orig. 4) | 4 | RARE | — |
| **Spearfishing** (`apotheosis:spearfishing`) | Trident. A kill with a thrown trident has a 3.5% chance per level to drop 1–3 random fish. | 7 (orig. 5) | 5 | UNCOMMON | — |
| **Splitting** (`apotheosis:splitting`) | Anvil enchantment. A splitting anvil splits a multi-enchantment book into separate single-enchantment books. | 1 | 1 | RARE | — |
| **Stable Footing** (`apotheosis:stable_footing`) | Boots. Negates the mining-speed penalty for not standing on the ground, up to 5× speed; with Aqua Affinity you keep full speed while swimming. | 1 | 1 | RARE | — |
| **Temptation** (`apotheosis:tempting`) | Hoe. Holding a hoe with this enchantment makes nearby farm animals follow you as if you were holding their breeding item. | 1 | 1 | UNCOMMON | — |
| **Bane of Illagers** (`apotheosis:bane_of_illagers`) | Weapon. Illagers take increased damage. | 10 (orig. 5) | 5 | UNCOMMON | — |
| **Capturing** (`apotheosis:capturing`) | Sword. Each level gives a 0.4% chance for a slain mob to drop its spawn egg; a mob with no spawn-egg item cannot drop one. | 7 (orig. 5) | 5 | VERY_RARE | — |

## Cyclic

**20** Cyclic enchantments. Each description combines the mod's `enchantment.cyclic.*.desc` and `.guide` strings, which name the items each one applies to.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Traveler** (`cyclic:traveler`) | Leg armour. Protects against exploration hazards: elytra, ender pearls, cacti, bees and fall damage. | 1 | 1 | RARE | — |
| **Multi-Bow** (`cyclic:multishot`) | Bow. Fires extra arrows horizontally to the left and right of the main arrow. | 1 | 1 | COMMON | — |
| **Excavate** (`cyclic:excavate`) | Harvests the whole vein of connected matching blocks, not including diagonals; maximum blocks = 26 + 8 × level. | 9 (orig. 5) | 5 | RARE | — |
| **Experience Boost** (`cyclic:experience_boost`) | Increases experience from mining experience blocks and mob kills; the bonus is random and scales with level. | 7 (orig. 3) | 3 | UNCOMMON | — |
| **Multi-Jump** (`cyclic:launch`) | Boots or elytra. One extra jump per level (double jump at level I), then a cooldown; sneak to jump normally. | 7 (orig. 3) | 3 | RARE | — |
| **Steady Body** (`cyclic:steady`) | Cancels combat knockback while wearing at least one level anywhere; does not stack. | 1 | 1 | RARE | — |
| **Beheading** (`cyclic:beheading`) | Chance to drop a mob head or player head; creatures from other mods can be added in the config file and need a player's skin as a head. | 7 (orig. 3) | 3 | VERY_RARE | — |
| **Growth** (`cyclic:growth`) | Hoe. While held, grows nearby crops in a radius of level + 2; a passive aura, no need to use the hoe. | 7 (orig. 3) | 3 | COMMON | — |
| **Life Leech** (`cyclic:life_leech`) | Sword. Leeches health from your target on attack, and more on a kill. | 6 (orig. 2) | 2 | UNCOMMON | — |
| **Magnet** (`cyclic:magnet`) | Makes you magnetic for item stacks and experience on the ground while the item is held or equipped; can go on any item. | 7 (orig. 3) | 3 | VERY_RARE | — |
| **Quickshot** (`cyclic:quickshot`) | Regular bows only. Triples the bow's draw speed at level I; higher levels increase it further. | 7 (orig. 3) | 3 | UNCOMMON | — |
| **Block Reach** (`cyclic:reach`) | Chestplate or elytra. Increases building and mining reach. | 1 (orig. 5) | 1 | RARE | — |
| **Step Height** (`cyclic:step`) | Leg armour. Raises step height to one full block, like a horse. | 1 | 1 | RARE | — |
| **Venom** (`cyclic:venom`) | Sword. Inflicts Poison on the target. | 6 (orig. 2) | 2 | VERY_RARE | — |
| **Auto Smelt** (`cyclic:auto_smelt`) | Mining tools (axes, shovels, pickaxes). Smelts whatever the tool harvests; incompatible with Fortune and Silk Touch. | 1 | 1 | RARE | — |
| **Disarming** (`cyclic:disarm`) | Sword. Chance to disarm the opponent on hit. | 7 (orig. 3) | 3 | UNCOMMON | — |
| **Gloom** (`cyclic:curse`) | Any armour. Chance to apply negative status effects to the enemy when hit; the chance does not stack across multiple enchanted items. | 1 | 1 | RARE | — |
| **Ender** (`cyclic:ender`) | Sword. Throws an Ender Pearl at the cost of durability; cooldown decreases with level. | 7 (orig. 3) | 3 | RARE | — |
| **Beekeeping** (`cyclic:beekeeper`) | Protection against thorny and flying damage: level I prevents bee, bat and llama-spit damage; level II or higher prevents phantom damage. | 6 (orig. 2) | 2 | VERY_RARE | — |
| **Last Stand** (`cyclic:laststand`) | Leg armour by design. A lethal blow is mostly prevented, leaving you at half a heart, at the cost of 30 XP at level I; incompatible with Mending, XP Boost, Multi-Jump and Thorns. | 6 (orig. 2) | 2 | VERY_RARE | — |

## EnderIO

**6** EnderIO enchantments, from `enchantment.enderio.*.desc` in the jar's language file.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Auto Smelt** (`enderio:auto_smelt`) | Automatically smelts whatever is mined. | 1 | 1 | RARE | Treasure |
| **Repellent** (`enderio:repellent`) | Chance to teleport attackers away; higher levels teleport more often and farther. | 11 (orig. 4) | 4 | VERY_RARE | — |
| **Shimmer** (`enderio:shimmer`) | Makes the item shimmer as if it were enchanted — visual only. | 1 | 1 | VERY_RARE | Treasure |
| **Soulbound** (`enderio:soulbound`) | Prevents the item from being lost on death. EnderIO warns that most gravestone mods prevent this from working. | 1 | 1 | VERY_RARE | — |
| **Withering** (`enderio:withering`) | Applies Wither to the target; works on bladed weapons, bows and crossbows. | 1 | 1 | UNCOMMON | — |
| **XP Boost** (`enderio:xp_boost`) | Extra XP from mobs and blocks. | 7 (orig. 3) | 3 | COMMON | — |

## ArmorPlus

**5** ArmorPlus enchantments, from `enchantment.armorplus.*.desc`; **Soul Stealer** and **Unknown** have their code-level effects added from `ModDropsEvents` and `ModGlobalEvents`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Furious** (`armorplus:furious`) | When hit you become furious, gaining Strength and Speed based on level. | 7 (orig. 3) | 3 | RARE | Treasure |
| **Life Steal** (`armorplus:life_steal`) | Steals health from the attacked entity and heals you. | 7 (orig. 3) | 3 | VERY_RARE | Treasure |
| **Soul Stealer** (`armorplus:soul_stealer`) | Steals the foe's soul: killing a soul-dropping mob with the enchanted weapon (main hand) drops its ArmorPlus soul item — the Wither, Ender Dragon and Elder Guardian always; Wither Skeleton, Guardian, Enderman and Blaze 1 in 4 (code). | 1 | 1 | VERY_RARE | — |
| **Unknown** (`armorplus:unknown`) | Provides a different effect based on the kind of item it is on — e.g. an iron, chainmail or gold helmet calls a harmless lightning bolt in a thunderstorm; a bow calls lightning along the shot; a trident strikes a cross of lightning at the target and gives the wielder 4 s Slowness and Mining Fatigue. | 1 | 1 | VERY_RARE | Treasure |
| **Soul Harden** (`armorplus:soul_harden`) | Makes your armour unbreakable, but it breaks after 2 deaths while equipped. | 1 | 1 | VERY_RARE | Treasure |

## Twilight Forest

**3** Twilight Forest enchantments, from `enchantment.twilightforest.*.desc`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Fire React** (`twilightforest:fire_react`) | Adds a chance for the attacker to be set on fire after hitting the wearer. | 8 (orig. 3) | 3 | UNCOMMON | Treasure; not discoverable; not lootable; not tradeable |
| **Chill Aura** (`twilightforest:chill_aura`) | Adds a chance for the attacker to gain the Frosted effect after hitting the wearer. | 8 (orig. 3) | 3 | UNCOMMON | Treasure; not discoverable; not lootable; not tradeable |
| **Destruction** (`twilightforest:destruction`) | Allows the Block and Chain to break blocks with a higher mining tier. | 8 (orig. 3) | 3 | RARE | Treasure; not discoverable; not lootable; not tradeable |

## Mystical Agriculture

**2** Mystical Agriculture enchantments, from `enchantment.mysticalagriculture.*.desc`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Mystical Enlightenment** (`mysticalagriculture:mystical_enlightenment`) | Ender Dragons and Withers drop Cognizant Dust when killed with an Essence Weapon. | 9 (orig. 5) | 5 | UNCOMMON | — |
| **Soul Siphoner** (`mysticalagriculture:soul_siphoner`) | Increases souls collected by killing mobs by 10% per level. | 9 (orig. 5) | 5 | RARE | — |

## MythicBotany

**1** MythicBotany enchantment, from `enchantment.mythicbotany.hammer_mobility.desc`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Hammer Mobility** (`mythicbotany:hammer_mobility`) | Increases the attack speed of the hammer. | 9 (orig. 5) | 5 | UNCOMMON | — |

## Draconic Evolution

**1** Draconic Evolution enchantment, **Reaper**. It has no description string in the jar; the effect comes from `EnchantmentReaper.class` and `LootEventHandler.class`, with the pack's `config/brandon3055/DraconicEvolution.cfg` (`soulDropChance = 1000`, `passiveSoulDropChance = 800`, `allowBossSouls = false`).

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Reaper** (`draconicevolution:reaper_enchantment`) | Chance for a mob killed with the weapon to drop a Mob Soul: one in max(1000 ÷ level, 1) for hostile mobs and one in max(800 ÷ level, 1) for animals in this pack (integer division); weapons, bows and axes accept it; bosses do not drop souls (allowBossSouls = false). | 9 (orig. 5) | 5 | RARE | — |

## Endless Biomes

**2** Endless Biomes enchantments, **Vwooping** and **Shared Pain**. Neither has a description string in the jar; the effects come from `VwoopingEnchantmentActivatesProcedure.class`, `ShiftlingEntityIsHurtProcedure.class` and `SharedPainActivatesProcedure.class`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Vwooping** (`endlessbiomes:vwooping`) | Chest armour. When hit, a chance based on level (level ÷ (level + 3) in code) to teleport the attacker away and cancel the attack; the mod's Shiftling/Riftite Sentinel mobs also call the same teleport procedure, at 40% for Riftite Sentinels. | 6 (orig. 2) | 2 | RARE | Treasure; not discoverable; not lootable; not tradeable |
| **Shared Pain** (`endlessbiomes:shared_pain`) | Weapon. When a hit would take more health than the target has left, nearby mobs within 2.5 blocks that are targeting you take a third of the excess damage. | 7 (orig. 3) | 3 | RARE | Treasure; not discoverable; not lootable; not tradeable |

## Project Expansion

**1** Project Expansion enchantment, from `enchantment.projectexpansion.alchemical_collection.desc`.

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Alchemical Collection** (`projectexpansion:alchemical_collection`) | Converts any mined items with an EMC value directly into EMC. | 1 | 1 | RARE | — |

## CoFH Core

**1** CoFH Core enchantment, **Holding** (the dummy `cofh_core:disabled` entry is not registered).

| Enchantment | What it does | Max | Loot | Rarity | Flags |
|---|---|---:|---:|---|---|
| **Holding** (`cofh_core:holding`) | Increases the storage capacity of certain items (CoFH container items). | 12 (orig. 4) | 4 | COMMON | — |

## Stale entries in the Apotheosis config

The config has **115** blocks, but only **106** are registered in 0.0.53.3. Nine ids belong to mods that are not installed in this pack; they have no language string in any 0.0.53.3 jar and no class reference. The config is append-only, so they remain from an earlier mod list and are not pack enchantments:

| Stale config id | Namespace | Mod not installed |
|---|---|---|
| `capsule:recall` | Capsule | Capsule |
| `deep_dark:darkness` | Deep Dark | Deep Dark |
| `enderitemod:void_floating` | Enderite | Enderite Mod |
| `evilcraft:unusing` · `evilcraft:breaking` · `evilcraft:life_stealing` · `evilcraft:poison_tip` · `evilcraft:vengeance` | EvilCraft | EvilCraft |
| `reliquary:severing` | Reliquary | Reliquary |

Two more Apotheosis language keys have no registered enchantment in 7.4.8 — `apotheosis:magic_protection` ("Occult Aversion") and `apotheosis:mounted_strike` ("Mounted Strike") — and CoFH Core's `cofh_core:disabled` ("Shimmer") is a disabled placeholder. None of the three appears in `enchantments.cfg`.

> [!info] Sourced — why these are stale
> `config/apotheosis/enchantments.cfg` lists all 115 blocks. The 106 live ids each have a name string in a 0.0.53.3 jar's `assets/*/lang/en_us.json` and the matching registration (Apotheosis `Ench$Enchantments` and `EnchModule`, Cyclic `EnchantRegistry`, and the other mods' registries); the nine stale ids have none. Apotheosis's `EnchModule.reload` iterates `ForgeRegistries.ENCHANTMENTS` and loads config data per registered enchantment, while the config keeps entries that are no longer registered. `cofh_core`'s `CoreEnchantments.register()` registers only `holding`.

## Pack-wide enchantment rules

- **Max levels are an Apotheosis setting.** Every enchantment in the tables has its cap, loot cap, rarity and flags set in `config/apotheosis/enchantments.cfg`. The config's comments record each enchantment's original maximum; the `(orig. N)` values show where Apotheosis raised it. Raising the table's ceiling to level 100 and the shelf ladder are on [[02. Enchanting progression|Enchanting progression]].
- **Storing and moving enchantments.** The [[03. Enchantment Library|Enchantment Library]] banks levels as points; the Library of Alexandria raises its capacity to XXXI. Apotheosis's anvils handle [[02. Enchanting progression#Utility shelves and items|Splitting, Obliteration]] and Unbreaking on anvils; the Deepshelf of Arcane Treasures enables treasure enchantments at the enchanting table.
- **Universal Enchants changes behaviour pack-wide.** `config/universalenchants-server.toml` sets `no_farmland_trample = true` (any level of Feather Falling prevents trampling), `looting_boosts_xp = true` (Looting also increases dropped experience), `true_infinity = true` (Infinity needs no arrow in the inventory), `no_projectile_immunity = true` (entities can be hit by several projectiles at once), `enchantable_horse_armor = true`, `enchantable_shields = true` and `allow_mod_item_support = true`; `mending_crafting_repair = false`. Its `config/universalenchants-common.toml` also turns on an extended `/enchant`: levels 1–255 and replacing or removing existing enchantments.
- **Universal Enchants widens which items accept each enchantment.** `config/universalenchants/<mod>/<enchantment>.json` lists the extra items and tags each enchantment may go on and any incompatibilities. Examples: Sharpness is allowed on `#minecraft:weapon`, tridents, Blood Magic's `bloodmagic:soulscythe` and the pack's modded weapons; `apotheosis:life_mending` is incompatible with `minecraft:mending`; `cofh_core:holding` is incompatible with `endlessbiomes:vwooping`.
- **EnchantLimiter caps enchantments per item.** `defaultconfigs/enchantlimiter-server.toml` enables EnchantLimiter (`enabled = true`) with a base pool of **20 points**, no points from enchantability (`points per enchantability = 0.0`) and an incremental cost of **1 per level**. Its per-enchantment overrides are `minecraft:mending` = 8 base, 0 incremental; `minecraft:sharpness` = 1 base, 1 incremental; `minecraft:vanishing_curse` = −4 base, 0 incremental; the blacklist is empty. The advancement `enchantlimiter_unlock:infinity_1` exempts the player (and their FTB Teams party) from the limit.
- **Enchanting Infuser is installed alongside Apotheosis.** `config/enchantinginfuser-server.toml` fixes its maximum bookshelf requirement at 50 when Apotheosis is present; the Advanced Enchanting Infuser allows modifying existing enchantments and applying untradeable, undiscoverable and anvil-only enchantments, while treasure enchantments stay disabled (`allow_treasure_enchantments = false`). The normal Enchanting Infuser only enchants unenchanted items and accepts no books.

> [!info] Sourced — pack-wide settings
> `config/apotheosis/enchantments.cfg` (all `Max Level` / `Max Loot Level` / rarity / flag values and the "originally" comments); `config/universalenchants-server.toml`, `config/universalenchants-common.toml` and `config/universalenchants/<mod>/*.json`; `defaultconfigs/enchantlimiter-server.toml` (`enabled`, `base points`, `incremental cost`, `enchantments`, `blacklisted enchantments`, `exempt advancements`); `config/enchantinginfuser-server.toml` (`maximum_bookshelves`, `advanced_infuser.types.allow_treasure_enchantments`, `allow_repairing`, `allow_books`). All from the local 0.0.53.3 Prism instance (`Project Infinity 0.1-0.0.52.1`, `instance.cfg`: `ManagedPackName=Project Infinity 0.1-0.0.53.3`).

## Sources

> [!info] Sourced — register, levels, effects
> **Register and levels:** `config/apotheosis/enchantments.cfg` in the local 0.0.53.3 Prism instance (115 blocks; 106 registered ids after removing the 9 stale entries above; `Max Level`, `Max Loot Level`, `Rarity`, `Treasure`, `Discoverable`, `Lootable`, `Tradeable`, and the "originally N" comment). **Names and descriptions:** `assets/<mod>/lang/en_us.json` in `Apotheosis-1.20.1-7.4.8.jar` (`enchantment.apotheosis.*` and `.desc`), `Cyclic-1.20.1-1.13.7.jar` (`.desc` and `.guide`), `EnderIO-1.20.1-6.2.18-beta-all.jar`, `armorplus-1.20.1-20.2.3.jar`, `MysticalAgriculture-1.20.1-7.0.24.jar`, `MythicBotany-1.20.1-4.0.4.jar`, `twilightforest-1.20.1-4.3.2508-universal.jar`, `projectexpansion-1.20.1-1.1.3.jar` and `cofh_core-1.20.1-11.0.2.56.jar` (including the vanilla `enchantment.minecraft.*.desc` strings). **Apotheosis guide:** `assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/enchanting/enchantments/*.json`, `.../entries/spawner/capturing.json` and `.../entries/enchanting/anvil/{splitting,obliteration}.json` in `Apotheosis-1.20.1-7.4.8.jar`.
> **Code-level details (CFR 0.152 decompilation of the shipped jars):** Apotheosis `ench/enchantments/**` (`BerserkersFuryEnchant`, `ChainsawEnchant`, `CrescendoEnchant`, `EarthsBoonEnchant`, `EndlessQuiverEnchant`, `ExploitationEnchant`, `GrowthSerumEnchant`, `IcyThornsEnchant`, `KnowledgeEnchant`, `LifeMendingEnchant`, `MinersFervorEnchant`, `NaturesBlessingEnchant`, `ReboundingEnchant`, `ReflectiveEnchant`, `ScavengerEnchant`, `ShieldBashEnchant`, `SpearfishingEnchant`, `StableFootingEnchant`, `TemptingEnchant`, `ChromaticEnchant`) and `spawn/enchantment/CapturingEnchant`; Draconic Evolution `magic/EnchantmentReaper.class` and `handlers/LootEventHandler.class`; Endless Biomes `enchantment/{VwoopingEnchantment,SharedPainEnchantment}.class` and `procedures/{VwoopingEnchantmentActivatesProcedure,ShiftlingEntityIsHurtProcedure,SharedPainActivatesProcedure}.class`; ArmorPlus `registry/enchantment/{SoulStealerEnchantment,UnknownEnchantment,SoulHardenEnchantment}.class` and `events/{ModGlobalEvents,ModDropsEvents}.class`; CoFH Core `common/enchantment/HoldingEnchantment.class`. **Pack config for those code details:** `config/brandon3055/DraconicEvolution.cfg` (`soulDropChance = 1000`, `passiveSoulDropChance = 800`, `allowBossSouls = false`).
> **Vanilla:** the Minecraft Wiki pages [Soul Speed](https://minecraft.wiki/w/Soul_Speed) and [Swift Sneak](https://minecraft.wiki/w/Swift_Sneak), opened 26 Dec 2026, for those two descriptions because `cofh_core`'s language file has no `.desc` strings for them.

**Not measured in a running world.** The register, caps, rarity, flags and descriptions are read from the 0.0.53.3 jar and config files, and the code-level effects are read from decompiled bytecode; none was tested in play. Arithmetic on code constants (for example the Reaper `max(1000 ÷ level, 1)` odds and the Vwooping `level ÷ (level + 3)` chance) is **My inference** from the decompiled formula.

## Related

- [[01. Apotheosis|Apotheosis]] — the mod page and its modules
- [[02. Enchanting progression|Enchanting progression]] — the five stats, the shelf ladder to level 100 and Infusion Enchanting
- [[03. Enchantment Library|Enchantment Library]] — storing and taking out enchantments
- [[Armor and weapon upgrades]] — which armour and weapons can be upgraded
- [[01. Tools|Tools]] — tool and weapon statistics
- [[Experience farms]] — where the experience for enchanting comes from
