# Utility Network — What Changed in Pro 3.8, Enterprise 12.2, JS SDK 5.2 and Field Clients (Deep Reference)
*Sources: Esri "What's new in ArcGIS Pro 3.8", Pro 3.8 tool pages, REST "What's new" (12.1, 12.2), JS SDK 5.2 types and release notes, Field Maps help (2026-11-18), Native Maps SDK 300.0/300.1 posts; full list at the end.*

> Last reviewed: 2026-12-24 (Pro 3.8 / Enterprise 12.2 / JS SDK 5.2 / Field Maps 26.3 / Native SDK 300.1)

**This file wins.** Most other files were reviewed against Pro 3.7 / Enterprise
12.1. Where one of them disagrees with this file about a 3.8 or 12.2 behaviour,
use this file. For someone on an older release, use the older behaviour.

## Which release is which

| Product | Release | Date | Role for the UN |
|---|---|---|---|
| ArcGIS Pro 3.7 + Enterprise 12.1 | 2026 **network management release** | May 2026 | Dataset v8, telecom domain network, Path trace |
| Native Maps SDKs 300.1 | | 2026-08-05 | v8 support for non-telecom networks |
| ArcGIS Pro 3.8 | | November 2026 | Configuration tools run with topology enabled, Force update |
| JS SDK 5.2 | 5.2.0 on npm 2026-11-05 | | Trace subcomponents |
| Field Maps 26.3 | | 2026-11-10 | Help now lists UN versions 3 to 8 |
| Enterprise 12.2 | | 2026-11-17 | REST `force`, `failureNetworkFeatures`, trace default change |

No new UN **dataset version** was found with Pro 3.8 / Enterprise 12.2. Version 8
is still the newest and version 7 is still what "Compatible" and "Current" create.

## 1. Configuration tools that now run with topology enabled (Pro 3.8)

Before 3.8, changing almost any network definition meant: stop the service,
disable topology, change it, enable topology over the whole network. Pro 3.8
lets eight tools run while topology stays **enabled**:

| Tool | What happens with topology enabled | Conditions Esri states |
|---|---|---|
| **Add Rule** | Affected features become dirty; the tool warns with a dirty-area count | Exclusive schema lock; stop the service, then restart it and all clients |
| **Delete Rule** | Listed as allowed in "What's new"; the tool page copy read for this review was still the 3.7 text | Verify on the 3.8 tool page |
| **Import Rules** | Features of the common asset type that has the fewest features become dirty | Every rule in the CSV must share at least one asset type (from, to or via), or the tool errors. Same lock and restart steps |
| **Set Association Role** | No dirty-area note on the page | Owner connections |
| **Set Edge Connectivity** | Affected features become dirty, with a count | Default version |
| **Set Network Category** | Dirty when you add or remove a **system** category, or a user category used in a tier's barriers or summaries when that tier has Manage IsDirty on | Default version |
| **Set Subnetwork Definition** | Either state allowed | Default version |
| **Set Terminal Configuration** | Allowed **only** if the asset type has no rules and no Subnetwork Controller category; otherwise disable topology first | Default version |

What did **not** change:
- Enterprise still needs **both owners**: a database connection as the database
  utility network owner, and the portal utility network owner signed in.
- Named versions see a rule change only after you **reconcile** them and
  validate the dirty areas.
- Not on the 3.8 list, so treat them as still needing topology disabled: Add
  Domain Network, Add Telecom Domain Network, Add Tier, Add Tier Group, Add
  Terminal Configuration, Add Network Category, Add Network Attribute, Set
  Network Attribute, Upgrade Dataset, Apply Asset Package.

**Is this always better?** No. If a rule touches an asset type with millions of
features, the change creates millions of dirty features. Read the warning count.
For a big change, disabling and re-enabling in a maintenance window can still be
the faster and more predictable route (practitioner guidance, not from Esri).

Esri's pages do not say whether Enterprise must also be 12.2 for these tools.
Check this before promising it to someone on Pro 3.8 with Enterprise 12.1.

## 2. Trace

| Change | Release | Effect |
|---|---|---|
| REST trace `validateConsistency` default is now **`false`** (was `true`) | Enterprise 12.2 | A client that omits the key stops failing on dirty areas and quietly returns results from the old topology. **Send the key explicitly.** Trace Network services changed too |
| `resultTypes` value **`failureNetworkFeatures`** | 12.2, capability `supportsFailureNetworkFeatureResults` | Returns the features that caused a trace to fail |
| **Add Trace Configuration** has Validate consistency off by default | Pro 3.8 | Named configurations created in 3.8 behave differently from those created earlier unless you set it |
| Trace tool result type options: **Aggregated Geometry** can leave out chosen geometry classes; **Paths** returns discovered paths as aggregated geometry | Pro 3.8; Paths needs Enterprise 12.2 for enterprise geodatabases | Path trace only, for the Paths option |
| **Shortest path** deprecated, works until the next major release | Pro 3.7 / 12.1, repeated in 3.8 notes | Use **Path** with Num Paths = 1. Path is not yet supported on every client |

