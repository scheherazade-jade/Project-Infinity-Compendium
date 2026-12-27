---
type: structure
title: Ancient Factory
summary: "L_Ender's Cataclysm's Ancient Factory dungeon: six room pieces, the bell/button/minecart puzzle and the hidden loot room."
keywords:
  - ancient factory
  - cataclysm
  - harbinger
  - dungeon
  - puzzle
  - loot room
mod: L_Ender's Cataclysm
mod_version: "3.31"
mod_id: cataclysm
structure_id: cataclysm:ancient_factory
world: Overworld
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-23
tags:
  - mod/cataclysm
  - structure
  - puzzle
---

# Ancient Factory

> [!abstract] In one line
> L_Ender's Cataclysm's Ancient Factory dungeon: six room pieces, the bell/button/minecart puzzle and the hidden loot room.

The **Ancient Factory** (`cataclysm:ancient_factory`) is L_Ender's Cataclysm's underground Overworld dungeon — the structure of the mod's third boss, **The Harbinger**. In Project Infinity 0.1 it ships with Cataclysm **3.31** (`L_Enders_Cataclysm-3.31.jar`). Besides the boss, the factory holds a sealed five-by-nine loot room in the boss-room piece, opened by a small **bell, button and minecart puzzle** built into the factory's rail lines.

## On this page

