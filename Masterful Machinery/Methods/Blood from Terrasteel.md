---
type: method
title: Blood from Terrasteel
summary: "Fire Attuned multiblock recipe: Terrasteel Ingots and FE into Blood Magic Life Essence — 6 → 30,000 mB at Tier 1 or 40 → 200,000 mB at Tier 2."
keywords:
  - blood from terrasteel
  - terrasteel
  - terrasteel ingot
  - life essence
  - blood
  - lp
  - fire attuned
  - masterful machinery
  - blood magic
  - method
machine: Fire Attuned
mod: Masterful Machinery
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/masterful-machinery
  - mod/blood-magic
  - lp
  - method
---

# Blood from Terrasteel

> [!abstract] In one line
> Fire Attuned multiblock recipe: Terrasteel Ingots and FE into Blood Magic Life Essence — 6 → 30,000 mB at Tier 1 or 40 → 200,000 mB at Tier 2.

The pack turns **Terrasteel Ingots** into Blood Magic LP through the **[[Fire Attuned]]** multiblock: feed Terrasteel and FE into the machine and it outputs **Life Essence fluid** (`bloodmagic:life_essence_fluid`), which pipes into a **Blood Altar** where **1 mB = 1 LP**. Both tiers pay the same **5,000 LP per Terrasteel Ingot** and **5 FE per LP**; Tier 2 only runs a larger batch faster.

## On this page

