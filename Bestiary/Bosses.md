---
type: reference
title: Bosses
summary: "Every boss-bar fight grouped by world: how to spawn or awaken each of 30 bosses and their rewards."
keywords:
  - bosses
  - boss bar
  - summon
  - loot
  - cataclysm
  - locator eye
  - void lords
  - mini-boss
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - bosses
  - reference
---

# Bosses

> [!abstract] In one line
> Every boss-bar fight grouped by world: how to spawn or awaken each of 30 bosses and their rewards.

A **boss** here means a mob that puts a **boss health bar** on screen. Project Infinity 0.1 has **30** of them; 29 can be met in survival. This note files each one under the world it is fought in, with the structure or item that starts the fight and the loot it pays out.

| Fact | Value |
|---|---|
| Boss-bar enemies | **30** — 13 Overworld, 4 Nether, 5 The End, 8 [[Twilight Forest]] |
| Reachable in survival | **29** — the Warden of the Void's cathedral does not generate in this pack |
| Boss mods | L_Ender's Cataclysm **3.31**, Bosses of Mass Destruction **1.1.2**, The Twilight Forest **4.3.2508** + Twilight Boss Plus **1.3.3**, Void Lords **1.1.3**, Draconic Evolution **3.1.2.621**, Aether Dragon **1.4.3**, Botania **1.20.1-456**, vanilla 1.20.1 |
| Boss-bar reworks | Wither Plus **0.2.3**, Warden Plus **0.4.0**, Ender Dragon Plus **0.3.2**, Twilight Boss Plus **1.3.3** — all enabled |
| Verified in a running fight? | **No** — every value is read from the jars, the pack's config and KubeJS files, decompiled with CFR where the behaviour is in code |

## On this page

