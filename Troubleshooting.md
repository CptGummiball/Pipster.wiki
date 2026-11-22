# Troubleshooting

<!-- Generated from docs/guide/en_us/troubleshooting/ by tools/assetgen/guide.py --wiki (Pipster 1.5.0): edit the guide source, not this page. -->

**Why does my pipe move nothing?**

Go through the steps in this order and stop at the first one that fits. At every step, look at the **status line**
of the port that should take something out of its block: sneak + right-click the port with the
[Conduit Wrench](Ports-and-the-Conduit-Wrench#the-conduit-wrench). The texts in quotes below are what the status line shows.

> [!TIP] Test run
> Click the status line. The port plays its next transfer through without moving anything and lists what the block
> holds, what the filter lets out, every target with what it would take, the slowest pipe and why nothing would move.
> See [The status line](Ports-and-the-Conduit-Wrench#the-status-line).

![The test run beside the port screen](images/troubleshooting-dry-run.jpg)

## 1. Does a port take something out?

A new port starts in **Insert** (network → block). Something only moves when a port in **Extract** or **Both** takes
it out of a block and another port of the same network in **Insert** or **Both** puts it in.

- "Idle": the port has nothing to do. If it is the port at the source, right-click it with the wrench until the action
  bar says "Extract".
- "No targets": the port takes things out, but no other port of this network puts anything in. Check the mode of the
  port at the target. Right-click a pipe arm without a port with the wrench: both pipes must show the same network
  number. A pipe of another colour or a disconnected arm separates networks.
- "Source empty" or "Targets full": what it says. If the block is not empty or full, see step 4.
- "Machine only gives: set this port to Extract": an Insert port next to a block that only gives energy.
- No flange at all: the block offers no storage on that side. If it only pushes things out (for example a Create
  funnel), use an [accept port](Ports-and-the-Conduit-Wrench#port-settings).

![A new port in Insert at a full chest: "Idle"](images/troubleshooting-idle.jpg)

## 2. Redstone

- "Redstone blocks": **RS: on** works only while a redstone signal reaches the pipe, **RS: off** only without one.
  Set **RS: any** if the port should always work.
- "Switched off by a computer": the port is in **Comp.** and a computer (CC: Tweaked) switched it off.

!["RS: on" without a signal: "Redstone blocks"](images/troubleshooting-redstone.jpg)

## 3. Filter

- "Filter blocks": the filter card lets nothing out of what the block holds right now. Check allowlist or denylist and
  the rules. Rules that the card does not unlock (a tag rule on a Basic card) count as empty.
- Every target needs to let it in, too: the test run names the target that refuses and why.
- A port in **Both** with separate filters takes out only what **"Filter: out"** allows.
- "Keep N in the source" stops when only N are left. "Waiting: the source has less than the minimum amount": the
  [Rule Card](Filter-and-Rule-Cards#rule-card) minimum is not reached yet.
- "Quantity rule unavailable for this machine": the block does not report its contents reliably.

The report of the [Network Analyzer](Ports-and-the-Conduit-Wrench#network-analyzer-new-in-150) lists filters that cannot work, under **Problems**.

![An allowlist for diamonds at a chest of cobblestone: "Filter blocks"](images/troubleshooting-filter.jpg)

## 4. The face of the block

Many machines take or give only on certain faces. A brewing stand takes ingredients only from the top, a furnace
gives its result only from the bottom. The status then looks wrong ("Source empty" at a full furnace, "Targets full"
at an empty slot). The **Face** button in the port screen picks the face the port uses, see
[Port settings](Ports-and-the-Conduit-Wrench#port-settings). A crafter is never emptied: such a port says "Never emptied: takes only what
the block pushes out".

## 5. Claims

"Protected by a claim": pipes remember who placed them. A port does not reach into a block that a claim protects
against the owner of the pipe. Ask the owner of the claim to trust you, see
[Built-in integrations](Resources-and-Compatibility#built-in-integrations).

## 6. Loaded chunks and the network

- Pipster never loads chunks. A pipe, source or target in an unloaded chunk does nothing. A line across a chunk
  border pauses while a part of it is unloaded and continues when it is loaded again; nothing is lost.
- "Target offline": a tesseract channel member is in an unloaded chunk, or you lost access to the channel.
- "Network rebuilding": the network changed and is recalculated in small steps. Wait a moment.
- "Network too large (server limit)": split the network, for example with pipes of another colour or a disconnected
  arm.

## 7. It moves, but too slowly

- "Budget exhausted": a pipe on the way is full this tick. The weakest pipe sets the pace: one Copper pipe in a
  Quantum line limits the whole line. Hold the [Network Analyzer](Ports-and-the-Conduit-Wrench#network-analyzer-new-in-150): a **red** dot marks a
  full pipe. Upgrade that pipe or lay a second line.
- A port limit on a [Rule Card](Filter-and-Rule-Cards#rule-card) also slows the port down.
- "Deferred (server work limit)": the server-wide work limit for this tick is reached. It continues next tick.
- "Source only gives larger portions: use a higher pipe tier": for example a cauldron at a Copper fluid pipe.

![Network Analyzer: the red Reinforced pipe limits the Quantum line](images/troubleshooting-bottleneck.jpg)

## 8. Quarantine

"Quarantined: faulty foreign handler": a block of another mod reported impossible numbers or did not undo a cancelled
transfer. Pipster pauses that port so nothing can be duplicated or lost; what Pipster already holds stays in the
network. See [What can go wrong with other mods](Resources-and-Compatibility#what-can-go-wrong-with-other-mods). Change any
setting of the port to try again.

## Still nothing?

Watch the network with the analyzer (sneak + right-click a pipe): you get a chat message when it stays full or a port
is quarantined. When you report a problem, add the Minecraft version, the loader, the other mods and the lines of the
test run.
