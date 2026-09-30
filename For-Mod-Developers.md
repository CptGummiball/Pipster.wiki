# For Mod Developers

You do **not** need to depend on Pipster for items, fluids or energy. If your blocks offer the
standard interfaces of the loader (see [Resources and Compatibility](Resources-and-Compatibility)),
Pipster pipes connect to them.

The Pipster API (package `dev.cptgummiball.pipster.api`, API version 1) is only needed for:

* **gas** (`pipster:gas`), because neither loader has a gas interface, and
* **custom endpoint providers**, if you want to offer a gas handler for blocks you cannot
  change.

The full reference with all rules is in
[`docs/API.md`](../blob/main/docs/API.md) in the repository.

## Registering a gas

```java
// during mod initialisation, on both loaders
GasRegistry.register(new GasType("examplemod:steam", "mB"));
```

The unit string is yours. Pipster never converts it; pipe throughput for gas counts in this
unit.

## Offering a gas handler

```java
// Fabric
BlockApiLookup<GasHandler, Direction> GAS = BlockApiLookup.get(
        ResourceLocation.fromNamespaceAndPath("pipster", "gas_handler"), GasHandler.class, Direction.class);
GAS.registerForBlockEntity((be, side) -> be.gasHandler(side), MY_BE_TYPE);

// NeoForge (in RegisterCapabilitiesEvent)
BlockCapability<GasHandler, Direction> GAS = BlockCapability.createSided(
        ResourceLocation.fromNamespaceAndPath("pipster", "gas_handler"), GasHandler.class);
event.registerBlockEntity(GAS, MY_BE_TYPE, (be, side) -> be.gasHandler(side));
```

On Minecraft 1.21.11 and 26.x, `ResourceLocation` is called `Identifier`.

`GasHandler` works with simulate/execute:

* `insert(gasId, components, amount, simulate)` returns how much was accepted (0 to amount).
* `extract(gasId, components, amount, simulate)` removes **only exactly that gas** and returns
  how much (0 to amount).
* With `simulate == true` nothing may change.
* `components` is your own canonical string for gas variants (`""` if there are none). It is
  part of the gas identity.

Handlers that report more than requested or hand out a different gas are paused (quarantined)
by Pipster for a while.

## Endpoint providers

If you want to offer gas handlers for blocks that are not yours:

```java
PipsterEndpointProviders.register(new TransportEndpointProvider<PipsterEndpointProviders.Context, GasHandler>() {
    public int apiVersion() { return PipsterApi.API_VERSION; }
    public ResourceKind kind() { return ResourceKind.GAS; }
    public ResourceDomain domain() { return ResourceDomain.GAS; }
    public TransferSemantics semantics() { return TransferSemantics.SIMULATE_EXECUTE; }
    public GasHandler find(PipsterEndpointProviders.Context ctx, Runnable invalidate) {
        return /* handler at ctx.level() / ctx.pos() for side ctx.side(), or null */;
    }
});
```

* Providers are asked before the loader's own lookup, only for loaded positions and only on the
  server thread.
* `find` must be cheap, must not load chunks, and must call `invalidate` when a handler it
  returned is no longer valid.
* In API version 1, providers may only serve `pipster:gas`.

## Stability

* `PipsterApi.API_VERSION` changes with every incompatible change to the API package.
* Everything outside `dev.cptgummiball.pipster.api` (and the documented
  `PipsterEndpointProviders`) is internal and can change at any time.