---
type: reference
title: Gateways
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - gateways
  - reference
---

# Gateways

A **Gateway** is a Gateways to Eternity 4.2.6 combat event: use a **Gate Pearl** on a block and a portal opens, then a fixed sequence of waves spawns. Each gate definition lists its waves — the mobs and counts, the attribute modifiers applied to the wave, the setup and maximum wave timers, and the rewards. This note is the **mob-spawn report for every gate in Project Infinity 0.0.53.3**: what spawns in each wave, how many, and what buffs the wave gets.

| Fact | Value |
|---|---|
| Mod | **Gateways to Eternity 4.2.6** (`gateways`), plus **Gateways To Eternity More Gateways 1.1.1** (`moregateways`, jar `gatewaysmg1.20.1-1.1.1.jar`) |
| Gate definitions on disk | **47** — 34 in the pack's `kubejs/data/gateways/gateways/`, 7 in the Gateways to Eternity jar, 6 in the More Gateways jar |
| Registered in game (0.0.53.3) | **43** — 34 pack, 7 Gateways to Eternity, 2 More Gateways |
| Not registered | 4 More Gateways files whose `conditions` require a mod that is not installed: `alexs_hell` (`alexsmobs`), `born_zombie` (`born_in_chaos_v1`), `deeperdarker` (`deeperdarker`), `netherexp` (`netherexp`) |
| Verified in a running gate? | **No** — the values are read from the gate JSONs and the mod's class files; registration is from the log line quoted below |

> [!info] Sourced
> The 34 pack gate files are in `kubejs/data/gateways/gateways/`; the 7 base gates are in `GatewaysToEternity-1.20.1-4.2.6.jar` under `data/gateways/gateways/`; the 6 More Gateways files are in `gatewaysmg1.20.1-1.1.1.jar` under the same path. Display names come from `kubejs/assets/gateways/lang/en_us.json` and the two jars' `assets/gateways/lang/en_us.json`. **"Registered 43 gateways."** is `logs/latest.log`, 23 Dec 2026 12:55:04 — a client synced from the server; the four files above each carry a `forge:mod_loaded` condition for a mod with no jar in the 0.0.53.3 `mods/` folder, and Placebo's `DynamicRegistry` checks those conditions with Forge's condition context (`Placebo-1.20.1-8.6.3.jar`, `DynamicRegistry.class` calls `JsonUtil.checkConditions`). Gate size, colour, waves, modifiers and rewards are read directly from each JSON.

## How to read the tables

- **Spawns.** `3 × minecraft:chicken` means three of that mob in the wave. The JSON sometimes writes three separate entries of 1 and sometimes one entry with `count: 3`; a wave entity spawns `getCount()` copies (default 1, range 1–256), so both give three.
- **Wave modifiers** are the JSON's `modifiers` list and apply to every entity in the wave. `max health ×1.33` means a `MULTIPLY_TOTAL` modifier with value `0.33`; `armor +2.5` means `ADDITION 2.5`. **My inference:** the × form is arithmetic on the delta (base × (1 + value)); the JSON stores `0.33`, not `1.33`.
- **Setup / max (ticks)** are `setup_time` / `max_wave_time` as written (20 ticks = 1 s).
- **Named entries** are printed in bold and come from a `desc` lang key. Their own `modifiers` (gear sets, effects, attribute additions) are listed under the table as **Special entries**, separately from the wave modifiers.
- **Gear sets** (jar `data/gateways/gear_sets/`): `gateways:iron` = iron sword + iron helmet, chestplate, leggings and boots; `gateways:iron_with_diamond` = diamond sword, shield + iron armour; `gateways:chain_with_bow` = bow + chainmail armour; `gateways:gold_with_axe` = golden axe + golden armour. Every piece has `drop_chance: 0`.
- **Rules.** All 34 pack gate files set `rules: {allow_discarding: true, player_damage_only: true}`. `overworldian_nights` sets only `allow_discarding: true`. Every other mod gate has no `rules` object and uses the mod defaults: `spawn_range` 8, `leash_range` 32, `follow_range_boost` 32, `remove_mobs_on_failure` true, `allow_discarding` / `allow_dim_change` / `player_damage_only` / `fail_on_out_of_bounds` false, `spacing` 0, `default_drop_chance` 0.
- **Source codes.** **Pack** = `kubejs/data/gateways/gateways/<id>.json` (34). **GtE** = `GatewaysToEternity-1.20.1-4.2.6.jar` (7). **MG** = `gatewaysmg1.20.1-1.1.1.jar` (6 files, 2 registered).

> [!warning] My inference — the pack files' top-level `spawn_range` and `completion_xp` are not read
> 27 of the 34 pack gate files (the 26 ladder gates plus `coral_golem_gate`) carry top-level `"spawn_range": 7` and `"completion_xp": 500`; `pillager_raid_gate` carries `9` and `1250`; the other 6 carry neither. Gateways to Eternity 4.2.6's `NormalGateway.CODEC` has fields only for `size`, `color`, `waves`, `rewards`, `failures`, `spawn_algorithm`, `rules` and `boss_event`; no class in the jar contains the string `completion_xp`, and `spawn_range` is read only inside `GateRules` (the nested `rules` object). The pack's `rules` objects leave `spawn_range` unset, so the **default 8 blocks** applies to every pack gate, not the 7 or 9 at the top level. These pack gates also have no completion-XP reward of their own; XP appears only where a wave carries an explicit `gateways:experience` reward (the three basic GtE gates).

## Every gate at a glance

43 registered gates (and the 4 files that do not register). Arrows list waves in order W1 onward; totals include named entries.


**Pack gates — five-wave ladder (26):**

| Gate | ID | Source | Waves | Spawns per wave | Total |
|---|---|---|---:|---|---:|
| Gateway of the Basalz | `basalz_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `thermal:basalz` | 24 |
| Gateway of the Blitz | `blitz_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `thermal:blitz` | 24 |
| Gateway of the Blizz | `blizz_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `thermal:blizz` | 24 |
| Gateway of the Cavespider | `cavespider_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:cave_spider` | 24 |
| Gateway of the Chicken | `chicken_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:chicken` | 24 |
| Gateway of the Cow | `cow_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:cow` | 24 |
| Gateway of the Deepling Warlock | `deepling_warlock_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `cataclysm:deepling_warlock` | 24 |
| Gateway of the Drowned | `drowned_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:drowned` | 24 |
| Gateway of the Elderguardian | `elderguardian_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:elder_guardian` | 24 |
| Gateway of the Evoker | `evoker_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:evoker` | 24 |
| Gateway of the Glowsquid | `glowsquid_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:glow_squid` | 24 |
| Gateway of the Guardian | `guardian_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:guardian` | 24 |
| Gateway of the Hoglin | `hoglin_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:hoglin` | 24 |
| Gateway of the Husk | `husk_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:husk` | 24 |
| Gateway of the Irongolem | `irongolem_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:iron_golem` | 24 |
| Gateway of the Pig | `pig_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:pig` | 24 |
| Gateway of the Piglin | `piglin_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:piglin` | 24 |
| Gateway of the Piglinbrute | `piglinbrute_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:piglin_brute` | 24 |
| Gateway of the Sheep | `sheep_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:sheep` | 24 |
| Gateway of the Snowgolem | `snowgolem_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:snow_golem` | 24 |
| Gateway of the Squid | `squid_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:squid` | 24 |
| Gateway of the Stray | `stray_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:stray` | 24 |
| Gateway of the Turtle | `turtle_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:turtle` | 24 |
| Gateway of the Warden | `warden_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:warden` | 24 |
| Gateway of the Wither | `wither_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:wither` | 24 |
| Gateway of the Witherskeleton | `witherskeleton_gate` | Pack | 5 | 3 → 3 → 5 → 6 → 7 × `minecraft:wither_skeleton` | 24 |


**Pack gates — bespoke (8):**

