---
type: reference
title: Demon Will crystals
summary: "Five Demon Will crystals and Crystal Clusters: growth, splitting, harvesting and recipes."
keywords:
  - demon will
  - will crystal
  - crystal cluster
  - raw
  - steadfast
  - corrosive
  - destructive
  - vengeful
mod: Blood Magic
mod_version: 3.3.8-50
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/blood-magic
  - demon-will
---

# Demon Will crystals

> [!abstract] In one line
> Five Demon Will crystals and Crystal Clusters: growth, splitting, harvesting and recipes.

**Will Crystals** are the bottled form of Demon Will: one item per aspect, plus a block form called a **Crystal Cluster** that grows more of itself. There are five crystals, and only one of them can be grown from scratch — the other four come out of a ritual that splits a raw cluster apart.

The rituals that change behaviour by aspect are on [[Ritual will upgrades]]. This page is only about making and collecting the crystals.

| Crystal | Item id | Block (cluster) |
|---|---|---|
| **Demon Will Crystal** (raw) | `bloodmagic:defaultcrystal` | Raw Crystal Cluster |
| **Steadfast Will Crystal** | `bloodmagic:steadfastcrystal` | Steadfast Crystal Cluster |
| **Corrosive Will Crystal** | `bloodmagic:corrosivecrystal` | Corrosive Crystal Cluster |
| **Destructive Will Crystal** | `bloodmagic:destructivecrystal` | Destructive Crystal Cluster |
| **Vengeful Will Crystal** | `bloodmagic:vengefulcrystal` | Vengeful Crystal Cluster |

> [!info] Sourced
> Names are the mod's English lang entries, and the five-type list is `EnumDemonWillType` on the 1.20.1 branch: `DEFAULT`, `CORROSIVE`, `DESTRUCTIVE`, `VENGEFUL`, `STEADFAST`. The item ids are the registration names in [`BloodMagicItems.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/BloodMagicItems.java) and the generated lang file.

## On this page

