---
type: reference
title: Ancient Remnant
summary: "Cataclysm's Cursed Pyramid boss: stats, Necklace of the Desert, attacks and strategies."
keywords:
  - ancient remnant
  - cataclysm
  - cursed pyramid
  - necklace of the desert
  - boss
  - strats
mob_id: cataclysm:ancient_remnant
mod: L_Ender's Cataclysm
mod_version: "3.31"
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - hostile-mob
  - mod/cataclysm
  - boss
---

# Ancient Remnant

> [!abstract] In one line
> Cataclysm's Cursed Pyramid boss: stats, Necklace of the Desert, attacks and strategies.

The **Ancient Remnant** (`cataclysm:ancient_remnant`) is the undead dinosaur boss of L_Ender's Cataclysm's **Cursed Pyramid**. It is not a wandering mob: the pyramid's lower level spawns it **asleep**, and a **Necklace of the Desert** — brushed from the pyramid's suspicious sand — wakes it. In Project Infinity 0.1 its `cataclysm-common.toml` multipliers raise it to **675 health** (450 × 1.5) and **30 attack damage** (25 × 1.2).

It fights with a front bite, line stomps, a three-slam ground tail, a rear tail sweep, a sandstorm roar, a spiral of desert steles, and — once its rage meter fills — a block-breaking charge. **Arrows and tridents cannot hurt it except while it is in its charge-stun state.** At half health it enters a second phase: a damage-immune roar, then a slow regeneration and double stomps.

> [!info] Sourced — base stats, hitbox and the pack's multipliers
> Base attributes from the `Ancient_Remnant_Entity` attribute supplier (the mod reuses the method name `maledictus()`) in `L_Enders_Cataclysm-3.31.jar`: max health **450**, movement speed **0.33**, attack damage **25**, armor **12**, armor toughness **4**, knockback resistance **1.0** (100%), follow range **70**. `ModEntities.ANCIENT_REMNANT` registers it at size **4.35 × 5.0**, `fireImmune()`, tracking range **10** chunks. The mod wiki's infobox gives the same base numbers (450 health, 25 attack, 12 armor, 4 toughness, 100% knockback resistance).
>
> Pack config `config/cataclysm-common.toml`, `[mobs.ancient_remnant.combat_config]`: `health_multiplier = 1.5`, `attack_multiplier = 1.2`. The entity calls `setConfigattribute(healthMultiplier, attackMultiplier)`, which adds the difference as a flat modifier and refills health. **My inference (arithmetic):** 450 + (450 × 1.5 − 450) = **675 HP**, and 25 + (25 × 1.2 − 25) = **30 attack damage**.

## On this page

