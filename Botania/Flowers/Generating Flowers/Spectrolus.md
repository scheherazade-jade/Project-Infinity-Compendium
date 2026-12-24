---
type: block
subtype: generating-flower
title: Spectrolus
summary: "Spectrolus: wool-eating mana flower, 16-colour cycle, 1,200 per wool, 5,000 per sheep."
keywords:
  - spectrolus
  - wool
  - sheep
  - colour cycle
  - mana
  - botania
mod: Botania
mod_version: 1.20.1-456-FORGE
block_id: botania:spectrolus
block_ids:
  - botania:spectrolus
  - botania:floating_spectrolus
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/botania
  - generating-flower
  - mana
---

# Spectrolus

> [!abstract] In one line
> Spectrolus: wool-eating mana flower, 16-colour cycle, 1,200 per wool, 5,000 per sheep.

The **Spectrolus** is Botania's wool-eating mana flower, and it takes payment before it checks whether it wants it: **every wool block item dropped near it is consumed**, but only the **one colour it currently wants** pays — and that colour moves one step along the spectrum with every correct feed. Start it wrong and it eats your wool for nothing.

Feeding it a **sheep** instead is worth a little over four times as much, but the flower kills the sheep to get it — any sheep in its block, not just the right one.

## On this page

- [[#At a glance]]
- [[#The colour cycle]]
- [[#Feeding it wool]]
- [[#Feeding it sheep]]
- [[#Making one]]
- [[#Running one]]
- [[#In this pack]]
- [[#Pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Block / item id | `botania:spectrolus` · floating: `botania:floating_spectrolus` |
| Kind | Generating flower — fills a mana buffer, needs a spreader |
| Mana buffer | **16,000** |
| Correct wool item | **1,200** mana, then the cycle advances |
| Wrong wool item | **0** mana — and it is still consumed |
| Correct sheep | **5,000** mana, then the cycle advances |
| Baby sheep | **1** mana (the source's own comment: *"you are a monster"*) |
| Sheared or wrong-colour sheep | **0** mana — and it still dies |
| Item range | **3×3×3** box, one block in every direction |
| Sheep position | must be **inside the flower's own block** |
| Spreader link | up to **6 blocks**, bound with the Wand of the Forest |
| Next colour | shown as an item icon by hovering with the **Wand of the Forest** |
| Wool only | `minecraft:*_wool` blocks; carpet, glass and terracotta are ignored |

## The colour cycle

It starts on **white** and steps through the 16 dye colours in id order, one step per successful feed, wrapping from black back to white:

| Step | Colour | Step | Colour |
|---|---|---|---|
| 1 | **White** | 9 | **Light Gray** |
| 2 | **Orange** | 10 | **Cyan** |
| 3 | **Magenta** | 11 | **Purple** |
| 4 | **Light Blue** | 12 | **Blue** |
| 5 | **Yellow** | 13 | **Brown** |
| 6 | **Lime** | 14 | **Green** |
| 7 | **Pink** | 15 | **Red** |
| 8 | **Gray** | 16 | **Black** |
| — | *(then back to White)* | — | |

The order is `DyeColor.byId(nextColor.getId() + 1)`, so it is the registry order above, not the order wool appears in your inventory.

Two rules follow, and they are the whole flower:

- **A wrong colour never advances the cycle.** It is eaten and gives nothing, so the flower stays on the same colour until you feed it the right one.
- **Only a success advances it.** A sheep and a wool item both pay and both step the cycle forward by one.

> [!info] Sourced
> [`SpectrolusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/SpectrolusBlockEntity.java): `WOOL_GEN = 1200`, `SHEEP_GEN = 5000`, `BABY_SHEEP_GEN = 1`, `RANGE = 1`, `getMaxMana() = 16000`, `nextColor` starting at `DyeColor.WHITE`, and `addManaAndCycle` doing `nextColor.getId() + 1` with a wrap from `BLACK` to `WHITE`. The link range is `GeneratingFlowerBlockEntity.LINK_RANGE = 6`; the hitbox is `RadiusDescriptor.Rectangle.square(pos, 1)`.

## Feeding it wool

Drop wool block items in the **3×3×3 box** around the flower. Every wool entry in that box is destroyed — the expected colour pays **1,200** mana, everything else pays nothing:

| Dropped wool | Mana | Cycle |
|---|---|---|
| The colour it wants | **+1,200** | advances one step |
| Any other colour | **0** | unchanged |
| Carpet, stained glass, terracotta | not touched | unchanged |

Two consequences:

- **It eats while it is full.** There is no "buffer full" check before it consumes; `addMana` clamps at 16,000 and the rest is lost. 16,000 ÷ 1,200 is **13.33 wool** (my inference: arithmetic on the two constants), so a Spectrolus with no spreader attached will burn about 13 correct feeds and then keep destroying wool for no return.
- **Items sitting one block away still count.** The box is one block in every direction, including below, so a stray wool stack on the floor beside it will be eaten.

> [!info] Sourced
> The item loop selects `ItemEntity`s in `pos ± RANGE` using `DelayHelper.canInteractWithImmediate`, tests `ColorHelper.isWool(Block.byItem(stack))`, compares against `ColorHelper.WOOL_MAP.apply(nextColor).asItem()`, then calls `target.discard()` **outside** the colour check — which is why wrong wool is consumed too. `ColorHelper.getWoolColor` only accepts `minecraft:*_wool`, so carpet is not wool to this flower. `addMana` is `this.mana = Math.min(getMaxMana(), this.mana + mana)`.

## Feeding it sheep

A sheep standing **in the flower's block** is worth far more than its wool, at a price:

| Sheep in the flower's block | Mana | What happens |
|---|---|---|
| Unsheared, colour matches | **+5,000** | cycle advances, sheep is killed |
| Unsheared, wrong colour | **0** | sheep is killed anyway |
| **Sheared** | **0** | sheep is killed anyway |
| **Baby** | **+1** | sheep is killed anyway |

The kill is not conditional on the colour: `sheep.setHealth(0)` runs for **every** sheep the flower finds in its own block. The only checks guard the mana — `!sheep.isSheared() && sheep.getColor() == nextColor`. The flower plays a sheep death sound, an eat sound and puffs of mutton and wool, and it credits **no player** with the kill.

Practical reading: do not build the sheep pen on or beside the flower unless you mean to lose the sheep. A live unsheared sheep of the right colour is **5,000**; shearing it first drops that to **0** and still kills it.

> [!info] Sourced
> `getEntitiesOfClass(Sheep.class, new AABB(getEffectivePos()), Entity::isAlive)` — the block's own cube, with the source's comment *"sheep need to enter the actual block space"*. The mana branch is the sheared/colour check; `sheep.setHealth(0)` sits outside it. The sound pair is `SoundEvents.SHEEP_DEATH` and `GENERIC_EAT`.

## Making one

**Petal Apothecary** (any seed reagent in the bowl):

| Ingredient | Count |
|---|---|
| Any **red** petal | 2 |
| Any **green** petal | 2 |
| Any **blue** petal | 2 |
| Any **white** petal | 2 |
| **Rune of Winter** | 1 |
| **Rune of Air** | 1 |
| **Pixie Dust** | 1 |

The Pixie Dust makes this an **Alfheim-gated** flower: it is the elven trade from a Mana Pearl, so the portal has to be running first — see [[Elven Gateway Core]].

The **Floating Spectrolus** is the usual shapeless craft: any floating flower + a Spectrolus. In this pack the reverse also works — `reverse_floating.js` adds a shapeless recipe from every floating flower back to its normal form, Spectrolus included.

> [!info] Sourced
> [`petal_apothecary/spectrolus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/spectrolus.json) and [`floating_spectrolus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_spectrolus.json). In-pack: ForgeBase's [Spectrolus page](https://forgebase.johnhalls.com/projectinfinity/items/botania/spectrolus) lists the petal recipe as the mod's own at 0.0.53.2 and the `minecraft:kjs/botania_spectrolus` (floating → normal) as pack-added; the script is `overrides/kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`. The Pixie Dust trade is on [[Elven Gateway Core]].

## Running one

- **Bind a Mana Spreader with the Wand of the Forest.** The flower only pushes mana into a bound spreader within 6 blocks; unbound, the 16,000 buffer just fills.
- **Read the next colour off the wand.** Hovering the flower with the Wand of the Forest puts the wanted wool's icon and name on the HUD — guessing is how wool gets wasted.
- **Feed in cycle order.** Because only correct feeds advance, a line of wool dropped in the 16-colour sequence runs the whole spectrum without waste; any other order gets eaten for nothing.
- **The cycle lives on the flower.** It is stored in the block entity's NBT (`nextColor`), so it persists across reloads but **not across breaking and replacing** — a fresh Spectrolus starts on white again.
- **Sheep are a mana source with a body count.** 5,000 each, but every sheep in the block dies, and a sheared one is worth nothing.

> [!info] Sourced
> `emptyManaIntoCollector()` runs every tick and moves up to the spreader's free capacity; `WandHud.renderHUD` draws `ColorHelper.WOOL_MAP.apply(flower.nextColor)` as an item with its name. `writeToPacketNBT`/`readFromPacketNBT` store `nextColor` under `TAG_NEXT_COLOR` (and sync it to clients for the HUD). `SpecialFlowerBlockEntity.getModulatedDelay` adds 0 ticks on normal soil, 5 on podzol and 10 on mycelium before a dropped item is eligible — and `canInteractWithImmediate` skips the inherent delay that ordinary flowers apply (60 ticks there, 59 for generating).

## In this pack

- **Recipe: the mod's own.** No KubeJS override touches the petal-apothecary recipe at 0.0.53.2.
- **Floating ↔ normal both work.** The pack adds the reverse recipe for all **52** flowers in its list.
- **ProjectE gives it an EMC of 16** (`overrides/config/ProjectE/pregenerated_emc.json`), which is far below what its ingredients are worth — on a ProjectE world it is easier to transmute one than to craft it. That is a pack quirk, not a mod value.
- **No quest asks for it.** The Botania chapter's **80** quests in the 0.0.53.3 instance do not include a Spectrolus task (no `spectrolus` in `botania.snbt` or any other chapter); the Lexica's own *Spectrolus Setup* challenge (feed it only from inside the system, 100% efficiency) is the only guidance the mod gives.

> [!warning] Correction — 2026-12-23
> This line previously said "the Botania chapter's 79 quests", from ForgeBase's count. The instance's `config/ftbquests/quests/chapters/botania.snbt` has 80 top-level quests (80 quest `id` entries).

## Pitfalls

- **Wrong wool is eaten, not returned.** There is no refund and no "wrong item" feedback beyond the missing mana.
- **A stack is one payment.** It discards the whole item entity, so 64 wool pay 1,200 once. Feed singles, not stacks.
- **It consumes while full.** Keep a spreader draining it; a full flower is a wool shredder.
- **Every sheep in its block dies.** Right colour, wrong colour, sheared, baby — `setHealth(0)` is unconditional.
- **The sheep must be in the flower's own block**, not one block away. The check is `new AABB(getEffectivePos())`.
- **Items one block away are in range.** The item box is 3×3×3; clear your floor.
- **Breaking it resets the cycle to white.** Long farms should not move the flower.
- **Wool blocks only.** Carpet and other dyed blocks are ignored, so a carpet-based sheep setup does nothing.
- **No player is credited for the sheep kill.** The death has no player source, so do not count on Looting or player-kill behaviour from it (**my inference**: the code sets health directly and passes no damage source).
- **The colour order is registry order**, not the order of a rainbow you might draw: light blue comes before yellow, and blue comes after purple.

## Sources

| Source | Supports |
|---|---|
| Lexica: [Spectrolus](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/generating_flowers/spectrolus.json) | Entry text: eats any wool, pays only for the wanted colour, cycle starts at white, wand shows the colour |
| Lexica: [Spectrolus Setup](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/resources/assets/botania/patchouli_books/lexicon/en_us/entries/challenges/spectrolus_setup.json) | The self-contained-farm challenge, 100% efficiency goal |
| [`SpectrolusBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/flower/generating/SpectrolusBlockEntity.java) | All mana values, the cycle, the sheep and item loops, buffer, HUD |
| [`GeneratingFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/GeneratingFlowerBlockEntity.java) | 16,000 buffer handled here; `LINK_RANGE = 6`; `emptyManaIntoCollector` |
| [`SpecialFlowerBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/api/block_entity/SpecialFlowerBlockEntity.java) · [`DelayHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/helper/DelayHelper.java) | Item delay by soil, and the 59/60-tick inherent delay the immediate check skips |
| [`ColorHelper.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/helper/ColorHelper.java) | `isWool` accepts only `*_wool`; the wool map used for the wanted colour |
| [`petal_apothecary/spectrolus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/petal_apothecary/spectrolus.json) · [`floating_spectrolus.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/floating_spectrolus.json) | The recipe |
| Project Infinity 0.0.53.2 pack zip: `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js`, `config/ProjectE/pregenerated_emc.json`, `config/ftbquests/quests/chapters/botania.snbt` | Pack-added reverse recipe, EMC 16, and that no quest covers it |
| [ForgeBase — Spectrolus](https://forgebase.johnhalls.com/projectinfinity/items/botania/spectrolus) | Pack recipe dump at 0.0.53.2: the petal recipe is the mod's, the floating reverse is pack-added |

> [!info] Sourced
> **Game files (0.0.53.3 instance, checked 2026-12-23):** `mods/Botania-1.20.1-456-FORGE.jar` has `petal_apothecary/spectrolus.json` and `floating_spectrolus.json`; `config/ProjectE/pregenerated_emc.json` gives `botania:spectrolus` 16; `kubejs/server_scripts/mods_recipes/botania/reverse_floating.js` lists 52 flowers (including `spectrolus`); no quest in `config/ftbquests/quests/chapters/` names `spectrolus`.

## Related

- [[Elven Gateway Core]] — Pixie Dust, one of the flower's ingredients
- [[Generating Flowers]] — the family it belongs to, with every sibling's numbers
- [[Flowers]] — how flowers are made and filed
- [[Home]] — the rest of the compendium

Back to [[Home]].
