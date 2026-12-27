---
type: mod
title: RFTools Utility
summary: "RFToolsUtility 1.20-6.0.11 overview: the crafters, matter transporters, wireless redstone, modular screens, environmental controller, spawner and their controls."
keywords:
  - rftools utility
  - rftoolsutility
  - rftools
  - crafter
  - matter transmitter
  - matter receiver
  - dialing device
  - charged porter
  - simple dialer
  - wireless redstone
  - redstone transmitter
  - redstone receiver
  - screen
  - screen controller
  - screen modules
  - tablet
  - environmental controller
  - spawner
  - syringe
  - tank
  - mcjty
mod: RFTools Utility
mod_version: 1.20-6.0.11
mod_id: rftoolsutility
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/rftoolsutility
  - guide
---

# RFTools Utility

> [!abstract] In one line
> RFToolsUtility 1.20-6.0.11 overview: the crafters, matter transporters, wireless redstone, modular screens, environmental controller, spawner and their controls.

**RFTools Utility** (`rftoolsutility`, **1.20-6.0.11**, by McJty, MIT) is the pack's set of general-purpose machines and gadgets: three tiers of **Crafter**, a **matter-transporter teleport network**, **wireless redstone** and redstone-logic blocks, **modular screens** and tablets, the **Environmental Controller**, a **Spawner** fed by **Syringes** and **Matter Beamers**, and a filterable **Tank**. This page is the folder's overview of what each block is for and its basic controls; the detailed Crafter guide is on [[Crafter]].

## On this page

