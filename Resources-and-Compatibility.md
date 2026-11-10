# Resources and Compatibility

Pipster does not need any other content mod. It connects to other mods only through the
standard transfer interfaces of each loader. Any block that offers these interfaces on a side
can be connected to a matching pipe.

## Interfaces Pipster uses

| Resource | Fabric | NeoForge |
|---|---|---|
| Items | Fabric Transfer API | NeoForge item capability |
| Fluids | Fabric Transfer API | NeoForge fluid capability |
| Energy | Team Reborn Energy (included in Pipster) | NeoForge energy capability |
| Gas | Pipster gas API | Pipster gas API; Mekanism chemicals (1.21.1, since 1.1.0) |

Most technology mods offer these interfaces. Mod developers find the exact interface names per
version on the [API page](For-Mod-Developers).

Units:

* Items: count. Item components (enchantments, names, custom data) are always kept.
* Fluids: stored exactly (81,000 units per bucket, the Fabric droplet). NeoForge fluid handlers
  work in millibuckets; Pipster never loses fractions, it keeps them until they add up.
* Energy: 1 E = 1 FE = 1 Team Reborn Energy unit. That is a balance decision, not a physical
  conversion.

## Gas

Minecraft has no built-in gas, and there is no common gas interface on both loaders. Pipster
therefore supports gas in two ways:

1. **The Pipster gas API** (`pipster:gas`): mods can register gases and offer a gas handler.
   See [For Mod Developers](For-Mod-Developers).
2. **Gaseous fluids** (`pipster:fluid_gas`): any fluid listed in the fluid tag
   `#pipster:gaseous` travels in **gas pipes** instead of fluid pipes. The tag is empty by
   default; add fluids with a datapack.

A gas pipe network carries only one of these kinds at a time. Pipster never converts between
them.

### Mekanism

Since 1.1.0, **Mekanism chemicals travel through gas pipes** on NeoForge 1.21.1 with Mekanism 10.7 (the only
Minecraft version with a Mekanism release). Hydrogen, oxygen, steam, sodium, coolants, fuels and nuclear waste
move between Mekanism blocks like any other gas, with the usual budgets and filters. A gas network carries one domain
at a time, so Mekanism chemicals and Pipster gases do not mix in one network, and Pipster never converts between
chemicals and fluids.

* **Radioactive chemicals** (for example polonium, spent nuclear waste): when a gas pipe is broken, they are released
  the way Mekanism releases them from its own blocks (radiation), and **never** travel in the dropped item. Other
  buffered chemicals stay in the item as usual.
