---
type: mod
title: Applied Energistics
summary: "Applied Energistics 2 in Project Infinity: networks, channels, one-way power conversion, subnets, pattern providers and the Extended Pattern Provider, with links to the guides."
keywords:
  - applied energistics
  - applied energistics 2
  - ae2
  - me network
  - channels
  - subnet
  - subnetwork
  - pattern provider
  - extended pattern provider
  - extendedae
  - quartz fiber
  - storage bus
  - interface
  - autocrafting
  - energy acceptor
  - power conversion
  - applied flux
  - flux accessor
  - wireless crafting terminal
  - ae2wtlib
mod: Applied Energistics 2
mod_version: 15.4.12
mod_id: ae2
pack: Project Infinity 0.1
pack_version: 0.0.53.3
verified: 2026-12-25
tags:
  - mod/ae2
  - automation
  - guide
---

# Applied Energistics

> [!abstract] In one line
> Applied Energistics 2 in Project Infinity: networks, channels, one-way power conversion, subnets, pattern providers and the Extended Pattern Provider, with links to the guides.

Project Infinity 0.1 ships **Applied Energistics 2 (AE2) 15.4.12** (mod id `ae2`). This page is the hub for the AE2 notes in the vault: the network rules that matter when building automation, one-way power conversion, the [[Subnets|subnet guide]], the [[Extended Pattern Provider]] guide, the [[ME Drives and bulk storage]] guide, the [[Channels and large networks]] guide, the [[CrazyAE2Addons Wormhole]] guide, the [[Matter Fabrication Well]] queue guide, the [[Wireless Crafting Terminal]] guide, and the [[Potion Brewer]] build that uses both.

## On this page