- [[#At a glance]]
- [[#Layout]]
- [[#The bell-and-minecart puzzle]]
- [[#The hidden room and what it gives]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Structure id | `cataclysm:ancient_factory` |
| Mod / version | L_Ender's Cataclysm **3.31**, mod id `cataclysm` |
| Where it generates | Overworld, underground; `start_height` is absolute **Y −30**; any biome in `#forge:is_underground` |
| Placement | `random_spread`: spacing **112**, separation **70**, salt **319514301** |
| Room pieces | **6** used: start `ancient_factory_s` plus `a`, `q`, `d`, `e`, `w`; `d` carries the Harbinger marker and the hidden room |
| Puzzle pieces | 1 bell, 1 mangrove button, 2 hopper minecarts, 2 detector rails, 2 sticky pistons |
| Hidden-room haul | **1 Block of Diamond**, **4 Ancient Debris**, **1 Block of Raw Gold**, **1 Block of Lapis Lazuli**, **2 Blocks of Coal**, **1 Deepslate Gold Ore**, **1 Deepslate Coal Ore**, **1 Coal Ore** |

> [!info] Sourced
> Mod identity and version 3.31: `META-INF/mods.toml` in `L_Enders_Cataclysm-3.31.jar` (local 0.0.53.3 Prism instance). Generation: `data/cataclysm/worldgen/structure/ancient_factory.json` (`jigsaw`, `start_pool` `cataclysm:ancient_factory/start_pool`, `size` 6, `start_height` absolute −30), `structure_set/ancient_factory.json` (spacing 112, separation 70, salt 319514301) and `tags/worldgen/biome/has_structure/ancient_factory_biomes.json` (`#forge:is_underground`). Piece count, block placements, block states, entities and the hidden-room contents: the `data/cataclysm/structures/ancient_factory_*.nbt` templates parsed directly. The **Out-of-Place** advancement (`find_ancient_factory.json`, icon `cataclysm:emp`) fires on entering the structure.

## Layout

The six pieces assemble into a **3 × 2 block** of rooms. In the template's own orientation (+Z south, +X east), the start piece `s` is the middle of the north row; `d` attaches to its west side and `a` to its east, while `w` attaches to the south of `s`; `q` attaches to the south of `a`, and `e` to the south of `d`:

```
north row:   d  (boss room)  |  s  (start)  |  a  (rail hall)
south row:   e               |  w          |  q  (rail hall)
```

- **`s`**, **`a`**, **`q`**, **`w`**, **`e`** and **`d`** each bring a section of rail. The rail is almost entirely **powered rail**, powered by embedded redstone blocks, and forms **two long loops** — one through `a`, `s` and `d`, one through `q`, `w`, `e` and `d` — rather than a working transport line.
- **`d`** is the boss room: its `the_harbinger` mob jigsaw is at template `[8, 5, 30]`; the two rail loops both end on **detector rails** on the west side of this piece.
- The **bell and the two minecarts** sit on the seam between `a` and `q`, at the far east end of their two rail halls (template `x=61`, `y=17–18`, `z=29–31`).

## The bell-and-minecart puzzle

### What is at the bell

At the seam between `a` and `q`, a **chiseled stone brick** stands one block above the floor with a **bell** on top of it (`minecraft:bell`, `attachment=floor`, `facing=west`). On the east face of that brick, **one block under the bell**, is a **mangrove button**. On the two sides of the bell brick are the two dead ends of the rail halls:

- one **hopper minecart** sits in `a` on a **powered rail** shaped `ascending_south`, sloping up toward the bell;
- one **hopper minecart** sits in `q` on a **powered rail** shaped `ascending_north`, also sloping up toward the bell.

Each of those ramp rails has one flat powered rail behind it (all four are `powered=false` in the template), and beyond that the long straight runs of powered rail are already `powered=true` from redstone blocks.

### What pressing the button does

1. **Press the mangrove button under the bell.** It is attached to the chiseled brick under the bell.
2. The chiseled brick powers the two **powered-rail ramps** the minecarts sit on (and the two flat powered rails immediately behind them). *My inference:* the button only touches that brick, and those two ramps are the brick's only powered-rail neighbours. Vanilla's powered-rail launch-from-rest code only handles straight `east_west`/`north_south` rails, so the ramps' own downhill slope is what carries the carts off the bell once the button is pressed.
3. The two carts roll down their ramps and follow the two **separate rail loops** to the boss room `d`:
   - the **`a`-side cart** runs west through `a`, loops through `s` and the upper part of `d`, and stops on the **detector rail at template `(-30, 16, 29)`**;
   - the **`q`-side cart** runs west through `q`, loops through `w` and `e`, and stops on the **detector rail at template `(-30, 16, 31)`**.
4. Each detector rail sits on a deepslate brick with a **redstone wall torch** on the brick's west face. Both torches feed the same wire run, which climbs the west wall of `d` and comes back down to repeaters beside the piston door. With no carts on the detectors the torches are lit and the door's two sticky pistons are **extended** — the door is shut. When both carts are on their detector rails, both torches go out, the wire drops, and the pistons retract, pulling the two polished deepslate blocks out of the 2-high doorway and **opening the hidden room**.

*My inference:* the two torches feeding one wire run make this an **AND** — the line stays powered while either torch is lit, so **both** carts have to arrive for the door to open (one cart alone should leave the door shut).

> [!info] Sourced — the walkthrough
> The player-facing description comes from the [Minecraft Guides Wiki — Ancient Factory](https://www.minecraft-guides.com/mod/cataclysm/wiki/ancient-factory/) page (updated 30 Oct 2026): find the two Minecarts parked beside a Bell with a Button underneath near the top of the entrance, press the Button, and the carts roll along the factory's rails until they arrive above the dormant boss and trigger the piston door. The page adds that a cart can occasionally jam on the way, in which case you climb up and nudge it along. It also says the sealed room sits to the right of the Harbinger's resting spot, behind Glass Panes and a piston door, and that it can be mined into instead of doing the puzzle.
>
> **Caveat:** the button-to-rail link, the exact redstone gate logic and the in-game cart behaviour have **not been tested in a running world**. Those mechanics come from reading the structure NBT and vanilla 1.20.1 rail/minecart bytecode; the walkthrough is a third-party fan guide, not an official source.

## The hidden room and what it gives

The sealed room is a **5 × 9 × 3** space in the west part of the boss piece `d` (template `x −31..−27`, `y 4..6`, `z 13..21`). Its only entrance is a **2-high doorway in its east wall**, plugged by two **polished deepslate** blocks and held shut by two **sticky pistons** facing north (template `(-26, 4, 23)` and `(-26, 5, 23)`, heads at `z=22`, plug at `z=21`). The room's walls, floor and ceiling are **ordinary deepslate bricks, polished blackstone and deepslate brick trim** — not the unbreakable `cataclysm:dungeon_block` that frames the rest of the factory.

| Block | Count | Notes |
|---|---:|---|
| **Block of Diamond** | 1 | `minecraft:diamond_block`, template `(-27, 4, 16)` |
| **Ancient Debris** | 4 | `minecraft:ancient_debris`, north-west corner (`(-30,4,13)`, `(-30,5,13)`, `(-29,4,13)`, `(-28,5,13)`) |
| **Block of Raw Gold** | 1 | `minecraft:raw_gold_block`, `(-31, 5, 16)` |
| **Block of Lapis Lazuli** | 1 | `minecraft:lapis_block`, `(-27, 5, 15)` |
| **Block of Coal** | 2 | `minecraft:coal_block`, `(-27, 4, 18)` and `(-27, 3, 19)` |
| **Deepslate Gold Ore** | 1 | `minecraft:deepslate_gold_ore`, `(-31, 4, 15)` |
| **Deepslate Coal Ore** | 1 | `minecraft:deepslate_coal_ore`, `(-27, 3, 18)` |
| **Coal Ore** | 1 | `minecraft:coal_ore`, `(-27, 4, 19)` |

Everything in the table is a placed mineable block — bring a pickaxe (diamond or better for the ancient debris and the ore blocks). The two **chests** and two **barrels** inside are empty: the template's block entities carry `Items: []` and no loot table. The remaining contents are dressing: two bells, two skeleton skulls, a damaged anvil, a furnace, a blast furnace, a stonecutter, a potted torchflower, spruce trapdoors, spruce fence gates, chains, lanterns and stone pillars.

> [!info] Sourced
> Counts and coordinates: the `ancient_factory_d.nbt` template, parsed directly from `L_Enders_Cataclysm-3.31.jar`. The Minecraft Guides page independently describes the room as holding a Diamond Block, Ancient Debris and ore veins in its walls, with the two chests/barrels of the factory empty set dressing.

> [!warning] My inference — skipping the puzzle
> Because the hidden room's east wall is an ordinary deepslate-brick wall (template `x=-26`) with open air immediately east of it (`x=-25..-24`), you can mine straight through into the room from the boss-room hall — beside the glass panes — instead of running the carts. The Minecraft Guides page says the same; no dungeon block seals this room.

## Related

- [[Sources]] — the jar and guide entries for this note
- [[Home]]

Back to [[Home]].
