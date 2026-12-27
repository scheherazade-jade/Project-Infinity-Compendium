---
type: reference
title: Tips
summary: "Short practical answers to common questions, across mods."
keywords:
  - tips
  - faq
  - quick answers
  - how to
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-16
tags:
  - tips
---

# Tips

> [!abstract] In one line
> Short practical answers to common questions, across mods.

Short answers to questions the vault gets asked, kept here so they are findable without reading a whole mod page.

## On this page

- [[#Infinite water for the Mechanical Apothecary]]
- [[#Keep the apothecary's water off the AE2 pattern]]
- [[#Empty the Mechanical Apothecary before breaking it]]
- [[#Take an exact number of items from the ME system into a chest]]
- [[#Feed a Primitive Hydration Cell to the ARC through routing nodes]]
- [[#Stop an empty bucket clogging the Alchemy Table]]
- [[#What to do with a Creeper Minion Egg]]
- [[#Why a Warp + Bore lens isn't sending the broken block back]]
- [[#Heat sources for the Porcelain Crucible]]
- [[#Sources]]
- [[#Related]]

## Infinite water for the Mechanical Apothecary

The apothecary drinks **1,000 mB/s** while it crafts, so its 8,000 mB tank is only eight seconds of work.

**Use a Mekanism Electric Pump.** One water source block is enough in this pack: `pumpWaterSources = false` only stops the pump **removing** the block, so it keeps producing water from the same block. The pump has a **10,000 mB** tank, uses **100 FE/t**, pumps **1,000 mB per 19 ticks** at base, and emits **256 mB/t** from its **top** face.

- Water source → Electric Pump → apothecary directly above, or a pipe/tank on the pump's top face.
- One base pump just covers the apothecary's draw; Speed Upgrades give headroom.
- The pump does **not** require air, but its **top face** must be open or connected — it only outputs upward. It has a **10,000 mB output tank**: pipes can pull from it, not push into it. The claim that it needs air and stores no water does not match the code; the only “air” rule is practical — leave the top face clear or connect a pipe/tank.

Full detail and code citations: [[01. Mekanism#Electric Pump|Mekanism#Electric Pump]].

### Alternatives

- **NuclearCraft Pump + Water Collector** — the quest-book *Infinite Water* route. The collector is a catalyst, not fuel. The base collector is too slow for continuous crafting; the compact one covers it.

  | Collector | Water per operation |
  |---|---:|
  | Water Collector | 200 mB |
  | Compact Water Collector | 2,000 mB |
  | Dense Water Collector | 10,000 mB |

- **Industrial Foregoing Water Condensator** — needs at least two water source blocks touching it and makes about **100 mB/s** with five faces. Slower, but it works without a pump.
- **A bucket** — 1,000 mB per right-click, eight fills per tank, eight crafts.

## Keep the apothecary's water off the AE2 pattern

The pack's own quest text: *"Can't provide water via AE2 so provide it with water somehow and delete the water from the pattern."* Feed water with a pipe, not a crafting pattern.

## Empty the Mechanical Apothecary before breaking it

Its `shouldDropInventory` is false, so breaking it **voids** the tank and all 21 slots. See [[02. Mechanical Apothecary#Pitfalls|Mechanical Apothecary#Pitfalls]].

## Take an exact number of items from the ME system into a chest

The block for this is AdvancedAE's **ME Stock Export Bus** (`advanced_ae:stock_export_bus_part`). It exports from ME network storage into the inventory it faces and keeps each filtered stack at a configured amount: it counts what is already in that inventory and will not insert above the number. A plain Export Bus has no count setting and just keeps exporting.

1. Place the bus on the chest and connect it to the ME network. It is an Export Bus subpart, so it needs a channel and power.
2. Open its GUI and drag the chosen items into the filter slots.
3. **Middle-click** (the pick-block key) a filter slot and enter the amount to keep. Two stacks of one item is `128` in one slot — the amount runs past one stack, so there is no need to put the item in two slots. For a mixed selection, set each item's own amount: `64` + `64` gives two stacks in total; `128` on each gives two stacks of every chosen item.
4. The bus fills the chest to those amounts and stops. If the chest already holds more than the set amount, it does nothing and **does not pull the excess back out**.

- **Filter capacity:** 18 filter slots on the bus, plus 9 per Capacity Card (up to 63 with 5 cards); 6 upgrade slots. It takes the usual Export Bus cards, including a **Crafting Card** (crafts missing items up to the target amount) and a **Redstone Card**.
- **It maintains the target:** removing items from the chest lets the bus top it back up to the configured amount. For a one-off delivery, disconnect or remove the bus once the chest is filled, or gate it with a Redstone Card.
- **Recipe:** Calculation Processor + Export Bus + Logic Processor in one crafting-table row (`advanced_ae:stock_export_bus`). The pack's AE2 Addons quest asks for this bus alongside the ME Import Export Bus and ME Advanced IO Bus.

## Feed a Primitive Hydration Cell to the ARC through routing nodes

The Blood Magic routing network does **not** treat the hydration cell specially — the limit is the ARC's faces, and those are hardcoded. The **Primitive Hydration Cell** (`bloodmagic:primitive_hydration_cell`) is in `#bloodmagic:arc/hydrate`, which is one of the tags inside `#bloodmagic:arc/tool`, so the top face does accept it.

- **Put the Output Routing Node directly above the ARC.** The ARC accepts tools only through its top face, into slot 0. A node **beside** the ARC sends the cell into slot 6 (the input) instead — the cell disappears from the source and sits in the input slot while the tool slot stays empty. A node **below** cannot insert at all.
- **Filter the Down side of that node.** Open the Output Node, select the side showing the ARC (Down, with the node on top), and put a **Standard Item Filter** holding the Primitive Hydration Cell in that side's slot. A side with no filter moves nothing.
- **Use an Input Routing Node at the source chest**, with a filter holding the cell on the side facing the chest. Input pulls from an inventory into the network; Output inserts into an inventory — swapping the two does nothing.
- **Link the network with the Node Router.** Exactly one Master; every node must be linked to it or to another linked node, each link within 16 blocks. Putting nodes next to each other does not link them.
- **The tool slot takes one tool.** While a cell sits in slot 0 the network cannot insert another; it refills after the old one breaks.
- **A redstone signal at a node disables its connection** — unpower the node or the route if it is next to redstone.

See [[04. Alchemical Reaction Chamber#Feeding it with Blood Magic routing nodes|Alchemical Reaction Chamber#Feeding it with Blood Magic routing nodes]] and [[11. Routing nodes|Routing nodes]].

## Stop an empty bucket clogging the Alchemy Table

An [[01. Blood Magic|Alchemy Table]] recipe that takes a water bucket leaves an **empty bucket in the same input slot** — not in the output slot. When the craft finishes, `TileAlchemyTable.consumeInventory` replaces every input stack that has a crafting remainder with that remainder (`getCraftingRemainingItem`); a water bucket's remainder is one empty bucket. That is why an extractor on the output face leaves the bucket behind.

It clogs the table because recipe matching compares the **number of non-empty input slots** with the recipe's input count — one non-empty slot per ingredient, whatever the stack size. A leftover bucket in slots 0–5 breaks that count for the next recipe, so the table stops matching until the bucket is removed; anything the inserter adds meanwhile piles up in the other input slots.

**Fix 1 — use the Water Sigil alternate where one exists.** The **Water Sigil** (`bloodmagic:watersigil`) is an `IAlchemyItem` whose `isStackChangedOnUse` is `false`, so the table leaves it untouched in its slot: it is a reusable ingredient and never turns into a bucket. Blood Magic 3.3.8 ships a sigil alternate for six recipes:

| Water recipe | Sigil alternate | LP (water recipe → sigil) | Ticks | Tier |
|---|---|---:|---:|---:|
| `clay_from_sand` (2 sand + water bucket) | `clay_from_sand_sigil` | 50 → 350 | 100 | 2 |
| `leather_from_flesh` (4 rotten flesh + flint + water bucket) | `leather_from_flesh_sigil` | 100 → 400 | 200 | 1 |
| `reagent_frost` (packed ice + snow block + snowball + water bucket) | `reagent_frost_water_sigil` | 2,000 → 3,000 | 200 | 3 |
| `basic_cutting_fluid` (uses a water bottle) | `basic_cutting_fluid_sigil` | 1,000 → 1,100 | 200 | 1 |
| `intermediate_cutting_fluid` (uses a water bottle) | `intermediate_cutting_fluid_sigil` | 2,000 → 2,100 | 200 | 3 |
| `advance_cutting_fluid` (uses a water bottle) | `advance_cutting_fluid_sigil` | 4,000 → 4,100 | 200 | 4 |

`sigil_water_bucket` (Water Sigil + bucket → water bucket, 300 LP, 60 ticks, tier 1) and `sigil_water_bottle` (Water Sigil + glass bottle → water bottle, 100 LP, 60 ticks, tier 1) are recipes for making those water items; they are not substitutions inside another recipe.

> [!warning] Source conflict — the guide says "any Alchemy Table Recipe"
> Blood Magic's in-game Alchemy Table guide entry says the Water Sigil "can be used in place of a Water Bucket in any Alchemy Table Recipe". The 3.3.8 code has no such general substitution — `BloodMagicRecipeRegistrar.getAlchemyTable` only runs each `Ingredient.test` — and the generated recipes give a sigil alternate only for the six recipes above. **Water Reagent** (`reagent_water`: sugar + 2 water buckets, 300 LP, 200 ticks, tier 1) and **Lava Reagent** (`reagent_lava`: lava bucket + redstone dust + cobblestone + coal block, 1,000 LP, 200 ticks, tier 1) have no sigil alternate, and the 0.0.53.3 pack adds no override. Use Fix 2 for those.

**Fix 2 — pull the empty bucket out of an input side.** Input slots 0–5 are open to all four sides (north, south, west, east) by default; the output slot 7 is open to **Down** only and the orb slot 6 to **Up** only. In the GUI, click an empty slot to select it, then toggle the six D/U/N/S/W/E buttons to change which faces see it. Because the empty bucket sits in an input slot, an extractor on the down (output) face cannot see it. Put a **filtered extractor** on a side:

- **Flowline pipe** on a side, wrenched to **Extract**, with an extract filter holding an empty `minecraft:bucket`; route it to a chest, trash or a bucket-filling loop.
- **AE2 Import Bus** on a side, filtered to `minecraft:bucket`; keep the Export Bus or Pattern Provider filtered to the recipe's ingredients only.
- **Blood Magic Input Routing Node** beside the table, with a Standard Item Filter holding a bucket on the side facing the table; the destination side's Output Routing Node needs a filter that accepts empty buckets.

Two cautions:

- **Do not use an unfiltered hopper on an enabled input face.** The craft takes 100–200 ticks, so the hopper pulls the water bucket (or another ingredient) before the table finishes and resets the craft.
- **Insert one water bucket per craft, not a stack.** The recipe match counts a non-empty slot once whatever its stack size, and the remainder step writes a one-item empty bucket into the slot, so a stack of water buckets in one slot loses the rest. The **water bottle** in the cutting-fluid recipes leaves an empty `minecraft:glass_bottle` in the same way.

> [!info] Sourced
> [`TileAlchemyTable.java` L621-L666](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L621-L666) — `consumeInventory`: `IAlchemyItem` first, then `hasCraftingRemainingItem` → `setItem(i, getCraftingRemainingItem(inputStack))` at L636–L639, then durability, then `shrink(1)`; slot ids `orbSlot = 6`, `outputSlot = 7` at L46–L47. [L58-L65](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L58-L65) — default face flags (inputs N/S/W/E, orb Up, output Down); [L242-L316](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java#L242-L316) — `getSlotsForFace` / `canPlaceItemThroughFace` / `canTakeItemThroughFace` all use `isSlotEnabled`. [`BloodMagicRecipeRegistrar.java` L84-L120](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicRecipeRegistrar.java#L84-L120) — input-count equality at L93 and `Ingredient.test` matching; no Water Sigil substitution. [`ItemSigilWater.java` L120-L130](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilWater.java#L120-L130) — `onConsumeInput` returns the stack, `isStackChangedOnUse` false. [Generated `alchemytable` recipes](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable) — the six sigil alternates, `reagent_water.json`, `reagent_lava.json`, `sigil_water_bucket.json`, `sigil_water_bottle.json`, and LP/ticks/tiers. [Alchemy Table guide entry](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_table/alchemy_table.json) — face buttons and the "any Alchemy Table Recipe" wording. [Forge `IForgeItem.getCraftingRemainingItem(ItemStack)`](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/src/main/java/net/minecraftforge/common/extensions/IForgeItem.java#L178-L182) — returns a one-item `new ItemStack(...)`. [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) — searched `overrides/kubejs/` for `alchemytable`, `watersigil`, `reagent_water` and `water_bucket`; no Blood Magic Alchemy Table recipe override.

## What to do with a Creeper Minion Egg

The **Creeper Minion Egg** is an entity, not an inventory item. A Mutant Creeper drops it when it dies (if you hit it recently); the player who last hit it is the egg's owner.

1. **Pick it up** with a plain right-click while standing — it rides on your head. Press **Shift** to put it down. It does not go into your inventory.
2. **Keep it alive and wait.** It hatches after **60–99 minutes** once the timer expires, provided the owner is online and within **64 blocks**. It hatches **tamed and sitting**, and a charged egg hatches a charged minion. Explosion damage does not hurt the egg — it cuts `amount × 80` ticks off the timer.
3. **Do not crack it for parts unless you mean to.** Killing the egg gives **5–10 gunpowder** 2/3 of the time, or a **Creeper Shard** 1/3 of the time (always on a charged egg), plus a power-2 explosion if charged.
4. **Craft a Creeper Minion Tracker** (4 iron ingots + 1 Creeper Shard in a cross) and right-click your minion with it. The GUI has Health, Explosion mode, Blast Radius, **Destroys Blocks**, **Always Show Name** and **Ride On Shoulder**. Right-click the minion with an empty hand to toggle sit/follow; **gunpowder** heals it or raises its max health (up to 20); **TNT** turns on continuous explosions, then adds blast radius.
5. Keep a **Creeper Shard** spare: the pack's **Unobtainium Seeds** recipe uses the Tracker and a Creeper Shard, and the **Energy Condenser MK2** recipe uses a Creeper Shard.

Do not confuse it with the **Creeper Minion Spawn Egg** (creative-only item, spawns an untamed minion, no recipe in this pack).

Full detail and code citations: [[01. Mutant Monsters|Mutant Monsters]].

## Why a Warp + Bore lens isn't sending the broken block back

The Warp Lens does not move the block itself. With a **Bore Lens first and a Warp Lens second**, the burst warps at a bound **Force Relay** and the **drops** of every block the Bore Lens breaks are spawned at the burst's origin — one block **behind the spreader**, opposite the direction it fires. The block is still destroyed; only its drops move.

What stops the combo working, in the order to check:

1. **Lens order.** The composite must read `Composite Lens: Bore Warp` (Bore first, Warp second). `Composite Lens: Warp Bore` still warps the burst and still refuses to break Force Relays or Pistons, but its drops stay on the ground where the block was broken. The recipe is shapeless (two lenses + a slimeball or honey bottle); the lens in the earlier crafting slot in reading order — top row before bottom row, left before right — is the first one.
2. **The Force Relay is not bound.** Bind it in bind mode: right-click the Force Relay with the Wand of the Forest (a ding), then right-click the destination block. Bindings are per dimension. An unbound relay does not warp the burst — it just dies on the relay. Sneak-right-clicking in air toggles the wand's mode; in function mode, right-clicking a bound relay shows a particle beam to its destination.
3. **The relay is bound to the block to mine.** The warp lands the burst at the centre of the bound block and marks that position as already collided, so the Bore Lens skips it. Bind the relay to an **empty block just before** the ore line, with relay and destination lined up along the spreader's aim, so the burst keeps its direction after the warp and mines the blocks after the bound one.
4. **The burst has no spreader source.** The drops return only if the burst's source block is still a Mana Spreader. A burst fired by a **Mana Blaster** or the Terra Blade has no source block, so its drops stay at the broken block.
5. **The Bore Lens cannot harvest the block.** The pack keeps `harvestLevels.boreLens = 3`, i.e. diamond level; the Bore only tries a pickaxe, axe, hoe or shovel of that tier. Blocks needing a higher tier or another tool are not broken at all.
6. **The spreader will not fire.** A plain Mana Spreader only shoots when a simulated burst reaches a mana receiver, so bind it to something past the line (a Mana Void works) or use a **Pulse Mana Spreader**, which fires on a redstone pulse with no target.
7. **The spreader or its chunk is gone.** The drop point is calculated from the spreader block at the burst's recorded source position. If that chunk is unloaded or the spreader was removed, the drops fall at the broken block.

**What to do with mana left in the burst:**

Once the burst has warped it cannot give mana back — `onReceiverImpact` refuses any burst with `hasWarped()`. Leftover mana is spent **24 per block broken**, and the burst keeps going while `mana >= 24` and the next block passes the Bore's harvest check, so put a stopper ahead of any block to keep:

- **Mana Void** — the clean sink (shaped: 6 Livingrock + 2 Obsidian, `SSS` / `O O` / `SSS`). It counts as a mana receiver (`canReceiveManaFromBursts() = true`), so the Bore does not break it; the burst hits it and dissipates. A Mana Pool stops the burst the same way, but a warped burst deposits nothing into it.
- **Any block the Bore cannot harvest** kills the burst without breaking it: hardness −1 (bedrock, barrier…), a block outside the Bore's diamond-tier pickaxe/axe/hoe/shovel set (e.g. cobweb), or one needing a higher tier.
- **Not a Piston or Force Relay** — with Warp in the lens the Bore never breaks Pistons or Force Relays and returns `false`, so an unbound relay lets the burst through instead of killing it. Leaves and bushes are skipped too and do not stop it.
- **Running it dry** — the starting burst mana is the spreader's: Mana Spreader and Pulse Mana Spreader **160**, Elven **240**, Gaia **640**, i.e. at most **6 / 10 / 26** blocks at 24 each, and fewer once tick loss starts (4 mana/tick after 60 ticks for the first two, after 80 for Elven, 20 after 120 for Gaia).
- **Drop the relay if the spreader can see the vein directly.** The drop teleport in `BoreLens` only needs Warp as the composite and a spreader source — it never checks `hasWarped`. Without the relay warp the leftover mana can still be received, so a Mana Pool at the end of the line catches it.

**Making it:**

| Step | Craft it as |
|---|---|
| Mana Lens (make **two**) | Shaped: 4 Manasteel Ingots around one colourless Glass or Glass Pane — ` S ` / `SGS` / ` S ` |
| Bore Lens | Shaped, Mana Lens in the middle: ` P ` / `ALA` / ` R ` — P Piston, A ×2 Lapis Lazuli, R Redstone |
| Warp Lens | Shapeless: Mana Lens + Pixie Dust. Pixie Dust is an Elven Trade: 1 Mana Pearl → 1 Pixie Dust |
| **Bore Warp** | Shapeless in a crafting table: Bore Lens + Warp Lens + a slimeball (or honey bottle). Put the **Bore Lens in an earlier slot than the Warp Lens** — e.g. Bore top-left, Warp beside it — so the result reads `Composite Lens: Bore Warp` |

If the result reads `Composite Lens: Warp Bore`, put the lens alone in a crafting grid to split it back into the two lenses, then combine again with Bore first.

> [!info] Sourced
> Botania tag `release-1.20.1-456`: [`BoreLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/BoreLens.java) — the drop warp needs `warpItems` (the **composite** lens is Warp), a spreader at the burst's source position in the same dimension, skips positions in `alreadyCollidedAt`, costs 24 mana per block, and drops at the spreader centre plus the inverse firing direction; [`WarpLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/WarpLens.java) — a bound `pistonRelay` mapping teleports the burst to `dest.getCenter()`, marks `dest` collided and sets `warped`, and an unbound relay kills the burst; [`LensItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/LensItem.java) — the base lens runs before the composite and the name is `Composite Lens: <first> <second>`; [`CompositeLensRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/CompositeLensRecipe.java) — shapeless, the first lens in container slot order becomes the base; [`WandOfTheForestItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/WandOfTheForestItem.java) and [`ForceRelayBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/ForceRelayBlock.java) — bind mode, relay click then destination click, per-dimension `PistonRelayPairs`; [`ManaBurstEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaBurstEntity.java) — `onReceiverImpact` refuses a warped burst; [`ManaSpreaderBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/mana/ManaSpreaderBlockEntity.java) — a normal spreader needs a receiver, the redstone variant fires on a pulse.
> Botania's game tests cover both orders: [`BoreWarpLensTest.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/test/item/lens/BoreWarpLensTest.java) — `testBoreWarpLens` finds the drop in the hopper behind the spreader, `testWarpBoreLens` finds it in the hopper under the broken block.
> Pack 0.0.53.3: `overrides/config/botania-common.toml` — `harvestLevels.boreLens = 3`; no KubeJS override touches a lens or Force Relay recipe.

## Heat sources for the Porcelain Crucible

The **Porcelain Crucible** is Ex Deorum's lava crucible: it needs a heat source in the block **directly underneath** it. This pack removes Ex Deorum's default heat sources and keeps exactly nine:

| Heat source | Block id | Heat | Time per 250 mB item |
|---|---|---:|---:|
| Torch (standing) | `minecraft:torch` | 1 | 125 s |
| Fire | `minecraft:fire` | 3 | 42 s |
| Campfire | `minecraft:campfire` | 3 | 42 s |
| Lava | `minecraft:lava` | 8 | 16 s |
| Soul Fire | `minecraft:soul_fire` | 15 | 8.5 s |
| Magma Block | `minecraft:magma_block` | 25 | 5 s |
| Blazing Crystal Block (Powah) | `powah:blazing_crystal_block` | 70 | 2 s |
| Block of Uranium (Mekanism) | `mekanism:block_uranium` | 100 | 1.5 s |
| Soul Lava (AllThemodium) | `allthemodium:soul_lava` | 150 | 1 s |

- Higher heat only means faster melting — every heat value above 0 runs the same recipes; **no heat means nothing happens**.
- A standing torch counts; a **wall torch** does not (`minecraft:wall_torch` is a separate block id). Lanterns, soul lanterns and soul torches are not on the list because the pack's script calls `exdeorum.removeDefaultHeatSources()` first.
- A campfire works **lit or unlit**; the script registers the whole block, not just the lit state.
- The **Oak Crucible** and other wooden crucibles are *water* crucibles and need **no heat** — the quest line saying "Check JEI for valid heat sources" on the Oak Crucible is wrong for the code.
- Cobblestone, stone and gravel make 250 mB lava each; Netherrack makes 500 mB. Times above are **My inference** from the 10-tick tick loop: `ceil(amount ÷ heat) × 0.5 s`. Netherrack takes twice the 250 mB time.

Full detail and code links: [[02. Porcelain Crucible|Porcelain Crucible]].

## Sources

| Source | Supports |
|---|---|
| [`TileEntityElectricPump.java`](https://github.com/mekanism/Mekanism/blob/1.20.x/src/main/java/mekanism/common/tile/machine/TileEntityElectricPump.java) | 10,000 mB tank, 1,000 mB per 19-tick operation, 256 mB/t top output, water branch |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `config/Mekanism/general.toml` (`pumpWaterSources = false`), `machine-usage.toml` (100 FE/t), `machine-storage.toml` (40,000 FE) |
| [ForgeBase — Mekanism guide](https://forgebase.johnhalls.com/projectinfinity/mods/mekanism) | *"Water and Heavy Water source blocks are not removed when pumped"* |
| [`PumpBE.java`](https://github.com/igentuman/NuclearCraft-Neoteric/blob/1.20/src/main/java/igentuman/nc/block/entity/processor/PumpBE.java) · [collector recipes](https://github.com/igentuman/NuclearCraft-Neoteric/tree/1.20/src/generated/resources/data/nuclearcraft/recipes/pump) | NuclearCraft collectors: 200 / 2,000 / 10,000 mB per operation |
| [`WaterCondensatorTile.java`](https://github.com/InnovativeOnlineIndustries/Industrial-Foregoing/blob/1.20/src/main/java/com/buuz135/industrial/block/resourceproduction/tile/WaterCondensatorTile.java) | Two-source minimum; 100 mB per adjacent source per operation |
| [`StockExportBusPart.java`](https://github.com/pedroksl/AdvancedAE/blob/forge/1.20.1/src/main/java/net/pedroksl/advanced_ae/common/parts/StockExportBusPart.java) · [`StockExportBusMenu.java`](https://github.com/pedroksl/AdvancedAE/blob/forge/1.20.1/src/main/java/net/pedroksl/advanced_ae/gui/StockExportBusMenu.java) | Exact-stock export (`amount - current stock`), 18 base filter slots + 9 per Capacity Card to 63, amounts above one stack, 6 upgrade slots, crafting up to target |
| [AdvancedAE guide — Stock Export Bus](https://github.com/pedroksl/AdvancedAE/blob/forge/1.20.1/src/main/resources/assets/advanced_ae/ae2guide/aae_intro/stock_export_bus.md) | *"export an exact amount of the filtered stacks"*; middle-click sets the amount; won't extract excess back out |
| [ForgeBase — AdvancedAE](https://forgebase.johnhalls.com/projectinfinity/mods/advancedae) | Pack ships AdvancedAE 1.3.6-1.20.1 in 0.0.53.2; ME Stock Export Bus summary and quests |
| [0.0.53.2 pack zip](https://mediafilez.forgecdn.net/files/10205/787/Project-Infinity-0.1-0.0.53.2.zip) | `config/ftbquests/quests/chapters/ae2_addons.snbt` — the AE2 Addons quest asks for `advanced_ae:stock_export_bus_part` |
| [`TileAlchemicalReactionChamber.java` L466-L505](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemicalReactionChamber.java#L466-L505) | ARC face rules: top = slot 0 tools only, sides = input, bottom = extract only |
| [tags: `arc/tool`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/arc/tool.json) · [`arc/hydrate`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/generated/resources/data/bloodmagic/tags/items/arc/hydrate.json) | The top face accepts `#bloodmagic:arc/tool`, which includes `#bloodmagic:arc/hydrate` → the Primitive Hydration Cell |
| [`TileMasterRoutingNode.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileMasterRoutingNode.java) · [`TileRoutingNode.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/routing/TileRoutingNode.java) · [`ItemNodeRouter.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/routing/ItemNodeRouter.java) | 20-tick cycle; redstone signal disables a node's connection; Node Router links nodes within 16 blocks |
| [Mutant Monsters source, branch `1.20.1`](https://github.com/Fuzss/mutantmonsters/tree/1.20.1) | Egg drop/hatch/carry rules, drop rolls, minion interactions, tracker GUI (`CreeperMinionEgg.java`, `CreeperMinion.java`, `MutantCreeper.java`, `CreeperMinionTrackerScreen.java`, `ModRegistry.java`) |
| [ForgeBase — Creeper Minion Tracker](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_tracker) | Pack recipe and Unobtainium Seeds / Energy Condenser MK2 / tracker uses |
| [ForgeBase — Creeper Minion Spawn Egg](https://forgebase.johnhalls.com/projectinfinity/items/mutantmonsters/creeper_minion_spawn_egg) | Spawn egg has no recipe or use in Project Infinity 0.1 |
| [`BoreLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/BoreLens.java) · [`WarpLens.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/WarpLens.java) | Drop warp needs Warp as the composite lens; warp lands at the relay's bound position and marks it collided; drop point one block behind the spreader; 24 mana per block; harvest check |
| [`LensItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/lens/LensItem.java) · [`CompositeLensRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/CompositeLensRecipe.java) | Base lens runs first; `Composite Lens: <first> <second>` name shows the order; first lens in crafting-slot order is the base |
| [`WandOfTheForestItem.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/item/WandOfTheForestItem.java) · [`ForceRelayBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/ForceRelayBlock.java) | Bind mode, relay → destination binding, per-dimension mapping, unbound relay |
| [`BoreWarpLensTest.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/test/item/lens/BoreWarpLensTest.java) | Botania's own tests: Bore Warp sends drops behind the spreader, Warp Bore leaves them at the block |
| [`ManaBurstEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/entity/ManaBurstEntity.java) · [`ManaSpreaderBlockEntity.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/block_entity/mana/ManaSpreaderBlockEntity.java) | Warped bursts receive no mana; plain spreader needs a receiver, Pulse Mana Spreader fires on redstone |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `overrides/config/botania-common.toml` `harvestLevels.boreLens = 3`; searched KubeJS for lens / Force Relay recipe overrides (none) |
| [`lens_normal.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Forge/src/generated/resources/data/botania/recipes/lens_normal.json) · [`lens_mine.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/lens_mine.json) · [`lens_warp.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/lens_warp.json) · [`pixie_dust.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/elven_trade/pixie_dust.json) | Mana Lens, Bore Lens, Warp Lens and Pixie Dust recipes |
| [`CompositeLensRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/CompositeLensRecipe.java) · [`SplitLensRecipe.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/crafting/recipe/SplitLensRecipe.java) | Combine two lenses with a slimeball / honey bottle (lens glue); split a composite back into its two lenses |
| [`ManaVoidBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/mana/ManaVoidBlock.java) · [`mana_void.json`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/generated/resources/data/botania/recipes/mana_void.json) · [`ManaSpreaderBlock.java`](https://github.com/VazkiiMods/Botania/blob/release-1.20.1-456/Xplat/src/main/java/vazkii/botania/common/block/mana/ManaSpreaderBlock.java) | Mana Void is a burst-receiving mana sink (6 Livingrock + 2 Obsidian); spreader burst mana 160/160/240/640 with pre-loss 60/60/80/120 ticks and 4/4/4/20 loss per tick |

| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `overrides/kubejs/server_scripts/mods_recipes/exdeorum/exdeorum_heatValue.js` — the nine heat sources and values; `config/ftbquests/quests/chapters/welcome.snbt` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` |
| [ExDeorum 1.53 source](https://github.com/thedarkcolour/ExDeorum/tree/22247c9cab7b6b4b35a8a10111041f4484252981) | `LavaCrucibleBlockEntity`, `AbstractCrucibleBlockEntity`, `WaterCrucibleBlockEntity`, `ExDeorumKubeJsBindings`, `BlockPredicate` — heat lookup, 10-tick melt loop, default removal |
| [ForgeBase — Ex Deorum guide](https://forgebase.johnhalls.com/projectinfinity/mods/ex-deorum) | Pack ships Ex Deorum 1.53 in 0.0.53.3; recipe summary and config notes |
| [ForgeBase — Soul Lava](https://forgebase.johnhalls.com/projectinfinity/items/allthemodium/soul_lava) | `allthemodium:soul_lava` exists in 0.0.53.3 |
| [`TileAlchemyTable.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/tile/TileAlchemyTable.java) · [`BloodMagicRecipeRegistrar.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/impl/BloodMagicRecipeRegistrar.java) · [`ItemSigilWater.java`](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/java/wayoftime/bloodmagic/common/item/sigil/ItemSigilWater.java) | Alchemy Table slots and face defaults; in-place container remainder (`consumeInventory`); recipe match needs equal non-empty input count; Water Sigil is not consumed |
| [Alchemy Table recipes](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/generated/resources/data/bloodmagic/recipes/alchemytable) · [Alchemy Table guide entry](https://github.com/WayofTime/BloodMagic/blob/1.20.1/src/main/resources/assets/bloodmagic/patchouli_books/guide/en_us/entries/alchemy_table/alchemy_table.json) | The six water-bucket/water-bottle sigil alternates with LP/ticks/tier; `reagent_water` and `reagent_lava` have no sigil alternate; the guide's "any Alchemy Table Recipe" line |
| [Forge `IForgeItem.java`](https://github.com/MinecraftForge/MinecraftForge/blob/1.20.x/src/main/java/net/minecraftforge/common/extensions/IForgeItem.java#L178-L182) | `getCraftingRemainingItem(ItemStack)` returns a one-item stack, so a stacked water bucket collapses to one empty bucket |
| [0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | No KubeJS override adds a sigil alternate or touches the water-bucket Alchemy Table recipes |

## Related

- [[01. Mekanism|Mekanism]] — the Electric Pump in full
- [[02. Porcelain Crucible|Porcelain Crucible]] — the block and heat sources in full
- [[02. Mechanical Apothecary|Mechanical Apothecary]] — the machine the water is for
- [[01. Blood Magic|Blood Magic]] — the Alchemy Table and its automation
- [[Home]]

Back to [[Home]].
