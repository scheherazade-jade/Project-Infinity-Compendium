---
type: index
title: Rituals
summary: "All 32 Blood Magic rituals: names, functions and the Will aspect each mainly uses."
keywords:
  - rituals
  - blood magic
  - list
  - well of suffering
  - feathered knife
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
ritual_count: 32
verified: 2026-12-23
tags:
  - mod/blood-magic
  - rituals
---

# Rituals

> [!abstract] In one line
> All 32 Blood Magic rituals: names, functions and the Will aspect each mainly uses.

Blood Magic's 32 rituals and what each one does in Project Infinity 0.1. Names are the ones printed in the mod's guide; functions are the mod's own descriptions.

> [!info] Sourced
> The count is exact: the 1.20.1 branch of Blood Magic has **32** ritual classes ([`ritual/types`](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types)) and the guide's ritual list has the same **32** entries ([book entries](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/rituals/ritual_list)). Names and one-line functions come from the mod's English lang file (`ritual.bloodmagic.*`), i.e. the text the game itself shows. The pack does not disable any of them.

## On this page

- [[#How to use the list]]
- [[#Blood, health and Living Armour]]
- [[#Farming, blocks and resources]]
- [[#Crafting and automation]]
- [[#Movement and control]]
- [[#World, dungeons and meteors]]
- [[#Numbers we know]]
- [[#Rituals that are not in this version]]
- [[#Related]]

## How to use the list

- The **Function** column says what the ritual does once active.
- **Will** notes list the main Demon Will variant; the full matrix is on [[Ritual will upgrades]].
- Activation costs, upkeep and ranges for each ritual are printed on its page in the **Sanguine Scientiem** (the in-game guide). Only a few are quoted below.
- Construction and activation are covered in [[Building and activating rituals]].

## Blood, health and Living Armour

| Ritual | Function | Notes |
|---|---|---|
| **Well of Suffering** | Attacks mobs in its damage zone and puts the LP into a nearby Blood Altar. | Non-player mobs. 40,000 activation, 2 LP per operation every 25 ticks. Build and run: [[Well of Suffering]]. |
| **Ritual of the Feathered Knife** | Drains health from players in its area into a nearby Blood Altar. | LP scales with Runes of Self Sacrifice and Tough Palms; min health set by will. |
| **Ritual of Regeneration** | Casts regeneration on entities in range that are missing health. | Corrosive Will steals mob health to heal players. |
| **Ritual of Living Evolution** | Raises the maximum Upgrade Points on your Living Armour to 300. | One-off, wear the armour. |
| **Sound of the Cleansing Soul** | Removes every upgrade from your Living Armour and gives back the matching Upgrade Tomes. | Respec. |
| **Penance of the Leadened Soul** | Consumes items from a linked chest to force a downgrade on worn Living Armour. | Needs the right key items and enough Upgrade Points. |

## Farming, blocks and resources

| Ritual | Function | Notes |
|---|---|---|
| **Ritual of the Full Spring** | Generates water source blocks from the Master Ritual Stone. | 500 activation, 25 LP per tick; Raw Will lets it fill a tank. |
| **Serenade of the Nether** | Generates lava source blocks from the Master Ritual Stone. | Raw Will cuts the cost and allows filling a tank. |
| **Ritual of the Green Grove** | Grows crops in its area. | Steadfast replants and hydrates; Corrosive turns plants on mobs. |
| **Reap of the Harvest Moon** | Harvests plants in range and drops the results on the ground. | — |
| **Ritual of the Shepherd** | Speeds up the growth of baby animals in range. | Steadfast auto-breeds adults using items from a chest. |
| **Ritual of the Satiated Stomach** | Takes food from a linked chest and fills players' saturation. | — |
| **Call of the Zephyr** | Picks up items in range and puts them into the linked chest. | Item vacuum. |
| **Crash of The Timberman** | Summons tree-felling spirits to chop nearby trees, drops into a chest on top of the ritual. | — |
| **Domain of The Filler** | Grabs blocks from the connected inventory and places them into the world. | — |
| **Focus of the Ellipsoid** | Builds a hollow spheroid around the ritual out of chest blocks. | — |
| **Dawn of the New Moon** | Cracks open the ground and lifts a spheroid of blocks into the air. | — |
| **Ritual of the Crusher** | Breaks blocks in its crushing range and puts the items into a linked chest. | Steadfast = Silk Touch, Destructive = Fortune III, Corrosive = cutting fluid. |
| **Yawning of the Void** | Destroys blocks in a large area. | A chest filter selects what dies; Steadfast moves the rest elsewhere. |
| **Ritual of Magnetism** | Pulls ores up from the ground and places them in its placement range. | — |
| **Ritual of the Geode's Bounty** | Harvests fully grown buds from geodes. | Accelerates budding blocks with will. 50,000 activation in this pack. |
| **Crack of the Fractured Crystal** | Breaks Demon Will crystal clusters in range, dropping the results on top of them. | Breaks **one** crystal per activation, not one per cluster — see [[Demon Will crystals#4. Automating collection\|Automating collection]]. |
| **Resonance of the Faceted Crystal** | Splits a well-grown Raw crystal cluster into separately aspected crystal clusters. | — |
| **Gathering of the Forsaken Souls** | Applies Will catalysts from the attached inventory to crystals in range, speeding their growth. | — |

## Crafting and automation

| Ritual | Function | Notes |
|---|---|---|
| **Rhythm of the Beating Anvil** | Crafts items from the connected input inventory according to an Item Filter. | Steadfast uses a Hellfire Forge, Corrosive an Alchemy Table; output filter and output chest supported. |

## Movement and control

| Ritual | Function | Notes |
|---|---|---|
| **Ritual of Speed** | Launches entities in its range in the direction the ritual points. | Steadfast adds Soft Fall; Destructive/Vengeful decide who is exempt. |
| **Ritual of the High Jump** | Launches entities in range up into the air. | Height and cost set by the Power range. |
| **Reverence of the Condor** | Grants flight to players in range. | — |
| **The Sinner's Burden** | Increases gravity and prevents jumping. | Will reverses it: Corrosive disables gravity, Vengeful applies Levitation. |

## World, dungeons and meteors

| Ritual | Function | Notes |
|---|---|---|
| **Mark of the Falling Tower** | Consumes an item in its item range to summon a resource meteor aimed at the ritual. | Syphon cost depends on the meteor recipe (1M–10M LP here). |
| **Edge of the Hidden Realm** | Summons an Inversion Pillar, a gateway to the Demon Realm. | Dungeon ritual; not Creative-only in this pack. |
| **Pathway to the Endless Realm** | Summons an Inversion Pillar that goes deeper into the Demon Realm. | Dungeon ritual. |

## Numbers we know

| Ritual | Activation | Upkeep |
|---|---|---|
| Ritual of the Full Spring | 500 LP | 25 LP per tick |
| Well of Suffering | 40,000 LP | 2 LP per operation, every 25 ticks |
| Ritual of the Geode's Bounty | 50,000 LP (pack config) | — |

> [!info] Sourced
> Full Spring and Well of Suffering values are constructor constants in [`RitualWater.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWater.java) and [`RitualWellOfSuffering.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java). The Geode value is the pack's `Geode Ritual.activation_cost = 50000`, quoted in the [ForgeBase guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic). Every ritual's own book page prints its activation cost, base usage cost and interval.

## Rituals that are *not* in this version

Several rituals that older wikis and videos describe have no implementation in Blood Magic 3.3.8, so no amount of searching will find them here:

- The Assembly of the High Altar
- Le Vulcanos Frigius
- Ritual of Containment
- Aura of Expulsion
- Ritual of Interdiction
- The Gate of the Fold
- Hymn of Siphoning
- Ritual of Suppression

> [!warning] My inference
> These eight names exist in the mod's English lang file, but there is no ritual class for any of them on the 1.20.1 branch and none appears in the guide's ritual list. Treat them as leftovers from other versions, not as hidden content.

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` has exactly 32 `wayoftime/bloodmagic/ritual/types/Ritual*.class` classes; `config/bloodmagic-common.toml` confirms the Geode Ritual's 50,000 activation.

## Related

- [[Building and activating rituals]] — stones, Diviner, crystals, redstone, Tinkerer
- [[Inscription tools]] — hand-painting Ritual Stones and the two Diviner recipes
- [[Ritual will upgrades]] — the full Demon Will matrix
- [[Demon Will crystals]] — making and farming the crystals the rituals spend
- [[Blood Magic]] — the systems behind the LP
- [[Generating blood]] — how to produce the LP these rituals spend

Back to [[Blood Magic]] · [[Home]].
