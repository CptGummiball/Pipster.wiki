# Filter and Rule Cards

<!-- Generated from docs/guide/en_us/filters/ by tools/assetgen/guide.py --wiki (Pipster 1.5.1): edit the guide source, not this page. -->

Pipster has no filter block. Instead, every port has two card slots: one for a **filter card**
and one for a **Rule Card**. The card unlocks features; the rules themselves are saved in the
port.

| Card | Rules | Adds |
|---|---:|---|
| Basic Filter Card | 9 | exact item/fluid/gas id, allowlist or denylist |
| Advanced Filter Card | 27 | tags, mod namespace, exact component comparison |
| Precision Filter Card | 54 | everything of the Advanced card, plus quantity rules: "keep N in the source", "fill the target up to N" |
| Rule Card | – | port rate limit, energy reserve |

Filters work on every pipe tier. A better card does not make the pipe faster.

Since 1.4.1 the card tooltips say what each card adds. The Precision Filter Card: "Adds quantity rules: keep X in
the source, fill the target up to X (Qty button in the port screen)".

## Setting up rules

1. Put a filter card into the filter slot of the port screen.
2. Click a rule slot with an item (or a bucket/container for fluids) to set it as a pattern.
   This is a **ghost pattern**: the item is not used up. Right-click clears the slot.
3. Switch between **Allowlist** and **Denylist**.

### Fluid and gas pipes: pick from a list (1.2.0)

In fluid and gas pipes you do not need a filled container. Select a rule slot, type part of a name
or an id into the text field, and pick an entry from the list that opens above it.

* The list shows only what fits the pipe: fluid pipes list fluids, gas pipes list gaseous fluids,
  gases of the Pipster API and, on NeoForge 1.21.1 with Mekanism, Mekanism chemicals. Each entry
  shows its type.
* If two entries have the same name (for example "Oil" from two mods), each shows its mod in
  brackets.
* Start with `#` to list the fluid tags of the pipe's type. "Everything from `<mod>`" sets a rule for
  a whole mod. Tags and mods need an Advanced or Precision card, like the buttons below.
* Use the arrow keys to move, Tab or Enter to pick, Esc to hide the list; the mouse works too.
  Enter without a selection sets exactly what you typed (`#…` as a tag, `mod:name` as an id).
* The server checks every entry: a fluid pipe never takes a gas id and the other way round.

Item pipes keep the plain text field; set item rules by clicking with the item.

### Drag from JEI, REI or EMI (1.4.1, EMI 1.5.0)

With [JEI](https://modrinth.com/mod/jei), [REI](https://modrinth.com/mod/rei) or (Minecraft 1.21.1 only) [EMI](https://modrinth.com/mod/emi) installed, drag an entry from the
recipe viewer onto a rule slot of the port screen to set it as the pattern:

* Item pipes take items; fluid pipes take normal fluids; gas pipes take gaseous fluids (fluids in
  `#pipster:gaseous`).
* Only the id is sent. The server checks the open port, your rights and that the id fits the pipe. No item is ever
  created, and nothing is taken from the recipe viewer into your inventory.
* Only rule slots that the installed filter card unlocks accept a drop.
* Item components (enchantments, names) are not taken over by a drag. For an exact pattern with components, click
  the slot with the real item in your hand, as before.

Neither mod is required. Without them, the port screen works as before.

With an Advanced or Precision card you can also:

* **#Tag**: type a tag into the text field and press #Tag to turn the selected rule into a tag
  rule (e.g. `c:ingots`).
* **Mod**: type a mod id and press Mod to match everything from that mod.
* **Shift-click** a pattern slot: also compare the exact components (for example enchantments
  or a custom name). Hover over the rule to see which components it compares.
* **Qty** (Precision card): cycle the quantity rule of the selected rule; the amount comes from
  the text field.

## Separate filters for insert and extract

Since 1.4.1 a port in mode **Both** can filter the two directions separately: one list for what goes **into** the
block (in) and one for what comes **out** of it (out). Example: a port at a machine that puts only ores in and
takes only ingots out.

* The button under the card slots shows **"Filter: both"** (one filter for both directions, as before 1.4.1),
  **"Filter: in"** or **"Filter: out"**.
* Click: switch to separate filters (the out list starts as a copy of the current list), then switch between
  in and out. The grid shows and edits the selected list.
* Sneak + click: back to one filter. The out list is discarded.
* The installed filter card unlocks **both lists** with the same number of rules and the same features. No extra
  card is needed.
* Allowlist/denylist and quantity rules belong to each list. "Keep N in the source" applies when the port takes
  out of the block, "fill the target up to N" when it puts into the block.
* In the modes Insert and Extract the port has one filter, as before. If you switch a port with separate filters
  to another mode, the in list is the one that counts.
* [Jade and WTHIT](Resources-and-Compatibility#built-in-integrations) show "separate in/out filters" on such a port.
* Separate filters are copied with a profile.

## How rules are evaluated

* Inside one rule, all conditions must match (AND). Between rules, one match is enough (OR).
* An **empty allowlist blocks everything**. An **empty denylist lets everything through**.
* If an id or tag does not exist (for example, a mod was removed), the rule is kept, marked
  red and matches nothing. It becomes valid again if the mod comes back.
* The source port and the target port must both allow a resource for it to move.
* Tags are recalculated when datapacks reload.

## Quantity rules

* **Keep N in the source**: never take the source below N of this resource.
* **Fill the target up to N**: stop delivering once the target holds N.
* **Refill** (new in 1.5.0): once the target falls below a low mark, fill it up to N, then wait until it
  falls below the low mark again. Type both numbers into the text field, for example `16-64` (below 16
  refill up to 64), then press **Qty** until the rule shows a yellow number. A single number sets N; the low
  mark is then a quarter of N. Machines get fewer, larger deliveries instead of one item at a time.

Click **Qty** to switch the selected rule through the modes; the number comes from the text field. The number
on the rule is red for "keep in the source", green for "fill up to" and yellow for "refill". The tooltip of
the rule spells it out.

Quantity rules need blocks that report their contents reliably. If a block cannot, the port
shows "Quantity rule unavailable for this machine" and the rule blocks instead of guessing.

## Rule Card

The Rule Card unlocks:

* **Port limit**: a maximum rate per tick for this port, below the tier rate.
* **Reserve** (energy ports): energy that always stays in the source.
* **Minimum amount** (new in 1.5.0): a port that takes things out starts only when its source can give at
  least this much of one resource, then moves that much in the normal way before it checks again. Use it to
  avoid many tiny transfers, for example to move ores only in batches of 32. It never makes anything faster:
  a Copper pipe still carries 2 items per tick, the batch just takes several ticks. Click the number between
  **-** and **+** to switch them between the limit and the minimum amount (shown as `≥32`). While the
  source has less, the port shows "Waiting: the source has less than the minimum amount".

Energy has no filter card rules (there is nothing to tell apart). Use the Rule Card instead.

## Cards stay cards

* Cards are real items in the port. They drop when the pipe is broken.
* They cannot be inserted or extracted by hoppers or other automation.
* Copy/paste with the wrench copies settings and remembers which cards the port had. Pasting moves matching
  cards from your inventory into the port; it never creates cards. See
  [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench#copy-and-paste).
