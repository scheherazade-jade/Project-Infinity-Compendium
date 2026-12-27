---
type: reference
title: Armor and weapon upgrades
summary: "Every armour and weapon set in the pack grouped by mod: tier upgrade, scaling system and enchant/affix route, or None."
keywords:
  - armor
  - armour
  - weapon
  - upgrades
  - smithing
  - mekasuit
  - living armour
  - tier
  - scaling
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-22
tags:
  - guide
  - equipment
---

# Armor and weapon upgrades

> [!abstract] In one line
> Every armour and weapon set in the pack grouped by mod: tier upgrade, scaling system and enchant/affix route, or None.

This note answers *can this armour or weapon set be upgraded, and how* for every set in Project Infinity 0.1 (0.0.53.3). It covers three kinds of improvement:

- **Tier upgrades** — a recipe or system that turns an existing piece into a stronger one (smithing, an upgrade-crafting recipe, a fusion craft).
- **Scaling systems** — things that make the same item better with progress: Demon Will levels, Living Armour upgrades, MekaSuit modules, Quantum cards, Just Dire Things upgrades, Mystical Agriculture augments.
- **Enchanting and affixes** — what can be added to the item.

Sets with no upgrade path are listed too, marked **None**.

**Conventions.** "Smithing" means a vanilla `minecraft:smithing_transform` recipe (or a mod recipe that behaves the same way). Vanilla smithing keeps the base item's enchantments, name, prior-work penalty and lost durability — [Minecraft Wiki — Smithing](https://minecraft.wiki/w/Smithing) — and the same applies here unless a row says otherwise. Plain shaped or shapeless crafting upgrades usually give a fresh item, so they do **not** carry enchantments unless the note says so.

**Enchanting and affixes in this pack.** Apotheosis's **Enchantment module is on** and its **Adventure module is off**: the enchanting table (up to level 100), anvils, Infusion Enchanting, tomes and the Enchantment Library exist, but there are **no Apotheosis affixes, gems, reforging tables or affix loot** — see [[01. Apotheosis|Apotheosis]] (module switches) and [[02. Enchanting progression|Enchanting progression]]. Infusion Enchanting has a fixed recipe list (shelves, Dragon's Breath, tomes, the Library, Inert Trident, Bottle o' Enchanting) and none of them upgrades a weapon or armour piece. Any ordinary enchantable item can use the Apotheosis table; an item's enchantability feeds **Arcana** at 50% of its value ([[02. Enchanting progression|Enchanting progression]]). Botania's Mana Enchanter is a separate Botania-only route (see that section).

Nothing here was measured in a running world: recipes and tags come from the 0.0.53.3 pack's recipe dump on ForgeBase, the mod jars and mod source.

For the per-category tool reference — tier stats, attack values and special abilities for swords, pickaxes, shovels, axes, hoes, paxels, hammers, sickles, drills, bows and wrenches — see [[01. Tools|Tools]]. The upgrade paths and scaling systems for the same gear are on this page.

## On this page

