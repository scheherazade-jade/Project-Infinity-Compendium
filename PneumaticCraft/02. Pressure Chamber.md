---
type: block
subtype: multiblock
title: Pressure Chamber
summary: "PneumaticCraft: Repressurized Pressure Chamber: 3 to 5 cube multiblock, pressure, volume, interfaces, safety and recipes."
keywords:
  - pressure chamber
  - pneumaticcraft
  - multiblock
  - pressure
  - volume
  - interface
  - air
  - threat
mod: PneumaticCraft: Repressurized
mod_version: 6.0.23+mc1.20.1
block_id: pneumaticcraft:pressure_chamber_valve
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-18
tags:
  - mod/pneumaticcraft
  - multiblock
  - pressure-chamber
---

# Pressure Chamber

> [!abstract] In one line
> PneumaticCraft: Repressurized Pressure Chamber: 3 to 5 cube multiblock, pressure, volume, interfaces, safety and recipes.

The **Pressure Chamber** is PneumaticCraft: Repressurized's hollow-cube multiblock, built in **3×3×3**, **4×4×4** or **5×5×5** sizes from **Pressure Chamber Wall**, **Pressure Chamber Glass**, **Pressure Chamber Valve** and **Pressure Chamber Interface** blocks. It does two jobs: it runs Pressure Chamber recipes once the stored air has reached the recipe's required pressure, and it stores compressed air like a battery.

In Project Infinity it is the lossless way to make **Compressed Iron** — the alternative is explosion crafting, which costs about 20% of the ingots — and it is the machine behind Empty PCB, Etching Acid, the ice chain and the pack's Infinity 5 and Advanced Crafting Table recipes.

## On this page