| Gate | ID | Source | Waves | Spawns per wave | Total |
|---|---|---|---:|---|---:|
| Gateway of the Coral Golem | `coral_golem_gate` | Pack | 5 | 2 × `cataclysm:coral_golem` + 1 × `cataclysm:coralssus` → 2 × `cataclysm:coral_golem` + 1 × `cataclysm:coralssus` → 3 × `cataclysm:coral_golem` + 2 × `cataclysm:coralssus` → 3 × `cataclysm:coral_golem` + 3 × `cataclysm:coralssus` → 4 × `cataclysm:coral_golem` + 3 × `cataclysm:coralssus` | 24 |
| Gateway of the Emerald Grove Easy | `emerald_grove_easy` | Pack | 4 | 2 × `minecraft:zombie` → 2 × `minecraft:spider` → 2 × `minecraft:zombie` + 1 × `minecraft:spider` → 1 × `minecraft:zombie_villager` + 1 × `minecraft:zombie` + 1 × `minecraft:spider` | 10 |
| Gateway of the Mutant Monsters | `mutant_monsters_gate` | Pack | 6 | 2 × `mutantmonsters:mutant_creeper` → 2 × `mutantmonsters:mutant_zombie` → 2 × `mutantmonsters:spider_pig` → 2 × `mutantmonsters:mutant_snow_golem` → 2 × `mutantmonsters:mutant_skeleton` → 2 × `mutantmonsters:mutant_enderman` | 12 |
| Gateway of the Pillager Raid | `pillager_raid_gate` | Pack | 6 | 5 × `minecraft:pillager` + 1 × `minecraft:vindicator` → 4 × `minecraft:pillager` + 3 × `minecraft:vindicator` → 4 × `minecraft:pillager` + 1 × `minecraft:vindicator` + 1 × `minecraft:ravager` + 1 × `minecraft:witch` → 5 × `minecraft:pillager` + 2 × `minecraft:vindicator` + 3 × `minecraft:witch` → 5 × `minecraft:pillager` + 5 × `minecraft:vindicator` + 1 × `minecraft:witch` + 1 × `minecraft:evoker` + 1 × `minecraft:ravager` → 5 × `minecraft:pillager` + 5 × `minecraft:vindicator` + 2 × `minecraft:ravager` + 1 × `minecraft:witch` + 1 × `minecraft:evoker` | 57 |
| Gateway of Ignis Easy | `trials_of_ignis` | Pack | 3 | 5 × `minecraft:blaze` → 2 × `cataclysm:ignited_revenant` → 1 × `cataclysm:ignis` + 2 × `cataclysm:ignited_revenant` + 3 × `minecraft:blaze` | 13 |
| Gateway of the Ancient Remnant | `trials_of_the_ancient_remnant` | Pack | 3 | 5 × `minecraft:husk` + 5 × `minecraft:skeleton` → 10 × `minecraft:husk` + 10 × `cataclysm:koboleton` → 5 × `minecraft:husk` + 5 × `cataclysm:koboleton` + 1 × `cataclysm:ancient_remnant` | 41 |
| Gateway of the Harbinger | `trials_of_the_harbinger` | Pack | 3 | 5 × `minecraft:blaze` + 5 × `minecraft:wither_skeleton` → 10 × `minecraft:blaze` + 10 × `minecraft:wither_skeleton` → 5 × `minecraft:wither_skeleton` + 5 × `minecraft:blaze` + 1 × `cataclysm:the_harbinger` | 41 |
| Gateway of the Twilight Forest | `twilight_forest_gate` | Pack | 8 | 1 × `twilightforest:naga` → 1 × `twilightforest:lich` → 1 × `twilightforest:minoshroom` → 1 × `twilightforest:hydra` → 1 × `twilightforest:knight_phantom` → 1 × `twilightforest:ur_ghast` → 1 × `twilightforest:alpha_yeti` → 1 × `twilightforest:snow_queen` | 8 |


**Gateways to Eternity (7):**