- [[#At a glance]]
- [[#Drops]]
- [[#The Cursed Pyramid]]
- [[#Strats]]
- [[#Pack notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Entity id | `cataclysm:ancient_remnant` |
| Behavior | **Hostile boss**; inert and invulnerable while asleep until awakened |
| Health | **675** (base 450 × 1.5) |
| Attack damage | **30** (base 25 × 1.2) |
| Armor / toughness | **12** / **4** |
| Knockback resistance | **100%** (`1.0`) |
| Movement speed / follow range | 0.33 / 70 blocks |
| Size | **4.35** blocks wide × **5.0** blocks tall |
| Spawn | The `remnant` marker in the Cursed Pyramid's lower level, spawned **asleep** (`has_necklace` false). No natural biome spawns; the spawn egg is hidden from JEI |
| Drops | Sandstorm in a Bottle, Remnant's Skull, Block of Ancient Metal, Music Disc (chance) |
| Experience | **500** base |
| Immunities | Fire (`fireImmune`); undead (poison and regeneration behave as on undead); fall damage (`minecraft:fall_damage_immune`). The mod wiki also lists freezing, poison and levitation |
| Damage caps | **350** per hit; damage bucket capped at **350** and drained 17.5/tick (350 per second); full damage within **14** blocks, falling to zero at **21** |
| Arrow rule | `AbstractArrow` (arrows, spectral arrows, tridents) is rejected unless attack state is **12** (the charge-stun) |
| Boss music | "The Dryest Beast" by Yuri_O — also the drop `cataclysm:music_disc_ancient_remnant` |

> [!info] Sourced — the caps, immunities and regeneration
> `Ancient_Remnant_Entity.DamageCap()` / `DpsCap()` / `RangeLimit()` / `NatureRegen()` read `config/cataclysm-common.toml`: `damage_cap = 350.0`, `dps_cap = 350.0`, `dps_limit_time = 20`, `range_cap = 14.0`, `nature_heal = 25.0`. `IABoss_monster.hurt` clamps each hit to `damage_cap`, scales damage from 100% at 14 blocks to 0% at 21 blocks (for sources with a causing entity), and drains the damage bucket by `dps_cap / 20` per tick. **My inference (arithmetic):** 350 ÷ 20 ticks = **17.5 per tick**, or 350 per 20 ticks, so the bucket limits sustained damage to 350 per second. `NatureRegen` heals 25 HP every 20 ticks while it has no target. Fire immunity comes from `fireImmune()` on the entity type; `cataclysm:ancient_remnant` is in `data/minecraft/tags/entity_types/fall_damage_immune.json`; `getMobType()` returns `MobType.UNDEAD`. The mod wiki's [Ancient Remnant](https://lendercataclysm.wiki.gg/wiki/Ancient_Remnant) infobox lists Fire, Freezing, Fall Damage, Poison and Levitation (community-edited stub page, read 23 Dec 2026).

## Drops

| Drop | Count | Chance and notes |
|---|---:|---|
| **Sandstorm in a Bottle** (`cataclysm:sandstorm_in_a_bottle`) | 1 | Always. Right-click summons **2** orbiting Sandstorms for 200 ticks; stacks to 1 |
| **Remnant's Skull** (`cataclysm:remnant_skull`) | 1 | Always. Right-click a block to summon a **Modern Remnant** (the tameable pet); stacks to 1 |
| **Block of Ancient Metal** (`cataclysm:ancient_metal_block`) | 1 | Always |
| **Music Disc** (`cataclysm:music_disc_ancient_remnant`) | 1 | `random_chance_with_looting`: chance **0.1**, looting multiplier **0.1** — 10% base, plus 10% per Looting level (**My inference:** 10 / 20 / 30 / 40% at Looting 0–III). Plays "Yuri_O - The Dryest Beast" |

**Experience:** the entity constructor sets the mob's `xpReward` field to **500**.

> [!info] Sourced — loot table and XP
> `data/cataclysm/loot_tables/entities/ancient_remnant.json` in `L_Enders_Cataclysm-3.31.jar`: four pools, each 1 roll — `cataclysm:sandstorm_in_a_bottle`, `cataclysm:remnant_skull`, `cataclysm:ancient_metal_block`, and a `cataclysm:music_disc_ancient_remnant` entry gated by `random_chance_with_looting` (`chance` 0.1, `looting_multiplier` 0.1). The base XP is `this.xpReward = 500` in `Ancient_Remnant_Entity`'s constructor; the boss wears no equipment, so the Mob XP equipment bonus adds nothing. The disc's EMC is **2,048** in `config/ProjectE/pregenerated_emc.json`; the other three drops have no EMC entry there or in `custom_emc.json`.

## The Cursed Pyramid

The Ancient Remnant is the boss of the **Cursed Pyramid** (`cataclysm:cursed_pyramid`), a `cataclysm:cursed_pyramid`-type structure that generates on the surface of the **desert** biome (`#cataclysm:has_structure/cursed_pyramid_biomes` contains only `minecraft:desert`), at spacing **80**, separation **50**, salt **9167234589**.

> [!warning] Correction — 2026-12-23 — the pack ships its own structure file
> The 0.0.53.3 instance also has `kubejs/data/cataclysm/worldgen/structure/cursed_pyramid.json`, a KubeJS datapack override of the jar's `data/cataclysm/worldgen/structure/cursed_pyramid.json` quoted below. The override changes three fields: `step` is `underground_structures` instead of `surface_structures`, `start_height` is `{"absolute": -300}` instead of `{"absolute": -3}`, and `project_start_to_heightmap` is lower-case `world_surface_wg`. A `kubejs/data` file loads over the mod's jar file, so the override is what the pack reads (**My inference** from how KubeJS data packs layer; not tested in game). With `project_start_to_heightmap` still set, which of the two heights the game actually uses was not checked.

- **Locating it:** the **Eye of Desert** (`cataclysm:desert_eye`) is the mod's dungeon eye for the pyramid. Right-click it and it searches for the `cataclysm:eye_of_desert_located` structure tag (only `cataclysm:cursed_pyramid`) within 100 chunks and throws an eye toward it; the item then has a 60-tick (3-second) cooldown.
- **Eye of Desert recipe** (`data/cataclysm/recipes/desert_eye.json`), shaped:

  | | | |
  |---|---|---|
  | Gold Ingot | Chiseled Sandstone | Emerald |
  | Dead Bush | Ender Eye | Cactus |
  | Rotten Flesh | Chiseled Sandstone | Bone |

- **The boss's room and marker:** the pyramid is built from 4 lower pieces (`cursed_pyramid_lower1..4`), 4 upper pieces and 2 obelisks. The single `remnant` structure marker sits in `cursed_pyramid_lower2.nbt` at template position **(40, 8, 31)**. The structure's piece handler spawns `cataclysm:ancient_remnant` there with `setNecklace(false)` — asleep, no AI, and immune to damage that does not bypass invulnerability.
- **Waking it:** the Necklace of the Desert's tooltip is *"It looks like you can wake something up......"*. Right-click the sleeping boss with a `cataclysm:necklace_of_the_desert`: it consumes **1** necklace (not in creative), records its current position as home, sets `has_necklace` true, and starts the **Awaken** state (state 2, max 80 ticks). State 2 still counts as asleep for damage, so it stays invulnerable through the 4-second animation.
- **Where the necklace comes from:** the pyramid has **12** `necklace` markers (5 in `lower1`, 2 in `lower3`, 1 in `upper1`, 4 in `upper3`) and **34** `sus` markers (6 + 10 + 5 + 4 + 1 + 8 across the pieces). Each `necklace` marker places **suspicious sand** with `cataclysm:archaeology/cursed_pyramid_necklace` — one entry, the Necklace of the Desert, always. Each `sus` marker uses `cataclysm:archaeology/cursed_pyramid`, where the necklace is one of nine equal-weight entries (4 pottery sherds, diamond, TNT, gunpowder, emerald, necklace) — **My inference:** roughly 1 in 9 brushes.
- **After death — the respawner:** the pack config leaves `respawner = true`. When the Ancient Remnant dies with a home position, `AfterDefeatBoss` places a **Boss Respawner** block at that home with an **Eye of Desert** in its slot. Right-click the unlit spawner with an Eye of Desert (consumes 1) to light it; while a player is within **9 blocks**, it spawns the boss again after **19 ticks** and removes itself. The respawned boss is awake (its default `has_necklace` is true).
- **Advancements:** `cataclysm:kill_remnant` — **"Death Finds a Way"** (challenge, parent `cataclysm:find_cursed_pyramid`, icon Remnant's Skull): *"Excavate from the suspicious sand within the cursed pyramid to wake up and knock down the Ancient Remnant"*. `cataclysm:find_cursed_pyramid` — **"Desert Pyramid Revamped"**: *"Find the Cursed Pyramid"*.

> [!info] Sourced — Cursed Pyramid files
> `data/cataclysm/worldgen/structure/cursed_pyramid.json` (`type: cataclysm:cursed_pyramid`, desert biome tag, `project_start_to_heightmap: WORLD_SURFACE_WG`, `start_height.absolute: -3`, empty monster spawn override); `worldgen/structure_set/cursed_pyramid.json` (`salt` 9167234589, `spacing` 80, `separation` 50, 10-chunk super-exclusion zone against the empty `cursed_pyramid_avoid` tag); `tags/worldgen/biome/has_structure/cursed_pyramid_biomes.json` (`minecraft:desert` only); `structures/cursed_pyramid_*.nbt` (marker counts above were read from the decompressed NBT `metadata` strings) and `Cursed_Pyramid_Structure.class` (the `remnant`, `necklace`, `sus`, `koboleton`, `kobolediator` and `wadjet` marker handlers). `DungeonEyeItem.class` (`findNearestMapStructure(tag, pos, 100, false)`, 60-tick cooldown), `ModItems.DESERT_EYE` (tag `ModTag.EYE_OF_DESERT_LOCATED`), `tags/worldgen/structure/eye_of_desert_located.json` (`cataclysm:cursed_pyramid`), `recipes/desert_eye.json`. Necklace interaction: `Ancient_Remnant_Entity.mobInteract` and `isSleep()`; respawner: `Ancient_Remnant_Entity.AfterDefeatBoss`, `Boss_Respawn_Spawner_Block` and `Boss_Respawn_Spawner_Block_Entity`. Advancements and advancement/tooltip text: `data/cataclysm/advancements/{find_cursed_pyramid,kill_remnant}.json`, `assets/cataclysm/lang/en_us.json`.

## Strats

| Goal | Strat | Why it works |
|---|---|---|
| **Wake it when you are ready** | Right-click the sleeper with a **Necklace of the Desert** only once your gear and footing are ready | While `has_necklace` is false it runs no AI and takes no damage except from sources that bypass invulnerability. The 80-tick Awaken state (4 s) is also invulnerable |
| **Do not waste arrows while it is awake** | Use melee or non-arrow damage; save bows, crossbows and tridents for the **charge-stun** | `AbstractArrow` (which includes tridents) is rejected whenever attack state ≠ **12** |
| **Give the charge a wall** | Keep a thick wall or pillar behind you and bait the charge into it | A charge ends early on a collision (`horizontalCollision` sets `CRASH`) and puts it into **state 12** for up to 120 ticks (6 s) — the only window where arrows land. The charge breaks blocks, so use a thick wall or blocks from the `cataclysm:remnant_immune` tag (e.g. bedrock, reinforced deepslate) |
| **Fight at its feet, on its level** | Stay within **5.5 blocks** and **above its feet** (`y ≥ boss y + 1`) | Stomps require a target **5.5–20 blocks** away; Tail Swing requires a target **below boss y + 1**. Both are one-line positional attacks you can switch off by standing close and level |
| **Do not chase it at range** | Stay within 14 blocks, and never let it lose its target | Damage falls from 100% at 14 blocks to 0% at 21; with no target it regenerates 25 HP every 20 ticks (25 HP/s). Only bypass-invulnerability sources skip these rules |
| **Do not build around one big hit** | Spread steady damage; save burst for after the phase roar | Each hit is capped at 350, and the damage bucket is capped at 350 and drains 17.5/tick — a 400-damage hit and a 350-damage hit land the same, and sustained damage is paced at about 350 per second |
| **Wait out the half-health roar** | Back off when it reaches **half health** (337.5 of 675), then re-engage after the roar | At half health it roars (state **7**, up to 60 ticks) and is immune to non-bypass damage for the whole state. From tick 14 of that roar it also gains **POWER**: +1 HP every 20 ticks and double-line stomps |
| **Survive the bite and tail** | Move behind or out during the lock-on, and do not rely on a shield | Bite covers a 7-block, 70° front arc and disables shields for 160 ticks (8 s); Tail Swing covers a 120° arc within 8 blocks against targets below its feet, disables shields for 200 ticks (10 s) and stuns for 100 ticks (5 s) |
| **Mind the ground** | Move off the three-slam ground tail's arc and ring, and keep moving after the monolith's 20-tick tell | Ground tail hits a 10-block, 70° arc three times and throws 22–29 quake projectiles (11 damage each); Monolith spawns a spiral of steles (11 damage + Curse of Desert 10 s, 8 s cooldown) |
| **Watch the rage bar** | Expect the charge after dodging five attacks in a row | The second boss bar is the rage meter (`RAGE / 5`). Each attack that ends without hitting you adds 1 rage (cap 5); at rage 5 the charge roll (60% chance) becomes available and resets rage to 0 |
| **Do not rely on mobGriefing to protect the arena** | Set `mobGriefing` off only for the normal mobs; the Remnant ignores it | The pack config sets `ignore_mobgriefing = true`, so it breaks blocks while walking (inflate 0.5) and while charging (inflate 1.5) regardless of the gamerule. Blocks in the `cataclysm:remnant_immune` tag cannot be broken |

> [!info] Sourced — attack and AI behaviour
> Everything in the table above comes from the decompiled `Ancient_Remnant_Entity` and its inner goal classes in `L_Enders_Cataclysm-3.31.jar`: `hurt` (state 7, sleeping and arrow rejections), `setConfigattribute`, `IABoss_monster.hurt` (caps, range, bucket), `DamageCap`/`DpsCap`/`RangeLimit`/`NatureRegen`, `RemnantAttackGoal`, `RemnantStompGoal`, `RemnantChargeGoal`, `RemnantMonolithAttackGoal`, `RemnantPhaseChangeGoal`, `RemnantAwakenGoal`, and the `m_8107_` attack-state tick. The per-attack damage formulas below are the same code with the config scalars (`hp_damage = 0.05`, `charge_hp_damage = 0.1`, `stomp_hp_damage = 0.03`, `earthquake_damage = 11.0`, `ancient_desert_stele_damage = 11.0`) applied — the arithmetic is **My inference**. Not tested in a running world.

### Attacks and answers

| Attack (attack state) | Trigger | Hit and numbers | Answer |
|---|---|---|---|
| **Bite** (4) | Target within 6 blocks, 10% roll; 70-tick attack, tracks for 29 ticks | Tick 31: 7-block, 70° front arc — **40.5 + min(40.5, 5% of your max HP)**; shields disabled **160 ticks** | Step out of the front arc or behind it once it stops turning at tick 29 |
| **Sandstorm Roar** (6) | Target within 32 blocks, 18% roll, `roar_cooldown ≤ 0`; sets 500-tick (25 s) cooldown when it ends | Tick 55: spawns **3 Sandstorm entities** 8 blocks around the boss, 300 ticks (15 s). Each storm orbits the boss at radius **8**, hits for **7 damage every 3 ticks** and applies Curse of Desert for 200 ticks (10 s). Storms vanish when the boss dies | Keep moving through the ring, or stay clear of the three storms; the storms are tied to the boss's life |
| **Stomp, single or double** (8 / 9; 13 / 14 when POWER) | Target 5.5–20 blocks away, ≤ boss y + 4.5, 36% roll, `stomp_cooldown ≤ 0`; 110-tick (5.5 s) cooldown | Falling-block lines along the front/sides out to 19 blocks. Each hit: **27 + 3% of your max HP**; shields disabled **80 ticks** (4 s). Single stomp = state 8 or 9 (max 50 ticks, hits at ticks 28–46); with POWER it picks both lines (states 13 / 14, max 66 ticks, hits at 28–68) | Inside 5.5 blocks it cannot start; otherwise move sideways out of the two lines during the 26-tick lock-on |
| **Ground Tail** (15) | Target **on the ground** within 12 blocks, 10% roll, `earthquake_cooldown ≤ 0`; 160-tick (8 s) cooldown | Three slams at ticks **26, 55, 85**: 10-block, 70° arc — **30 + min(30, 5% of your max HP)**; shields disabled 160 ticks — plus **22–29 EarthQuake projectiles** at 5.25–5.5 blocks from the boss (11 damage each, 60-tick lifetime, hits every 5 ticks while overlapping). 110-tick attack | Leave the 10-block front arc and the ring; the trigger requires you to be on the ground, so being airborne or out of 12 blocks prevents the start |
| **Tail Swing** (16) | Target **below boss y + 1** within 7.5 blocks, 10% roll; 58-tick attack | Tick 25: 8-block radius, 120° arc (entities at or below boss y + 1.05) — **30 + min(30, 5% of your max HP)**, knockback, **Stun 100 ticks (5 s)** and shields disabled **200 ticks** (10 s) | Do not stand under or below it; fight on its level or higher |
| **Monolith** (17) | 12% roll when `monolith_cooldown ≤ 0` and the target is 8+ blocks above, more than 12 blocks away, or within 10 blocks; 200-tick (10 s) cooldown from the end | Tick 20: 8 spiral branches × 16 **Ancient Desert Stele** projectiles around the boss plus 16 in a line toward the target. Each stele: **11 damage** + Curse of Desert 200 ticks | Watch for the glyph tell at tick 20 and keep moving; do not hover 8+ blocks above it |
| **Charge** (10 → 11 → 12) | Target within 32 blocks, **rage = 5**, 60% roll; resets rage to 0 | 70-tick preparation (tracks for the first 66 ticks), then up to 60 ticks of charging. Every 4 ticks: **60 + min(60, 10% of your max HP)** and knockback. Breaks blocks as it goes | Bait it into a wall; a crash cuts the charge short and enters **state 12** (charge-stun, up to 120 ticks / 6 s — the same state any completed charge ends in), when arrows and tridents finally land |
| **Phase Roar** (7) | Health reaches **half** (337.5 of 675) while at attack state 0 | Up to 60 ticks; at tick 14 sets POWER; immune to non-bypass damage during state 7 | Stop wasting cooldowns on it during the roar; resume after it ends. POWER adds +1 HP every 20 ticks and upgrades stomps to double |

**Curse of Desert** (`cataclysm:curse_of_desert`) is applied by the Sandstorm's damage and by the Ancient Desert Stele hits (200 ticks / 10 s each). In 3.31 the effect class defines a harmful colour only — it has no attribute modifiers or tick behaviour of its own.

> [!info] Sourced — attack numbers
> `Ancient_Remnant_Entity.m_8107_` (per-state attack ticks), `m_8107_`/`Charge` (charge damage and block breaking), `AreaAttack` (bite, ground tail), `StompDamage`/`spawnBlocks`, `TailAreaAttack`, `RemnantMonolithAttackGoal` (stele spawn), `Sandstorm_Entity` (orbit radius 8, 7 damage every 3 ticks, Curse of Desert 200 ticks), `EarthQuake_Entity` (11 damage, 5-tick hit interval, 60-tick life), `Ancient_Desert_Stele_Entity` (11 damage, Curse of Desert 200 ticks), `EffectCurse_Of_Desert` and `EffectStun` (-0.5 movement speed). The goal constructors in `m_8099_` set the ranges, attack-state numbers and cooldowns.

### The rage meter and the charge

- The boss's second boss bar is the **rage meter**, drawn as `rage / 5` (`entity.cataclysm.rage_meter`, an empty lang key in 3.31).
- Every attack goal that finishes without its `hit` flag set adds **1 rage** (cap 5); getting hit instead turns `hit` on and skips the increment.
- At **rage 5** the **Charge** goal becomes eligible (60% roll, target within 32 blocks). Starting it resets rage to 0.
- The charge is the only reason to want the rage bar full — but it is also its most destructive move. A crash into a wall sets `CRASH`, which cuts state 11 short and enters **state 12**, where arrow immunity is lifted; state 12 itself lasts up to 120 ticks (6 s).

> [!info] Sourced
> `RemnantAttackGoal`, `RemnantStompGoal`, `RemnantChargeGoal` (`m_8041_`/`m_8056_`), `RemnantChargeGoal.m_8036_` (`getRage() >= 5`), `Ancient_Remnant_Entity.m_8119_` (`bossEvent2` progress = rage / 5), `m_8107_` state 11 (`getCrash`), and the state 12 `InternalStateGoal(..., 120, 0)`.

### Sleeping and waking

- The Cursed Pyramid spawns the boss with `setNecklace(false)`. In that state `isSleep()` is true, the `RemnantDoNothingGoal` stops it moving, and `hurt` refuses every source that is not in `DamageTypeTags.BYPASSES_INVULNERABILITY`.
- Right-click with a Necklace of the Desert (one consumed) sets `has_necklace` true, stores the boss's block position as its **home**, and sets attack state **2** (Awaken). Until the 80-tick Awaken state ends, `isSleep()` is still true and the boss remains immune.
- The Awaken state is `RemnantAwakenGoal(this, 2, 2, 0, 80, 0)`: its end state is 0, so after 80 ticks it begins the normal fight.

### A note on its movement and the arena

- It floats in water (`floatRemnant`), cannot use rails (`UNPASSABLE_RAIL`), treats water pathing as blocked (`WATER = -1`), and cannot be pushed by entities.
- The pack sets `ignore_mobgriefing = true` for it, so it breaks non-immune blocks even with `mobGriefing` false. The `cataclysm:remnant_immune` block tag includes barrier, bedrock, end portal and end portal frame, end gateway, command blocks, structure block, jigsaw, moving piston, light, lever, reinforced deepslate, soul fire, fire, lava, water, the Cataclysm altars (`altar_of_void`, `altar_of_fire`, `altar_of_amethyst`, `altar_of_abyss`), `emp`, `dungeon_block`, `door_of_seal`, `cursed_tombstone` and `boss_respawner`.
- It targets players, and also anything in `cataclysm:ancient_remnant_target` (only `minecraft:sniffer` in 3.31). The `cataclysm:team_ancient_remnant` entity tag makes it allied with koboletons, kobolediators and wadjets when neither side has a scoreboard team, so its area attacks do not damage them in normal play.

> [!info] Sourced
> `Ancient_Remnant_Entity.floatRemnant`, constructor path-type overrides, `canBePushedByEntity`, `m_8099_` target goals, `isAlliedTo`/`team_ancient_remnant`, `tags/blocks/remnant_immune.json`, `tags/entity_types/ancient_remnant_target.json`, `config/cataclysm-common.toml` `ignore_mobgriefing = true`.

## Pack notes

### Gateway of the Ancient Remnant

The pack adds a Gateways to Eternity gate with id `trials_of_the_ancient_remnant`; its wave-by-wave spawns, rewards and file are on [[Gateways]]. The pack recipe for its gate pearl (`kubejs/server_scripts/mods_recipes/gateway/add.js`) is a shaped 3×3 with **obsidian** at the four corners, **crying obsidian** at the four edge centres, and an **Eye of Desert** (`cataclysm:desert_eye`) in the centre, giving `gateways:gate_pearl{gateway:"gateways:trials_of_the_ancient_remnant"}`. The gate's version of the boss is spawned with `has_necklace: 1b` — already awake, no necklace needed.

### Hostile Neural Networks — data model

The pack overrides/adds the Ancient Remnant data model at `kubejs/data/hostilenetworks/data_models/cataclysm/ancient_remnant.json`:

| Field | Value |
|---|---|
| Model id | `hostilenetworks:cataclysm/ancient_remnant` |
| `sim_cost` | **50,000** |
| `input` | `hostilenetworks:prediction_matrix` |
| `base_drop` | `hostilenetworks:overworld_prediction` |
| Fabricator outputs | **4 × Ancient Metal Ingot** (`cataclysm:ancient_metal_ingot`), **1 × Necklace of the desert** (`cataclysm:necklace_of_the_desert`) |
| `tier_data` | `[3, 54, 354, 1254]` |
| Model name / colour | `entity.cataclysm.ancient_remnant`, `#ebaf2f`; `gui_scale` 0.7 |

Its direct loot table gives a Block of Ancient Metal; the HNN Fabricator instead gives **Ancient Metal Ingots** and a **Necklace of the Desert** — the pack's model is a separate route, not the mob's drop table. The HNN quest chapter (`hostile_neural_networks.snbt`) has tasks for both the **data model** and a **prediction** of this boss.

### Sanguine Neural Networks — blood

On [[Sanguine Neural Networks]] the Ancient Remnant is a **tier-4** blood model: **1,500,000 FE/t** → **375M FE per 250-tick operation** (My inference: 1,500,000 × 250), and blood per operation across faulty → self-aware of **0 / 100 / 150 / 195 / 300 LP** — up to **300 LP** per operation at self-aware before catalysts. The tier table and values are in `kubejs/server_scripts/mods_recipes/sanguine_networks/add_blood.js` and are repeated on [[Sanguine Neural Networks]].

### Blood Magic — dagger value

A `cataclysm:ancient_remnant` is not listed in `sacrificialValues` in `config/bloodmagic-common.toml`, so the default `defaultSacrificeValue = 25` LP per HP applies. At full **675 HP** that is **16,875 LP** before rune or catalyst multipliers (**My inference**: 675 × 25, assuming 100% dagger conversion).

### Masterful Machinery — Prediction Chamber and Loot Fabrication Plant

The pack adds `cataclysm/ancient_remnant` to its boss data-model list and registers every prediction and loot-fabrication recipe for it:

- **Prediction Chamber:** `mm:prediction_chamber_recipe_cataclysm_ancient_remnant` (`mm:prediction_chamber_structure`, 100 ticks) — consumes 1 `extrahnn:extra_data_model` (4 copies of the model, data 22375), 256 `hostilenetworks:prediction_matrix` (chance 0.5) and 2,147,483,647 FE; outputs **1,024 predictions**. Tier 2: `mm:prediction_chamber_recipe_2_cataclysm_ancient_remnant` (`mm:prediction_chamber_structure2`, 1 tick) — 2,048 matrix (chance 0.25) + 2,147,483,647 FE → **8,192 predictions**.
- **Loot Fabrication Plant:** two recipes per drop. Tier 1 (`mm:loot_fabrication_plant_structure`, 50 ticks, 1,073,621,824 FE, batch **512** predictions): **4 × 512 Ancient Metal Ingots** or **1 × 512 Necklaces of the Desert**. Tier 2 (`mm:loot_fabrication_plant_structure2`, 1 tick, 2,147,483,647 FE, batch **16,384** predictions): **4 × 16,384 Ancient Metal Ingots** or **1 × 16,384 Necklaces of the Desert**. Both use `hostilenetworks:prediction` with `{data_model:{id:"hostilenetworks:cataclysm/ancient_remnant"}}`.

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/prediction_chamber/prediction_chamber_recipe.js` (`dataModelsBossArray` includes `cataclysm/ancient_remnant`; `createPredictionChamberRecipes` and `...Recipes2` above) and `.../loot_fabrication_plant/loot_fabrication_plant_recipe.js` / `loot_fabrication_plant_recipe2.js` (`lootByMob['cataclysm/ancient_remnant']` = `ancient_metal_ingot` outCount 4 and `necklace_of_the_desert` outCount 1; `MULT` 512 with 50 ticks / `ENERGY` 1073621824, and `MULT` 16384 with 1 tick / `ENERGY` 2147483647). Output counts are `outCount × MULT`; they are arithmetic on the script constants (**My inference**).

### Woot

`kubejs/startup_scripts/woot/add_mobs.js` registers `cataclysm:ancient_remnant` in the Woot factory-mob list at **tier 5** with `vitalityCost(30000)`. Woot's Fake Spawner needs the mob's shard and that fuel tier; see [[Mob spawners]].

### Extended Crafting — Ultimate Boss Prediction

The pack's `kubejs:ultimate_boss_prediction` recipe (`kubejs/server_scripts/mods_recipes/extendedcrafting/endgame_items/ult_boss_prediction.js`, an `extendedcrafting:shapeless_table`) includes **1 × `hostilenetworks:prediction` with `{data_model:{id:"hostilenetworks:cataclysm/ancient_remnant"}}`** among its ingredients.

### Quests, spawn egg and JEI

- **Mob Grinding** chapter (`config/ftbquests/quests/chapters/mob_grinding.snbt`): a kill task for `cataclysm:ancient_remnant` (1 kill) with a `kubejs:apotheotic_coin` reward.
- **Trophies** chapter (`trophies.snbt`): a kill task for `cataclysm:ancient_remnant` (1 kill) awarding an `obtrophies:trophy` for it and a `kubejs:ascended_coin`.
- **Hostile Neural Networks** chapter: tasks for the Ancient Remnant data model and a prediction.
- **Spawn egg:** `cataclysm:ancient_remnant_spawn_egg` is hidden from JEI by `kubejs/client_scripts/jei/hide_spawn_eggs.js`; Ender IO broken spawners/soul vials, the Obtrophies trophy and the RFTools syringe for `cataclysm:ancient_remnant` are hidden in `config/jei/blacklist.json` (they are still obtainable outside JEI).

## Sources

| Source | Supports |
|---|---|
| [L_Ender's Cataclysm Wiki — Ancient Remnant](https://lendercataclysm.wiki.gg/wiki/Ancient_Remnant) (wikitext via `api.php`, read 23 Dec 2026) | Base stat and immunity infobox, asleep/awake states, necklace awakening, theme music |
| `L_Enders_Cataclysm-3.31.jar` (local 0.0.53.3 Prism instance) | Entity attributes, entity type, AI goals, attack states, damage caps/ranges, loot table, Cursed Pyramid structure and NBT markers, archaeology loot, lang strings, recipes, advancements, config |
| Local 0.0.53.3 Prism instance pack files | `config/cataclysm-common.toml`, `config/bloodmagic-common.toml`, `config/jei/blacklist.json`, `config/ProjectE/pregenerated_emc.json`/`custom_emc.json` (no drop EMC; disc 2048), HNN model JSON, Sanguine script, Gateway scripts, Masterful Machinery scripts, Extended Crafting script, Woot script, hide-spawn-eggs script, quest chapters |

> [!info] Sourced — what was read
> The full file list and the local-instance rows are in [[Sources]]. The mod wiki page is a community-edited stub (infobox and short sections), not a mechanics source; every attack number above comes from the decompiled 3.31 jar.

## Related

- [[Cataclysm Bestiary]] — the mod Bestiary this note belongs to
- [[Bestiary]] — the monster index
- [[Gateways]] — the Gateway of the Ancient Remnant, wave by wave
- [[Sanguine Neural Networks]] — its tier-4 blood model
- [[Blood Magic]] — sacrifice values and the default 25 LP/HP
- [[Mob spawners]] — HNN, Woot and the simulator routes
- [[Masterful Machinery]] — the mod page for the Prediction Chamber and Loot Fabrication Plant
- [[Ancient Factory]] — L_Ender's Cataclysm's other documented structure
- [[Sources]] — the jar, wiki and pack-file records

Back to [[Home]].
