---
type: mod
title: Cataclysm
summary: "L_Ender's Cataclysm 3.31 overview: the structures, the eight bosses and their altars, locator eyes, Boss Respawners, the Cursed Tombstone, the Mechanical Fusion Anvil and the gear."
keywords:
  - cataclysm
  - l_ender's cataclysm
  - l ender
  - ignis
  - harbinger
  - maledictus
  - scylla
  - leviathan
  - ancient remnant
  - ender guardian
  - netherite monstrosity
  - altar of fire
  - altar of amethyst
  - altar of abyss
  - altar of void
  - boss respawner
  - cursed tombstone
  - mechanical fusion anvil
  - door of seal
  - ignitium
  - cursium
  - eye of flame
  - eye of desert
  - eye of abyss
  - eye of curse
mod: L_Ender's Cataclysm
mod_version: "3.31"
mod_id: cataclysm
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/cataclysm
  - guide
---

# Cataclysm

> [!abstract] In one line
> L_Ender's Cataclysm 3.31 overview: the structures, the eight bosses and their altars, locator eyes, Boss Respawners, the Cursed Tombstone, the Mechanical Fusion Anvil and the gear.

**L_Ender's Cataclysm** (`cataclysm`, **3.31**, by L_Ender, jar `L_Enders_Cataclysm-3.31.jar`) is the pack's boss-and-dungeon mod. It adds **14 worldgen structures**, **eight boss-bar bosses** across the Overworld, Nether and The End, **locator eyes** that point to their structures, **altar** blocks that summon several of the bosses, **Boss Respawners**, the **Cursed Tombstone**, the **Mechanical Fusion Anvil**, and the **Ignitium / Cursium / Witherite / Enderite / Ancient Metal** gear lines. This page is the folder's overview of what each block does and how you operate it. The two detailed notes in this vault are [[Ancient Factory]] (a structure) and [[Ancient Remnant]] (a boss); every boss-bar fight is also on [[Bosses]].

## On this page