| Gate | ID | Source | Waves | Spawns per wave | Total |
|---|---|---|---:|---|---:|
| Blaze Gateway | `basic/blaze` | GtE | 5 | 3 → 4 → 5 → 6 → 7 × `minecraft:blaze` | 25 |
| Enderman Gateway | `basic/enderman` | GtE | 5 | 3 → 3 → 4 → 4 → 4 × `minecraft:enderman` | 18 |
| Slime Gateway | `basic/slime` | GtE | 5 | 3 → 3 → 3 → 3 → 5 × `minecraft:slime` | 17 |
| Gateway of the Emerald Grove | `emerald_grove` | GtE | 4 | 5 × `minecraft:zombie` → 5 × `minecraft:spider` → 5 × `minecraft:zombie` + 2 × `minecraft:spider` → 1 × `minecraft:zombie_villager` + 3 × `minecraft:zombie` + 2 × `minecraft:spider` | 23 |
| Endless Blaze Gateway | `endless/blaze` | GtE | endless | endless — base wave 3 × `minecraft:blaze` | 3 + growth |
| Gateway of the Hellish Fortress | `hellish_fortress` | GtE | 4 | 5 × `minecraft:zombified_piglin` + 3 × `minecraft:wither_skeleton` → 8 × `minecraft:zombified_piglin` + 5 × `minecraft:wither_skeleton` + 3 × `minecraft:blaze` → 8 × `minecraft:zombified_piglin` + 8 × `minecraft:wither_skeleton` + 3 × `minecraft:blaze` → 1 × `minecraft:piglin_brute` + 5 × `minecraft:wither_skeleton` + 3 × `minecraft:blaze` | 52 |
| Gateway of Overworldian Nights | `overworldian_nights` | GtE | 4 | 5 × `minecraft:zombie` + 3 × `minecraft:skeleton` + 1 × `minecraft:spider` + 1 × `minecraft:creeper` → 8 × `minecraft:zombie` + 5 × `minecraft:skeleton` + 3 × `minecraft:spider` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` → 8 × `minecraft:zombie` + 5 × `minecraft:skeleton` + 3 × `minecraft:spider` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` → 5 × `minecraft:zombie` + 3 × `minecraft:skeleton` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` | 59 |


**More Gateways — registered (2):**

| Gate | ID | Source | Waves | Spawns per wave | Total |
|---|---|---|---:|---|---:|
| Gateway of The Cataclysmic End | `cataclysm_ender` | MG | 3 | 5 × `minecraft:enderman` + 5 × `cataclysm:endermaptera` → 1 × `cataclysm:ender_golem` → 1 × `cataclysm:ender_guardian` + 5 × `cataclysm:endermaptera` | 17 |
| Gateway of Ignis | `cataclysm_ignis` | MG | 3 | 10 × `cataclysm:ignited_berserker` → 8 × `cataclysm:ignited_revenant` → 1 × `cataclysm:ignis` + 5 × `cataclysm:ignited_revenant` | 24 |


**More Gateways — not loaded (4):**

| Gate | ID | Source | Waves | Spawns per wave | Total |
|---|---|---|---:|---|---:|
| Gateway of The Nether Animals | `alexs_hell` | MG | 4 | 10 × `alexsmobs:dropbear` → 8 × `alexsmobs:crimson_mosquito` → 8 × `alexsmobs:straddler` → 1 × `alexsmobs:warped_mosco` + 5 × `alexsmobs:crimson_mosquito` | 32 |
| Gateway of The Undead Missionary | `born_zombie` | MG | 4 | 10 × `born_in_chaos_v1:barrel_zombie` → 8 × `born_in_chaos_v1:zombie_lumberjack` → 1 × `born_in_chaos_v1:zombie_bruiser` + 4 × `born_in_chaos_v1:zombie_lumberjack` → 1 × `born_in_chaos_v1:missioner` + 3 × `born_in_chaos_v1:zombie_bruiser` | 27 |
| Gateway of the Deeper Dark | `deeperdarker` | MG | 4 | 10 × `deeperdarker:sculk_snapper` → 8 × `deeperdarker:shattered` → 1 × `deeperdarker:stalker` + 4 × `deeperdarker:shattered` → 2 × `deeperdarker:stalker` + 3 × `deeperdarker:shriek_worm` | 28 |
| Gateway of The Blue Flame | `netherexp` | MG | 3 | 6 × `netherexp:apparition` → 5 × `netherexp:vessel` → 4 × `netherexp:banshee` | 15 |


## Pack gates — the five-wave ladder (26 gates)

26 of the pack's 34 gates use one identical template: **medium** gate, **five waves**, one mob type per gate, wave counts **3, 3, 5, 6, 7** (24 mobs), **150 ticks setup and 750 ticks max wave time** every wave, and the same four-step modifier ladder.

| Wave | Count | Wave modifiers (all mobs in the wave) | Setup / max (ticks) | Entity-loot rolls |
|---|---:|---|---:|---:|
| W1 | 3 | — | 150 / 750 | 5 |
| W2 | 3 | max health ×1.33 · armor +2.5 · attack damage ×1.33 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 750 | 10 |
| W3 | 5 | max health ×1.66 · armor +4 · attack damage ×1.50 · knockback resistance +0.1 · movement speed ×1.10 | 150 / 750 | 15 |
| W4 | 6 | max health ×1.85 · armor +5 · attack damage ×1.66 · knockback resistance +0.15 · movement speed ×1.15 | 150 / 750 | 20 |
| W5 | 7 | max health ×2.25 · armor +6 · attack damage ×1.85 · knockback resistance +0.2 · movement speed ×1.20 | 150 / 750 | 25 |

These 26 gates all use the pack rules (`allow_discarding: true`, `player_damage_only: true`) and carry no failure penalties. Completion gives **60 entity-loot rolls** of the same mob as the waves — except **Gateway of the Deepling Warlock** (wave rolls 1 / 2 / 3 / 4 / 4, completion 6) and **Gateway of the Wither** (completion is **40 × `minecraft:nether_star`** instead of loot rolls; its wave rolls are still 5 / 10 / 15 / 20 / 25).

| Gate | ID | Mob | Condition | Completion reward |
|---|---|---|---|---|
| Gateway of the Basalz | `basalz_gate` | `thermal:basalz` | mod `thermal` | 60 rolls of `thermal:basalz` loot |
| Gateway of the Blitz | `blitz_gate` | `thermal:blitz` | mod `thermal` | 60 rolls of `thermal:blitz` loot |
| Gateway of the Blizz | `blizz_gate` | `thermal:blizz` | mod `thermal` | 60 rolls of `thermal:blizz` loot |
| Gateway of the Cavespider | `cavespider_gate` | `minecraft:cave_spider` | — | 60 rolls of `minecraft:cave_spider` loot |
| Gateway of the Chicken | `chicken_gate` | `minecraft:chicken` | — | 60 rolls of `minecraft:chicken` loot |
| Gateway of the Cow | `cow_gate` | `minecraft:cow` | — | 60 rolls of `minecraft:cow` loot |
| Gateway of the Deepling Warlock | `deepling_warlock_gate` | `cataclysm:deepling_warlock` | mod `cataclysm` | 6 rolls of `cataclysm:deepling_warlock` loot |
| Gateway of the Drowned | `drowned_gate` | `minecraft:drowned` | — | 60 rolls of `minecraft:drowned` loot |
| Gateway of the Elderguardian | `elderguardian_gate` | `minecraft:elder_guardian` | — | 60 rolls of `minecraft:elder_guardian` loot |
| Gateway of the Evoker | `evoker_gate` | `minecraft:evoker` | — | 60 rolls of `minecraft:evoker` loot |
| Gateway of the Glowsquid | `glowsquid_gate` | `minecraft:glow_squid` | — | 60 rolls of `minecraft:glow_squid` loot |
| Gateway of the Guardian | `guardian_gate` | `minecraft:guardian` | — | 60 rolls of `minecraft:guardian` loot |
| Gateway of the Hoglin | `hoglin_gate` | `minecraft:hoglin` | — | 60 rolls of `minecraft:hoglin` loot |
| Gateway of the Husk | `husk_gate` | `minecraft:husk` | — | 60 rolls of `minecraft:husk` loot |
| Gateway of the Irongolem | `irongolem_gate` | `minecraft:iron_golem` | — | 60 rolls of `minecraft:iron_golem` loot |
| Gateway of the Pig | `pig_gate` | `minecraft:pig` | — | 60 rolls of `minecraft:pig` loot |
| Gateway of the Piglin | `piglin_gate` | `minecraft:piglin` | — | 60 rolls of `minecraft:piglin` loot |
| Gateway of the Piglinbrute | `piglinbrute_gate` | `minecraft:piglin_brute` | — | 60 rolls of `minecraft:piglin_brute` loot |
| Gateway of the Sheep | `sheep_gate` | `minecraft:sheep` | — | 60 rolls of `minecraft:sheep` loot |
| Gateway of the Snowgolem | `snowgolem_gate` | `minecraft:snow_golem` | — | 60 rolls of `minecraft:snow_golem` loot |
| Gateway of the Squid | `squid_gate` | `minecraft:squid` | — | 60 rolls of `minecraft:squid` loot |
| Gateway of the Stray | `stray_gate` | `minecraft:stray` | — | 60 rolls of `minecraft:stray` loot |
| Gateway of the Turtle | `turtle_gate` | `minecraft:turtle` | — | 60 rolls of `minecraft:turtle` loot |
| Gateway of the Warden | `warden_gate` | `minecraft:warden` | — | 60 rolls of `minecraft:warden` loot |
| Gateway of the Wither | `wither_gate` | `minecraft:wither` | — | 40 × `minecraft:nether_star` |
| Gateway of the Witherskeleton | `witherskeleton_gate` | `minecraft:wither_skeleton` | — | 60 rolls of `minecraft:wither_skeleton` loot |


## Pack gates — the bespoke gates (8)

### Gateway of the Coral Golem

A five-wave Cataclysm gate on the pack's standard modifier ladder: coral golems and coralssus grow from 2 + 1 in W1–W2 to 4 + 3 in W5. Every wave spawns both species.

**ID** `gateways:coral_golem_gate` · **Size** medium · **Waves** 5 · **Mobs** 24 · **Condition:** `forge:mod_loaded` → mod `cataclysm` · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/coral_golem_gate.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (3) | 2 × `cataclysm:coral_golem` + 1 × `cataclysm:coralssus` | — | 150 / 1250 |
| W2 (3) | 2 × `cataclysm:coral_golem` + 1 × `cataclysm:coralssus` | max health ×1.33 · armor +2.5 · attack damage ×1.33 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 1250 |
| W3 (5) | 3 × `cataclysm:coral_golem` + 2 × `cataclysm:coralssus` | max health ×1.66 · armor +4 · attack damage ×1.5 · knockback resistance +0.1 · movement speed ×1.1 | 150 / 1750 |
| W4 (6) | 3 × `cataclysm:coral_golem` + 3 × `cataclysm:coralssus` | max health ×1.85 · armor +5 · attack damage ×1.66 · knockback resistance +0.15 · movement speed ×1.15 | 150 / 1750 |
| W5 (7) | 4 × `cataclysm:coral_golem` + 3 × `cataclysm:coralssus` | max health ×2.25 · armor +6 · attack damage ×1.85 · knockback resistance +0.2 · movement speed ×1.2 | 150 / 2000 |

**Wave rewards:** W1 — 2 rolls of `cataclysm:coral_golem` loot; 2 rolls of `cataclysm:coralssus` loot; W2 — 4 rolls of `cataclysm:coral_golem` loot; 4 rolls of `cataclysm:coralssus` loot; W3 — 6 rolls of `cataclysm:coral_golem` loot; 6 rolls of `cataclysm:coralssus` loot; W4 — 8 rolls of `cataclysm:coral_golem` loot; 8 rolls of `cataclysm:coralssus` loot; W5 — 10 rolls of `cataclysm:coral_golem` loot; 10 rolls of `cataclysm:coralssus` loot.

**Completion reward:** 15 rolls of `cataclysm:coral_golem` loot; 15 rolls of `cataclysm:coralssus` loot.

**Failure penalties:** none.

### Gateway of the Emerald Grove Easy

The pack's easier **Emerald Grove**. Four short waves — zombies, spiders, a mix, then the named **Necrotic Farmer** — with item rewards after every wave. Completion rolls four separate **12.5%** chances, one each for a cow, chicken, sheep and pig; nothing is guaranteed.

**ID** `gateways:emerald_grove_easy` · **Size** medium · **Waves** 4 · **Mobs** 10 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/emerald_grove_easy.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (2) | 2 × `minecraft:zombie` | max health ×1.05 | 200 / 1000 |
| W2 (2) | 2 × `minecraft:spider` | max health ×1.05 · movement speed ×1.015 · armor +1 · attack damage +1 · armor pierce +0.5 | 200 / 1000 |
| W3 (3) | 2 × `minecraft:zombie` + 1 × `minecraft:spider` | max health ×1.25 · movement speed ×1.1 · armor +3 · attack damage +2 · armor pierce +2 · life steal +0.05 | 200 / 1000 |
| W4 (3) | 1 × `minecraft:zombie_villager` — **Necrotic Farmer** + 1 × `minecraft:zombie` + 1 × `minecraft:spider` | max health ×1.4 · knockback resistance +0.5 · armor +5 · attack damage +4 · armor pierce +3 · life steal +0.1 | 200 / 1200 |

**Special entries:**

- W4 × 1 `minecraft:zombie_villager` — named **Necrotic Farmer**; own modifiers: gear set `gateways:iron`; NBT `{"VillagerData":{"profession":"minecraft:farmer"}}`; `finalize_spawn: false`.

**Wave rewards:** W1 — 2 × `minecraft:hay_block`; W2 — 1 × `minecraft:cactus`, 1 × `minecraft:sugar_cane`, 1 × `minecraft:bamboo`; W3 — 3 × `minecraft:carrot`, 3 × `minecraft:potato`, 3 × `minecraft:apple`, 3 × `minecraft:beetroot`; W4 — 1 × `minecraft:oak_sapling`, 1 × `minecraft:birch_sapling`, 1 × `minecraft:spruce_sapling`, 1 × `minecraft:dark_oak_sapling`, 1 × `minecraft:acacia_sapling`, 1 × `minecraft:cherry_sapling`.

**Completion reward:** 12.5% chance to summon 1 × `minecraft:cow`; 12.5% chance to summon 1 × `minecraft:chicken`; 12.5% chance to summon 1 × `minecraft:sheep`; 12.5% chance to summon 1 × `minecraft:pig`.

**Failure penalties:** explosion strength 2, fire `true`, block damage `true`.

**Completion detail:** four separate `gateways:chanced` entries (12.5% each), rolled independently — not a guaranteed set.

### Gateway of the Mutant Monsters

Six waves, two of one mutant each — creeper, zombie, spider pig, snow golem, skeleton, enderman — with no wave modifiers and no wave rewards. Completion gives one entity-loot roll for each of the six.

**ID** `gateways:mutant_monsters_gate` · **Size** large · **Waves** 6 · **Mobs** 12 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/mutant_monsters_gate.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (2) | 2 × `mutantmonsters:mutant_creeper` | — | 300 / 8000 |
| W2 (2) | 2 × `mutantmonsters:mutant_zombie` | — | 300 / 8000 |
| W3 (2) | 2 × `mutantmonsters:spider_pig` | — | 300 / 8000 |
| W4 (2) | 2 × `mutantmonsters:mutant_snow_golem` | — | 300 / 8000 |
| W5 (2) | 2 × `mutantmonsters:mutant_skeleton` | — | 300 / 8000 |
| W6 (2) | 2 × `mutantmonsters:mutant_enderman` | — | 300 / 8000 |

**Wave rewards:** W1 — none; W2 — none; W3 — none; W4 — none; W5 — none; W6 — none.

**Completion reward:** 1 roll of `mutantmonsters:mutant_creeper` loot; 1 roll of `mutantmonsters:mutant_zombie` loot; 1 roll of `mutantmonsters:spider_pig` loot; 1 roll of `mutantmonsters:mutant_snow_golem` loot; 1 roll of `mutantmonsters:mutant_skeleton` loot; 1 roll of `mutantmonsters:mutant_enderman` loot.

**Failure penalties:** none.

### Gateway of the Pillager Raid

Six illager waves: pillagers and vindicators first, with ravagers, witches and an evoker arriving later. W6 is the only wave with two ravagers; the W5 ravager carries a pillager passenger in its NBT. **W4's max wave time is 750 ticks**, not the 1250 of the other waves.

**ID** `gateways:pillager_raid_gate` · **Size** medium · **Waves** 6 · **Mobs** 57 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/pillager_raid_gate.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (6) | 5 × `minecraft:pillager` + 1 × `minecraft:vindicator` | — | 150 / 1250 |
| W2 (7) | 4 × `minecraft:pillager` + 3 × `minecraft:vindicator` | max health ×1.33 · armor +2.5 · attack damage ×1.33 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 1250 |
| W3 (7) | 4 × `minecraft:pillager` + 1 × `minecraft:vindicator` + 1 × `minecraft:ravager` + 1 × `minecraft:witch` | max health ×1.66 · armor +4 · attack damage ×1.5 · knockback resistance +0.1 · movement speed ×1.1 | 150 / 1250 |
| W4 (10) | 5 × `minecraft:pillager` + 2 × `minecraft:vindicator` + 3 × `minecraft:witch` | max health ×1.85 · armor +5 · attack damage ×1.66 · knockback resistance +0.15 · movement speed ×1.15 | 150 / 750 |
| W5 (13) | 5 × `minecraft:pillager` + 5 × `minecraft:vindicator` + 1 × `minecraft:witch` + 1 × `minecraft:evoker` + 1 × `minecraft:ravager` (NBT `{Passengers:[{id:pillager}]}`) | max health ×2.25 · armor +6 · attack damage ×1.85 · knockback resistance +0.2 · movement speed ×1.2 | 150 / 1250 |
| W6 (14) | 5 × `minecraft:pillager` + 5 × `minecraft:vindicator` + 2 × `minecraft:ravager` + 1 × `minecraft:witch` + 1 × `minecraft:evoker` | max health ×2.25 · armor +6 · attack damage ×1.85 · knockback resistance +0.2 · movement speed ×1.2 | 150 / 1250 |

**Special entries:**

- W5 × 1 `minecraft:ravager` — NBT `{Passengers:[{id:pillager}]}`; entry type `forge:nbt`.

**Wave rewards:** W1 — 5 rolls of `minecraft:pillager` loot; 1 roll of `minecraft:vindicator` loot; W2 — 4 rolls of `minecraft:pillager` loot; 3 rolls of `minecraft:vindicator` loot; W3 — 4 rolls of `minecraft:pillager` loot; 1 roll of `minecraft:vindicator` loot; 1 roll of `minecraft:ravager` loot; 1 roll of `minecraft:witch` loot; W4 — 5 rolls of `minecraft:pillager` loot; 2 rolls of `minecraft:vindicator` loot; 3 rolls of `minecraft:witch` loot; W5 — 6 rolls of `minecraft:pillager` loot; 5 rolls of `minecraft:vindicator` loot; 1 roll of `minecraft:witch` loot; 1 roll of `minecraft:evoker` loot; 1 roll of `minecraft:ravager` loot; W6 — 5 rolls of `minecraft:pillager` loot; 5 rolls of `minecraft:vindicator` loot; 2 rolls of `minecraft:ravager` loot; 1 roll of `minecraft:witch` loot; 1 roll of `minecraft:evoker` loot.

**Completion reward:** 29 rolls of `minecraft:pillager` loot; 17 rolls of `minecraft:vindicator` loot; 4 rolls of `minecraft:ravager` loot; 6 rolls of `minecraft:witch` loot; 2 rolls of `minecraft:evoker` loot.

**Failure penalties:** none.

**W4–W6 modifiers:** W5 and W6 share the same top ladder step (max health ×2.25, armor +6, attack damage ×1.85, knockback resistance +0.2, movement speed ×1.2).

### Gateway of Ignis Easy

The pack's **easier Ignis trial** — three waves: blazes, then ignited revenants, then **Ignis** with revenants and blazes. It is separate from More Gateways' harder `cataclysm_ignis` ("Gateway of Ignis"). The W2 reward is blaze loot even though the wave spawns revenants, and the completion list names ghast twice.

**ID** `gateways:trials_of_ignis` · **Size** large · **Waves** 3 · **Mobs** 13 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/trials_of_ignis.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (5) | 5 × `minecraft:blaze` | — | 150 / 10000 |
| W2 (2) | 2 × `cataclysm:ignited_revenant` | max health ×1.15 · armor +2 · attack damage ×1.15 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 10000 |
| W3 (6) | 1 × `cataclysm:ignis` + 2 × `cataclysm:ignited_revenant` + 3 × `minecraft:blaze` | — | 240 / 18000 |

**Wave rewards:** W1 — 10 rolls of `minecraft:blaze` loot; W2 — 15 rolls of `minecraft:blaze` loot; W3 — 1 roll of `cataclysm:ignis` loot.

**Completion reward:** 25 rolls of `minecraft:blaze` loot; 8 rolls of `minecraft:ghast` loot; 8 rolls of `minecraft:hoglin` loot; 8 rolls of `minecraft:ghast` loot; 8 rolls of `minecraft:piglin` loot.

**Failure penalties:** none.

**Completion list quirk:** the five completion entries are 25 × blaze, 8 × ghast, 8 × hoglin, **8 × ghast again**, 8 × piglin.

### Gateway of the Ancient Remnant

Three waves ending in **the Ancient Remnant** itself (`has_necklace: 1b`): husks and skeletons, then husks with koboletons, then 5 + 5 + the boss. No wave modifiers.

**ID** `gateways:trials_of_the_ancient_remnant` · **Size** large · **Waves** 3 · **Mobs** 41 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/trials_of_the_ancient_remnant.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 5 × `minecraft:husk` + 5 × `minecraft:skeleton` | — | 300 / 8000 |
| W2 (20) | 10 × `minecraft:husk` + 10 × `cataclysm:koboleton` | — | 300 / 10000 |
| W3 (11) | 5 × `minecraft:husk` + 5 × `cataclysm:koboleton` + 1 × `cataclysm:ancient_remnant` (NBT `{has_necklace: 1b}`) | — | 500 / 18000 |

**Special entries:**

- W3 × 1 `cataclysm:ancient_remnant` — NBT `{has_necklace: 1b}`; entry type `forge:nbt`.

**Wave rewards:** W1 — 10 rolls of `minecraft:husk` loot; 10 rolls of `minecraft:skeleton` loot; W2 — 20 rolls of `minecraft:husk` loot; 20 rolls of `cataclysm:koboleton` loot; W3 — 1 roll of `cataclysm:ancient_remnant` loot.

**Completion reward:** 25 rolls of `minecraft:husk` loot; 8 rolls of `minecraft:skeleton` loot; 8 rolls of `cataclysm:koboleton` loot; 1 roll of `cataclysm:ancient_remnant` loot.

**Failure penalties:** none.

### Gateway of the Harbinger

Three waves ending in **the Harbinger** itself (`Is_Act: 1b`): blazes and wither skeletons in every wave (5 + 5, 10 + 10, then 5 + 5 + the boss). No wave modifiers.

**ID** `gateways:trials_of_the_harbinger` · **Size** large · **Waves** 3 · **Mobs** 41 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/trials_of_the_harbinger.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 5 × `minecraft:blaze` + 5 × `minecraft:wither_skeleton` | — | 300 / 8000 |
| W2 (20) | 10 × `minecraft:blaze` + 10 × `minecraft:wither_skeleton` | — | 300 / 10000 |
| W3 (11) | 5 × `minecraft:wither_skeleton` + 5 × `minecraft:blaze` + 1 × `cataclysm:the_harbinger` (NBT `{Is_Act: 1b}`) | — | 1000 / 18000 |

**Special entries:**

- W3 × 1 `cataclysm:the_harbinger` — NBT `{Is_Act: 1b}`; entry type `forge:nbt`.

**Wave rewards:** W1 — 10 rolls of `minecraft:wither_skeleton` loot; 10 rolls of `minecraft:blaze` loot; W2 — 20 rolls of `minecraft:wither_skeleton` loot; 20 rolls of `minecraft:blaze` loot; W3 — 1 roll of `cataclysm:the_harbinger` loot.

**Completion reward:** 25 rolls of `minecraft:blaze` loot; 8 rolls of `minecraft:stray` loot; 8 rolls of `minecraft:skeleton` loot; 8 rolls of `minecraft:wither_skeleton` loot.

**Failure penalties:** none.

### Gateway of the Twilight Forest

Eight waves, **one Twilight Forest boss per wave**, in the order Naga → Lich → Minoshroom → Hydra → Knight Phantom → Ur-Ghast → Alpha Yeti → Snow Queen. No wave modifiers and no wave rewards; completing gives one roll of Snow Queen loot.

**ID** `gateways:twilight_forest_gate` · **Size** large · **Waves** 8 · **Mobs** 8 · **Condition:** none · **Rules:** `allow_discarding: true`, `player_damage_only: true` (pack rules; rest default) · **File:** `kubejs/data/gateways/gateways/twilight_forest_gate.json`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (1) | 1 × `twilightforest:naga` | — | 300 / 8000 |
| W2 (1) | 1 × `twilightforest:lich` | — | 300 / 8000 |
| W3 (1) | 1 × `twilightforest:minoshroom` | — | 300 / 8000 |
| W4 (1) | 1 × `twilightforest:hydra` | — | 300 / 8000 |
| W5 (1) | 1 × `twilightforest:knight_phantom` | — | 300 / 8000 |
| W6 (1) | 1 × `twilightforest:ur_ghast` | — | 300 / 8000 |
| W7 (1) | 1 × `twilightforest:alpha_yeti` | — | 300 / 8000 |
| W8 (1) | 1 × `twilightforest:snow_queen` | — | 300 / 8000 |

**Wave rewards:** W1 — none; W2 — none; W3 — none; W4 — none; W5 — none; W6 — none; W7 — none; W8 — none.

**Completion reward:** 1 roll of `twilightforest:snow_queen` loot.

**Failure penalties:** none.

## Gateways to Eternity gates (7)

### Blaze Gateway

The mod's small five-wave Blaze gate: 3 → 4 → 5 → 6 → 7 blazes. W5 gives **500 XP** instead of loot rolls; completion gives 75 blaze loot rolls.

**ID** `gateways:basic/blaze` · **Size** small · **Waves** 5 · **Mobs** 25 · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/basic/blaze.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (3) | 3 × `minecraft:blaze` | — | 100 / 800 |
| W2 (4) | 4 × `minecraft:blaze` | max health ×1.15 · armor +2 · attack damage ×1.15 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 800 |
| W3 (5) | 5 × `minecraft:blaze` | max health ×1.2 · armor +3 · attack damage ×1.2 · knockback resistance +0.15 · movement speed ×1.1 | 200 / 800 |
| W4 (6) | 6 × `minecraft:blaze` | max health ×1.25 · armor +5 · attack damage ×1.3 · knockback resistance +0.15 · movement speed ×1.15 | 280 / 1000 |
| W5 (7) | 7 × `minecraft:blaze` | max health ×1.35 · armor +5 · attack damage ×1.5 · knockback resistance +0.2 · movement speed ×1.15 | 340 / 1200 |

**Wave rewards:** W1 — 10 rolls of `minecraft:blaze` loot; W2 — 15 rolls of `minecraft:blaze` loot; W3 — 20 rolls of `minecraft:blaze` loot; W4 — 25 rolls of `minecraft:blaze` loot; W5 — 500 XP (orb size 25).

**Completion reward:** 75 rolls of `minecraft:blaze` loot.

**Failure penalties:** none.

### Enderman Gateway

The mod's small five-wave Enderman gate: 3 → 3 → 4 → 4 → 4 Endermen. **Every wave makes them 20% slower** (`movement speed ×0.8`). W5 adds the named **Flaming Enderman**; its reward is **500 XP** instead of loot rolls, and completion gives 100 Enderman loot rolls.

**ID** `gateways:basic/enderman` · **Size** small · **Waves** 5 · **Mobs** 18 · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/basic/enderman.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (3) | 3 × `minecraft:enderman` | movement speed ×0.8 | 100 / 800 |
| W2 (3) | 3 × `minecraft:enderman` | max health ×1.15 · armor +2 · attack damage ×1.15 · knockback resistance +0.05 · movement speed ×0.8 | 150 / 1200 |
| W3 (4) | 4 × `minecraft:enderman` | max health ×1.2 · armor +3 · attack damage ×1.2 · knockback resistance +0.15 · movement speed ×0.8 | 200 / 1400 |
| W4 (4) | 4 × `minecraft:enderman` | max health ×1.25 · armor +5 · attack damage ×1.3 · knockback resistance +0.15 · movement speed ×0.8 | 280 / 1600 |
| W5 (4) | 1 × `minecraft:enderman` — **Flaming Enderman** + 3 × `minecraft:enderman` | max health ×1.35 · armor +5 · attack damage ×1.5 · knockback resistance +0.2 · movement speed ×0.8 | 340 / 2000 |

**Special entries:**

- W5 × 1 `minecraft:enderman` — named **Flaming Enderman**; own modifiers: `minecraft:fire_resistance` effect, fire damage +4, max health +8; NBT `{"Fire":32767}`; `finalize_spawn: false`.

**Wave rewards:** W1 — 15 rolls of `minecraft:enderman` loot; W2 — 25 rolls of `minecraft:enderman` loot; W3 — 35 rolls of `minecraft:enderman` loot; W4 — 45 rolls of `minecraft:enderman` loot; W5 — 500 XP (orb size 25).

**Completion reward:** 100 rolls of `minecraft:enderman` loot.

**Failure penalties:** none.

### Slime Gateway

The mod's small five-wave slime gate. W1 is size 1, W2–W4 are size 3 (named Acidic and Magicbane variants), and W5 is a size-7 **Huge Slime** with two Magicbane and two Acidic slimes. W5 gives **500 XP** instead of loot rolls; completion gives 75 size-0 slime loot rolls.

**ID** `gateways:basic/slime` · **Size** small · **Waves** 5 · **Mobs** 17 · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/basic/slime.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (3) | 3 × `minecraft:slime` (size 1) | — | 100 / 800 |
| W2 (3) | 3 × `minecraft:slime` (size 3) | max health ×1.15 · armor +2 · attack damage ×1.15 · knockback resistance +0.05 · movement speed ×1.05 | 150 / 800 |
| W3 (3) | 3 × `minecraft:slime` — **Acidic Slime** | max health ×1.15 · armor +2 · attack damage ×1.1 · knockback resistance +0.15 · movement speed ×1.1 | 200 / 1200 |
| W4 (3) | 3 × `minecraft:slime` — **Magicbane Slime** | max health ×1.15 · armor +2 · attack damage ×1.1 · knockback resistance +0.1 · movement speed ×1.1 | 280 / 1800 |
| W5 (5) | 1 × `minecraft:slime` — **Huge Slime** + 2 × `minecraft:slime` — **Magicbane Slime** + 2 × `minecraft:slime` — **Acidic Slime** | armor +4 · knockback resistance +0.2 | 200 / 2600 |

**Special entries:**

- W1 × 3 `minecraft:slime` — NBT `{"Size":1}`; `finalize_spawn: false`.
- W2 × 3 `minecraft:slime` — NBT `{"Size":3}`; `finalize_spawn: false`.
- W3 × 3 `minecraft:slime` — named **Acidic Slime**; own modifiers: armor shred +0.5, fire damage +2; NBT `{"Size":3}`; `finalize_spawn: false`.
- W4 × 3 `minecraft:slime` — named **Magicbane Slime**; own modifiers: protection shred +0.5, cold damage +2; NBT `{"Size":3}`; `finalize_spawn: false`.
- W5 × 1 `minecraft:slime` — named **Huge Slime**; NBT `{"Size":7}`; `finalize_spawn: false`.
- W5 × 2 `minecraft:slime` — named **Magicbane Slime**; own modifiers: protection shred +0.5, cold damage +2; NBT `{"Size":3}`; `finalize_spawn: false`.
- W5 × 2 `minecraft:slime` — named **Acidic Slime**; own modifiers: armor shred +0.5, fire damage +2; NBT `{"Size":3}`; `finalize_spawn: false`.

**Wave rewards:** W1 — 5 rolls of `minecraft:slime` loot (NBT `{"Size":0}`); W2 — 7 rolls of `minecraft:slime` loot (NBT `{"Size":0}`); W3 — 15 rolls of `minecraft:slime` loot (NBT `{"Size":0}`); W4 — 12 rolls of `minecraft:slime` loot (NBT `{"Size":0}`); W5 — 500 XP (orb size 25).

**Completion reward:** 75 rolls of `minecraft:slime` loot (NBT `{"Size":0}`).

**Failure penalties:** none.

**Named slimes:** **Acidic Slime** (size 3) carries `armor shred +0.5` and `fire damage +2`; **Magicbane Slime** (size 3) carries `protection shred +0.5` and `cold damage +2`; **Huge Slime** (size 7) has no own modifiers. All named slimes have `finalize_spawn: false`.

### Gateway of the Emerald Grove

The Gateways to Eternity jar's own four-wave **Emerald Grove** (the larger version beside the pack's `emerald_grove_easy`). Zombies and spiders lead to the named **Necrotic Farmer**; item rewards follow every wave and completion summons six each of cow, chicken, sheep and pig.

**ID** `gateways:emerald_grove` · **Size** medium · **Waves** 4 · **Mobs** 23 · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/emerald_grove.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (5) | 5 × `minecraft:zombie` | max health ×1.25 | 200 / 1000 |
| W2 (5) | 5 × `minecraft:spider` | max health ×1.2 · movement speed ×1.05 · armor +4 · attack damage +2.5 · armor pierce +2 | 200 / 1000 |
| W3 (7) | 5 × `minecraft:zombie` + 2 × `minecraft:spider` | max health ×1.35 · movement speed ×1.15 · armor +5 · attack damage +2.5 · armor pierce +3 · life steal +0.1 | 200 / 1000 |
| W4 (6) | 1 × `minecraft:zombie_villager` — **Necrotic Farmer** + 3 × `minecraft:zombie` + 2 × `minecraft:spider` | max health ×1.4 · knockback resistance +0.5 · armor +5 · attack damage +4 · armor pierce +3 · life steal +0.1 | 200 / 1200 |

**Special entries:**

- W4 × 1 `minecraft:zombie_villager` — named **Necrotic Farmer**; own modifiers: gear set `gateways:iron`; NBT `{"VillagerData":{"profession":"minecraft:farmer"}}`; `finalize_spawn: false`.

**Wave rewards:** W1 — 16 × `minecraft:hay_block`; W2 — 16 × `minecraft:cactus`, 16 × `minecraft:sugar_cane`, 16 × `minecraft:bamboo`; W3 — 32 × `minecraft:carrot`, 32 × `minecraft:potato`, 32 × `minecraft:apple`, 32 × `minecraft:beetroot`; W4 — 16 × `minecraft:oak_sapling`, 16 × `minecraft:birch_sapling`, 16 × `minecraft:spruce_sapling`, 16 × `minecraft:dark_oak_sapling`, 16 × `minecraft:acacia_sapling`, 16 × `minecraft:cherry_sapling`.

**Completion reward:** summons 6 × `minecraft:cow`; summons 6 × `minecraft:chicken`; summons 6 × `minecraft:sheep`; summons 6 × `minecraft:pig`.

**Failure penalties:** explosion strength 2, fire `true`, block damage `true`.

### Endless Blaze Gateway

The mod's **endless** Blaze gate. It has no fixed wave list: a base wave repeats, changing as it goes.

**ID** `gateways:endless/blaze` · **Size** medium · **Type** `gateways:endless` · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/endless/blaze.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Base wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| Base | 3 × `minecraft:blaze` | — | 100 / 800 |

**Base wave rewards:** 10 rolls of `minecraft:blaze` loot.

**Endless modifiers:**

1. every 3 waves, max 10 times (`gateways:after_every_n_waves`) — adds 3 × `minecraft:blaze`; adds rewards: 10 rolls of `minecraft:blaze` loot; max_wave_time -40 ticks; setup_time -10 ticks.
2. every 5 waves, max 3 times (`gateways:after_every_n_waves`) — adds wave modifiers: max health ×1.15.

**Boss event:** `name_plate` · **Spawn algorithm:** `gateways:inward_spiral` · **Failure penalties:** none · **Completion reward:** none.

### Gateway of the Hellish Fortress

The mod's large four-wave Nether fortress gate — 52 mobs across four waves. Zombified piglins, wither skeletons and blazes; W3 and W4 add named **Withered Rangers** (wither skeletons with a bow and chainmail), and W4 adds the named **Butcher** (a piglin brute with a golden axe and gold armour).

**ID** `gateways:hellish_fortress` · **Size** large · **Waves** 4 · **Mobs** 52 · **Condition:** none · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/hellish_fortress.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (8) | 5 × `minecraft:zombified_piglin` + 3 × `minecraft:wither_skeleton` | — | 100 / 600 |
| W2 (16) | 8 × `minecraft:zombified_piglin` + 5 × `minecraft:wither_skeleton` + 3 × `minecraft:blaze` | max health ×1.1 · movement speed ×1.05 · fire damage +2 | 200 / 1200 |
| W3 (19) | 8 × `minecraft:zombified_piglin` + 5 × `minecraft:wither_skeleton` + 3 × `minecraft:wither_skeleton` — **Withered Ranger** + 3 × `minecraft:blaze` | max health ×1.15 · movement speed ×1.05 · fire damage +3 · arrow damage +0.1 · life steal +0.1 | 400 / 1600 |
| W4 (9) | 1 × `minecraft:piglin_brute` — **Butcher** + 5 × `minecraft:wither_skeleton` — **Withered Ranger** + 3 × `minecraft:blaze` | max health ×1.25 · knockback resistance +0.5 · armor +3 · fire damage +4 · life steal +0.1 | 400 / 2400 |

**Special entries:**

- W3 × 3 `minecraft:wither_skeleton` — named **Withered Ranger**; own modifiers: gear set `gateways:chain_with_bow`, arrow damage ×1.2 base; `finalize_spawn: false`.
- W4 × 1 `minecraft:piglin_brute` — named **Butcher**; own modifiers: gear set `gateways:gold_with_axe`, max health +30, armor shred +0.5, protection shred +0.25, attack knockback +2.5, knockback resistance +0.25, life steal +0.1; NBT `{"IsImmuneToZombification":true}`; `finalize_spawn: false`.
- W4 × 5 `minecraft:wither_skeleton` — named **Withered Ranger**; own modifiers: gear set `gateways:chain_with_bow`, arrow damage ×1.2 base; `finalize_spawn: false`.

**Wave rewards:** W1 — 10 rolls of `minecraft:zombified_piglin` loot; 10 rolls of `minecraft:wither_skeleton` loot; W2 — 15 rolls of `minecraft:zombified_piglin` loot; 15 rolls of `minecraft:wither_skeleton` loot; 10 rolls of `minecraft:blaze` loot; W3 — 15 rolls of `minecraft:zombified_piglin` loot; 30 rolls of `minecraft:wither_skeleton` loot; 15 rolls of `minecraft:blaze` loot; W4 — 20 rolls of `minecraft:piglin_brute` loot; 40 rolls of `minecraft:wither_skeleton` loot; 40 rolls of `minecraft:blaze` loot.

**Completion reward:** 10 rolls of loot table `minecraft:chests/nether_bridge`; 1 × `minecraft:spawner` (with NBT).

**Failure penalties:** explosion strength 4, fire `true`, block damage `true`; summons 2 × `minecraft:blaze`.

**Spawner detail:** the `minecraft:spawner` item's `BlockEntityTag` spawns `minecraft:wither_skeleton`, with display name "Wither Skeleton Spawner".

### Gateway of Overworldian Nights

The mod's medium four-wave undead gate — 59 mobs. Zombies, skeletons, spiders, creepers and a witch; **W4 replaces the spiders with five named Undead Legionnaires**. Its only rule change is `allow_discarding: true`; the failure penalty is blindness plus two witches.

**ID** `gateways:overworldian_nights` · **Size** medium · **Waves** 4 · **Mobs** 59 · **Condition:** none · **Rules:** `allow_discarding: true` (rest default) · **File:** `data/gateways/gateways/overworldian_nights.json` in `GatewaysToEternity-1.20.1-4.2.6.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 5 × `minecraft:zombie` + 3 × `minecraft:skeleton` + 1 × `minecraft:spider` + 1 × `minecraft:creeper` | — | 100 / 1000 |
| W2 (19) | 8 × `minecraft:zombie` + 5 × `minecraft:skeleton` + 3 × `minecraft:spider` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` | max health ×1.1 · movement speed ×1.05 | 400 / 1000 |
| W3 (19) | 8 × `minecraft:zombie` + 5 × `minecraft:skeleton` + 3 × `minecraft:spider` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` | max health ×1.15 · movement speed ×1.05 · attack damage +2.5 · arrow damage +0.1 · life steal +0.1 | 400 / 1600 |
| W4 (11) | 5 × `minecraft:zombie` — **Undead Legionnaire** + 3 × `minecraft:skeleton` + 2 × `minecraft:creeper` + 1 × `minecraft:witch` | max health ×1.25 · knockback resistance +0.5 · armor +3 · attack damage +3 · armor pierce +3 · life steal +0.1 | 400 / 2000 |

