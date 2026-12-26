---
type: reference
title: Generating blood
summary: "All LP sources: self-sacrifice, mob sacrifice, the FE-to-blood machines, and which store each fills — the Blood Altar's Life Essence reserve or the LP network (Soul Network)."
keywords:
  - lp
  - generating blood
  - sacrificial knife
  - dagger
  - sacrifice
  - mob values
  - blood altar
  - life essence reserve
  - soul network
  - lp network
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - lp
  - generation
---

# Generating blood

> [!abstract] In one line
> All LP sources: self-sacrifice, mob sacrifice, the FE-to-blood machines, and which store each fills — the Blood Altar's Life Essence reserve or the LP network (Soul Network).

Blood Magic's LP comes from two kinds of health — yours and a mob's — plus, in this pack, machines that turn FE — or FE plus Terrasteel — into Life Essence fluid. Almost every method fills a **Blood Altar** — the **Life Essence reserve**, a tank of Life Essence fluid where **1 mB = 1 LP** — and the altar then fills a **Blood Orb**, which moves the LP into your **Soul Network** (your **LP network**):

```
your health ─┐
mob health  ─┼─▶ Blood Altar (tank) ──▶ Blood Orb ──▶ Soul Network
FE ──────────┘                                   │
                                                 └─ sigils, rituals, Alchemy Table
```