- [[#At a glance]]
- [[#Crafting machines]]
- [[#Teleportation and the matter network]]
- [[#Screens, tablets and modules]]
- [[#Redstone and logic]]
- [[#Environmental Controller and its modules]]
- [[#Tank, spawner and syringes]]
- [[#Project Infinity notes]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | RFToolsUtility **1.20-6.0.11** (`rftoolsutility`), by McJty, MIT; jar `rftoolsutility-1.20-6.0.11.jar` (requires mcjtylib `1.20-8.0.7` or newer) |
| Crafting | **Crafter Tier 1 / 2 / 3** (`rftoolsutility:crafter1/2/3`) — 2, 4 or 8 recipes at once — see [[Crafter]] |
| Teleport | Matter Transmitter, Matter Receiver, Dialing Device, Simple Dialer, Charged Porter, Advanced Charged Porter, Destination Analyzer, Matter Booster |
| Screens | Screen, Creative Screen, Screen Controller, Screen Link, Tablet (screen), Tablet (redstone) + 14 screen modules |
| Redstone | Wire, Redstone Transmitter/Receiver, Analog, Counter, Digit, Logic, Sequencer, Timer, Sensor, Inventory Checker, Button Module, Redstone Information module |
| Other | Environmental Controller + 21 effect modules, Spawner + Syringe + Matter Beamer, Tank |
| Jar recipes | 137 recipe files — 67 machine/module/block recipes plus **70** Spawner mob recipes (`rftoolsutility:spawner` type, `minecraft_<mob>.json`) |
| Pack status | The pack leaves the mod's recipes alone; the one pack change is a crafted **Computer Screen Module** recipe (`misc.js`). No dedicated quest chapter |

> [!info] Sourced — identity and inventory
> `rftoolsutility-1.20-6.0.11.jar`: `META-INF/MANIFEST.MF` (`Implementation-Version: 1.20-6.0.11`, `Specification-Vendor: McJty`); `META-INF/mods.toml` (`modId="rftoolsutility"`, `displayName="RFToolsUtility"`, `authors="McJty"`, MIT license link, mcjtylib dependency `[1.20-8.0.7,)`); `assets/rftoolsutility/lang/en_us.json` (all block, item and message keys quoted below); `data/rftoolsutility/recipes/` (137 JSON files; 70 `minecraft_*.json` Spawner recipes). Pack: local 0.0.53.3 instance `kubejs/server_scripts/misc.js` (`//#region rftoolsutility` — the Computer Screen Module recipe).

## Crafting machines

The **Crafter** comes in three tiers. Each is a machine that runs vanilla crafting recipes without a player, and the per-recipe **craft mode** decides where the result and any crafting remainder go. Tier 1 holds **2** recipes at once, Tier 2 **4** and Tier 3 **8**.

- Right-click to open it; load a recipe into the grid and choose the **Ext / Int / ExtC** mode.
- Only the 4-slot **output buffer** can be drained by automation; the 26-slot **input buffer** is insert-only.
- The full slot layout, mode rules, AE2 hookup and the returned-crystal/empty-bucket handling are on **[[Crafter]]**.

> [!info] Sourced
> `assets/rftoolsutility/lang/en_us.json`: `block.rftoolsutility.crafter1/2/3` and `message.rftoolsutility.crafter1/2/3.{header,gold,contents,recipes}` ("handle up to 2 / 4 / 8 recipes at once"); `data/rftoolsutility/recipes/{crafter1,crafter2,crafter3}.json`. Full detail on [[Crafter]].

## Teleportation and the matter network

| Block / item | How you use it | What it does |
|---|---|---|
| **Matter Transmitter** (`rftoolsutility:matter_transmitter`) | Place near a **Dialing Device** and give it power; the Dialing Device dials it to a Receiver | Sends things (a player or a transporter beam) to the dialled **Matter Receiver**; needs sufficient power |
| **Matter Receiver** (`rftoolsutility:matter_receiver`) | Place anywhere, dial to it from a Dialing Device; **power it before teleporting to it** | The arrival point; it holds the destination's stored power for a safe arrival |
| **Dialing Device** (`rftoolsutility:dialing_device`) | Right-click to open its GUI and dial a nearby transmitter to any receiver; requires power | Dials but does not itself teleport; with a **Destination Analyzer** adjacent it also reports whether the target has enough power |
| **Destination Analyzer** (`rftoolsutility:destination_analyzer`) | Place **adjacent** to a Matter Transmitter or a Dialing Device | Indicates the destination status: **red = bad, green = ok, yellow = unknown** |
| **Matter Booster** (`rftoolsutility:matter_booster`) | Place **adjacent** to a Matter Transmitter | Lets that transmitter teleport to **unpowered** receivers |
| **Simple Dialer** (`rftoolsutility:simple_dialer`) | Sneak-right-click on a transmitter or dialled receiver to set the destination; give it a redstone signal | Dials or interrupts a transmitter on a redstone signal; GUI shows the transmitter and receiver names and the Once setting |
| **Charged Porter** / **Advanced Charged Porter** (`rftoolsutility:charged_porter`, `advanced_charged_porter`) | Sneak-right-click a Matter Receiver to set the destination; right-click to teleport; keep it charged | A hand-held teleporter to the set receiver (shows Energy and Target on the tooltip) |
| **Matter Beamer** (`rftoolsutility:matter_beamer`) | Place next to a machine and connect it to a **Spawner** with a wrench | Converts matter into a beam of energy for the connected Spawner |

> [!info] Sourced — teleportation
> `assets/rftoolsutility/lang/en_us.json`: the `message.rftoolsutility.*` tooltips quoted above — `matter_transmitter.header` ("You can dial it to a Matter Receiver. Make sure to give it sufficient power! Use a Destination Analyzer adjacent to this block to check destination status (red is bad, green ok, yellow is unknown). Use a Matter Booster adjacent to this block to be able to teleport to unpowered receivers"), `matter_receiver.header` ("Before teleporting to this block make sure to give it power!"), `dialing_device.header`, `simple_dialer.header`, `destination_analyzer`, `matter_booster`, `matter_beamer.header` ("Connect by using a wrench"), `charged_porter.header` / `advanced_charged_porter.header` ("Sneak-right click on a receiver to set the destination. Right click to perform the teleport"). Jar recipe files `data/rftoolsutility/recipes/{matter_transmitter,matter_receiver,dialing_device,simple_dialer,destination_analyzer,matter_booster,matter_beamer,charged_porter,advanced_charged_porter}.json`.

## Screens, tablets and modules

- **Screen** (`rftoolsutility:screen`) and **Creative Screen** (`rftoolsutility:creative_screen`) are **modular**: with no modules inserted they show nothing. Insert **Screen Modules** to display or control what you want. A normal Screen **cannot be directly powered** — it needs a **Screen Controller** nearby; one controller powers many screens in its range. The Creative Screen needs no power.
- **Screen Controller** (`rftoolsutility:screen_controller`) supplies that power.
- **Screen Link** (`rftoolsutility:screen_link`) — sneak-right-click a Screen to link it, then insert the link into a **Tablet**.
- **Tablet (screen)** (`rftoolsutility:tablet_screen`) — right-click opens the linked Screen, sneak-right-click opens the Tablet GUI; **Tablet (redstone)** (`rftoolsutility:tablet_redstone`) — right-click for the redstone GUI, sneak-right-click for the Tablet GUI.
- **Module targets** are set by **sneak-right-clicking** the block the module should monitor (see the module table).

| Screen module | What it displays / does | Set up by |
|---|---|---|
| Energy / Energy Plus | Energy status of a block | Sneak-right-click on a machine |
| Fluid / Fluid Plus | Contents of a tank | Sneak-right-click on a tank |
| Inventory / Inventory Plus | Up to 4 slots of an inventory | Sneak-right-click on an inventory |
| Machine Information | Monitors a supported machine | Sneak-right-click on the block |
| Redstone | Status of a redstone channel | Sneak-right-click on a Redstone Transmitter/Receiver (or a side) |
| Counter / Counter Plus | Current count of a Counter block | Sneak-right-click on the Counter |
| Button | Sends a redstone signal when pressed | Sneak-right-click a Redstone Receiver to create its channel |
| Clock | The current time | — |
| Text | Text you type | — |
| Computer | The computer readout | — |

> [!info] Sourced — screens and modules
> `assets/rftoolsutility/lang/en_us.json`: `screen.header` ("This screen cannot be directly powered. It has to be remotely powered by a nearby Screen Controller"), `creative_screen.header`, `screen_controller.header` ("One controller can power many screens as long as they are in range"), `screen_link.header`, `tablet_screen.*`, `tablet_redstone.*`, `redstone_information.*` ("used in the Tablet to view and control wireless redstone"); all `*_module.header` / `*_module.gold` strings (sneak-right-click target instructions). Jar recipes `data/rftoolsutility/recipes/{screen,screen_controller,screen_link,creative_screen,...,*_module}.json`.

## Redstone and logic

| Block | How you use it | What it does |
|---|---|---|
| **Wire** (`rftoolsutility:wire`) | Place in a straight line | A simple lag-free redstone wire; **straight lines only** |
| **Redstone Transmitter** (`rftoolsutility:redstone_transmitter`) | Place it to create a channel, or right-click a receiver/transmitter to use that channel | Accepts redstone signals and sends them wirelessly to linked receivers; tooltip shows the Channel |
| **Redstone Receiver** (`rftoolsutility:redstone_receiver`) | Right-click a Redstone Transmitter or another Receiver to link | Receives that channel's redstone signal remotely |
| **Button Module** (`rftoolsutility:button_module`) | Inserted in a Screen; sneak-right-click on a Redstone Receiver to create the channel and bind it | Sends a redstone signal when the on-screen button is pressed |
| **Analog** (`rftoolsutility:analog`) | Right-click to configure | Simple arithmetic on an input redstone signal based on two side inputs |
| **Counter** (`rftoolsutility:counter`) | Right-click to set its maximum | Counts redstone pulses up to the maximum, then sends a pulse of its own |
| **Digit** (`rftoolsutility:digit`) | Place beside a signal | Shows the strength of the input redstone signal (0–15) |
| **Sequencer** (`rftoolsutility:sequencer`) | Right-click to program a sequence | Sends a series of redstone pulses for given input signals; sequences can optionally repeat |
| **Timer** (`rftoolsutility:timer`) | Right-click to set timings | Sends timed redstone pulses |
| **Logic** (`rftoolsutility:logic`) | Right-click to set the truth table | Combines three input signals into one output signal |
| **Sensor** (`rftoolsutility:sensor`) | Right-click to pick what to detect | Detects mobs, players, blocks, fluids or crop growth and emits a redstone signal under the chosen condition |
| **Inventory Checker** (`rftoolsutility:invchecker`) | Right-click to set what to look for | Checks an inventory for items and emits a redstone signal |

> [!info] Sourced — redstone blocks
> `assets/rftoolsutility/lang/en_us.json`: `message.rftoolsutility.*` headers for each block (quoted above), plus `redstone_transmitter.channel`, `redstone_receiver.channel`, `button_module.gold` ("Sneak right-click on a redstone receiver to create a channel for this module and also set it to the receiver"), `redstone_information.gold` ("Right click on a redstone transmitter or receiver to add the channel to this module"), `redstone_module.gold`. Jar recipes `data/rftoolsutility/recipes/{wire,redstone_transmitter,redstone_receiver,button_module,analog,counter,digit,sequencer,timer,logic,sensor,invchecker,redstone_module,redstone_information}.json`.

## Environmental Controller and its modules

The **Environmental Controller** (`rftoolsutility:environmental_controller`) applies the effects of the **modules inserted into it** to a large area. Effect modules come in plain and **Plus** versions where noted:

| Group | Modules |
|---|---|
| Beneficial (player) | Speed / Speed+ (Speed III), Haste / Haste+ (Haste III), Regeneration / Regeneration+ (Regeneration III), Saturation / Saturation+ (Saturation III), Nightvision, Waterbreathing, Featherfalling / Featherfalling+ (half damage / no fall damage), Flight (creative-style flying), Glowing, Luck |
| Harmful (mobs, see config) | Poison, Slowness, Weakness, Blindness — the tooltips warn **"This module only works on mobs (see config)"** |
| Area control | Peaceful (prevents hostile mob spawning), Noteleport (prevents shulkers and endermen from teleporting) |

Right-click the Controller to open it and place modules in its module slots; the controller consumes power based on the modules used. The pack's config (not read in detail) decides whether the mob-only modules affect players.

> [!info] Sourced — Environmental Controller
> `assets/rftoolsutility/lang/en_us.json`: `environmental_controller.header` ("The Environmental Controller can be used to apply various effects to a large area"); every `*_module.header` / `*_module.power` string (quoted above); `*_module.warning` ("This module only works on mobs (see config)"). Jar recipes `data/rftoolsutility/recipes/environmental_controller.json` and the 21 module JSON files.

## Tank, spawner and syringes

- **Tank** (`rftoolsutility:tank`) — a fluid tank **with support for filtering**. Right-click opens its GUI (Contents readout); use the filter to control what may enter.
- **Spawner** (`rftoolsutility:spawner`) — spawns creatures; it needs a **Syringe of the appropriate type**, **RF power**, and **beams of energized matter** from a connected **Matter Beamer**.
- **Syringe** (`rftoolsutility:syringe`) — use it on a mob to capture its essence; it must be **full**. The captured syringe is the Spawner's key for that mob. The jar contains **70** Spawner mob recipes (`minecraft_<mob>.json`) covering vanilla mobs.

> [!info] Sourced
> `assets/rftoolsutility/lang/en_us.json`: `tank.header`, `spawner.header`, `syringe.header` ("use on mobs to capture their essence … the Syringe needs to be full"), `matter_beamer.header`; jar recipes `data/rftoolsutility/recipes/tank.json` and 70 `minecraft_*.json` `rftoolsutility:spawner` recipes (each with an `entity`, `item1` and `item2` ingredient).

## Project Infinity notes

- The pack's `remove_recipes.js` does not touch RFTools Utility, and `misc.js` adds one recipe: a **Computer Screen Module** crafted 3×3 with a Button Module, a Counter Plus Module, a Diamond Block, a Fluid Plus Module and a Machine Information Module.
- RFTools Utility has **no dedicated quest chapter** in this pack (the quest localizer has no RFTools Utility chapter).
- The pack's `creative_bin_blacklist.js` lists `rftoolsutility:screen`, `rftoolsutility:matter_beamer` and the three crafters among items a creative bin will not hold.
- The mod's screens use vanilla font by default (`config/rftoolsutility-client.toml` `useTruetype = false`).

> [!info] Sourced — pack
> Local 0.0.53.3 Prism instance: `kubejs/server_scripts/misc.js` (`create3x3` for `rftoolsutility:computer_module`), `kubejs/server_scripts/scripts/world_interaction_scripts/creative_bin_blacklist.js`; `config/rftoolsutility-client.toml`; `config/ftbquests/quests/chapters/` and `kubejs/assets/ftbquestlocalizer/lang/en_us.json` (no RFTools Utility chapter).

## Sources

| Source | Supports |
|---|---|
| `rftoolsutility-1.20-6.0.11.jar` (local 0.0.53.3 Prism instance) | `META-INF/MANIFEST.MF`, `META-INF/mods.toml`; `assets/rftoolsutility/lang/en_us.json` (block/item names, tooltips, module headers); `data/rftoolsutility/recipes/**` (137 files, 70 Spawner recipes) |
| `config/rftoolsutility-client.toml` | Screen font settings |
| `kubejs/server_scripts/misc.js`; `kubejs/server_scripts/scripts/world_interaction_scripts/creative_bin_blacklist.js` | Computer Screen Module recipe; creative bin blacklist |
| [[Crafter]] | The full Crafter slot, mode and automation guide |

> [!info] Sourced
> Everything here comes from the local 0.0.53.3 Prism instance's `rftoolsutility-1.20-6.0.11.jar` (lang keys, recipes and manifest) and the pack's `kubejs` and `config` files, read 27 Dec 2026. Nothing was measured in a running world.

## Related

- [[Crafter]] — the RFTools Utility Crafter: slot layout, craft modes and AE2 hookup
- [[Mystical Agriculture]] — uses a returned Infusion Crystal in its recipes; the Crafter's ExtC mode handles returned items
- [[Home]] — the vault index
- [[Vault map]] — folder map and progress

Back to [[Home]].