- [[#The recipe]]
- [[#Per-ingot economics]]
- [[#Getting the fluid into LP]]
- [[#Setting it up]]
- [[#Sources]]
- [[#Related]]

## The recipe

| Tier | Inputs | Energy | Time | Output |
|---|---|---|---|---|
| 1 | 6 Terrasteel Ingot (`botania:terrasteel_ingot`) | 150,000 FE | 40 ticks (2 s) | **30,000 mB Life Essence** (`bloodmagic:life_essence_fluid`) |
| 2 | 40 Terrasteel Ingot | 1,000,000 FE | 10 ticks (0.5 s) | **200,000 mB Life Essence** |

Tier 1 is `mm:blood_recipe1` on `mm:fire_attuned_structure1`; Tier 2 is `mm:blood_recipe2` on `mm:fire_attuned_structure2`. Both blocks are commented `Blood Magic Life Essence Craft` in the process scripts.

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_1.js` L42–L67 and `fire_attuned_recipes_2.js` L42–L67 (0.0.53.3 instance). The Blood Magic chapter's quest 48, **"The second best blood generator"** (`blood_magic.snbt`, quest id `0E6CF1623061ED9A`), says *"Put terrasteel inside item input port, and pipe out Blood from fluid output port by any fluid pipe!"* and quotes **6 Terrasteel = 30,000 mB every 2 seconds = 750 mB per tick** and **40 Terrasteel = 200,000 mB every 0.5 seconds = 20,000 mB per tick** (`kubejs/assets/ftbquestlocalizer/lang/en_us.json`).

## Per-ingot economics

| | Tier 1 | Tier 2 |
|---|---|---|
| Life Essence per Terrasteel | **5,000 mB (5,000 LP)** | **5,000 mB (5,000 LP)** |
| FE per Terrasteel | **25,000 FE** | **25,000 FE** |
| FE per LP | **5 FE** | **5 FE** |
| Batch | 6 → 30,000 mB | 40 → 200,000 mB |
| Time | 40 ticks | 10 ticks |
| Life Essence per tick | **750 mB/t** | **20,000 mB/t** |
| Life Essence per second | 15,000 mB/s | 400,000 mB/s |

**Tier 2 buys throughput, not efficiency.** The conversion is identical per ingot and per FE; a Tier 2 batch is 6.67× the size and takes a quarter of the time, so it makes **26.67× the LP per tick**. The same recipe runs once at a time per controller ([[Masterful Machinery#Controller settings]]).

> [!note] My inference
> The per-ingot, per-LP and per-tick figures are arithmetic on the script's constants: `30,000 / 6 = 5,000` LP/ingot, `150,000 / 30,000 = 5` FE/LP, `30,000 / 40 = 750` mB/t, `200,000 / 10 = 20,000` mB/t, `20,000 / 750 = 26.67`.

## Getting the fluid into LP

The recipe makes **fluid**, not network LP. The route from the machine to the Soul Network:

1. **Pipe the fluid output port into a Blood Altar.** The altar's fluid handler accepts only `bloodmagic:life_essence_fluid`, and the stored amount *is* the altar's LP (its **Life Essence reserve**): `getCurrentBlood()` returns the tank's fluid amount, and filling adds the mB straight to the same tank that crafting and orbs draw from — **1 mB = 1 LP**. Any other fluid is refused.
2. **Put a bound Blood Orb in the altar.** The altar then moves LP from its tank to the orb and the orb fills your **Soul Network**; the orb fill rates are 2–50 LP/t and the network rules are on [[Soul network]].
3. **Give the altar's intake room to work.** The altar's `fill` does not write to the main tank directly: it fills a small input buffer (`bufferCapacity` = 1,000 mB × capacity multiplier, **10% of the LP tank**), and `update()` moves fluid from that buffer into the tank only on its transfer tick:

   ```text
   every max(20 − Acceleration Rune levels, 1) ticks:
       move min((int)(20 × 1.2^Displacement Rune levels), tank free space, buffered fluid) mB into the tank
   ```

   With **no runes** that is **20 mB per 20 ticks = 1 LP/tick** — below even a Weak Blood Orb's 2 LP/tick. **Runes of Displacement** multiply each transfer by 1.2 per level, compounding (Reinforced counts as two levels: 1.2²); **Runes of Acceleration** remove 1 tick from the interval per level (minimum 1 tick; Reinforced removes 2). A base altar tank holds 10,000 LP; Capacity runes raise it ([[Runes#Capacity and Augmented Capacity]]).

| Altar runes | Transfer | Interval | LP/t in |
|---|---|---|---|
| none | 20 mB | 20 ticks | **1** |
| 5 Displacement | 49 mB | 20 ticks | 2.45 |
| 10 Displacement | 123 mB | 20 ticks | 6.15 |
| 10 Displacement + 10 Acceleration | 123 mB | 10 ticks | 12.3 |
| 19 Acceleration | 20 mB | 1 tick | 20 |

> [!note] My inference
> The table is arithmetic from the `BloodAltar.java` constants: `(int)(20 × 1.2^D)` per `max(20 − A, 1)` ticks. With no runes, one Tier 1 batch (30,000 mB) takes 30,000 ticks = 1,500 s = 25 minutes to enter the altar, and filling a 10,000 LP tank takes 500 s (8 min 20 s).

- **The altar's intake loop is the bottleneck for this route, not the Fire Attuned machine.** The machine can make 750 mB/t (Tier 1) or 20,000 mB/t (Tier 2); a bare altar accepts 1 LP/t. The orb rate (2–50 LP/t) only becomes the ceiling once Displacement and Acceleration runes lift the intake above it.
- **Storage option:** the fluid can go to a tank or ME fluid storage first. The BMAddon **Blood Altar Assembler** drinks ME-stored Life Essence to run altar recipes, but that is crafting, not LP ([[Generating blood#BMAddon Blood Generator]] notes the same fluid rules).

> [!info] Sourced
> [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java): `update()` L269–L289 (transfer tick, `syphonMax = (int)(20 * dislocationMultiplier)`, buffer limits), `checkTier()` L485–L493 (`dislocationMultiplier = 1.2^DISPLACEMENT`, `capacity = 10,000 × capacityMultiplier`, `bufferCapacity = 1,000 × capacityMultiplier`), `fill()` L691–L736 (writes `fluidInput` only), `getCurrentBlood()` (returns the fluid amount) and `VariableSizeFluidHandler` L815–L866.

## Setting it up

1. **Craft the controller** — the pack's 3×3 recipe is on [[Fire Attuned#Controller recipe]].
2. **Build the structure** — 2×2×2: one item input, one item output, one energy input, one fluid input and one fluid output, plus two Factory Blue Framed Circuits (Tier 1) or one frame and one Neutronium Block (Tier 2). Layouts: [[Fire Attuned#Tier 1 layout]] and [[Fire Attuned#Tier 2 layout]].
3. **Feed the item input port** Terrasteel Ingots; **power the energy input port** with enough FE for one operation (150,000 at Tier 1, 1,000,000 at Tier 2).
4. **Pipe the fluid output port** to the Blood Altar (with a bound orb in the altar to fill the network), or to a buffer tank first.
5. **Add Displacement and Acceleration runes** to the altar if the Terrasteel is to become network LP at a useful rate ([[Runes]]).

## Sources

| Source | Supports |
|---|---|
| `fire_attuned_recipes_1.js` / `fire_attuned_recipes_2.js` (0.0.53.3 instance) | `mm:blood_recipe1` / `mm:blood_recipe2`: inputs, FE, ticks and output |
| `config/ftbquests/quests/chapters/blood_magic.snbt` quest 48 · `kubejs/assets/ftbquestlocalizer/lang/en_us.json` | Pack text and per-tick rates; tasks: controller + 6 Terrasteel |
| [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L269-L289) | 1 mB = 1 LP tank; 10% input buffer; pipe intake loop; Displacement multiplier; 10,000 LP base capacity |
| [[Runes]] · [[Soul network]] | Displacement and Acceleration rune formulas; orb fill rates and the network |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_1.js` (`.create('mm:blood_recipe1')` L42, `.structureId('mm:fire_attuned_structure1')`, `.ticks(40)`, 6 `botania:terrasteel_ingot`, 150,000 `mm:energy`, output `bloodmagic:life_essence_fluid` 30,000) and `fire_attuned_recipes_2.js` (`.create('mm:blood_recipe2')` L42, `structure2`, `.ticks(10)`, 40 Terrasteel, 1,000,000 FE, output 200,000); `config/ftbquests/quests/chapters/blood_magic.snbt` quest `0E6CF1623061ED9A` ("The second best blood generator", tasks `mm:fire_attuned_controller` and 6 `botania:terrasteel_ingot`); `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` `BloodAltar` bytecode matches the linked source.

## Related

- [[Fire Attuned]] — the structure, controller recipe and layouts
- [[Generating blood]] — every LP source, including the machines
- [[Soul network]] — what the altar's orb fills and how fast
- [[Runes]] — Displacement and Acceleration runes on the altar
- [[Masterful Machinery]] · [[Methods]]
- [[Home]]