One exception: a **Blood Orb right-click** puts 200 LP straight into the LP network, with no altar involved. Every other source charges the **reserve**; the bound orb in an altar is what moves LP from the reserve into the network ([[Soul network#Charging the network]]).

The practical limit is usually not the source but the last step. The altar fills an orb at **2–50 LP/tick** depending on the orb tier, so generating more LP than the orb can move just leaves the altar full. The numbers are on [[Soul network]]; the runes that speed it up are on [[Runes]].

## On this page

- [[#At a glance]]
- [[#Charging the reserve and the network]]
- [[#Self-sacrifice]]
- [[#Mob sacrifice]]
- [[#The pack's machines]]
- [[#Multipliers]]
- [[#The pipeline bottleneck]]
- [[#Designs, by stage]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Method | Fills | LP | Automation | Gate |
|---|---|---|---|---|
| **Sacrificial Knife** (normal) | Life Essence reserve | **200 LP per 1 heart** (100 LP/HP) | Manual | Altar within 2 blocks of you |
| **Ceremonial knife** | Life Essence reserve | **90% of max health × 100 LP/HP × (1 + incense bonus)** — 1,800 at 20 HP, up to 7,200 at +300% | Manual | Incense Altar |
| **Bound Blood Orb in an altar's orb slot** | **LP network**, from the reserve | **2–50 LP/tick**, up to the orb's 5,000–10,000,000 LP cap | Put a bound orb in the altar | Blood Altar with LP in its reserve |
| **Blood Orb right-click** | **LP network** | **200 LP per 1 heart** | Manual | A bound orb |
| **Dagger of Sacrifice** | Life Essence reserve | **Sacrifice value × current HP** — 100 LP/HP for listed animals, 25/HP default | Manual | Altar within 2 blocks of the **mob** |
| **Well of Suffering** | Life Essence reserve | **Sacrifice value per 1 damage** (same per HP), once per 25 ticks per mob | **Mob farm** | Tier IV altar, 40,000 activation |
| **Ritual of the Feathered Knife** | Life Essence reserve | **100 LP × sacrificed HP × modifiers** | Attended player | Tier IV altar, 25,000 activation |
| **Sanguine Neural Networks** | Life Essence reserve | **10–300 LP per operation**, every 250 ticks | Machine | Trained HNN model + 15M FE |
| **Fire Attuned (Terrasteel)** | Life Essence reserve (as fluid) | **5,000 LP per Terrasteel Ingot** — 6 → 30,000 mB (T1) or 40 → 200,000 mB (T2) | Machine | [[Fire Attuned]] multiblock, Terrasteel + FE |
| **BMAddon Blood Generator** | Life Essence fluid (reserve once piped in) | **1,000,000 mB per tick** | Machine (endgame) | Extreme Crafting recipe + 2.14G FE/t |
| **Incense Altar** | — | Multiplies self-sacrifice | Passive | Path structure |

The Well of Suffering and Feathered Knife use **Dusk runes**, so they need the **Ritual Diviner [Dusk]** and a **Tier IV Blood Altar**; the Regeneration ritual uses Dusk runes as well. See [[Building and activating rituals]].

## Charging the reserve and the network

| Store | How it is charged |
|---|---|
| **Life Essence reserve** — the Blood Altar's tank, 1 mB = 1 LP, 10,000 LP base | **Self-sacrifice** (Sacrificial Knife: 200 LP/heart normal, or the ceremonial 90%-of-max-health mode), **mob sacrifice** (Dagger of Sacrifice, Well of Suffering, Feathered Knife), the **Sanguine Neural Networks** Virtual Sacrificer, or **piped Life Essence fluid** (Fire Attuned, BMAddon Blood Generator, a tank or ME storage). The altar buffers piped fluid at 10% of its tank and moves it in on its transfer tick — 1 LP/tick with no runes ([[Blood from Terrasteel#Getting the fluid into LP]]). |
| **LP network** — the Soul Network, per player | **Only a bound Blood Orb**: (1) in an altar's orb slot, which drains the reserve into the network at the orb's **2–50 LP/tick** up to its **5,000–10,000,000 LP** cap — Speed Runes +20% rate per level, Runes of the Orb +2% cap per level while the orb is in that altar; or (2) right-clicked in the air for **200 LP per heart**. |

The two stores connect **one way only** — reserve → bound orb → network. The network never refills an altar, and no sacrifice, ritual, machine or piped fluid writes to the network directly. Full comparison: [[Blood Magic#The LP network and the Life Essence reserve]] · setup: [[Soul network#Charging the network]].

## Self-sacrifice

### The Sacrificial Knife has two modes

The **Sacrificial Knife** (`bloodmagic:sacrificialdagger`) is not one behaviour:

- **Normal right-click:** pays **200 LP for 1.998 damage — one heart**. It sends the LP to the nearest altar within 2 blocks of **you**. There is no 10%-health floor; at one heart or less it can kill you.
- **Ceremonial mode:** while you have **incense** from an **Incense Altar**, the knife becomes shiny. Holding and releasing right-click then drains you to **10% of max health** and pays `100 LP × sacrificed HP × (1 + incense bonus)` — **1,800 LP** at 20 HP with no bonus, up to **7,200** at the +300% cap.

Self Sacrifice Runes multiply either mode by **1 + 0.10 per rune** (the altar's `selfSacrificeEfficiencyMultiplier`).

> [!info] Sourced
> [`ItemSacrificialDagger.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemSacrificialDagger.java): the normal branch uses `sacrificialDaggerConversion × 2` (200 LP) and 1.998 damage; the ceremonial branch is `releaseUsing` → [`PlayerSacrificeHelper.sacrificePlayerHealth`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/PlayerSacrificeHelper.java), which drains to `maxHealth / 10` and pays `sacrificedHealth × 100 × getModifier(incense)`. The Incense Altar guide is [here](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/utility/incense_altar.json).

### Blood Orb right-click

A bound **Blood Orb** right-click in the air adds **200 LP** to your **Soul Network** and costs **one heart** (2 damage). It does not need an altar and it is not multiplied by runes; it has no 10% floor, so it can kill you at low health. It is the portable top-up, not a farm.

> [!info] Sourced
> [`ItemBloodOrb.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java) and the tests recorded on [[Soul network]].

### The Feathered Knife and Regeneration

The **Ritual of the Feathered Knife** drains **players** in a 31×41×31 box into a nearby altar:

- It sacrifices health above **30%** of max (70% with Steadfast Will; 10% for other players when you have Vengeful Will).
- LP = `100 × sacrificed HP × lpModifier`; the modifier includes incense (when Corrosive Will ≥ 10), Destructive Will, and the Living Armour Self-Sacrifice upgrade.
- Cost: **20 LP per affected player** from the network, every **20 ticks** (10 with Raw Will). It fills the altar, not the network.
- With incense it consumes the incense and applies **Soul Fray**.

The **Ritual of Regeneration** is the natural partner: it gives Regeneration I for 50 ticks at **100 LP per player** per 50-tick operation (10 LP for non-players), and with Corrosive Will it can steal **1 HP from a non-player mob** to heal a player. The loop is real but **healing is the bottleneck**: the knife drains whatever is above the threshold, then the player has to heal it back. It is an attended trickle, not a replacement for a mob farm.

> [!info] Sourced
> [`RitualFeatheredKnife.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualFeatheredKnife.java): thresholds, `sacrificialDaggerCall(..., false)`, the 20-LP refresh cost, incense and will modifiers. [`RitualRegeneration.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualRegeneration.java): 100 LP per player, 50-tick refresh, Corrosive Will health steal.

## Mob sacrifice

### Dagger of Sacrifice

The **Dagger of Sacrifice** (`bloodmagic:daggerofsacrifice`) is a **melee weapon**. Hitting a non-player mob pays:

```
LP = sacrifice value × the mob's CURRENT health
```

- **100 LP per HP** for villagers, cows, chickens, horses, sheep, wolves, ocelots, pigs and rabbits; **25 LP per HP** for anything unlisted.
- **Baby monsters** pay half; the dagger refuses baby **passive** animals entirely.
- The altar must be within **2 blocks horizontally and 2 below / 1 above the mob** — the dagger searches around the **mob**, not you.
- The hit kills the mob. A full-health cow is **1,000 LP**; a full-health zombie is **500 LP**.
- **Fake players are refused** (`attacker instanceof FakePlayer` returns immediately), so a Mechanical User cannot automate it. It is a manual tool.

> [!info] Sourced
> [`ItemDaggerOfSacrifice.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemDaggerOfSacrifice.java): `lifeEssence = ratio × target.getHealth()`, baby ×0.5, `findAndFillAltar` at the target, the FakePlayer guard. Values: the pack's `config/bloodmagic-common.toml` on [[Blood Magic]].

### Well of Suffering — the mob farm

The **Well of Suffering** is the automated mob-to-LP ritual:

- Every **25 ticks**, it deals **1 damage** to every living **non-player** entity in a **21×21×21** box around the Master Ritual Stone.
- Each successful hit pays the mob's **sacrifice value** into an altar within an **11×21×11** box. That is the same **LP per HP** as the dagger: 100/HP for listed animals, 25/HP default, **half for babies**.
- It also costs **2 LP per hit** from your **network** (not the altar), and the number of hits per operation is capped by `network LP / 2`. If the network is empty, the ritual stops and gives you nausea.
- It does **not** need the mob to die: it pays per hit, so a 20-HP zombie pays **500 LP over 500 ticks** (20 hits at 25 ticks each). A 10-HP cow pays **1,000 LP over 250 ticks**.
- **Runes of Sacrifice multiply the altar's gain** by 1 + 0.10 per rune.
- It hits **all** non-player living entities in range, including farm animals, pets and villagers. Do not build the ritual next to a valuable pen.

**The 2 LP is upkeep, not income.** Older notes in this vault compared the ritual at "2 LP per 25 ticks" as if that were its output; that is the cost per hit. The output is the mob's sacrifice value.

A simple scale check, before runes:

| Farm | Gross LP | Time | Upkeep | Net |
|---|---:|---:|---:|---:|
| 1 zombie (20 HP, 25/HP) | 500 | 500 ticks | 40 | **460** (0.92 LP/tick) |
| 1 cow (10 HP, 100/HP) | 1,000 | 250 ticks | 20 | **980** (3.92 LP/tick) |
| 10 zombies | 5,000 | 500 ticks | 400 | **4,600** (9.2 LP/tick) |

A cow farm is the better per-mob target; a large zombie/spawner farm is the better per-tick one. The ritual's own damage kills them, so the farm only has to keep mobs arriving.

> [!info] Sourced
> [`RitualWellOfSuffering.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java): `performRitual` (1 damage, `sacrificialDaggerCall(lifeEssenceRatio, true)`, baby ×0.5, `maxEffects = essence / 2`), the 11×21×11 altar range, the 21×21×21 damage range, `getRefreshTime() = 25`, `getRefreshCost() = 2`. Config values: `config/bloodmagic-common.toml` (`defaultSacrificeValue = 25`, per-entity 100s).

## The pack's machines

### Sanguine Neural Networks

The **Virtual Sacrificer** turns **FE + a trained Hostile Neural Networks model** into LP in a linked altar:

- **250 ticks per operation**, **15,000,000 FE** buffer, **10–300 LP** per operation depending on the model tier.
- Catalysts multiply it **1.5×–16.66×**; **Runes of Sacrifice** then multiply the result by 1 + 0.10 per rune.
- It needs a **trained** model (a faulty model pays 0) and a **drained altar** — it stops when the altar would overflow.
- It fills the altar's main tank; the altar still needs an orb to move the LP into the network.

Full numbers and tiers: [[Sanguine Neural Networks]].

### Fire Attuned — Terrasteel to Life Essence

The **[[Fire Attuned]]** multiblock turns **Terrasteel Ingots + FE** into **Life Essence fluid** (`bloodmagic:life_essence_fluid`), which is LP once it reaches a Blood Altar (1 mB = 1 LP):

- **Tier 1** (`mm:blood_recipe1`): 6 Terrasteel + 150,000 FE, 40 ticks (2 s) → **30,000 mB** (750 mB/t).
- **Tier 2** (`mm:blood_recipe2`): 40 Terrasteel + 1,000,000 FE, 10 ticks (0.5 s) → **200,000 mB** (20,000 mB/t).
- Both tiers pay the same **5,000 LP per Terrasteel Ingot** and **5 FE per LP**; Tier 2 only adds throughput (26.7× the LP per tick).
- **It makes fluid, not network LP.** Pipe the fluid output port into a Blood Altar; the altar then needs an orb to fill the network. The altar's pipe intake — 1 LP/tick with no runes, raised by Displacement and Acceleration runes — is the bottleneck; the full method is on [[Blood from Terrasteel]].

> [!info] Sourced
> `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js` (`mm:blood_recipe1` / `mm:blood_recipe2`), and the Blood Magic quest 48 text (`blood_magic.snbt`; `kubejs/assets/ftbquestlocalizer/lang/en_us.json`), 0.0.53.3 instance. Altar fluid loop: [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L269-L289).

### BMAddon Blood Generator

The **Blood Generator** (`bmaddon:blood_generator`) is the endgame FE-to-blood machine:

- **1,000,000 mB of Life Essence per operation**, one operation **per tick**.
- **2,147,483,647 FE per operation** (the pack sets every generator value to the integer maximum). At one operation per tick that is **2.14G FE/t**, which is why the tooltip calls it **2.14 GRF/t**.
- It holds **2.14G mB** and **auto-outputs** Life Essence to adjacent fluid handlers — a pipe, a tank, or an ME interface.
- It produces **fluid**, not network LP. Pipe it into a Blood Altar (which accepts Life Essence) or into ME fluid storage; the **Blood Altar Assembler** is the AE2 machine that drinks ME Life Essence to craft altar recipes.
- It is an **endgame Extreme Crafting** item and the Blood Magic chapter's quest calls it the "Endgame Blood generator"; the recipe is not a mid-game build.

The generator makes supply irrelevant, but the altar's pipe intake limits how fast the **network** fills.

> [!info] Sourced
> [`BloodGeneratorBlockEntity.java`](https://github.com/edgemq/BloodMagicAdditions/blob/1.20.1/src/main/java/com/edgemq/bmaddon/blockentity/BloodGeneratorBlockEntity.java) (FE in, Life Essence tank out, auto-output), the [generator guide entry](https://github.com/edgemq/BloodMagicAdditions/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/bmaddon_me_automation/blood_generator.json), and the pack's `config/bmaddon-common.toml` (1,000,000 mB/op, energy 2,147,483,647, interval 1 tick, tank 2,147,483,647, autoOutput true). Quest text: `config/ftbquests/quests/chapters/blood_magic.snbt`, quest 38.

> [!warning] Correction — 2026-12-23
> This section previously said "the orb fill rate still limits how fast the **network** fills" (and the bottleneck section said a Generator "can fill the altar faster than any orb can empty it"). Piping fluid into a Blood Altar does not write to its main tank: `BloodAltar.fill` fills a **10%-of-capacity input buffer** (`bufferCapacity = 1,000 × capacityMultiplier`), and `update()` moves `(int)(20 × 1.2^Displacement)` mB from that buffer into the tank only every `max(20 − Acceleration, 1)` ticks ([`BloodAltar.java` L269-L289](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java#L269-L289), L492-L493). With no runes that is **20 mB per 20 ticks = 1 LP/tick** — slower than even a Weak orb's 2 LP/tick. A fluid source filling the altar through a pipe fills the network at the **altar's intake rate** until Displacement and Acceleration runes lift it above the orb's rate. The same limit applies to the [[Fire Attuned]] route.

### Not a confirmed source: the Woot upgrade

The **Blood Magic: Woot Addon** adds one item, the **Blood Collector Upgrade**, which **costs 10 LP per Woot kill**. The pack's sources do not say what it collects, so it is not counted as a generation method here.

## Multipliers

- **Runes of Sacrifice** — +10% LP per rune for **non-player** health (Dagger, Well, Sanguine). **Runes of Self Sacrifice** — +10% per rune for **player** health (knife, Feathered Knife). Both are additive, and Reinforced runes count twice. See [[Runes]].
- **Incense Altar** — boosts **self-sacrifice** by a percentage set by the surrounding paths. Stand within **5 blocks**; the altar gives you incense over time and turns the knife ceremonial. The caps are **+20% (no path), +60% (wooden), +120% (stone), +200% (worn stone), +300% (obsidian)**; the bonus multiplies the LP, so +300% is ×4.0.
- **Demon Will** — the Feathered Knife reads it: Raw Will halves the refresh to 10 ticks; Steadfast Will raises the health threshold to 70%; Vengeful Will lets it drain other players to 10%; Destructive Will adds to the LP modifier; Corrosive Will enables the incense path. See [[Ritual will upgrades]].
- **Living Armour** — the Self-Sacrifice upgrade adds to the Feathered Knife's LP modifier when the full set is worn.

## The pipeline bottleneck

The altar-to-orb step is the ceiling:

| Orb | Fill rate | Time for a full 10,000 LP altar |
|---|---:|---:|
| Weak | 2 LP/tick | ~5,000 ticks (4 min 10 s) |
| Apprentice | 5 LP/tick | ~2,000 ticks |
| Magician's | 15 LP/tick | ~667 ticks |
| Master | 25 LP/tick | 400 ticks |
| Archmage's | 50 LP/tick | 200 ticks |

Speed Runes raise the fill rate by **20% each**; Runes of the Orb raise the capacity the altar fills the orb to by **2% each**. For LP that arrives as **piped fluid** (the Blood Generator, the [[Fire Attuned]] Life Essence route), there is an earlier ceiling: the altar's intake loop moves only 1 LP/tick from its input buffer into its tank without runes, and Displacement and Acceleration runes raise it ([[Blood from Terrasteel#Getting the fluid into LP]]). The orb rate is the ceiling only once that intake is at least as fast.

For **crafting**, the bottleneck is different: the altar's tank and the **Blood Altar Assembler** can use Life Essence directly, without the orb.

## Designs, by stage

- **Early:** normal knife (200 LP/1 heart) and the Dagger of Sacrifice. A cow is 1,000 LP, a zombie 500; the altar must be next to the mob. This is enough to make the first orbs.
- **Mid:** Well of Suffering over a cow or zombie farm, with Runes of Sacrifice on the altar. The ritual pays per hit, so the goal is a farm that keeps mobs **arriving** in the 21³ box; the ritual does the killing.
- **Attended:** Feathered Knife + Regeneration, with the Incense Altar for the ceremonial knife. The healing rate is the limit; it is not a hands-off farm.
- **Tech:** Sanguine Neural Networks — FE and trained models, no mobs; tier 2 is the cheapest LP per FE, tier 4 the fastest.
- **Endgame:** BMAddon Blood Generator — effectively creative supply; use it for crafting or ME storage, and remember the altar intake and orb rates for the network.

## Pitfalls

- **The knife is two tools.** The normal right-click is the 200-LP/one-heart tap; the 10%-health/1,800-LP mode is the **ceremonial** knife, which needs incense.
- **The Dagger of Sacrifice cannot be automated with a fake player.** The item explicitly refuses FakePlayer attackers.
- The **Well's 2 LP is a cost.** It is paid from the network per hit; the income is the mob's sacrifice value. Do not size a farm on 2 LP per operation. The full build and pattern are on [[Well of Suffering]].
- **The Well hits everything non-player in range** — animals, pets, villagers. Keep the ritual away from anything you want alive.
- **The Well needs a network float.** With no LP in the network it stops (and causes nausea), even if the altar is full.
- **The Feathered Knife drains all players in range**, not just you. Vengeful Will lets it drain other players to 10%.
- **Incense is consumed** when the ceremonial knife or the incense-enabled Feathered Knife sacrifices; the bonus is capped by the path tier.
- **The Blood Generator outputs fluid, not network LP.** Pipe it into an altar or ME storage; the altar still needs an orb.
- **A faulty HNN model pays 0.** The Sanguine sacrificer needs a model trained to at least BASIC; it only tops up trained models.
- **The altar must be near the sacrifice.** Knife and Dagger: 2 blocks. Well and Feathered Knife: their own altar boxes.
- **LP is per player.** A bound orb or activation crystal spends its owner's network, whoever holds it.

## Sources

| Source | Supports |
|---|---|
| [`ItemSacrificialDagger.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemSacrificialDagger.java) · [`PlayerSacrificeHelper.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/util/helper/PlayerSacrificeHelper.java) | Normal 200 LP/1 heart, ceremonial 10%-health mode, altar search box |
| [`ItemDaggerOfSacrifice.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemDaggerOfSacrifice.java) | Value × current HP, baby ×0.5, FakePlayer refusal, altar at the mob |
| [`RitualWellOfSuffering.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualWellOfSuffering.java) | 1 damage/25 ticks, per-hit LP, 2 LP upkeep, ranges |
| [`RitualFeatheredKnife.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualFeatheredKnife.java) · [`RitualRegeneration.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualRegeneration.java) | Player drain, thresholds, will modifiers, healing loop |
| [`ItemBloodOrb.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/ItemBloodOrb.java) | 200 LP per right-click, one heart, network-only |
| [Incense Altar guide](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/utility/incense_altar.json) · [`TileIncenseAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileIncenseAltar.java) | Tranquility caps, incense, ceremonial knife |
| [`BloodAltar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/altar/BloodAltar.java) | Rune multipliers, orb fill rate, sacrifice calls, piped-fluid intake loop (L269-L289) |
| `fire_attuned_recipes_1.js` / `fire_attuned_recipes_2.js` (0.0.53.3 instance) · `blood_magic.snbt` quest 48 | Fire Attuned Terrasteel → Life Essence process and the pack's quoted 750 / 20,000 mB per tick |
| [Sanguine Neural Networks](https://github.com/MtcLeo05/Sanguine-Neural-Networks/tree/1.20.1) · [[Sanguine Neural Networks]] | 250-tick FE-to-LP machine, tiers and catalysts |
| [`BloodGeneratorBlockEntity.java`](https://github.com/edgemq/BloodMagicAdditions/blob/1.20.1/src/main/java/com/edgemq/bmaddon/blockentity/BloodGeneratorBlockEntity.java) · [guide](https://github.com/edgemq/BloodMagicAdditions/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/bmaddon_me_automation/blood_generator.json) · `config/bmaddon-common.toml` | FE → Life Essence, 1M mB/t, 2.14G FE/t, auto-output |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `bloodmagic-common.toml` values, `bmaddon-common.toml`, the blood-generator quest |
| [ForgeBase — Blood Magic guide](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic) · [Woot addon](https://forgebase.johnhalls.com/projectinfinity/mods/blood-magic-woot-addon) | Pack version and the Woot upgrade's 10-LP cost |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `config/bloodmagic-common.toml` and `config/bmaddon-common.toml` match the numbers in the text (`[blood_generator]`: `energyCapacity`, `maxEnergyInput` and `energyPerOperation` 2,147,483,647; `lifeEssencePerOperation` 1,000,000; `workIntervalTicks` 1; `autoOutput` true; `maxFluidOutputPerTick` 2,147,483,647); `config/ftbquests/quests/chapters/blood_magic.snbt` has quest38 with the `bmaddon:blood_generator` task and quest48 with `mm:fire_attuned_controller` plus 6 `botania:terrasteel_ingot`; `kubejs/server_scripts/mods_recipes/masterfull_machinery/fire_attuned/fire_attuned_recipes_{1,2}.js` carry the two Terrasteel → Life Essence recipes (6 → 30,000 mB, 40 → 200,000 mB).

## Related

- [[Blood Magic]] — the systems the LP feeds
- [[Soul network]] — the pool and the orb fill rates
- [[Runes]] — Sacrifice and Self Sacrifice multipliers
- [[Rituals]] — Well of Suffering, Feathered Knife and Regeneration in the ritual list
- [[Building and activating rituals]] — Dusk runes and the Tier IV altar
- [[Sanguine Neural Networks]] — the FE-to-LP machine
- [[Blood from Terrasteel]] — the [[Fire Attuned]] multiblock that turns Terrasteel into Life Essence fluid
- [[Home]]

Back to [[Blood Magic]] · [[Home]].