**Special entries:**

- W4 × 5 `minecraft:zombie` — named **Undead Legionnaire**; own modifiers: gear set `gateways:iron_with_diamond`; `finalize_spawn: false`.

**Wave rewards:** W1 — 10 rolls of `minecraft:zombie` loot; 10 rolls of `minecraft:skeleton` loot; 5 rolls of `minecraft:spider` loot; 5 rolls of `minecraft:creeper` loot; W2 — 15 rolls of `minecraft:zombie` loot; 15 rolls of `minecraft:skeleton` loot; 10 rolls of `minecraft:spider` loot; 10 rolls of `minecraft:creeper` loot; 10 rolls of `minecraft:witch` loot; W3 — 15 rolls of `minecraft:zombie` loot; 15 rolls of `minecraft:skeleton` loot; 15 rolls of `minecraft:spider` loot; 15 rolls of `minecraft:creeper` loot; 25 rolls of `minecraft:witch` loot; W4 — 20 rolls of `minecraft:zombie` loot; 20 rolls of `minecraft:skeleton` loot; 20 rolls of `minecraft:spider` loot; 20 rolls of `minecraft:creeper` loot; 30 rolls of `minecraft:witch` loot.

**Completion reward:** 10 rolls of loot table `minecraft:chests/simple_dungeon`.

