# Ports and the Conduit Wrench

<!-- Generated from docs/guide/en_us/ports/ by tools/assetgen/guide.py --wiki (Pipster 1.5.0): edit the guide source, not this page. -->

A **port** is the place where a pipe touches a block that can take or give resources. Ports
appear on their own when you place a pipe next to such a block; you recognise them by the flange
with four bolts. All settings and cards belong to the port, not to a separate filter block.

## The Conduit Wrench

Controls since 1.4.1:

| Action | Effect |
|---|---|
| Right-click a port | next mode: Insert → Extract → Both → Off (an accept port: Accept ↔ Off) |
| Sneak + right-click a port | open the port screen |
| Left-click an arm (with or without a port) | disconnect exactly that arm (also splits networks) |
| Left-click the centre on the side of a disconnected arm | connect it again; this works from either of the two pipes |
| Sneak + left-click a port | paste the active copy profile, with cards from your inventory (see [Copy and paste](Ports-and-the-Conduit-Wrench#copy-and-paste)) |
| Right-click an arm without a port, or the centre | show the network in the action bar (network number, tier, nodes, ports, segment use) |
| Sneak + right-click an arm without a port | disconnect or reconnect it, as before 1.4.1 |
| Sneak + right-click the pipe centre (anywhere else) | dismantle the pipe |
| Sneak + right-click air | switch to the next of 3 copy profiles |

* The action bar says what happened: "West: Extract", "Arm disconnected", "Arm connected", "Profile 1 pasted".
* The wrench **never breaks a pipe by left-click**. To remove a pipe, sneak + right-click its centre or break it
  without the wrench.
* A held left-click in creative mode acts only once.
* The tooltip of the wrench lists these controls.

You need build permission at that spot. The server checks distance and permission for every
action.

### Classic controls (Pipster 1.3.0 and older, or server option)

These are the controls of **Pipster 1.3.0 and older**. From 1.4.1 on, a server can switch back to them with
`wrenchClassicControls=true` in `config/pipster-server.properties` (see [Configuration](Configuration)). Default:
`false`.

| Action (classic controls) | Effect |
|---|---|
| Right-click a port | open the port screen |
| Sneak + right-click an arm | disconnect exactly that arm |
| Sneak + right-click the centre on the side of a disconnected arm | connect it again |
| Sneak + right-click the pipe centre (anywhere else) | dismantle the pipe |
| Sneak + right-click air | switch to the next of 3 copy profiles |
| Left-click | 1.4.1 with classic controls: nothing, the wrench never breaks pipes. 1.3.0 and older: breaks the pipe like any item |

With classic controls there is no quick paste by sneak + left-click; use the Paste button in the port screen. The
wrench tooltip still lists the 1.4.1 controls, because the client does not know the server setting.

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
Conduit Wrench: the port screen opens and offers only **Off** and **Accept**. Afterwards, right-click on that port
switches between Accept and Off. In Accept the port takes what the block pushes in
and **never pulls**; budgets, filter card, priority, redstone and claims work as on any port. If the block later
offers a storage after all, the side becomes a normal port with all four modes.

### Crafters (new in 1.4.1)

A port never takes items out of a crafter's crafting grid. The crafter has no output slot: when it crafts (on a
redstone pulse), it pushes the result out of its **front**.

* A port in **Extract** or **Both** at the crafter's front takes the result into the network.
* **Insert** and **Both** fill the crafter from the network, on any side, one item per slot like a hopper, so the
  grid is filled evenly.
* One port can do both: put it at the front in **Both**, insert a filter card and use separate filters (see
  [Separate filters](Filter-and-Rule-Cards#separate-filters-for-insert-and-extract)): "Filter: in" = the ingredients, "Filter: out" = the result, so the
  result never goes back into the grid.
* A port at a crafter that is set to take items out says "Never emptied: takes only what the block pushes out".
* The rule is the block tag `#pipster:no_extract` (see [Configuration](Configuration#datapack-options)); tesseract
  sides follow it too.

### Complete sets only (new in 1.5.0)

A crafter starts crafting with whatever is in its grid. With **complete sets only**, a crafter never gets half a
recipe: the port collects the items and puts them into the grid only as a whole set, one item per slot.

* At a crafter, the button in place of "Face" switches **Sets: off / on**.
* **Without a filter card** the set is the same item in every slot that is switched on in the crafter.
* **With a filter card**, filter field 1 to 9 stands for grid slot 1 to 9, row by row (blue frame); an empty field
  keeps its slot empty. Example sticks: field 1 and 4 = planks.
* The next set waits until every slot of the set is empty again (after the crafter crafted).
* The port shows "Collecting a complete set" or "Set ready: waits for an empty grid". A pattern that needs a slot
  the crafter switched off shows "Set impossible".
* Switching off or changing the pattern sends collected items back into the network. Breaking the pipe keeps them
  in the dropped pipe.
* The rule is the block tag `#pipster:complete_sets` (default: the crafter).

### Face of the target block (new in 1.4.1)

Normally a port uses the face of the neighbouring block that touches the pipe. Some blocks take items only on
certain faces: a brewing stand takes ingredients only from the top, bottles and blaze powder from the sides. The
button under the card slots picks the face the port uses:

* **"Face: auto"** (the facing side, as before), "Face: top", "Face: bottom", "Face: north", "Face: south",
  "Face: east", "Face: west".
* Click: next face. Sneak + click: previous face. The tooltip says which face of which block the port uses, for
  example "This port uses the top of Brewing Stand".
* It is still the same block next to the pipe, with the same reach and the same claim check. The pipe does not
  reach any further.
* [Jade and WTHIT](Resources-and-Compatibility#built-in-integrations) show the face when it is not the facing side.
* The face belongs to the port settings and is copied with a profile.

An automated test puts nether wart into the ingredient slot of a brewing stand from a pipe at its side with
"Face: top"; without the choice it does not land there.

### Separate filters for insert and extract (new in 1.4.1)

A port in mode **Both** can have one filter for what goes into the block and another for what comes out. See
[Filter and Rule Cards](Filter-and-Rule-Cards#separate-filters-for-insert-and-extract).

### Redstone

* **RS: any**: ignore redstone
* **RS: on**: work only with a redstone signal
* **RS: off**: work only without a redstone signal
* **Comp.** (only with CC: Tweaked installed): a computer switches the port on and off, redstone
  is ignored. See [Resources and Compatibility](Resources-and-Compatibility#built-in-integrations).

### Priority

From −99 to 99 (Shift: steps of 10). Targets with higher priority are served first. Lower
priorities only get resources when all higher ones accept nothing right now.

**Both ports and priorities (new in 1.5.0).** A port in **Both** takes items out of its block and also accepts
them. What it took out goes to another block that would give it back (a port in Extract or Both whose filter lets it
out) only if that port has a **higher** priority. So chests on Both ports fill by priority and then stay still instead
of passing items back and forth; two Both ports with the same priority and the same filter exchange nothing. The port
that waits shows "Waiting: gives back only to a higher priority". Extract to Both, Both to Insert and Both ports with
separate filters that do not overlap work as before.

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

**Test run (new in 1.5.0):** click the status line. The port then plays its next transfer through without moving
anything and lists beside the screen what it found: what the block holds and what may leave, each target with what it
would take, the slowest pipe on the way and its priority (or why it takes nothing), and how much would move now. Nothing
is moved and no limit is used up; the blocks are only asked "would you?". It is a snapshot: the next real transfer can
differ if something changes in between.

Step by step through every reason: [Why does my pipe move nothing?](Troubleshooting).

## Network Analyzer (new in 1.5.0)

The **Network Analyzer** shows what a whole network is doing, not just one port.

*Recipe: see JEI, REI or EMI.* ([Network Analyzer](Recipes))

**In the hand:** look at a pipe. Every pipe of that network within 24 blocks shows a small coloured dot:

- **grey**: nothing went through in the last 5 seconds,
- **green**: below half of what this pipe can carry,
- **yellow**: busy,
- **red**: full (95 % or more): this pipe is a bottleneck.

The line above the hotbar explains the pipe you look at, for example "T2 segment at 100 %: limits the T5 network", and
names a port of that pipe that is not moving and why.

**Right-click** opens the report (on a pipe it also picks that pipe's network):

- **Overview:** what the network delivered per second, the busiest segment with its position, how many ports are moving,
  waiting or blocked, and the five most loaded segments.
- **Problems:** every port that is blocked (with the same reason as in the port screen) or set up in a way that cannot
  work: an allowlist without an active rule, rules the card does not unlock, a quantity rule that does nothing in that
  mode, rule card settings without a rule card, a minimum amount on a port that never takes anything out.
- **Failed checks:** how often ports could not deliver in the last 5 seconds, by cause.

The server only measures a network while someone holds the analyzer and looks at it, so it costs nothing otherwise. You
only see networks at pipes where you may build. Values are measured, not promised: they show the last 5 seconds.

**Network warnings:** sneak + right-click a pipe with the analyzer to watch its network (again to stop). The owner of the
pipe then gets a chat message when a pipe of that network stays full (95 % or more) for a minute, a port is quarantined,
or the network is larger than the server allows; at most one message per network every 10 minutes. Only watched
networks are measured for this. Servers can change who is told and the times (`networkWarnings`,
`networkWarningSeconds`, `networkWarningCooldown`).

## Copy and paste

The port screen has **Copy** and **Paste** buttons. They store the port settings (mode, redstone,
priority, distribution, limits, face, filter rules including a separate out filter) in the wrench's active
profile. The wrench holds 3 profiles. Sneak + left-click on a port with the wrench pastes without opening the
screen (not with classic controls).

Since 1.4.1 a profile also remembers **which filter card** the copied port had and **whether it had a rule card**.
When you paste:

* Pipster looks for a matching card (the same filter card, or a rule card) in **your inventory** and moves it into
  the port. A card that was in the port before goes back to your inventory; if your inventory is full, it is
  dropped in front of you.
* **Cards are never created**, also not in creative mode. Only real cards from your inventory are moved.
* If a card is missing, the settings are pasted anyway and the action bar says which card is missing (for example
  "card missing in your inventory: Precision Filter Card"). Rules that the installed card does not unlock are kept
  but shown as inactive.
* Profiles copied before 1.4.1 paste their settings only, without cards.
* A profile only pastes onto ports of the same transport kind.

## Comparator signal (new in 1.5.0)

A comparator next to a pipe reads whether the pipe is **blocked**:

- **15** when a port of this pipe cannot deliver because every matching target is full or there is none, or when the
  block at one of its ports refused goods because it is full;
- **0** otherwise.

It is one signal for the whole pipe, not per side. The signal follows the port's checks: when the network is idle it
can lag by up to about 3 seconds. When the target has room again, the signal goes back to 0 even if nothing new is
offered.

> [!TIP] Stop a factory when the storage is full
> Put the comparator at the pipe next to the storage's port and lead its signal to the machines that should stop.

A single chest needs no pipe for this: a comparator at the chest reads its fill level. The pipe signal helps when the
network can put a resource nowhere at all (several targets, priorities, filters). Jade, WTHIT and The One Probe show the
signal; CC: Tweaked reads it as `blocked`.

## Cargo Loader (new in 1.5.0)

The **Cargo Loader** lets pipes fill and empty a vehicle: a chest minecart, a hopper minecart or a chest boat.

*Recipe: see JEI, REI or EMI.* ([Cargo Loader](Recipes))

- **Minecarts:** put the loader under the rail. The cart must stand on the rail directly above it.
- **Chest boats:** put the loader under water. The boat must float in the water block directly above it.
- Connect pipes to any side except the top. The loader behaves like a chest: an **Insert** port fills the vehicle,
  an **Extract** port empties it. Filters, quantity rules and priorities work as usual.
- Without a vehicle the loader is empty and takes nothing. It stores nothing itself, so breaking it loses nothing.
- A comparator next to the loader reads how full the vehicle is (0 without a vehicle).

> [!TIP] Hold the cart while it is loaded
> Put a powered rail on the loader: without power it holds the cart. When the comparator reaches 15 (every slot full),
> a little redstone can power the rail and send the cart on its way.

The loader looks for a vehicle every 2 ticks, and only in the one block above it. A cart that just rolls over it gets
little or nothing. It never loads chunks. On NeoForge it also works with vehicles of other mods that offer their items
to automation; on Fabric with vehicles that use the vanilla container.

## Other players

In multiplayer every change is checked on the server. If two players edit the same port, the
second screen notices the newer settings and refreshes ("Settings changed elsewhere").
