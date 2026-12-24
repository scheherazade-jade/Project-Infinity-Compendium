---
type: block
subtype: generating-flower
title: Gourmaryllis
summary: "Gourmaryllis: food value squared times 70 times streak up to 1.8x, 18,144 buffer and feeding rules."
keywords:
  - gourmaryllis
  - food
  - mana
  - streak
  - cooldown
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:gourmaryllis
block_ids:
  - botania:gourmaryllis
  - botania:floating_gourmaryllis
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - generating-flower
  - mana
---

# Gourmaryllis

> [!abstract] In one line
> Gourmaryllis: food value squared times 70 times streak up to 1.8x, 18,144 buffer and feeding rules.

The **Gourmaryllis** eats food and turns it into mana, one meal at a time. Its payout is **food value squared**, so a steak is worth far more than four apples' worth of hunger, and its multiplier climbs to **1.8×** if you keep a varied diet. It is the highest sustained producer among the simple flowers — and the one that punishes sloppy feeding hardest, because it destroys whatever it cannot digest.

## On this page

- [[#At a glance]]
- [[#How one feeding works]]
- [[#Food value, and why it is squared]]
- [[#The streak]]
- [[#Making one]]
- [[#Strategies for using it effectively]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:gourmaryllis` · floating: `botania:floating_gourmaryllis` |
| Kind | Generating flower — mana buffer, needs a spreader |
| Mana buffer | **18,144** |
| Fuel | Any **edible item** |
| Food value | The item's **nutrition** (hunger points), capped at **12**; saturation is ignored |
| Payout | **food value² × 70 × streak multiplier** |
| Digest time | **10 ticks per food point** (steak 80 ticks = 4 s, apple 40 = 2 s) |
| Streak | **1.0 → 1.8**, warmed up over 8 distinct foods, held by a 7-food rotation |
| Item range | **3×3×3** box around the flower |
| Feeding rule | One meal at a time; extra food is **destroyed with no return** |

## How one feeding works

1. Any **edible** item entity in the 3×3×3 box is taken. **The whole stack is destroyed**, and only one item's worth is counted.
2. If the flower is **not already digesting** (`cooldown <= 0`), that item becomes the meal: `digestingMana = value² × 70 × streak`, `cooldown = 10 × value`.
3. While it digests, it chews in bites every `2 + 2×lastFoodCount` ticks, with eat sounds and food particles.
4. At `cooldown == 0` the whole `digestingMana` is added to the buffer at once, with a burp whose pitch tells you the streak.
5. Any item that arrives **while it is digesting is still devoured** — the mod's own guide says so — and pays nothing.

## Food value, and why it is squared

Food value is `Math.min(12, nutrition)`. Saturation does not matter, and the cap means a value-12 modded food hits the ceiling exactly.

| Food | Nutrition | Payout at 1.8× | Digest time |
|---|---|---|---|
| Apple | 4 | 2,016 | 2 s |
| Bread | 5 | 3,150 | 2.5 s |
| Golden carrot | 6 | 4,536 | 3 s |
| Steak / cooked porkchop | 8 | **8,064** | 4 s |
| Rabbit stew | 10 | 12,600 | 5 s |
| Any value-12 food | 12 | **18,144** — a full buffer | 6 s |

The lexicon's own examples — steak four seconds, apple two, bread two and a half — are exactly `10 ticks × nutrition`, which is the check that this table is right.

**Rate:** payout ÷ digest time = `(v² × 70 × 1.8) / (10v)` = **12.6 × v mana per tick** at full streak. That is **2,016/s on steak** and **3,024/s at value 12**, before Enchanted Soil doubles it.

## The streak

`STREAK_MULTIPLIERS = {0, 1, 1.3, 1.5, 1.6, 1.7, 1.75, 1.8}`, and the index used is the running streak length, capped at 7. Feeding **distinct** foods in a row climbs the ladder:

| Distinct feed | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8+ |
|---|---|---|---|---|---|---|---|---|
| Multiplier | 1.0 | 1.0 | 1.3 | 1.5 | 1.6 | 1.7 | 1.75 | **1.8** |

The flower keeps a list of its **last 6 distinct foods**, newest first. Two rules fall out:

- **A 7-food rotation holds 1.8 forever.** Feed A–G, then A again: G's arrival already pushed A out of the 6-entry list, so A counts as new and pays 1.8. From then on every feed in the cycle is new.
- **Repeat the same food and the multiplier collapses** to `1/n` — the second identical feed is 1/2, the third 1/3. Feeding a food that is two back in the list (index 2) gives `STREAK_MULTIPLIERS[2]` = 1.3, which is why an ordered rotation beats "whatever is in the chest".

> [!warning] Correction — 2026-12-18
> An earlier revision of this page said the flower remembers its **last 7** distinct foods. It stores at most **6**: `processFood` adds the new food at the front and trims the list whenever `lastFoods.size() >= getMaxStreak()` (7), leaving 6 entries. The 7-food rotation is still the right conclusion — the food from 7 meals ago is the one that has just been evicted — but the stored window is 6, not 7. See [`GourmaryllisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/GourmaryllisBlockEntity.java).

## Making one

**Petal Apothecary** (any seed reagent in the bowl):

| Ingredient | Count |
|---|---|
| Any **light gray** petal | 2 |
| Any **yellow** petal | 2 |
| Any **red** petal | 1 |
| **Rune of Fire** | 1 |
| **Rune of Summer** | 1 |

The Floating Gourmaryllis is the usual shapeless craft (any floating flower + a Gourmaryllis), and the pack adds the reverse — `reverse_floating.js` turns any floating flower back into its normal form.

> [!info] Sourced
> Recipe: [`petal_apothecary/gourmaryllis.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/gourmaryllis.json). In-pack: ForgeBase's [Gourmaryllis page](https://forgebase.johnhalls.com/projectinfinity/items/botania/gourmaryllis) reports the petal recipe as the mod's own at 0.0.53.2 and `minecraft:kjs/botania_gourmaryllis` as the pack-added floating reversal. ProjectE gives it **EMC 16** (`config/ProjectE/pregenerated_emc.json`), and no quest asks for it.

## Strategies for using it effectively

The Gourmaryllis is four design problems in one block: **what to feed it**, **how to keep the streak at 1.8×**, **how to drop exactly one item per digest**, and **how to drain the 18,144 buffer**. Missing any of them is not just slower — the flower destroys food it cannot pay for.

### 1. Feed the highest food value you can farm

Food value is nutrition (capped at 12), the payout is squared and the digest time is linear. Every extra point of nutrition improves both mana per item and mana per second. Saturation is not part of the formula — a golden carrot's saturation buys nothing here.

| Food | Value | Payout at 1.8× | Digest | Sustained at 1.8× | With Enchanted Soil |
|---|---|---|---|---|---|
| Apple | 4 | 2,016 | 2 s | 1,008/s | 2,016/s |
| Bread | 5 | 3,150 | 2.5 s | 1,260/s | 2,520/s |
| Golden carrot | 6 | 4,536 | 3 s | 1,512/s | 3,024/s |
| Steak / cooked porkchop | 8 | 8,064 | 4 s | 2,016/s | 4,032/s |
| Rabbit stew | 10 | 12,600 | 5 s | 2,520/s | 5,040/s |
| Any value-12 food | 12 | 18,144 | 6 s | 3,024/s | 6,048/s |

The sustained columns are payout ÷ digest time — arithmetic on the constants, **My inference**, assuming the buffer is drained.

- **Aim for value 12.** One value-12 meal at 1.8× pays **18,144** — exactly a full buffer — in 6 seconds, or **3,024/s**.
- **Steak is the practical mid-game baseline** (8,064 per meal, 2,016/s) until a value-12 food is renewable. Rabbit stew pays 56% more per meal than steak, but every serving costs a bowl and the flower destroys the bowl with the stew.
- **Cheap food is doubly expensive.** Bread instead of steak cuts both mana per item (3,150 vs 8,064) and mana per second (1,260/s vs 2,016/s).
- **Read nutrition, not saturation.** JEI or AppleSkin shows hunger points; nutrition above 12 is capped to 12.

### 2. Hold 1.8× with a fixed 7-food rotation

The streak ladder above decides whether a value-12 meal pays 10,080 or 18,144. Keep it at the top:

- **Warm up once, then cycle in a fixed order.** Feed A, B, C, D, E, F, G, A, B, … The first seven meals move from 1.0× to 1.75×; the eighth (A again) is the first 1.8×, and every later meal stays at 1.8× while the order holds.
- **Never repeat the item you just fed.** An immediate repeat pays 1/2, then 1/3, and resets the running streak to zero — seven more feeds are needed to climb back to 1.8×. An out-of-order item still in the last 6 distinct foods pays at most the multiplier for its position instead (index 2 → 1.3×, index 3 → 1.5×, …, index 6 → 1.75×).
- **Cycle at least 7 distinct foods.** With 6 or fewer, the next item is still in the 6-entry history and can never pay 1.8×.
- **Automate the rotation as seven separate channels.** Give each food its own hopper/dropper line and fire them in a fixed cycle; one mixed stream will feed the wrong item whenever a supply runs short.
- **Same dish, different NBT counts as a different food.** `processFood` compares meals with `ItemStack.isSameItemSameTags`, so the same food in stacks with different NBT (for example seven anvil-renamed stacks) is distinct to the flower. **My inference** from that comparison; not tested in-game. Ordinary food with no NBT gives one distinct entry per item type.

### 3. Feed one single item per digest

- **Use a dropper, not a thrown stack.** The flower calls `item.discard()` on the whole item entity: a stack of 64 steaks is one meal and 63 steaks vanish. A dropper facing the flower (or the air beside it) ejects one item entity per pulse; keep the 3×3×3 box clear of every other edible drop.
- **Pulse once per digest.** The digest is `10 ticks × food value`: 80 ticks (4 s) for steak, 100 (5 s) for rabbit stew, 120 (6 s) for value 12. On **Enchanted Soil** the flower ticks twice per game tick, so the real-time interval halves (steak 2 s, value 12 3 s).
- **Do not let items queue up.** A food that arrives while the flower is digesting is eaten for **0 mana**; one that arrives after the meal ends leaves the flower idle. Both cut the rate, so match the pulse to the digest with a small margin.
- **Do not feed a full buffer.** The payout lands in one lump and `addMana` clamps at 18,144. At 1.8× a value-12 meal is exactly 18,144, so any mana already in the buffer when it finishes is lost; the buffer must be empty before the payout. Steak's 8,064 means 2.25 steak meals fit before the buffer is full — pace the feed to the drain so payouts are not clamped.

### 4. Match the spreader to the rate

- **Bind a Mana Spreader within 6 blocks** with the Wand of the Forest. The drain must keep up with the meals or the buffer fills and later payouts are clipped.
- **A regular spreader cannot keep up with a full-streak Gourmaryllis.** [[Mana generation]]'s arithmetic puts a regular spreader at roughly **640/s** point-blank (320/s at 2 blocks), against **3,024/s** for value 12 at 1.8× (2,016/s on steak). Use a **Gaia spreader at point-blank** — about **5,120/s** by the same arithmetic — with the pool against it; the longer the run, the less it carries. **My estimate** based on those unmeasured spreader figures.
- **On Enchanted Soil, check the drain first.** Doubling the clock doubles the rate (value 12 → 6,048/s) without making any item worth more; the 18,144 buffer fills in 3 s at full streak. **My inference:** that exceeds even a point-blank Gaia spreader's ~5,120/s estimate, so expect the flower to sit full unless the feed is slowed (value 10 on soil is 5,040/s) or transport is upgraded (sparks/AE2, on [[Mana generation]]).
- **No Gaia spreader yet? Throttle the feed.** A regular spreader's ~640/s is about one steak every 12.6 s instead of every 4 s: mana per item stays the same, rate drops, and no steak is wasted on an overflowing buffer.

### 5. Pack notes

- **The Greenhouse does not take it.** The 0.0.53.3 `botanicalextramachinery/server.json5` `Flowers` map lists Entropinnyum, Kekimurus, Munchdew, Narslimmus, Rafflowsia and Rosa Arcana only — no Gourmaryllis — so this is a placed-flower farm, not a machine mode.
- **It is also a crafting ingredient.** The pack's Wither Aconite petal recipe (`add_pedestal_craft.js`) asks for one Gourmaryllis among its flowers, so keep a spare if you plan to craft one.
- **The streak lives on the flower.** `lastFoods`, `streakLength` and `cooldown` are written by `writeToPacketNBT`, which `saveAdditional` calls, so a reload keeps the rotation; a freshly placed flower starts from the bottom of the ladder. **My inference:** breaking and replacing the flower loses the progress.

> [!info] Sourced
> [`GourmaryllisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/GourmaryllisBlockEntity.java): `processFood` searches `lastFoods` with `ItemStack.isSameItemSameTags`, moves a match to the front and returns its index (or 7 for a new food); the list is trimmed to 6 when `size() >= getMaxStreak()`; `getMultiplierForStreak` returns `1.0 / ++lastFoodCount` for index 0 and `STREAK_MULTIPLIERS[index]` otherwise; `streakLength = Math.min(streakLength + 1, processFood(stack))`; `getCooldown` = `max(1, value × 10)`; `item.discard()` is outside the `cooldown <= 0` branch. [`GeneratingFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/GeneratingFlowerBlockEntity.java): `LINK_RANGE = 6`, `addMana` = `Math.min(getMaxMana(), getMana() + mana)`. [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java): `tickFlower()` twice per tick on Enchanted Soil and `saveAdditional` calling `writeToPacketNBT`. Spreaders: [[Mana generation]]. Pack 0.0.53.3: `overrides/config/botanicalextramachinery/server.json5`; `overrides/kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js`.

## Pitfalls

- **A stack is one meal.** The flower calls `item.discard()` on the entity, so 64 steaks become one 4-second digestion and the other 63 vanish. Feed single items — a dropper or a hopper line, never a hand-dropped stack.
- **It eats while digesting.** Food that arrives during a meal is destroyed for nothing; pace the feed to one item per digest.
- **It eats while full.** There is no buffer check before eating; overflow is clamped away at 18,144.
- **Saturation is irrelevant.** Golden carrots are not "better food" here; nutrition is the only input.
- **Repetition is a trap.** The 1.8 multiplier needs variety, and a repeated food resets to `1/n` — the exact opposite of how a player eats.
- **Crafting remainders are lost.** Rabbit stew is edible, so the flower takes it and the bowl goes with it.
- **Enchanted Soil doubles it** — the cooldown ticks down twice per game tick, so the same food digests in half the time.
- **A full 18,144 needs draining.** Bind a Mana Spreader (6-block range) or the flower sits on a full buffer and wastes meals.

> [!info] Sourced
> [`GourmaryllisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/GourmaryllisBlockEntity.java): `FOOD_MANA_FACTOR = 70`, `FOOD_COOLDOWN_FACTOR = 10`, `MAX_FOOD_VALUE = 12`, `STREAK_MULTIPLIERS`, `getFoodValue` using `foodProperties.getNutrition()`, `getDigestingMana` squaring the value, and `item.discard()` outside the `cooldown <= 0` branch. The "devours any other foods while digesting, but yields no returns" line is `botania.page.gourmaryllis0` in the Botania lang file. The buffer is `getMaxMana()` = 18,144.

## Sources

| Source | Supports |
|---|---|
| Lexica: [Gourmaryllis](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/generating_flowers/gourmaryllis.json) | One meal at a time, extra food devoured for nothing, digest time and variety |
| [`GourmaryllisBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/GourmaryllisBlockEntity.java) | Every constant, the squared payout, the streak window, the discard |
| [`petal_apothecary/gourmaryllis.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/gourmaryllis.json) | The recipe |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) | Enchanted Soil's double tick; `saveAdditional` calls `writeToPacketNBT` |
| [`GeneratingFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/GeneratingFlowerBlockEntity.java) | `LINK_RANGE = 6`; `addMana` clamps at 18,144 |
| Project Infinity 0.0.53.2 pack zip | No recipe rewrite; EMC 16; no quest |
| Project Infinity 0.0.53.3 pack zip | `botanicalextramachinery/server.json5` has no Gourmaryllis Greenhouse mode; `add_pedestal_craft.js` uses one in the Wither Aconite recipe |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has `petal_apothecary/gourmaryllis.json`; `config/ProjectE/pregenerated_emc.json` gives `botania:gourmaryllis` 16; `config/botanicalextramachinery/server.json5` lists no `gourmaryllis` in `Flowers`; `kubejs/server_scripts/mods_recipes/botania/add_pedestal_craft.js` includes one `botania:gourmaryllis` in the Wither Aconite recipe; no quest in `config/ftbquests/quests/chapters/` names `gourmaryllis`.

## Related

- [[Mana generation]] — how this fits a fast farm
- [[Generating Flowers]] — the whole family, with the same numbers side by side
- [[Foods]] — every edible item and its hunger value
- [[Spectrolus]] — the other flower that voids whole stacks
- [[Flowers]] — how flowers are made and filed
- [[Home]]

Back to [[Home]].