- [[#At a glance]]
- [[#The four blocks]]
- [[#How to build it]]
- [[#Getting items in and out]]
- [[#Pressure, volume and safety]]
- [[#Running a recipe]]
- [[#Recipes in this pack]]
- [[#Making the chamber blocks]]
- [[#Tips and pitfalls]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Blocks | `pneumaticcraft:pressure_chamber_wall`, `pneumaticcraft:pressure_chamber_glass`, `pneumaticcraft:pressure_chamber_valve`, `pneumaticcraft:pressure_chamber_interface` |
| Mod / version | PneumaticCraft: Repressurized **6.0.23+mc1.20.1** |
| Structure | Hollow cube; outer size **3×3×3**, **4×4×4** or **5×5×5**; interior must be empty |
| Shell block counts | **26** (3×3×3), **56** (4×4×4), **98** (5×5×5) — **My inference** (formula below) |
| Required blocks | At least **one Pressure Chamber Valve** in the middle of a face; **Wall/Glass** on every edge and corner |
| Pressure tier | Tier one: **danger 5 bar**, **critical 7 bar** |
| Volume | **16,000 mL × interior blocks** — 16,000 / 128,000 / 432,000 mL; pressure (bar) = air (mL) ÷ volume (mL) |
| Chamber storage | **18 input slots** and **9 output slots** |
| Valve upgrades | **4 upgrade slots**; each Volume Upgrade multiplies volume by `2 × sqrt(count)` |
| Interface | 1-slot port; **1,000 mL air per item** transferred; **40** progress units per door stroke |
| Recipe speed | **Instant** once pressure qualifies; **one recipe per tick** at most; crafting itself consumes **no air** |

> [!info] Sourced
> Structure and sizes: [`PressureChamberValveBlockEntity.java` L524-L531](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L524-L531) scans sizes 3, 4, 5; hollow interior and face rules at [L559-L602](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L559-L602). Valve uses `PressureTier.TIER_ONE` ([L131-L133](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L131-L133)); tier values 5 bar danger / 7 bar critical are in [`PressureTier.java` L7-L17](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/api/java/me/desht/pneumaticcraft/api/pressure/PressureTier.java#L7-L17). Volume: [`PneumaticValues.java` L151](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/lib/PneumaticValues.java#L151) `VOLUME_PRESSURE_CHAMBER_PER_EMPTY = 16000` and [`PressureChamberValveBlockEntity.java` L499-L506](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L499-L506). Pressure formula [`BasicAirHandler.java` L40-L41](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/BasicAirHandler.java#L40-L41): air ÷ volume. Input/output slots [`PressureChamberValveBlockEntity.java` L87-L88](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L87-L88). Mod version 6.0.23+mc1.20.1: [ForgeBase — PneumaticCraft: Repressurized guide](https://forgebase.johnhalls.com/projectinfinity/mods/pneumaticcraft-repressurized) (0.0.53.3). The source read is the `1.20.1` branch at commit `2639a983eb9e3352517aed6dc03994a50e84883f`, whose `gradle.properties` gives `mod_version_major=6`, `mod_version_minor=23`.

> [!info] My inference — shell and volume arithmetic
> A cube of outer side `s` has `s³ - (s-2)³` shell blocks: 3 → 26, 4 → 56, 5 → 98. That matches the pack's 5×5×5 quest total (86 Wall + 9 Glass + 2 Interface + 1 Valve = 98). Interior block count is `(s-2)³` = 1, 8, 27; volume is 16,000 mL per interior block, so 1 bar takes 16,000 / 128,000 / 432,000 mL and 4 bar takes 64,000 / 512,000 / 1,728,000 mL.

## The four blocks

| Block | Id | Role |
|---|---|---|
| **Pressure Chamber Wall** | `pneumaticcraft:pressure_chamber_wall` | Main shell block; wall and glass are interchangeable on edges, corners and faces |
| **Pressure Chamber Glass** | `pneumaticcraft:pressure_chamber_glass` | Transparent shell block; same structural role as Wall |
| **Pressure Chamber Valve** | `pneumaticcraft:pressure_chamber_valve` | Required air port and the chamber's control block; opens the chamber GUI; holds 4 upgrades |
| **Pressure Chamber Interface** | `pneumaticcraft:pressure_chamber_interface` | Item port; one slot; mode is set by whether the interface faces inward or outward |

- **Right-clicking** a formed Wall, Glass or Valve opens the **chamber GUI**; an Interface opens its own Interface GUI (status, export mode, upgrades). Right-clicking an unformed Valve does nothing.
- The Valve connects to Pressure Tubes only along its facing axis. Its inward-facing side is ignored for leaking; its outward side is where the tube or compressor connects.
- Multiple Valves share one air body (they all expose the chamber's air handler); extra Valves give extra places to attach pressure tubes and pressurize a large chamber faster.

> [!info] Sourced
> Valve GUI and no-op when unformed: [`PressureChamberValveBlock.java` L73-L98](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/PressureChamberValveBlock.java#L73-L98). Wall/Glass forward right-clicks to the primary valve: [`AbstractPressureWallBlock.java` L63-L76](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/AbstractPressureWallBlock.java#L63-L76); an Interface is a `MenuProvider` and opens its own screen through `AbstractPneumaticCraftBlock.use` ([`AbstractPneumaticCraftBlock.java` L130-L155](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/AbstractPneumaticCraftBlock.java#L130-L155)). Valve connection axis: [`PressureChamberValveBlockEntity.java` L141-L145](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L141-L145); shared accessory valves [L148-L157](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L148-L157). 4 upgrade slots: Valve constructor [L131-L133](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L131-L133) and [`PressureChamberValveMenu.java` L32-L38](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/inventory/PressureChamberValveMenu.java#L32-L38).

## How to build it

1. **Pick a size.** The outside must be a 3×3×3, 4×4×4 or 5×5×5 cube. The inside must be empty air. The 5×5×5 has a 3×3×3 working interior; the 3×3×3 only a 1×1×1.
2. **Build the shell.**
   - **Edges and corners:** only Wall or Glass. A Valve or Interface in an edge or corner fails the structure check.
   - **Faces (not edges or corners):** Wall, Glass, Valve or Interface.
   - Wall and Glass can be swapped freely.
3. **Put at least one Valve in the middle of a face.** It must be oriented perpendicular to that face (its facing axis must be the axis across the face, i.e. pointing straight into or out of the chamber). A Valve that sits sideways fails the structure check.
4. **Connect a Pressure Tube to the Valve's outside face.** This is the only way air enters or leaves the chamber. A Valve with no pneumatic connection on its outward side leaks.
5. **Add at least two Interfaces.** Put one **facing into the chamber** and one **facing out**. The inward-facing one is an **import interface**; the outward-facing one is an **export interface**. The Interface GUI's status tab shows which mode it is in.
6. **Complete the cube.** Placing a chamber block checks the structure and forms it immediately (poof particles; the "Balanced Crafting System" advancement fires on the first formation). Loose item entities inside the cube at the moment it forms are swept into the chamber's input inventory.
7. **Input the recipe.** Feed the ingredients into the import interface with a hopper, pipe, or other automation (the interface has no player-usable slot), then supply air.

**Shell checklist**

| Outer size | Interior | Shell blocks |
|---:|---:|---:|
| 3×3×3 | 1×1×1 | 26 |
| 4×4×4 | 2×2×2 | 56 |
| 5×5×5 | 3×3×3 | 98 |

The pack's **5x5x5 Pressure Chamber** quest asks for **86 Pressure Chamber Wall + 9 Pressure Chamber Glass + 2 Pressure Chamber Interface + 1 Pressure Chamber Valve** (= 98). Its text says: one Interface facing inward and one facing outward for input and output; you may add more Interfaces; Interfaces take Speed Upgrades and move up to a whole stack at once.

> [!warning] Pitfalls when building
> - A **Valve in an edge or corner**, or a Valve turned parallel to its face, fails formation. Only Wall or Glass are allowed on edges and corners.
> - An **Interface in an edge or corner** does not stop the cube forming, but it has no valid face location, so its mode is `NONE` and it cannot transfer items. Keep Interfaces in the middle of a face.
> - Every shell block in a candidate cube must belong to no other chamber (the check rejects wall blocks already owned by another chamber).
> - Breaking any shell block breaks the multiblock and drops the chamber's stored items at the centre; the Valve keeps its pressure until you rebuild. Keep the multiblock inside one chunk (ForgeBase tip).

> [!info] Sourced
> Structure check: [`PressureChamberValveBlockEntity.java` L559-L602](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L559-L602) — interior must be empty, shell blocks must implement `IBlockPressureChamber`, valve orientation checked at [L573-L588](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L573-L588), at least one valve at [L601-L605](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L601-L605); loose-item capture [L651-L652](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L651-L652) and [L687-L695](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L687-L695); break drops [L449-L467](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L449-L467). Interface mode `NONE` when not in a valid face position: [`PressureChamberInterfaceBlockEntity.java` L261-L282](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L261-L282). Quest tasks and text: pack 0.0.53.3 `overrides/config/ftbquests/quests/chapters/pneumatic_craft.snbt` (quest `3F1219F73AD46246`) and `overrides/kubejs/assets/ftbquestlocalizer/lang/en_us.json` (`ftbquests.chapter.pneumatic_craft.quest1.*`). One-chunk tip: [ForgeBase — PneumaticCraft: Repressurized guide](https://forgebase.johnhalls.com/projectinfinity/mods/pneumaticcraft-repressurized).

## Getting items in and out

Items only enter and leave through **Pressure Chamber Interfaces**, or by being inside the cube when it forms. The Valve has no item slots — its GUI carries only the four upgrade slots and your inventory — and the Interface slot is an "untouchable" slot that a player cannot click items into or out of. The mod's own guide says items must be piped in with hoppers or other mod piping.

### Import Interface (facing inward)

- Insert items into its single slot with a **hopper, pipe, or automation** (or an AE2 export bus/pattern provider). The interface accepts only items that are ingredients for at least one Pressure Chamber recipe.
- When it has items and the chamber holds enough air, the door opens and it moves the **whole stack** from its slot into the chamber. The cost is **1,000 mL of air per item**; the import only proceeds if the chamber's air amount is greater than `count × 1,000` mL. If it is short, it waits for more air/pressure.
- The chamber has **18 input slots**.

### Export Interface (facing outward)

- By default it pulls only **crafted** items (the chamber's 9-slot output inventory). The GUI's **Exporting: Crafted / All** button switches to **All**, which also pulls unused input items out of the chamber — use that to recover items inserted by mistake.
- It auto-ejects into the inventory immediately in the direction it faces (e.g. a chest against its outside face). If there is no inventory and it has a **Dispenser Upgrade**, it drops items into the world instead.
- Export obeys its **redstone control**; Speed Upgrades make its doors open/close faster.
- Transfer costs **1,000 mL of air per item** as well; a full 64-item transfer needs 64,000 mL of air. This is 4 bar in a 3×3×3 chamber, 0.5 bar in a 4×4×4, and about 0.15 bar in a 5×5×5 (**My inference** from the volume table).

> [!info] Sourced
> Interface has one slot with an untouchable GUI slot and 4 upgrade slots: [`PressureChamberInterfaceBlockEntity.java` L58-L59](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L58-L59), [`PressureChamberInterfaceMenu.java` L32-L41](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/inventory/PressureChamberInterfaceMenu.java#L32-L41), [`UntouchableSlot.java` L37-L45](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/inventory/slot/UntouchableSlot.java#L37-L45). Mode and door logic: [`PressureChamberInterfaceBlockEntity.java` L119-L189](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L119-L189) and [L261-L282](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L261-L282); air costs and whole-stack import [L210-L258](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L210-L258); export target and dispenser upgrade [L195-L208](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L195-L208); accept/extract rules [L340-L365](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L340-L365); 1,000 mL constant [`PneumaticValues.java` L92](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/lib/PneumaticValues.java#L92); 18/9 chamber slots [`PressureChamberValveBlockEntity.java` L87-L88](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L87-L88). Valve GUI slots: [`PressureChamberValveMenu.java` L32-L38](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/inventory/PressureChamberValveMenu.java#L32-L38). "Items must be piped in": [Patchouli entry `pressure_chamber.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/pressure_chamber.json); full-stack 64,000 mL = 4 bar in a 3×3×3 is also stated there.

> [!tip] Practical hopper layout
> Put a **chest above a hopper** aimed into the **import Interface's slot**, and a **chest adjacent to the outward face of the export Interface** (it pushes its output into that chest). Nothing needs to touch the Valve except Pressure Tubes. For AE2, an export bus or pattern provider can feed the import Interface, and an import bus can collect from the chest/output Interface side.

## Pressure, volume and safety

### Air and pressure

- **Pressure is air divided by volume**: `pressure (bar) = air (mL) ÷ volume (mL)`. 0 bar is unpressurised; negative pressure is vacuum (down to a hard floor of −1 bar).
- **Volume is 16,000 mL per interior block** — the chamber's base volume is set by its outer size. Pressure and air for each size:

| Outer size | Interior | Volume (mL) | Air for 1 bar | Air for 4 bar |
|---:|---:|---:|---:|---:|
| 3×3×3 | 1×1×1 | 16,000 | 16,000 mL | 64,000 mL |
| 4×4×4 | 2×2×2 | 128,000 | 128,000 mL | 512,000 mL |
| 5×5×5 | 3×3×3 | 432,000 | 432,000 mL | 1,728,000 mL |

- The chamber is also a **compressed-air battery**: air put in stays until an Interface moves items, a leak drains it, or pressure drops from removing/adding volume upgrades.
- **Volume Upgrades** are installed in the Valve's four upgrade slots. Each multiplies volume by `2 × sqrt(number of Volume Upgrades)`. **My inference** (arithmetic on that formula): 1 → 2×, 2 → 2.83×, 4 → 4×. Adding a Volume Upgrade leaves the existing air amount unchanged, so pressure drops until you refill it; removing one rescales the air to keep the same pressure.

> [!info] Sourced
> Volume set by size: [`PressureChamberValveBlockEntity.java` L499-L506](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L499-L506). `getPressure() = air / volume` [`BasicAirHandler.java` L40-L41](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/BasicAirHandler.java#L40-L41); hard vacuum floor at −volume in [`BasicAirHandler.java` L50-L53](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/BasicAirHandler.java#L50-L53). Volume upgrade formula [`PressureHelper.java` L35-L39](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/api/java/me/desht/pneumaticcraft/api/pressure/PressureHelper.java#L35-L39); volume-upgrade change behaviour [`MachineAirHandler.java` L95-L103](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/MachineAirHandler.java#L95-L103).

### Reading the chamber

Right-click any formed Wall, Glass or Valve to open the chamber GUI (the Interface opens its own GUI instead). It shows the title `"<size>x<size>x<size> Pressure Chamber"`, a pressure gauge marked with the danger and critical pressures, and the chamber size (`NxNxN (outside)` and `(N-2)x(N-2)x(N-2) (inside)`). The pressure tab reports current pressure in bar, air in mL, volume and upgrades. The Problems tab reports:

- *No valid items in chamber* — the contents do not match any Pressure Chamber recipe;
- *Insufficient Pressure* or *Too Much Pressure*, plus *Pressure required: N bar*.

> [!info] Sourced
> [`PressureChamberScreen.java` L47-L92](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/client/gui/PressureChamberScreen.java#L47-L92); lang keys `pneumaticcraft.gui.pressureChamberTitle` and `pneumaticcraft.gui.tab.problems.pressure_chamber.*` in [`en_us.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/lang/en_us.json); pressure gauge/readouts in `AbstractPneumaticCraftContainerScreen.java`.

### Overpressure, leaks and vacuum

- **Danger pressure is 5 bar; critical is 7 bar.** If pressure is above 5 bar and air is still being added, the valve has a random chance to creak or **explode** (power 1.0 explosion, the valve block destroyed); at pressure above 7 bar, a further increase causes an explosion. Keep the chamber at or below 4 bar unless a recipe asks for more.
- A **Security Upgrade** in the valve enables safety venting when pressure rises above danger (5 bar); it is optional, not required for normal 4 bar operation.
- **A Valve with no connection on its outward axis leaks air**, draining `(pressure × 40 + 20)` mL per tick while pressurised (e.g. 180 mL/tick at 4 bar — **My inference** from the formula). The inward side of a Valve never counts as a leak.
- **Living entities inside the chamber** take damage when pressure is above **1 bar**: damage of `pressure × 2` per tick (2 bar = 4 damage/tick). Do not stand inside a pressurised chamber.
- **Vacuum:** a Vacuum Pump drives pressure below 0; the chamber supports negative pressure down to −1 bar. Disenchanting requires **−0.75 bar or lower** (more vacuum). Moving items through an Interface while in vacuum consumes vacuum instead of positive air (same 1,000 mL per item, moving pressure toward 0).

> [!info] Sourced
> Overpressure check and explosion: [`MachineAirHandler.java` L174-L189](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/MachineAirHandler.java#L174-L189). Leak amount: [`MachineAirHandler.java` L191-L210](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/MachineAirHandler.java#L191-L210) and `AIR_LEAK_FACTOR = 40` in [`PneumaticValues.java` L82](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/lib/PneumaticValues.java#L82). Leak-side logic: [`PressureChamberValveBlockEntity.java` L265-L326](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L265-L326). Entity damage: [`PressureChamberValveBlockEntity.java` L186-L188](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L186-L188) and [L355-L364](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L355-L364). Security venting: [`AbstractAirHandlingBlockEntity.java` L118-L124](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/AbstractAirHandlingBlockEntity.java#L118-L124). Vacuum transfers use `Math.abs(air)` and add air toward zero when negative: [`PressureChamberInterfaceBlockEntity.java` L221-L254](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java#L221-L254).

## Running a recipe

1. **Look up the recipe in JEI.** Pressure Chamber recipes appear under the Pressure Chamber category, with a pressure gauge and a tooltip giving the required bar.
2. **Get the ingredients into the chamber** through the import Interface, in the listed counts. Slot order does not matter; the matcher is shapeless. Extra items that are not part of the recipe do not stop a match, but they are not consumed.
3. **Bring pressure to the threshold.**
   - Positive requirement: pressure must be **at least** the listed bar.
   - Negative requirement (disenchanting): pressure must be **at or below** the listed bar, e.g. −0.75 bar or lower.
4. **Wait one tick.** The Valve checks applicable recipes every server tick. Once a recipe matches and the pressure condition is met, it crafts **one recipe that tick**, puts the result into the 9-slot output inventory, and repeats on following ticks while ingredients, pressure and output space remain. It pauses if the output slots cannot accept the result.
5. **Extract with the export Interface** (Crafted or All).

**Crafting consumes no air.** Air only leaves through Interface transfers, leaks, or overpressure venting; Interface transfers are the usual way pressure drops during use.

**Special built-in recipes (no fixed JSON input list):**

| Recipe | Inputs | Pressure | Result |
|---|---|---:|---|
| **Enchanting** | Any enchanted book + any enchantable (or already enchanted) item | **≥ 2.0 bar** | Applicable enchantments move from the book to the item. A book that gives up all its enchantments becomes a plain Book; unapplicable enchantments stay on an Enchanted Book. |
| **Disenchanting** | Plain Book + an enchanted item (1+ enchantments) or Enchanted Book (2+ enchantments) | **≤ −0.75 bar** (vacuum) | One random enchantment is stripped from the item into an Enchanted Book; the item stays with its remaining enchantments. |

The disenchanting blacklist in this pack is the mod default `["quark:ancient_tome", "tetra:"]` (starts-with item-id match).

> [!info] Sourced
> Recipe scanning and one-recipe-per-tick crafting: [`PressureChamberValveBlockEntity.java` L192-L212](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L192-L212) and [L328-L353](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L328-L353); positive/negative condition at [L332-L333](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java#L332-L333). Recipe matching and consumption: [`PressureChamberRecipeImpl.java` L73-L99](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureChamberRecipeImpl.java#L73-L99) and [L131-L154](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureChamberRecipeImpl.java#L131-L154). Enchanting: [`PressureEnchantingRecipe.java` L43-L114](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureEnchantingRecipe.java#L43-L114). Disenchanting: [`PressureDisenchantingRecipe.java` L46-L99](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureDisenchantingRecipe.java#L46-L99) and blacklist [L155-L160](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureDisenchantingRecipe.java#L155-L160); pack `overrides/config/pneumaticcraft-common.toml` `disenchanting_blacklist = ["quark:ancient_tome", "tetra:"]`. JEI pressure display: `JEIPressureChamberRecipeCategory.java`.

## Recipes in this pack

### PneumaticCraft's own recipes

| Result | Inputs | Pressure (bar) |
|---|---|---:|
| Compressed Iron Ingot ×1 | 1 Iron Ingot (`#forge:ingots/iron`) | 2.0 |
| Compressed Iron Block ×1 | 1 Iron storage block (`#forge:storage_blocks/iron`) | 2.0 |
| Compressed Stone ×1 | 1 Stone (`#forge:stone`) | 1.0 |
| Transistor ×1 | 3 wiring (`#pneumaticcraft:wiring`) + 1 Redstone dust + 1 PneumaticCraft Plastic | 1.0 |
| Capacitor ×1 | 2 wiring + 1 Slimeball (`#forge:slimeballs`) + 1 Plastic | 1.0 |
| Empty PCB ×3 | 2 Redstone Torch + 3 wiring + 1 Plastic | 1.5 |
| Etching Acid Bucket ×1 | 1 Plastic Bucket + 2 Rotten Flesh + 2 Spider Eye + 2 Gunpowder | 1.0 |
| Ice ×1 | 4 Snow Blocks | 1.5 |
| Packed Ice ×1 | 4 Ice | 2.0 |
| Blue Ice ×1 | 4 Packed Ice | 2.5 |
| Diamond ×1 | 8 Coal storage blocks (`#forge:storage_blocks/coal`) | 4.0 |
| Wheat Flour ×3 | 1 Wheat (`#forge:crops/wheat`) | 1.5 |
| Turbine Blade ×1 | 1 Gold Ingot + 2 Redstone dust | 1.0 |
| Slime Ball ×4 + Bucket ×1 | 1 Milk Bucket + 4 Green Dye | 1.0 |
| Solar Wafer ×1 | 1 Upgrade Matrix + 1 Amethyst Shard | 2.5 |

### Recipes added by Project Infinity

`overrides/kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js` adds the following. Every one of these calls omits a pressure argument, so the helper's default **4.0 bar** applies.

| Result | Inputs |
|---|---|
| Infinity 5 ×1 | 1 Copper Ingot + 3 Infinity 4 + 1 Octadic Capacitor |
| Infinity 5 ×5 | 1 Silver Ingot + 15 Infinity 4 + 5 Octadic Capacitor |
| Infinity 5 ×10 | 1 Gold Ingot + 30 Infinity 4 + 10 Octadic Capacitor |
| Infinity 5 ×15 | 1 `ae2omnicells:ender_ingot` + 45 Infinity 4 + 15 Octadic Capacitor |
| Infinity 5 ×20 | 1 Netherite Ingot + 60 Infinity 4 + 20 Octadic Capacitor |
| Infinity 5 ×45 | 1 Starmetal Ingot + 128 Infinity 4 (two stacked inputs of 64) + 45 Octadic Capacitor |
| Double Compressed Iron Block ×1 | 1 Compressed Iron (1x) (`compressium:iron_1`) |
| Triple Compressed Iron Block ×1 | 1 Compressed Iron (2x) (`compressium:iron_2`) |
| Advanced Crafting Table ×1 | 8 Basic Component + 2 Basic Catalyst + 4 Double Compressed Crafting Table + 2 Black Iron Slate + 4 Advanced Component + 1 Advanced Catalyst + 1 Ender Ingot Block + 1 Flux-Infused Metal Block |

Other mods in the pack can also add Pressure Chamber recipes — for example Applied Pneumatics' **Air Storage Cell Housing** and **MEGA Air Storage Cell Housing**. JEI shows all loaded Pressure Chamber recipes and each one's required pressure.

> [!info] Sourced
> Base recipes: PneumaticCraft 6.0.23 generated files under `src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber/` (e.g. [`compressed_iron_ingot.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber/compressed_iron_ingot.json)); enchanting/disenchanting recipe JSONs there are type markers with no fixed ingredients. Pack-added recipes: 0.0.53.3 pack zip, `overrides/kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js`; the helper's default pressure `4.0` is in the same file (`if (pressure === undefined) pressure = 4.0;`). Applied Pneumatics recipes: [ForgeBase — Air Storage Cell Housing](https://forgebase.johnhalls.com/projectinfinity/items/appliedpneumatics/air_cell_shell).

## Making the chamber blocks

| Block | Recipe | Output |
|---|---|---:|
| Reinforced Stone | 8 Stone around 1 Compressed Iron Ingot (`BBB / BIB / BBB`) | 8 |
| Reinforced Bricks | 4 Reinforced Stone (`SS / SS`) | 4 |
| Pressure Chamber Wall | 8 Reinforced Bricks in a ring (`III / I I / III`) | 16 |
| Pressure Chamber Glass | 8 Reinforced Bricks around 1 Glass (`III / IGI / III`); also shapeless 1 Wall + Glass → 1, or 4 Walls + Glass → 4 | 16 / 1 / 4 |
| Pressure Chamber Interface | Shapeless 2 Pressure Chamber Wall + 1 Hopper | 2 |
| Pressure Chamber Valve | Shapeless 1 Pressure Chamber Wall + 1 Pressure Tube → 1; or 4 Walls + Tube → 4; or shaped 8 Compressed Iron Ingots around 1 Pressure Tube → 16; or Assembly Drill: 1 Block of Compressed Iron → 20 | varies |
| Pressure Tube | 2 Compressed Iron Ingots + 1 Glass (`IGI`) | 8 |

For the pack's 5×5×5 quest you need 98 shell blocks: 86 walls, 9 glass, 2 interfaces and 1 valve (or another valid mix). **My inference** (arithmetic on the recipe outputs): one craft of walls gives 16, so 86 walls needs 6 crafts (96 walls); one craft of interface gives 2; one craft of glass gives 16 (or use shapeless conversion from walls); one craft of valve gives 16 or 20 depending on recipe.

> [!info] Sourced
> Recipes: PneumaticCraft 6.0.23 generated files [`pressure_chamber_wall.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_wall.json), [`pressure_chamber_glass.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_glass.json), [`pressure_chamber_glass_x1.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_glass_x1.json), [`pressure_chamber_glass_x4.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_glass_x4.json), [`pressure_chamber_interface.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_interface.json), [`pressure_chamber_valve_x1.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_valve_x1.json), [`pressure_chamber_valve_x4.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_valve_x4.json), [`pressure_chamber_valve.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/generated/resources/data/pneumaticcraft/recipes/pressure_chamber_valve.json), `reinforced_stone.json`, `reinforced_bricks.json`, `pressure_tube.json`. The pack's 0.0.53.3 ForgeBase item pages confirm the same recipes and the Assembly Drill route: [Pressure Chamber Wall](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_wall), [Pressure Chamber Glass](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_glass), [Pressure Chamber Interface](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_interface), [Pressure Chamber Valve](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_valve).

## Tips and pitfalls

- **Use the Valve GUI to diagnose.** "No valid items in chamber" means the recipe does not match; "Insufficient Pressure" or "Too Much Pressure" tells you which direction to move pressure; the Problems tab gives the exact required bar.
- **Keep pressure below 5 bar.** The danger/critical pressures are 5/7 bar; the highest pressures used by PneumaticCraft's own recipes and the pack's added recipes are 4.0 bar (and the pack-added Infinity/Advanced Table recipes all use 4.0 bar).
- **Don't connect pipes to walls.** Only the Valve's facing axis connects to Pressure Tubes; an unconnected Valve leaks and will drain the chamber.
- **Input Interfaces filter.** They reject anything that is not a Pressure Chamber ingredient; this also means you cannot use the input side to dump random items. Use the export Interface's **All** mode to pull out leftovers.
- **Output full = crafting stops.** The export Interface should keep the 9 output slots clear.
- **Use the Item Block tip.** For compressed iron, compressing a Block of Iron costs 1/9th the interface air of nine ingots (Patchouli tip); the pack's block recipe produces one Compressed Iron Block directly.
- **Extra Valves help large chambers.** Add additional Valves to connect more Pressure Tubes when pressurising a 5×5×5 quickly.
- **Vacuum is for disenchanting.** A Vacuum Pump and pressure below −0.75 bar are required; the chamber cannot make vacuum on its own.
- **Keep the multiblock in one chunk** (ForgeBase tip).

> [!info] Sourced
> Patches and tips: [Patchouli `pressure_chamber.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/pressure_chamber.json) ("When compressing Iron, compress Block of Iron..."; "extra valves can be helpful"; Interface costs and 64,000 mL example). Crafting/pressure values: generated recipe JSONs above and pack 0.0.53.3 `add_pressure_chamber.js`.

## Sources

| Source | Supports |
|---|---|
| [PneumaticCraft: Repressurized `1.20.1` branch, commit `2639a983eb9e3352517aed6dc03994a50e84883f`](https://github.com/TeamPneumatic/pnc-repressurized/tree/2639a983eb9e3352517aed6dc03994a50e84883f) | Valve, Wall, Interface and recipe code; air handlers; pressure tiers; volume constants; generated recipes; Patchouli guide and lang strings |
| [`PressureChamberValveBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberValveBlockEntity.java) | Multiblock sizes, structure rules, volume per size, 18/9 inventories, recipe scan and one-per-tick crafting, leak check, entity damage, drops on break |
| [`PressureChamberInterfaceBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberInterfaceBlockEntity.java) | Interface orientation/mode, door progress, import/export, air costs, 1-slot handler, crafted/all toggle, dispenser and speed upgrades |
| [`PressureChamberWallBlockEntity.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/block/entity/PressureChamberWallBlockEntity.java) | Wall state and valve linkage |
| [`PressureChamberRecipeImpl.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureChamberRecipeImpl.java), [`PressureEnchantingRecipe.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureEnchantingRecipe.java), [`PressureDisenchantingRecipe.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/recipes/machine/PressureDisenchantingRecipe.java) | Recipe matching/consumption; enchanting (2 bar) and disenchanting (−0.75 bar) special recipes and blacklist |
| [`MachineAirHandler.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/MachineAirHandler.java), [`BasicAirHandler.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/common/capabilities/BasicAirHandler.java), [`PressureTier.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/api/java/me/desht/pneumaticcraft/api/pressure/PressureTier.java), [`PressureHelper.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/api/java/me/desht/pneumaticcraft/api/pressure/PressureHelper.java), [`PneumaticValues.java`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/java/me/desht/pneumaticcraft/lib/PneumaticValues.java) | Pressure formula, danger/critical 5/7 bar, volume, leak rate, Volume Upgrade formula, interface air cost |
| [Patchouli entry `pressure_chamber.json`](https://github.com/TeamPneumatic/pnc-repressurized/blob/2639a983eb9e3352517aed6dc03994a50e84883f/src/main/resources/assets/pneumaticcraft/patchouli_books/book/en_us/entries/manufacturing/pressure_chamber.json) | Official construction rules, interface setup, interface air costs, tips |
| [ForgeBase — PneumaticCraft: Repressurized guide](https://forgebase.johnhalls.com/projectinfinity/mods/pneumaticcraft-repressurized) | Pack ships 6.0.23+mc1.20.1; quest order; 5×5×5 quest list; recipes; one-chunk tip |
| [ForgeBase — Pressure Chamber item pages](https://forgebase.johnhalls.com/projectinfinity/items/pneumaticcraft/pressure_chamber_wall) | 0.0.53.3 recipes for Wall, Glass, Interface, Valve; links to Glass/Interface/Valve pages |
| [Project Infinity 0.1 0.0.53.3 pack zip](https://mediafilez.forgecdn.net/files/10248/230/Project-Infinity-0.1-0.0.53.3.zip) | `overrides/kubejs/server_scripts/mods_recipes/pneumaticcraft/add_pressure_chamber.js`; `overrides/config/pneumaticcraft-common.toml` (blacklist; no chamber tuning); `overrides/config/ftbquests/quests/chapters/pneumatic_craft.snbt` and localised quest text |

## Related

- [[Tips]] — short practical answers
- [[Home]] — back to the compendium index

Back to [[Home]].
