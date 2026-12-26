---
type: mod
title: Blood Magic
summary: "Blood Magic 3.3.8-50 overview: the Life Essence reserve and the LP network (Soul Network), how to charge each, sigils, Blood Altar, runes and the ritual folder."
keywords:
  - blood magic
  - lp
  - life essence
  - life essence reserve
  - soul network
  - lp network
  - blood altar
  - sigils
  - living armour
  - mod
mod: Blood Magic
mod_version: 3.3.8-50
mod_id: bloodmagic
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
---

# Blood Magic

> [!abstract] In one line
> Blood Magic 3.3.8-50 overview: the Life Essence reserve and the LP network (Soul Network), how to charge each, sigils, Blood Altar, runes and the ritual folder.

Blood Magic turns your own health, and the health of everything around you, into **Life Essence (LP)**. LP pays for sigils, rituals, alchemy and Living Armour. In Project Infinity 0.1 the mod ships as **3.3.8-50**.

This page covers the systems. The rituals themselves have their own folder: **[[Rituals]]**.

## On this page

- [[#The loop]]
- [[#The LP network and the Life Essence reserve]]
- [[#Charging the Life Essence reserve]]
- [[#Charging the LP network]]
- [[#Sigils]]
- [[#Blood Altar and runes]]
- [[#Alchemy Table]]
- [[#Rituals]]
- [[#Demon Will]]
- [[#Living Armour and anointments]]
- [[#Meteors]]
- [[#Dungeons]]
- [[#What the pack changes]]
- [[#Related]]

## The loop

Blood Magic keeps LP in **two separate stores** — the **Life Essence reserve** in a Blood Altar's tank and your **LP network** (the **Soul Network**) — and LP moves between them in one direction only:

1. **Charge the Life Essence reserve.** Sacrifice health or mobs at a **Blood Altar**, or pipe Life Essence fluid from a machine into it. The altar's tank holds Life Essence fluid at **1 mB = 1 LP** (10,000 LP base).
2. **Move the reserve into your LP network.** Put a **Blood Orb bound to you** in the altar's item slot; the altar drains its reserve into your **Soul Network** — see [[Soul network]].
3. **Spend it.** Network LP pays for **sigils**, the **Alchemy Table**, **rituals** and **Living Armour**; the reserve pays directly for Blood Altar crafting.
4. Grow the altar through its tiers to unlock better slates, runes and rituals.

> [!info] Sourced
> Sigils and rituals both draw LP from the Soul Network. The altar converts blood into Life Essence; orbs decide which network an Alchemy Table uses and which recipe tier it can run. Source: [ForgeBase — Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic), which reads the pack's config and the in-game guide.

## The LP network and the Life Essence reserve

The two stores are easy to mix up because the Divination Sigil calls both of them **Essence** and both are counted in **LP**. They are not the same thing:

| | **Life Essence reserve** | **LP network (Soul Network)** |
|---|---|---|
| What it is | **Life Essence fluid** stored in a Blood Altar's tank — **1 mB = 1 LP** | A **per-player LP pool**; not a block and not a fluid |
| Where it lives | A Blood Altar: **10,000 LP** base tank, raised by Capacity and Augmented Capacity runes. The fluid can also sit in pipes, a tank or ME storage | On you: created when you first right-click a **Blood Orb** to bind it to yourself |
| Capacity and speed | The altar's tank capacity (10,000 LP base) | The orb's capacity **5,000–10,000,000 LP** and fill rate **2–50 LP/tick**; Speed Runes add +20% fill rate per level, and Runes of the Orb add +2% to the capacity the altar fills to per level while the orb is in that altar |
| What spends it | Blood Altar crafting (slates, orbs, altar recipes); Life Essence fluid as a machine ingredient (e.g. 1,600 mB for [[Tau Fruit|Saturated Tau]]); ME-stored Life Essence for the Blood Altar Assembler | Bound **sigils**, **rituals**, the **Alchemy Table** (orb in its side slot), **Living Armour**, Activation Crystals |
| How to read it | **Divination or Seer's Sigil aimed at the Blood Altar** → `Current Essence` and `Current Capacity` (chat and HUD) | **Divination or Seer's Sigil aimed at air or a plain block** → `Current Essence: N LP`; `/bloodmagic network <player> query` |
| How to charge it | [[#Charging the Life Essence reserve]] | [[#Charging the LP network]] |

The only link between them is the **bound Blood Orb in an altar's item slot**, which drains the reserve into the network. The direction never reverses: the altar cannot pull LP out of the network, and an orb cannot refill an altar.

> [!info] Sourced
> Altar tank, 1 mB = 1 LP, the 10% fluid input buffer and the transfer loop: [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) (`capacity = 1,000 × 10 × capacityMultiplier`, `bufferCapacity = 1,000 × capacityMultiplier`, `update()` L269-L289, L492-L493). The two sigil readouts: [[Divination sigil]]. Alchemy Table LP cost: [`TileAlchemyTable.java` L603-L619](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L603-L619).

## Charging the Life Essence reserve

Everything in this section fills the **Blood Altar's tank** — the Life Essence reserve. None of it writes to the Soul Network directly; the reserve reaches the network only through a bound orb in the altar ([[#Charging the LP network]]).

| Source | LP into the reserve |
|---|---|
| **Sacrificial Knife** (self, normal) | **200 LP per one heart** (100 LP/HP) |
| **Dagger of Sacrifice** (mob) | sacrifice value × the mob's current HP |
| Any entity without its own entry | **25 LP per HP** |
| Villager, cow, chicken, horse, sheep, wolf, ocelot, pig, rabbit | **100 LP per HP** |
| Slime | **15 LP per HP** |
| Enderman | **10 LP per HP** |
| Target dummy (dummmmmmy) | 0 — blacklisted |

> [!warning] Correction — 2026-12-12
> The entity values are **LP per HP**, not flat LP per kill: a full-health cow (10 HP) pays **1,000 LP**, a full-health zombie (20 HP) **500 LP**. The old table's "100 each" / "15" / "10" read as flat amounts. The full set of generation methods is on [[Generating blood]].

> [!info] Sourced
> Pack config `config/bloodmagic-common.toml`: `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25`, and the per-entity `sacrificialValues` list above. A value of 0 blacklists the entity. [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic) quotes the file.

The reserve is also charged by the pack's automated and fluid routes — full numbers on [[Generating blood]]:

- **Well of Suffering** — hits every non-player mob in a 21×21×21 box every 25 ticks for 1 damage and pays the mob's sacrifice value into an altar's reserve. It costs **2 LP per hit from your network** as upkeep.
- **Ritual of the Feathered Knife** — drains players above 30% max health into a nearby altar; costs 20 LP per affected player per 20 ticks from the network.
- **Sanguine Neural Networks** (Virtual Sacrificer) — FE + a trained Hostile Neural Networks model adds **10–300 LP per 250-tick operation** to the linked altar's main tank.
- **Life Essence fluid** — **1 mB = 1 LP**. Pipe it from the [[Fire Attuned]] multiblock (Terrasteel → Life Essence, 5,000 LP per ingot) or the BMAddon Blood Generator (1,000,000 mB per tick), or from a tank / ME storage. The altar holds it in a **10% input buffer** and moves it into the tank on its transfer tick: **1 LP/t** with no runes, ×1.2 per Displacement Rune level, every 20 ticks − 1 per Acceleration Rune level ([[Blood from Terrasteel#Getting the fluid into LP]]).
- **Capacity:** `10,000 × (1 + 0.20 × Capacity Runes) × 1.075^Augmented Capacity Runes` LP. The tank holds at most that much, and piped fluid then backs up into the 10% input buffer. Charging Runes do not create LP — while the altar is idle they bank tank LP into a charge buffer that the next craft spends first ([[Runes]]).

## Charging the LP network

Only two things put LP into the **Soul Network**, and both go through a **Blood Orb bound to you**:

1. **Put the bound orb in a Blood Altar's orb slot — the main route.** With LP in the altar's reserve, place the bound orb in the altar's item slot. The altar drains its tank into your network at the orb's fill rate, up to the orb's capacity:

   | Orb | Capacity | Fill rate |
   |---|---:|---:|
   | Weak Blood Orb | 5,000 | 2 LP/tick |
   | Apprentice Blood Orb | 25,000 | 5 LP/tick |
   | Magician's Blood Orb | 150,000 | 15 LP/tick |
   | Master Blood Orb | 1,000,000 | 25 LP/tick |
   | Archmage's Blood Orb | 10,000,000 | 50 LP/tick |

   Speed Runes raise the fill rate by **20% per level** (additive); Runes of the Orb raise the capacity the altar fills the orb to by **2% per level** while the orb is in that altar. The transfer stops once your network reaches that cap. LP already in the network is unaffected; the orb you fill with sets the cap and speed for future LP. Fill times, upgrading and higher-orbs rules: [[Soul network#The five orbs]].
2. **Right-click a bound orb in the air — the portable top-up.** Adds **200 LP** straight to the network and costs **one heart** (2 damage). No altar and no rune bonus; there is no 10% health floor, so it can kill you at low health.

Nothing else charges the network. Sacrifices, the Well of Suffering, the Feathered Knife, the Sanguine Neural Networks machine and piped Life Essence all charge the **reserve** first; the orb then moves LP from the reserve to the network. Without a bound orb in its item slot, an altar cannot push LP into the network at all.

> [!info] Sourced
> Orb capacities and fill rates: the registrations in [`BloodMagicItems.java` L57-L61](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java#L57-L61). Altar→network transfer, the Speed Rune multiplier and the Rune of the Orb cap: [`BloodAltar.java` L420-L433](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L420-L433) and L476-L489. Right-click: [`ItemBloodOrb.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java). Fill cap: [`SoulNetwork.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/core/data/SoulNetwork.java) (`add` returns 0 once the network is at or above the maximum).

## Sigils

Sigils are made in **Alchemy Arrays** ([[Alchemy arrays]]): draw the circle with Arcane Ashes, click the base item, then the catalyst. Crafting arrays inscribe the base item onto the catalyst; sigils use a Reagent plus a Slate. Once made, a sigil draws LP from your network whenever it works. The readout sigil, the **Divination Sigil**, is on [[Divination sigil]].

The pack's LP prices:

| Sigil | Charge |
|---|---|
| Air | 50 per use |
| Blood Lamp | 10 per use |
| Water | 100 per use |
| Lava | 1,000 per use |
| Void | 50 per use |
| Teleposition | 1,000 per use |
| Fast Miner | 100 every 5 s while active |
| Frost | 100 every 5 s |
| Green Grove | 150 every 5 s |
| Magnetism | 50 every 5 s |
| Suppression | 400 every 5 s |

> [!warning] Short networks hurt
> If the network cannot pay for the **Water Sigil**, it takes the cost from your health instead. The **Lava Sigil** drains 5 hearts when the network is short. Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic), from the in-game guide.

## Blood Altar and runes

The altar is a single block: right-click it with an item to put the item in, and it spends its own **Life Essence reserve** to craft. Its **tier** (I–V) is not a GUI upgrade — it is a **structure check** on the rune blocks placed around the altar, and **Blood Runes** are what both make the tier and provide its upgrades.

- **What runes do:** a Blood Rune is a **block placed in the altar's structure** — not an item in the altar's slot, and nothing to switch on. Every rune position of a tier pattern must hold any Blood Rune block (8 for Tier 2, 28 for Tier 3, 56 for Tier 4, 108 for Tier 5; Tier 6 cannot be completed in 3.3.8). In the positions that tier counts as **upgrade slots**, each rune adds its type's upgrade level (1, or 2 for a Reinforced rune): Capacity, Speed, Sacrifice, Self Sacrifice, Orb, Displacement, Acceleration and Charging. Their effects, stacking, recipes and the Tier-2 corner rule are on [[Runes]].
- **How to use them:** craft the runes (shaped crafting), place them in the tier's exact pattern, and let the altar re-check — it re-runs the structure check at least every 5 s and immediately when an item is put in. Aiming the **Divination** or **Seer's Sigil** at the altar reads its tier. Breaking a rune, pillar or cap drops the altar to the highest tier that still passes; at Tier 1 the upgrades switch off, the tank falls back to 10,000 LP with its stored LP clamped to that, and the Charging buffer is cleared. Full offsets and layouts: [[Runes#Using runes in a Blood Altar]].
- The **Seer's Sigil** reads tier, stored blood, capacity, crafting progress, LP per tick and charging-rune storage; the **Divination Sigil** gives a simpler readout.
- For item automation around the altar — feeding ingredients and pulling the crafted item — see [[Routing nodes]].
- The pack makes **Blank Slate** at the altar from anything in the stone tag (upgrade level 0, 1,000 LP syphon, rate 10). It also adds altar recipes of its own, including **Compressed Slate** (level 1, 9,000 LP) and **Zahraanite** (level 4, 20,000 LP).

Source: [ForgeBase — Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

## Alchemy Table

The **Alchemy Table** crafts with LP instead of items alone. A Blood Orb in its side slot picks the network and the maximum recipe tier, and the table also provides alternative recipes for some vanilla items.

- Six face buttons (Down, Up, North, South, West, East) toggle hopper/pipe access per slot, for automation. Input slots 0–5 show on all four sides by default; the output slot 7 shows on **Down** only and the orb slot 6 on **Up** only.
- Recipes match by **slot count**: a recipe runs only when the number of non-empty input slots equals its input count, one non-empty slot per ingredient whatever the stack size.
- Container items stay in their **input slot**: a water bucket becomes an empty bucket in the same slot and a water bottle an empty glass bottle, never in the output slot. Pulling only the output leaves the remainder behind and blocks the next match — see [[Tips#Stop an empty bucket clogging the Alchemy Table]].
- The **Lava** and **Water Sigils** are not consumed in their bucket recipes. The Water Sigil has an alternate recipe for six recipes only (see the correction below).
- Two usual failures: an orb error (missing or too low tier) or a Soul Network error (orb not bound, or no LP).

Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

> [!warning] Correction — 2026-12-21
> This section previously repeated the in-game guide's claim that the Water Sigil "can stand in for a Water Bucket in any Alchemy Table recipe". Blood Magic 3.3.8 has no general substitution — [`BloodMagicRecipeRegistrar.getAlchemyTable`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicRecipeRegistrar.java#L84-L120) only tests each ingredient — and the generated recipes give a sigil alternate for six recipes only: [`clay_from_sand_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/clay_from_sand_sigil.json), [`leather_from_flesh_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/leather_from_flesh_sigil.json), [`reagent_frost_water_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_frost_water_sigil.json), [`basic_cutting_fluid_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/basic_cutting_fluid_sigil.json), [`intermediate_cutting_fluid_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/intermediate_cutting_fluid_sigil.json) and [`advance_cutting_fluid_sigil`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/advance_cutting_fluid_sigil.json). [`reagent_water`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_water.json) (two water buckets) and [`reagent_lava`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/reagent_lava.json) (a lava bucket) have no sigil alternate, and the 0.0.53.3 pack's KubeJS files add none. The "any recipe" sentence is in the [mod's Alchemy Table guide entry](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_table/alchemy_table.json); the code and recipe files are the primary source.
>
> The remainder and slot rules above are from [`TileAlchemyTable.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L621-L666) (`consumeInventory`) and its slot defaults at L58–L65; the Water Sigil's non-consumption is [`ItemSigilWater.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilWater.java#L120-L130).

## Rituals

Rituals are the big LP-powered machines: one **Master Ritual Stone**, a pattern of elementally painted **Ritual Stones**, a **Ritual Diviner** to build it, and an **Activation Crystal** to switch it on. The pack has **32 rituals**; the full list with functions is in **[[Rituals]]**. The five **Inscription Tools** that paint Ritual Stones and go into the Diviner recipes are on [[Inscription tools]].

> [!info] Sourced
> Rituals need a **Tier III Blood Altar** to begin; advanced ones need Dusk runes and a Tier IV altar. Assemble with a Ritual Diviner, activate with an Activation Crystal, fine-tune with a Ritual Tinkerer. Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

## Demon Will

Demon Will is held in **Tartaric Gems** and changes what several rituals do — a Crusher with Steadfast Will yields Silk Touch, a Green Grove with Corrosive Will turns plants on mobs, and so on. Living Equipment needs at least a **Common Tartaric Gem** to hold the Will it uses. The pack adds a recipe that merges Base Monster Souls into a gem of the same type, capped by that gem's limit (petty → lesser → common → greater).

Crystals are the other form: five items, one per aspect, plus the growable **Crystal Cluster** blocks. How to make them, split the four aspects out of a raw cluster and automate the farm is on **[[Demon Will crystals]]**. What a Tartaric Gem does — its four sizes, the one-aspect rule, right-clicking it in hand, Sentient tool attunement, and use in the Demon Crucible and Hellfire Forge — is on **[[Tartaric gems]]**. The five **Sentient tools** — how they attune, every per-aspect number, wear and repair — are on **[[Sentient tools]]**.

Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

## Living Armour and anointments

- Living Armour starts with **100 upgrade points**; the evolved set has **300**.
- **Upgrade Tomes** teach one level of a skill; the **Training Bracelet** tracks up to 16 upgrades and caps their levels.
- **Anointments** are applied with a keypress (anointment in one hand, item in the other) or through a smithing table, and wear off **with use**. Fortuna Extract lasts 256 blocks; upgraded versions last 1,024 and 4,096.

Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

## Meteors

The pack adds three meteor recipes of its own, each with its own syphon cost; Blood Magic's jar ships eleven more, of which nine load in this instance (see the correction below):

| Meteor input | LP syphon |
|---|---|
| Demonite | 1,000,000 |
| Compressed Awakened Draconium Block | 5,000,000 |
| Compressed Hellforged parts | 10,000,000 |

Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic), from the pack's `kubejs/data/bloodmagic/recipes/meteor/*.json`.

> [!warning] Correction — 2026-12-26
> This section previously said "Three meteor recipes exist in this pack". Three is what the pack **adds** (`kubejs/data/bloodmagic/recipes/meteor/{demonite,draconium,hellforged}.json`); Blood Magic's own jar ships **eleven** more in `data/bloodmagic/recipes/meteor/` (`ae2`, `create`, `diamond`, `ice_fire`, `immersive_engineering`, `iron`, `mekanism`, `myst_ag`, `nether`, `stone`, `thermal`). Five of those are `forge:conditional` on another mod's id: `ae2`, `mysticalagriculture` and `thermal` are loaded here (`thermal` is the `thermal_core` jar nested inside `thermal_foundation-1.20.1-11.0.6.70.jar`), while `create` and `immersiveengineering` are not installed. So **nine** of the jar's recipes load, and the instance has **12** meteor recipes in all.
>
> **No meteor recipe makes Rosy Talc or any other Botania block** — Mark of the Falling Tower consumes the offered item to pick a recipe and never uses it as an output block. The pack's three fill with Demonite/Draconium/Hellforged blocks and vanilla ores. The jar's nine active recipes fill with vanilla stone, cobblestone, ores, netherrack and nether ores, Mekanism's ores, AE2's quartz/sky-stone blocks, Mystical Agriculture's soul soil and inferium/prosperity/soulium ores, and Thermal's ores. The one shared tag the mod defines for a shell, `minecraft:stone_unpolished`, holds only stone, andesite, diorite and granite, and no `forge:cobblestone*` tag in the pack names a Botania block.
>
> Source: `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` — `data/bloodmagic/recipes/meteor/*.json`, `data/minecraft/tags/blocks/stone_unpolished.json`, `RecipeMeteor.spawnMeteorInWorld`, `BloodMagicRecipeRegistrar.getMeteor`; pack `kubejs/data/bloodmagic/recipes/meteor/*.json`; loaded mod ids from every `META-INF/mods.toml` in the 0.0.53.3 instance's `mods/`, including nested `META-INF/jarjar/*.jar` (`thermal_core` in `thermal_foundation-1.20.1-11.0.6.70.jar`).

## Dungeons

**Edge of the Hidden Realm** summons an Inversion Pillar, the gateway to the Demon Realm; **Pathway to the Endless Realm** summons one that goes deeper. In this pack the dungeon ritual is **not** restricted to Creative Activation Crystals (`makeDungeonRitualCreativeOnly = false`), so any player who can build it can open one — worth knowing on a shared server.

Source: [ForgeBase](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

## What the pack changes

- **43** Blood Magic recipes are not the mod's own: 34 rewritten, 7 added, 2 removed. They are alchemy-table dusts, smelting anointments, ARC dust/oxidisation recipes, soulforge charges and meteor recipes. **No ritual construction recipe** — Ritual Stone, Master Ritual Stone, Diviner, Activation Crystal — is affected; those use the mod's recipes. The meteor entries do matter to one ritual: they define what **Mark of the Falling Tower** can call down.
- The pack adds **Compressed Slate**, **Double Compressed Slate**, **Blood Ingot** and **Zahraanite** through its own scripts.
- The **Blood Magic** quest chapter (`blood_magic.snbt`) has **61 quests** in the 0.0.53.3 instance; Blood Altar Tier 1, Tier 2, Tier 4, Tier 5, Edge of the Hidden Realm, Improving Self Sacrifice and Ritual Diviner are among them, alongside Slates, Tier 3, the Well of Suffering ritual, the altar cards, the rune quests and BloodMagic Additions. A task scan of all 43 chapters finds **53 quests whose tasks name a `bloodmagic:` or `bmaddon:` item** (46 of them in the Blood Magic chapter; the other 7 in Crazy AE2, Masterful Machinery, Allthemodium and Ultimate Challenges).

> [!warning] Correction — 2026-12-23
> This line previously read "the Blood Magic quest chapter has 7 quests … Across the book, 35 quests ask for Blood Magic items" (ForgeBase's counts). The 0.0.53.3 instance's `config/ftbquests/quests/chapters/blood_magic.snbt` holds 61 top-level quests (61 quest `id` entries), and a scan of every chapter's `tasks:` sections finds 53 quests naming a `bloodmagic:` or `bmaddon:` item.

Sources: [recipe changes](https://forgebase.johnhalls.com/projectinfinity/tweaks/blood-magic) · [mod guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic).

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `config/bloodmagic-common.toml` carries `sacrificialDaggerConversion = 100`, `defaultSacrificeValue = 25`, the same `sacrificialValues` list, the same `[sigil_cost]` values (air 50, blood_light 10, water 100, lava 1000, void 50, teleposition 1000, fast_miner 100, green_grove 150, frost 100, magnetism 50, suppression 400) and `makeDungeonRitualCreativeOnly = false`; `kubejs/data/bloodmagic/recipes/meteor/{demonite,draconium,hellforged}.json` give syphon 1,000,000 / 5,000,000 / 10,000,000; `kubejs/data/bloodmagic/recipes/altar/slate.json` is the Blank Slate recipe (1,000 LP, level 0, consumption/drain rate 10); `kubejs/server_scripts/mods_recipes/blood_magic/add_altar.js` has Compressed Slate (9,000 LP, level 1) and Zahraanite (20,000 LP, level 4).

## Related

- **[[Rituals]]** — all 32 rituals and what they do
- [[Runes]] — every altar upgrade, what it does and how to build it
- [[Generating blood]] — every LP source, from knives to the endgame generator
- [[Routing nodes]] — the item network for altar automation
- [[Soul network]] — the LP pool every bound item spends
- [[Alchemy arrays]] — the drawn circles that make sigils
- [[Alchemical Reaction Chamber]] — the block machine, and its two recipe categories
- [[Divination sigil]] — the readout sigil
- [[Building and activating rituals]]
- [[Inscription tools]] — the five tools that paint Ritual Stones and craft the Diviners
- [[Ritual will upgrades]]
- [[Demon Will crystals]]
- [[Tartaric gems]] — gem sizes and aspects, hand transfer, Sentient tools and Crucible fuel
- [[Sentient tools]] — the five will-powered tools: attunement, aspect stats, wear and repair
- [[Tau Fruit]] — the dungeon crop behind Saturated Tau, Tau Oil and the Tier-4 altar
- [[Sanguine Neural Networks]] — a pack machine that turns a Hostile Neural Networks model and FE into LP in the altar
- [[Blood from Terrasteel]] — the [[Fire Attuned]] multiblock that turns Terrasteel Ingots into Life Essence fluid

Back to [[Home]].
