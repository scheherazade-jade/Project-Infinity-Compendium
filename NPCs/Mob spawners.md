---
type: reference
title: Mob spawners
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mobs
  - mob-farm
  - guide
---

# Mob spawners

A design note, not a block. It answers two questions in Project Infinity 0.1: **what makes mobs fastest**, and **how do you build it around a chosen mob**? There are three kinds of answer: an upgraded **physical spawner** (Apotheosis, Mob Grinding Utils, Ender IO, Industrial Foregoing), a **digital spawner** that reads a real spawner but never spawns a mob (Insane AE2 Addons' Spawner Extractor and Mob Farm), and a **kill simulator** that needs no spawner at all (Hostile Neural Networks, Woot Revived).

Nothing on this page was measured in a running world. Numbers come from the mod source and jars plus the 0.0.53.3 pack files; arithmetic on those constants is labelled **My inference**.

> [!info] Sourced — the pack's own advice
> The pack's FAQ says classic natural-spawn farms are hard to make foolproof because modded mobs have unusual movement rules, recommends combining fast vector plates with fans and thicker walls, and names **Hostile Neural Networks, Woot, Crazy AE2 Addons, or Apotheosis spawner-based farms** as the alternatives to a natural-spawn or cursed-earth farm. It also warns to claim the farm's chunks or turn mob griefing off. Source: `overrides/kubejs/assets/kubejs/guides/kubejs/guide/faq/10.faq_mob_farm_issues.md` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip).
>
> The FAQ's "Crazy AE2 Addons" mob farm is the **Spawner Extractor / Mob Farm Controller** pipeline. In 0.0.53.3 those blocks live in **Insane AE2 Addons 3.2.5** (`insaneae2addons:` ids), not in Crazy AE2 Addons 3.2.5 — the quest chapter and old guide still call it Crazy AE2. See the name note under [[#The digital mob generator — Insane AE2 Addons]].

## At a glance

| Route | Real mobs? | Throughput | Gate |
|---|---|---|---|
| **Apotheosis spawner** + Mob Masher | Yes | Up to **16 spawn attempts/s** per spawner when fully modified (My inference); ~**0.16 mobs/s** untouched | A vanilla spawner, Silk Touch, a spawn egg, modifier items |
| **Insane AE2 Addons** Spawner Extractor → Mob Farm | **No** | Extractor **1–5 mob keys/s**; Mob Farm **16–64 simulated kills/s** | Entropy Cradle for the controller, mob cell research for storage |
| **Mob Grinding Utils** Entity Spawner | Yes | One mob per completed **100-progress** operation — **0.2/s** base, up to **~1.18/s** with **5** XP Speed Upgrades (slot cap; My inference) | Spawn egg + Solid XP Jelly Babies + a **redstone signal** |
| **Ender IO** Powered Spawner | Yes | **4 mobs per cycle**, packs down at **2 entities in range** (pack config) | Broken Spawner, soularium, ensouled chassis |
| **Industrial Foregoing** Mob Duplicator | Yes | One operation per **62 ticks** at base; **12 mB essence per HP**, **5,000 FE** per op | Mob Imprisonment Tool + essence + FE |
| **Hostile Neural Networks** / **Woot** | **No** | Model / fuel driven | Kills to train a model, or a Mob Shard |
| **Draconic Evolution** Stabilized Spawner | Yes | 4 / 6 / 8 / 12 per cycle by tier | **No recipe in this pack** — see the trap below |

---

## The quick physical spawner — Apotheosis

Apotheosis 7.4.8 keeps the spawner module enabled in this pack. It replaces the vanilla monster spawner block with its own block entity, so a dungeon spawner becomes editable: it can be picked up, retyped with a spawn egg, and tuned with **Spawner Modifiers**.

### Getting and moving a spawner

- **Mine a vanilla monster spawner with Silk Touch.** The pack keeps `Spawner Silk Level = 1` and `Spawner Silk Damage = 100`: Silk Touch I is enough, and the tool takes **100 durability** (the break's own 1 plus an extra 99 in the mod code). Breaking without Silk Touch drops nothing, as in vanilla.
- **The item keeps the spawner's data.** The dropped spawner carries the `BlockEntityTag` — its mob and every modifier already applied — and restores it when placed. Shift-hover the item in the inventory to read its stats. This makes tuned spawners movable without losing their settings.
- **Retexture the mob with a spawn egg.** Right-click the spawner with a spawn egg; Apotheosis sets the spawn to that mob. The pack's `Banned Mobs` list is empty, so no mob is blocked from being applied by egg; a mob with no spawn egg item still has no egg to give it. See [[#Getting a spawn egg without Capturing]] for the pack's no-RNG egg recipe.

> [!info] Sourced
> Pack values: `overrides/config/apotheosis/apotheosis.cfg` (`Enable Spawner Module = true`) and `overrides/config/apotheosis/spawner.cfg` (`Spawner Silk Level = 1`, `Spawner Silk Damage = 100`, empty `Banned Mobs`) in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Code: [`ApothSpawnerBlock.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerBlock.java) (`playerDestroy`, `getDrops`, `use`, tooltip), [`ApothSpawnerItem.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerItem.java) and [`SpawnerModule.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/SpawnerModule.java). Apotheosis version 7.4.8: local 0.0.53.3 jar and [ForgeBase — Apotheosis](https://forgebase.johnhalls.com/projectinfinity/mods/apotheosis).

### The spawner stats

A fresh spawner uses vanilla's defaults. Every number below can be changed by right-clicking the spawner while holding the matching item(s).

| Stat | Vanilla default | Modifier item (main hand) | Change per use | Limit |
|---|---:|---|---:|---|
| Min spawn delay | **200 ticks** (10 s) | **Sugar** | −10 ticks | Floor **20 ticks** (1 s) |
| Max spawn delay | **800 ticks** (40 s) | **Clock** | −10 ticks | Floor **20 ticks** (1 s) |
| Spawn count | **4** | **Fermented Spider Eye** | +1 | Max **16** |
| Max nearby entities | **6** | **Ghast Tear** | +2 | Max **32** |
| Activation range (player) | **16 blocks** | **Prismarine Crystals** | +2 blocks | Max **48** |
| Spawn range | **4 blocks** | **Blaze Rod** | +1 block | Max **32** |
| Ignore players | off | **Nether Star** | turns on | toggle |
| Ignore spawn conditions | off | **Dragon Egg** | turns on | toggle |
| Ignore light | off | **Soul Lantern** | turns on | toggle |
| Redstone control | off | **Comparator** | turns on | toggle |
| No AI | off | **Chorus Fruit** | turns on | toggle |
| Silent | off | **Any wool** | turns on | toggle |
| Baby mobs | off | **Turtle Egg** | turns on | toggle |

**How to apply one:** hold the main item in the hand you click with and right-click the spawner; if anything changed, the main item is consumed (not in Creative). Hold **Quartz** in the other hand to **invert** the modifier — Sugar/Clock raise the delay by 10, Fermented Spider Eye lowers spawn count by 1 (floor 1), Ghast Tear lowers max nearby by 2 (floor 1), Prismarine Crystals lower activation range by 2 (floor 1), Blaze Rod lowers spawn range by 1 (floor 1), and each boolean modifier turns its stat off. The Quartz is **not consumed**. The mod's guide says the hand order does not matter; in the code the clicking hand is matched as the main-hand ingredient and the other as the off-hand ingredient, so click with the main item. If a stat is already at its limit, nothing changes and the item is not consumed.

> [!info] Sourced — stats, limits and inverted recipes
> [`SpawnerStats.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/modifiers/SpawnerStats.java) and all 26 `data/apotheosis/recipes/spawner/*.json` files on the Apotheosis `1.20` branch (e.g. [`min_delay.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/data/apotheosis/recipes/spawner/min_delay.json), [`max_delay.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/data/apotheosis/recipes/spawner/max_delay.json), [`spawn_count.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/data/apotheosis/recipes/spawner/spawn_count.json), [`max_nearby.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/data/apotheosis/recipes/spawner/max_nearby.json)). Inversion recipes pair the main item with `minecraft:quartz` in the off hand and `consumes_offhand: false`. Applying: [`ApothSpawnerBlock.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerBlock.java) `use()`. Vanilla defaults: 1.20.1 `BaseSpawner` constructor (`client-1.20.1-...-srg.jar`, read with `javap`): 200 / 800 / 4 / 6 / 16 / 4.
>
> The guide's wording that "items must be held in particular hands, that is not required" matches `use()`, which reads both hands regardless of order ([`modifiers.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/modifiers.json)).