**Failure penalties:** `minecraft:blindness` for 400 ticks; summons 2 × `minecraft:witch`.

## Gateways To Eternity More Gateways (6 files, 2 registered)

### Gateway of The Cataclysmic End

More Gateways' large three-wave Cataclysm end gate: Endermen and Endermaptera, then an Ender Golem, then the **Ender Guardian** with five Endermaptera. The Ender Guardian entry carries its own copy of the wave's three modifiers (`max health ×1.5`, `attack damage ×1.2`, `armor pierce +5`).

**ID** `gateways:cataclysm_ender` · **Size** large · **Waves** 3 · **Mobs** 17 · **Condition:** `forge:mod_loaded` → mod `cataclysm` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/cataclysm_ender.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 5 × `minecraft:enderman` + 5 × `cataclysm:endermaptera` | max health ×1.1 | 100 / 1200 |
| W2 (1) | 1 × `cataclysm:ender_golem` | max health ×1.15 | 200 / 1800 |
| W3 (6) | 1 × `cataclysm:ender_guardian` + 5 × `cataclysm:endermaptera` | max health ×1.5 · attack damage ×1.2 · armor pierce +5 | 400 / 6000 |

**Special entries:**

- W3 × 1 `cataclysm:ender_guardian` — own modifiers: max health ×1.5, attack damage ×1.2, armor pierce +5; `finalize_spawn: false`.