- [[#At a glance]]
- [[#Structures]]
- [[#Bosses and how to summon them]]
- [[#Altars and boss-summoning blocks]]
- [[#Boss Respawners and the Cursed Tombstone]]
- [[#Mechanical Fusion Anvil]]
- [[#Other blocks and traps]]
- [[#Gear and upgrades]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | L_Ender's Cataclysm **3.31** (`cataclysm`), by L_Ender; jar `L_Enders_Cataclysm-3.31.jar` |
| Boss-bar bosses | **8** — The Harbinger, Maledictus, Scylla, The Leviathan, Ancient Remnant (Overworld), Ignis, Netherite Monstrosity (Nether), Ender Guardian (The End) |
| Structures | 14 worldgen structures (list below) |
| Locator eyes | Eye of Mech, Monstrous, Storm, Desert, Abyss, Curse, Flame and Void — used like an Eye of Ender |
| Interactive blocks | **Altar of Fire / Amethyst / Abyss / Void**, **Boss Respawner**, **Cursed Tombstone**, **Mechanical Fusion Anvil**, **Door of Seal** |
| Blocks | 133 registered block names (materials, bricks, pillars, traps, statues, altars) — see [[#Other blocks and traps]] |
| Pack multipliers | `health_multiplier = 1.5` and `attack_multiplier = 1.2` on the bosses (`config/cataclysm-common.toml`) |
| Pack script | Right-click a **Boss Respawner** or **Cursed Tombstone** with a **stick** to break it (`cataclysm_break_respawners.js`) |
| Vault notes | [[Ancient Factory]] · [[Ancient Remnant]] |

> [!info] Sourced — identity and contents
> `L_Enders_Cataclysm-3.31.jar`: `META-INF/mods.toml` (`modId="cataclysm"`, `version="3.31"`, `displayName="cataclysm"`, `authors="L_Ender"`); `assets/cataclysm/lang/en_us.json` (133 `block.cataclysm.*` and 236 `item.cataclysm.*` keys); `data/cataclysm/worldgen/structure/` (14 structure JSONs); `com/github/L_Ender/cataclysm/blockentities/*` and `blocks/*`. Pack config and script: local 0.0.53.3 instance `config/cataclysm-common.toml`; `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`. Boss counts and multipliers: [[Bosses#Pack-wide changes to boss fights]].

## Structures

The jar generates these structures (`data/cataclysm/worldgen/structure/`):

| Structure id | What it is | Boss | Detailed note |
|---|---|---|---|
| `burning_arena` | Nether arena (Nether wastes) | **Ignis** | [[Bosses#Ignis]] |
| `soul_black_smith` | Soul Forge (Nether biomes) | **Netherite Monstrosity** | [[Bosses#Netherite Monstrosity]] |
| `ruined_citadel` | The End (highlands/midlands) | **Ender Guardian** | [[Bosses#Ender Guardian]] |
| `cursed_pyramid` | Overworld desert | **Ancient Remnant** | [[Ancient Remnant]] |
| `ancient_factory` | Overworld underground dungeon | **The Harbinger** | [[Ancient Factory]] |
| `sunken_city` | Ocean dungeon | **The Leviathan** | [[Bosses#The Leviathan]] |
| `acropolis` | Overworld sky/acropolis | **Scylla** | [[Bosses#Scylla]] |
| `frosted_prison` | Overworld icy prison | **Maledictus** | [[Bosses#Maledictus]] |
| `amethyst_nest` | Overworld surface site | Amethyst Crab (named mob) | [[Bosses#Mini-bosses and other named elites]] |
| `abandoned_spire`, `abandoned_temple`, `abandoned_village`, `desert_occupied_village`, `desert_site` | Abandoned/desert structures and villages | — | — |

The jar's structure-set and avoidance tags (`data/cataclysm/worldgen/structure_set/`, `data/cataclysm/tags/worldgen/structure_set/*_avoid.json`) keep these sets from spawning inside each other. The boss homes, world triggers and loot for each boss are on [[Bosses]].

> [!info] Sourced — structures
> `L_Enders_Cataclysm-3.31.jar`: `data/cataclysm/worldgen/structure/*.json` (14 files), `data/cataclysm/worldgen/structure_set/*.json`, `data/cataclysm/tags/worldgen/structure_set/*.json`; boss placements from [[Bosses]] (which cites the same structure JSONs to its notes).

## Bosses and how to summon them

| Boss | Where | How it starts |
|---|---|---|
| **The Harbinger** | [[Ancient Factory]] (Overworld) | Explores the factory; the bell/button/minecart puzzle opens the hidden loot room — full fight on [[Bosses#The Harbinger]] |
| **Maledictus** | Frosted Prison (Overworld) | Fought in the prison; leaves a **Cursed Tombstone** — [[Bosses#Maledictus]] |
| **Scylla** | Acropolis (Overworld) | Wake it in the acropolis — [[Bosses#Scylla]] |
| **The Leviathan** | Sunken City (Overworld ocean) | Summoned at the **Altar of Abyss** — [[Bosses#The Leviathan]] |
| **Ancient Remnant** | Cursed Pyramid (Overworld desert) | Put a **Necklace of the Desert** into the sleeping boss's summoning spot — [[Ancient Remnant#Strats]] |
| **Ignis** | Burning Arena (Nether) | Put **Burning Ashes** in the **Altar of Fire** — [[Bosses#Ignis]] |
| **Netherite Monstrosity** | Soul Forge (Nether) | Dormant; wakes when attacked or when a player is within about 16 blocks — [[Bosses#Netherite Monstrosity]] |
| **Ender Guardian** | Ruined Citadel (The End) | Walk within **6 blocks** of the **Altar of Void** (not on Peaceful) — [[Bosses#Ender Guardian]] |

**Locator eyes:** the mod's eight eyes work like an Eye of Ender — right-click to throw one and it flies toward the nearest matching structure (a `findNearestMapStructure` search in a 100-block radius; the eye's structure tag is `data/cataclysm/tags/worldgen/structure/eye_of_<name>_located.json`). The recipes and the eye → structure table are on [[Bosses#Cataclysm's locator eyes]].

> [!info] Sourced — bosses and eyes
> Boss sections and the locator-eye table: [[Bosses#Overworld]], [[Bosses#Nether]], [[Bosses#The End]] and [[Bosses#Cataclysm's locator eyes]] (which cite the jar's `DungeonEyeItem`, `data/cataclysm/recipes/*_eye.json`, `data/cataclysm/tags/worldgen/structure/eye_of_*_located.json` and loot tables). All eight bosses are confirmed boss-bar entities in the jar (`Ignis_Entity`, `The_Harbinger_Entity`, `The_Leviathan_Entity`, `Ender_Guardian_Entity`, `Ancient_Remnant_Entity`, `Maledictus_Entity`, `Netherite_Monstrosity_Entity`, `Scylla_Entity`).

## Altars and boss-summoning blocks

These blocks are the mod's "controls" — each is placed by its structure and activated by the player:

| Block | How you use it | What it does |
|---|---|---|
| **Altar of Fire** (`cataclysm:altar_of_fire`) | Right-click the altar to put **Burning Ashes** into its single slot and wait | **121 ticks** (~6 s) later **Ignis** spawns 3 blocks above the altar; the slot empties, a 7 × 7 × 4 volume around it is cleared and the basalt in a 33 × 33 × 10 box breaks. The altar stands in the Burning Arena (`burning_arena2.nbt`) and can be re-used by adding Burning Ashes again |
| **Altar of Amethyst** (`cataclysm:altar_of_amethyst`) | Right-click to insert items; the blessing fills while the recipe matches | Runs the mod's **`cataclysm:amethyst_bless`** recipe (one jar recipe: **Amethyst Crab Meat → Blessed Amethyst Crab Meat**); the GUI's progress label reads **Blessing** |
| **Altar of Abyss** (`cataclysm:altar_of_abyss`) | Right-click to insert items into its slots; it charges up and a screen shake signals the summon | Summons **The Leviathan** (`THE_LEVIATHAN`) at its home position after its summoning timer |
| **Altar of Void** (`cataclysm:altar_of_void`) | No item — walk within **6 blocks** of it (not on Peaceful) | Spawns **Ender Guardian**, remembers its home position, and removes itself; one per citadel |

> [!info] Sourced — altars
> `L_Enders_Cataclysm-3.31.jar`: `blockentities/AltarOfFire_Block_Entity.class` (BaseContainerBlockEntity; `summoningthis` / `summoningticks`; spawns `ModEntities.IGNIS` 3 blocks up; `BlockBreaking` / `BasaltBreaking`; `ModTag.ALTAR_DESTROY_IMMUNE`), `blockentities/AltarOfAbyss_Block_Entity.class` (container; spawns `ModEntities.THE_LEVIATHAN`; `ScreenShake_Entity.ScreenShake`), `blockentities/AltarOfVoid_Block_Entity.class` (`spawnMyBoss` → `ModEntities.ENDER_GUARDIAN`; `anyPlayerInRange`; `getRange`), `blockentities/AltarOfAmethyst_Block_Entity.class` (`AltarOfAmethystRecipe`, `blessingProgress`, `cookTick`), `crafting/AltarOfAmethystRecipe.class`, `data/cataclysm/recipes/blessed_amethyst_crab_meat.json` (`"type": "cataclysm:amethyst_bless"`); `assets/cataclysm/lang/en_us.json` (`cataclysm.gui.altar_of_amethyst_blessing` = "Blessing"). The 121-tick Ignis timing, the 6-block Altar of Void range and the structure positions: [[Bosses#Ignis]] and [[Bosses#Ender Guardian]].

## Boss Respawners and the Cursed Tombstone

- **Boss Respawner** (`cataclysm:boss_respawner`) — a single-item container that appears at a boss's home after **The Harbinger, Netherite Monstrosity, Scylla or Ancient Remnant** dies, holding that boss's eye. **Right-click it with the matching eye** while you are **within 9 blocks** to spawn the boss again.
- **Cursed Tombstone** (`cataclysm:cursed_tombstone`) — what **Maledictus** leaves behind; it re-charges over its cooldown (`cursed_tombstone_cooldown = 1` × 1200 ticks in this pack) and then brings Maledictus back. Its tooltip while weak reads *"Its power is still weak...."* (`block.cataclysm.cursed_tombstone.message`).
- **In Project Infinity**, `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js` lets you **right-click either block with a stick** to break it instead of triggering it: a stick removes the block (with a stone-break sound), and right-clicking with any other item tells you to use a stick (for the tombstone: *"Break the Cursed Tombstone before it activates, otherwise the boss will respawn."*).

> [!info] Sourced — respawners and tombstone
> `L_Enders_Cataclysm-3.31.jar`: `blockentities/Boss_Respawn_Spawner_Block_Entity.class` (`ContainerSingleItem`, `spawnMyBoss`), `blockentities/Cursed_tombstone_Entity.class` (`summonCooldownProgress`, spawns `ModEntities.MALEDICTUS`, `setTombstoneDirection`), `blocks/Boss_Respawn_Spawner_Block.class`, `blocks/Cursed_Tombstone_Block.class` (`LIT`, `POWERED`), `assets/cataclysm/lang/en_us.json` (`block.cataclysm.cursed_tombstone.message`). Pack: `config/cataclysm-common.toml` (`respawner_config.respawner = true` for `ender_guardian`, `netherite_monstrosity`, `harbinger`, `ancient_remnant`, `scylla`; `[blocks.cursed_tombstone] cursed_tombstone_cooldown = 1`); `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`; details on [[Bosses#Repeat fights and other routes to the loot]].

## Mechanical Fusion Anvil

`cataclysm:mechanical_fusion_anvil` is a right-click **crafting station**: `Mechanical_fusion_Anvil` opens a menu (`MenuProvider`) and runs the mod's **`cataclysm:weapon_fusion`** recipes — a **base** item plus an **addition** item produce the fused result. The jar's eight fusion recipes:

| Result | Base | Addition |
|---|---|---|
| **Brontes** (`cataclysm:brontes`) | Infernal Forge | Astrape |
| **Gauntlet of Bulwark** | Gauntlet of Guard | Bulwark of the Flame |
| **Gauntlet of Maelstrom** | Gauntlet of Guard | Sandstorm in a Bottle |
| **Ignitium Elytra Chestplate** | Ignitium Chestplate | Elytra |
| **The Immolator** | The Annihilator | Ignitium Ingot |
| **Void Assault Shoulder Weapon** | Wither Assault Shoulder Weapon | Void Core |
| **Void Forge** | Infernal Forge | Void Core |
| **Wrath of the Desert** | Cursed Bow | Sandstorm in a Bottle |

The anvil itself is crafted from a shaped recipe (`data/cataclysm/recipes/mechanical_fusion_anvil.json`).

> [!info] Sourced — fusion anvil
> `L_Enders_Cataclysm-3.31.jar`: `blocks/Mechanical_fusion_Anvil.class` (extends `BaseEntityBlock`; `use` opens the menu through `MenuProvider`); `data/cataclysm/recipes/{brontes,gauntlet_of_bulwark,gauntlet_of_maelstrom,ignitium_elytra_chestplate,the_immolator,void_assault_shoulder_weapon,void_forge,wrath_of_the_desert}.json` (`"type": "cataclysm:weapon_fusion"` with `base`, `addition`, `result`); `mechanical_fusion_anvil.json` (shaped).

## Other blocks and traps

| Group | Blocks |
|---|---|
| **Structure materials** | Obsidian bricks / polished obsidian / obsidian pillars / fences; Azure Seastone (bricks, tiles, pillars, walls, stairs, slabs, murals, curved pieces); Purpur tiles and Void Purpur tiles; End Stone and Polished End Stone blocks and pillars; Chorus planks, fences, trapdoors; Black Steel block; Stone tiles and pillars; Frosted / Reinforced bricks and their variants; Compressed Bricks |
| **Special blocks** | **Void Crystal** (`cataclysm:void_crystal`), **Void Stone** (`cataclysm:void_stone`), **Void Lantern Block**, **Goddess Statue** (`cataclysm:goddess_statue`), **Door of Seal** (`cataclysm:door_of_seal` + `door_of_seal_part`) |
| **Traps** | **Obsidian Trap Block** (`obsidian_explosion_trap_bricks`), **End Stone Trap Block** (`end_stone_teleport_trap_bricks`), **Purpur Trap Block** (`purpur_void_rune_trap_block`), **Sandstone falling Trap**, **Sandstone Ignite Trap**, **Sandstone Poison Dart Trap**, **EMP** (`cataclysm:emp` — "Electricity" / "has become Electric Grilled Chicken" damage message), **Pointed Icicle** |
| **Storage / heads / eggs** | **Block of Ignitium / Cursium / Witherite / Enderite / Ancient Metal**, **Block of Ancient Metal**, **Abyssal Egg**, **Kobolediator Skull**, **Aptrgangr Head**, **Draugr Head** |

- **Door of Seal:** a tall sealed door built from `door_of_seal` parts (`FACING`, `OPEN`, `LIT`, `PART`, `Y_OFFSET` states). It has an `attemptToRing` / `onHit` path that rings it and flips the `LIT` state — its subtitle is *"Door of Seal opens"* (`door_of_seal_open.sub`).
- **EMP:** a trap block whose block entity animates and shocks — the death message reads *"has become Electric Grilled Chicken"* (`death.attack.cataclysm.emp`).
- The traps and doors are **structure-generated**; there is no player recipe for them in the jar's recipe list.

> [!info] Sourced — blocks and traps
> `L_Enders_Cataclysm-3.31.jar`: `assets/cataclysm/lang/en_us.json` (`block.cataclysm.*`, `death.attack.cataclysm.emp`, `door_of_seal_open.sub`, `emp_activated.sub`, `flame_trap.sub`); classes `blocks/Door_of_Seal_Block.class` (`attemptToRing`, `onHit`), `blocks/EMP_Block.class`, `blockentities/EMP_Block_Entity.class`, `blockentities/Door_Of_Seal_BlockEntity.class`; `data/cataclysm/recipes/` (104 shaped, 51 stonecutting, 12 shapeless, 9 smithing, 8 weapon_fusion, 2 smelting, 2 blasting, 1 amethyst_bless — no trap/door recipes).

## Gear and upgrades

- **Armour sets:** **Ignitium** (helmet, chestplate, leggings, boots + the fused **Ignitium Elytra Chestplate**), **Cursium** (helmet, chestplate, leggings, boots), **Bone Reptile** (helmet, chestplate) and **Bloom Stone** (pauldrons) — each piece has an air/ability tooltip (e.g. Ignitium Boots: *Lava Walker*; Ignitium Helmet: *Gaze of Heat*; Cursium Chestplate: *Undead Revive*).
- **Smithing upgrades:** **Ignitium Upgrade** and **Cursium Upgrade** smithing templates apply to **Netherite Equipment** (`smithing_transform` recipes; item tooltips `ignitium_upgrade.applies_to.desc = Netherite Equipment`, `cursium_upgrade.applies_to.desc = Netherite Equipment`).
- **Weapons and tools:** **Infernal Forge**, **Void Forge**, **The Annihilator**, **The Immolator**, **Astrape**, **Ceraunus**, **Brontes**, **Cursed Bow**, **Wrath of the Desert**, **Gauntlet of Guard / Bulwark / Maelstrom**, **Bulwark of the Flame**, **Coral Bardiche**, **Coral Spear**, **Ancient Spear**, **Black Steel** swords/tools, **Wither Assault Shoulder Weapon**, **Void Assault Shoulder Weapon**, **Azure Sea Shield**, **Final Fractal**, **Soul Render**, **Tidal Claws** and more; many have right-click abilities described in their `item.cataclysm.*.desc` tooltips.
- **Materials:** **Ignitium Ingot**, **Cursium Ingot**, **Witherite Ingot**, **Enderite Ingot**, **Ancient Metal Ingot** / Nugget, **Void Core**, **Burning Ashes** / **Dying Ember**, **Sandstorm in a Bottle**, **Necklace of the Desert**; material blocks for each ingot. **Trim materials:** Ancient Metal, Cursium, Ignitium, Witherite.
- **Locator eyes:** the eight eyes listed under [[#Bosses and how to summon them]].

> [!info] Sourced — gear
> `L_Enders_Cataclysm-3.31.jar`: `assets/cataclysm/lang/en_us.json` (`item.cataclysm.*` names and `.desc` tooltips, `trim_material.cataclysm.*`, `cataclysm.cursium_upgrade.*`); `data/cataclysm/recipes/*` (`smithing_transform` ×9, `weapon_fusion` ×8). Armour protection values and the config's armour multipliers: `config/cataclysm-common.toml` `[tools_and_abilities.*]`.

## Project Infinity notes

- **Boss multipliers:** `config/cataclysm-common.toml` sets `health_multiplier = 1.5` and `attack_multiplier = 1.2` on all Cataclysm bosses (the per-boss consequence is worked through on [[Bosses]] and [[Ancient Remnant]]).
- **Respawners on, tombstone quick:** `respawner_config.respawner = true` for `ender_guardian`, `netherite_monstrosity`, `harbinger`, `ancient_remnant` and `scylla`, and `[blocks.cursed_tombstone] cursed_tombstone_cooldown = 1`.
- **Break with a stick:** `cataclysm_break_respawners.js` makes a **stick** right-click break a Boss Respawner or Cursed Tombstone instead of activating it.
- **Pack recipes and loot:** `kubejs/server_scripts/misc.js` adds a 3×3 Enderite Ingot ↔ Block of Enderite recipe (and uncrafting); the pack's LootJS adds **4 Enderite Ingots** to the Ender Golem's loot ([[Bosses#Ender Guardian]]). Cataclysm materials are used across the pack's Extended Crafting, ProjectE, Mob Grinding and nether/end quest chapters (no dedicated Cataclysm quest chapter in the 0.0.53.3 quest files; `cataclysm:` items appear in `end_2.snbt`, `extended_crafting.snbt`, `mob_grinding.snbt`, `nether_2.snbt`, `projecte.snbt` and `trophies.snbt`).
- **Gateways:** the pack's Gateways include Cataclysm enemy waves — [[Gateways#Gateway of The Cataclysmic End]].

> [!info] Sourced — pack
> Local 0.0.53.3 Prism instance: `config/cataclysm-common.toml`; `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`; `kubejs/server_scripts/misc.js` (Enderite block recipes); `kubejs/server_scripts/lootjs/lootjs_add.js` (Ender Golem loot); `config/ftbquests/quests/chapters/` (the chapters named above contain `cataclysm:` item ids). Multipliers and respawner config also recorded on [[Bosses#Pack-wide changes to boss fights]].

## Sources

| Source | Supports |
|---|---|
| `L_Enders_Cataclysm-3.31.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; `assets/cataclysm/lang/en_us.json`; `data/cataclysm/worldgen/structure/*.json` (14); `data/cataclysm/recipes/**`; `blockentities/` and `blocks/` classes for the altars, respawner, tombstone, fusion anvil and Door of Seal |
| `config/cataclysm-common.toml`; `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`; `kubejs/server_scripts/{misc,lootjs/lootjs_add}.js` | Pack multipliers, respawner config, stick-breaking script, Enderite recipes and loot |
| [[Bosses]] · [[Ancient Remnant]] · [[Ancient Factory]] | Boss fights, summoning details, loot tables and the Anthropic/Ancient Factory puzzle |
| [[Gateways]] | Cataclysm enemy waves |

> [!info] Sourced
> Everything here comes from the local 0.0.53.3 Prism instance's `L_Enders_Cataclysm-3.31.jar` (manifest, `mods.toml`, lang keys, recipes, structure JSONs and decompiled block/block-entity classes) and the pack's `config` and `kubejs` files, read 27 Dec 2026. Nothing here was measured in a running world; timings and ranges quoted from the Bosses note trace back to the same jar.

## Related

- [[Ancient Factory]] — The Harbinger's dungeon, room pieces and the bell/button/minecart puzzle
- [[Ancient Remnant]] — the Cursed Pyramid boss: stats, loot, strats
- [[Bosses]] — every boss-bar fight in the pack, including all eight Cataclysm bosses
- [[Gateways]] — the Cataclysm gateways
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