### What "maxed" costs

These counts reach the caps from a fresh spawner. They are **My inference** — subtraction on the per-use values above — not vendor recipes.

| To reach | Item | Uses |
|---|---|---:|
| Min delay 200 → 20 | Sugar | **18** |
| Max delay 800 → 20 | Clock | **78** |
| Spawn count 4 → 16 | Fermented Spider Eye | **12** |
| Max nearby 6 → 32 | Ghast Tear | **13** |
| Activation range 16 → 48 | Prismarine Crystals | **16** |
| Spawn range 4 → 32 | Blaze Rod | **28** |
| Spawn range 4 → 1 (tighter) | Blaze Rod + Quartz off-hand | **3** |
| Any toggle | Nether Star / Dragon Egg / Soul Lantern / Comparator / Chorus Fruit / Wool / Turtle Egg | **1 each** |

At **min 20 / max 20**, the spawner attempts a cycle once per second and tries `spawn_count` times in it. With the default count 4 that is up to **4 spawn attempts/s**; with 12 Fermented Spider Eyes (count 16) it is up to **16 spawn attempts/s**. Untouched, the average delay is `(200 + 800) / 2 = 500` ticks = 25 s for 4 attempts, about **0.16/s**. The spawner still stops at **max nearby entities** (default 6, cap 32): the check counts entities of the spawned entity's class in the box `spawn_range` around the spawner, so nothing is gained from the delay unless the mobs are killed or moved out. All figures in this paragraph are **My inference** from the constants.

### What the modifiers do not bypass

- **Space and collision.** Each of the `spawn_count` attempts tests a random position within `spawn_range`; a blocked spot fails. Unless **Ignore conditions** is on, the mob's spawn rules must also pass. **Ignore light** works by retrying the placement check at every light level 0–15, and does nothing if Ignore conditions is already on (all its checks are skipped).
- **Player and redstone.** A spawner needs a player within its activation range unless **Ignore players** is on; **Redstone control** *requires* a redstone signal instead. A redstone-off spawner is a clean way to stop the lag when you are not using it.
- **No AI mobs still exist.** **No AI** sets `NoAI` on the mob and marks it with `apotheosis:movable`, so it can still be pushed (the mod re-enables travel for it) and it cannot teleport — the guide recommends it for large farms because it cuts server load. It still counts toward the max-nearby cap until it dies or is moved away.
- **Loaded chunks.** The spawner has to tick; the Apotheosis block entity has no chunk-loading of its own. Keep its chunk loaded (for example with FTB Chunks force-loading, which the pack's Woot guide explicitly relies on for a similar case) or stay nearby. **My inference** from the block entity's code plus the pack's chunk-loading advice in the FAQ.

> [!info] Sourced
> Spawn loop, collision check, `LyingLevel` light retry, `apotheosis:movable`, entity-count check and class-based nearby counting: [`ApothSpawnerTile.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerTile.java). Guide text: [`stats.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/stats.json) and [`modifiers.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/modifiers.json). Chunk claiming / force-loading advice: the pack FAQ above and [ForgeBase — Woot Revived](https://forgebase.johnhalls.com/projectinfinity/mods/woot-revived).

### How the spawner works — the tick loop

Apotheosis does not add its own block id. At setup it replaces `BlockEntityType.MOB_SPAWNER.factory` with `ApothSpawnerTile::new`, swaps the block definition of `minecraft:spawner` for `ApothSpawnerBlock`, and registers `ApothSpawnerItem` under `minecraft:spawner`. Every vanilla monster spawner in the world — dungeon, mineshaft, stronghold, or one placed from the harvested item — therefore runs the Apotheosis block entity.

On each **server tick**, in order ([`ApothSpawnerTile.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerTile.java), `SpawnerLogicExt.serverTick`):

1. **Activation gate.** The spawner runs only if `isActivated()` is true: a living player is within `requiredPlayerRange` of the block *unless* **Ignore players** is on, **and** the block has a neighbour redstone signal if **Redstone control** is on (without Redstone control, redstone is ignored). When the gate is false nothing ticks — the delay does not count down.
2. **Delay.** If `spawnDelay == -1`, `delay()` is called: when `maxSpawnDelay <= minSpawnDelay` the delay becomes `minSpawnDelay`; otherwise it is `minSpawnDelay + rand.nextInt(maxSpawnDelay - minSpawnDelay)` — **min inclusive, max exclusive**, so equal delays mean exactly `min`. `delay()` also picks the next entry of `spawnPotentials` (a spawn egg leaves a single entry) and broadcasts block event 1, which resets the client spin.
3. **Countdown.** While `spawnDelay > 0` it is decremented by 1 and the tick ends. A cycle runs when `spawnDelay` is 0 at the start of the tick.
4. **The cycle.** It loops `spawnCount` times (default 4; up to 16 by modifier). Each attempt does the following:
   - **Picks a position.** Unless the spawn data has a stored `Pos`, `x` and `z` are `spawner + (rand.nextDouble() - rand.nextDouble()) * spawnRange + 0.5` (a triangular spread that approaches ±`spawnRange` around the block centre) and `y` is `spawnerY + rand.nextInt(3) - 1` — the spawner's level or one block above or below, equally. The shape is a square prism with a 3-block-tall band, not a sphere.
   - **Tests collision.** `level.noCollision(entityType.getAABB(x, y, z))` must pass for the mob's bounding box at that point; a blocked candidate is skipped and the loop moves to the next attempt.
   - **Checks spawn rules** (skipped entirely when **Ignore conditions** is on), at `BlockPos.containing(x, y, z)`:
     - If the spawn data has **custom spawn rules** (set by some mods or commands), hostile categories are refused on **Peaceful**, and block + sky light must be inside the ranges — unless **Ignore light** is on, which short-circuits the light check with a pass.
     - Otherwise vanilla `SpawnPlacements.checkSpawnRules(entityType, level, SPAWNER, blockpos, random)` decides.
     - With **Ignore light** on and Ignore conditions off, the check is retried up to **16 times** against a lying level whose light is forced to 0, 1, … 15; the first passing light wins and that level is carried into the placement check.
   - **Builds the entity** with `EntityType.loadEntityRecursive(tag, level, ...)` moved to the chosen point. An unknown type or a null load calls `delay()` and **ends the whole cycle**.
   - **Applies the flags.** **No AI** sets `NoAI` and the `apotheosis:movable` tag on the mob and every mob passenger; **Baby** calls `setBaby(true)` on the mob; **Silent** calls `setSilent(true)` on the spawned entity.
   - **Applies the nearby cap.** It counts entities of `entity.getClass()` — the Java class, not just the exact entity type — inside the cube of side `2 * spawnRange + 1` centred on the spawner block. If the count is **>= `maxNearbyEntities`**, it calls `delay()` and **ends the cycle**; the remaining attempts do not run.
   - **Placement event and obstruction.** For a mob, Forge's `MobSpawnEvent.PositionCheck` is posted. If no listener answers, the result is true when Ignore conditions is on or the spawn has custom rules; otherwise the mob must pass `checkSpawnRules(level, SPAWNER)` **and** `checkSpawnObstruction(level)`. A false result skips this attempt. Forge's `FinalizeSpawn` hook then runs (and `finalizeSpawn` is called when the spawn data is a plain entity id) before the mob is added.
   - **Adds the entity.** `level.tryAddFreshEntityWithPassengers(entity)` must succeed; on failure it calls `delay()` and ends the cycle. On success it fires the vanilla mob-spawner block particle event and calls the mob's `spawnAnim()`.
5. **End of loop.** If **at least one** entity was added this tick, `delay()` chooses the next delay. If **none** was added, `spawnDelay` stays 0, so the spawner tries again on the **next tick** rather than waiting out a new delay.

| Event | Effect on the cycle |
|---|---|
| No player (and Ignore players off) or Redstone control without a signal | Nothing ticks; delay stays where it is |
| Candidate position blocked or fails spawn rules | That attempt is skipped; the loop continues |
| Unknown entity id, null entity, nearby cap reached, or `tryAddFreshEntityWithPassengers` fails | `delay()` runs and the remaining attempts are abandoned |
| One or more mobs added | New delay chosen; split-spawn counts as success |
| Zero mobs added | No new delay; retried every tick until one succeeds |

