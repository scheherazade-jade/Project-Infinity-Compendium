---
type: reference
title: Subnets
summary: "How to set up an Applied Energistics 2 subnet: what keeps two ME networks apart, the interface and storage-bus special interactions, powering with quartz fiber, the 8-device ad-hoc limit and a step-by-step build."
keywords:
  - subnet
  - subnetwork
  - subnetworks
  - ae2
  - applied energistics
  - quartz fiber
  - interface
  - storage bus
  - pattern provider
  - ad-hoc network
  - channels
  - pipe subnet
  - fluid pipe subnet
  - storage bus access mode
  - insert only
  - extract only
  - separate network
mod: Applied Energistics 2
mod_version: 15.4.12
mod_id: ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-27
tags:
  - mod/ae2
  - automation
  - guide
---

# Subnets

> [!abstract] In one line
> How to set up an Applied Energistics 2 subnet: what keeps two ME networks apart, the interface and storage-bus special interactions, powering with quartz fiber, the 8-device ad-hoc limit and a step-by-step build.

An AE2 **subnet** (the guide calls them *subnetworks*) is a second ME network that supports the main network or does one small task. This note explains what makes it separate, how the two networks are allowed to talk to each other, and how to build and power one. The worked example is the [[Potion Brewer]] build.

> [!tip] The short version
> Lay a second cable run in a different colour so it cannot join the main network. On the main side, put a **directional or flat pattern provider** (to push patterns in) or a **storage bus** (to see the subnet's storage) facing an **unconfigured interface** on the subnet. Power the subnet with a **quartz fiber**, and keep it to 8 channel-using devices or fewer unless it has a controller. The full walk-through is under [[#Building one — step by step]].

## On this page

- [[#What a subnet is]]
- [[#What keeps two networks apart]]
- [[#The three ways a subnet talks to the main network]]
- [[#Powering a subnet]]
- [[#Channel budget]]
- [[#Pipe subnet throughput and storage bus access modes]]
- [[#Building one — step by step]]
- [[#Common mistakes]]
- [[#Worked example — the potion brewer subnet]]
- [[#Sources]]
- [[#Related]]

## What a subnet is

AE2's own definition is loose: a subnet is any network that supports the main network or does some small task. They are typically small enough not to need a controller. The guide gives two main uses:

1. **Restrict what devices can see.** A device on a subnet only sees that subnet's storage, not the main network's. (Example: an import bus on a "pipe" subnet must not see the main storage, or it will put the items in the main storage instead of the destination.)
2. **Save channels on the main network.** One pattern provider outputting into an interface that feeds several storage buses on several machines uses 1 channel on the main network instead of a pattern provider per machine.

Other jobs the guide lists for a subnet:

- **An item or fluid pipe.** An import bus pulls from a source inventory and a storage bus is the subnet's only storage, so the items or fluid go straight into the destination inventory instead of your main storage. The reverse pair (storage bus on the source, export bus on the destination) does the same job the other way, and a pipe subnet can also return a craft's result to a pattern provider.
- **A filtered annihilation plane.** An annihilation plane and a storage bus, so the storage bus is the only place the plane can put what it breaks — which is how the plane is filtered.
- **A formation plane subnet.** An interface and a formation plane, so whatever is put into the interface is pushed to the formation plane and placed or dropped in the world.
- **An automatic certus quartz farm.** A small setup whose production is regulated and controlled by a level emitter on the main network.
- **Specialised local storage.** A subnet that holds a farm's output and is visible from the main network through the storage-bus-on-unconfigured-interface interaction, so the output cannot overflow into your main storage.

Cable colour has nothing to do with making a subnet — different cable colours simply stop cables connecting. A separate network is created by the **devices and their connection rules** below, and by not letting the two cable runs join.

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/ae2guide/ae2-mechanics/subnetworks.md` ("Subnetwork is a rather loosely-defined term…", the two main uses, the example subnetworks list, "Cables with different colors have nothing to do with making a subnetwork other than that they won't connect to each other"); `example-setups/pipe-subnet.md` (pipe pairings and "returning the result of a craft to a pattern provider").

## What keeps two networks apart

An AE2 network is a grid of connected devices. Two grids stay separate when nothing provides a **mutual network connection** between them. These are the connection rules that matter:

| Device / setup | Does it connect the networks? | Source |
|---|---|---|
| **Normal pattern provider** touching a cable/device | **Yes** — acts like a cable on all sides | AE2 Pattern Provider guide |
| **Directional pattern provider** (changed with a **certus quartz wrench**) | **No on the selected push side** — it only pushes there, receives items on all sides, and "specifically don't provide a network connection on the selected side" | AE2 Pattern Provider guide |
| **Flat pattern provider** (cable subpart, e.g. `ae2:cable_pattern_provider` or `expatternprovider:ex_pattern_provider_part`) | **No on its face** — it faces one block and provides patterns/inputs there, but no network connection on that face | AE2 Pattern Provider guide |
| **Flat interface** (`ae2:cable_interface` / ExtendedAE's `ex_interface_part`) | **No on its face** — accessed from its face, but no network connection on that face | AE2 Interface guide |
| **Storage bus / import bus / export bus** facing a machine or an interface | **No** — they read/write the block they face but do not connect grids through their working face | AE2 Storage Bus guide (cable subparts) |
| **Two cables touching** of the same colour | **Yes** — they join into one grid | AE2 Channels guide |
| **Quartz fiber** between two networks | **No** — it transfers **power** between the grids without connecting them | AE2 Quartz Fiber guide |
| Two cables of **different colours** placed side by side | **No** — the colours stop them connecting | AE2 Subnetworks guide |

The AE2 guide's own reminder for the pattern-provider–interface setup: *"Make sure the provider is in directional or flat subpart mode and/or the interface is in flat subpart mode, so the two don't form a network connection."*

> [!info] Sourced
> AE2 in-game guide pages `items-blocks-machines/pattern_provider.md` (Variants), `items-blocks-machines/interface.md` (Variants and Special Interactions), `items-blocks-machines/storage_bus.md` ("They are cable subparts"), `items-blocks-machines/quartz_fiber.md`, `example-setups/pipe-subnet.md` ("Make sure the provider is in directional or flat subpart mode and/or the interface is in flat subpart mode").

## The three ways a subnet talks to the main network

### 1. Pattern provider → unconfigured Interface (push into the subnet)

A pattern provider pushing into an **unconfigured** interface on a subnet **skips the interface** and pushes directly into that subnet's storage. The interface's own slots are not filled with recipe batches, and the provider does not insert the next batch until there is space in storage. This works with blocking mode: the provider monitors the slots in the machine / the subnet storage rather than the interface's slots.

What this needs:

- the interface must be on the **subnet** (its own grid), and must have **no stock items configured** in its upper slots;
- the provider must be on the **main network** and must not connect grids through its push face: use a **directional** pattern provider (certus quartz wrench) or a **flat part**;
- the interface can be a full block or the flat cable interface part; if you use a full-block interface, the neighbouring blocks on its other faces connect to the subnet (so only put subnet cables and subnet devices against it).

The target has to accept the whole pattern, or the provider does not push it: a provider does not split the ingredients of a pattern across several machines by itself. Putting an interface + subnet storage in front of it is what lets one pattern's ingredients land in several different inventories (several machines, or several faces of one machine).

> [!info] Sourced
> AE2 guide `items-blocks-machines/interface.md` (Special Interactions: "if the interface is unconfigured the provider will skip the interface entirely and push directly to that subnet's storage, skipping the interface and not filling it with recipe batches, and more importantly, not inserting the next batch until there's space in storage… works correctly with blocking mode"); `items-blocks-machines/pattern_provider.md`; source `appeng/helpers/patternprovider/PatternProviderLogic.java` (`getActiveSides` skips interfaces connected on the same grid; `pushPattern` picks one target whose adapter accepts all inputs) and `PatternProviderTargetCache.java` (resolves the adjacent block's AE2 storage capability first).

### 2. Storage bus on an unconfigured Interface (view the subnet from the main network)

A **storage bus on the main network** facing an **unconfigured interface** on the subnet presents the entire network storage of the interface's network to the storage bus's network — as if the subnet was one big chest the storage bus was placed on. Placing any item in the interface's filter slots to stock it **disables** this special interaction (the interface then exposes only its own local slots).

This is a *view* of the subnet's storage, not an item-insertion event. The crafting CPU only accepts outputs that are **inserted** into the network (see [[#The result must enter the network]] below), so use this for looking at / supplying from a subnet's storage, not for returning a craft's output.

> [!info] Sourced
> AE2 guide `items-blocks-machines/interface.md` ("A storage bus on an unconfigured interface will present the entirety of the network storage of its network to the storage bus' network… Setting an item to be stocked in the interface's filter slots disables this."). Source: `InterfaceLogic.getInventory()` returns `networkStorage` while unconfigured and `localInventory` once configured; `StorageBusPart` resolves the adjacent AE2 storage capability (`Capabilities.STORAGE`) for the storage bus.

### 3. Quartz fiber (power only)

A **quartz fiber** is a cable subpart placed between two networks. It shares **power** between them while keeping them separate, so a subnet does not need its own energy acceptor or power cabling. It does not carry channels or merge the grids.

> [!info] Sourced
> AE2 guide `items-blocks-machines/quartz_fiber.md` ("used to share power between networks, while keeping them separate… power subnetworks without needing to put energy acceptors and power cables everywhere").

## Powering a subnet

- **Quartz fiber** from the main network's cable to the subnet's cable is the normal way. The subnet must still be an active, powered AE2 grid for its devices to work.
- Or give the subnet its **own energy acceptor** (and power source) and treat it as a completely independent grid.
- A machine the subnet talks to (such as the Potion Brewer) still needs its own **FE power**; quartz fiber and AE2 cables do not power ordinary machines. [[Potion Brewer]] needs 80 FE/t while a stage runs.

## Channel budget

- A subnet without a controller is **ad-hoc**: it supports up to **8 channel-using devices**; at 9 the channel-using devices shut down until you remove one or add a controller.
- What uses a channel: AE2 devices that use network storage or network services — an interface, storage buses, import/export buses, pattern providers, terminals, drives, and so on. **Level emitters do not require a channel.**
- Keep a small subnet ad-hoc (it is cheaper and simpler). A typical potion-brewer subnet uses only **3 channels**: 1 interface + 2 storage buses.
- On an ad-hoc network, **smart cables** show the number of channels in use network-wide (not just through that cable), which is the easy way to check the count.

> [!info] Sourced
> AE2 guide `ae2-mechanics/channels.md` (Ad-Hoc Networks: "can support up to 8 channel using devices. Once you exceed 8 devices the network's channel using devices will shutdown"; smart cables on ad-hoc networks show network-wide usage); `items-blocks-machines/level_emitter.md` ("Unlike other devices, level emitters *do not* require a channel").

## Pipe subnet throughput and storage bus access modes

A **storage bus** is passive: it exposes the inventory it faces as network storage and lets *other* devices insert into or extract from it. In AE2 15.4.12 its GUI has an access mode (`StorageBusMenu.rwMode`, `AccessRestriction`):

| GUI setting (`gui.tooltips.ae2.*`) | Enum (`AccessRestriction`) | What the network may do with the attached inventory |
|---|---|---|
| **Bi-Directional** | `READ_WRITE` (default) | Insert into and extract from it |
| **Insert Only** | `WRITE` | Insert into it only — the network cannot pull anything back out |
| **Extract Only** | `READ` | Extract from it only — the network cannot push anything in |

**Two storage buses on one subnet are not a pipe by themselves.** Each storage bus only makes its tank part of that subnet's network storage, and a network of two storage buses has no device that calls *insert* or *extract* on that storage — so no fluid or item moves, whichever one is set Insert Only and whichever is set Extract Only. One end has to be a device that moves resources. The guide's two pipe pairings:

- **Import Bus → Storage Bus** — the Import Bus (facing the source) pulls fluid and inserts it into subnet storage; the Storage Bus (facing the destination) is the subnet's only storage, so the fluid lands in the destination.
- **Storage Bus → Export Bus** — the Storage Bus (facing the source) is the subnet's only storage; the Export Bus (facing the destination, filtered) pulls from subnet storage and pushes it into the destination.

The access mode is still useful on those builds: set the destination Storage Bus to **Insert Only** (so nothing can pull the fluid back out of the destination), or the source Storage Bus to **Extract Only** (so nothing can be pushed back into the source). An **Interface** can also be the mover instead of the Import or Export Bus: an unstocked interface pushes what is inserted into it to network storage, and stocking a fluid makes it pull that fluid from network storage.

**Throughput.** Each bus work cycle can move up to `getOperationsPerTick()` **operations**; while it keeps working, the bus ticks at its minimum interval (`ImportBusMin` / `ExportBusMin` = **5 ticks** in `config/ae2/common.json`), i.e. **4 cycles per second** (the guide's "full speed (4 operations per second)"). An idle bus backs off to `ImportBusMax` 40 ticks / `ExportBusMax` 60 ticks and speeds back up after it moves something. One operation moves `AEKeyType.getAmountPerOperation()`: **1 item** (the `AEKeyType` default) or **125 mB** of fluid (`AEFluidKeys`; 1,000 mB = 8 operations).

| Speed Cards | Operations per cycle (`IOBusPart.getOperationsPerTick`) | Fluid per cycle | Max fluid per second at 4 cycles/s — **My inference** |
|---|---:|---:|---:|
| 0 | 1 | 125 mB | 500 mB/s |
| 1 | 8 | 1,000 mB | 4,000 mB/s (4 B/s) |
| 2 | 32 | 4,000 mB | 16,000 mB/s (16 B/s) |
| 3 | 64 | 8,000 mB | 32,000 mB/s (32 B/s) |
| 4 | 96 | 12,000 mB | 48,000 mB/s (48 B/s) |

The Import/Export bus has **5 upgrade slots**, but the speed card table stops at **4 cards (96 operations)**. **48,000 mB/s is 2,400 mB/t averaged** — **My inference** from 96 × 125 mB × 4 cycles/s. That is the sending bus's (Import or Export) own ceiling; the receiving Storage Bus adds no separate per-tick cap because its inserts happen in the caller's operation. Parallel pairs on the same subnet scale linearly (for example 4 × Import Bus with 4 Speed Cards = 192,000 mB/s — **My inference**), limited by the ad-hoc **8 channel-device** budget and by the source/destination tanks' own transfer limits. For comparison the pack's Flowline **[[Fluid Pipe]]** moves up to **1,024,000 mB per operation** at a 1-tick interval with six Knozy Upgrades ([[Fluid Pipe#Effects on the Fluid Pipe]]), so an AE2 bus pipe is convenient but far from the pack's highest-throughput fluid transport.

> [!info] Sourced
> AE2 guide `items-blocks-machines/{storage_bus,import_bus,export_bus}.md` (storage bus Settings: "The bus can be bi-directional, insert-only, or extract-only"; import/export bus "full speed (4 operations per second)" and speed table 1 / 8 / 32 / 64 / 96), `example-setups/pipe-subnet.md` (Import Bus → Storage Bus, Storage Bus → Export Bus; interface push/pull). Jar: `appeng/parts/storagebus/StorageBusPart.class` (`Settings.ACCESS`, `findExternalStorages`, `mountInventories`), `appeng/menu/implementations/StorageBusMenu.class` (`rwMode`), `appeng/api/config/AccessRestriction.class` (`READ` = extract only, `WRITE` = insert only, `READ_WRITE` = bi-directional), `appeng/parts/automation/IOBusPart.class` (`getOperationsPerTick` 1 / 8 / 32 / 64 / 96, `getUpgradeSlots() = 5`), `appeng/parts/automation/ImportBusPart.class` (`StackTransferContextImpl` with `getOperationsPerTick()`), `appeng/parts/automation/StorageImportStrategy.class` (budget = `operationsRemaining × getAmountPerOperation()`), `appeng/api/stacks/AEFluidKeys.class` (`getAmountPerOperation() = 125`), `appeng/api/stacks/AEKeyType.class` (default `getAmountPerOperation() = 1`); lang `gui.tooltips.ae2.{Read,Write,ReadWrite}`; pack `config/ae2/common.json` `tickRates` (`ImportBusMin` 5, `ImportBusMax` 40, `ExportBusMin` 5, `ExportBusMax` 60, `StorageBusMin` 5, `StorageBusMax` 60). The per-second and mB/t figures are the arithmetic marked **My inference**; [[Fluid Pipe]]'s 1,024,000 mB/op and 1-tick interval are from that note, not re-read here.

## Building one — step by step

1. **Write down the job and the device list.** Which devices are on the subnet, and does anything need to see the subnet's storage or push into it? Count the channel-using devices — 8 or fewer for an ad-hoc subnet.
2. **Lay a separate cable run for the subnet.** Pick a different cable colour from the main network's cable so the two never join if they pass next to each other. Never run subnet cable into a main-network cable or device: the join is the subnet.
3. **Place the gateway device(s).**
   - To **push from the main network into the subnet**: a **directional pattern provider** (certus quartz wrench on the face pointing at the interface) or a **flat pattern provider part** on the main network, facing an **unconfigured Interface** that sits on the subnet. (The flat interface part on the subnet cable facing the provider is the compact option.)
   - To **view or supply from the subnet's storage**: a **storage bus** on the main network facing that unconfigured interface. (Remember this is not an import event.)
   - To **have the subnet act as a pipe**: e.g. import bus → storage bus, or storage bus → export bus; the interface and bus special interactions above also let an interface push into / pull from subnet storage.
4. **Check the face connection rules.** For the provider, use a directional or flat variant. For the interface, use the flat part or keep the full interface touching only subnet cable. Keep the interface's stock slots **empty** for both special interactions.
5. **Power it.** Place a **quartz fiber** touching a cable/device of the main network on one side and the subnet's cable on the other (it transfers power without connecting the grids), or give the subnet its own energy acceptor. Confirm the subnet devices show as powered/active.
6. **Configure the subnet devices.** Filters on the storage buses / import buses; priority if two storages could take the same item. On the potion brewer this is where the face routing is decided — see [[Potion Brewer]].
7. **Verify channels and separation.** Use smart cables (or the pack's AE2 Network Analyzer) to check that the subnet is a separate grid and under its channel limit. If a main-network device unexpectedly sees the subnet's contents (or the reverse), a cable or a normal pattern provider / full interface face is joining the grids.

## Common mistakes

- **The two grids are joined without you noticing.** A normal (non-directional) pattern provider facing an interface, a full-block interface's other faces touching main-network cables, or two same-coloured cables meeting, all merge the grids. Use a directional/flat provider, a flat interface, and different cable colours.
- **Configuring the interface.** Putting items in the interface's stock slots turns off both special interactions: the pattern provider no longer bypasses it, and a storage bus sees only the interface's local slots.
- **A pattern provider cannot split one pattern.** If a machine needs the pattern's ingredients on different faces (or different inventories), put an interface + subnet storage buses in front of it — do not expect one provider facing one face to route them.
- **Putting a subnet import/export bus pair on its own.** Import bus → export bus with **no storage** on that subnet does nothing: there is nowhere to import to and nothing to export from. A pipe subnet pairs an import bus with a storage bus, or a storage bus with an export bus.
- **Two storage buses on one subnet.** Two storage buses — even one set Insert Only and one set Extract Only — only make both tanks part of the subnet's storage; nothing moves until an Import Bus, Export Bus or Interface drives the transfer. See [[#Pipe subnet throughput and storage bus access modes]].
- **An import bus and an export bus with the same item on one network loop.** The import bus puts what it pulls into the network's storage; the export bus takes from that same storage and pushes it into the inventory it faces. AE2 has no loop guard between the two (`ImportBusPart` imports into network storage, `ExportBusPart` exports from network storage), so with the same item in both filters the export bus sends back out what the import bus just collected and the item looks as if it was never imported. A common place to meet this is a [[Crafter|RFTools Utility Crafter]]: the spent infusion crystal pulled from the Crafter's output buffer is pushed straight back into its input buffer. Keep the recycled item out of the export bus filter, or keep the feed and the collection on different networks.
- **Forgetting the subnet's channel budget.** An ad-hoc subnet that grows past 8 channel-using devices shuts its devices down; add a controller or trim the device count.
- **Expecting a storage bus to feed a crafting CPU its result.** A storage bus only makes items visible; a crafting CPU needs the result inserted into the network. See below.

### The result must enter the network

AE2's autocrafting guide is explicit about processing patterns: *"The result of the craft is returned to the system somehow, be it by import bus, interface, or pushing the result back into a pattern provider. Note that an 'item entering system' event must occur, you can't just pipe the result into a chest with a storage bus on it."*

In the code, the crafting service mounts a storage provider at the highest priority that intercepts **insert** calls and forwards matching items to the waiting CPU (`CraftingServiceStorage` → `CraftingService.insertIntoCpus` → `CraftingCpuLogic.insert`). A storage bus's contents are only *visible* storage — they are never inserted — so they do not complete a waiting processing craft. Return outputs with an **import bus** (or an interface, or by pushing back into a pattern provider), not a storage bus.

> [!info] Sourced
> AE2 guide `ae2-mechanics/autocrafting.md` (step 4 and processing patterns). Source, branch `forge/1.20.1`: `appeng/me/service/helpers/CraftingServiceStorage.java` (`insert` → `craftingService.insertIntoCpus`), `appeng/me/service/CraftingService.java` (`insertIntoCpus`, `insert(what, amount, type)`), `appeng/crafting/execution/CraftingCpuLogic.java` (`job.waitingFor`, `insert`).

## Worked example — the potion brewer subnet

The [[Potion Brewer]] build uses a subnet for exactly the pattern-provider-to-multiple-faces case:

- **Main network:** Extended Pattern Provider (36 potion patterns) pushing into the subnet interface; an import bus on the brewer's output face; an export bus (or manual stack) of blaze powder on the blaze face.
- **Subnet (ad-hoc, 3 channels):** an unconfigured ME Interface, plus **two storage buses** — one on the brewer's brewing-input face (inverter + glass-bottle blacklist) and one on its bottle-input face. Both set **Report Inaccessible Items: Yes** so the Extended Pattern Provider's blocking mode can see ingredients waiting in the machine.
- **Power:** quartz fiber from the main network to the subnet; the brewer itself is powered by FE separately.

See [[Potion Brewer#The subnet and Extended Pattern Provider build]] for the full block-by-block layout, pattern order and pitfalls.

## Sources

| Source | Supports |
|---|---|
| `appliedenergistics2-forge-15.4.12.jar` (local 0.0.53.3 Prism instance) | In-game guide: `assets/ae2/ae2guide/ae2-mechanics/{subnetworks,channels,autocrafting}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,import_bus,export_bus,quartz_fiber,level_emitter}.md`, `example-setups/pipe-subnet.md`; classes `StorageBusPart`, `StorageBusMenu` (`rwMode`, `AccessRestriction`), `AccessRestriction`, `IOBusPart` (`getOperationsPerTick`, `getUpgradeSlots`), `ImportBusPart`, `StorageImportStrategy`, `AEFluidKeys`, `AEKeyType`; lang `gui.tooltips.ae2.{Read,Write,ReadWrite}` |
| AE2 source, branch `forge/1.20.1` (`github.com/AppliedEnergistics/Applied-Energistics-2`) | `PatternProviderLogic.java` (`getActiveSides`, `pushPattern`, blocking check), `PatternProviderTargetCache.java`, `InterfaceLogic.java` (`getInventory`, `getCapability`), `StorageBusPart.java`, `MEInventoryHandler.java`, `CraftingCpuLogic.java`, `CraftingServiceStorage.java`, `CraftingService.java` |
| `config/ae2/common.json` (local instance) | Pack channel mode `default`; `tickRates`: `ImportBusMin` 5, `ImportBusMax` 40, `ExportBusMin` 5, `ExportBusMax` 60, `StorageBusMin` 5, `StorageBusMax` 60 |

## Related

- [[Applied Energistics]] — the hub note for AE2 in this pack
- [[Extended Pattern Provider]] — the 36-slot pattern provider used on the main side of the potion-brewer subnet
- [[Potion Brewer]] — the worked example: a programmable potion brewer on a subnet
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