- [[#At a glance]]
- [[#How to read this note]]
- [[#Pack-wide changes to boss fights]]
- [[#Overworld]]
- [[#Nether]]
- [[#The End]]
- [[#Twilight Forest]]
- [[#Worlds with no boss-bar fight]]
- [[#Void Lords — the chain]]
- [[#Mini-bosses and other named elites]]
- [[#Repeat fights and other routes to the loot]]
- [[#Limits of this note]]

## At a glance

| World | Boss-bar fights | Bosses |
|---|---:|---|
| [[Overworld]] | 13 | Cataclysm: The Harbinger, Maledictus, Scylla, The Leviathan, Ancient Remnant · BOMD: Night Lich, Void Blossom · Void Lords: Ul-Thaar, Warden of the Void *(unreachable)*, Ancient Golem · Aether Dragon · Botania: Gaia Guardian *(any dimension)* · vanilla Wither |
| [[Nether]] | 4 | Cataclysm: Ignis, Netherite Monstrosity · BOMD: Nether Gauntlet · Void Lords: Gor'Makh |
| [[The End]] | 5 | Cataclysm: Ender Guardian · BOMD: Obsidilith · Void Lords: Nyx'Arrath · Draconic Evolution: Chaos Guardian · vanilla Ender Dragon |
| [[Twilight Forest]] | 8 | Naga, Lich, Minoshroom, Hydra, Knight Phantom, Ur-Ghast, Alpha Yeti, Snow Queen |
| [[The Outer End]] | 0 | — |
| [[Hunting Dimension]] | 0 | — |
| [[Mining Dimension]] | 0 | — |

> [!info] Sourced
> Which entities carry a boss bar: classes using `ServerBossEvent` or a custom boss bar, found in each jar — `cataclysm` `Ignis_Entity`, `The_Harbinger_Entity`, `The_Leviathan_Entity`, `Ender_Guardian_Entity`, `Ancient_Remnant_Entity`, `Maledictus_Entity`, `Netherite_Monstrosity_Entity`, `Scylla_Entity` (8); `bosses_of_mass_destruction` `GauntletEntity`, `LichEntity`, `ObsidilithEntity`, `VoidBlossomEntity` (4); `twilightforest` `Naga`, `Lich`, `Minoshroom`, `Hydra`, `KnightPhantom`, `UrGhast`, `AlphaYeti`, `SnowQueen` (8); `void_lords` `AbyssTitanEntity` (Ul-Thaar), `GorMakhEntity`, `AbyssDragonEntity` (Nyx'Arrath), `VoidWardenEntity`, `AncientGolemEntity` (5); `draconicevolution` `GuardianFightManager`; `aether_dragon` `RebornMobEntity`; `botania` `GaiaGuardianEntity`; vanilla `EnderDragon` and `WitherBoss`. The 8 Cataclysm bosses and the 8 Twilight Forest bosses match the pack's own Trophies quest chapter (`config/ftbquests/quests/chapters/trophies.snbt`), which lists 43 trophy entities.

## How to read this note

- **How to spawn** is the world trigger: the structure a boss stands in and the item or action that wakes it. For the Cataclysm bosses most of them are **dormant on arrival** and need an item; the structure is found by a locator *eye*.
- **Health** is the entity's base value from its attribute supplier, then the pack's own multiplier where one is set (Cataclysm health ×1.5 and attack ×1.2, Twilight Boss Plus 2.0–3.0, Void Lords ×2.0). Where the multiplied figure is arithmetic, it is marked **My inference**.
- **Reward** is the entity's loot table plus any item the code spawns directly. Chests that appear only after a boss dies are listed with the boss.
- **Re-fight** tells you how the pack lets you summon the boss again.
- All numbers below were read from the 0.0.53.3 instance (`mods/`, `config/`, `kubejs/`) on 23 Dec 2026. Code behaviour comes from CFR decompiles of the jars in that folder.

## Pack-wide changes to boss fights

Before the individual bosses, the settings in Project Infinity 0.1 that change every fight:

| Mod | Pack setting | Effect |
|---|---|---|
| L_Ender's Cataclysm | `config/cataclysm-common.toml` → `[mobs.*] health_multiplier = 1.5` and `attack_multiplier = 1.2` on all 8 bosses (plus `ender_golem`, `prowler`, `aptrgangr`, `clawdian`) | Every Cataclysm boss has 1.5× its base health and 1.2× its base attack damage |
| Cataclysm | same file → `respawner_config.respawner = true` for `ender_guardian`, `netherite_monstrosity`, `harbinger`, `ancient_remnant`, `scylla`; `[blocks.cursed_tombstone] cursed_tombstone_cooldown = 1` | Boss Respawners appear after those five die; the Cursed Tombstone recharges in 1 × 1200 ticks |
| Cataclysm + KubeJS | `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js` | Right-click a **Boss Respawner** or **Cursed Tombstone** with a **stick** to break it instead of triggering it |
| Bosses of Mass Destruction | `config/bosses_of_mass_destruction.json5` | Health 300 (Lich), 300 (Obsidilith), 250 (Gauntlet), 350 (Void Blossom); XP 1500 / 1000 / 1000 / 1000; Lich applies eternal night and its 50-kill Soul Star rule; Gauntlet leaves ancient debris, Obsidilith leaves a pillar |
| Twilight Forest | `config/twilightforest-common.toml` → `originDimension = "minecraft:overworld"`, `allowPortalsInOtherDimensions = false` | The Twilight Forest portal only forms in the Overworld |
| Twilight Boss Plus | `config/twilightbossplus/*.toml` | All 8 Twilight Forest bosses are **rewritten** (extra phases at 60 % / 30 % health and new skills) and their health is multiplied: Naga ×2.0, Lich ×3.0, Minoshroom ×3.0, Hydra ×3.0, Knight Phantom ×3.0, Ur-Ghast ×2.4, Alpha Yeti ×2.6, Snow Queen ×2.6 |
| Void Lords | `config/void_lords-common.toml` → `onlySpecialWeapons = true`, `bossHealthMultiplier = 2.0`, `bossDamageMultiplier = 2.0`, `damageTakenMultiplier = 1.25`, `healthPerExtraPlayer = 0.75` | Ul-Thaar, Gor'Makh and Nyx'Arrath only take damage from their own forged weapons; all Void Lords bosses have 2× health and deal 2× damage, take ×1.25 damage, and gain +75 % health per extra nearby player |
| Void Lords | same file → `[cathedral] generateCathedral = false`, `generateAncientCity = true` | **The Void Cathedral is switched off** in this pack; the Ancient City is on |
| Void Lords | same file → `[ancient_golem] health = 800`, `[void_warden] health = 500` | The two non-gated bosses' health values |
| Wither Plus | `config/witherplus-common.toml` → `enhanceAll = true`, `maxHealth = 1200`, `attackDamage = 24`, `stageTwoHealth = 0.5`, `stageThreeHealth = 0.2` | Every Wither is the enhanced, three-stage Wither |
| Warden Plus | `config/wardenplus-common.toml` → `[conversion] enabled = true`, `enderItem = "minecraft:ender_pearl"`, `consumeItem = true`, `echoEnabled = false` | Right-click a vanilla Warden with an **Ender Pearl** to convert it to the enhanced **Ender Warden** (health ×2, gets a boss bar); the Echo Warden is not released |
| Ender Dragon Plus | `config/enderdragonplus-common.toml` → `requireSpecialSummon = false`, `maxHealth = 1000`, `attackDamage = 20`, `stageTwoHealth = 0.5`, `stageThreeHealth = 0.25` | Every Ender Dragon is the enhanced dragon; its item loot table stays `minecraft:entities/ender_dragon`, so the drops are unchanged |
| Aether Dragon | `config/aether_dragon-common.toml` → `maxHealth = 800`, `attackDamage = 18`, `armor = 0.6` | The Aether Dragon's stats |
| LootJS | `kubejs/server_scripts/lootjs/lootjs_add.js` | Ender Dragon +10 % 8 enchanted golden apples, +10 % 16 dragon's breath, +1 % 2 draconium blocks; Wither's Insanium Essence drop replaced by a 2 % single roll; Ender Golem +4 Enderite Ingot; Warden +50 % `kubejs:warden_heart`; any Overworld entity +1 % `bosses_of_mass_destruction:soul_star`; enhanced Warden +5 % `bhc:blue_heart_canister`, +0.5 % `compressium:netherite_1` |
| LootJS | `kubejs/server_scripts/lootjs/remove_loot.js` | `twilightforest:lifedrain_scepter` is removed from all entity and chest loot (so the Lich drops three scepters, not four) |

> [!info] Sourced
> All rows quote files in the 0.0.53.3 Prism instance: `config/cataclysm-common.toml`, `config/bosses_of_mass_destruction.json5`, `config/twilightforest-common.toml`, `config/twilightbossplus/{naga,lich,minoshroom,hydra,knight_phantom,ur_ghast,alpha_yeti,snow_queen,general}.toml`, `config/void_lords-common.toml`, `config/witherplus-common.toml`, `config/wardenplus-common.toml`, `config/enderdragonplus-common.toml`, `config/aether_dragon-common.toml`, `kubejs/server_scripts/lootjs/{lootjs_add,remove_loot}.js`, `kubejs/server_scripts/scripts/world_interaction_scripts/cataclysm_break_respawners.js`. Default values quoted for Draconic Evolution (`chaosIslandEnabled`, `guardianHealth`, `guardianShield`, `chaosDropCount`) are the mod's `DEConfig` defaults, because the instance has no `draconicevolution*.toml` in `config/`.

---

## Overworld

Thirteen boss-bar fights. Cataclysm alone puts five of its eight here; they share one locator system — a crafted **eye** used like an Eye of Ender that flies toward the nearest matching structure (the same `findNearestMapStructure` call vanilla's Eye of Ender uses, radius 100).

### Cataclysm's locator eyes

| Eye | Finds | Recipe (shaped, 3 × 3) |
|---|---|---|
| **Eye of Mech** (`cataclysm:mech_eye`) | `cataclysm:ancient_factory` → The Harbinger | `#i# / iEi / #i#` — redstone block, iron ingot, Eye of Ender |
| **Eye of Curse** (`cataclysm:cursed_eye`) | `cataclysm:frosted_prison` → Maledictus | `gBg / PEP / gRg` — gold ingot, bone, phantom membrane, Eye of Ender, rotten flesh |
| **Eye of Storm** (`cataclysm:storm_eye`) | `cataclysm:acropolis` → Scylla | `#L# / EVE / CWC` — prismarine shard, lightning rod, diamond, Eye of Ender, prismarine crystals, water bucket |
| **Eye of Abyss** (`cataclysm:abyss_eye`) | `cataclysm:sunken_city` → The Leviathan | `#O# / OEO / #O#` — crying obsidian, obsidian, Eye of Ender |
| **Eye of Desert** (`cataclysm:desert_eye`) | `cataclysm:cursed_pyramid` → Ancient Remnant | `gCE / DOG / RCB` — gold ingot, chiseled sandstone, emerald, dead bush, Eye of Ender, cactus, rotten flesh, bone |
| **Eye of Flame** (`cataclysm:flame_eye`) | `cataclysm:burning_arena` → Ignis (Nether) | `### / NEN / SSS` — blaze powder, netherite scrap, Eye of Ender, soul sand |
| **Eye of Monstrous** (`cataclysm:monstrous_eye`) | `cataclysm:soul_black_smith` → Netherite Monstrosity (Nether) | `#N# / GEG / #N#` — lava bucket, netherite scrap, blackstone, Eye of Ender |
| **Eye of Void** (`cataclysm:void_eye`) | `cataclysm:ruined_citadel` → Ender Guardian (The End) | `#S# / EVE / PSP` — purpur pillar, shulker shell, end stone bricks, Eye of Ender, purpur block |

> [!info] Sourced
> Recipes: `data/cataclysm/recipes/{mech,cursed,storm,abyss,desert,flame,monstrous,void}_eye.json` in `L_Enders_Cataclysm-3.31.jar`. Locator behaviour: `DungeonEyeItem` (`m_7203_` searches `ServerLevel.findNearestMapStructure` for the eye's structure tag within 100 blocks and throws an `Eye_Of_Dungeon_Entity`); the eye → structure tags are `data/cataclysm/tags/worldgen/structure/eye_of_*_located.json`, and the registrations in `ModItems`. The four survivor eyes (**Mech, Monstrous, Storm, Desert**) also key the Boss Respawners below.

### The Harbinger

| Fact | Value |
|---|---|
| Entity | `cataclysm:the_harbinger` — Cataclysm 3.31 |
| World / place | [[Overworld]], underground — the [[Ancient Factory]] (`start_height` Y −30, any `#forge:is_underground` biome; spacing 112, separation 70) |
| Base stats | Health **390**, attack 9, armour 12, follow range 40, knockback resistance 0.5 |
| In this pack | Health 390 × 1.5 = **585**, attack 9 × 1.2 = **10.8** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` in `config/cataclysm-common.toml` |
| How to spawn | The Harbinger is placed dormant in the factory boss room (`Is_Act: 0`, health 390 in the template). **Right-click it with a Nether Star** — one is consumed in survival; it wakes and heals to full. The Nether Star is `Items.f_42686_` in the decompiled `mobInteract` |
| Reward | **1 Witherite Block**; music disc `cataclysm:music_disc_the_harbinger` at 10 % (+10 % per Looting level). Plus the hidden loot room behind the bell-and-minecart puzzle — see [[Ancient Factory]] |
| Advancement | **The Thing of Ancient Civilization** (`kill_harbinger`) |
| Re-fight | A **Boss Respawner** drops at its home spot holding a **Mech Eye**. Right-click the respawner with a Mech Eye (consumed) to light it; a player within 9 blocks is then pulled into the spawn after 19 ticks |

### Maledictus

| Fact | Value |
|---|---|
| Entity | `cataclysm:maledictus` |
| World / place | [[Overworld]] — the **Frosted Prison** (`cataclysm:frosted_prison`), `minecraft:snowy_plains` only, `start_height` Y 0, spacing 80, separation 50 |
| Base stats | Health **420**, attack 13, armour 10, speed 0.33, knockback resistance 1.0 |
| In this pack | Health 420 × 1.5 = **630**, attack 13 × 1.2 = **15.6** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | A **Cursed Tombstone** (`cataclysm:cursed_tombstone`) stands in the prison's lower piece (`frosted_prison_bottom_7.nbt`, `[23, 9, 23]`). It charges for `cursed_tombstone_cooldown × 1200` ticks — **1,200 ticks (60 s)** in this pack — then becomes `POWERED`. Right-click it while powered to light it; **63 ticks later** Maledictus spawns 2 blocks above it and the tombstone is removed. Before it is powered the block answers *"Its power is still weak...."* |
| Reward | **3–4 Cursium Ingot**; music disc `cataclysm:music_disc_maledictus` at 10 % (+10 %/Looting) |
| Advancement | **Crusade Against Curse** (`kill_maledictus`) |
| Re-fight | On defeat Maledictus places a fresh Cursed Tombstone at its home position — wait out another 60 s charge and light it again. A stick on the tombstone breaks it (pack script) |

### Scylla

| Fact | Value |
|---|---|
| Entity | `cataclysm:scylla` |
| World / place | [[Overworld]] — the **Acropolis** (`cataclysm:acropolis`), `minecraft:warm_ocean` only, `start_height` Y **200** (a sky structure), spacing 80, separation 50 |
| Base stats | Health **390**, attack 18, armour 12, speed 0.31, knockback resistance 1.0 |
| In this pack | Health 390 × 1.5 = **585**, attack 18 × 1.2 = **21.6** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | Scylla is placed inert by the `cataclysm:scylla` mob template. **Right-click her** (any hand — the code checks no item) to set her active and heal her to full |
| Reward | **8–16 Lacrima**, **3–4 Essence of the Storm**, music disc `cataclysm:music_disc_scylla` at 10 % (+10 %/Looting) |
| Advancement | **The Calm after the Storm** (`kill_scylla`) |
| Re-fight | Boss Respawner holding a **Storm Eye** — right-click with the eye, then be within 9 blocks |

### The Leviathan

| Fact | Value |
|---|---|
| Entity | `cataclysm:the_leviathan` |
| World / place | [[Overworld]] — the **Sunken City** (`cataclysm:sunken_city`), the four deep-ocean biomes only, `start_height` Y 0, spacing 100, separation 70 (triangular spread) |
| Base stats | Health **400**, attack 15, armour 10, speed 0.15, knockback resistance 1.0. Its own warning message: *"The Leviathan is invincible outside of water!"* |
| In this pack | Health 400 × 1.5 = **600**, attack 15 × 1.2 = **18** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | The **Altar of Abyss** (`cataclysm:altar_of_abyss`, one block in `sunken_city_lower.nbt`, `[23, 6, 23]`) is a one-slot container. Put an **Abyssal Sacrifice** (`cataclysm:abyssal_sacrifice`) in it: **121 ticks** later the Leviathan spawns 3 blocks above the altar, the slot empties and a 7 × 7 × 7 volume around it breaks |
| Making the sacrifice | Crafted shapeless, two variants — `nautilus_shell` + `athame` + **either** `crystallized_coral` or `coral_chunk` + diamond, emerald, iron, gold and amethyst blocks + `heart_of_the_sea`. The Athame drops from Deepling Warlocks; Crystallized Coral Fragments from Coral Golems; Coral Chunks from Coralssus |
| Reward | **Tidal Claws**, **Abyssal Egg** (hatches the Baby Leviathan), music disc `cataclysm:music_disc_the_leviathan` at 10 % (+10 %/Looting). Its defeat message also announces that Coral Golems will now appear in the ocean |
| Advancement | **A Multidimensional Predator** (`kill_leviathan`) |
| Re-fight | No respawner — put another Abyssal Sacrifice in the altar (the altar block stays after the summon) |

### Ancient Remnant

| Fact | Value |
|---|---|
| Entity | `cataclysm:ancient_remnant` |
| World / place | [[Overworld]] — the **Cursed Pyramid** (`cataclysm:cursed_pyramid`), `minecraft:desert` only. The pack overrides the structure JSON (`kubejs/data/cataclysm/worldgen/structure/cursed_pyramid.json`): `start_height` absolute **−300**, projected to `world_surface_wg`. The mod jar's own `data/cataclysm/worldgen/structure/cursed_pyramid.json` says `step: surface_structures`, `start_height` absolute −3; see the correction on [[Ancient Remnant]] |
| Base stats | Health **450**, attack 25, armour 12, toughness 4, follow range 70, knockback resistance 1.0 |
| In this pack | Health 450 × 1.5 = **675**, attack 25 × 1.2 = **30** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2`. The full boss note is [[Ancient Remnant]] |
| How to spawn | The pyramid's structure code places the Remnant with `has_necklace = false` — dormant. **Right-click it with the Necklace of the Desert** (`cataclysm:necklace_of_the_desert`, consumed) to wake it. The necklace comes from brushing the pyramid's suspicious sand: the archaeology table `cataclysm:archaeology/cursed_pyramid_necklace` rolls exactly one |
| Reward | **Sandstorm in a Bottle**, **Remnant's Skull** (summons/tames the Modern Remnant), **Ancient Metal Block**; music disc `cataclysm:music_disc_ancient_remnant` at 10 % (+10 %/Looting) |
| Advancement | **Death Finds a Way** — *"Excavate from the suspicious sand within the cursed pyramid to wake up and knock down the Ancient Remnant"* |
| Re-fight | Boss Respawner holding a **Desert Eye** |

### Night Lich (Bosses of Mass Destruction)

| Fact | Value |
|---|---|
| Entity | `bosses_of_mass_destruction:lich` |
| World / place | [[Overworld]] — the **Lich Tower** (`bosses_of_mass_destruction:lich_tower`), cold biomes only (`snowy_taiga`, `snowy_plains`, `snowy_slopes`, `ice_spikes`, `frozen_peaks`, `snowy_beach`, `frozen_ocean`), base Y −8 projected to the surface, spacing 100, separation 50 |
| Stats (pack config) | Health **300**, idle healing 0.2/tick, **1,500 XP**, `eternalNighttime: true` |
| How to spawn | The lower tower piece has **four Chiseled Stone Altars** at `[10,23,14]`, `[16,23,8]`, `[16,23,20]` and `[22,23,14]`. Use a **Soul Star** on them: each you light stays lit, and when the **third** is lit all four break and the **Lich spawns** 20 ticks later, 15–30 blocks from the last altar if a spot is free |
| Where Soul Stars come from | Every **50th** kill of a listed undead by a player drops one at the dead mob (list in `lichConfig.summonMechanic.entitiesThatCountToSummonCounter`: skeleton, giant, phantom, zoglin, zombified piglin, wither skeleton, husk, skeleton horse, stray, zombie horse, zombie, drowned, wither, zombie villager). The pack's LootJS also adds a **1 %** chance for *any* entity killed in the Overworld to drop a Soul Star |
| Finding the tower | Use a Soul Star away from an altar: it is launched toward the nearest Lich Tower (the same `findNearestMapStructure`, radius 100) |
| Reward | Loot table `bosses_of_mass_destruction:lich`: **2 Ancient Anima**, **3–6 bone**, **5–7 diamond**, and **5 books enchanted at level 30** (treasure enchants). Tower chests along the way roll `chests/lich_tower` |
| Advancement | **Night Vanquisher** (`adventure/night_lich_defeat`) |

### Void Blossom (Bosses of Mass Destruction)

| Fact | Value |
|---|---|
| Entity | `bosses_of_mass_destruction:void_blossom` |
| World / place | [[Overworld]] — a purpose-dug cavern (`bosses_of_mass_destruction:void_blossom`, structure step `surface_structures`) in most Overworld biomes — oceans, rivers, beaches, hills, taiga, jungle, forest, swamps, desert, savanna, plains, dripstone and lush caves; spacing 64, separation 24 |
| Stats (pack config) | Health **350**, armour 4, attack 12, **1,000 XP** |
| How to spawn | The cavern holds a **Void Blossom Boss Spawner** block (`bosses_of_mass_destruction:void_blossom_block`). A player within **40 blocks** makes it spawn the Void Blossom and remove itself (checked every 20 ticks) |
| Reward | Loot table: **2 Void Thorn**, **2–3 Crystal Fruit** |
| Advancement | **Extreme Weeding** (`adventure/void_blossom_defeat`). Its two drops feed the Charged Ender Pearl and the Earthdive Spear |

### Ul-Thaar, the Drowned God (Void Lords)

| Fact | Value |
|---|---|
| Entity | `void_lords:ul_thaar` (`AbyssTitanEntity`) |
| World / place | [[Overworld]], an **ocean** biome (`UlThaarConfig`; the ritual checks `BiomeTags.f_207603_` = the ocean tag) |
| Stats (pack config) | **8,000 health per phase** (two phases) × `bossHealthMultiplier` 2.0 = **16,000 per phase** (**My inference**)); damage ×1.0 base, body 0.5× / head 1.5× / chest Abyss Heart 3.0×; max 200 damage per hit; leash 200; +75 % health per extra nearby player |
| How to spawn | 1. Craft an **Abyss Altar** (`void_lords:abyss_altar`: emerald/diamond/glass, 3 × 3 pattern `EDE / EGE / EDE`) and place it **on water in the ocean**. 2. Right-click it with an **Abyss Heart** (consumed) — *"The heart rests in the bowl. Blow a goat horn nearby..."*. 3. **Blow any goat horn within 12 blocks of the altar.** The ritual then runs 200 ticks (~10 s): the altar is consumed at tick 40, lightning at tick 120, and at tick 200 Ul-Thaar rises **40 blocks from the altar, on the far side from whoever blew the horn** (the spawn point is computed from the horn-blower's position — **My inference** from the code). Wrong biome: *"The altar only awakens in the ocean."* Already one nearby: *"Ul-Thaar is already awake."* |
| Making the Abyss Heart | 4 nautilus shells, 2 **Ancient Eyes**, 2 echo shards, 1 heart of the sea (`NAN / EHE / NAN`). **Ancient Eyes drop from every Elder Guardian** (Void Lords adds the drop in code) |
| Weapons that hurt it | Only the **Abyss Harpoon** and **Tide Staff** (`onlySpecialWeapons = true`); anything else *"shrugs it off"*. Both are crafted with a **Warden's Heart** (`void_lords:warden_heart`), which is not consumed in the recipe |
| Reward | **1 Eye of the Drowned God** (`void_lords:drowned_god_eye`) from its loot table |

> [!warning] Breaking the chain — the Warden's Heart
> The **only** source of `void_lords:warden_heart` is the **Warden of the Void** dropping it, and this pack turns that boss's cathedral generation **off** (`generateCathedral = false`). With the Cathedral absent, the Abyss Harpoon and Tide Staff cannot be crafted in survival, and with `onlySpecialWeapons = true` Ul-Thaar cannot be damaged by anything else. Either an operator spawns the Warden, or the pack is played with that chain out of reach. **My inference** from the config and the two recipes.

### Warden of the Void (Void Lords)

| Fact | Value |
|---|---|
| Entity | `void_lords:void_warden` |
| World / place | The **Void Cathedral** (`void_lords:cathedral`), Overworld biomes plains, sunflower plains, meadow, savanna, forest, birch forest, dark forest, taiga, old-growth taigas, snowy plains, snowy taiga, windswept forest; spacing 72, separation 36 |
| Can it generate here? | **No.** `config/void_lords-common.toml` → `[cathedral] generateCathedral = false` (*"turn off for skyblock/void worlds"*). With no cathedral there is nothing for the Cartographer's cult map trade to find, so the map is never offered. The spawn egg is hidden by the pack's JEI script |
| Stats (pack config) | Health **500**, damage ×1.0; takes damage from any weapon (the `onlySpecialWeapons` rule names the Warden as the exception) |
| How it would be fought | The cathedral is a run of rooms. Entering a room wakes its cultists; clearing a room opens its gates. Entering the ritual room starts the ritual (`ritual_start`), the priests sacrifice themselves at tick 80, and at tick 145 the altar is removed and the **Void Warden** spawns in its place; the room seals behind the player (`sealed`) until the Warden dies (`warden_defeated`) |
| Reward | **1 Warden's Heart** (`void_lords:warden_heart`), spawned directly on death — the metal for the Abyss Harpoon and Tide Staff |

### Ancient Golem (Void Lords)

| Fact | Value |
|---|---|
| Entity | `void_lords:ancient_golem` |
| World / place | The **Void Lords Ancient City** (`void_lords:ancient_city`), any `#minecraft:is_overworld` biome, step `top_layer_modification` (buried), spacing 100, separation 48. `generateAncientCity = true` in this pack |
| Stats (pack config) | Health **800**; takes damage from any weapon; phase changes at 60 % and 30 % health |
| How to spawn | The golem sleeps in the city; **right-click it with a Nyx Core** (`void_lords:nyx_core`, consumed) to wake it. Without the core it only says *"The giant sleeps. Its chest has an empty slot..."* |
| Getting there | Killing **Nyx'Arrath** sets the city chain going: 6,000 ticks (5 min) later the **Mysterious Stranger** can appear beside a village bell in the Overworld and hand over the **Ancient City Map** — free the first time, then 8 emeralds + 1 compass. The Nyx Core is the drop from Nyx'Arrath itself |
| Reward | **No loot table.** The golem is not killed — it is purified: the city's lights come on, the Sentinel/Seeker/Bulwark robots turn neutral (*"they will not touch you unless you strike them"*), and the golem talks when right-clicked. The real payoff is access: the city's chests (`chests/ancient_city/{bakery,barracks,depot,forge,house,library,workshop}`) and the **Ancient Anvil**, which lets the Ancient Stamp add +1 effective level to every multi-level non-curse enchantment on an item for 1 Energy Cell (Energy Cells and Ancient Scrap are the robots' drops) |

### Aether Dragon (Aether Dragon mod)

| Fact | Value |
|---|---|
| Entity | `aether_dragon:aetherdragon` — the "Aether dragon" of the Aether Dragon 1.4.3 mod (a standalone boss mod in this pack; the Aether mod itself is not installed, so only its Overworld structure can appear) |
| World / place | [[Overworld]], **in the sky** — the `aether_dragon:dragon_overworld` jigsaw structure, any `#minecraft:is_overworld` biome, `start_height` uniform **Y 180–240**, spacing 150, separation 65 |
| Template | `goldcity_overworld.nbt` — 48 × 48 × 48, one `aether_dragon:dragonspawner` block at `[24, 23, 24]`; the structure's chests roll `chests/aether_dragon_overworld` (gold/iron/diamond/bread) |
| Stats (pack config) | Max health **800**, attack **18**, armour **0.6**; a two-phase fight — at ≤ 50 % health it enters phase two (a killing blow in phase one is clamped to 0.001 HP and forces phase two; in phase two it lands and fights on the ground) |
| How to spawn | The **Dragon Spawner** block wakes when a non-creative player comes within **8 blocks** (`dx²+dy²+dz² ≤ 64`) or when it is right-clicked. The dragon appears 10 blocks above the block and the spawner block disappears |
| Reward | On death in phase two: **Shaday Helmet, Shaday Chestplate, Shaday Leggings** and the **Aether Dragon Flute** (summons the tamed mount — 300 HP, 2,400 s respawn cooldown) |

### Gaia Guardian (Botania)

| Fact | Value |
|---|---|
| Entity | `botania:doppleganger` — the **Guardian of Gaia**, a boss-bar fight (`GaiaGuardianEntity` holds a `ServerBossEvent`) |
| World / place | [[Overworld]] in the Lexicon and the pack's quests, but **any dimension** in code — `GaiaGuardianEntity.spawn` checks no dimension or biome. The altar is a **Beacon** ringed by **4 Gaia Pylons** (the build is step 6 below) |
| How to summon | **Sneak-right-click the Beacon with 1 Terrasteel Ingot** (the **Ritual of Gaia**), or with 1 **Gaia Spirit Ingot** for the harder **Ritual of Gaia II**. The ingot is consumed on success; the Guardian appears 3 blocks above the Beacon, invulnerable for 160 ticks (8 s) while it heals from 1 HP to full |
| Stats | **320 HP**, movement speed 0.4, knockback resistance 1.0 (`BotaniaEntities.DOPPLEGANGER`); when more than one real player is in the 15-block arena box, health is ×(1 + 0.25 × players) — 2 players = **480 HP** (**My inference**). Ritual of Gaia II adds **15 armour**. XP **825**. Only true players can hurt it, and each hit is capped at **32** damage |
| Beacon effect | The Lexica says the Beacon's effect is nullified during the fight. In code `clearPotions` strips each arena player's ambient beneficial effects with under 160 ticks left — a 3×3 pyramid's 220-tick beacon effects fall to 140 before their 80-tick refresh and are cleared; a deeper pyramid's 260+ ticks never are (**My inference** for level 2+) |
| Re-fight | The altar stays — sneak-right-click the Beacon again with another ingot |
| Reward | Gaia Spirits on the normal ritual; the hard ritual adds lotuses, the six Ancient Wills, runes, materials, Overgrowth Seeds, The Pinkinator, music discs and a Dice of Fate — see [[#Gaia Guardian drops]] |

#### How to access the Gaia Guardian

The Guardian generates nowhere: it is summoned at an altar you build. In Project Infinity the chain runs Terrasteel → Alfheim → **Alfsteel**, because the pack's MythicBotany config **replaces the Gaia Pylon recipe** — the Botania-only one (Mana Pylon) does not exist here.

**1. Terrasteel (and the Terrestrial Agglomeration Plate).**

- **Craft the plate** (`botania:terra_plate`), pattern `LLL / 0M1 / 283`: **3 Lapis Lazuli Blocks**, **1 Block of Manasteel**, and the **Runes of Water, Fire, Earth, Air and Mana** (Water left of the Manasteel block, Fire right of it; Earth, Mana and Air along the bottom row).
- **Set its base:** the bottom layer, one block below the plate, is `RLR / L0L / RLR` — **Livingrock** (or Shimmerrock) at the four corners and the centre, **Lapis Lazuli Blocks** at the four edge middles. The plate validates this multiblock every tick.
- **Make Terrasteel:** toss **1 Manasteel Ingot + 1 Mana Pearl + 1 Mana Diamond** on the plate and feed it **500,000 mana** (half a Mana Pool; a Mana Spark on the plate pulls it from pool sparks) → **1 Terrasteel Ingot**.
- Those three inputs are Mana Pool infusions: **Manasteel** = 1 Iron Ingot + 3,000 mana; **Mana Pearl** = 1 Ender Pearl + 6,000 mana; **Mana Diamond** = 1 Diamond + 10,000 mana.

**2. Open Alfheim and trade for the elven materials.** Build and open the portal as in [[Elven Gateway Core]] — 5×5 Livingwood frame, Elven Gateway Core, at least 2 Natura Pylons each standing on a Mana Pool, right-click the core with a Wand of the Forest; 200,000 mana to open. Throw these into the 3×3 opening:

| Thrown in | Comes out |
|---|---|
| 1 Mana Pearl | **1 Pixie Dust** |
| 2 Manasteel Ingots | **1 Elementium Ingot** |
| 1 Mana Diamond | **1 Dragonstone** |
| your Lexicon Botania | the **Elf Lexicon** — the Gaia Ritual page unlocks in the Lexicon only after you pick this up |

**3. Make an Alfsteel Ingot on the plate.** Step 4 needs Alfsteel, and in this pack Alfsteel is made on the **Terrestrial Agglomeration Plate**: **1 Dragonstone + 1 Pixie Dust + 1 Elementium Ingot + 1,500,000 mana → 1 Alfsteel Ingot**. The Botanical Extra Machinery jar ships that recipe (`botanicalextramachinery:terra_plate/alfsteel_ingot`); the pack's own copy at `kubejs/data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json` raises the price to **1,500,000 mana**. The pack **removes the Mana-Infuser block's recipe** (`mythicbotany:mana_infuser`, `botanicalmachinery:mechanical_mana_infuser` and the four `botanicalextramachinery:*_mana_infuser` blocks are in `removeRecipebyOutput` in `kubejs/server_scripts/recipe_change/remove_recipes.js`), so the plate is the route. The Botania chapter's quest 77 says the same: *"You'll need Alfsteel to create the Gaia Pylons… Make Alfsteel in the Terrestrial Agglomeration Plate!"*. One Alfsteel Ingot splits shapelessly into **9 Alfsteel Nuggets**.

**4. Craft the 4 Gaia Pylons.** `config/mythicbotany.json5` sets `"replaceGaiaRecipe": true`, and `mythicbotany.RecipeRemover` deletes `botania:gaia_pylon` when the recipe manager loads. The recipe that remains, `mythicbotany:gaia_pylon`, takes an **Alfsteel Pylon** where Botania's took a Mana Pylon:

| Craft | Recipe (rows top to bottom) | Gives |
|---|---|---|
| **Gaia Pylon** (`botania:gaia_pylon`) | ` d ` / `epe` / ` d ` — **4 Pixie Dust**, **2 Elementium Ingots**, **1 Alfsteel Pylon** | 1 — the altar needs **4** |
| **Alfsteel Pylon** (`mythicbotany:alfsteel_pylon`) | ` g ` / `npn` / ` g ` — **2 Ghast Tears**, **2 Alfsteel Nuggets**, **1 Natura Pylon** | 1 |
| **Natura Pylon** (`botania:natura_pylon`) | ` T ` / `TPT` / ` E ` — **4 Terrasteel Nuggets**, **1 Mana Pylon**, **1 Ender Eye** | 1 |
| **Mana Pylon** (`botania:mana_pylon`) | ` G ` / `MDM` / ` G ` — **2 Gold Ingots**, **2 Manasteel Ingots**, **1 Mana Diamond** | 1 |

For all four Gaia Pylons (**My inference** — recipe arithmetic): **16 Pixie Dust**; **8 Elementium Ingots** (16 Manasteel Ingots traded); **4 Alfsteel Pylons** = 8 Ghast Tears + 8 Alfsteel Nuggets (one Alfsteel Ingot gives 9) + **4 Natura Pylons**, and the 4 Natura Pylons = 16 Terrasteel Nuggets (two Terrasteel Ingots gives 18) + **4 Mana Pylons** + 4 Ender Eyes, each Mana Pylon costing 2 Gold Ingots + 2 Manasteel Ingots + 1 Mana Diamond; plus the 1 Dragonstone, 1 extra Pixie Dust and 1 extra Elementium Ingot for the Alfsteel Ingot itself. Any Natura Pylons powering the Alfheim portal are separate from these four.

**5. Get a Beacon.** The altar's centre is a vanilla **Beacon**; the pack does not change its recipe — `GGG / GSG / OOO`: **5 Glass**, **3 Obsidian**, **1 Nether Star**. The Nether Star means killing the **Wither**, and every Wither in this pack is **Wither Plus** (1,200 HP, attack 24, three stages; see [[#Wither (vanilla, any world)]]). A working Beacon stands on a pyramid of beacon-base blocks: the Lexicon's multiblock shows a **3×3 pad** of beacon-base blocks under it — any of **iron, gold, diamond, emerald or netherite blocks** (`#minecraft:beacon_base_blocks`); the pack's quest pictures use iron blocks.

**6. Build the altar, clear the arena, start the ritual.**

| Position, relative to the Beacon | What goes there |
|---|---|
| the Beacon's own block (0, 0, 0) | the **Beacon** (`minecraft:beacon`) |
| y − 1, the 3×3 under it | **beacon-base blocks** — the pad from step 5 |
| (±4, +1, ±4) — all four sign combinations | one **Gaia Pylon** each: 4 blocks out on both x and z (the corners of a 9×9 square) and **one block above** the Beacon's level |
| y + 0 to y + 5, inside 12 blocks horizontally (plane distance) | **clear** — no block with a collision shape, except the Beacon itself and the four pylon columns; blocks tagged `botania:gaia_break_blacklist` (beacon, mana pylon, natura pylon, gaia pylon) are exempt |
| y − 1 or y − 2, every column of that circle | a solid **floor** block — the check fails for any column with neither; the Beacon's own column is skipped at y 0 |

- The world must not be on **Peaceful** (refusal message `botaniamisc.peacefulNoob`).
- **Any dimension.** Nothing in the ritual or the fight checks the dimension or biome: the same altar summons the Guardian in the Nether, the End or any modded dimension with room for the arena. The Lexicon and the pack's quests only show the Overworld, and the pack's 1 % LootJS `soul_star` roll is Overworld-only (`anyDimension('minecraft:overworld')`), so that one roll would not fire elsewhere. The Guardian cannot leave the dimension it is summoned in (`canChangeDimensions` returns false).
- Wrong or missing pylons → `botaniamisc.needsCatalysts` (*"…Perhaps your configuration of catalyst pylons is off."*); an obstructed arena or a gap in the floor → `botaniamisc.badArena` (*"…the ritual grounds might be improper…check for obstructions in the nearby area or large gaps in the floor."*) with red particles on the bad blocks.
- The altar also needs **no other Gaia Guardian** within the ±15-block arena box.
- **Code caveat:** the altar multiblock is **display-only** (registered to Patchouli as `botania:gaia_ritual`). `GaiaGuardianEntity.spawn` checks that the clicked block is a `BeaconBlockEntity`, the four Gaia Pylons at the exact offsets, the arena shape, the difficulty and that no Guardian is nearby; it does **not** check the beacon-base pad or whether the Beacon is switched on. The pad is the Lexicon and quest build, not a spawn condition.
- **Start it:** hold **1 Terrasteel Ingot** and **sneak-right-click the Beacon**. Sneaking matters: a plain right-click opens the Beacon's GUI, which swallows the click; while sneaking the block use is skipped and the ingot's `useOn` runs.
- **Ritual of Gaia II:** sneak-right-click with a **Gaia Spirit Ingot** instead — 4 Gaia Spirits around 1 Terrasteel Ingot (` S ` / `SIS` / ` S `, `S` = `botania:life_essence`, `I` = Terrasteel Ingot) → 1. Its Lexicon page unlocks after the first normal kill.

#### Gaia Guardian drops

The Guardian rolls its loot table **once for every real player who damaged it**, and drops each roll at that player: `dropFromLootTable` loops `playersWhoAttacked`, spoofs that player as the killer and moves the drop to the player's position. Every pool is conditioned on `botania:killed_by_player` (a real player as attacker). The player who lands the killing blow gets the higher Gaia Spirit count (`botania:true_guardian_killer`). If it dies while its death loop is running (`mobSpawnTicks > 0`), `getDefaultLootTable` returns `BuiltInLootTables.EMPTY` — no loot.

**Ritual of Gaia (normal) — `botania:gaia_guardian`:**

| Drop | Count | Chance / notes |
|---|---|---|
| **Gaia Spirit** (`botania:life_essence`) | **6**; **8** for the killing blow | Always — 1 roll, `set_count` 6, then a `true_guardian_killer` `set_count` 8 |
| **Scathed Music Disc** (`botania:record_gaia_1`, *Kain Vinosec – Endure Emptiness*) | 1 | 20 % chance |

**Ritual of Gaia II (hard) — `botania:gaia_guardian_2`:**

| Drop | Count | Chance / notes |
|---|---|---|
| **Gaia Spirit** (`botania:life_essence`) | **10**; **16** for the killing blow | Always — `set_count` 10, `true_guardian_killer` `set_count` 16 |
| **Blacker Lotus** (`botania:blacker_lotus`) or **Black Lotus** (`botania:black_lotus`) | 1 · 1–3 | 50 % chance of the pool (`botania:gaia_guardian/lotuses`), then weight **3** (quality **1**) vs weight **7** |
| **Ancient Will** — one of **Will of Ahrim / Dharok / Guthan / Torag / Verac / Karil** (`botania:ancient_will_*`) | 1 | Always — 1 roll, six entries of equal weight |
| **Overgrowth Seed** (`botania:overgrowth_seed`) | 1–3 | 25 % chance |
| **Manasteel Ingot** (`botania:manasteel_ingot`) | 16–27 | 90 % (from `botania:gaia_guardian/materials`) |
| **Mana Pearl** (`botania:mana_pearl`) | 8–13 | 70 % (from `materials`) |
| **Mana Diamond** (`botania:mana_diamond`) | 4–6 | 50 % (from `materials`) |
| **Runes** — any of the 16 `botania:rune_*` (water, fire, earth, air, spring, summer, autumn, winter, mana, lust, gluttony, greed, sloth, wrath, envy, pride) | 2–4 per roll | 1–6 rolls (`botania:gaia_guardian/runes`); each roll picks one rune uniformly, so a rune may repeat |
| **The Pinkinator** (`botania:pinkinator`) | 1 | 20 % chance |
| **Scathed Music Disc** (`botania:record_gaia_2`, *Kain Vinosec – Fight For Quiescence*), `minecraft:music_disc_13` or `minecraft:music_disc_wait` | 1 | 44 % chance, then weight **14** / **15** / **15** |
| **Dice of Fate** (`botania:dice`, `bind_uuid`) | 1 | Needs `botania:enable_relics`; the pack has `relics = true` in `config/botania-common.toml`, so it rolls |

- **Experience:** **825** (`xpReward = 825` in the entity constructor).
- **Pack-added drops (LootJS, `kubejs/server_scripts/lootjs/lootjs_add.js`):** the pack's generic modifiers match by category and dimension, not by mob name, so the same ones added to other monsters and Overworld entities should apply here — **My inference** from `botania:doppleganger` being `MobCategory.MONSTER` in the Overworld, not tested in a running fight: the three coins on a player kill (`kubejs:apotheotic_coin` **0.25 %**, `kubejs:infused_coin` **0.025 %**, `kubejs:ascended_coin` **0.0001 %**) and **1 %** `bosses_of_mass_destruction:soul_star` for any Overworld entity.

**Luck effect:** the normal table has **no `quality`** on any entry and **no `bonus_rolls`** on any pool — **luck has no effect** on Ritual of Gaia loot. In the hard table, the only non-zero `quality` is **`quality: 1` on Blacker Lotus** (inside the `lotuses` sub-table): vanilla computes the entry weight as `max(floor(weight + quality × luck), 0)`, so luck 0 gives Blacker Lotus weight 3 of 10 (**30 %**), luck +1 gives 4 of 11 (**36.4 %**) and luck +2 gives 5 of 12 (**41.7 %**) — higher luck raises the Blacker Lotus share, and negative luck lowers it; Black Lotus keeps weight 7. Every other entry in both tables has quality 0, and no pool has `bonus_rolls`, so luck changes nothing else and adds no rolls. The pack's LootJS additions use `randomChance` and do not read the luck attribute.

> [!info] Sourced
> **Botania 1.20.1-456-FORGE** (`Botania-1.20.1-456-FORGE.jar`, CFR decompile checked against the `release-1.20.1-456` source): `GaiaGuardianEntity` — `PYLON_LOCATIONS` (±4, +1, ±4), `ARENA_RANGE = 12.0f`, `ARENA_HEIGHT = 5`, `spawn` (the checks, `stack.shrink(1)`, spawn at y + 3, `setInvulTime(160)`, `healthMultiplier`, hard-mode `Attributes.ARMOR` 15), `checkPylons`, `checkArena` (`gaia_break_blacklist`), `clearPotions`, `dropFromLootTable` / `trueKiller`, `getDefaultLootTable` (`BuiltInLootTables.EMPTY` while `mobSpawnTicks > 0`), `xpReward = 825`, `canChangeDimensions` false; `BotaniaEntities` (`DOPPLEGANGER` is `MobCategory.MONSTER`, speed 0.4, health 320, knockback resistance 1.0); `ManaResourceItem.useOn`; `RealPlayerCondition`, `TrueGuardianKiller`, `EnableRelics`; loot tables `data/botania/loot_tables/gaia_guardian.json`, `gaia_guardian_2.json`, `gaia_guardian/{lotuses,materials,runes}.json`; recipes `gaia_pylon.json` (removed in this pack), `gaia_ingot.json`, `mana_pylon.json`, `natura_pylon.json`, `terra_plate.json`, `terra_plate/terrasteel_ingot.json`, `elven_trade/{pixie_dust,elementium,dragonstone,lexicon_elven}.json`, `mana_infusion/{manasteel,mana_pearl,mana_diamond}.json`; tags `terra_plate_base.json` (livingrock, shimmerrock) and `gaia_break_blacklist.json`; lexicon entries `alfhomancy/gaia_ritual.json`, `gaia_ritual_hardmode.json`, `basics/terrasteel.json`, `devices/pylon.json`, `alfhomancy/elf_resources.json`; lang strings `botania.page.gaiaRitual*` and `botaniamisc.{needsCatalysts,badArena,peacefulNoob}`.
> **MythicBotany 1.20.1-4.0.4** (`MythicBotany-1.20.1-4.0.4.jar`): `config/mythicbotany.json5` (`replaceGaiaRecipe: true`); `mythicbotany/RecipeRemover` (removes `botania:gaia_pylon`; called from `MythicBotany`); recipes `mythicbotany:gaia_pylon`, `mythicbotany:alfsteel_pylon`, `mythicbotany_infusion/alfsteel_ingot.json`; `alfsteel_ingot_decompress.json` and `alfsteel_nugget_compress.json`.
> **Botanical Extra Machinery 1.3.0.7** (`botanicalextramachinery-1.3.0.7.jar` and the pack's override): `data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json` in the jar (150,000 mana) and at the same path under `kubejs/data/` in the pack (**1,500,000 mana**) — a `botania:terra_plate` recipe.
> **Pack files (0.0.53.3 instance, read 27 Dec 2026):** `config/botania-common.toml` (`relics = true`); `config/mythicbotany.json5`; `kubejs/data/botanicalextramachinery/recipes/terra_plate/alfsteel_ingot.json`; `kubejs/server_scripts/recipe_change/remove_recipes.js` (`mythicbotany:mana_infuser`, `botanicalmachinery:mechanical_mana_infuser`, `botanicalextramachinery:*_mana_infuser` in `removeRecipebyOutput`); `kubejs/server_scripts/lootjs/lootjs_add.js`; `config/ftbquests/quests/chapters/botania.snbt` — quest 58 *Fighting the Guardian of Gaia* (tasks: 4 Gaia Pylons + Beacon; depends on quest 77, whose task is an Alfsteel Ingot), quest 59 *Gaia Structure* (pictures `kubejs/assets/kubejs/textures/block/screen/botania_gaiaritual1.png` and `…2.png`), quest 62 *Gaia Spirits*, quest 63 *Fighting the Guardian of Gaia 2.0*; text in `kubejs/assets/ftbquestlocalizer/lang/en_us.json`.
> **Vanilla 1.20.1** (Prism libraries: `client-1.20.1-20230612.114412-srg.jar`, Forge `1.20.1-47.4.29-client.jar`): `BeaconBlock.use`; the Forge-patched `MultiPlayerGameMode.useItemOn` (sneaking skips the block use, so the item's `useOn` runs); `BeaconBlockEntity` (effect duration `(9 + level × 2) × 20` ticks, applied every 80 ticks); `LootPoolSingletonContainer$EntryBase.getWeight` = `max(floor(weight + quality × luck), 0)`; `data/minecraft/recipes/beacon.json` and `data/minecraft/tags/blocks/beacon_base_blocks.json` from the InventivetalentDev/minecraft-assets 1.20.1 mirror. Botania's other systems are in [[Mana spending tools]], [[Mana generation]] and [[Elven Gateway Core]].

### Wither (vanilla, any world)

| Fact | Value |
|---|---|
| Entity | `minecraft:wither` |
| How to spawn | Build the usual T — 4 soul sand / soul soil blocks with **3 wither skeleton skulls** on top. Not tied to a world: it can be built in the Overworld, Nether or End |
| This pack | **Wither Plus** is on: `enhanceAll = true`, max health **1,200**, attack **24**, three stages at 50 % and 20 % health, skill set — `soulPyre`, `skullMeteor`, `soulChains`, `shadeDash`, `boneSpires`, `blackSun`, `maelstrom`, `deathSentence`, `hydraFury`, `styxTide`, `boneCrown` — with its own `[skills]` toggles. `enhancedLootTable` stays `minecraft:entities/wither` |
| Reward | Vanilla **Nether Star** and 50 XP (the vanilla loot table is empty — the star is code). LootJS replaces Mystical Agradditions' Insanium Essence drop with a **2 %** chance of 1 |
| Extra | Wither Plus also adds an **Inferno Wither Skeleton Skull** (`witherplus:special_wither_skeleton_skull`), crafted from 8 magma blocks round a wither skeleton skull; `requireSpecialSkull = false`, so it is not needed to summon the Warden — the enhanced Wither forms from the normal recipe |

---

## Nether

Four boss-bar fights.

### Ignis

| Fact | Value |
|---|---|
| Entity | `cataclysm:ignis` |
| World / place | [[Nether]] — the **Burning Arena** (`cataclysm:burning_arena`), `minecraft:nether_wastes` only, `start_height` Y 0, spacing 80, separation 50 |
| Base stats | Health **450**, attack 14, armour 10, speed 0.33, knockback resistance 1.0 |
| In this pack | Health 450 × 1.5 = **675**, attack 14 × 1.2 = **16.8** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | The **Altar of Fire** (`cataclysm:altar_of_fire`, one block in `burning_arena2.nbt` at `[42, 44, 4]`) is a one-slot container. Put **Burning Ashes** (`cataclysm:burning_ashes`) in it: **121 ticks** (~6 s) later Ignis spawns 3 blocks above the altar, the slot empties, a 7 × 7 × 4 volume around it is cleared, and the basalt in a 33 × 33 × 10 box around it breaks |
| Making Burning Ashes | 2 × 2 of **Dying Ember** (shapeless-in-shape: `## / ##`), or a straight drop: an **Ignited Revenant** always drops 1 Burning Ashes; an **Ignited Berserker** drops 0–2 Dying Embers |
| Reward | **3 Ignitium Ingot**; music disc `cataclysm:music_disc_ignis` at 10 % (+10 %/Looting) |
| Advancement | **The Extinguished Fire** (`kill_ignis`) — *"Summon and Defeat the Ignis"* |
| Re-fight | No respawner: the altar stays, so put in another Burning Ashes |

### Netherite Monstrosity

| Fact | Value |
|---|---|
| Entity | `cataclysm:netherite_monstrosity` |
| World / place | [[Nether]] — the **Soul Forge** (`cataclysm:soul_black_smith`), crimson forest, nether wastes, soul sand valley and warped forest; `start_height` Y 64, jigsaw size 8, spacing 60, separation 50. The find advancement calls it *"Find the Soul Forge"* |
| Base stats | Health **600**, attack 25, armour 12, toughness 5, speed 0.25, knockback resistance 1.0 |
| In this pack | Health 600 × 1.5 = **900**, attack 25 × 1.2 = **30** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | The `cataclysm:monstrosity` mob template (`monstrosity.nbt`, health 600, `is_Awaken: 0`) is placed dormant in the forge. It **wakes when it takes damage**, or when it has a living target within ~16 blocks it can see (`distanceToSqr < 255`). Once awake it sets its home position and fights |
| Reward | **Infernal Forge**, **Monstrous Horn**, **16–24 Lava Power Cells**; music disc `cataclysm:music_disc_netherite_monstrosity` at 10 % (+10 %/Looting) |
| Advancement | **The Broken Nether's Warmachine** (`kill_monstrosity`) |
| Re-fight | Boss Respawner holding a **Monstrous Eye** — right-click with the eye, then be within 9 blocks |

### Nether Gauntlet (Bosses of Mass Destruction)

| Fact | Value |
|---|---|
| Entity | `bosses_of_mass_destruction:gauntlet` |
| World / place | [[Nether]] — the **Gauntlet Arena** (`bosses_of_mass_destruction:gauntlet_arena`), any `#minecraft:is_nether` biome, `start_height` Y 15, spacing 32, separation 16 |
| Stats (pack config) | Health **250**, armour 8, attack 16, **1,000 XP**, idle healing 0.5/tick |
| How to spawn | The arena's sealed chamber is built from `sealed_blackstone` around **five Ancient Carved Blackstone** blocks (`bosses_of_mass_destruction:gauntlet_blackstone`) — the centre and its four neighbours at `y = 4`. **Break a carved block**: when it touches another carved block the **Gauntlet spawns** there and a 3 × 3 × 6 volume around it clears over the next 10–30 ticks |
| Reward | On death (50 ticks): explosion, then **ancient debris** in five spokes with a netherrack trail, **a chest** at the death spot with `chests/gauntlet` = **1 Blazing Eye**, and the 1,000 XP. (Config `spawnAncientDebrisOnDeath: true`) |
| Re-fight | Use **Brimstone Nectar** (netherite scrap + dragon's breath + ghast tear) inside the arena: 30 ticks later the structure is repaired and the carved blocks are back |
| Advancement | **Through the Gauntlet** (`nether/gauntlet_defeat`) |

### Gor'Makh, the Ash Gnawer (Void Lords)

| Fact | Value |
|---|---|
| Entity | `void_lords:gormakh` |
| World / place | [[Nether]] — any lava |
| Stats (pack config) | Health **5,000** × 2.0 = **10,000** (**My inference**)); it **revives once** as an enraged phase two with the same health. Head hits ×1.0, armoured body ×0.3 (×0.5 enraged), max 200 per hit, leash 120, +75 % health per extra player |
| How to spawn | Drop the **Eye of the Drowned God** (Ul-Thaar's drop) as an item into **lava in the Nether**. It must float in the lava for **60 ticks** (3 s); at 30 ticks the message *"The eye sinks into the lava... the ground begins to tremble."* plays, and at 60 Gor'Makh is summoned. In any other dimension the eye answers *"The eye does not stir here. It must be cast into the lava of the Nether."*; with a Gor'Makh within 300 blocks, *"Gor'Makh is already awake."* |
| Weapons that hurt it | Only the **Whirlpool Blade** and **Deluge Staff** (`onlySpecialWeapons = true`) — both crafted from the Eye of the Drowned God |
| Reward | **1 Fang of Gor'Makh** (`void_lords:gormakh_fang`), the metal for the Dragonbane and Prism Staff |

---

## The End

Five boss-bar fights.

### Ender Guardian

| Fact | Value |
|---|---|
| Entity | `cataclysm:ender_guardian` |
| World / place | [[The End]] — the **Ruined Citadel** (`cataclysm:ruined_citadel`), `minecraft:end_highlands` or `minecraft:end_midlands` only, `start_height` Y 0, spacing 50, separation 25, and excluded from chunks holding an End City |
| Base stats | Health **333**, attack 16, armour 20, speed 0.27, follow range 50, knockback resistance 1.0 |
| In this pack | Health 333 × 1.5 = **499.5**, attack 16 × 1.2 = **19.2** (**My inference**) — `health_multiplier = 1.5`, `attack_multiplier = 1.2` |
| How to spawn | The **Altar of Void** (`cataclysm:altar_of_void`, one block in `ruined_citadel5.nbt`, `[19, 30, 16]`) spawns the Ender Guardian **when a player comes within 6 blocks** of it (not on Peaceful), then removes itself |
| Reward | **Gauntlet of Guard**; music disc `cataclysm:music_disc_ender_guardian` at 10 % (+10 %/Looting) |
| Advancement | **Wasn't that a Shulker?** (`kill_ender_guardian`, hidden, challenge) |
| Re-fight | No respawner and no altar left — one per citadel |
| Mini-boss on the way | The **Ender Golem** drops a **Void Core**, and the pack's LootJS adds **4 Enderite Ingots** to its loot |

### Obsidilith (Bosses of Mass Destruction)

| Fact | Value |
|---|---|
| Entity | `bosses_of_mass_destruction:obsidilith` |
| World / place | [[The End]] — the **Obsidian arena** (`bosses_of_mass_destruction:obsidilith_arena`), End biomes (`end_highlands`, `end_midlands`, `small_end_islands`, `end_barrens`), `start_height` Y **90**, spacing 64, separation 32 |
| Stats (pack config) | Health **300**, armour 14, attack 16, **1,000 XP**, `spawnPillarOnDeath: true` |
| How to spawn | The arena's centre holds one **Obsidian Altar** (`bosses_of_mass_destruction:obsidilith_end_frame`, at `[16, 46, 16]` in `base.nbt`). **Use an Eye of Ender on it** (the code hooks `EndPortalFrameBlock`'s eye placement): the eye sets into the altar, one Eye of Ender is consumed, and **100 ticks** (5 s) later the altar is removed and the **Obsidilith spawns** in its place |
| Reward | On death: pillars rise, and **75 ticks** later a **Shulker Box** appears 16 blocks above the death spot with loot table `chests/obsidilith` = **1 Obsidian Heart** + **1 roll of `minecraft:chests/end_city_treasure`** + **64 purpur block** + **64 obsidian**; plus the 1,000 XP |
| Advancement | **Obsidian Obliterator** (`end/obsidilith_defeat`) |
| Re-fight | Brimstone Nectar repairs the arena, which restores the altar |

### Nyx'Arrath, the Star Eater (Void Lords)

| Fact | Value |
|---|---|
| Entity | `void_lords:nyx_arrath` (`AbyssDragonEntity`) |
| World / place | [[The End]] — the central island and the exit portal |
| Stats (pack config) | Phase 1 **8,500** health total, split evenly between the four elements, × 2.0 = **17,000**; phase 2 (Prismatic) **7,000** × 2.0 = **14,000** (**My inference**)); head hits ×2.0, body ×0.8, wings ×0.5, max 150 per hit, dragon damage ×2.0, leash 300 |
| How to spawn | 1. Craft the **four Elemental Crystals** — Earth (`earth_core`), Fire (`ember_core`), Water (`tide_pearl`), Wind (`storm_feather`); each is 7 glass + 1 Eye of Ender + its core (`GGG / GEG / GOG`). 2. **Right-click obsidian or bedrock** with each crystal (the block above must be air) **within 8 blocks of the End exit portal** — the mod counts crystals in the box −8…8 around 0,0. 3. **Bring the Ender Dragon back** (place four End Crystals on the portal frame). When the new dragon joins the world, the ritual sees all four elements present (it also accepts crystals that were consumed within the last 200 ticks), plays a ~7.5 s intro (150 ticks), and **Nyx'Arrath spawns in place of the dragon and devours it** |
| Where the cores come from | Drop chances in `RitualHandler.onDrops`, scaled by `nyx.world.essenceDropMultiplier` (1.0 in this pack): **Storm Feather** from a Phantom — 35 % in a thunderstorm, 12 % otherwise; **Tide Pearl** from a Drowned — 6 %; **Earth Core** from a Ravager — 50 %; **Ember Core** from a Blaze — 8 %. The pack's tooltips say the same four sources |
| Weapons that hurt it | Only the **Dragonbane** and **Prism Staff** (`onlySpecialWeapons = true`), both crafted from the Fang of Gor'Makh and the four cores |
| Reward | **1 Nyx Core** (`void_lords:nyx_core`), handed to the nearest player rather than dropped on the ground. Defeating it is also what allows the Mysterious Stranger to appear and the Ancient City chain to start |

### Chaos Guardian (Draconic Evolution)

| Fact | Value |
|---|---|
| Entity | `draconicevolution:draconic_guardian` |
| World / place | [[The End]] — a **Chaos Island**. The `draconicevolution:chaos_island` feature is added to `#minecraft:is_end` biomes; the instance has no DE config, so the mod defaults apply: **enabled**, islands on a **10,000-block grid**, island radius **160**, Chaos Crystal at **Y 80**, and the island carved as end stone/obsidian with infused obsidian and draconium ore |
| Stats (DE defaults) | Guardian health **1,000**, guardian shield **16,000**, each **Guardian Crystal** shield **512**; the guardian recharges its shield while any Guardian Crystal is alive |
| How to spawn | The island seeds a **Chaos Crystal** block at its centre and a `GuardianFightManager`. A player coming **within 15 blocks** of the crystal (distance² ≤ 225, checked every 20 ticks) starts the fight: ~70 ticks of warning, then **14 obelisks and Guardian Crystals** rise in a 90-block ring at Y + 40 (one every 15 ticks), then the **Chaos Guardian spawns** 80 blocks above the crystal |
| Reward | On death, **24,000 XP** — the code pays it out in 8 % slices from death tick 155 and a final 20 % at tick 200. The Chaos Crystal then drops **5 Chaos Shards** (`chaosDropCount` default 5) when mined, and the island's draconium ore is free to mine |
| Re-fight | The island's Chaos Crystal re-forms as long as the guardian is not flagged defeated; Draconic Evolution also ships an admin command, `CommandRespawnGuardian` |

### Ender Dragon (vanilla, enhanced by Ender Dragon Plus)

| Fact | Value |
|---|---|
| Entity | `minecraft:ender_dragon` |
| World / place | [[The End]] — present on the first entry; the fight is the vanilla `EndDragonFight` |
| How to spawn | First arrival, or place **4 End Crystals** on the exit portal frame to respawn it |
| This pack | Ender Dragon Plus is on for **every** dragon (`requireSpecialSummon = false`): max health **1,000**, attack **20**, stage changes at 50 % and 25 % health, and its own skill list — `voidBreath`, `meteor`, `riftDash`, `blackHole`, `scaleBarrage`, `finalNova`, `voidRupture`, `wingBlades`, `enderStorm`, `ringWaves`, `voidLances`, `cataclysmDive` — all enabled in `config/enderdragonplus-common.toml`. Its item loot table stays the vanilla (empty) one |
| Reward | The **Dragon Egg** on the first kill and **12,000 XP** (500 XP on later kills), from the vanilla dragon code. LootJS adds **10 % 8 enchanted golden apples**, **10 % 16 dragon's breath** and **1 % 2 draconium blocks** |

---

## Twilight Forest

Eight boss-bar fights, all in the [[Twilight Forest]] dimension. Every one of them is rewritten by **Twilight Boss Plus** in this pack: each gains phases at 60 % and 30 % health with its own skills, and its health is multiplied (see the table at the top). The portal only forms in the Overworld.

The bosses double as the dimension's progression ladder: each defeat unlocks the item or resistance that lets you into the next area.

### Naga

| Fact | Value |
|---|---|
| Entity | `twilightforest:naga` |
| Place | The **Naga Courtyard**, in the Twilight Forest |
| Base stats | Health **120**, attack 5, speed 0.5, follow range 80, knockback resistance 0.25 → ×2.0 = **240** in this pack (**My inference**) |
| How to spawn | A **Naga Boss Spawner** (`twilightforest:naga_boss_spawner`) in the courtyard spawns it once when a player comes within **50 blocks** (nothing happens on Peaceful) and then removes itself — walk in |
| Reward | **6–11 Naga Scale**, **Naga Trophy** |
| What it unlocks | *"Slay the Naga in its forest courtyard and obtain a Naga Scale to overcome the barrier magic surrounding the Lich's tower"* (`advancement.twilightforest.kill_naga.desc`) |
| Re-fight | **None in that courtyard** — the spawner block is consumed by the first spawn, so a killed Naga does not respawn; another Naga Courtyard has its own spawner. A fresh Naga can be spawned with a **Naga Spawn Egg** from the Mob Swab loop in [[Spawn eggs]], but it is a plain Naga with no courtyard home point, so it does not count for the Reviving Ancient Buildings courtyard win |

### Lich

| Fact | Value |
|---|---|
| Entity | `twilightforest:lich` |
| Place | The top of the **Lich Tower** |
| Base stats | Health **100**, attack 3, speed 0.45 → ×3.0 = **300** in this pack (**My inference**) |
| How to spawn | Generated at the top of the tower. The tower is surrounded by barrier magic until you hold a Naga Scale |
| Reward | **Twilight Scepter**, **Zombie Scepter**, **Fortification Scepter**; **2–4 rolls each** of enchanted golden sword, helmet, chestplate, leggings and boots (enchant-with-levels); **1–4 Ender Pearls**; **5–9 Bones**; **Lich Trophy**. The fourth scepter, the **Lifedrain Scepter**, is removed from all loot by this pack (`remove_loot.js`) |
| What it unlocks | *"…retrieve a scepter to clear poisonous mosquitoes from the Swamp, see through blinding darkness of the Dark Forest's curse, and resist the Snowy Forest's chill"* (`kill_lich`) |

### Minoshroom

| Fact | Value |
|---|---|
| Entity | `twilightforest:minoshroom` |
| Place | The **Labyrinth** (minotaur maze) beneath the Hedge Maze |
| Base stats | Health **120** (the Minotaur base) → ×3.0 = **360** (**My inference**) |
| How to spawn | Found in the maze; no item needed |
| Reward | **2–5 Meef Stroganoff**, **Diamond Minotaur Axe**, **Minoshroom Trophy** |
| What it unlocks | Eating the **Meef Stroganoff** completes *Mighty Stroganoff*: *"Eat the Meef Stroganoff to acclimatize your body to the dangerous heat of the Fire Swamp"* |

### Hydra

| Fact | Value |
|---|---|
| Entity | `twilightforest:hydra` |
| Place | The **Hydra Lair** in the Fire Swamp |
| Base stats | Health **360**, speed 0.28 → ×3.0 = **1,080** (**My inference**) |
| How to spawn | Found in its lair once the Fire Swamp is survivable |
| Reward | **5–35 Hydra Chop**, **7–10 Fiery Blood**, **Hydra Trophy** |
| What it unlocks | *Hydra Slayer* — *"Defeat the mighty Hydra and empower yourself"* |

### Knight Phantom

| Fact | Value |
|---|---|
| Entity | `twilightforest:knight_phantom` — a squad of **four** knights |
| Place | The **Goblin Knight Stronghold** boss room |
| Base stats | Health **35 each**, attack 1 → ×3.0 = **105 each** in this pack (**My inference**) |
| How to spawn | The four knights are in the stronghold's boss room when it generates |
| Reward | Its loot table (`knight_phantom.json`) is **empty** — the knights drop nothing. The payoff is the room's chest (`chests/stronghold_boss`: knightmetal sword, pickaxe and axe and more) and the progression |
| What it unlocks | *Carminite Acclimation* — *"Settle the restless phantoms in the knight's tomb and the carminite tower's devices will obey you"* |

### Ur-Ghast

| Fact | Value |
|---|---|
| Entity | `twilightforest:ur_ghast` |
| Place | The **Dark Tower** |
| Base stats | Health **250**, follow range 128, knockback resistance 1.0 → ×2.4 = **600** (**My inference**) |
| How to spawn | Not standing in the tower: the Ur-Ghast is pulled out of the sky by the **Ghast Trap** block. *"Slay the Carminite Ghastlings around a Ghast Trap and activate to wrench the Ur-Ghast from the sky!"* (`ghast_trap` advancement) |
| Reward | **Carminite** (4 rolls of 1–3), **Fiery Tears** (2 rolls of 1–5), **Ur-Ghast Trophy** |
| What it unlocks | Touching the Fiery Tears completes *Tears of Fire* |

### Alpha Yeti

| Fact | Value |
|---|---|
| Entity | `twilightforest:alpha_yeti` |
| Place | The **Yeti Cave** |
| Base stats | Health **200**, attack 1, speed 0.38, follow range 40, knockback resistance 0.5 → ×2.6 = **520** (**My inference**) |
| How to spawn | Found in the cave when it generates |
| Reward | **6 Alpha Yeti Fur**, **6 Ice Bomb**, **Alpha Yeti Trophy** |
| What it unlocks | *Alpha Fur* — *"Line your garments with the soft fur from the Alpha Yeti, keeping you safe from the Glacier's cold"* |

### Snow Queen

| Fact | Value |
|---|---|
| Entity | `twilightforest:snow_queen` |
| Place | The **Aurora Palace** atop the Glacier |
| Base stats | Health **200**, attack 7, speed 0.23, follow range 40, knockback resistance 0.75 → ×2.6 = **520** (**My inference**) |
| How to spawn | Found at the top of the palace, reachable once the Glacier's cold is survivable |
| Reward | **Triple Bow**, **Seeker Bow**, **Packed Ice** (1–4 rolls of 7), **Snowballs** (2–5 rolls of 16), **Snow Queen Trophy** |
| What it unlocks | *Clear Skies* — *"Defeat the Snow Queen atop the Aurora Palace"* |

> [!info] Sourced — Twilight Forest
> Base healths and attack values: `twilightforest.entity.boss.{Naga,Lich,Minoshroom,Hydra,KnightPhantom,UrGhast,AlphaYeti,SnowQueen}` `registerAttributes` bytecode in `twilightforest-1.20.1-4.3.2508-universal.jar` (read with `javap`). Loot: `data/twilightforest/loot_tables/entities/*.json` in the same jar (`knight_phantom.json` has no pools). Placement and unlock text: `data/twilightforest/advancements/progress_*.json`, `kill_*.json` and `ghast_trap.json`, with the strings from `assets/twilightforest/lang/en_us.json`. The Lifedrain Scepter removal is `kubejs/server_scripts/lootjs/remove_loot.js`. Multipliers and phases: `config/twilightbossplus/*.toml` in the 0.0.53.3 instance. Portal rule: `config/twilightforest-common.toml`. Naga spawner: `CourtyardMain` places `TFBlocks.NAGA_BOSS_SPAWNER`; `twilightforest.block.entity.spawner.{BossSpawnerBlockEntity,NagaSpawnerBlockEntity}` (`tick`: `spawnedBoss`, 50-block `anyPlayerInRange`, Peaceful check, then `destroyBlock(pos, false)`; `getRange` 50); `twilightforest.entity.EnforcedHomePoint` and `twilightforest.entity.boss.Naga` (`getHomeRadius` 40, `isMobWithinHomeArea`). Naga swab route: `mob_grinding_utils-1.20.1-1.1.0.jar` `ItemMobSwab`, `ChickenFuseEvent`, `data/mob_grinding_utils/tags/entity_types/no_swab.json` and `twilightforest.init.TFEntities` (Forge spawn eggs) — see [[Sources#Spawn eggs]]. Courtyard victory check: `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` `CourtEvents.nagaDefeated` (needs a home point inside a `twilightforest:naga_courtyard` piece), `CourtProgress`, `NicheBlockEntity`.

---

## Worlds with no boss-bar fight

| World | What is there |
|---|---|
| [[The Outer End]] | The Outer End 1.0.13 adds hostile mobs — Entombed, Himmelite, Purpur Golem, Sinker, Stalker, Spectrafly, Chorus Squid — and **no boss bar** of its own. The **Ender Dragon** above is the vanilla End dragon, not this dimension |
| [[Hunting Dimension]] | Hostile mobs only; no boss |
| [[Mining Dimension]] | No mobs, no boss |

> [!info] Sourced
> `TheOuterEnd-1.0.13.jar` has no `ServerBossEvent` user; its `assets/outer_end/lang/en_us.json` lists the seven mobs named here. The Hunting and Mining dimensions' notes in [[Mineable blocks]] already record what each world is for.

---

## Void Lords — the chain

Void Lords' four bosses and its Ancient City are strung together by items, and the pack's `onlySpecialWeapons` rule means each boss needs the previous boss's weapon. In this pack the chain is **broken at the first step** (the Warden's cathedral does not generate).

| Step | Boss | Where | Needs | Gives |
|---|---|---|---|---|
| 1 | **Warden of the Void** | Void Cathedral — **not generated in this pack** | cartographer's cult map (never offered with no cathedral) | **Warden's Heart** → Tide Staff, Abyss Harpoon |
| 2 | **Ul-Thaar** | Overworld ocean | Abyss Altar + Abyss Heart (Ancient Eyes from Elder Guardians) + goat horn; **Tide Staff / Abyss Harpoon** to hurt it | **Eye of the Drowned God** → Whirlpool Blade, Deluge Staff |
| 3 | **Gor'Makh** | Nether lava | Eye of the Drowned God dropped in lava; **Whirlpool Blade / Deluge Staff** | **Fang of Gor'Makh** → Dragonbane, Prism Staff |
| 4 | **Nyx'Arrath** | The End exit portal | four Elemental Crystals (cores from Phantom, Drowned, Ravager, Blaze) + a respawned Ender Dragon; **Dragonbane / Prism Staff** | **Nyx Core** → wakes the Ancient Golem |
| 5 | **Ancient Golem** | Void Lords Ancient City | Nyx Core on the sleeping golem | purified city, neutral robots, Ancient Anvil + stamps |

> [!info] Sourced
> All from `void_lords-1.1.3.jar` (`data/void_lords/recipes/*.json`, `data/void_lords/loot_tables/entities/*.json`, `assets/void_lords/lang/en_us.json`) and its CFR decompile: `ulthaar/event/ForgeEvents` (goat horn, Elder Guardian Ancient Eye drop), `ulthaar/block/AbyssAltarBlock`, `ulthaar/entity/RitualEntity`, `ulthaar/item/DrownedEyeItem`, `gormakh/entity/GorMakhEntity.summon`, `nyx/item/ElementalCrystalItem`, `nyx/event/RitualHandler`, `golem/AncientGolemEntity`, `golem/GolemRegistry.onNyxDefeated`, `cathedral/CathedralManager`, `stranger/StrangerEvents`, `BossScaling`. Pack settings: `config/void_lords-common.toml`.

---

## Mini-bosses and other named elites

Not boss-bar fights, but the named Cataclysm mobs and the two vanilla guardians worth knowing, with what they drop.

| Mob | Where | Drops |
|---|---|---|
| **Amethyst Crab** (`cataclysm:amethyst_crab`) | Amethyst Nest, lush caves Y −10…10 | 4–10 Amethyst Crab Meat, 3–5 Amethyst Crab Shell |
| **Kobolediator** | Cursed Pyramid / desert structures (starts asleep) | Kobolediator Skull, 3–5 Koboleton Bone, 1–3 Ancient Metal Ingot |
| **Aptrgangr** | Frosted Prison | **Strange Key** (*"Can open the Door of Seal"*), 1–4 Bone, 1–4 Rotten Flesh, 2–4 Black Steel Nugget, 1–2 Black Steel Ingot |
| **Ender Golem** | Ruined Citadel | Void Core + **4 Enderite Ingot** (LootJS) |
| **The Prowler** | Ancient Factory | 5–9 Redstone, 5–7 Iron Ingot |
| **The Watcher** | Ancient Factory | 0–2 Redstone, 1–3 Iron Ingot |
| **Clawdian** | Acropolis | Chitin Claw, 5–8 Lacrima |
| **Cindaria / Hippocamtus** | Acropolis | 1–4 Lacrima each |
| **Coralssus / Coral Golem** | Ocean, after the Leviathan's defeat message | Coral Chunk / Crystallized Coral Fragments |
| **Deepling Warlock** | Ocean | **Athame** (used in the Abyssal Sacrifice) |
| **Wadjet** | Cursed Pyramid | 2–4 Ancient Metal Ingot |
| **Netherite Ministrosity** | Soul Forge | Netherite Effigy |
| **Modern Remnant / The Baby Leviathan** | From the Remnant's Skull / Abyssal Egg | Remnant's Skull / Abyssal Egg back |
| **Ignited Berserker / Ignited Revenant** | Burning Arena | 0–2 Dying Ember / 1 Burning Ashes (the Ignis summon items) |
| **Elite Draugr / Royal Draugr** | Frosted Prison | Bone, Rotten Flesh, Black Steel Nuggets; Black Steel Ingot on a player kill with a Looting roll |
| **Warden** (vanilla) | Deep Dark, Overworld | Sculk Catalyst (vanilla table); **50 % `kubejs:warden_heart`** (LootJS). With **Warden Plus**, right-click it with an **Ender Pearl** to convert it to the **Ender Warden** (health ×2, boss bar, new phases at 50 % / 25 %); an enhanced Warden also drops **5 % `bhc:blue_heart_canister`** and **0.5 % `compressium:netherite_1`** |
| **Elder Guardian** (vanilla) | Ocean Monument | Vanilla: 0–2 Prismarine Shard, Cod, Prismarine Crystals, a **Wet Sponge**, and a Tide Armor Trim template. Plus **1 `void_lords:ancient_eye`** on every kill (Void Lords code), the item the Abyss Heart needs |

> [!info] Sourced
> Cataclysm drops: `data/cataclysm/loot_tables/entities/*.json` in the Cataclysm jar; the Kobolediator/Aptrgangr/Ender Golem spawn pools: `data/cataclysm/worldgen/template_pool/**`. Warden and Elder Guardian vanilla tables: `data/minecraft/loot_tables/entities/{warden,elder_guardian}.json` in the vanilla `client-1.20.1-20230612.114412-extra.jar`. Warden Plus conversion: `config/wardenplus-common.toml` and its `hermes`/bytecode `WardenController`; enhanced-Warden drops: `kubejs/server_scripts/lootjs/lootjs_add.js` (`EntityEvents.death`, matched on the `wardenplus_variant` ForgeData tag). Elder Guardian Ancient Eye: `void_lords` `ulthaar/event/ForgeEvents.onDrops`.

## Repeat fights and other routes to the loot

- **Cataclysm Boss Respawners** — after the Harbinger, Netherite Monstrosity, Scylla or Ancient Remnant dies, a **Boss Respawner** block appears at its home spot holding that boss's eye; right-click it with a matching eye, then be within 9 blocks. Maledictus instead leaves a fresh Cursed Tombstone. A stick breaks either block without triggering it (pack script).
- **BOMD Brimstone Nectar** resets a boss's arena (crafted from netherite scrap, dragon's breath, ghast tear).
- **Mob Swab → Naga Spawn Egg** — a living Naga can be swabbed and its spawn egg obtained through the chicken-feed loop in [[Spawn eggs]]: Mob Grinding Utils' `no_swab` tag lists only the Wither and the Ender Dragon, and Twilight Forest registers a Forge spawn egg for the Naga. The egg spawns a fresh Naga with the normal loot table (**6–11 Naga Scale**, **Naga Trophy**), but with no courtyard home point: it is not the courtyard boss and the Reviving Ancient Buildings courtyard win ignores it, so the courtyard's sealed niches stay sealed. The courtyard Naga itself still does not respawn.
- **Hostile Neural Networks** has data models for these bosses in the pack: BOMD's four (`gauntlet`, `lich`, `obsidilith`, `void_blossom`), Cataclysm's `harbinger`, `maledictus`, `ancient_remnant`, `ender_golem`, Draconic Evolution's `draconic_guardian`, every Twilight Forest boss, and the vanilla `ender_dragon`, `wither` and `warden` — see [[Mob spawners]] and [[Experience farms]] for HNN itself.
- **Trophies** — the pack's Trophies quest chapter (`config/ftbquests/quests/chapters/trophies.snbt`) has a trophy task for 43 entities, including all the bosses above plus Mutant Monsters, Botania's Doppelganger and Pink Wither, Allthemodium's Piglich, the Warden, Elder Guardian and the Quest Ram.
- **Gateways** — [[Gateways]] has the boss-wave gates: the Twilight Forest ladder (all 8 in order), Cataclysm's `trials_of_ignis`, `trials_of_the_harbinger`, `trials_of_the_ancient_remnant`, and the More Gateways `cataclysm_ignis`, `cataclysm_ender` and `mutant_monsters_gate`.

> [!info] Sourced
> `kubejs/data/hostilenetworks/data_models/**` in the 0.0.53.3 instance; `config/ftbquests/quests/chapters/trophies.snbt`; `kubejs/data/gateways/gateways/*.json` (see [[Gateways]] for the wave tables); respawner code in `cataclysm` `Boss_Respawn_Spawner_Block`/`Boss_Respawn_Spawner_Block_Entity` and the `AfterDefeatBoss` methods of the four bosses; Maledictus: `Maledictus_Entity.AfterDefeatBoss` and `Cursed_tombstone_Entity`; `bosses_of_mass_destruction` `BrimstoneNectarItem`. Naga swab route: `mob_grinding_utils-1.20.1-1.1.0.jar` `ItemMobSwab`, `ChickenFuseEvent`, `data/mob_grinding_utils/tags/entity_types/no_swab.json`; `twilightforest-1.20.1-4.3.2508-universal.jar` `TFEntities` (Forge spawn eggs), `NagaSpawnerBlockEntity`; `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` `CourtEvents.nagaDefeated`, `NicheBlockEntity`.

## Limits of this note

> [!warning] Not observed in a running world
> Every spawn trigger, health figure, loot roll and config toggle here was read from the 0.0.53.3 jars, the instance's `config/` and `kubejs/`, and CFR decompiles of the jars on 23 and 27 Dec 2026. **None of it was tested in a running fight.** In particular: the exact moment each Void Lords boss's health multiplier is applied, the Twilight Boss Plus phase skills, and the boss abilities' damage are code readings, not measurements. Where the multiplied health is my arithmetic it says **My inference**.

Back to [[Bestiary]] · [[Home]] · [[Sources]]