**Wave rewards:** W1 — 5 rolls of `minecraft:enderman` loot; 5 rolls of `cataclysm:endermaptera` loot; W2 — 2 rolls of `cataclysm:ender_golem` loot; W3 — 3 rolls of `cataclysm:ender_guardian` loot; 15 rolls of `cataclysm:endermaptera` loot.

**Completion reward:** 2 rolls of loot table `minecraft:chests/cataclysm_ender`.

**Failure penalties:** explosion strength 8, fire `true`, block damage `true`; summons 10 × `cataclysm:endermaptera`.

**Note:** the `cataclysm:ender_guardian` entry's own modifier list repeats the wave's three modifiers.

### Gateway of Ignis

More Gateways' large three-wave **Gateway of Ignis** — the harder Cataclysm gate, separate from the pack's `trials_of_ignis` ("Gateway of Ignis Easy"). Ten ignited berserkers, eight ignited revenants, then **Ignis** with five revenants.

**ID** `gateways:cataclysm_ignis` · **Size** large · **Waves** 3 · **Mobs** 24 · **Condition:** `forge:mod_loaded` → mod `cataclysm` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/cataclysm_ignis.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 10 × `cataclysm:ignited_berserker` | max health ×1.1 | 100 / 1200 |
| W2 (8) | 8 × `cataclysm:ignited_revenant` | max health ×1.3 · movement speed ×1.1 | 200 / 1800 |
| W3 (6) | 1 × `cataclysm:ignis` + 5 × `cataclysm:ignited_revenant` | max health ×1.5 · attack damage ×1.2 · armor pierce +5 | 400 / 6000 |