- [[#The crystal loop]]
- [[#1. Raw crystals: the Demon Crystallizer]]
- [[#2. The four aspects: Resonance of the Faceted Crystal]]
- [[#3. Growing more of one aspect]]
- [[#4. Automating collection]]
- [[#5. What the loop actually yields]]
- [[#6. Pitfalls]]
- [[#Sources]]
- [[#Related]]

## The crystal loop

```
Demon Will (from mobs, or a Tartaric Gem)
        │  burn in a Demon Crucible
        ▼
chunk aura ── 100 cap per type ──▶ Demon Crystallizer ──▶ Raw Crystal Cluster
                                                              │ grows to 7 spires
                                                              ▼
                                            Resonance of the Faceted Crystal
                                                              │
                    ┌───────────────┬───────────────┬─────────┴─────────┐
                    ▼               ▼               ▼                   ▼
                 Steadfast       Corrosive      Destructive          Vengeful
```

Everything after the first cluster repeats: a cluster of any type grows more spires from aura of that same type, and those spires can be broken back into crystals.

## 1. Raw crystals: the Demon Crystallizer

Raw will comes from a **Sentient Sword** or a **Soul Snare** kill, stored in a **Tartaric Gem**. Burn it in a **Demon Crucible** to fill the chunk's aura.

A **Demon Crystallizer** placed with an **empty block above it** does the rest:

| Fact | Value |
|---|---|
| Will for the first spire | **99** (the book says 100) |
| Time for the first spire | **1,000 ticks** ≈ 50 s |
| Aura type it uses | the **highest** type in the chunk |
| Max spires per cluster | **7** |
| Will per extra spire | **45** of the cluster's own type |
| If only raw will is present | **90** will and **0.6×** speed |
| Crystal burn value | **50** will |

It forms **one** cluster and then stops, because the block above is now occupied. To start a second cluster you need a second Crystallizer, or craft a cluster block from 4 crystals of that aspect.

> [!info] Sourced
> [`TileDemonCrystallizer.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrystallizer.java#L21-L54) (99 will, 1,000 ticks, highest type, empty block above) and [`TileDemonCrystal.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrystal.java#L21-L23) (45 / 90 / 0.6× / 7 spires). The book's 100-vs-99 difference is in [`crystallized_will.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/crystallized_will.json).

**Harvesting a cluster:**

- **Pickaxe** — breaks the whole cluster, dropping **one crystal per spire**.
- **Empty hand** — breaks **one** spire off and leaves the rest, but only if you carry **more than 512 will** of your largest type in Tartaric Gems.

> [!warning] The crucible only eats when the aura is low
> Its single slot only reacts to Will Gems and discrete will items (crystals qualify), and it consumes a crystal only while that chunk's will for its type is **at or below 50**. The aura is per chunk and caps at **100 per type**. A **Demon Pylon** moves will between neighbouring chunks at up to 1 per tick per chunk per type — too slow to be your main supply, but enough to bridge a badly placed farm.

## 2. The four aspects: Resonance of the Faceted Crystal

**Resonance of the Faceted Crystal** takes a well-grown **raw** cluster and splits it into four aspected clusters, one at each elemental Ritual Stone.

```
        [raw cluster, 5+ spires, exactly 2 blocks above]
                              │
                        Master Ritual Stone
             ┌────────────┬───┴────────┬────────────┐
          Fire rune    Earth rune    Water rune   Air rune
             │             │             │            │
          Vengeful      Corrosive     Steadfast   Destructive
```

| Requirement | Value |
|---|---|
| Activation | **20,000 LP** |
| Refresh | every **20 ticks** |
| Running cost | 1,000 LP **checked**, never syphoned in this build |
| Raw cluster needed | at least **5 spires**, type must be **raw** |
| Spires consumed | **4** per activation |
| Output | **+1 spire** to each of the four aspect clusters |
| Diviner | **Ritual Diviner [Dusk]** (Dusk runes → Tier IV altar) |

The rune mapping is the mod's own: **Fire → Vengeful, Earth → Corrosive, Water → Steadfast, Air → Destructive**. The ritual refuses to act if any of the four target spots holds the wrong block, a wrong-aspect cluster, or a cluster already at 7 spires.

> [!info] Sourced
> [`RitualCrystalSplit.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalSplit.java#L43-L120) for the geometry and the four outputs, [L193-L196](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalSplit.java#L193-L196) for the Fire/Earth/Water/Air runes, and [L185-L187](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalSplit.java#L185-L187) for the 1,000 LP refresh cost. The guide's own page is [`aspected_will.json`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/aspected_will.json).

> [!warning] My inference
> The class checks the network for 1,000 LP but never calls `syphon`; unlike the harvest ritual, it does not charge per activation. Treat the split as free apart from the four spires it eats.

**Aspect economics:** a split cluster grows like any other, but drinks **its own** aura type. If the chunk only has raw will, it grows at 90 will per spire and 0.6× speed — so for a dedicated aspect farm, burn that aspect's crystals in the chunk.

## 3. Growing more of one aspect

1. Burn crystals of that aspect in a **Demon Crucible** in the chunk.
2. Keep the chunk's aura of that type stocked; the cluster drinks it.
3. Put a **Will Catalyst** of the matching aspect on the cluster (use on the cluster). It cuts the spire cost **45 → 25**, multiplies growth **×10**, and holds **200 will of dose = 10 spires**. Double-dosing caps at 400 and gives 20 spires.

Catalysts are made in the **Hellfire Forge** from nether wart, **Tau Oil**, sulfur dust and a crop, with **400 will present** and **20 will consumed**. Tau Oil is 3 Tau Fruit + bone meal at the Alchemy Table (500 LP, 200 ticks), so the catalyst chain wants a [[Tau Fruit]] farm.

Alternatively, **4 crystals of one aspect → 1 cluster block** in the Hellfire Forge (1,200 will minimum, 100 drained per craft); place it and it starts growing without a Crystallizer.

## 4. Automating collection

Four rituals do the work. All four are Blood Magic rituals, so they are built and switched on the normal way — see [[Building and activating rituals]].

| Ritual | Job | Activation | Running cost | Cycle | Area |
|---|---|---|---|---|---|
| **Crack of the Fractured Crystal** | Breaks **one** crystal off a cluster, drops it in place | 40,000 LP | **50 LP per crystal** | every 25 ticks | 7×5×7, from **+2 to +6** above the master |
| **Call of the Zephyr** | Sucks item entities into a linked inventory | 1,000 LP | **1 LP per item** | every tick | 11×11×11 around the master; chest **1 above** it |
| **Gathering of the Forsaken Souls** | Applies catalysts from a chest to clusters | 40,000 LP | **2 LP per catalyst** | every 25 ticks | 7×5×7, from **−3 to −7** below the master; chest **2 above** |
| **Resonance of the Faceted Crystal** | One-off: splits raw into the four aspects | 20,000 LP | 1,000 LP check | every 20 ticks | see above |

The **harvest** and **forsaken-soul** rituals both use Dusk runes, so they need the **Ritual Diviner [Dusk]** and a Tier IV altar. The **Zephyr** is all Air and builds with the base Diviner.

> [!info] Sourced
> [`RitualCrystalHarvest.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalHarvest.java#L24-L28) · [`RitualZephyr.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualZephyr.java#L30-L35) · [`RitualForsakenSoul.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualForsakenSoul.java#L34-L39).

> [!warning] The book is wrong about this one
> The guide text says every cluster in range has a crystal broken off. The class hard-codes `maxEffects = 1` and stops after the first successful break ([`RitualCrystalHarvest.java` L44-L70](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalHarvest.java#L44-L70)). **One ritual = one crystal per 1.25 s**, no matter how many clusters it covers. What is true is that it never breaks the last spire: `dropSingleCrystal()` only fires while the cluster has more than one, so a cluster is trimmed to one spire and regrows.

### A layout that works

Default ranges make this a stack, not a puzzle: the harvest zone points up and the catalyst zone points down.

```
  Y+6   [ chest of Will Catalysts ]
  Y+4   ───── Gathering of the Forsaken Souls ring ─────   catalyst zone −7..−3
  Y+2
  Y     ██ cluster ██ cluster ██ cluster     ← crystals drop here
  Y     [Demon Crucible]   [Demon Crystallizer, air above it]
  Y-2   ───── Crack of the Fractured Crystal ring ──────   harvest zone +2..+6

  beside the clusters, same Y:
        [Call of the Zephyr master]  with  [collection chest]  directly above
```

Build rules:

- **Crucible, clusters and Crystallizer in one chunk.** Aura is per chunk; clusters only drink the aura of their own chunk.
- **Harvest ring below the clusters** — its zone starts 2 blocks above the master.
- **Catalyst ring above the clusters** — its default zone is 3–7 blocks below the master. If the geometry does not fit, the **Ritual Tinkerer's Define Area** mode can move the zone.
- **Zephyr within 5 blocks of the drops**, chest directly above its master. It picks up **everything** in range, so keep loose items out.
- **The Crystallizer needs air above it** and 99 will in the chunk; one Crystallizer = one cluster.
- **Chunk-load the area.** Rituals and clusters only tick in loaded chunks.

### Feeding crystals back

| Method | Result |
|---|---|
| Chest → **hopper** → Crucible | Burns everything; nothing is exported |
| **Routing network**: Input Node on the chest, Output Node on the Crucible, Output Node on storage | Fills the Crucible first, then overflows to storage |

Routing basics: one Master Routing Node per network, Input/Output/relay nodes, links up to 16 blocks, one operation per second moving 16 items by default. Each **Basic Routing Logic Upgrade** adds 8 items (max 144 per operation), each **Basic Routing Speed Upgrade** removes 1 tick from the 20-tick cycle (down to every tick with 19). Filters are per side; on an Output Node the quantity is how much to fill the target inventory with.

Any other logistics in the pack works too — the Crucible is an ordinary one-slot inventory.

## 5. What the loop actually yields

This is the part that decides whether it is worth building. A crystal burns for **50 will**, and a spire costs **45** (or **25** with a catalyst), so most of the harvest has to go back in as fuel.

| | Will per spire | Refund per crystal | Net | Share of harvest you can keep |
|---|---|---|---|---|
| No catalyst | 45 | 50 | +5 | **~10%** |
| Catalysed | 25 + ~2 amortised catalyst | 50 | ~23 | **~46%** |

So a self-contained loop is a **will recycler with a trickle of crystals**, not a crystal printer. To export **all** the crystals, the chunk's aura has to be paid for from outside the loop.

Growth speed is `1/200 × √(aura/200)` per second per cluster:

| | At aura 100 | Per cluster per hour |
|---|---|---|
| No catalyst | one spire per **~283 s** | ~13 |
| Catalysed (×10) | one spire per **~28 s** | ~128 |

The harvest ritual's ceiling is **48 crystals/minute** (one per 25 ticks), so one ritual keeps up with about **22 catalysed clusters** before the ritual is the bottleneck. Aura is the other cap: 100 per type means a cluster cannot bank much more than two spires' worth of will at 45 each (four at 25).

**My inference:** the numbers above are computed from the constants in the source, not measured in game. They are close enough for sizing, not for promising a rate.

## 6. Pitfalls

- **One Crystallizer, one cluster.** The block above being occupied is what stops it.
- **Crystallizer picks the highest type in the chunk.** A raw stack next to an aspect farm will steal the crystallizer.
- **Aura cap is 100 per type per chunk**, and it is not shared between chunks.
- **The harvest ritual trims, never kills.** Do not expect it to clear a cluster.
- **It also harvests any aspect in range** — mixed farms work, but the drops mix.
- **Catalysts must match the cluster's aspect**, or `applyCatalyst` refuses them.
- **The catalyst chest is the inventory 2 blocks above the forsaken soul master**, and only the first block position is used.
- **The crucible consumes only while the chunk is at or below 50 will**, so a full aura simply parks the crystals in its slot.
- **The Zephyr has no filter.** It will hoover up dropped tools as happily as crystals.
- **Right-clicking an active ritual with the crystal restarts it and charges the activation cost again.** Stop it with redstone, not by clicking.

## Sources

| Source | Supports |
|---|---|
| [Guide: Crystallized Will](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/crystallized_will.json) | Crystallizer, spire costs, harvest by hand/pickaxe |
| [Guide: Demon Will Aspects](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/aspected_will.json) | The four aspects and the rune mapping |
| [Guide: Will Catalysts](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/will_catalysts.json) | Catalyst effect, cluster recipes, the slow-loop warning |
| [Guide: Demon Will Aura](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/will_manipulation/aura.json) | Aura per chunk, cap, crucible, pylon |
| [Guide: Routing Nodes](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/demon_will/item_routing/routing_nodes.json) | Node types, filters, direction |
| [Catalyst recipe](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/soulforge/raw_catalyst.json) · [Tau Oil recipe](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable/tau_oil.json) | Inputs, 400-will minimum / 20-will drain, Tau Oil cost |
| [`TileDemonCrystallizer.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrystallizer.java) | 99 will, 1,000 ticks, highest type |
| [`TileDemonCrystal.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrystal.java) | 45/90 will, 0.6×, 7-spire cap, catalyst fields |
| [`BlockDemonCrystal.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/block/BlockDemonCrystal.java#L143) | 512-will hand harvest |
| [`TileDemonCrucible.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileDemonCrucible.java#L93-L100) | Single slot, crystal consumption |
| [`RitualCrystalSplit.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalSplit.java) | Split geometry, 4-spire cost, rune mapping |
| [`RitualCrystalHarvest.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualCrystalHarvest.java) | Range, cost, one-crystal limit |
| [`RitualZephyr.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualZephyr.java) | Range, chest, 1 LP per item |
| [`RitualForsakenSoul.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/ritual/types/RitualForsakenSoul.java) | Catalyst application, zones, costs |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/BloodMagic-1.18-1.20.1-3.3.8-50.jar` holds the five crystal items in its lang, the `soulforge/*_crystal_block.json` recipes and the `crystal_split`/`crystal_harvest`/`crystal_catalyst` guide entries; no `kubejs` file in the instance mentions demon crystals.

## Related

- [[Ritual will upgrades]] — what each aspect does to the 32 rituals
- [[Rituals]] — the full ritual list
- [[Tau Fruit]] — the crop behind Tau Oil and the aspect Will Catalysts
- [[Building and activating rituals]] — selecting, building and switching on any of these
- [[Blood Magic]] — the LP systems behind the rituals

Back to [[Blood Magic]] · [[Home]].
