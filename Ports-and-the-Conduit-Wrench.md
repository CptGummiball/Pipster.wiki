# Ports and the Conduit Wrench

A **port** is the place where a pipe touches a block that can take or give resources. Ports
appear on their own when you place a pipe next to such a block; you recognise them by the flange
with four bolts. All settings and cards belong to the port, not to a separate filter block.

## The Conduit Wrench

| Action | Effect |
|---|---|
| Right-click a port | open the port screen |
| Sneak + right-click an arm | disconnect exactly that arm (also splits networks) |
| Sneak + right-click the centre on the side of a disconnected arm | connect it again; this works from either of the two pipes |
| Sneak + right-click the pipe centre (anywhere else) | dismantle the pipe |
| Sneak + right-click air | switch to the next of 3 copy profiles |

The action bar confirms "Arm disconnected" or "Arm connected".

You need build permission at that spot. The server checks distance and permission for every
action.

## Port settings

### Mode

Directions are always seen **from the network**.

| Mode | Meaning |
|---|---|
| Insert | network → block (default for new ports) |
| Extract | block → network |
| Both | both directions |
| Off | port disabled |
| Accept | only on a side whose neighbour has **no storage of its own** (see below) |

New energy ports next to a block that only gives (a generator, the front of a
[pulse amplifier](Overcharge-Pulse-Amplifier)) start in **Extract**. On NeoForge 1.21.9 and later this is only known
for Pipster's own blocks. Saved ports never change their mode.

Energy on Fabric: Extract and Both ports **actively pull** energy, like on NeoForge (since 1.1.0; config
`fabricEnergyPull`). They also accept what a generator pushes in. Before 1.1.0 they only accepted pushes.

### Accept port (new in 1.1.0)

Some blocks push items or fluids out but offer no storage of their own, for example the AE2 Export Bus, Create
funnels or Oritech item and fluid pipes. Normally no port appears next to them. Right-click such a side with the
Conduit Wrench: the port screen offers only **Off** and **Accept**. In Accept the port takes what the block pushes in
and **never pulls**; budgets, filter card, priority, redstone and claims work as on any port. If the block later
offers a storage after all, the side becomes a normal port with all four modes.

### Redstone

* **RS: any**: ignore redstone
* **RS: on**: work only with a redstone signal
* **RS: off**: work only without a redstone signal
* **Comp.** (only with CC: Tweaked installed): a computer switches the port on and off, redstone
  is ignored. See [Resources and Compatibility](Resources-and-Compatibility#cc-tweaked).

### Priority

From −99 to 99 (Shift: steps of 10). Targets with higher priority are served first. Lower
priorities only get resources when all higher ones accept nothing right now.

### Distribution

How a source port picks among targets with the same priority:

* **Rotate** (round robin, default): take turns
* **Nearest**: the closest target first
* **Sticky**: keep one target until it is full, gone or filtered out

### Rate limit and energy reserve (Rule Card)

With a [Rule Card](Filter-and-Rule-Cards#rule-card) in the port:

* **Port limit**: maximum amount per tick for this port (Shift: ×10 steps). It can only lower
  the tier's rate, never raise it.
* **Reserve** (energy): amount of energy that always stays in the source.

## The status line

The port screen shows why a port is or is not moving anything. Since 1.3.0 the status line updates
while the screen is open (before, only when the screen was opened or a card changed). Examples:

| Status | Meaning |
|---|---|
| Active | resources are moving |
| Idle | nothing to do |
| Source empty / Targets full / No targets | what it says |
| Filter blocks | a filter rejects everything currently available |
| Redstone blocks | the redstone setting stops the port |
| Budget exhausted | the segment or port budget is used up this tick |
| Network rebuilding | the network changed and is recalculated in bounded steps |
| Deferred (server work limit) | the server-wide work limit for this tick is reached; it continues next tick |
| Quarantined: faulty foreign handler | a block from another mod reported impossible numbers and is paused for a while |
| Quantity rule unavailable for this machine | the block does not report its contents reliably, so the quantity rule is blocked |
| Source only gives larger portions: use a higher pipe tier | the block (for example a cauldron) only hands out portions larger than this pipe moves per tick |
| Protected by a claim | the block is in a claim that protects it against the owner of this pipe |
| Switched off by a computer | redstone mode "Comp." and the computer has switched the port off |
| Accepts pushes only | an accept port (see above) |
| Machine only gives: set this port to Extract | an Insert port next to a block that only gives energy |
| Extract pulls storage media out of this block | an Extract port at a drive (blocks in the tag `pipster:extract_warning`, e.g. ME Drive, ME Chest, QIO Drive Array) |

**Quarantined** also covers blocks of other mods that do not undo a cancelled transfer correctly (Pipster checks
the source afterwards). Such a port stays paused until you change its settings, so nothing can be duplicated or lost.

## Copy and paste

The port screen has **Copy** and **Paste** buttons. They store the port settings (mode, redstone,
priority, distribution, limits, filter rules) in the wrench's active profile. The wrench holds
3 profiles.

* **Cards are never copied.** Paste applies the settings; if the target port has no card or a
  weaker card, the extra rules are kept but shown as inactive.
* A profile only pastes onto ports of the same transport kind.

## Other players

In multiplayer every change is checked on the server. If two players edit the same port, the
second screen notices the newer settings and refreshes ("Settings changed elsewhere").