**Special entries:**

- W3 × 1 `cataclysm:ignis` — `finalize_spawn: false`.

**Wave rewards:** W1 — 10 rolls of `cataclysm:ignited_berserker` loot; W2 — 10 rolls of `cataclysm:ignited_revenant` loot; W3 — 4 rolls of `cataclysm:ignis` loot; 15 rolls of `cataclysm:ignited_revenant` loot.

**Completion reward:** 2 rolls of loot table `minecraft:chests/cataclysm_ignis`.

**Failure penalties:** explosion strength 8, fire `true`, block damage `true`; summons 5 × `cataclysm:ignited_berserker`.

**Named entry:** `cataclysm:ignis` (W3) has `finalize_spawn: false` and no own modifiers.

### More Gateways files that do not load (4)

These four files sit in `gatewaysmg1.20.1-1.1.1.jar` and are skipped at load because their `forge:mod_loaded` condition names a mod that is not in the 0.0.53.3 instance. Their waves are listed here for completeness; none can be opened in this pack.

### Gateway of The Nether Animals

More Gateways file — **not registered in 0.0.53.3** because its `forge:mod_loaded` condition requires `alexsmobs`, which is not installed.

**ID** `gateways:alexs_hell` · **Size** large · **Waves** 4 · **Mobs** 32 · **Condition:** `forge:mod_loaded` → mod `alexsmobs` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/alexs_hell.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 10 × `alexsmobs:dropbear` | — | 100 / 600 |
| W2 (8) | 8 × `alexsmobs:crimson_mosquito` | max health ×1.2 | 200 / 1200 |
| W3 (8) | 8 × `alexsmobs:straddler` | max health ×1.3 · movement speed ×1.15 | 400 / 1600 |
| W4 (6) | 1 × `alexsmobs:warped_mosco` + 5 × `alexsmobs:crimson_mosquito` | max health ×1.4 · armor +5 · armor pierce +3 | 400 / 2400 |

