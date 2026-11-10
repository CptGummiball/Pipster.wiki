# Pipes and Tiers

## The four kinds

| Kind | Moves | Connects to |
|---|---|---|
| Item Pipe | items (with all their components, e.g. enchantments, names) | inventories |
| Fluid Pipe | fluids | fluid tanks and other fluid containers |
| Gas Pipe | gases (see [Resources and Compatibility](Resources-and-Compatibility)) | gas handlers |
| Energy Cable | energy (E = FE = Team Reborn Energy units) | energy storages |

A pipe position holds exactly one kind. Pipes of the same kind connect regardless of tier;
different kinds never connect. The pipe is not a tank you can fill from outside.

## How to recognise a pipe (new look in 1.3.0)

**The tube shows the kind, the node and the flange show the tier.**

| Kind | Tube |
|---|---|
| Item Pipe | square copper tube |
| Fluid Pipe | round iron-grey tube |
| Gas Pipe | round petrol (dark teal) tube |
| Energy Cable | narrower square anthracite cable with fine insulation rings |

* The **node** is the chamfered cube in the middle of every pipe. Its colour is the tier (see the
  table below).
* Where a pipe meets a machine, it ends in a **flange with four bolts** in the tier colour. That is
  the port.
* Between two pipes there is a slim **coupling**.
* An open side shows only the node.
* All pipes and cables are narrow shapes, never full blocks. The hitbox follows the pipe.

The new look changes nothing else: throughput, tiers, recipes and behaviour are the same as in 1.2.0.

## Tiers

| Tier | Node and flange | Items/t | Fluid mB/t | Gas units/t | Energy E/t | Item batch |
|---|---|---:|---:|---:|---:|---:|
| T1 Copper | copper | 2 | 100 | 100 | 1,000 | 8 |
| T2 Reinforced | gold | 8 | 400 | 400 | 8,000 | 32 |
| T3 Precision | emerald green | 32 | 1,600 | 1,600 | 64,000 | 64 |
| T4 Resonant | lapis blue | 128 | 6,400 | 6,400 | 512,000 | 256 |
| T5 Quantum | amethyst purple | 512 | 25,600 | 25,600 | 4,096,000 | 1,024 |
| T6 Singularity (energy only) | redstone red | – | – | – | 32,768,000 | – |
| Supercalifragilisticexpialidocious Energy Cable (creative only) | magenta, white bolts | – | – | – | 1,000,000,000,000 | – |

The rates are balance values, not measurements.

### Energy cables above Quantum (1.2.0)

* **Singularity Energy Cable (T6):** eight times the Quantum cable. It exists only as an energy
  cable; there are no item, fluid or gas pipes of this tier. Upgrade Quantum Energy Cables with a
  Singularity Upgrade Bolt or by crafting (see [Recipes](Recipes)).
* **Supercalifragilisticexpialidocious Energy Cable:** for creative mode only. It has no recipe and
  no upgrade path and drops nothing when broken, so it never reaches survival play. Energy buffered
  in it is lost when it is broken.
  * Its rate is finite on purpose (10^12 E/t), so nothing can overflow.
  * It follows the same budget rules as every other cable: a thinner cable between two of these
    keeps its own limit.
  * Machines of other mods still decide how much they accept. NeoForge energy storage takes at
    most about 2.1 billion FE per call.

### How throughput works

* Every **pipe segment** has one budget per tick. All transfers through that segment share it,
  in both directions.
* Every **port** also has a budget of its own tier.
* So one Copper segment limits a path even if both ends are Quantum ports. Parallel paths can
  add up throughput, but a single port never goes above its own budget.
* Items can save up unused port throughput for up to 4 ticks to move in batches ("Item batch").
  Normal stack sizes still apply, and batches never exceed the current segment budget.
* Some blocks only give out whole portions, for example a cauldron (a third of a bucket per
  level). If a portion is larger than the pipe moves per tick, nothing moves and the port says
  "Source only gives larger portions". For cauldrons use Precision fluid pipes or better.
* Gas values are in the unit the gas declares (see
  [Resources and Compatibility](Resources-and-Compatibility)); they are not converted.

### Mixing tiers

You can mix tiers in one network. Each segment is limited by its own tier; the colour of its node
shows which tier it is. Hover over a pipe item to see its throughput.

## Upgrading

There are two ways to upgrade.

**In place, with a bolt.** Right-click a pipe with the matching upgrade bolt:

| Bolt | Upgrades |
|---|---|
| Reinforcement Upgrade Bolt | T1 → T2 |
| Precision Upgrade Bolt | T2 → T3 |
| Resonance Upgrade Bolt | T3 → T4 |
| Quantum Upgrade Bolt | T4 → T5 |
| Singularity Upgrade Bolt | T5 → T6 (energy cables only) |

The pipe keeps its connections, port settings, cards and buffered content.

**By crafting.** 8 pipes of one tier around the next tier's core item give 8 pipes of the next
tier (see [Recipes](Recipes)). Pipes that still carry buffered content or block data do **not**
fit into these recipes, so crafting never deletes resources.

## Breaking pipes

* Break a pipe normally, or sneak + right-click its centre with the Conduit Wrench (see
  [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench)).
* Filter and rule cards in its ports drop as items.
* Buffered resources stay inside the dropped pipe item and come out again when you place it.