- [[#At a glance]]
- [[#How an ME network fits together]]
- [[#Power conversion]]
- [[#Channels]]
- [[#Subnets]]
- [[#Pattern providers and the Extended Pattern Provider]]
- [[#A programmable potion brewer]]
- [[#ME Drives and bulk storage]]
- [[#Channels and large networks]]
- [[#CrazyAE2Addons Wormhole]]
- [[#NeoECOAE ECO Storage System]]
- [[#Tianshu Pattern Router]]
- [[#Matter Fabrication Well]]
- [[#Wireless Crafting Terminal]]
- [[#Sources]]
- [[#Related]]

## At a glance

| Fact | Value |
|---|---|
| Mod | Applied Energistics 2 **15.4.12**, mod id `ae2` (`appliedenergistics2-forge-15.4.12.jar`) |
| Pack channel mode | **`default`** — `config/ae2/common.json` sets `"channels": "default"` (standard capacities below) |
| Cable channels | **8** per normal cable (glass, covered, smart); **32** per dense cable; an ME P2P Tunnel and a Quantum Network Bridge also carry 32 |
| Ad-hoc network (no controller) | up to **8** channel-using devices; above that the channel-using devices shut down until a controller is added or devices are removed |
| Cable colour | stops cables connecting to each other; **not** a subnet and nothing to do with channels |
| Power | the ME network needs AE power; a subnet can be powered over a quartz fiber without joining the two networks |
| Power conversion | **one-way**: FE → AE (2 FE = 1 AE) via an Energy Acceptor or Controller; no AE → FE converter |
| Extended pattern provider | from **ExtendedAE 1.20-1.4.22-forge** (mod id `expatternprovider`), not from AE2 itself — see [[Extended Pattern Provider]] |
| Wireless Crafting Terminal | `ae2:wireless_crafting_terminal` (AE2 15.4.12) with the **AE2WTLib 15.3.3-forge** screen: **Trash** (27-slot delete screen) and **Wireless Terminal Settings** — see [[Wireless Crafting Terminal]] |

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `META-INF/mods.toml` (mod id `ae2`, version 15.4.12); in-game guide pages `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks,energy}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber,energy_acceptor}.md`, `example-setups/pipe-subnet.md`; `config/ae2/common.json` (`"channels": "default"`). `ExtendedAE-1.20-1.4.22-forge.jar` → `META-INF/mods.toml` (mod id `expatternprovider`, version `1.20-1.4.22-forge`). The channel numbers and the ad-hoc limit are from AE2's own Channels guide page in the jar; the one-way FE → AE rule is from AE2's Energy guide. AppliedFlux, MAE2 and Insane AE2 Addons details are in [[#Power conversion]].

## How an ME network fits together

- **Cables carry channels and network connections, not items.** A pattern provider cannot push into a cable because a cable has no inventory; it has to face a real inventory (a machine, barrel, or an interface on a subnet).
- **Devices** are the blocks and cable parts that use network storage or other network services (terminals, drives, interfaces, storage buses, import/export buses, pattern providers, and so on). Devices consume channels and need the network to be powered.
- **A controller is optional.** Without one the network is **ad-hoc**: every channel-using device takes one channel network-wide and the network supports **8** of them. A controller lets you route more channels through dense cables and regular cables, following the shortest path rules in the Channels guide (build networks tree-like: dense from the controller, regular out to clusters of 8 or fewer devices).
- **Power.** The network needs power, supplied by energy acceptors or a controller. A **quartz fiber** passes power between two separate networks without connecting them; it is how a subnet is normally powered.
- **Channel modes.** AE2 supports `default`, `x2`, `x3`, `x4` and `infinite` channel modes (`/ae2 channelmode <mode>` or the config). Project Infinity keeps `default`.

> [!info] Sourced
> AE2 in-game guide: `ae2-mechanics/channels.md` (channel capacity, ad-hoc networks, routing, design, channel modes), `items-blocks-machines/pattern_provider.md` ("cables are not item pipes… providers will not push into them"), `items-blocks-machines/quartz_fiber.md`. Pack mode: `config/ae2/common.json` (`"channels": "default"`).

## Power conversion

**AE2 only converts power into AE, not out of it.** AE2's own guide says Forge Energy / TechReborn Energy conversion is **one-way**, at **2 FE = 1 AE**, and is done by **Energy Acceptors** and **Controllers**; both are power sinks. There is no AE2 block that takes AE and produces FE, RF, EU or another power form.

| Device / system | What it actually does | AE → FE? |
|---|---|---|
| **Energy Acceptor** / **Controller** | Accepts FE and injects it into the network's AE pool (`funnelPowerIntoStorage` → `IEnergyService.injectPower`); cannot output FE | **No** — FE → AE only |
| **Energy P2P Tunnel** (`ae2:fe_p2p_tunnel`) | Teleports FE between linked P2P endpoints through the ME network; it needs FE at the input and charges the network a **2.5% AE tax** on throughput | **No** — transports FE |
| **MAE2 FE Multi P2P Tunnel** | Transports FE between linked tunnels, buffering and forwarding FE only | **No** — transports FE |
| **AppliedFlux** (`appflux`) | Treats FE as an ME storage key in **ME FE Storage Cells**. The **Flux Accessor** exposes FE to external cables and accepts FE back into ME storage; an **Induction Card** in an ME Interface or Pattern Provider lets it push stored FE to adjacent machines (or charge the player's inventory from a Portable FE Cell) | **No** — moves stored FE; never makes FE from AE |
| **Entropy Cradle** (Insane AE2 Addons) | Pulls AE from the network and stores it **internally** as FE at **1 AE → 2 FE** (600 million FE capacity, up to 10 million AE/t intake). The buffer is spent only by its redstone-triggered transmutation pulse; the block entity exposes no FE capability | **No** — internal buffer only, no output |
| **Portable Penrose Sphere** (Insane AE2 Addons) | Generates FE from injected Singularities / black-hole mass; its controller, frames and ports expose that FE | **No** — matter → FE, not AE → FE |

If you need FE, generate it with an FE generator (see [[Power Generation and Oil]]) and run FE machines directly, or route the FE through the ME network for storage with AppliedFlux. A **Flux Accessor** can take FE from a generator/cable into ME FE Storage Cells and give it back out; **Energy P2P** and **FE Multi P2P** can move FE between distant points; none of them converts AE into FE. The pack's `config/appflux-common.toml` sets `enable = false` and `enable_FE_pull = false`: `enable` is the optional Flux Accessor **FE → AE** network-charging mode, and `enable_FE_pull` lets an ME Import Bus pull FE into the network. Neither setting adds an AE → FE mode.

> [!info] Sourced
> `appliedenergistics2-forge-15.4.12.jar` → `assets/ae2/ae2guide/ae2-mechanics/energy.md` ("This conversion is one-way"; "2 FE = 1 AE"); `items-blocks-machines/{energy_acceptor,p2p_tunnels}.md`; `appeng/blockentity/networking/EnergyAcceptorBlockEntity.class` (`funnelPowerIntoStorage` calls `IEnergyService.injectPower`); `appeng/parts/p2p/FEP2PTunnelPart*.class` (`InputEnergyStorage.receiveEnergy` forwards FE to outputs and calls `deductEnergyCost`). `AppliedFlux-1.20-1.4.1-forge.jar` → `assets/appflux/lang/en_us.json`; `com/glodblock/github/appflux/common/caps/NetworkFEPower.class` (`receiveEnergy` / `extractEnergy` on the `FluxKey` FE key); `common/tileentities/TileFluxAccessor.class` (`distribute` extracts `FluxKey` FE to adjacent FE storage); `common/me/energy/EnergyHandler.class` (`chargeNetwork` is FE → AE); `mixins/{MixinInterfaceLogic,MixinPatternProviderLogic}.class` (Induction Card gate); `common/items/ItemPortableFECell.class`. `config/appflux-common.toml` (`io_limit = 0`, `enable = false`, `enable_FE_pull = false`). `mae2-2.1.0.jar` → `assets/mae2/lang/en_us.json` and `stone/mae2/parts/p2p/multi/FEMultiP2PTunnel*.class`. `insaneae2addons-3.2.5.jar` → `assets/insaneae2addons/ae2guide/insaneguide/{entropy_cradle,penrose_sphere}.md` ("1 AE to 2 FE"; 600 million FE; 10 million AE/t; FE from Singularities); `net/oktawia/insaneae2addons/entities/cradle/EntropyCradleControllerBE.class` (`chargeFromNetwork` extracts AE and adds `ceil(AE × 2)` to its internal `storedEnergy`; no FE capability); `config/insaneae2addons-common.toml` (`[features.entropyCradle] capacity = 600000000`, `chargingSpeed = 10000000`; `[features.penroseSphere] feOutputEnabled = true`).

## Channels

The short version (full detail in AE2's Channels guide, inside the jar):

| Setup | Channel capacity |
|---|---|
| Normal cable (glass, covered, smart) | **8** |
| Dense cable (dense, dense smart) | **32** |
| ME P2P Tunnel, Quantum Network Bridge | **32** |
| Ad-hoc network (no controller) | **8** channel-using devices total |
| Dense cable is the only regular cable that carries 32 | — |

- Channels route by shortest path: through adjacent machines to the nearest normal cable, then to the nearest dense cable, then to the controller. Ambiguous paths and loops can starve devices even when total cable capacity looks sufficient — keep networks tree-like and use coloured cables, cable anchors and tunnels to steer routes.
- **Smart cables** show channel paths and usage; on an ad-hoc network they show the number of channels used network-wide instead of only through that cable.
- **Level emitters** do not need a channel (see the Storage Bus / Level Emitter pages in the AE2 guide).

> [!info] Sourced
> `assets/ae2/ae2guide/ae2-mechanics/channels.md` (capacities, routing, ad-hoc limit, smart cable behaviour, level emitters in `items-blocks-machines/level_emitter.md`).

## Subnets

A **subnet** is a second ME network that supports the main network or does one small job. Typical uses are to limit which devices can see which storage (an item/fluid "pipe" subnet) or to save channels on the main network by letting one pattern provider feed several machines through one channel. Subnets are usually ad-hoc (8 devices or fewer) and are powered through a quartz fiber.

The full guide — what counts as a subnet, the devices that keep two networks apart, the two special interface interactions, how to build one step by step, and the common ways people accidentally join the networks — is on **[[Subnets]]**.

## Pattern providers and the Extended Pattern Provider

A **pattern provider** is how an autocrafting system reaches the world: it holds encoded patterns and when the matching craft runs it pushes the pattern's ingredients to an adjacent inventory. It never holds the ingredients itself — they come straight from the crafting CPU — so you cannot pipe items out of it; you push to another inventory first.

AE2's own **Extended Pattern Provider** (from ExtendedAE, mod id `expatternprovider`) is the same device with **36 pattern slots** instead of 9. It uses the same pattern-provider logic (blocking mode, lock crafting, priority, directional/flat variants). Its guide page, settings and the way it behaves with a subnet interface are on **[[Extended Pattern Provider]]**.

## A programmable potion brewer

The worked example that uses all of the above is Industrial Foregoing's **Potion Brewer** automated with an Extended Pattern Provider on a subnet:

- the brewer's six brewing slots are applied strictly left to right, so the ingredient order in the pattern matters;
- one Extended Pattern Provider holds all the potion patterns on the main network;
- it pushes each pattern into an unconfigured **Interface** on a small subnet, and two filtered **Storage Buses** on the subnet route the ingredients to the brewer's brewing-input face and bottle-input face;
- an **Import Bus** on the main network watches the brewer's output face and pulls finished potions into the ME system (which is what tells the crafting CPU the craft is done).

Step-by-step build, pattern recipes, the exact filters and the pitfalls are on **[[Potion Brewer]]**.

## ME Drives and bulk storage

**ME Extended Drives** are ExtendedAE's 20-slot version of the ME Drive (`expatternprovider:ex_drive`). A placed ME Drive can be upgraded in place with a **Drive Upgrade** (sneak + right-click; the cells and settings are kept). Cells move in and out of either drive through the same item-handler capability, so hoppers and Storage Buses work the same — the extended drive just has 20 slots instead of 10. Of the pack's two bulk cells, **MEGA Bulk Item Storage Cell** must be partitioned before it accepts anything, while the **Universal Bulk Storage Cell** locks onto the first key inserted. The full guide, the unique-item counts and the 4,752-drive arithmetic (including idle drain) are on **[[ME Drives and bulk storage]]**.

## Channels and large networks

The single-network side of channels: 4,752 ME Drives take **4,752 channels** (1 each), so at the pack's **default** channel mode you need **149 dense-cable links** (32 channels each; 149 × 32 = 4,768) and a controller with enough exposed faces — **32 channels per face**. P2P tunnels are a transport/compression tool (32 channels per tunnel, 1 channel at each end, no nesting), not the only option: a large controller + dense-cable tree needs no P2P and no subnet; **Wireless Transceiver / Labeled Wireless Transceiver** (ExtendedAE Plus) give 32-channel wireless dense links; **ME Wireless Connector/Hub** (ExtendedAE) and the **Quantum Network Bridge** carry 32 channels over distance; **Channel Card** makes interfaces, buses and pattern providers wireless; and NeoECOAE's **ECO Storage System** multiblock costs just **1 channel** for the whole multiblock. Subnets are optional — they restrict which devices see which storage or save channels, but are not required. For maximising controller faces per cable: each face needs its own dense-capacity connection; an ME P2P tunnel is the only part with a 32-channel outer node against the controller face and a 1-channel main node on the cable, so 8 P2P inputs on one normal cable harvest 8 faces × 32 = 256 channels — see [[Channels and large networks#Controller faces and P2P]]. The arithmetic, the worked controller example and the caveats are on **[[Channels and large networks]]**.

## CrazyAE2Addons Wormhole

**Crazy AE2 Addons' Wormhole** (`crazyae2addons:wormhole`) is a universal P2P tunnel: it proxies the block in front of one side (items, fluids, FE, EU and other Forge capabilities) to its paired sides, merges multiple outputs, opens remote GUIs and teleports you with an Ender Pearl. Pairing is still Memory Card-based (right-click the input, then every output with the same card; normal P2P cards are refused), it needs 1 channel and 2.0/t, and channel-wise it has the same 32-channel outer node / 1-channel main node split as an ME P2P tunnel (nested P2P off by default). It is in the pack, enabled in config, and its Recipe Fabricator recipe is intact. Full guide: **[[CrazyAE2Addons Wormhole]]**.

## NeoECOAE ECO Storage System

The **ECO Storage System** is Neo ECO AE Extension's scalable storage multiblock; the **L9** tier uses `neoecoae:storage_system_l9` ("ECO - L9 Extensible Storage Subsystem Controller") and supports **256 MiB cells** with **1,000,000,000 AE** L9 Energy Cells. Build it from Storage Casing, ECO Drives (one cell each), matching Energy Cells, Heat Sinks and a Storage Interface; it exposes its contents to the ME network and the whole multiblock is **1 channel** (NeoECOAE blocks use `MULTIBLOCK` + `REQUIRE_CHANNEL`). L9 hosts can also migrate to the infinite storage domain with 12 eligible L9 matrices and 64 Infinite Storage Components. Full guide: **[[NeoECOAE ECO Storage System]]**.

## Tianshu Pattern Router

**Tianshu** is the **Tianshu Pattern Router** (`aeallpattern:tianshu_pattern_selector`) from **AE All Pattern** (`aeallpattern` 0.2.8-beta.1): a block on the ME network that chooses between competing patterns/routes for the same item. It is not a crafting CPU, Pattern Provider or machine; keep your ordinary AE2 crafting setup. Right-click it to edit the network's default **Tianshu route preferences**; the crafting confirmation screen offers temporary preferences for the current order (controls require an online Router on the network). Full guide: **[[Tianshu Pattern Router]]**.

## Matter Fabrication Well

The **Matter Fabrication Well** is the multiblock from **OmniSequence: Transfinite** (`molecularmanipulator` 2.1.2-forge). Its **Fabrication Pattern Assembly** adds ME autocrafting on top of the well; each assembly buffers accepted work in an internal queue. There is **no itemised queue window**: the assembly's **Patterns** tab shows only **Queued batches: N**, and its **Inputs** and **Outputs** tabs list the aggregate buffered materials. The controller shows status, power and progress only. Full guide: **[[Matter Fabrication Well]]**.

## Wireless Crafting Terminal

The **Wireless Crafting Terminal** (`ae2:wireless_crafting_terminal`) is AE2's portable Crafting Terminal. The item and its two recipes come from AE2; the screen in Project Infinity — including its **Trash** button (a 27-slot delete screen whose contents vanish when it closes) and its **Wireless Terminal Settings** button (Enable Pick Block, Craft if Missing, Restock, Magnet, Pickup to ME System) — comes from **AE2WTLib 15.3.3-forge** (`ae2wtlib`). The full guide, including the Magnet Card, its filters and the terminal's two upgrade slots, is on **[[Wireless Crafting Terminal]]**.

## Sources

| Source | Supports |
|---|---|
| `appliedenergistics2-forge-15.4.12.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml`; in-game guide `assets/ae2/ae2guide/ae2-mechanics/{channels,subnetworks,autocrafting,energy}.md`, `items-blocks-machines/{pattern_provider,interface,storage_bus,quartz_fiber,level_emitter,energy_acceptor,p2p_tunnels}.md`, `example-setups/pipe-subnet.md`; `EnergyAcceptorBlockEntity` (`injectPower` only) and `FEP2PTunnelPart*` (FE forwarding + AE cost) |
| `ae2wtlib-15.3.3-forge.jar` (local 0.0.53.3 Prism instance) | `META-INF/mods.toml` (mod id `ae2wtlib`, version `15.3.3-forge`, display "AE2WTLib"); screen JSON `assets/ae2/screens/wtlib/{wireless_crafting_terminal,trash,wireless_terminal_settings,magnet}.json`; `assets/ae2wtlib/lang/en_us.json`; `de/mari_023/ae2wtlib/wct/*` and `.../magnet_card/*` classes; recipes `data/ae2wtlib/recipes/{magnet_card,quantum_bridge_card}.json`; AE2WTLib source tag `15.3.3-forge` — see [[Wireless Crafting Terminal]] |
| `config/ae2/common.json` (local instance) | `"channels": "default"` |
| `ExtendedAE-1.20-1.4.22-forge.jar` (local instance) | `META-INF/mods.toml`, mod id `expatternprovider`, version `1.20-1.4.22-forge` |
| `AppliedFlux-1.20-1.4.1-forge.jar` (local instance) | `assets/appflux/lang/en_us.json`; `NetworkFEPower` (FE key insert/extract), `TileFluxAccessor` (outputs stored FE), `EnergyHandler` (`chargeNetwork` is FE → AE), `MixinInterfaceLogic` / `MixinPatternProviderLogic` (Induction Card), `ItemPortableFECell`; `config/appflux-common.toml` (`enable = false`, `enable_FE_pull = false`) |
| `mae2-2.1.0.jar` (local instance) | `assets/mae2/lang/en_us.json`; `FEMultiP2PTunnel` handlers (FE transport only) |
| `insaneae2addons-3.2.5.jar` (local instance) | guides `entropy_cradle.md`, `penrose_sphere.md`; `EntropyCradleControllerBE.chargeFromNetwork` (AE → internal FE buffer; no FE capability); `config/insaneae2addons-common.toml` (`entropyCradle`, `penroseSphere.feOutputEnabled`) |
| `omnisequence-transfinite-2.1.2-forge.jar` (local instance) | `META-INF/mods.toml` (mod id `molecularmanipulator`, version `2.1.2-forge`); guide `assets/molecularmanipulator/ae2guide/items-blocks-machines/matter_fabrication_pattern_assembly.md`; `MatterFabricationPatternAssemblyScreen`, `MatterFabricationPatternAssemblyMenu`, `MatterPatternBufferMenuState`, `MatterPatternBuffer` — queued-batch count only, no per-batch queue list |
| AE2 source, branch `forge/1.20.1` (`github.com/AppliedEnergistics/Applied-Energistics-2`) | `PatternProviderLogic`, `PatternProviderTargetCache`, `AEProcessingPattern`, `InterfaceLogic`, `StorageBusPart`, `MEInventoryHandler`, `CraftingCpuLogic`, `CraftingServiceStorage` — read to check push order, interface storage exposure, blocking and crafting-output handling |

## Related

- [[Subnets]] — how to build and power an AE2 subnet
- [[Extended Pattern Provider]] — how to use the 36-slot Extended Pattern Provider
- [[ME Drives and bulk storage]] — ME Extended Drives, storage buses on drives, bulk storage cells and unique-item counts
- [[Channels and large networks]] — 4,752-drive channel arithmetic, controller/dense-cable sizing, P2P limits, wireless options and subnets
- [[CrazyAE2Addons Wormhole]] — universal P2P tunnel: capability proxy, merged outputs, remote interaction, teleport and channels
- [[NeoECOAE ECO Storage System]] — L4/L6/L9 storage multiblock, 256 MiB cells, 1B AE energy cells and 1-channel multiblock storage
- [[Tianshu Pattern Router]] — AE All Pattern's route-preference block for competing crafting patterns
- [[Matter Fabrication Well]] — OmniSequence: Transfinite's fabrication multiblock and what its assembly queue shows
- [[Wireless Crafting Terminal]] — the WCT: its Trash screen, Wireless Terminal Settings, Magnet Card and filters
- [[Potion Brewer]] — Industrial Foregoing's Potion Brewer and the subnet + Extended Pattern Provider build
- [[Power Generation and Oil]] — FE generators in the pack (the ME network stores FE but does not generate it)
- [[Index for agents]] — where answers live in the vault
- [[Sources]] — every source used in the vault
- [[Home]] — the vault index and house style

Back to [[Home]].
