# SPT 5 port status

**Branch:** `spt-5-port-preview`  
**Baseline:** QuickSell 4.3.0  
**Status:** Experimental server-side port; not a complete SPT 5 release

## What has been ported

The server project already targets `.NET 10`, which is also the target framework of the SPT 5 preview server packages. Its package references now use one pinned SPT 5 preview set:

- `SPTushonka.Server.Core` `5.0.0-pre.202612031808`
- `SPTushonka.Common` `5.0.0-pre.202612031808`
- `SPTushonka.DI` `5.0.0-pre.202612031808`

I audited the QuickSell endpoint against the public `5.0x-dev` server source. The APIs it uses are still present there, including:

- `RagfairOfferService.GetOffers()`
- `RagfairPriceService.GetAllFleaPrices()`
- `RagfairPriceService.GetStaticPriceForItem()`
- `IHttpListener.CanHandle()` and `IHttpListener.HandleAsync()`
- `PaymentHelper.IsMoneyTpl()` and `ItemHelper.IsOfBaseclass()`

The flea-price calculation itself has not needed a rewrite. The mod metadata now targets the SPT 5.0 version range.

## What is not ported yet

The client plugin is still the SPT 4.1 build. It must **not** be installed on SPT 5.

The client project references the game and Unity assemblies from a local SPT installation and targets `netstandard2.1`. Its functionality depends on a BepInEx `BaseUnityPlugin` entry point and Harmony patches against EFT inventory, context-menu, flea-market and tooltip UI classes. Those client APIs need to be checked against the exact SPT 5 client runtime and assemblies before changing the project references or rewriting patches.

The following features therefore remain unverified on SPT 5:

- Trader and flea context-menu actions
- Trader/flea keybinds and confirmation dialogs
- Selling from containers and secure-container safeguards
- Flea listing and offer-slot handling
- Price tooltips, cache invalidation and tooltip-delay patches
- UI Fixes multi-select interop
- Sound settings and Fika client/headless behaviour

## Build and validation

The server project can be built with the .NET 10 SDK:

```powershell
dotnet restore QuickSell-Server/QuickSell.Server.csproj
dotnet build QuickSell-Server/QuickSell.Server.csproj -c Release -p:DeployOnBuild=false
```

The SPT 5 preview packages are pinned deliberately. Update all three package references together when the SPT 5 release SDK becomes available.

**Validation not yet completed:** this environment does not have the .NET SDK installed, so I could not run the compiler. I also could not launch an SPT 5 server/client here. The API check above is a source-level comparison, not a successful build or an in-game compatibility claim.

## Next steps

1. Build the server project with the .NET 10 SDK and resolve any compiler diagnostics from the final package set.
2. Run an SPT 5 server and confirm QuickSell loads without a version-mismatch warning.
3. Request `/quicksell/getFleaPrices` and confirm it returns the complete price dictionary.
4. Port the client plugin against the SPT 5 client assemblies and the loader actually shipped with SPT 5.
5. Test each client feature, then run a separate Fika test with the plugin on playing clients only.

Until steps 1–5 are complete, this branch is a development checkpoint, not a ready-to-install SPT 5 mod.