- [[#Upgrade mechanisms at a glance]]
- [[#Minecraft (vanilla)]]
- [[#ArmorPlus]]
- [[#Twilight Forest]]
- [[#Thermal and Thermal Extra]]
- [[#Mystical Agriculture and Mystical Adaptations]]
- [[#Mekanism Tools]]
- [[#Mekanism]]
- [[#NuclearCraft]]
- [[#Botania and MythicBotany]]
- [[#Blood Magic]]
- [[#PneumaticCraft: Repressurized]]
- [[#Just Dire Things]]
- [[#Outer End]]
- [[#Advanced Netherite]]
- [[#Draconic Evolution]]
- [[#Draconic Additions]]
- [[#ProjectE and ProjectExtended]]
- [[#Cataclysm (L_Ender's Cataclysm)]]
- [[#Allthemodium]]
- [[#Cyclic]]
- [[#Avaritia (Re:Avaritia) and Avaritia Expand]]
- [[#Endless Biomes]]
- [[#Ender Dragon Loot]]
- [[#Redstone Arsenal]]
- [[#AdvancedAE]]
- [[#Smaller sets and single items]]
- [[#Sources]]

## Upgrade mechanisms at a glance

| Mod | Sets that upgrade | Mechanism |
|---|---|---|
| Minecraft | Diamond → Netherite | Smithing table (Netherite Upgrade Template + netherite ingot) |
| ArmorPlus | Enhanced Netherite; Ender Dragon / Guardian / Slayer / Super Star | Smithing (Base piece + soul + catalyst) |
| Twilight Forest | Fiery | Shapeless infusing iron gear with Fiery Vials |
| Mystical Agriculture (+ Adaptations) | All six Essence tiers + Insanium | Shaped transfer-damage / Awakening recipes, keeps NBT |
| NuclearCraft | Hazmat → HEV | Shaped crafting (piece + Plate Extreme + cell) |
| Botania / MythicBotany | Manasteel → Terrasteel → Alfsteel; Terra Blade → Thundercaller/Starcaller; Terra Shatterer ranks and tipping | Armor upgrade recipe, smithing, crafting, Mana Pool |
| Blood Magic | Living Armour; Sentient tools | Upgrade points & tomes; Demon Will levels (no tier upgrade) |
| PneumaticCraft | Compressed Iron → Pneumatic; Pneumatic armour upgrades | Crafted from the Compressed Iron piece; upgrades applied in a Charging Station |
| Just Dire Things | Ferricore → Blazegold → Celestigem; installed upgrades | Smithing table; upgrades installed in a smithing table |
| Outer End | Cobalt / Mint / Rose Crystal | Smithing from diamond armour |
| Advanced Netherite | Netherite-Iron → -Gold → -Emerald → -Diamond | Smithing chain |
| Draconic Evolution | Wyvern → Draconic → Chaotic chestpiece and weapons | Fusion Crafting |
| Draconic Additions | Inert Potato → Infused Potato | Shaped crafting from the Inert piece |
| ProjectE / ProjectExtended | Dark Matter → Red Matter; Red Matter → Gem armour; DM → RM trident | Shaped crafting from the previous piece |
| Cataclysm | Cursium / Ignitium / Monstrous Helm; weapon fusion chain | Smithing from netherite; Mechanical Fusion Anvil |
| Allthemodium | Netherite → Allthemodium → Vibranium → Unobtainium; Alloy gear | Smithing chain; combination crafts |
| Cyclic | Crystallized Obsidian armour | Shaped crafting from the diamond piece |
| Avaritia | Infinity armour and infinity weapons | Extended Crafting combination crafts from same-slot pieces |
| Endless Biomes | Anklor Shell armour | Smithing from iron armour |
| Ender Dragon Loot | Dragon Armor and weapons | Smithing from netherite gear |
| AdvancedAE | Quantum armour | Shaped from the netherite piece; upgrade cards |
| AE2 | Quartz → Fluix weapons | Smithing |
| NeoECOAE | Aluminum → Aluminum Alloy; Tungsten → Black Tungsten Alloy | Smithing |
| Actually Additions | Engineer's Goggles → Infrared Goggles; AIOTs | Shaped upgrade; AIOT combines five tools |

## Minecraft (vanilla)

| Set | Pieces / weapons | Upgrade path |
|---|---|---|
| Leather, Chainmail, Iron, Golden, Diamond | 4 armour pieces; sword and axe of each tier | **None** — crafted fresh |
| **Netherite** | 4 armour pieces; sword and axe | **Diamond → Netherite** in the smithing table: Netherite Upgrade Smithing Template + Netherite Ingot + the diamond piece |
| Turtle Helmet | helmet | **None** — crafted from Scute |
| Bow, Crossbow | ranged weapons | **None** |
| Trident | weapon | **None** from a vanilla recipe; Apotheosis adds **Inert Trident → Trident** through Infusion Enchanting ([[02. Enchanting progression\|Enchanting progression]]); the pack gives Inert Trident its own shaped recipe |

- Vanilla smithing keeps enchantments, name, prior-work penalty and lost durability ([Minecraft Wiki — Smithing](https://minecraft.wiki/w/Smithing)).
- Armour trims are cosmetic; they are applied with smithing templates and do not change stats.
- All of these are enchantable at the Apotheosis table (their enchantability is converted to Arcana).

> [!info] Sourced
> ForgeBase item pages `minecraft/netherite_helmet` (made with smithing from Diamond Helmet, Netherite Upgrade Smithing Template and a netherite ingot), `minecraft/turtle_helmet`, `minecraft/diamond_sword`; [Minecraft Wiki — Smithing](https://minecraft.wiki/w/Smithing); [[02. Enchanting progression|Enchanting progression]] for Apotheosis's table and Infusion Enchanting.

## ArmorPlus

ArmorPlus has 24 armour sets and matching weapons for several of them. The pack rewrites many ArmorPlus recipes and removes the Ardite and Knight Slime recipes entirely.

| Set | Weapons | Upgrade path |
|---|---|---|
| Coal, Emerald, Lapis, Enriched Obsidian, Redstone, Infused Lava | sword, battle axe, bow, mace (and pickaxe) | **None** — crafted from the set material |
| Frost, Frost-Lava | — | **None** — crafted from Infused Frost / Frost-Lava Crystals |
| Cobalt, Manyullyn, Slime, Chicken, Pig Iron | — | **None** — crafted fresh |
| **Ardite, Knight Slime** | — | **No recipe in this pack** — the pack removes their recipes (`recipe_change/remove_recipes.js`) |
| Enhanced: Chainmail, Iron, Golden, Diamond | — | **None from vanilla gear** — crafted from Enhanced ingots (Glowstone Dust + the base ingot) |
| **Enhanced: Netherite** | — | **Vanilla Netherite piece → Enhanced Netherite piece** in the smithing table: Enhanced Netherite Ingot + Infused Lava Crystal + the vanilla netherite piece |
| **Ender Dragon** | Dragonborn Axe (battle axe), Rifting Light (bow), sword and pickaxe | **Base → final** in the smithing table: the Base piece + Soul of the Ender Dragon + **`kubejs:infinity_4`** (the pack replaces Infused Lava Crystal on this recipe) |
| **Guardian** | Elder's weapons (battle axe, bow, sword, pickaxe) | **Base → final** in the smithing table: the Base piece + Soul of the Elder Guardian + Infused Lava Crystal |
| **Super Star** | King's weapons (battle axe, bow, sword, pickaxe) | **Base → final** in the smithing table: the Base piece + Soul of the Wither Boss + Infused Lava Crystal |
| **Slayer** | Kingslayer, Mark of Hunger, Executor, The Forbidden Blade | **Base → final** in the smithing table: the Base piece + Soul: Slayer + **`kubejs:infinity_4`** |

- **Base pieces** are their own shaped recipes: Ender Dragon Base from Ender Dragon Scale + Dragon Breath; Guardian Base from Guardian Scale + Prismarine; Super Star Base from Wither Bone + Nether Star; Slayer Base combines the Ender Dragon, Guardian and Super Star Base pieces plus The Ultimate Material.
- The smithing steps are ordinary `minecraft:smithing_transform` recipes, so they keep the base piece's enchantments and other NBT.
- The pack also removes the ArmorPlus arrow recipes and the Obsidian alternate helmet/boots recipes.
- The `en_*` Enhanced ingots are crafted from Glowstone Dust + the base ingot; the Enhanced armour sets are then shaped from them (Enhanced Netherite is the exception above).

> [!info] Sourced
> ForgeBase item pages for `armorplus/iron_helmet`, `armorplus/netherite_helmet`, `armorplus/ender_dragon_helmet_base`, `armorplus/ender_dragon_helmet`, `armorplus/guardian_helmet`, `armorplus/slayer_helmet`, `armorplus/super_star_helmet`, `armorplus/en_netherite`, `armorplus/soul_ender_dragon`, `armorplus/soul_slayer`, `armorplus/the_ultimate_material` (0.0.53.3 recipe dump); ForgeBase — ArmorPlus recipe changes (<https://forgebase.johnhalls.com/projectinfinity/tweaks/armorplus>); `armorplus-1.20.1-20.2.3.jar` smithing recipes `data/armorplus/recipes/smithing/*_base.json` and `netherite_*.json`; pack `overrides/kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js` (Infinity 4 replacement on the Ender Dragon and Slayer smithing; Ardite and Knight Slime removals).

## Twilight Forest

| Set | Weapons | Upgrade path |
|---|---|---|
| Naga Scale | — | **None** — tunic and leggings from Naga Scale; crafted pieces carry fixed enchantments |
| Ironwood | sword, axe | **None** — crafted from Ironwood Ingots; pieces come pre-enchanted (e.g. sword Knockback I, helmet Aqua Affinity, chest/legs Protection I) |
| Steeleaf | sword, axe | **None** — crafted from Steeleaf Ingots; pieces come pre-enchanted (e.g. sword Looting I, pickaxe Fortune I) |
| Knightmetal | sword, axe, shield | **None** — crafted from Knightmetal Ingots |
| **Fiery** | Fiery Sword (and Fiery Pickaxe) | **Iron gear → Fiery gear**: shapeless with the matching iron piece + Fiery Vials (sword also needs a blaze rod; pickaxe needs blaze rods); alternatively crafted directly from Fiery Ingots. The shapeless upgrade makes a new item and does not transfer NBT |
| Arctic | — | **None** — crafted from Arctic Fur |
| Phantom | — | **None** — Phantom Helmet and Chestplate have no crafting recipe |
| Yeti | — | **None** — crafted from Alpha Yeti Fur; pieces come pre-enchanted |

- Other Twilight Forest weapons: Ice Sword, Glass Sword, Giant's Sword, Diamond Minotaur Axe, Golden Minotaur Axe, Seeker Bow, Tri-Bow, Ender Bow, Ice Bow — **None** (no crafting recipe in ForgeBase; boss/loot items). The Giant's Sword is crafted from Giant Cobblestone + Giant Log.
- Shields: Knightmetal Shield (crafted) and Stronghold Shield.

> [!info] Sourced
> ForgeBase item pages under `twilightforest/` (e.g. `fiery_helmet`, `fiery_sword`, `ironwood_helmet`, `steeleaf_sword`, `knightmetal_sword`, `arctic_helmet`, `yeti_helmet`); `twilightforest-1.20.1-4.3.2508-universal.jar` recipes `data/twilightforest/recipes/equipment/fiery_fiery_*.json`, `fiery_iron_sword.json`, `fiery_iron_pickaxe.json`, `ironwood_*.json`, `steeleaf_*.json`, `yeti_*.json`, `naga_*.json`.

## Thermal and Thermal Extra

| Mod | Sets | Weapons | Upgrade path |
|---|---|---|---|
| Thermal | Beekeeper, Diving, Hazmat | — | **None** — crafted from fabric, panes and metal |
| Thermal Extra | Abyssal, Dragonsteel, Enderium, Lumium, Shellite, Signalum, Soul Infused, Twinite | sword, axe, hammer (and pickaxe) of each material | **None** — crafted from each material's ingots and rod |

> [!info] Sourced
> ForgeBase item pages `thermal_extra/dragonsteel_helmet`, `thermal_extra/dragonsteel_sword`, `thermal/diving_helmet`, `thermal/hazmat_helmet` (made with shaped crafting); `ThermalExtra-3.3.3-1.20.1.jar` recipes (no gear upgrade recipes; the only Thermal Extra smithing recipes are for machine augments).

## Mystical Agriculture and Mystical Adaptations

This is one of the pack's full item-to-item ladders. Every Essence armour piece and weapon/tool is crafted **from the previous tier's piece**, plus that tier's Gemstone and Ingot, using the `cucumber:shaped_transfer_damage` recipe type with **`transfer_nbt: true`**: the previous piece's NBT (including enchantments and damage) is carried to the new piece (my reading of the recipe JSON).

| Tier | Armour | Weapons / tools | How the tier is made from the one below |
|---|---|---|---|
| Inferium | Helmet, Chestplate, Leggings, Boots | Sword, Axe, Pickaxe, Bow, Crossbow, Scythe | From a **Diamond** piece (Diamond armour/weapon; vanilla Bow/Crossbow; Diamond Scythe) + Inferium Gemstone + Inferium Ingot |
| Prudentium | 4 pieces | same | Inferium piece + Prudentium Gemstone + Ingot |
| Tertium | 4 pieces | same | Prudentium piece + Tertium Gemstone + Ingot |
| Imperium | 4 pieces | same | Tertium piece + Imperium Gemstone + Ingot |
| Supremium | 4 pieces | same | Imperium piece + Supremium Gemstone + Ingot |
| Awakened Supremium | 4 pieces | same | **Awakening**: Supremium piece + Awakened Supremium Gemstone and Ingot + 40 each of Air, Earth, Water and Fire Essence (`mysticalagriculture:awakening`, `transfer_nbt: true`) |
| Insanium (Mystical Adaptations) | 4 pieces | same | Awakened Supremium piece + Insanium Gemstone + Insanium Ingot (`cucumber:shaped_transfer_damage`, `transfer_nbt: true`) |

- **Staffs** (`inferium_staff` … `awakened_supremium_staff`, `insanium_staff`) are registered but have **no recipe** in the 0.0.53.3 dump (ForgeBase shows none), so they are not part of the obtainable ladder.
- **Augments** are the scaling system: dozens of Augment items (Absorption I–VI, Attack AOE I–IV, Haste I–III, Health Boost I–VI, Luck I–III, Mining AOE I–V, Pathing AOE I–IV, Tilling AOE I–V, Speed I–III, Strength I–IV, resistances, Flight, Night Vision, Water Breathing, Step Assist, No Fall Damage, Woodcutter and more). They are added to Essence tools and Essence armour at the **Tinkering Table**. Each augment has a minimum gear tier. **Correction (2026-12-25):** the mod guide says each Essence tool and armour piece has one augment slot, but the tool registrations give **1 slot on Inferium–Supremium and 2 slots on Awakened Supremium and Insanium** (`ModItems`; Insanium wrappers pass 2, tinkerable tier 6). Supremium, Awakened Supremium and Insanium tool tiers also have `getUses()` = **−1**, so those tools have **infinite durability** (cannot be damaged); see [[01. Tools#How to read a tool's stats|Tools#How to read a tool's stats]].
- The pack changes the **Flight Augment** recipe (it needs Avaritia/Extended Crafting items on top of the Mystical Agriculture ones).
- The **Diamond Scythe** is the base for the scythe line; the **Soulium Dagger** is a separate shaped item (Golden Sword + Soulium Dust + Soulium Ingot), not a tier.

> [!info] Sourced
> ForgeBase item pages `mysticalagriculture/inferium_helmet`, `prudentium_helmet`, `tertium_helmet`, `imperium_helmet`, `supremium_helmet`, `awakened_supremium_helmet`, `mysticaladaptations/insanium_helmet`, `mysticalagriculture/inferium_sword`, `inferium_bow`, `awakened_supremium_bow`, `mysticalagriculture/diamond_scythe`, `soulium_dagger`, `absorption_i_augment`, `flight_augment`, `mysticalagriculture/tinkering_table`; `MysticalAgriculture-1.20.1-7.0.24.jar` recipes under `data/mysticalagriculture/recipes/gear/` (`cucumber:shaped_transfer_damage`, `transfer_nbt: true`) and `recipes/augment/`; jar guide entries `tinkering/{essence_tools,essence_armor,augments,tinkering_table}.json` and their `book.mysticalagriculture.entry.*` strings; `MysticalAdaptations-1.20.1-1.0.1.jar` recipes.

## Mekanism Tools

| Sets | Pieces / weapons | Upgrade path |
|---|---|---|
| Bronze, Lapis Lazuli, Osmium, Refined Glowstone, Refined Obsidian, Steel | 4 armour pieces; sword, axe, shield, pickaxe and paxel per material | **None** — all crafted from each material's ingots |

- The only smithing upgrade in Mekanism Tools is the **Netherite Paxel** from a Diamond Paxel + Netherite Ingot + Netherite Upgrade Template (a tool, not a weapon).

> [!info] Sourced
> ForgeBase item pages `mekanismtools/bronze_helmet`, `lapis_lazuli_helmet` … `steel_helmet` (shaped from ingots); `MekanismTools-1.20.1-10.4.16.80.jar` recipe `data/mekanismtools/recipes/netherite_paxel.json`.

## Mekanism

| Set | Pieces | Upgrade path |
|---|---|---|
| Hazmat | Hazmat Mask, Hazmat Gown, Hazmat Pants, Hazmat Boots | **None** — shaped crafting |
| **MekaSuit** | Helmet, Bodyarmor, Pants, Boots | **Crafted from the matching Netherite piece** (plus HDPE, induction cell, Polonium Pellet, ultimate circuit): shaped crafting, so enchantments are not carried; then **modules** |

- **MekaSuit modules** are the scaling system. The **Modification Station** (shaped from HDPE Sheet, Steel Casing, a chest, an ultimate circuit and a Polonium Pellet) installs and removes them. The module items are: Attack Amplification, Blasting, Charge Distribution, Color Modulation, Dosimeter, Electrolytic Breathing, Elytra, Energy, Excavation Escalation, Farming, Fortune (Ore Refinement), Frost Walker, Geiger, Gravitational Modulating, Gyroscopic Stabilization, Hydraulic Propulsion, Hydrostatic Repulsor, Inhalation Purification, Jetpack, Laser Dissipation, Locomotive Boosting, Magnetic Attraction, Motorized Servo, Nutritional Injection, Radiation Shielding, Shearing, Silk Touch, Teleportation, Vein Mining and Vision Enhancement. Some modules are exclusive or conflict, some stack, and tooltips show conflicts and supported pieces.
- The MekaSuit pieces and the **Meka-Tool** share the module system; the Meka-Tool is a tool, not a weapon.
- Other Mekanism gear: Atomic Disassembler (tool), Electric Bow (weapon), Scuba Mask, Jetpack, Free Runners and their Armored variants — **None** of them has a tier-upgrade recipe.

> [!info] Sourced
> ForgeBase item pages `mekanism/mekasuit_helmet`, `mekanism/mekasuit_bodyarmor`, `mekanism/modification_station`, `mekanism/atomic_disassembler`, `mekanism/electric_bow`; `Mekanism-1.20.1-10.4.16.80.jar` `assets/mekanism/lang/en_us.json` (`description.mekanism.modification_station`, `description.mekanism.*_unit`, `module.mekanism.*`); `data/mekanism/recipes/` module recipes.

## NuclearCraft

| Set | Pieces | Upgrade path |
|---|---|---|
| **Hazmat** | Hazmat Mask, Hazmat Chest, Hazmat Pants, Hazmat Boots | **None** — shaped from leather armour pieces plus bioplastic, steel and wool |
| **HEV** | HEV Helmet, HEV Chest, HEV Pants, HEV Boots | **Hazmat → HEV**: each HEV piece is shaped from the matching Hazmat piece + Plate Extreme + Lithium Ion Cell |
| Tough | Tough Helmet, Tough Chest, Tough Pants, Tough Boots | **None** — shaped from Tough Alloy Ingots |

- The Hazmat-to-HEV step is ordinary shaped crafting: the new piece does not inherit the Hazmat piece's enchantments.
- NuclearCraft's Spaxel tools (Thorium Spaxel, Tough Spaxel) are tools, not armour or weapons.

> [!info] Sourced
> ForgeBase item pages `nuclearcraft/hazmat_mask`, `tough_helmet`, `hev_helmet`; `NuclearCraft` jar recipes `data/nuclearcraft/recipes/{hazmat_*,hev_*,tough_*}.json` (HEV: matching Hazmat piece + Plate Extreme + Lithium Ion Cell).

## Botania and MythicBotany

| Set | Pieces / weapons | Upgrade path |
|---|---|---|
| Manasteel | 4 armour pieces; sword, axe, pickaxe, shovel, hoe, shears | **Manasteel armour → Terrasteel armour**: the `botania:armor_upgrade` recipe (4 Terrasteel Ingots + 2 Livingwood Twigs + the seasonal rune + the Manasteel piece); the output copies the Manasteel piece's NBT (enchantments, name, damage). Manasteel weapons/tools have no upgrade into Terrasteel |
| Elementium | 4 armour pieces; sword, axe and tools | **None** — a sidegrade to Manasteel (same defence and enchantability, higher durability, pixie ability), crafted from Elementium |
| Manaweave | 4 robe pieces | **None** — full set cuts tool/rod mana costs by 40% and boosts rods; no upgrade |
| **Terrasteel** | 4 armour pieces; Terra Blade, Terra Truncator, Terra Shatterer | Armour is made only through the Manasteel upgrade above; the weapons are crafted from Terrasteel Ingots. **Terrasteel → Alfsteel** in the smithing table (below) |
| **Alfsteel** (MythicBotany) | 4 armour pieces; Alf Blade, Alf Truncator, Alf Shatterer | **Terrasteel piece → Alfsteel piece** in the smithing table: Outlandish Smithing Template + Alfsteel Ingot + the Terrasteel item |

Botania's extra weapon and tool upgrades:

- **Terra Blade → Thundercaller or Starcaller**: both are shaped recipes that consume a Terra Blade (plus an Ender Air Bottle, Elementium Ingots and a Mana Diamond or Dragonstone).
- **Thorn Chakram → Flare Chakram**: shaped, consumes the Thorn Chakram.
- **Terra Shatterer rank D → SS**: drop the tool on a Mana Pool in outputting mode (sneak-right-click the pool with the Wand of the Forest to toggle). Stored mana thresholds: C 10,000; B 1,000,000; A 10,000,000; S 100,000,000; SS 1,000,000,000. Rank only widens the active ability (sneak-right-click toggles it; D has no ability). The ability drains the tool's stored mana while idle, so a rank can drop if it sits exactly on a threshold. The Mana Tablet in the Terra Shatterer's crafting recipe also contributes its stored mana to the new tool.
- **Terra Shatterer tipping**: shapeless crafting with an Elementium Pickaxe gives the Shatterer the Elementium Pickaxe's voiding power; irreversible; it also works on the Alf Shatterer.
- **Other Botania weapons**: Mana Blaster, Livingwood Bow, Crystal Bow and Thorn Chakram have no upgrade path (Flare Chakram is the only chakram upgrade above).
- **Ancient Wills**: the Terrasteel and Alfsteel helmets accept the six Wills dropped by the Gaia Guardian II; effects fire on critical hits with a full set. **Code-level caveat:** in MythicBotany 4.0.4 only Dharok is handled for a full Alfsteel set (MythicBotany's own event listener); the other five call Botania's `TerrasteelHelmItem.onEntityAttacked`, which requires the full Terrasteel set.
- **Enchanting**: use the Apotheosis table or Botania's **Mana Enchanter** (11×7 multiblock: 17 Obsidian, 10 Mystical Flowers, 6 Mana Pylons, 1 Lapis Block; the books are not consumed, only the first enchantment on each book is read, and pre-enchanted items cannot be placed).

MythicBotany's Alfsteel details: the Outlandish Smithing Template drops at 15% from a witch or evoker killed by a player holding an Elementium Sword in the main hand (the `mythicbotany:elementium_weapons` tag contains only that sword), and can be duplicated into three with 1 template + 4 gold ingots + 3 Elementium Ingots + 1 Explosive Lens. In this pack Alfsteel Ingots are made on Botania's Terrestrial Agglomeration Plate from Dragonstone + Pixie Dust + Elementium Ingot at 1,500,000 mana (the pack's `botanicalextramachinery` data file; the mod's Mana Infuser recipe is removed). Alfsteel gear costs more mana per durability, has 4,600-durability tools, 5,200-durability armour, and the extra per-piece armour bonuses (reach, knockback resistance, speed, jump). An Alfsteel Pylon repairs damaged Alfsteel gear (or Mending gear) thrown on top of it at 5 durability per tick, at half the per-durability cost of in-inventory repair. Full detail is in the Botania and MythicBotany source and jars.

> [!info] Sourced
> Botania 1.20.1-456-FORGE: `BotaniaAPIImpl.java` (armour materials and tool tiers), `ArmorUpgradeRecipe.java`, `TerraShattererItem.java`, `TerraShattererTippingRecipe.java`, `ManaUpgradeRecipe.java`, `ManaEnchanterBlockEntity.java`, `TerrasteelHelmItem.java`, `gaia_guardian_2.json`, jar lexicons (`tools/terrasteel_armor`, `terra_pick`, `terra_sword`, `terra_axe`, `elf_gear`, `mana_gear`, `manaweave`, `devices/mana_enchanting`) and recipes; MythicBotany 1.20.1-4.0.4: jar lexicon `mythicbotany_lexicon`, `mythicbotany/alftools/*`, `TileAlfsteelPylon.java`, `EventListener.java`, smithing recipes and template loot modifier; pack 0.0.53.3 `config/mythicbotany.json5`, `config/botania-common.toml`, `kubejs/data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json`, `recipe_change/remove_recipes.js` (Mana Infuser removed); ForgeBase item pages `botania/thunder_sword`, `botania/star_sword`, `botania/terra_sword`, `botania/terra_pick`, `botania/terra_axe`, `mythicbotany/alfsteel_helmet`, `mythicbotany/alfsteel_sword`.

## Blood Magic

| Set / tools | Pieces / weapons | Upgrade path |
|---|---|---|
| **Living Armour** | Living Helmet, Chestplate, Leggings, Boots | **Scaling system**: made in a binding Alchemy Array from Iron armour + Binding Reagent (needs a Common Tartaric Gem to hold the Will it uses). It starts with **100 upgrade points**; the **Ritual of Living Evolution** raises that to **300**. Upgrade Tomes teach one level of a skill (and the Sound of the Cleansing Soul ritual respecs the armour back into Tomes); the **Training Bracelet** tracks up to 16 upgrades and caps their levels. Anointments are temporary buffs applied with a keypress or a smithing table and wear off with use. See [[01. Blood Magic\|Blood Magic]] and [[01. Rituals\|Rituals]] |
| **Sentient tools** | Sentient Sword, Axe, Scythe (weapons); Sentient Pickaxe, Shovel | **No tier upgrade.** Crafted in the Soul Forge from a Petty Tartaric Gem + the matching iron tool. Their scaling is **Demon Will levels 1–7** (16 → 4,000 will of the attuned aspect; right-click to recalculate; bonuses, attack speed and aspect riders per level), and they have enchantability 50. Full tables are on [[08. Sentient tools\|Sentient tools]] |

- Blood Magic's **Upgrade Tomes** (Living Armour Upgrade Tome) are Living Armour only, not Sentient tools.
- Throwing Daggers (Iron, Amethyst, Syringe, Tipped Amethyst) and the Dagger of Sacrifice are single items with no upgrade path.

> [!info] Sourced
> ForgeBase item pages `bloodmagic/livinghelmet`, `bloodmagic/livingplate`, `bloodmagic/upgradetome`, `bloodmagic/soulsword`, `bloodmagic/soulaxe`, `bloodmagic/soulscythe`; `BloodMagic-1.18-1.20.1-3.3.8-50.jar` guide entries `alchemy_array/living_equipment/{living_basics,living_tomes,living_upgrades,training_bracelet}.json`, `alchemy_table/anointments.json`; [[01. Blood Magic|Blood Magic]], [[01. Rituals|Rituals]], [[08. Sentient tools|Sentient tools]].

## PneumaticCraft: Repressurized

| Set / weapon | Pieces | Upgrade path |
|---|---|---|
| Compressed Iron | Helmet, Chestplate, Leggings, Boots | **Crafted** from leather armour + Compressed Iron Ingots; then **Compressed Iron piece → Pneumatic piece** (crafted: the Compressed Iron piece + Air Canister + Finished PCB) |
| **Pneumatic Armor** | Helmet, Chestplate, Leggings, Boots | **Scaling system**: install upgrades in a **Charging Station** (the same station pressurises the armour). Common upgrades: Armor Upgrade (up to 4 per piece; 2 upgrades = Diamond-level protection), Volume Upgrade (up to 25), Item Life Upgrade (up to 5, auto-repair), Speed Upgrade, Air Conditioning, Radiation Shielding and more; piece-specific ones include Jet Boots tiers I–V (boots), Jumping I–IV (leggings), Night Vision, SCUBA, Entity/Block Tracker, Security, Range, Magnet and Elytra (helmet/chestplate). The `pneumaticcraft.armor.options` key opens a GUI that configures them |
| Minigun | — | **Upgraded in a Charging Station** with upgrades such as Range, Speed, Dispenser, Item Life, Security, Volume and Creative Supply; it also takes Minigun Ammo cartridges |

> [!info] Sourced
> ForgeBase item pages `pneumaticcraft/compressed_iron_helmet`, `pneumaticcraft/pneumatic_helmet`, `pneumaticcraft/armor_upgrade`, `pneumaticcraft/jet_boots_upgrade_1`, `pneumaticcraft/minigun`; `pneumaticcraft-repressurized-6.0.23+mc1.20.1.jar` Patchouli entry `entries/armor/overview.json` and `assets/pneumaticcraft/lang/en_us.json` (`pneumaticcraft.armor.upgrade.*`, `pneumaticcraft.gui.tooltip.item.pneumaticcraft.minigun`).

## Just Dire Things

| Set | Pieces / weapons | Upgrade path |
|---|---|---|
| Ferricore | 4 armour pieces; sword, axe, bow (and tools) | **Crafted** from Ferricore Ingots |
| Blazegold | same | **Ferricore → Blazegold** in the smithing table: the Ferricore item + Blazegold Ingot + Template: Blazegold |
| Celestigem | same | **Blazegold → Celestigem** in the smithing table: the Blazegold item + Celestigem + Template: Celestigem |
| Eclipse Alloy | same | **Crafted fresh** from Eclipse Alloy Ingots in this pack — the pack removes all Eclipse Alloy template-upgrade recipes (`justdirethings:eclipsealloy_*-templateupgrade`, `bow_eclipsealloy-templateupgrade`) |

- **Installed upgrades**: 40+ "Upgrade: …" items (Flight, Elytra, Hammer, Ore Miner, Treefeller, Smelter, Instant Break, Death Protection, Run Speed, Walk Speed, Swim Speed, Jump Boost, Step Assist, Night Vision, Water Breathing, Lava Immunity, Negate Fall Damage, Invulnerability, Time Protection, Glowing, Ore Scanner, Ore X-Ray, Mob Scanner, Drops Teleport, Homing Arrow, Yondu Arrow, Splash, Lingering, Potion Arrow, Decoy, Earthquake, Ground Stomp, Skysweeper, Lawnmower, Leafbreaker, Mind Fog, Mental Obliteration, Cauterize Wounds, Debuff Remover, Extinguish, Phase, Stupefy and Upgrade: Blank). An upgrade is installed by combining the tool or armour and the upgrade in a **smithing table** (`justdirethings:ability` recipes); the tier upgrades above keep the installed upgrades. Shift-click the held tool to configure/toggle upgrades.
- The pack rewrites several upgrade recipes (e.g. Flight, Death Protection, Glowing, Homing, Ore X-Ray, Phase, Instant Break) and removes others.

> [!info] Sourced
> ForgeBase — Just Dire Things guide (<https://forgebase.johnhalls.com/projectinfinity/mods/just-dire-things>), item pages `justdirethings/ferricore_helmet`, `blazegold_helmet`, `celestigem_helmet`, `eclipsealloy_helmet`, `ferricore_sword`, `bow_ferricore`, the four `template_*` pages; ForgeBase tweaks page `tweaks/just-dire-things` (Eclipse Alloy template-upgrade removals); `Forge-justdirethings-1.2.1.jar` `justdirethings:tier_upgrade` and `justdirethings:ability` recipes; pack `overrides/kubejs/server_scripts/mods_recipes/justdirethings/add.js` and `recipe_change/remove_recipes.js`.

## Outer End

| Set | Pieces | Upgrade path |
|---|---|---|
| **Cobalt Crystal** | Helmet, Chestplate, Leggings, Boots | **Diamond armour → Cobalt Crystal**: smithing with Cobalt Crystal Shard + Cobalt Upgrade Template |
| **Mint Crystal** | Helmet, Chestplate, Leggings, Boots | **Diamond armour → Mint Crystal**: smithing with Mint Crystal Shard + Mint Upgrade Template |
| **Rose Crystal** | Helmet, Chestplate, Leggings, Boots | **Diamond armour → Rose Crystal**: smithing with Rose Crystal Shard + Rose Upgrade Template |

- Each upgrade template has a duplication recipe (the template + the matching Crystal + a diamond).
- Ancient Ice Cap and Glowing Ancient Ice Cap (shaped from Ancient Stone + ice) and the Sinker Dagger (Stick + Sinker Tooth) have **no upgrade path**.

> [!info] Sourced
> ForgeBase item pages `outer_end/cobalt_crystal_helmet`, `outer_end/mint_crystal_helmet`, `outer_end/rose_crystal_helmet`, `outer_end/cobalt_upgrade_template`, `outer_end/ancient_ice_cap`, `outer_end/glowing_ancient_ice_cap`, `outer_end/sinker_dagger`; `TheOuterEnd-1.0.13.jar` `data/outer_end/recipes/{cobalt,mint,rose}_*.json` (`minecraft:smithing_transform`).

## Advanced Netherite

| Set | Pieces / weapons | Upgrade path |
|---|---|---|
| Netherite-Iron | 4 armour pieces; sword, axe (and pickaxe, shovel, hoe) | **Netherite → Netherite-Iron**: smithing with Netherite-Iron Ingot + vanilla Netherite Upgrade Smithing Template |
| Netherite-Gold | same | **Netherite-Iron → Netherite-Gold**: smithing with Netherite-Gold Ingot + vanilla Netherite Upgrade Template |
| Netherite-Emerald | same | **Netherite-Gold → Netherite-Emerald**: smithing with Netherite-Emerald Ingot + vanilla Netherite Upgrade Template |
| Netherite-Diamond | same | **Netherite-Emerald → Netherite-Diamond**: smithing with Netherite-Diamond Ingot + vanilla Netherite Upgrade Template |

- The alloy ingots themselves form a shapeless chain: Netherite-Iron Ingot = netherite ingot + iron ingot; Netherite-Gold = Netherite-Iron Ingot + gold; Netherite-Emerald = Netherite-Gold Ingot + emerald; Netherite-Diamond = Netherite-Emerald Ingot + diamond.
- Every step is a smithing transform, so enchantments and other NBT carry along.

> [!info] Sourced
> ForgeBase item pages `advancednetherite/netherite_iron_helmet`, `netherite_gold_helmet`, `netherite_emerald_helmet`, `netherite_diamond_helmet`, `netherite_diamond_sword` and the four `netherite_*_ingot` pages; `advancednetherite-forge-2.1.3-1.20.1.jar` `data/advancednetherite/tags/items/{helmets,swords,…}/upgrade_to_netherite_*.json` (the upgrade chain netherite → iron → gold → emerald → diamond) and `recipes/*_smithing.json`.

## Draconic Evolution

| Set / weapon | Pieces | Upgrade path |
|---|---|---|
| Wyvern Chestpiece | chestpiece | **Diamond Chestplate → Wyvern Chestpiece** by Fusion Crafting (WYVERN tier, 8,000,000 energy) |
| Draconic Chestpiece | chestpiece | **Wyvern Chestpiece → Draconic Chestpiece** by Fusion Crafting (DRACONIC, 32,000,000) |
| Chaotic Chestpiece | chestpiece | **Draconic Chestpiece → Chaotic Chestpiece** by Fusion Crafting (CHAOTIC, 128,000,000) |
| Wyvern / Draconic / Chaotic weapons | sword, axe, bow, pickaxe, shovel, hoe | **Same three-step Fusion Crafting chain**: Wyvern from the diamond tool/bow, Draconic from the Wyvern one, Chaotic from the Draconic one |
| Staff of Power (Draconic / Chaotic) | staff | Separate Fusion Crafting recipes built around the Draconic or Chaotic pickaxe + sword + shovel and energy cores (25,600,000 and 1,024,000,000 energy) |

- The pack's fusion recipes stage through `kubejs:<item>` dummy items: each fusion produces the dummy, then a shapeless swap turns it into the Draconic Evolution item. The catalyst of the next tier is the previous tier's dummy item, so the chain is **diamond → Wyvern → Draconic → Chaotic**.
- **Modules** are the scaling system: tiered Draconium, Wyvern, Draconic and Chaotic modules (AOE, Damage, Energy, Flight, Jump, Speed, Shield Capacity/Control/Recovery, Undying, Projectile Accuracy/Damage/Gravity/Penetration/Velocity, Auto Feed, Auto Fire, Aqua Adapt, Hill Step, Mining Stabilizer, Night Vision, Ender Collection, Junk Filter, Tree Harvest and others for tools; the chestpiece takes shield/flight/etc.). Hold the modular item and press the **Tool Modules** key (Shift+C by default) to open the module grid and install them.
- Draconic Evolution's fusion `IFusionDataTransfer` copies the catalyst's enchantments, `affix_data`, installed modules and stored energy to the result, so the tier chain keeps those.

> [!info] Sourced
> ForgeBase item pages `draconicevolution/wyvern_chestpiece`, `draconic_chestpiece`, `chaotic_chestpiece`, `wyvern_sword`, `chaotic_staff`, the `item_wyvern_*` module pages; ForgeBase — Draconic Evolution guide (<https://forgebase.johnhalls.com/projectinfinity/mods/draconic-evolution>); pack `overrides/kubejs/data/draconicevolution/recipes/tools/*.json` (fusion recipes using `kubejs:*` dummies) and `mods_recipes/draconic_evolution/add_kubejs.js`; `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar` recipes and modules; Draconic Evolution source, branch `1.20`: `IFusionDataTransfer.java`, `IFusionRecipe.java`, `ModularItemMenu.java`, `KeyBindings.java`.

## Draconic Additions

| Set | Pieces | Upgrade path |
|---|---|---|
| Inert Potato | Helmet, Chestplate, Leggings, Boots | **Crafted** from Poisonous Potato + Potato |
| **Infused Potato** | Helmet, Chestplate, Leggings, Boots | **Inert Potato piece → Infused Potato piece**: shaped with the Inert piece + Draconium Ingot + Redstone Block |

> [!info] Sourced
> ForgeBase item pages `draconicadditions/inert_potato_helm`, `draconicadditions/infused_potato_helm`, `inert_potato_chest`, `infused_potato_chest`.

## ProjectE and ProjectExtended

| Set / weapon | Pieces | Upgrade path |
|---|---|---|
| Dark Matter | Helmet, Chestplate, Leggings, Boots; sword, axe, hammer (and pickaxe) | **Crafted fresh** from Dark Matter (sword/axe/hammer also use a diamond) |
| **Red Matter** | same slots | **Dark Matter piece → Red Matter piece**: shaped from the Dark Matter piece + Red Matter (the sword, axe, pickaxe and hammer likewise take the Dark Matter tool + Red Matter) |
| **Gem Armor** | Helmet, Chestplate, Leggings, Boots | **Red Matter piece → Gem piece**: the pack's own shaped recipes (the mod's recipes are removed). Each gem piece uses the matching Red Matter piece + **Infinity 8** + Klein Star Omega + ProjectE items: Helmet — Body Stone, Evertide Amulet, Soul Stone; Chestplate — Body Stone, Evertide Amulet, Soul Stone; Leggings — Black Hole Band, Body Stone; Boots — Body Stone, Swiftwolf's Rending Gale |
| Dark Matter Trident | trident | **Trident → Dark Matter Trident**: shaped from Trident + Dark Matter + a diamond |
| Red Matter Trident | trident | **Dark Matter Trident → Red Matter Trident**: shaped from the Dark Matter Trident + Dark Matter + Red Matter |

- The Dark Matter → Red Matter and Dark Matter Trident → Red Matter Trident steps are plain shaped recipes, so they make a new item and do not carry enchantments; the pack's Gem Armor recipes are also shaped.
- ProjectExtended also adds Dark Matter and Red Matter shields; ProjectE's Gem set is armour only (no Gem tools in this pack).

> [!info] Sourced
> ForgeBase item pages `projecte/dm_helmet`, `rm_helmet`, `gem_helmet`, `gem_chestplate`, `gem_leggings`, `gem_boots`, `dm_sword`, `rm_sword`, `rm_axe`, `rm_pick`, `projectextended/dark_matter_trident`, `projectextended/red_matter_trident`; `ProjectE-1.20.1-PE1.0.1.jar` recipes `data/projecte/recipes/{dm,rm,gem}_*.json`; `ProjectExtended-1.20.1-1.5.0.jar` trident recipes; pack `overrides/kubejs/server_scripts/mods_recipes/projecte/add.js` (pack-added Gem Armor recipes) and `recipe_change/remove_recipes.js` (`projecte:gem_*` removed).

## Cataclysm (L_Ender's Cataclysm)

| Set / item | Pieces / weapons | Upgrade path |
|---|---|---|
| **Ignitium** | Helmet, Chestplate, Leggings, Boots | **Netherite armour → Ignitium**: smithing with Ignitium Ingot + Ignitium Upgrade Smithing Template (template crafted from Blaze Powder + Nether Bricks + Netherite Upgrade Template) |
| Ignitium Elytra Chestplate | chestpiece | **Ignitium Chestplate + Elytra** by **weapon fusion** at the Mechanical Fusion Anvil |
| **Cursium** | Helmet, Chestplate, Leggings, Boots | **Netherite armour → Cursium**: smithing with Cursium Ingot + Cursium Upgrade Smithing Template (template crafted from Black Steel Ingot + Netherite Upgrade Template + gold ingot) |
| **Monstrous Helm** | helmet | **Netherite Helmet → Monstrous Helm**: smithing with Monstrous Horn + Netherite Upgrade Template |
| Bone Reptile Helmet / Chestplate | 2 pieces | **None** — helmet shaped from Ancient Metal Ingot + Kobolediator Skull + Koboleton Bone; chestplate from Ancient Metal Ingot + Koboleton Bone |
| Bloom Stone Pauldrons | standalone piece | **None** — shaped from Amethyst Crab Shell |
| Black Steel weapons | Sword, Axe (and Pickaxe) | **None** — shaped from Black Steel Ingots |
| Weapon fusion upgrades | Brontes; Gauntlet of Bulwark; Gauntlet of Maelstrom; The Immolator; Void Assault Shoulder Weapon; Void Forge; Wrath of the Desert | **Weapon fusion** at the Mechanical Fusion Anvil: Infernal Forge + Astrape → Brontes; Gauntlet of Guard + Bulwark of the Flame → Gauntlet of Bulwark; Gauntlet of Guard + Sandstorm in a Bottle → Gauntlet of Maelstrom; The Annihilator + Ignitium Ingot → The Immolator; Wither Assault Shoulder Weapon + Void Core → Void Assault Shoulder Weapon; Infernal Forge + Void Core → Void Forge; Cursed Bow + Sandstorm in a Bottle → Wrath of the Desert |
| Other weapons | Soul Render, The Incinerator, The Annihilator, Astrape, Ceraunus, Meat Shredder, Laser Gatling, Coral Spear, Coral Bardiche, Ancient Spear, Cursed Bow, Wither Assault Shoulder Weapon, Infernal Forge, and the boss-drop weapons (Athame, Khopesh, Tidal Claws, Gauntlet of Guard, Wrath of the Desert, etc.) | **None** beyond the fusion recipes listed above — shaped or boss drops |

- Shields: Azure Sea Shield, Black Steel Targe, Bulwark of the Flame — shaped; no upgrade path except Bulwark of the Flame being an ingredient for Gauntlet of Bulwark.
- Sticky Gloves, Sturdy Boots, Blazing Grips and the Chitin Claw are Curios, not armour.

> [!info] Sourced
> ForgeBase item pages under `cataclysm/` (e.g. `ignitium_helmet`, `ignitium_elytra_chestplate`, `cursium_helmet`, `monstrous_helm`, `bone_reptile_helmet`, `bloom_stone_pauldrons`, `black_steel_sword`, `ignitium_upgrade_smithing_template`, `cursium_upgrade_smithing_template`, `soul_render`, `the_incinerator`, `the_immolator`, `brontes`, `gauntlet_of_bulwark`, `gauntlet_of_maelstrom`, `void_assault_shoulder_weapon`, `void_forge`, `wrath_of_the_desert`, `mechanical_fusion_anvil`); `L_Enders_Cataclysm-3.31.jar` `data/cataclysm/recipes/weapon_infusion/*.json` (`cataclysm:weapon_fusion`) and `recipes/smithing/*.json`.

## Allthemodium

| Set | Pieces / weapons | Upgrade path |
|---|---|---|
| **Allthemodium** | 4 armour pieces; sword, axe (and pickaxe, shovel, hoe) | **Netherite → Allthemodium**: smithing with Allthemodium Ingot + Allthemodium Upgrade Smithing Template |
| **Vibranium** | same | **Allthemodium → Vibranium**: smithing with Vibranium Ingot + Vibranium Upgrade Template |
| **Unobtainium** | same | **Vibranium → Unobtainium**: smithing with Unobtainium Ingot + Unobtainium Upgrade Template |
| Allthemodium Alloy weapons | Alloy Blade, Alloy Axe (and Alloy Pick, Alloy Shovel, Alloy Paxel) | **Combination crafts**: Alloy Blade = Allthemodium Sword + Vibranium Sword + Unobtainium Sword; Alloy Axe = the three axes; Alloy Pick/Shovel = the three matching tools; Alloy Paxel = Alloy Sword + Alloy Axe + Alloy Pick + Alloy Shovel (shapeless, pack scripts) |

- All upgrade templates are craftable (e.g. Allthemodium Upgrade Template + Deepslate + netherite ingot duplicates it; Vibranium uses Allthemodium Ingot + Ancient Stone; Unobtainium uses Vibranium Ingot + End Stone).

> [!info] Sourced
> ForgeBase item pages `allthemodium/allthemodium_helmet`, `vibranium_helmet`, `unobtainium_helmet`, `allthemodium_sword`, `alloy_sword`, the three `*_upgrade_smithing_template` pages; `allthemodium-1.20.1-47.1.25-2.5.8.jar` `data/allthemodium/recipes/smithing/*_smithing.json`; pack `overrides/kubejs/server_scripts/mods_recipes/allthemodium/allthemodium_and_alloys.js` (alloy weapons).

## Cyclic

| Set / item | Pieces / weapons | Upgrade path |
|---|---|---|
| Emerald | Helmet, Chestplate, Leggings, Boots; sword, axe | **None** — shaped from emeralds |
| **Crystallized Obsidian** | Helmet, Chestplate, Leggings, Boots | **Diamond armour piece → Crystallized Obsidian piece**: shaped from the diamond piece + Crystallized Obsidian (`cyclic:gem_obsidian`) |
| Crystallized Obsidian weapons | Crystal Sword, Crystal Axe | **No weapon upgrade** — shaped from a diamond + Crystallized Obsidian (not from a diamond sword/axe) |
| Vision Helmet | helmet | **None** — shaped from Crystallized Amber + Glowstone |
| Material weapons | Amethyst, Copper, Emerald, Nether, Sandstone, Crystal swords and axes | **None** — crafted from each material |

> [!info] Sourced
> ForgeBase item pages `cyclic/emerald_helmet`, `cyclic/crystal_helmet`, `cyclic/glowing_helmet`; `Cyclic-1.20.1-1.13.7.jar` `data/cyclic/recipes/crystal_*.json` (armour from `minecraft:diamond_*` + `cyclic:gem_obsidian`; sword/axe from `minecraft:diamond` + `cyclic:gem_obsidian`).

## Avaritia (Re:Avaritia) and Avaritia Expand

| Set / weapon | Pieces | Upgrade path |
|---|---|---|
| **Infinity armour** | Infinity Helmet, Chestplate, Pants, Boots | **Combination craft** in the Extended Crafting table, not a one-to-one tier upgrade: each piece combines same-slot endgame pieces from several mods (e.g. the Helmet takes the Quantum Helmet, Chainmail Helmet, Allthemodium Helmet, Unobtainium Helmet, Vibranium Helmet and Ender Dragon Helmet; the Chestplate takes the Quantum, Netherite-Diamond, Allthemodium, Unobtainium and Vibranium Chestplates + Infinity Ingot; the Pants take Quantum, Allthemodium, Unobtainium, Vibranium and Ender Dragon Leggings + Infused Lava Leggings; the Boots take Quantum, Netherite-Diamond, Allthemodium, Unobtainium and Vibranium Boots + Frost-Lava Boots) |
| **Infinity weapons** | Sword of the Cosmos (Sword of the Cosmos recipe combines many swords, e.g. Fluix Sword, Allthemodium Alloy Blade, Allthemodium, Unobtainium and Vibranium Swords, Infused Lava Sword, The Forbidden Blade); Longbow of the Heavens (many bows); Crossbow of the Inferno; Trident of the Sea Abyss; Shield of the Earth Core; Nature's Ruin (axe, combines many axes) | **Combination crafts** in the Extended Crafting/Avaritia tables; no tier chain |
| Crystal and Blaze weapons | Crystal Sword, Axe, Bow, Pickaxe; Blaze Skull Sword, Blaze Bush Axe, Blaze Shining Bow, Blaze Lava Pickaxe | **None** — crafted from Crystal Matrix or Blaze materials |
| Avaritia Expand: Blaze armour and Crystal Matrix armour | 4 pieces each; Blaze Bow, Crystal Matrix Bow; Blaze Shield, Crystal Matrix Shield | **None** — crafted from Blaze Cube / Crystal Matrix materials |

> [!info] Sourced
> ForgeBase item pages `avaritia/infinity_helmet`, `infinity_chestplate`, `infinity_pants`, `infinity_boots`, `infinity_sword`, `infinity_axe`, `infinity_bow`, `blaze_sword`, `crystal_sword`, `avaritia_expand/blaze_helmet`, `avaritia_expand/crystal_helmet`.

## Endless Biomes

| Set / item | Pieces / weapons | Upgrade path |
|---|---|---|
| **Anklor Shell** | Helmet, Chestplate, Leggings, Boots | **Iron armour → Anklor Shell**: smithing with Anklor Shell Plate + Anklor Upgrade Template (template crafted from Arkan + iron ingot) |
| Void-Touched | Boots, Leggings; Void-Touched Blade | **None** — no recipe in ForgeBase |

> [!info] Sourced
> ForgeBase item pages `endlessbiomes/anklor_shell_armour_helmet`, `endlessbiomes/anklor_upgrade_template`; `EndlessBiomes 1.6.1 - 1.20.1.jar` `data/endlessbiomes/recipes/anklor_*_recipe.json` (`minecraft:smithing_transform` from iron armour).

## Ender Dragon Loot

| Set / item | Pieces / weapons | Upgrade path |
|---|---|---|
| **Dragon Armor** | Helmet, Boots, Leggings, Body (chestplate) | **Netherite armour → Dragon Armor**: smithing with Dragon Scale + Dragon Smithing Template |
| **Dragon weapons/tools** | Dragon Sword, Dragon Axe (and Dragon Pickaxe, Shovel, Hoe) | **Netherite weapon/tool → Dragon version**: same smithing recipe with the matching netherite item |

- The Dragon Smithing Template has a duplication recipe: template + Netherite Ingot + Dragon Scale.

> [!info] Sourced
> ForgeBase item pages `ender_dragon_loot/dragon_armor_helmet`, `dragon_sword`, `dragon_upgrade_template`; `ender_dragon_loot-1.20.1.jar` `data/ender_dragon_loot/recipes/dragon_*_upgrade.json` (`minecraft:smithing_transform`).

## Redstone Arsenal

| Set / item | Pieces / weapons | Upgrade path |
|---|---|---|
| Flux-Infused | Helmet, Chestplate, Leggings, Boots; Sword, Axe, Bow, Crossbow, Hammer, Trident, Shield (and tools) | **None** — shaped from Flux-Infused materials (ingot, plating, gem, obsidian rod). The gear has an Empowered/flux mode, but no tier-upgrade recipe |

> [!info] Sourced
> ForgeBase item pages `redstone_arsenal/flux_helmet`, `redstone_arsenal/flux_sword`; `redstone_arsenal-1.20.1-8.0.1.24.jar` recipes `data/redstone_arsenal/recipes/flux_*.json`; jar `assets/redstone_arsenal/lang/en_us.json` (`info.redstone_arsenal.mode.1` = Empowered); ForgeBase — Redstone Arsenal guide (<https://forgebase.johnhalls.com/projectinfinity/mods/redstone-arsenal>) notes no tier ladder.

## AdvancedAE

| Set | Pieces | Upgrade path |
|---|---|---|
| **Quantum armour** | Quantum Helmet, Chestplate, Leggings, Boots | **Netherite piece → Quantum piece**: shaped from the matching Netherite piece + Quantum Alloy Plate ×2 + Quantum Processor ×4, ME Wireless Access Point, Quantum Storage Component (each piece has two recipes; the other is the `quantum_*_item_reset` shapeless reset). Then **upgrade cards** |

- **Quantum armour cards** are the scaling system: each piece is linked to the ME system, and with a piece worn, **N** (default) opens the Quantum Armor Config. Cards include Flight, Walk/Sprint/Swim Speed, Jump Height, Step Assist, Strength, Attack Speed, Reach Boost, HP Buffer, Evasion, Regeneration, Magnet, Luck Boost, Night Vision, Water Breathing, Lava Immunity, Fall Damage negation, No Flight Drift, Auto Feed, Auto Stock, ME Recharging, Pick-Craft and Portable Workbench. Cards are toggled/tuned in that menu; some perks only work while in range of the access point.

> [!info] Sourced
> ForgeBase item pages `advanced_ae/quantum_helmet`, `quantum_chestplate`, `quantum_leggings`, `quantum_boots`; ForgeBase — AdvancedAE guide (<https://forgebase.johnhalls.com/projectinfinity/mods/advancedae>); `AdvancedAE-1.3.6-1.20.1.jar` `assets/advanced_ae/lang/en_us.json` (`gui.upgrades.advanced_ae.*`, `item.advanced_ae.*_card`, `key.advanced_ae.quantum_armor_config`).

## Smaller sets and single items

| Mod | Set / item | Upgrade path |
|---|---|---|
| Thunder Relics | Thunder Royal (Thunder Crown helmet, Chestplate, Leggings, Boots) + Royal Glaive | **None** — no recipe in ForgeBase (boss/loot items) |
| Mutant Monsters | Mutant Skeleton Boots, Chestplate, Leggings (no helmet) + Hulk Hammer | **None** — chestplate shaped from Mutant Skeleton Arms + Rib Cage; no tier upgrade |
| Aether Dragon | Shaday "Chainmail" helmet, chestplate, leggings (no boots) | **None** — no recipe in ForgeBase |
| AE2 | Certus Quartz and Nether Quartz Sword and Axe → **Fluix** Sword and Axe | **Quartz → Fluix** smithing: any quartz sword/axe (the `ae2:quartz_sword` / `quartz_axe` tags include Certus and Nether Quartz) + Fluix Block + Fluix Upgrade Template (template = paper + any fluix gem). The Charged Staff is a single shaped item |
| NeoECOAE | Aluminum sword/axe → Aluminum Alloy; Tungsten sword/axe → Black Tungsten Alloy | **Smelting-free smithing chains**: Aluminum → Aluminum Alloy (aluminum alloy ingot + template) and Tungsten → Black Tungsten Alloy (black tungsten alloy ingot + template); templates are shapeless Energized Fluix Crystal + the alloy ingot. Same chains for the matching pickaxe, shovel, hoe |
| Apotheosis | Inert Trident → Trident | **Infusion Enchanting** (Eterna 20–30, Quanta 20–50, Arcana ≥35) — see [[02. Enchanting progression\|Enchanting progression]] |
| Wither Skeleton Tweaks | Immolation Blade; Blazing Immolation Blade | **None** — both shaped separately (Nether Star + stick + Lava Bucket or Blaze Rod); neither uses the other |
| Industrial Foregoing | Infinity Hammer; Infinity Trident | **None** — Dissolution Chamber recipes; no tier upgrade |
| ProjectExtended | Dark Matter / Red Matter Trident and shields | Trident chain as under ProjectE; shields crafted; no further upgrade |
| Void Lords | Dragonbane, Abyss Harpoon, Deluge Staff, Prism Staff, Tide Staff, Whirlpool Blade | **None** — shaped from boss materials |
| Bosses of Mass Destruction | Earthdive Spear, Staff of Suppression | **None** — shaped from boss materials |
| Baubley Heart Canisters | Vitality Blade | **None** — shaped from the Heart Canisters, Heart Amulet and Soul Heart Crystal |
| EnderIO | The Ender (dark steel sword); Staff of Levity; Staff of Travelling | **None** — shaped (The Ender from dark steel ingot + wooden rod) |
| Actually Additions | Engineer's Goggles → **Engineer's Infrared Goggles**; AIOTs (Wooden → Netherite) | **Infrared Goggles** = shaped from Engineer's Goggles + Empowered Restonia Crystal + iron bars (consumes the plain goggles). **AIOT**: shapeless the five matching tools (axe, pickaxe, sword, shovel, hoe) of one vanilla tier into that tier's All-In-One Tool — a combination, not a tier chain. See [[10. Tools and Gear\|Tools and Gear]] |
| Mob Grinding Utils | Imaginary Not Here Sword | **None** — ForgeBase shows no recipe |

> [!info] Sourced
> ForgeBase item pages for each item named above (`thunderrelics/royal_helmet`, `mutantmonsters/mutant_skeleton_chestplate`, `ae2/fluix_sword`, `ae2/charged_staff`, `neoecoae/aluminum_alloy_upgrade_smithing_template`, `apotheosis/inert_trident`, `wstweaks/lava_blade`, `wstweaks/blaze_blade`, `industrialforegoing/infinity_hammer`, `void_lords/dragonbane`, `bosses_of_mass_destruction/earthdive_spear`, `bhc/blade_of_vitality`, `enderio/dark_steel_sword`, `actuallyadditions/engineers_goggles`, `actuallyadditions/engineers_goggles_advanced`, `mob_grinding_utils/null_sword`); `appliedenergistics2-forge-15.4.12.jar` tags `quartz_sword`/`quartz_axe` and fluix smithing recipes; `neoecoae-20.5.10.jar` smithing recipes; [[10. Tools and Gear|Tools and Gear]]; [[02. Enchanting progression|Enchanting progression]].

## Sources

| Source | What it supports | Trust |
|---|---|---|
| ForgeBase — Project Infinity 0.1 item pages (<https://forgebase.johnhalls.com/projectinfinity/items/…>, e.g. `armorplus/ender_dragon_helmet`, `mysticalagriculture/inferium_helmet`, `draconicevolution/wyvern_chestpiece`, `projecte/rm_helmet`, `cataclysm/soul_render`) | Every "made with …" sentence, the recipe type (shaped, smithing, transfer damage, awakening, fusion, weapon fusion), many "has N recipes"/"no recipe" statements, and Tags. 0.0.53.3 final recipe dump after KubeJS ran | Fan project (`forgebase.johnhalls.com`, John Hall) read from the published pack files and recipe dump; not official |
| ForgeBase — mod guides and tweak pages for Just Dire Things, Draconic Evolution, AdvancedAE, Redstone Arsenal, ArmorPlus, Blood Magic | Mechanics summaries (JDT upgrade installation and tier-upgrade retention; DE fusion and modules; AdvancedAE quantum cards; ArmorPlus recipe changes) | Same as above |
| Project Infinity 0.1 0.0.53.3 pack zip (<https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip>) | `overrides/config/{mythicbotany.json5,botania-common.toml,apotheosis/apotheosis.cfg}`; `overrides/kubejs/server_scripts/mods_recipes/{justdirethings/add,allthemodium/allthemodium_and_alloys,projecte/add,armorplus/add}.js`; `overrides/kubejs/server_scripts/recipe_change/{remove_recipes,replace_items}.js`; `overrides/kubejs/data/draconicevolution/recipes/tools/*.json`; `overrides/kubejs/data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json` | Primary pack files, read directly 22 Dec 2026 |
| Mod jars in the local Project Infinity 0.1 Prism instance (0.0.52.1 folder): ArmorPlus 20.2.3, BloodMagic 3.3.8-50, Botania 1.20.1-456-FORGE, Cataclysm 3.31, Cyclic 1.13.7, Draconic Evolution 3.1.2.621, Draconic Additions 2.4.1.5, Just Dire Things 1.1.7, Mekanism 10.4.16.80, Mystical Agriculture 7.0.24, Mystical Adaptations 1.0.1, MythicBotany 4.0.4, NuclearCraft Neoteric, Outer End 1.0.13, PneumaticCraft 6.0.23, ProjectE, ProjectExtended 1.5.0, Redstone Arsenal 8.0.1.24, Thermal Extra, Twilight Forest 4.3.2508, AdvancedAE 1.3.6 | Recipe JSONs, tags, guide entries and lang strings quoted in the per-section Sourced callouts | Primary mod files, read directly 22 Dec 2026; pack-final recipes were checked on the 0.0.53.3 ForgeBase item pages wherever the pack changes recipes |
| Mod source on GitHub: `Draconic-Inc/Draconic-Evolution` branch `1.20` (`IFusionDataTransfer.java`, `IFusionRecipe.java`, `ModularItemMenu.java`, `KeyBindings.java`); `WayofTime/BloodMagic` branch `1.20.1`; `VazkiiMods/Botania` tag `release-1.20.1-456`; `noeppi-noeppi/MythicBotany` `master` | Fusion catalyst data transfer, module GUI keybind, Living Armour guide text, Botania/MythicBotany mechanics | Primary mod source |
| [Minecraft Wiki — Smithing](https://minecraft.wiki/w/Smithing) | Smithing upgrades retain enchantments, trims, name, prior-work penalty and durability points lost | Community wiki, accessed 22 Dec 2026 |
| Vault notes [[01. Apotheosis\|Apotheosis]], [[02. Enchanting progression\|Enchanting progression]], [[01. Blood Magic\|Blood Magic]], [[01. Rituals\|Rituals]], [[08. Sentient tools\|Sentient tools]], [[10. Tools and Gear\|Tools and Gear]] | Module switches, Infusion Enchanting, Living Armour and Sentient tool mechanics, Actually Additions AIOT/goggles | Internal cross-references |
