---
type: reference
title: Wrenches and utility tools
summary: "Wrenches, shears and small utility tools in Project Infinity 0.1, which mod adds each and what it does."
keywords:
  - wrench
  - wrenches
  - shears
  - utility
  - crook
  - screwdriver
  - tool stats
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - guide
  - tools
  - wrench
---

# Wrenches and utility tools

> [!abstract] In one line
> Wrenches, shears and small utility tools in Project Infinity 0.1, which mod adds each and what it does.

These items are not tiered in the same way as the main tool categories; the table lists item id, display name, mod and what the tooltip/guide says it does. "No tier" means the item is a single utility item.

## On this page

- [[#Wrenches]]
- [[#Shears]]
- [[#Other utility tools]]
- [[#Sources]]

## Wrenches

| Wrench | Item id | Mod | Use |
|---|---|---|---|
| Wrench | `cyclic:cable_wrench` | Cyclic | right-click a Cyclic cable to change settings (extract / block / normal); works on `forge:tools/wrench` blocks; crouch to block |
| Laser Wrench | `actuallyadditions:laser_wrench` | Actually Additions | rotates / breaks Actually Additions laser structures |
| Ferricore Wrench | `justdirethings:ferricore_wrench` | Just Dire Things | rotates and configures Just Dire Things blocks |
| Certus Quartz Wrench | `ae2:certus_quartz_wrench` | AE2 | rotates AE2 devices; can dismantle them |
| Nether Quartz Wrench | `ae2:nether_quartz_wrench` | AE2 | same, on the nether quartz wrench |
| Pneumatic Wrench | `pneumaticcraft:pneumatic_wrench` | PneumaticCraft | rotates PneumaticCraft blocks; wrenches air-logistics tubes |
| Yeta Wrench | `enderio:yeta_wrench` | EnderIO | rotates EnderIO conduits and machines |
| Wrench | `integrateddynamics:wrench` | Integrated Dynamics | shifts between using modes: default (remove parts/rotate blocks) and saving offsets (shift + right-click in air changes mode) |
| Wrench | `flowline:wrench` | Flowline | Flowline block rotation/configuration |
| Wrench | `masterfulmachinery:wrench`? (local id `mm:wrench`) | Masterful Machinery | configures Masterful Machinery machines |
| Smart Wrench / Smart Wrench (Select) | `rftoolsbase:smartwrench`, `rftoolsbase:smartwrench_select` | RFTools Base | pick and configure RFTools blocks / shape cards |
| Wrench | `powah:wrench` | Powah | rotates and links Powah cables |
| Wrench | `laserio:laser_wrench` | LaserIO | configures LaserIO nodes in-world |
| Wrench | `logisticsnetworks:wrench` | Logistics Networks | configures Logistics Networks cables |
| Wrench | `sanguinenetworks:wrench` | Sanguine Networks | configures Sanguine Networks cables |
| Sky Wrench | `skylogistics:sky_wrench` | Sky Logistics | configures Sky Logistics cables |
| Facade Wrench | `cable_facades:facade_wrench` | Cable Facades | applies cable facades |
| Framed Wrench | `framedblocks:framed_wrench` | FramedBlocks | rotates/cycles FramedBlocks shapes |
| Wrench | `ifeu:wrench` | ifeu | configures ifeu blocks |
| Flux-Infused Battle Wrench | `redstone_arsenal:flux_wrench` | Redstone Arsenal | melee wrench and FE tool (see below) |
| Omni Spade / Checkered Spade | `betterblockz:omni_spade`, `betterblockz:checkered_spade` | BetterBlockZ | right-click a block to cycle its variant; sneak + right-click to cycle back; sneak + right-click air to change mode |

The listed item ids are from the local instance's lang keys; the functional notes come from each mod's lang/guide text where one exists. `redstone_arsenal:flux_wrench` ("Flux-Infused Battle Wrench") is a Flux tool: it spawns the `flux_wrench` entity when thrown and uses FE (800,000 buffer) with Quelled / Empowered modes — **Empowered** is the state that spends FE for the flux effect; **Quelled** turns it off.

> [!info] Sourced
> Local 0.0.53.3 `mods/` jars (lang files `assets/<mod>/lang/en_us.json` for each row; `redstone_arsenal` `FluxWrenchItem`, `MODItems`); Ex Deorum texts from `exdeorum-1.53.jar` lang (`info.exdeorum.sieve_mesh`, `info.exdeorum.watering_can`, `info.exdeorum.silk_worm`, `advancements.exdeorum.core.crook`) and item models.

## Shears

| Shears | Item id | Mod | Note |
|---|---|---|---|
| Flint Shears | `cyclic:shears_flint` | Cyclic | "break more quickly than regular shears, but easier to craft in the early-game" |
| Obsidian Shears | `cyclic:shears_obsidian` | Cyclic | "like regular shears... but they last longer. A lot longer." |
| Manasteel Shears / Elementium Shears | `botania:manasteel_shears`, `botania:elementium_shears` | Botania | **Manasteel Shears** — 30 mana per durability point (`MANA_PER_DAMAGE = 30`), otherwise vanilla shears. **Elementium Shears** — while holding right-click, every 5 ticks shears every `Shearable` entity within **12 blocks** of the player (area shearing). |
| Essence Shears | `mysticalagriculture:<tier>_shears` (Inferium → Awakened Supremium) | Mystical Agriculture | six tiers plus `mysticaladaptations:insanium_shears`. **Infinite durability** on Supremium, Awakened Supremium and Insanium (tier uses −1 → `maxDamage` −1 → `canBeDepleted()` false; cannot be damaged). They are `ITinkerable` (1 slot; 2 on Awakened Supremium and Insanium) with `TOOL`/`SHEARS` types, but no augment accepts `SHEARS` or `TOOL`, so none can be installed. Otherwise vanilla shears behaviour. |
| Dark Matter Shears / Red Matter Shears | `projecte:dm_shears`, `projecte:rm_shears` | ProjectE | no durability; **chargeable** (see [[Swords#ProjectE]]). **Right-click** shears entities in a charge-scaled AOE (`ToolHelper.shearEntityAOE`), and use-on clears a block tag in an AOE (`clearTagAOE`); breaking a block goes through `ToolHelper.shearBlock`. |
| Neutronium Shears | `avaritia_expand:neutron_shears` | Avaritia Expand | endgame shears |
| Shears | `minecraft:shears` | Minecraft | vanilla |

> [!info] Sourced
> `Cyclic-1.20.1-1.13.7.jar` lang `item.cyclic.shears_*.guide`; `MysticalAgriculture-1.20.1-7.0.24.jar` `ModItemTier`, `EssenceShearsItem` (uses −1 tiers, `TOOL`/`SHEARS`, slots), `ModItems` shears registrations, `MysticalAdaptations-1.20.1-1.0.1.jar` `insanium_shears` (`ModItems$10`: slots 2, tier 6); `ProjectE-1.20.1-PE1.0.1.jar` `PEShears` (`shearEntityAOE`, `clearTagAOE`, `shearBlock`); `Botania-1.20.1-456-FORGE.jar` `ManasteelShearsItem` (`MANA_PER_DAMAGE` 30), `ElementiumShearsItem` (`onUseTick`: every 5 ticks, ±12-block `Shearable` search); `avaritia_expand` lang; `Botania` item registration.

## Other utility tools

- **Crook** (`exdeorum:crook`, `exdeorum:bone_crook`) — doubles sapling drops from leaves; a Crook-harvested leaf has a 1-in-100 chance to drop a **Silk Worm**, which infests a tree's leaves (fully infested leaves give string instead of saplings).
- **Sieve meshes** (`exdeorum:string_mesh`, `flint_mesh`, `iron_mesh`, `golden_mesh`, `diamond_mesh`, `netherite_mesh`) — used in the Sieve to sift soft blocks like gravel and dirt; each mesh gives different drops, and meshes take Fortune (more drops) and Efficiency (faster sifting).
- **Watering cans** (`exdeorum:wooden_watering_can`, `stone_watering_can`, `iron_watering_can`, `golden_watering_can`, `diamond_watering_can`, `netherite_watering_can`) — speed up crop growth, tree growth and grass spreading; Golden and above never need refilling once full, Diamond waters a 3×3 area and Netherite can be used by machinery.
- **Porcelain buckets** (`exdeorum:porcelain_bucket`, `porcelain_water_bucket`, `porcelain_lava_bucket`, `porcelain_milk_bucket`, `porcelain_witch_water_bucket`) — the skyblock bucket family; the `CrookItem`, `MeshItem` (stack size 16) and watering-can tier classes are in `exdeorum-1.53.jar`.
- **Mob Grinding Utils** `null_sword` "Imaginary Not Here Sword" — a cheap wooden sword stand-in.
- **Spawner Seeker** (`cyclic:spawner_seeker`, range 64) and Cyclic's other charms/rings live with Cyclic's gear; see [[Tools and Gear]] for Actually Additions utility items (batteries, rings, Bat's Wing, the All-In-One Tool booklet).

> [!info] Sourced
> `exdeorum-1.53.jar`: `CrookItem`, `MeshItem`, `WateringCanItem`, crop/bucket items; `mob_grinding_utils` lang; `Cyclic` item registration; [[Tools and Gear]].

## Sources

| Source | What it supports | Trust |
|---|---|---|
| Local 0.0.53.3 `mods/` jars (24 Dec 2026) | Item ids, lang names, guide text | Primary mod files via `unzip` / `javap`; not measured in game |
| [[Tools and Gear]] | Actually Additions utility items | Vault note |

## Related

- [[Tools]] · [[Swords]] · [[Pickaxes]] · [[Shovels]] · [[Axes]] · [[Hoes]] · [[Paxels and multi-tools]] · [[Hammers and excavators]] · [[Sickles and scythes]] · [[Drills]] · [[Ranged weapons]]

Back to [[Home]].
