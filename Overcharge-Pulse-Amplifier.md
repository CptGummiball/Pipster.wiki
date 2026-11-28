# Overcharge: the Energy Pulse Amplifier

<!-- Generated from docs/guide/en_us/amplifier/ by tools/assetgen/guide.py --wiki (Pipster 1.5.1): edit the guide source, not this page. -->

*New in Pipster 1.1.0 "Overcharge".*

The **Energy Pulse Amplifier** is a buffered pulse source. It takes energy evenly, stores it at **90 % efficiency**
and releases it for a short time at a higher rate than it takes. It **never creates energy**: more output than input
is only possible while the store lasts.

![The pulse amplifier with capacitor banks, charging](images/overcharge.jpg)

## Blocks

| Block / item | What it is |
|---|---|
| Energy Pulse Amplifier | the controller: input, store, output, screen |
| Capacitor Bank | storage module: more capacity and more pulse power for the amplifier it belongs to; stores nothing itself |
| Pulse Coil | crafting part (see [Recipes](Recipes)) |

## Placing and sides

* The amplifier turns its **front towards you** when you place it. The front is the **output**, every other side is
  an **input**.
* The front only gives. The amplifier also pushes into the block in front of it, through that block's normal energy
  interface; a Pipster cable there gets the energy through its normal port, with all its budgets. A thin cable
  therefore limits the pulse. On a Singularity or creative energy cable (1.2.0) the cable is wider than any pulse,
  so the amplifier's own pulse limit applies (at most 64,000 E/t with 8 banks and the default config).
* A new Pipster energy port in front of the amplifier starts in **Extract** mode automatically.

## Capacitor Banks

* A bank counts if it touches the amplifier (not its front) or a bank that already counts. Up to **8 banks** count.
* A bank group that touches **two** amplifiers counts for neither ("Capacitor banks are shared with another
  amplifier").
* The banks are found again when something next to the amplifier or a bank of the group changes, when the chunk
  loads and every 5 seconds. Pipster never loads chunks to find them.
* If the capacity drops (a bank broken, or in an unloaded chunk), **no energy is lost**: the store may stay above the
  capacity; it then only gives until it is below again ("Above capacity (banks missing): only gives").

## Modes

| Mode | What it does |
|---|---|
| Auto | gives whenever something at the front takes, up to the pulse limit or the target |
| Charge | gives nothing |
| Pulse | gives at full power while fired: by a **redstone signal** or the **Fire** button. A pulse starts only from 10 % charge. When the store runs empty during a pulse, the pulse ends and a new one starts only when the amplifier is **Ready** again. |

The **target** (− / + on the screen, steps of 1,000 E/t, with Shift 10,000) limits the output below the pulse limit;
"max" means the pulse limit.

## Screen and status

![The amplifier screen](images/overcharge-screen.jpg)

The screen shows stored energy and capacity, input and output per tick, efficiency, banks, pulse limit, mode, target
and the status:

| Status | When |
|---|---|
| Charging | nothing is taken from the store, store below 95 % |
| Ready | store at 95 % or more, no pulse |
| Pulsing | output is higher than the converted input of this tick |
| Empty: not enough charge | a pulse or a consumer wants energy, but the store cannot cover it |

Extra hints: "No consumer at the front", "Capacitor banks are shared with another amplifier", "Above capacity (banks
missing): only gives".

![The coil inside the amplifier](images/overcharge-coil.jpg)

The coil inside turns slowly while charging, faster with the charge and very fast during a pulse, glowing, with
sparks. The charge lights on the pillars light up in four steps. Sounds: activation, a hum that rises with the
charge, ready, pulse and wind-down.

## Breaking and copying

* Breaking the amplifier keeps the stored energy in the item (shown in the tooltip). Placing it again restores it.
* Capacitor banks store nothing and drop only themselves.
* Creative pick-block with data never copies stored energy.

## Default values (server config)

All values are in `config/pipster-server.properties` (see [Configuration](Configuration#pulse-amplifier)).
1 E = 1 FE = 1 Team Reborn Energy unit.

| Value | Default |
|---|---:|
| Store of the amplifier | 1,000,000 E |
| Per counted Capacitor Bank | +1,000,000 E (8 banks: 9,000,000 E) |
| Efficiency | 90 % |
| Input | 16,000 E/t (14,400 E/t arrive in the store) |
| Pulse limit | 32,000 E/t + 4,000 E/t per bank (8 banks: 64,000 E/t) |

Full pulse power needs at least a **Precision** cable (64,000 E/t); a Reinforced cable (8,000 E/t) limits it. A pulse
from a full store lasts about 1.6 s without banks and about 7 s with 8 banks (longer while input keeps flowing).

## With other mods

* Any energy cable or machine with the normal energy interface can feed the inputs and take from the front.
* [Jade or WTHIT](Resources-and-Compatibility#built-in-integrations) shows charge and status; [CC: Tweaked](Resources-and-Compatibility#built-in-integrations)
  has `getAmplifier()` (stored, capacity, mode, status, input, output).
