# Cargo Loader

<!-- Generated from docs/guide/en_us/ports/cargo_loader.md by tools/assetgen/guide.py --wiki (Pipster 1.5.1): edit the guide source, not this page. -->

The Cargo Loader connects minecarts and chest boats with your pipe network: unload ore trains straight into your sorting system or send supply boats off with exactly what an outpost needs.

![Pipes filling a chest minecart on a rail above the Cargo Loader](https://raw.githubusercontent.com/CptGummiball/Pipster/main/images/showcase/cargo-loader.jpg)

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

## See also

* [Filter and Rule Cards](Filter-and-Rule-Cards): what may go into the vehicle, quantity rules
* [Port settings](Ports-and-the-Conduit-Wrench#port-settings): modes, priority, redstone
* [Recipes](Recipes)
* [Ports and the Conduit Wrench](Ports-and-the-Conduit-Wrench): all other port settings