**The upgrade trap.** After an upgrade to 12.2, a web or integration app that
relied on error 002041 to tell users "validate first" will stop getting that
error. Search the code for trace calls without `validateConsistency`. In JS,
`UNTraceConfiguration.validateConsistency` starts as `null`, so an app that
never sets it takes the server's default and is affected.

## 3. Subnetworks

- **Force update.** Pro 3.8 `Update Subnetwork` and REST `updateSubnetwork`
  (`force`, 12.2, capability `supportsForceUpdate`) run on clean, dirty **or**
  invalid subnetworks. Before this, a clean subnetwork was skipped, so refreshing
  names after a definition change meant making it dirty first.
  Enterprise geodatabases need Enterprise 12.2.
- `Update Subnetwork` can run asynchronously on the server for a **single**
  subnetwork, and `Export Subnetwork` supports asynchronous processing.
- REST `exportSubnetwork` responses carry extra export and subnetwork metadata
  (`supportsExportSubnetworkExportInfo`).
- Pro 3.7 improved the **Find Subnetworks** pane: filters for Clean, Dirty,
  Invalid, Deleted and New; select controllers without tracing; delete
  subnetworks with no active controllers.

## 4. Administration and other tools (Pro 3.8 unless noted)

- `Set Network Attribute` has a **Remove assignment** parameter to clear a
  field's assignment.
- Enable, Disable and Validate Network Topology write messages to the
  **Diagnostic Monitor**. Look there first when one of them is slow.
- `Prune Branch History` accepts linear referencing and trace network datasets
  and has an Auto Commit Interval.
- **Change Dataset Schema** moves a dataset to another schema in an enterprise
  geodatabase. Esri's note does not mention UN support: verify before using it on one.
- Calculate Field can **Add as Attribute Rule** (immediate calculation rule).
- PostgreSQL 14.x is no longer supported.
- Diagrams: `Create Diagram` takes a telecom domain name for a circuit;
  `Alter Diagram Template` defines input types (selection, trace locations,
  circuit); `Add Trace Rule` can traverse circuits.
- UN dataset **version 3 is deprecated**; upgrade to 5 or later.
- Pro 3.7: asset groups and asset types can be renamed; `Generate Schema Report`
  and `Compare Schema` (Pro 3.6) help document and diff environments.

## 5. Licensing summary for Pro 3.7+ with named users

| Who | Can do |
|---|---|
| Creator (Pro Basic) | View, query, view diagrams, trace |
| Creator + **Advanced Editing** user type extension | Also validate, edit features and associations, modify terminals, edit and generate diagrams, Error Inspector |
| Professional (Pro Standard) | Also create or change schema and publish |

`pro-help/10-*.md` stays the source of truth for owners and publishing.

## 6. JS SDK 5.2 (and the 6.0 deadline)

- `<arcgis-utility-network-trace-analysis>` can be customised (`actions`,
  `hideActionBar`, the `arcgisTriggerAction` event) and is split into
  subcomponents: `-picker`, `-trace-inputs`, `-trace-configuration-picker`,
  `-trace-locations`, `-trace-results`, `-trace-results-pane` and result items.
- `UtilityNetwork.createTraceLocation(graphic, type)` builds a trace location from
  a feature. `FeatureService` gained `getMoment()` and `getSessionId()`.
- **6.0 is planned for Q1 2027 and removes the widget classes**, including the
  deprecated UN widgets. Move to components now (`js-api/07-*.md`).

## 7. Field and native clients

`apps/01-field-maps-and-offline.md` and `native-sdk/01-native-maps-sdks.md`
replace earlier statements here that field apps cannot use dataset v8 or trace
offline.

## How to answer

1. Ask for the Pro **and** Enterprise release before answering "do I have to
   disable topology?" or "why did my trace stop erroring?".
2. For someone on 3.7 / 12.1, give the old procedure and mention what 3.8 changes.
3. If the release is newer than this file's date, look at Esri's "What's new"
   pages first, since each release has moved UN behaviour.

## Sources
- https://doc.esri.com/en/arcgis-pro/latest/get-started/whats-new-in-arcgis-pro.html
- https://doc.esri.com/en/arcgis-pro/latest/get-started/release-notes.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/add-rule.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/import-rules.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/delete-rule.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/set-association-role.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/set-edge-connectivity.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/set-network-category.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/set-subnetwork-definition.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/set-terminal-configuration.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/update-subnetwork.html
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/trace.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/utility-network-compatibility.html
- https://developers.arcgis.com/rest/services-reference/enterprise/whats-new/
- https://www.esri.com/arcgis-blog/products/utility-network/electric-gas/utility-network-2026
- https://www.esri.com/arcgis-blog/products/arcgis-enterprise/announcements/whats-new-in-arcgis-enterprise-12-2
- https://developers.arcgis.com/javascript/latest/release-notes/