**Special entries:**

- W4 × 1 `alexsmobs:warped_mosco` — `finalize_spawn: false`.

**Wave rewards:** W1 — 10 rolls of `alexsmobs:dropbear` loot; W2 — 10 rolls of `alexsmobs:crimson_mosquito` loot; W3 — 10 rolls of `alexsmobs:straddler` loot; W4 — 20 rolls of `alexsmobs:warped_mosco` loot; 15 rolls of `alexsmobs:crimson_mosquito` loot.

**Completion reward:** 10 rolls of loot table `minecraft:chests/end_city_treasure`.

**Failure penalties:** explosion strength 5, fire `false`, block damage `true`; summons 5 × `alexsmobs:crimson_mosquito`.

### Gateway of The Undead Missionary

More Gateways file — **not registered in 0.0.53.3** because its `forge:mod_loaded` condition requires `born_in_chaos_v1`, which is not installed.

**ID** `gateways:born_zombie` · **Size** large · **Waves** 4 · **Mobs** 27 · **Condition:** `forge:mod_loaded` → mod `born_in_chaos_v1` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/born_zombie.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 10 × `born_in_chaos_v1:barrel_zombie` | — | 100 / 600 |
| W2 (8) | 8 × `born_in_chaos_v1:zombie_lumberjack` | max health ×1.2 | 200 / 1200 |
| W3 (5) | 1 × `born_in_chaos_v1:zombie_bruiser` + 4 × `born_in_chaos_v1:zombie_lumberjack` | max health ×1.3 · attack damage ×1.1 | 400 / 2400 |
| W4 (4) | 1 × `born_in_chaos_v1:missioner` + 3 × `born_in_chaos_v1:zombie_bruiser` | max health ×1.5 · attack damage ×1.1 · armor +5 | 400 / 4000 |

**Wave rewards:** W1 — 10 rolls of `born_in_chaos_v1:barrel_zombie` loot; W2 — 10 rolls of `born_in_chaos_v1:zombie_lumberjack` loot; W3 — 5 rolls of `born_in_chaos_v1:zombie_bruiser` loot; W4 — 5 rolls of `born_in_chaos_v1:missioner` loot; 10 rolls of `born_in_chaos_v1:zombie_bruiser` loot.

**Completion reward:** 8 rolls of loot table `minecraft:chests/end_city_treasure`.

**Failure penalties:** explosion strength 6, fire `false`, block damage `true`; summons 8 × `born_in_chaos_v1:zombie_lumberjack`.

### Gateway of the Deeper Dark

More Gateways file — **not registered in 0.0.53.3** because its `forge:mod_loaded` condition requires `deeperdarker`, which is not installed.

**ID** `gateways:deeperdarker` · **Size** large · **Waves** 4 · **Mobs** 28 · **Condition:** `forge:mod_loaded` → mod `deeperdarker` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/deeperdarker.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (10) | 10 × `deeperdarker:sculk_snapper` | — | 100 / 600 |
| W2 (8) | 8 × `deeperdarker:shattered` | max health ×1.2 | 200 / 1200 |
| W3 (5) | 1 × `deeperdarker:stalker` + 4 × `deeperdarker:shattered` | max health ×1.3 · attack damage ×1.1 | 400 / 2400 |
| W4 (5) | 2 × `deeperdarker:stalker` + 3 × `deeperdarker:shriek_worm` | max health ×1.5 · attack damage ×1.1 · armor +5 | 400 / 4000 |

**Special entries:**

- W4 × 2 `deeperdarker:stalker` — `finalize_spawn: false`.

**Wave rewards:** W1 — 10 rolls of `deeperdarker:sculk_snapper` loot; W2 — 10 rolls of `deeperdarker:shattered` loot; W3 — 5 rolls of `deeperdarker:stalker` loot; W4 — 5 rolls of `deeperdarker:stalker` loot; 10 rolls of `deeperdarker:shriek_worm` loot.

**Completion reward:** 15 rolls of loot table `minecraft:chests/end_city_treasure`.

**Failure penalties:** explosion strength 6, fire `false`, block damage `true`; summons 8 × `deeperdarker:shattered`.

### Gateway of The Blue Flame

More Gateways file — **not registered in 0.0.53.3** because its `forge:mod_loaded` condition requires `netherexp`, which is not installed.

**ID** `gateways:netherexp` · **Size** medium · **Waves** 3 · **Mobs** 15 · **Condition:** `forge:mod_loaded` → mod `netherexp` · **Rules:** mod defaults (`spawn_range` 8, `leash_range` 32, `remove_mobs_on_failure` true, the rest false) · **File:** `data/gateways/gateways/netherexp.json` in `gatewaysmg1.20.1-1.1.1.jar`

| Wave | Spawns | Wave modifiers | Setup / max (ticks) |
|---|---|---|---|
| W1 (6) | 6 × `netherexp:apparition` | — | 80 / 800 |
| W2 (5) | 5 × `netherexp:vessel` | — | 100 / 1000 |
| W3 (4) | 4 × `netherexp:banshee` | — | 120 / 1200 |

**Wave rewards:** W1 — 5 rolls of `netherexp:apparition` loot; W2 — 5 rolls of `netherexp:vessel` loot; W3 — 5 rolls of `netherexp:banshee` loot.

**Completion reward:** 5 rolls of loot table `minecraft:chests/nether_bridge`.

**Failure penalties:** explosion strength 4, fire `true`, block damage `false`; summons 4 × `netherexp:apparition`.

## Sources

| Source | Supports |
|---|---|
| Pack gate files `kubejs/data/gateways/gateways/*.json` (34 files) | All 34 pack gate waves, mobs, modifiers, timers, rewards, rules and conditions |
| `GatewaysToEternity-1.20.1-4.2.6.jar` → `data/gateways/gateways/*.json` (7), `data/gateways/gear_sets/*.json`, `assets/gateways/lang/en_us.json` | The 7 base gates, gear set contents, display names |
| `gatewaysmg1.20.1-1.1.1.jar` (More Gateways 1.1.1) → `data/gateways/gateways/*.json` (6), `assets/gateways/lang/en_us.json`, `META-INF/mods.toml` | The 6 More Gateways files, display names, mod id `moregateways` |
| `kubejs/assets/gateways/lang/en_us.json` | Pack display names for the 34 pack gates |
| `GatewaysToEternity-1.20.1-4.2.6.jar` bytecode: `NormalGateway.class`, `GateRules.class`, `Wave.class`, `WaveEntity$StandardWaveEntity.class`, `WaveModifier$AttributeModifier.class`, `EndlessGateway.class` | Codec fields, count default 1 (range 1–256), `finalize_spawn` default true, `GateRules` defaults, `MULTIPLY_TOTAL`/`ADDITION` names, no `completion_xp` field |
| `Placebo-1.20.1-8.6.3.jar` → `DynamicRegistry.class`, `PlaceboCodecs.class` | `forge:mod_loaded` condition check; case-insensitive enum codec |
| `logs/latest.log` (23 Dec 2026 12:55:04) | `Registered 43 gateways.`; mod list confirms `moregateways 1.1.1` and `gateways 4.2.6` |
| `mods/` folder (0.0.53.3 instance) | No jar with mod id `alexsmobs`, `born_in_chaos_v1`, `deeperdarker` or `netherexp`; `cataclysm` and the Thermal series are present |

## Related

- [[NPCs]] — the mob section index
- [[Mob spawners]] — physical, digital and simulated mob farms
- [[Mutant Monsters]] — the mobs in [[#Gateway of the Mutant Monsters]]
- [[Sources]] — the vault's full source list

Back to [[Home]].