**Retyping.** Right-clicking with a spawn egg goes through the vanilla `SpawnEggItem`, which calls the spawner's `setEntityId`. Apotheosis' override resets the spawn data and `spawnPotentials` to a **single** entry for that mob and immediately calls `delay()`, so a newly typed spawner gets a fresh random delay. The pack's banned-mob list is empty, so the cancel hook does nothing here.

**Saved data.** `saveAdditional` stores the seven Apotheosis booleans (`ignore_players`, `ignore_conditions`, `redstone_control`, `ignore_light`, `no_ai`, `silent`, `baby`); `super.saveAdditional` stores the vanilla spawner fields (delay, spawn data/potentials, min/max delay, spawn count, max nearby, required player range, spawn range). The Silk Touch drop copies the whole block entity into `BlockEntityTag`, which is why a tuned spawner keeps its mob and stats when moved.

**No-AI movement.** Every server tick `SpawnerModule.tickDumbMobs` finds mobs with `NoAI` **and** `apotheosis:movable`: it temporarily clears `NoAI`, calls `mob.travel(new Vec3(mob.xxa, mob.zza, mob.yya))`, then restores `NoAI`. That is what lets water, fans and vector plates push a No-AI mob while it runs no AI of its own. `SpawnerModule.dumbMobsCantTeleport` cancels `EntityTeleportEvent` for the same tagged mobs, so Endermen and other teleporters cannot blink out.

**Client side (purely visual).** When activated, the client spawns smoke and flame particles at a random point inside the block, decrements its own copy of `spawnDelay`, and spins the miniature mob at `1000 / (spawnDelay + 200)` degrees per tick (mod 360). When deactivated, the spin freezes. The server's `spawnDelay` is the one that decides when a spawn happens.

> [!info] Sourced
> Tick order, activation gate, delay formula, position spread, collision and rule checks, `LyingLevel` retry, flag handling, nearby-count box and abort paths, entity add and block event, client particles/spin: [`ApothSpawnerTile.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerTile.java). Block-entity/block replacement, spawn-egg ban hook, `tickDumbMobs` and teleport cancel: [`SpawnerModule.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/SpawnerModule.java). Drop with `BlockEntityTag`, modifier `use()` and stat tooltip: [`ApothSpawnerBlock.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerBlock.java). "At least one succeeds" rule and cap wording: [`stats.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/stats.json). Vanilla `hasNearbyAlivePlayer`/`BaseSpawner` baseline: 1.20.1 client jar.

### Getting a spawn egg without Capturing

Apotheosis adds the **Capturing** enchantment for swords (and axes): each level gives a `level / 250` chance — **0.4% per level, 2% at level V** — to drop the killed mob's spawn egg, and only for mobs that have a spawn egg item. It is Very Rare, max level **5**, main-hand only, with an enchanting-table minimum cost of `28 + 15 × (level − 1)`.

The pack's more direct route is **Mob Grinding Utils**:

1. Craft a **Mob Swab** (wool – stick – wool) and right-click a living non-player mob that is not in the mod's `no_swab` tag. It becomes a **Used Mob Swab** carrying that mob's id.
2. Craft **GM Chicken Feed** from the Used Mob Swab, any `forge:seeds` item and a **bucket** of any accepted liquid XP (`forge:experience` fluid) — see [[#Where to get liquid XP]] below.
3. Feed the chicken. After a **20-tick fuse** the chicken is discarded and drops **one spawn egg of that mob + 4 feathers**; the code does no explosion damage. Feed the egg to an Apotheosis spawner.

This is the route the pack's quest book takes: quest 63 in the *Mob Grinding Utilities* chapter ends with "this spawn egg can be placed in an Apotheosis mob spawner for easy mob farms".

**Bosses qualify when they have a spawn egg.** `ItemMobSwab` refuses only players and entity types in `mob_grinding_utils:no_swab`; the shipped tag lists just `minecraft:wither` and `minecraft:ender_dragon`, and the pack adds no override. The Twilight Forest bosses carry Forge spawn eggs (`twilightforest:naga_spawn_egg` and the other seven), so a living **Naga** swabs into a Naga Spawn Egg — a rematch after its courtyard spawner has been used (the spawner is one-shot; see [[Bosses]]). The spawned Naga is a plain one, with no courtyard home point: it drops the normal 6–11 Naga Scale and Naga Trophy, but the Reviving Ancient Buildings addon's `CourtEvents.nagaDefeated` ignores it, so that courtyard's sealed niches stay sealed.

> [!info] Sourced
> Capturing: [`CapturingEnchant.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/enchantment/CapturingEnchant.java) (`level / 250F`, max 5, `WEAPON` + axes, cost `28 + (level - 1) * 15`) and [`capturing.json`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/resources/assets/apotheosis/patchouli_books/apoth_chronicle/en_us/entries/spawner/capturing.json). Swab and feed: [`ItemMobSwab.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/items/ItemMobSwab.java), [`ChickenFuseEvent.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/events/ChickenFuseEvent.java), `gm_chicken_feed.json` and `recipe_mob_swab.json` (Mob Grinding Utils 1.20.1-1.1.0, source branch `MC1.20.1-forge`); pack quest text: `config/ftbquests/quests/chapters/mob_grinding.snbt` and `ftbquestlocalizer/lang/en_us.json` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Naga example: `mob_grinding_utils-1.20.1-1.1.0.jar` — `data/mob_grinding_utils/tags/entity_types/no_swab.json`, `ItemMobSwab` and `ChickenFuseEvent` bytecode; `twilightforest-1.20.1-4.3.2508-universal.jar` — `TFEntities` (Forge spawn eggs), `CourtyardMain`, `BossSpawnerBlockEntity`, `NagaSpawnerBlockEntity`, `EnforcedHomePoint`, `Naga`; `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar` — `CourtEvents.nagaDefeated`, `CourtProgress`, `NicheBlockEntity` (read 23 Dec 2026).

### Where to get liquid XP

GM Chicken Feed accepts **any bucket** holding at least **1,000 mB** of a fluid in the `forge:experience` tag. The recipe's fluid ingredient is declared with `advanced: false`, which in Mob Grinding Utils means the item must be a `BucketItem`: a canister or a pipe of fluid will not craft it. In 0.0.53.3 the pack's jars put these bucketable fluids in that tag:

| Fluid | Bucket item |
|---|---|
| Fluid XP (Mob Grinding Utils) | `mob_grinding_utils:fluid_xp_bucket` — the quest's requested item |
| Liquid Experience (Cyclic) | `cyclic:xpjuice_bucket` ("Experience Bucket") |
| XP Juice (Ender IO) | `enderio:xp_juice_bucket` |
| XP Fluid (Just Dire Things) | `justdirethings:xp_fluid_bucket` |
| Essence (Industrial Foregoing) | `industrialforegoing:essence_bucket` |
| Memory Essence (PneumaticCraft) | `pneumaticcraft:memory_essence_bucket` |
| Experience (Sophisticated Core) | `sophisticatedcore:xp_bucket` ("Bucket of Experience") |

The quickest ways to fill one, roughly easiest first:

1. **XP Drain Singularity Tank — the player-XP route.** Craft one from **1 iron bars + 2 ender eyes + 1 hopper + 1 Singularity Tank** (the tank itself is 4 iron ingots + 5 glass). Place it and stand on top: every tick it converts **1 XP point** into **20 mB** of `mob_grinding_utils:fluid_xp`. The tank holds **32,000 mB (32 buckets)**, so **50 XP points = 1,000 mB = one bucket** (about the XP in levels 4–5 — **My inference**). Right-click the tank with a bucket to fill it; an empty hand prints the stored fluid and amount.
2. **Absorption Hopper under a kill point — the farm route.** The hopper collects XP orbs in **7×7×7** and turns each orb's XP value into **20 mB** of Fluid XP in a **16,000 mB** tank; set a side to output fluid into a tank. A Mob Masher makes real player-kill XP orbs, so this turns the spawner farm above into buckets without a player standing on anything.
3. **Cyclic Experience Pylon.** Collects nearby XP orbs and drains players who crouch on it, storing **Liquid Experience** (`cyclic:xpjuice`) at **20 mB per XP**; pump it out. Recipe: 2 vines, 1 hopper, 2 lime dye, 1 Cyclic amber gem, 1 Cyclic fireball, 2 nether bricks.
4. **Just Dire Things Experience Holder.** The GUI transfers player levels (+/−; Shift = 10, Ctrl = all), the **Collect Experience** button absorbs nearby orbs, and the block converts stored XP to **XP Fluid** at **20 mB per point**; bucket, Fluid Canister or pipe it out.
5. **Thermal Crucible (pack recipe).** The pack adds `thermal:solidified_experience_to_xp`: **1 Actually Additions Solidified Experience → 50 mB `mob_grinding_utils:fluid_xp`**. Solidified Experience comes from Actually Additions' **Experience Solidifier** (using player XP, or absorbing orbs when one is placed in it) and occasional mob drops; at 50 mB per item that is **20 items per bucket** (**My inference**) — a slow fallback, not the quick route.

The reverse direction is the **XP Tap** (Mob Grinding Utils): attach it to the side of a tank of Fluid XP, right-click to switch it on, and it turns the fluid back into XP orbs. The **XP Solidifier** turns Fluid XP + a mould into XP Jelly Babies (the Entity Spawner's fuel).

> [!info] Sourced
> Mob Grinding Utils: [`TileEntitySinkTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySinkTank.java) (20 mB / 1 XP per tick, box above tank), [`TileEntityTank.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityTank.java) (32,000 mB), [`TileEntityAbsorptionHopper.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityAbsorptionHopper.java) (16,000 mB, `xpAmount * 20`), [`FluidIngredient.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/recipe/FluidIngredient.java) (`advanced: false` → `BucketItem`, ≥ 1,000 mB), and the jar's `recipe_tank.json`, `recipe_tank_sink.json`, `gm_chicken_feed.json`. Pack recipe and tags: `kubejs/server_scripts/mods_recipes/thermal/add.js` (`thermal:solidified_experience_to_xp`) and `kubejs/server_scripts/tags.js`; `forge:experience` tag files in the 0.0.53.3 jars (`mob_grinding_utils`, `cyclic`, `enderio`, `justdirethings`, `industrial_foregoing`, `pneumaticcraft`, `sophisticatedcore`, `cofh_core`). Cyclic pylon: `TileExpPylon.class` constants (`FLUID_PER_EXP = 20`) and `data/cyclic/recipes/experience_pylon.json`. Just Dire Things: `mach_experienceholder.json` in the 1.2.1 jar. Ender IO XP Juice and Industrial Foregoing Essence: local 0.0.53.3 jars and [ForgeBase — Industrial Foregoing](https://forgebase.johnhalls.com/projectinfinity/mods/industrial-foregoing). Actually Additions' Experience Solidifier text: `assets/actuallyadditions/lang/en_us.json` in `ActuallySubtractions-1.20.1-1.2.14.20+mc1.20.1.jar`. Not tested in a running world.

---

## The kill-and-collect side — Mob Grinding Utils, Dark Utilities

A fast spawner is only half a farm; the mobs have to leave the nearby-entity box quickly and die where drops can be collected.

| Piece | What it does | Key numbers |
|---|---|---|
| **Mob Masher** (`mob_grinding_utils:saw`) | Redstone-powered grinder; attacks every living entity inside its own block every **10 ticks** using a fake player | 6 upgrade slots, **max 10** of each upgrade: Sharpness ×10 levels, Looting = count, Fire Aspect = count, Smite ×10, Bane of Arthropods ×10, Beheading = count (10% head chance per upgrade per the quest text) |
| **Iron Spikes** | Simple contact damage | Mobs drop XP, but the kills do **not** count as player kills (so no Looting-style bonuses) |
| **Mob Fan** | Redstone-powered push in the facing direction | Width / Height / Distance upgrades (+1 block each; caps 3 / 3 / 10) |
| **Entity Conveyor** | Pushes entities along a horizontal vector; mobs can spawn on it | — |
| **Vector Plate** (Dark Utilities) | Flat rotatable plates that push mobs and items; **mobs can spawn on top** | Three tiers: Vector Plate → Fast → Extreme; also in the *Mob Grinding Utilities* chapter |
| **Absorption Hopper** | Collects items and XP orbs in a **7×7×7** area by default; per-side output; radius upgrades add +1 block up to 6 | Put it over the kill spot so Masher drops and XP are picked up |

The **Mob Masher** is the important one: because it uses a fake player, its kills count as **player kills**, so Looting and XP-drops work. Its attack box is only its own block, so the farm has to funnel mobs into it — vector plates, fans, water or an Entity Conveyor do that. It also accepts only each upgrade in its matching slot (slot 0 Sharpness, 1 Looting, 2 Fire Aspect, 3 Smite, 4 Bane, 5 Beheading), with a stack size of 10.

> [!info] Sourced
> [`TileEntitySaw.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntitySaw.java) (10-tick attack loop, fake player, enchantment formulas, slot mapping, `getMaxStackSize() = 10`), [`ItemSawUpgrade.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/items/ItemSawUpgrade.java) and `ServerConfig.java` (`masherMaxUpgrade = 10`). Quest text for Masher, Iron Spikes, Mob Fan, Absorption Hopper: `config/ftbquests/quests/chapters/mob_grinding.snbt` and its localizer strings. Vector plates: [ForgeBase — Dark Utilities](https://forgebase.johnhalls.com/projectinfinity/mods/dark-utilities) (Dark Utilities 17.0.6). Fan limits and upgrade recipes: [ForgeBase — Mob Grinding Utils](https://forgebase.johnhalls.com/projectinfinity/mods/mob-grinding-utils).

### Build 1 — the fast single-mob spawner

A compact physical design for one target mob:

1. **Get the spawner.** Silk-Touch a vanilla monster spawner; place it where the farm will be (a loaded chunk).
2. **Set the mob.** Right-click it with the spawn egg from a Mob Swab → GM Chicken Feed, or with the drop from Capturing.
3. **Apply the cheap speed modifiers.** Sugar and Clocks cut the delays; Fermented Spider Eyes raise the spawn count; Ghast Tears raise the nearby cap so the spawner keeps going. Add Chorus Fruit for No AI and Soul Lantern (or Dragon Egg) so it runs anywhere. A Comparator adds a lever-controlled off switch.
4. **Make the room a chute.** Surround the spawner with a small closed chamber (with No AI on, mobs are pushable; vector plates or a Mob Fan move them). A **Mob Masher** sits at the point they are pushed into, with a redstone signal on it and its Looting slot filled (up to 10 Looting upgrades = Looting X).
5. **Collect.** Place an **Absorption Hopper** within 7×7×7 of the kill spot; it collects both drops and XP orbs.
6. **Turn it on.** Without Redstone control the spawner runs whenever a player is within activation range; with it, the signal is your on/off switch.

**What to expect:** a fresh spawner is slow — 4 tries every 25 s on average, and it jams at 6 nearby mobs. With all four speed stats maxed it attempts 16 mobs every second and refuses to spawn once 32 of the same class are inside the spawn-range box, so **the killer and pusher set the real rate**, not the spawner (**My inference**). Keep the chamber small and the path to the Masher short.

> [!warning] Keep it fed and claimed
> Two independent failure modes: the **nearby-entity cap** (default 6, max 32 — a killed mob releases the slot, a mob stuck in a corner does not), and **chunk unloading** (the spawner does not tick). The pack FAQ also warns that some modded mobs ignore normal movement rules, so a thick wall and a closed roof beat an open design. Sources: [`ApothSpawnerTile.java`](https://github.com/Shadows-of-Fire/Apotheosis/blob/1.20/src/main/java/dev/shadowsoffire/apotheosis/spawn/spawner/ApothSpawnerTile.java) and the pack FAQ in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip).

### Mob Grinding Utils' own spawners

- **Entity Spawner** (`mob_grinding_utils:entity_spawner`) — a **redstone-powered** block that spawns **one mob per completed 100-progress operation** from a reusable spawn egg in slot 0, costing one **Solid XP Jelly Baby** per successful spawn. The default area is **3×3×1**; Width and Height Upgrades enlarge it by 1 block per side per upgrade (max 5 each), and XP Speed Upgrades (`mob_grinding_utils:xp_solidifier_upgrade`, max 5) speed the progress bar. Full detail is in the next section. Unlike an Apotheosis spawner it has no nearby-entity cap, no light/difficulty/player gate, and no retype-by-egg; the pack's own Mob Swab quest sends the egg to an Apotheosis spawner instead.
- **Delightful Dirt** spawns creature mobs, **Dreadful Dirt** spawns hostile mobs. Dreadful Dirt picks a **random monster from the biome's monster list** (so you cannot target the mob), needs its raw brightness below **5**, and stops when **8** hostile mobs are within an 11×5×11 box (`inflate(5, 2, 5)`). With sky access it can catch fire in daytime, so enclose it. The pack's `no_dreadful_spawn` tag excludes the Mutant Zombie, Creeper and Enderman and the four Bosses of Mass Destruction mobs (ForgeBase also lists Born in Chaos bosses).
- **Entity Spawner** and **Dreadful Dirt** both produce real, AI-active mobs — the same entity-tick cost as an Apotheosis spawner, and neither comes close to the Apotheosis spawner's 16-per-cycle ceiling (the Entity Spawner tops out near 1.18/s).

> [!info] Sourced
> [`TileEntityMGUSpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityMGUSpawner.java) (`MAX_SPAWNING_TIME = 100`, `+ 1 + speedModifierAmount`, 3×3×1 AABB, width/height upgrades, fuel slot, checks), [`BlockDreadfulDirt.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/blocks/BlockDreadfulDirt.java) (`getMaxLocalRawBrightness(...) < 5`, `entityCount < 8`, `inflate(5, 2, 5)`, `shouldCatchFire`, biome monster list, excluded tags). Pack tag: `overrides/kubejs/data/mob_grinding_utils/tags/entity_types/no_dreadful_spawn.json`. Dirt recipes and spawner recipes: [ForgeBase — Mob Grinding Utils](https://forgebase.johnhalls.com/projectinfinity/mods/mob-grinding-utils).

### How the Entity Spawner works — the tick loop

> [!warning] Correction — 2026-12-20
> This note first said the Entity Spawner took "10 speed upgrades" and could reach about 2.2 spawns/s. The GUI slot accepts at most **5** XP Speed Upgrades (`RestrictedHandlerSlot(..., 5)`), and no item-handler capability exposes the upgrade slots, so the normal maximum is **5** upgrades: +6 progress per tick, one spawn every **17 ticks** at best (about **1.18/s**). The 10-upgrade arithmetic is wrong.

**Block and controls.** `mob_grinding_utils:entity_spawner` is a horizontal-facing block with a `POWERED` state, default off. **It runs only while it has a redstone signal**: a rising neighbour signal sets `POWERED` and `isOn = true`; removing the signal schedules a tick 4 ticks later that clears `POWERED` and sets `isOn = false`. There is no on/off button in the GUI. The GUI has these slots:

| Slot | Item | Stack limit | Consumed? |
|---|---|---:|---|
| 0 | Spawn egg (only a `SpawnEggItem` works; the slot accepts any single item) | 1 | No — reusable |
| 1 | Entity Spawner Width Upgrade | 5 | No |
| 2 | Entity Spawner Height Upgrade | 5 | No |
| 3 | XP Speed Upgrade (`mob_grinding_utils:xp_solidifier_upgrade`) | 5 | No |
| Fuel | Solid XP Jelly Baby only | 64 | **1 per successful spawn** |

The GUI also has a progress bar, a **Show Area / Hide Area** preview button and six +/- buttons for the three offsets. Breaking the block in survival drops the egg, upgrades and fuel; Creative drops none.

- **Automation.** Only the **fuel slot** is returned as an item handler (on every face), so hoppers and pipes can insert or pull Solid XP Jelly Babies but cannot touch the egg or upgrade slots; load those through the GUI. The block saves its inventories, `isOn`, preview flag, offsets and progress in NBT.
- **Preview and offsets.** The preview button and the six offset buttons are handled by `MessageEntitySpawner` button IDs 0–6 (0 = render box, 1–6 = move the box); they change only the area used and its display.

**Server tick.** Every tick:
1. If the block is on, and an egg is in slot 0 (`instanceof SpawnEggItem`) and a Solid XP Jelly Baby is in the fuel slot, progress increases by **1 + speed-upgrade count** (1 to 6 per tick). When progress reaches **100**, it makes **one** spawn attempt, consumes **one** XP Jelly Baby only if the attempt succeeded, and resets progress to 0.
2. If the block is off, or the egg or fuel is missing, any progress resets to **0** — it does not pause.
3. One attempt happens per 100 progress; it does not burst-spawn.

| XP Speed Upgrades | Progress/tick | Ticks per attempt | Spawns/s if every attempt succeeds |
|---:|---:|---:|---:|
| 0 | 1 | 100 (5 s) | 0.20 |
| 1 | 2 | 50 (2.5 s) | 0.40 |
| 2 | 3 | 34 (1.7 s) | 0.59 |
| 3 | 4 | 25 (1.25 s) | 0.80 |
| 4 | 5 | 20 (1 s) | 1.00 |
| 5 | 6 | 17 (0.85 s) | 1.18 |

The rates are **My inference** from `progress += 1 + count` and `MAX_SPAWNING_TIME = 100` (`ceil(100 / (1 + count))` ticks per attempt).

**The spawn attempt.**
- It reads the spawn egg's entity type (`SpawnEggItem.getType`). A null type, or a type in `mob_grinding_utils:no_spawn`, fails immediately. Both the mod's own `no_spawn` file and the pack's override are empty, so nothing is blocked by that tag in this pack.
- **Area.** The default box is **3×3×1** around the block. Width upgrades add **1 block to each horizontal side per upgrade** (`3 + 2 × width`; max 5 → **13×13**); Height upgrades add **1 layer above and below per upgrade** (`1 + 2 × height`; max 5 → **11 tall**). The +/- buttons shift the box: X and Z by up to ±(2 + width) blocks, Y by up to ±(1 + height) blocks.
- **Candidate test.** It creates one `Mob` from the egg type and scans every block position in that box. A position is valid only if all three pass:
  1. `NaturalSpawner.isSpawnPositionOk(SpawnPlacements.getPlacementType(type), level, pos, type)` — the mob's placement rule (solid ground for `ON_GROUND`, water for `IN_WATER`, etc.);
  2. no **living entity of the same type** intersects the mob's bounding box at that position;
  3. `level.noCollision(entity)` at that position.
- **No light, difficulty, biome or player check.** The block never calls `checkSpawnRules`: it does not check light level, biome, difficulty or a nearby player, and has no nearby-mob cap like the Apotheosis spawner. It still calls `finalizeSpawn` with `MobSpawnType.SPAWNER` at the chosen position before adding the mob.
- **Pick and place.** All valid positions are shuffled and the first is taken; the mob is placed at its block centre `(x + 0.5, y, z + 0.5)` and `addFreshEntity` adds it. One mob is produced per completed operation.
- **A failed attempt costs no fuel.** If no valid position exists (or the type is blocked), the attempt returns false: **no XP Jelly Baby is consumed**, but progress still resets to 0.

**Recipes and fuel cost (mod defaults; the pack changes none of these).**
- **Entity Spawner:** 3 Ender Eyes + 2 Solid XP blocks + 1 redstone storage block + 1 Piston + 2 iron storage blocks (pattern `EEE / XRX / IPI`).
- **Width Upgrade** and **Height Upgrade:** each 6 eggs + 2 blaze powder + 1 bucket of any `forge:experience` fluid (the two use the same ingredients in different patterns).
- **XP Speed Upgrade:** 4 sugar + 2 redstone dust + 2 blaze powder + 1 bucket of any `forge:experience` fluid.
- **Fuel:** 1 XP Jelly Baby per successful spawn. The XP Solidifier makes one from **1,000 mB Fluid XP** plus the reusable XP Mould Jelly Baby (`mob_grinding_utils:solidify/jelly_baby`), so each spawned mob costs one bucket-equivalent of liquid XP.

> [!info] Sourced
> [`TileEntityMGUSpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityMGUSpawner.java) (progress loop, 100 ticks, `1 + speedModifierAmount`, area AABB and offsets, egg/fuel/upgrade checks, candidate test, shuffle, `finalizeSpawn`, `addFreshEntity`, fuel shrink on success, NBT, `getCapability` returning only the fuel handler), [`BlockEntitySpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/blocks/BlockEntitySpawner.java) (POWERED/neighbour redstone logic, 4-tick off delay, GUI open, content drops, FACING), [`ContainerMGUSpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/inventory/server/ContainerMGUSpawner.java) and `RestrictedHandlerSlot.java` (slot limits 1/64/5/5/5 and item filters), [`GuiMGUSpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/inventory/client/GuiMGUSpawner.java) and [`MessageEntitySpawner.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/network/MessageEntitySpawner.java) (buttons 0–6), [`TileEntityXPSolidifier.java`](https://github.com/vadis365/Mob-Grinding-Utils/blob/MC1.20.1-forge/MobGrindingUtils/MobGrindingUtils/src/main/java/mob_grinding_utils/tile/TileEntityXPSolidifier.java) (mould stays in its slot, 1,000 mB drained), jar recipes `recipe_entity_spawner.json`, `recipe_spawner_upgrade_height.json`, `recipe_spawner_upgrade_width.json`, `recipe_xpsolidifier_upgrade.json`, `solidify/jelly_baby.json`, and lang `en_us.json`. Not tested in a running world.

---

## The digital mob generator — Insane AE2 Addons

> [!note] The name says Crazy, the blocks are Insane
> The pack FAQ calls this the "Crazy AE2 Addons" mob farm and the quest chapter is still *Crazy AE2*. In 0.0.53.3 the Spawner Extractor and Mob Farm blocks are in **Insane AE2 Addons 3.2.5** — ids start `insaneae2addons:` — while `crazyae2addons` 3.2.5 has no mob-farm classes. The old Crazy AE2 Addons 2.6.2 guide describes the same pipeline; the 3.2.5 jar is the source used here. **Sourced** from the local 0.0.53.3 jars (SHA-1 identical to the Modrinth 3.2.5 files) and [ForgeBase — Insane AE2 Addons](https://forgebase.johnhalls.com/projectinfinity/mods/insane-ae2-addons).

This is the **no-entity, high-throughput** route. A real vanilla spawner is caged, its spawn is suppressed, and the controller reads what it *would* spawn into the ME network as a **mob key** — an entity type plus a count. A second multiblock, the **Mob Farm Controller**, consumes mob keys and simulates the kill: it rolls the mob's real loot table and inserts drops and XP shards into the ME network. No mob entity ever exists, so there is no AI tick, no entity cap and no kill box.

The whole pipeline is:

```text
real monster spawner  →  Spawner Extractor  →  mob keys in ME storage  →  Mob Farm Controller  →  drops + XP shards in ME storage
```

### 1. The Spawner Extractor — 7×7×7 around a real spawner

The multiblock is a **7×7×7** shell built around a **vanilla spawner in the exact centre**. The controller replaces one wall block in the **second layer from the bottom**; place the controller against the spawner first, then use the **Multiblock Builder** or the controller's GUI preview. While formed, the spawner inside is suppressed (it never spawns a real mob again); breaking the structure restores it. It works on **Peaceful** because the pack config has `worksOnPeaceful = true`.

| Symbol | Block | Count |
|---|---|---:|
| `A` | `insaneae2addons:spawner_extractor_wall` | **101** |
| `B` | `ae2:quartz_vibrant_glass` | **36** |
| `C` | `insaneae2addons:spawner_extractor_controller` | **1** |
| `D` | `minecraft:spawner` (the real one, centre) | **1** |

The counts above are the mod's own 7-layer pattern and match the pack quest's task list exactly (1 controller, 101 walls, 36 vibrant quartz glass). **Speed:** every **20 ticks** it inserts **one** mob key; each **Speed Card** adds one more per cycle, up to **4 cards**, for **5 mob keys every 20 ticks (5/s)**. The quest text calls these Acceleration Cards; the guide calls them Speed Cards. Changing the spawner's mob changes what the extractor produces, so a spawn egg or an Apotheosis-modified spawner keeps working.

### 2. Storing the mob keys

Mob keys go into **Mob Storage Cells** (1k, 4k, 16k, 64k, 256k) in your ME network. Each cell accepts only mob keys and holds **at most 5 different mob types**. A key carries only the entity type and count — a named, tamed or equipped mob comes back plain. Two other parts do the same job from the real world:

- **Mob Annihilation Plane** — a cable part that captures the mob in the block directly in front of it, checking every **5 ticks** and taking one at a time; after a capture it speeds up to drain a pen. It needs a channel; if the network has no room for the key, the mob stays alive.
- **Mob Export Bus** / **Mob Formation Plane** — the way back out. The export bus spawns at most **one mob per tick** into the air block in front (that block and the one above must be air); the formation plane spawns on insertion, up to **64 mobs per insert**.

### 3. The Mob Farm — 5×5×8, 182 blocks

The controller sits in the wall of the **second layer from the bottom**. The pattern in the 3.2.5 jar is **5 wide × 5 deep × 8 layers**:

| Symbol | Block | Count |
|---|---|---:|
| `A` | `insaneae2addons:mob_farm_wall` | **85** |
| `B` | `insaneae2addons:mob_farm_collector` | **9** |
| `C` | `insaneae2addons:mob_farm_controller` | **1** |
| `E` | `ae2:quartz_glass` | **24** |
| `F` | `insaneae2addons:mob_farm_input` | **36** |
| `G` | `insaneae2addons:mob_farm_damage` | **27** |

The pattern, bottom layer to top (`A` wall, `B` collector, `C` controller, `E` quartz glass, `F` input, `G` damage):

```text
Layer 0 (bottom)        Layer 1                 Layers 2-3 (same)      Layers 4-6 (same)      Layer 7 (top)
A A A A A               A A A A A               A E E E A              A F F F A              A A A A A
A A A A A               A B B B A               E . . . E              F G G G F              A A A A A
A A A A A               A B B B A               E . . . E              F G G G F              A A A A A
A A A A A               A B B B A               E . . . E              F G G G F              A A A A A
A A A A A               A A C A A               A E E E A              A F F F A              A A A A A
```

> [!warning] Source conflict — the quest text says 5×5×6
> The localised Mob Farm Controller quest description says "Construct the 5x5x6 structure", but the pattern declared in `insaneae2addons-3.2.5.jar` (`InsaneMultiblocks.buildMobFarm`) is **5×5×8**, and the quest's own item tasks sum to that 8-layer pattern: 85 walls + 9 collectors + 27 damage + 36 inputs + 24 quartz glass + 1 controller = **182 placed blocks**, exactly the jar's symbol counts. The 5×5×6 line is stale text from the older guide; use the controller preview or Multiblock Builder. **My inference** from the pattern and task counts — the block count is checked, the quest wording is not.

### 4. Running the Mob Farm

- **Three mob slots** hold **Mob Key Selectors** with a mob assigned; the farm cycles through the three. A Mob Key Selector is crafted/assigned by right-clicking it and picking from the entity list; config slots that want a mob will **not** take a spawn egg.
- **Weapon slot** holds the weapon used for the simulated kill; its enchantments count, so **Looting** on the weapon adds to the Looting Upgrade Cards.
- **One kill cycle every 20 ticks** kills **16 mobs** by default. Each **Speed Card** adds **+12 kills per cycle**, up to **4 cards** → **16 / 28 / 40 / 52 / 64 kills per second**. The pack's config sets `baseSpeed = 16` and `speedPerCard = 12`.
- **Looting Upgrade Cards** (max 4) and **Experience Upgrade Cards** (max 4) are the other two card types.
- **Drops** come from the mob's real loot table, rolled once **plus once per Looting level**, and from its custom death loot (which is where special drops such as wither skeleton skulls come from). Items that carry **NBT or do not stack are discarded**; equipment is stripped before rolling, so a zombie's shovel or a drowned's nautilus shell never comes out.
- **Experience** comes out as **XP Shards**: one shard is **10 XP**, a kill always yields at least one shard, and each Experience Card multiplies the XP.
- **Everything goes back into the ME network.** The controller must be connected to an active ME network; the results need storage and the mob keys need Mob Storage Cells.

> [!info] Sourced
> In-game guide entries inside `insaneae2addons-3.2.5.jar`: `assets/insaneae2addons/ae2guide/insaneguide/{spawner_extractor,mob_farm,mob_storage_cells,mob_annihilation_plane,mob_export_bus,mob_formation_plane,multiblock_builder}.md`; structure patterns: `InsaneMultiblocks.buildSpawnerExtractor` and `buildMobFarm`; recipes: `data/insaneae2addons/recipes/*.json`; config: `overrides/config/insaneae2addons-common.toml` in the [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip). Quest tasks and descriptions: `config/ftbquests/quests/chapters/crazy_ae2.snbt` and `ftbquestlocalizer` strings.

### 5. The pack's two gates on this pipeline

**Gate 1 — the controller is made in an Entropy Cradle.** The pack removes the mod's normal `insaneae2addons:spawner_extractor_controller` recipe (`remove_recipes.js`) and adds a 5×5×5 `insaneae2addons:cradle` recipe instead. The pattern in `add_cradle.js` uses:

| Symbol | Block |
|---|---|
| `A` | `insaneae2addons:spawner_extractor_wall` |
| `B` | `minecraft:obsidian` |
| `C` | `insaneae2addons:energy_storage_256m` |
| `D` | `minecraft:iron_block` |
| `E` | `extendedcrafting:nether_star_block` |
| `F` | `botanicalextramachinery:saffron_dragonstone_block` |
| `G` | `ae2:fluix_block` |
| `H` | `voidminers:rosarium_block` |

The recipe's preview NBT is `kubejs:spawner_extractor_recipe.nbt`. The Entropy Cradle has to be fully charged — the pack's config sets `entropyCradle.capacity` and `entropyCradle.cost` both to **600,000,000 FE** — and then receive a redstone pulse. In other words the controller is an endgame step, not a cheap first spawner.

**Gate 2 — the Mob Storage Cells need research.** `Mob Storage Cells` are built from ordinary AE2 cell components plus a **Mob Cell Housing**. The Housing is not a normal craft in 3.2.5: the research recipe `insaneae2addons:research` (`research/mob_cell.json`) unlocks `mob_cell_housing` after a project listing 8 consumable stacks (2 × 32 emerald, 2 × 16 soul sand, 2 × 16 obsidian, 2 × 8 glowstone), `duration: 3456000`, `energy_per_tick: 500`; the `fabrication/mob_cell.json` recipe then makes one Housing from one **AE2 Item Cell Housing** + one **Echo Shard** with that research key. The pack's research unit config changes computation and fluid values, but the unlock and inputs are the same.

**What the shells cost in raw materials (My inference from the mod recipes):** each extractor wall is 4 smooth sky stone blocks + 4 blaze rods + 1 fluix pearl, so 101 walls is 404 smooth sky stone, 404 blaze rods and 101 fluix pearls. Each Mob Farm wall is 4 iron blocks + 4 iron bars + 1 rotten flesh; inputs cost 8 walls + a Mob Export Bus each, collectors cost 4 walls + 4 AE2 Import Buses + a fluix pearl each, and damage blocks cost 4 AE2 Dense Energy Cells + 4 netherite ingots + 1 echo shard each. The shell's 85 + 36×8 + 9×4 + 1 = **410 wall crafts** are on top of 36 Export Buses, 36 Import Buses, 108 Dense Energy Cells, 108 netherite ingots and 27 echo shards.

### 6. Sizing it — the two speeds must match

| Cards | Spawner Extractor | Mob Farm |
|---:|---:|---:|
| 0 | 1 key/s (1 per 20 ticks) | 16 kills/s |
| 1 | 2 keys/s | 28 kills/s |
| 2 | 3 keys/s | 40 kills/s |
| 3 | 4 keys/s | 52 kills/s |
| 4 | 5 keys/s | 64 kills/s |

Extractor and Mob Farm figures are **Sourced** from the guide/config constants above; the pairing below is **My inference** (division):

- One **base Mob Farm** (16/s) needs **4 maxed extractors** (4 × 5 = 20 keys/s) to keep up; one **maxed Mob Farm** (64/s) needs **13 maxed extractors** (13 × 5 = 65 keys/s).
- One maxed extractor (5/s) only feeds a Mob Farm at one quarter of its base speed or one thirteenth of its maxed speed — building the Mob Farm first is fine, but it will idle on keys.
- Each extractor is one **real spawner + 7×7×7 shell** and yields one mob type. A Mob Farm has three mob slots, so **three extractors of different mobs** can feed one farm; extra extractors of the same mob simply stack keys.

---

## The other spawner blocks

### Ender IO Powered Spawner

The pack has a recipe for it: **Broken Spawner** (dropped by breaking a vanilla spawner, Ender IO's `broken_spawner` block loot modifier) + soularium ingots + an Ensouled Chassis + vibrant crystals + a Z-Logic Controller (shaped recipe `enderio:powered_spawner`; the pack also has its own KubeJS recipe). Pack config values (`config/enderio/machines-common.toml`): capacity **100,000 uI**, usage **20 uI/t**, `spawn_amount = 4`, `maxentities = 2` (that many entities in range turn the spawner off), `maxspawners = 10` (efficiency drops past ten nearby spawners), spawn type **ENTITYTYPE** (spawns the same entity as its stored mob rather than an exact copy). The low `maxentities` means it needs an immediate kill or transport loop, not a pen.

> [!info] Sourced
> [ForgeBase — Ender IO](https://forgebase.johnhalls.com/projectinfinity/mods/enderio) (6.2.18-beta) and the local `EnderIO-1.20.1-6.2.18-beta-all.jar` (`data/enderio/recipes/powered_spawner.json`, `loot_modifiers/broken_spawner.json`) and pack `machines-common.toml`. Not measured in game.

### Industrial Foregoing — duplicate and crush

The **Mob Duplicator** spawns a mob from a **Mob Imprisonment Tool** using power and essence. Pack config: `powerPerOperation = 5000`, `tankSize = 20000`, `essenceNeeded = 12` (essence per point of mob health — a 20-HP zombie costs **240 mB** per spawn, **My inference**), `maxProgress = 62` ticks, `exactCopy = false`, and it stops when too many entities are nearby. Pair it with the **Mob Crusher**, which kills mobs as a player would, uses their loot pool and makes **Essence** (32,000 mB tank, 75 attack damage for blacklisted entities in this pack), or the **Mob Slaughter Factory** for Liquid Meat and Pink Slime without drops or XP.

> [!info] Sourced
> Pack `config/industrialforegoing/machine-agriculture-husbandry.toml` (`MobDuplicatorConfig`, `MobCrusherConfig`), [ForgeBase — Industrial Foregoing](https://forgebase.johnhalls.com/projectinfinity/mods/industrial-foregoing) (3.5.28), and quest text in `chapters/industrial_foregoing.snbt`.

### Draconic Evolution Stabilized Spawner — not a survival build here

The mod has a full tiered spawner (`draconicevolution:stabilized_spawner`): it takes a Mob Soul or spawn egg, upgrades with Draconium / Wyvern / Awoken / Chaotic cores, and its tiers spawn 4 / 6 / 8 / 12 mobs with delay ranges 200–800 / 100–400 / 50–200 / 25–100 ticks; only BASIC requires a nearby player, and only DRACONIC and CHAOTIC ignore spawn requirements. Mob Souls come from the Reaper enchantment (base 1/1000 hostile, 1/800 passive; boss souls disabled). **However, ForgeBase's 0.0.53.3 recipe dump says no crafting or machine recipe in this pack produces it.** It is not a survival-spawner route in Project Infinity 0.1 unless the pack adds one later.

> [!info] Sourced
> [Draconic Evolution source, branch `1.20`](https://github.com/Draconic-Inc/Draconic-Evolution/tree/1.20): `TileStabilizedSpawner.java` (tiers, spawn counts, player/ignore flags, Mob Soul/spawn egg interactions, redstone) and `DEConfig.java` (`spawnerDelays`, `soulDropChance`, `passiveSoulDropChance`, `allowBossSouls`); pack `config/brandon3055/DraconicEvolution.cfg`; [ForgeBase — Stabilized Mob Spawner](https://forgebase.johnhalls.com/projectinfinity/items/draconicevolution/stabilized_spawner) ("No crafting or machine recipe in Project Infinity 0.1 produces Stabilized Mob Spawner"). Version 3.1.2.621.

---

## No mob is ever spawned — the simulators

These are the alternatives the pack FAQ names. They turn kills into **items** without an entity appearing at the farm.

| Mod | Input | Output | Gate / rate |
|---|---|---|---|
| **Hostile Neural Networks** 1.20.1-5.3.3 | A trained Data Model + **Prediction Matrix** + FE in a **Simulation Chamber** | **Generalized Prediction** always; a **Mob Prediction** on a successful simulation; the **Loot Fabricator** turns a model's prediction into a chosen drop | Train the model by killing that mob with it in a **Deep Learner** (4 models per Learner); tiers Faulty → Basic → Advanced → Superior → Self-Aware at **6 / 54 / 354 / 1254** data; model accuracy rises with tier |
| **Woot Revived** 20.1.1.11 | A **Fake Spawner** holding a mob + **Vitality Fuel** in a factory multiblock | Simulated kills delivered to chests | Hit/throw a **Mob Shard** at a mob, kill that mob **5** times with the shard in your inventory, forge the Fake Spawner on a Stygian Anvil |
| **Sanguine Neural Networks** 2.0.1 | An HNN Data Model + FE | LP into a linked Blood Altar | Existing page: [[Sanguine Neural Networks]] |
| **Gateways to Eternity** 4.2.6 | A summoned gateway | Wave-based combat, rewards | On-demand waves, not a continuous farm |

> [!info] Sourced
> HNN: pack `config/hostilenetworks.cfg` and `config/extrahnn.cfg`, `chapters/hostile_neural_networks.snbt`, [ForgeBase — Hostile Neural Networks](https://forgebase.johnhalls.com/projectinfinity/mods/hostile-neural-networks), and the model-tier thresholds on [[Sanguine Neural Networks]]. Woot: [ForgeBase — Woot Revived](https://forgebase.johnhalls.com/projectinfinity/mods/woot-revived) (Fake Spawner, the 5-kill shard rule, vitality fuel recipe), `chapters/woot.snbt`; Gateways: `chapters/tips_and_tricks.snbt` in the 0.0.53.3 pack.

---

## Which one to build?

- **A single targeted mob, early to mid game:** the Apotheosis spawner (**Build 1**). It is the only route with a cheap, fully controllable physical spawner: Silk Touch + a swab egg + sugar/clock/spider-eye/ghast-tear modifiers + a Mob Masher + an Absorption Hopper.
- **Lots of drops from a few mob types, no entity lag:** first do the research for the Mob Cell Housing and charge the Entropy Cradle for the Spawner Extractor controller; then build **one Mob Farm** (5×5×8) and **as many extractors as its speed needs** (4 maxed extractors for the base 16 kills/s, 13 for the maxed 64/s — **My inference**).
- **Drops where you do not want to breed or spawn the mob at all:** Hostile Neural Networks (and its Sanguine Neural Networks LP outlet), or Woot. The pack FAQ prefers these when a natural-spawn farm keeps failing.
- **What not to budget for:** the Draconic Evolution Stabilized Spawner — no recipe in 0.0.53.3.

## Sources

| Source | Supports |
|---|---|
| [Project Infinity 0.1 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `config/apotheosis/{apotheosis,spawner}.cfg`; `config/insaneae2addons-common.toml`; `config/enderio/machines-common.toml`; `config/industrialforegoing/machine-agriculture-husbandry.toml`; `config/brandon3055/DraconicEvolution.cfg`; `config/hostilenetworks.cfg`; `config/extrahnn.cfg`; quest chapters `crazy_ae2.snbt`, `mob_grinding.snbt`, `hostile_neural_networks.snbt`, `woot.snbt`, `industrial_foregoing.snbt`, `draconic_evolution.snbt`, `tips_and_tricks.snbt`; `kubejs/server_scripts/mods_recipes/crazyae2addons/add_cradle.js`; `recipe_change/remove_recipes.js`; `mods_recipes/enderio/add.js`; `data/mob_grinding_utils/tags/entity_types/no_dreadful_spawn.json`; FAQ `kubejs/assets/kubejs/guides/kubejs/guide/faq/10.faq_mob_farm_issues.md` |
| Local 0.0.53.3 instance jars | `Apotheosis-1.20.1-7.4.8.jar`, `insaneae2addons-3.2.5.jar`, `mob_grinding_utils-1.20.1-1.1.0.jar`, `twilightforest-1.20.1-4.3.2508-universal.jar`, `twilight-forest-reviving-ancient-buildings-1.20.1-forge-5.0.jar`, `EnderIO-1.20.1-6.2.18-beta-all.jar`, `industrial-foregoing-1.20.1-3.5.28.jar`, `Draconic-Evolution-1.20.1-3.1.2.621-universal.jar`, `HostileNeuralNetworks-1.20.1-5.3.3.jar`, `woot-revived-20.1.1.11.jar`, `GatewaysToEternity-1.20.1-4.2.6.jar`; SHA-1 identical for the 3.2.5 Crazy/Insane jars vs Modrinth |
| [Apotheosis source, branch `1.20`](https://github.com/Shadows-of-Fire/Apotheosis/tree/1.20) | `spawn/spawner/ApothSpawnerTile.java`, `ApothSpawnerBlock.java`, `ApothSpawnerItem.java`; `spawn/modifiers/SpawnerStats.java`; `spawn/enchantment/CapturingEnchant.java`; all 26 `data/apotheosis/recipes/spawner/*.json`; the four `assets/apotheosis/.../entries/spawner/*.json` guide pages |
| [Mob Grinding Utils source, branch `MC1.20.1-forge`](https://github.com/vadis365/Mob-Grinding-Utils/tree/MC1.20.1-forge) | `TileEntitySaw.java`, `ItemSawUpgrade.java`, `ServerConfig.java`, `TileEntityMGUSpawner.java`, `BlockDreadfulDirt.java`, `ItemMobSwab.java`, `ChickenFuseEvent.java`, generated recipes `gm_chicken_feed`, `recipe_mob_swab`, `recipe_entity_spawner`, `recipe_spawner_upgrade_*` |
| [Insane AE2 Addons 3.2.5](https://cdn.modrinth.com/data/e9wrOeG3/versions/7zcYF3QG/insaneae2addons-3.2.5.jar) (and identical local jar) | In-game guide pages `assets/insaneae2addons/ae2guide/insaneguide/*.md`; `defs/InsaneMultiblocks.class` (`buildSpawnerExtractor`, `buildMobFarm` pattern strings); block/entity classes under `net/oktawia/insaneae2addons/{blocks,entities,parts,mobstorage,logic}/`; `data/insaneae2addons/recipes/*.json` including `research/mob_cell.json` and `fabrication/mob_cell.json` |
| [Draconic Evolution source, branch `1.20`](https://github.com/Draconic-Inc/Draconic-Evolution/tree/1.20) | `TileStabilizedSpawner.java` (tiers, spawn counts, flags, soul/egg handling), `DEConfig.java` (spawner delays, soul chance) |
| Minecraft 1.20.1 client jar `client-1.20.1-20230612.114412-srg.jar` | `net.minecraft.world.level.BaseSpawner` constructor defaults (20 / 200 / 800 / 4 / 6 / 16 / 4) via `javap` |
| [ForgeBase — Apotheosis](https://forgebase.johnhalls.com/projectinfinity/mods/apotheosis) · [Mob Grinding Utils](https://forgebase.johnhalls.com/projectinfinity/mods/mob-grinding-utils) · [Dark Utilities](https://forgebase.johnhalls.com/projectinfinity/mods/dark-utilities) · [Insane AE2 Addons](https://forgebase.johnhalls.com/projectinfinity/mods/insane-ae2-addons) · [Ender IO](https://forgebase.johnhalls.com/projectinfinity/mods/enderio) · [Industrial Foregoing](https://forgebase.johnhalls.com/projectinfinity/mods/industrial-foregoing) · [Woot Revived](https://forgebase.johnhalls.com/projectinfinity/mods/woot-revived) · [Hostile Neural Networks](https://forgebase.johnhalls.com/projectinfinity/mods/hostile-neural-networks) · [Stabilized Mob Spawner item page](https://forgebase.johnhalls.com/projectinfinity/items/draconicevolution/stabilized_spawner) | Mod versions, recipes, pack config explanations, the no-recipe finding for the Stabilized Spawner, and the guide summaries quoted above |

Specific files read for this note are listed in [[Sources#Mob spawners]].

## Related

- [[NPCs]] — the mob index; [[Hostile mobs]] and [[Neutral mobs]] — individual mob pages start there
- [[Sanguine Neural Networks]] — HNN model → Blood Altar LP, the other use for a trained model
- [[Well of Suffering]] — the Blood Magic ritual that kills mobs for LP; its **21×21×21** damage box is a natural partner to a physical spawner
- [[Generating blood]] — LP per mob and the dagger values
- [[Mutant Monsters]] — the Creeper Minion and the modded mobs that break simple farms
- [[Experience farms]] — where the XP from those kills goes, and the other ways to make it
- [[Sources]] — every source used in the vault

Back to [[Home]].
