# Examples

<!-- Generated from docs/guide/en_us/examples/ by tools/assetgen/guide.py --wiki (Pipster 1.5.0): edit the guide source, not this page. -->

Five builds that show how the parts work together. Each one names the settings that matter; everything else can stay
at its default. The pictures (in the wiki) come from a test world in Minecraft 1.21.1.

- [Automatic storage](Examples#automatic-storage): sort everything into chests by filter and priority.
- [Brewing stand](Examples#brewing-stand): feed ingredients from the top, bottles and blaze powder from the side.
- [Crafter chain](Examples#crafter-chain): logs to planks to sticks, with complete sets only.
- [Energy backup](Examples#energy-backup): keep important machines running when the generator stops.
- [Tesseract network](Examples#tesseract-network): one channel across several dimensions.

If something does not move, see [Why does my pipe move nothing?](Troubleshooting).

## Automatic storage

Everything you put into one chest is sorted into the right chests. What fits nowhere ends up in an overflow chest.

![Input chest on the left, three sorted chests along the line, overflow chest at the end](images/example-storage.jpg)

### Build

1. Place the **input chest** and a line of item pipes past the storage chests. Any tier works; a higher tier sorts
   faster.
2. Set the port at the input chest to **Extract** (right-click it with the wrench).
3. The ports at the storage chests stay in **Insert**. Give each sorted chest a filter card and **priority 10**:
   - Ores: Basic Filter Card, allowlist raw iron, raw gold, raw copper.
   - Stone: Basic Filter Card, allowlist cobblestone, cobbled deepslate, gravel.
   - With an Advanced Filter Card one tag rule is enough, for example `c:raw_materials`.
4. The **overflow chest** gets no card and **priority −10**. It only gets what no chest with a higher priority takes.

### Why it works

- A source serves targets with higher priority first. Lower priorities only get something when every higher one
  takes nothing right now, see [Port settings](Ports-and-the-Conduit-Wrench#port-settings).
- A full ores chest refuses more ores, so they go to the overflow chest instead of blocking the line.
- Several chests with the same filter and priority fill in turns (**Rotate**). **Sticky** fills one after the other.

> [!TIP] Copy the settings
> Set up one storage port and press **Copy** in its port screen. Sneak + left-click the next port with the wrench to
> paste the settings, with a filter card from your inventory. See [Copy and paste](Ports-and-the-Conduit-Wrench#copy-and-paste).

> [!NOTE] Taking items back out
> If other machines should also take from the storage chests, set their ports to **Both**. Since 1.5.0 an item taken
> out of a Both port goes to another chest that would give it back only if that chest has a **higher** priority, so
> the chests do not pass items back and forth. Machines on Insert ports get it as usual.

## Brewing stand

A brewing stand takes ingredients only from the **top** and bottles and blaze powder only from the **sides**. With
the face choice of a port, both come from pipes at its side. This build makes Awkward Potions.

![Two input chests, two ports at the brewing stand, the output line below it](images/example-brewing.jpg)

### Build

1. Two chests with ports in **Extract**: one with nether wart, one with water bottles and blaze powder. Both feed the
   same pipe line.
2. **Ingredient port**: a pipe at one side of the brewing stand, port in **Insert**, **"Face: top"**, Basic Filter Card
   with an allowlist of **nether wart**. The tooltip of the button says "This port uses the top of Brewing Stand".
3. **Bottle port**: a pipe at another side, port in **Insert**, face **auto**, Basic Filter Card with an allowlist of
   **water bottle** and **blaze powder**.
4. **Output**: a pipe **below** the brewing stand that does not touch the input line (a separate network), port in
   **Extract**, Advanced Filter Card: **shift-click** the finished potion into the first rule. A line to the potion
   chest.

### Why it works

- The face button changes which face of the same block the port uses, not how far the pipe reaches, see
  [Port settings](Ports-and-the-Conduit-Wrench#port-settings).
- The bottom of a brewing stand gives out its bottles at any time, also water bottles that are not brewed yet. Water
  bottles and finished potions are both "Potion" items; only the exact comparison of the components (shift-click)
  tells them apart, so only finished potions leave.
- The output has its own network, so finished potions never go back into the bottle slots.

> [!TIP] Two ingredients
> For potions that need a second ingredient (sugar for Swiftness), use a second brewing stand fed with the Awkward
> Potions of the first one. Two ingredients in one ingredient slot would brew in the wrong order.

## Crafter chain

Two crafters turn logs into planks and planks into sticks. **Complete sets only** makes sure that a redstone pulse
never crafts half a recipe.

![Log chest, crafter for planks, crafter for sticks, stick chest](images/example-crafters.jpg)

### Build

1. **Log chest** with a port in **Extract**.
2. **Crafter 1 (planks)**: a pipe at one side, port in **Insert**, **"Sets: on"** (the button in place of "Face"),
   Basic Filter Card with **oak log** in field 1 and the other fields empty.
3. **Crafter 2 (sticks)**: a pipe at one side, port in **Insert**, **"Sets: on"**, Basic Filter Card with **oak planks**
   in field 1 and field 4.
4. A pipe at the **front** of each crafter, port in **Extract**: the crafter pushes its result out there.
5. **Stick chest**: port in **Insert**, Basic Filter Card with an allowlist of **sticks**.
6. Give both crafters a redstone pulse now and then, for example from a redstone clock.

Everything can be one network: the filters decide where each item goes.

### Why it works

- Filter field 1 to 9 stands for grid slot 1 to 9, row by row. An empty field keeps its slot empty, so the crafter
  sees exactly the recipe, see [Port settings](Ports-and-the-Conduit-Wrench#port-settings).
- The port collects a whole set and puts it in only when every slot of the set is empty. The port shows "Collecting a
  complete set" and "Set ready: waits for an empty grid".
- A port never takes items out of the crafting grid ("Never emptied: takes only what the block pushes out"). Only the
  result that the crafter pushes out of its front enters the network.

> [!TIP] Only one free side
> Without complete sets, one port at the front can do both: mode **Both** with separate filters, "Filter: in" = the
> ingredients, "Filter: out" = the result. See [Separate filters](Filter-and-Rule-Cards#separate-filters-for-insert-and-extract).

## Energy backup

When the generator stops, the important machines keep running as long as the store lasts. The other machines may use
the store too, but never below a reserve.

![Pulse amplifier as the store: the blue cable charges a side, the red cable leaves the front](images/example-energy.jpg)

### Build with a battery of another mod

1. **Blue network** (dye the cables blue): the generator (port **Extract**), the normal machines (**Insert**) and one
   side of the battery: port in **Both**, **priority 10**, [Rule Card](Filter-and-Rule-Cards#rule-card) with a **reserve**, for
   example 500,000 E.
2. **Red network** (red cables): another side of the battery, port in **Extract** without a reserve, and the important
   machines (**Insert**).

Pipes of different colours never connect, so the two networks stay apart. Colour every cable of both networks: an
uncoloured cable connects to both colours. See [Coloured pipes](Pipes-and-Tiers#coloured-pipes-new-in-150).

### Why it works

- With priority 10 the battery is charged first; the normal machines get what the generator gives beyond that.
- When the generator stops, the normal machines take from the battery through the Both port, but the reserve always
  stays in it. The red port has no reserve: the important machines get that rest.

### With the Energy Pulse Amplifier

The [Energy Pulse Amplifier](Overcharge-Pulse-Amplifier) can be the store: its sides take, its front gives.

- Blue cable at a side (priority 10, so it charges first), red cable at the front (the port starts in Extract by
  itself), mode **Auto**.
- It needs no reserve, because only the red network takes from it.
- It stores at 90 % efficiency and can give more than it takes for a short time, as long as the store lasts. That
  suits a machine that needs a lot of energy in short bursts. Capacitor Banks enlarge the store.

## Tesseract network

A farm in the Nether and a mine in the End deliver into the storage at home. One item channel connects all three
places.

![A Quantum Tesseract next to the input chest of the storage at home](images/example-tesseract.jpg)

### Build

1. Craft three **Quantum Tesseracts**: only Quantum Tesseracts cross dimensions.
2. Right-click the first one and **create a channel** for items, for example "Home items", visibility **Private** (or
   invite your friends).
3. At home, place it next to the input chest of your [automatic storage](Examples#automatic-storage) and set
   that side to **Insert**.
4. In the Nether and in the End, place one next to the output chest of the farm or mine, bind it to the same channel
   and set that side to **Extract**.

### Rules to know

- **All involved chunks must be loaded.** Tesseracts never load chunks. The Nether farm only delivers while its
  chunk is loaded; otherwise its tesseract counts as offline and nothing is lost.
- **One channel hop per trip.** Items that came through a channel do not enter another channel on the same trip.
- The channel is as fast as its best loaded member, and every tesseract is still limited by its own tier.
- Every tesseract binds **one channel per resource type**. The same blocks can carry energy on an energy channel at
  the same time.
- A channel between a Resonant and a Quantum Tesseract works only within one dimension.

See [Tesseracts](Tesseracts) and [Rules that keep things fair](Tesseracts#rules-that-keep-things-fair).