* Without Mekanism, buffered chemicals stay in the pipe as locked entries and are kept unchanged.
* Mekanism items, fluids and energy use the normal interfaces above (2.5 J = 1 FE in Mekanism's own conversion).

## Built-in integrations

Pipster contains optional support for the following mods. **None of them is required.** If a mod
is not installed, Pipster behaves exactly as without the integration. Which Minecraft versions
have which integration is listed under [Supported Versions](Supported-Versions#integrations).

### Jade

Looking at a pipe shows the port of the side you look at: side, mode and status (for example
"West: Extract · Active"). Looking at the pipe centre lists all its ports. A tesseract shows its
sides and the bound channel per resource type. **Channel names are only shown to players who
have access** to the channel; others see "channel without access". The server decides what is
sent.

### CC: Tweaked

Place a computer (or a wired modem) next to a pipe or tesseract and use
`peripheral.find("pipster")`. Computers can always **read**: network size, ports with mode,
status, priority and buffered resources, tesseract sides. To let a computer **control** a port,
set the port's redstone button to **Comp.** (computer). Only then may the computer switch the
port on and off (`setPortEnabled`) or change its mode (`setPortMode`); the port shows "Switched
off by a computer" while it is off. Channel names are never available to computers, and computers
cannot pick channels. The redstone option "Comp." only appears when CC: Tweaked is installed.
All methods: [API for mod developers](https://github.com/CptGummiball/Pipster/blob/main/api/README.md#cc-tweaked).

### Claims: Open Parties and Claims, FTB Chunks

Pipes remember who placed them. A port does not take from or put into a block that a claim
protects against that player:

* **Open Parties and Claims:** the same rule OPAC uses for pistons and hoppers. A pipe outside a
  claim (or in another claim) cannot reach into it, unless OPAC allows it (same party, allies,
  claim settings).
* **FTB Chunks:** a pipe can reach into a claimed chunk only if its owner is a member or ally of
  the claiming team.

Such a port moves nothing and shows "Protected by a claim". Pipes of different players also do
not join across such a claim border. Claims are re-checked every 30 seconds, so a claim made later
also stops existing pipes.

### Teams: FTB Teams, Open Parties and Claims parties

Players in one FTB Teams team or one OPAC party **share ownership**:

* a teammate counts as owner of your tesseract channels (see, use, rename, invite, delete),
* may configure your tesseracts like the player who placed them,
* and your pipes and theirs are not separated by claims.

This works for everything placed before someone joined, too: joining takes effect within a few
seconds (pipes within 30 seconds). Leaving the team takes the rights away the same way; a
tesseract bound by someone who left goes offline.

### Permissions

Two permission nodes:

| Node | Allows |
|---|---|
| `pipster.admin` | see and edit other players' private tesseract channels |
| `pipster.command` | the `/pipster` command |

With a permission mod (for example LuckPerms; on Fabric through fabric-permissions-api, on
NeoForge through NeoForge's permission system) these can be given to any player. **Without a
permission mod, or if a node is not set, operators (permission level 2) have these rights**,
exactly as before.

### Wrench tag

The Conduit Wrench is in the item tag `c:tools/wrench`, so other mods can recognise it as a
wrench. Pipster's own actions still need the Conduit Wrench.



## What can go wrong with other mods

* **Fabric energy.** Since 1.1.0, Extract and Both ports actively pull energy, like on NeoForge (config
  `fabricEnergyPull`). Generators that push to the wrong side or not at all (several Oritech generators, for
  example) work this way. An Extract port next to a battery drains it, as it always did on NeoForge.
* **Blocks that push but have no storage** (AE2 Export Bus, Create funnels, Oritech item and fluid pipes): set the
  pipe side to **Accept**, see [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#accept-port-new-in-110).
* **Partner blocks that do not undo a cancelled transfer** are detected and quarantined until the port is
  reconfigured, so they cannot duplicate or lose anything through Pipster.
* **Quarantine.** If a block reports impossible numbers (for example, it claims to accept more
  than it was offered or hands out a different item than requested), Pipster pauses that
  connection for a while (default one minute) and shows "Quarantined: faulty foreign handler".
  Pipster still keeps every resource it already holds.
* **Quantity rules** need blocks that report their contents reliably. Otherwise the rule
  blocks, see [Filter and Rule Cards](Filter-and-Rule-Cards).
* **Crashes and exactly-once.** A transfer is either completed or rolled back within a tick.
  But Minecraft saves chunks separately, so if the server process is killed mid-tick (power loss,
  task manager), items that were moving between two machines at that moment can be lost or
  duplicated. That is a Minecraft limitation and applies to any transport mod. Normal saving,
  stopping and chunk unloading are handled correctly.

* **Cauldrons and other "whole portion" containers.** A cauldron only gives out whole levels (a
  third of a bucket or more). Copper (100 mB/t) and Reinforced (400 mB/t) fluid pipes can never
  move such a portion in one tick, so nothing moves and the port says "Source only gives larger
  portions: use a higher pipe tier". Use Precision pipes or better. Tanks of other mods work with
  every tier.

### Notes for specific mods

* **Create:** Create fluid pipes push into Pipster (Extract port), but Pipster cannot push into a Create pipe; put a
  Create tank in between. The Mechanical Arm can target item pipe sides (NeoForge 1.21.1).
* **Oritech:** Oritech item and fluid pipes are their own network; connect them to Pipster with an accept port.
* **AE2:** Pattern Provider blocking mode does not see through Pipster pipes. Extract ports at drives pull cells out
  (Pipster shows a warning).
* **Sophisticated Storage:** fluid and energy upgrades only work with Sophisticated Storage versions that offer them.
  The unofficial Fabric port can lose items in a controller network when it is almost full (a problem of that port).
* **Solar panels** of Energized Power and Powah! only give energy downwards.
* **Powah!:** reactor parts are in `#pipster:energy_no_insert`, so ports never push energy back into the reactor.
* **Immersive Machinery:** has only vehicles, no blocks with storage; use a hopper or chest as a bridge.

## Tested

Automated tests use vanilla blocks (chests, cauldrons) and Pipster's own test blocks for energy and gas, and they
run again with each supported integration mod installed. Since 1.1.0 they also run with real partner mods and send
items, fluids and energy **through their blocks and back**, checking that nothing is lost or created.

The table shows the runs with the **1.3.0** files (release check 2026-11-08; same result as 1.2.0 on these five
Minecraft versions).

| Mod | Where (runs) | Blocks in the round trips |
|---|---|---|
| Storage Drawers | 1.21.1, 1.21.11, 26.1.2, 26.2, 26.3 – both loaders | drawers, compacting drawers |
| Sophisticated Storage | NeoForge on the same versions; Fabric 1.21.1 (unofficial port) | barrel |
| Energized Power | as Storage Drawers | battery box, fluid tank |
| Oritech | 1.21.1 both loaders; NeoForge 26.1.2 (beta) | energy storage, tank |
| Powah! | NeoForge 1.21.1, 26.1.2 (alpha) | energy cell |
| Mekanism | NeoForge 1.21.1 | energy cube, fluid tank, chemical tanks |
| Create | NeoForge 1.21.1 | fluid tank, Mechanical Arm |
| AE2 (+ Applied Mekanistics), Immersive Machinery | see [Supported Versions](Supported-Versions) | start and run together |

Pipster 1.2.0 and older were also played by hand with these mods. That is not a promise that every block of every mod works; if you
find one that does not, please report it on the issue tracker.
