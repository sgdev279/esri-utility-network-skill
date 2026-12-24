# Utility Network — ArcGIS Maps SDKs for Native Apps (.NET, Kotlin, Swift, Flutter, Qt) (Deep Reference)
*Sources: Esri 300.0 and 300.1 release posts, .NET SDK 300.x guides for tracing and associations, Esri blog on offline utility networks part 4; full list at the end.*

> Last reviewed: 2026-12-24 (Native Maps SDK 300.1 / Enterprise 12.1 docs)

For apps that run on phones, tablets or desktops and need more than Field Maps
offers: editing associations, validating in the field, custom workflows, full
offline tracing. Names below are the **.NET** names. The other SDKs expose the
same model with their own casing. The .NET samples here were **not compiled** in
this review, so check them against the API reference.

**Do not mix this up** with the Pro SDK. `Esri.ArcGISRuntime.UtilityNetworks` is
this SDK. `ArcGIS.Core.Data.UtilityNetwork` is the Pro add-in SDK (`pro-sdk/01-*.md`).

## Version facts

| Release | UN relevance |
|---|---|
| 200.6 | Offline tracing, editing and sync of topology; new sync capability flags |
| 300.0 (April 2026) | Feature forms can **create, edit and delete associations**; reads shared templates; removes deprecated APIs; **new 300.x licence strings required** |
| 300.1 (August 2026) | UN dataset **v8 for non-telecom networks**; named trace functions; `ServiceGeodatabase.RefreshAsync()`; offline shared templates (Enterprise 12.1); .NET MAUI needs .NET 10 |

Upgrade path Esri recommends: move to 200.8, clear the deprecation warnings,
then go to 300.x.

## Load and trace

```csharp
// Load the network from a web map or a service geodatabase, then run a named configuration.
await map.LoadAsync();
UtilityNetwork network = map.UtilityNetworks.First();
await network.LoadAsync();

var configs = await map.GetNamedTraceConfigurationsFromUtilityNetworkAsync(network);
var config  = configs.First(c => c.Name == "<NAMED_CONFIGURATION>");

UtilityElement start = network.CreateElement(feature, terminal);   // omit terminal when the feature has one
var parameters = new UtilityTraceParameters(config, new[] { start });
var results = await network.TraceAsync(parameters);

foreach (var result in results)
{
    if (result is UtilityElementTraceResult elements) { /* network.GetFeaturesForElementsAsync(elements.Elements) */ }
    if (result is UtilityFunctionTraceResult functions) { /* functions.FunctionOutputs */ }
    if (result is UtilityGeometryTraceResult geometry)  { /* multipoint, polyline, polygon */ }
}
```

- `TraceAsync` returns a **list** of results, one per requested result type.
- Without a named configuration, start from the tier default:
  `network.Definition.GetDomainNetwork("Gas").GetTier("Pipe Distribution System").GetDefaultTraceConfiguration()`,
  then change `Traversability.Barriers` (`UtilityNetworkAttributeComparison`,
  `UtilityCategoryComparison`), `Filter`, `Functions` or `Propagators`.
- **Isolation** needs filter barriers, either in the filter or as `FilterBarriers`
  on the parameters. `IncludeIsolatedFeatures` also returns what loses service.
- Geometry results need Enterprise 10.8.1+, or SDK 200.1+ for a mobile geodatabase.

## Associations in a form

The toolkit's **FeatureFormView** shows and edits associations when the layer's
form has an element of type `utilityNetworkAssociations`:
- Add it with Form Builder (Map Viewer or Field Maps Designer), or in the layer's
  `formInfo` JSON, with `associationTypes` of `connectivity`, `container`,
  `content`, `structure` or `attachment`.
- When adding, the form offers only candidates that **network rules** allow.
- Deleting removes the link, not the feature.
- For an online service call `ServiceGeodatabase.ApplyEditsAsync()` afterwards,
  or nothing reaches the server.
- Without the element, no associations appear.

## Offline: two workflows

| | Edit and trace | Trace only (read-only) |
|---|---|---|
| Service | Editable, Sync on | A second service from the same data with editing off |
| Sync direction | Bidirectional | Download |
| Licence | Advanced Editing | None needed for tracing |
| After sync | You run validation | Sync runs validation for you |

**Capability check first** (`ServiceGeodatabase.ServiceInfo`, then its sync
capabilities):

| Flag | Meaning |
|---|---|
| `SupportsUtilityNetworkSystem` | Edit offline, no tracing |
| `SupportsUtilityNetworkTopology` | Trace offline, no editing or sync |
| `SupportsUtilityNetworkTopologySync` | Trace, edit and sync |
| `SupportsUtilityNetworkTopologySyncDownloadOnly` | Read-only replica that can refresh |

**Download:** `OfflineMapTask.CreateAsync(map)`,
`CreateDefaultGenerateOfflineMapParametersAsync(area)`, `GenerateOfflineMap(...)`.
**Sync:** `OfflineMapSyncTask`, `CreateDefaultOfflineMapSyncParametersAsync()`,
set `ReconcileBranchVersion = true` to pull DEFAULT changes during sync, then
check `result.HasErrors` and each layer result.

**Why a device does not see other people's edits:** the offline geodatabase is
tied to its own branch version on the server. Changes in DEFAULT arrive only
after that branch is **reconciled**, by the app during sync or by a server job.

Server prerequisites (service territory, replica tracking, one version per
downloaded map, Enterprise 11.3 plus Patch 1 or a later network management
release) are the same as in `apps/01-field-maps-and-offline.md`.

## Validate

`UtilityNetwork.ValidateNetworkTopology(extent)` returns a **job**. It does
nothing until started, and works online and offline. Edits and replayed server
changes both create dirty areas, so validate after a local edit **and** after a
sync. If a trace errors on a dirty area with consistency checking on, validate
and retry.

## Common mistakes

| Mistake | Result |
|---|---|
| Reusing a 200.x licence string in 300.x | Licence fails: strings are tied to the major version |
| Expecting telecom domain networks | Not supported |
| Forgetting `ApplyEditsAsync` | Edits stay on the device |
| Creating the validation job but not starting it | No validation, no error |
| Upgrading Enterprise to 11.4 for offline work | Esri says it lacks some offline fixes: use 11.5 or later |
| Assuming attribute rules run offline | Not included before Enterprise 11.5 |

## How to answer

1. Confirm that Field Maps cannot already do the job; it needs no code.
2. Ask for the SDK, SDK version, Enterprise release, UN version, and online or offline.
3. Give the .NET shape and say which names change in Kotlin or Swift.

## Sources
- https://www.esri.com/arcgis-blog/products/developers/announcements/whats-new-in-arcgis-maps-sdks-for-native-apps-300-1
- https://www.esri.com/arcgis-blog/products/developers/announcements/whats-new-in-arcgis-maps-sdks-for-native-apps-300-0
- https://developers.arcgis.com/net/utility-network/trace-configuration/
- https://developers.arcgis.com/net/utility-network/trace-parameters/
- https://developers.arcgis.com/net/edit-features/explore-associations-using-toolkit/
- https://www.esri.com/arcgis-blog/products/utility-network/announcements/offline-utility-networks-in-arcgis-maps-sdks-for-native-apps-part-4
