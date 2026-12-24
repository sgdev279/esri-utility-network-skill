# Utility Network — ArcGIS Field Maps and Offline Work (Deep Reference)
*Sources: Esri Field Maps help "Prepare utility networks" and "Work with utility networks" (2026.3, modified 2026-11-18), Esri blog on offline utility networks part 4; full list at the end.*

> Last reviewed: 2026-12-24 (Field Maps 26.3 / Enterprise 12.2 docs)

Use this for "can our crews see, trace or edit the network on a phone?",
"how do we take the UN offline?" and "why can't Field Maps do X?".

## What Field Maps can and cannot do

| Task | Online | Offline | Notes |
|---|---|---|---|
| View network features and pop-ups | Yes | Yes | Electric, gas, water, storm water, wastewater |
| View associations (connectivity, containment, attachment) | Yes | Yes, both offline capability sets include it | Enterprise 10.8+; associations pop-up element needs 11.5+ |
| Run named traces | Yes | **Yes**, if the map's offline capability includes trace | Enterprise 10.9+, Pro 2.7+ to author |
| Edit geometry and attributes | Yes | Yes | Enterprise 11.2+ and the **Advanced Editing** user type extension |
| Create or delete **associations** | **No** | **No** | Do it in Pro, Web Editor or a custom app |
| Connectivity-based snapping, UN editing tools | No | No | |
| **Telecom domain networks** | **No** | **No** | Even when the dataset is v8 |

**Dataset versions.** The Field Maps help (2026-11-18) lists UN versions **3 to
8**. ArcGIS Pro's compatibility page (2026-10-12) still says Field Maps does not
support v8 with Enterprise 12.1. The Field Maps page is newer and is the
product's own. Even so, test on the exact app build before upgrading a
production network to v8.

UN layers are not supported in ArcGIS Online. The service must be on Enterprise.

## Tracing in the app

- Runs **named trace configurations** made in Pro and shared with the web map.
  Types: upstream, downstream, isolation, subnetwork, connected, loops. Path and
  circuit traces are not on Esri's list.
- Can start from a terminal, a point or a place along a line.
- Results: selection, aggregated geometry and function values (customer count, load).
- **Limit:** a selection result holds at most **1,000 elements**; raise it with
  the `maxTraceResults` MDM parameter. For large subnetworks use aggregated
  geometry instead.
- **Dirty areas:** for users who have the Advanced Editing extension, topology is
  validated during the trace. A viewer without it gets no such validation, so two
  people can see different results from the same start point.
- On Enterprise 11.1 or earlier, workers need the Utility Network user type
  extension to trace.

## Preparing the map (order matters)

1. **Pro:** configure the network; add **display filters** (Pro 2.9+) so content
   hidden inside containers does not clutter the map.
2. **Pro:** use **subtype group layers and tables**, which Esri recommends for UN
   data in Field Maps. Each asset group gets its own visibility, pop-up and form.
3. **Pro:** create named trace configurations and **share them with the web map**.
   A configuration that is not shared does not appear in the app.
4. **Pro:** share the web map to Enterprise.
5. **Map Viewer:** configure pop-ups and forms. Adding the **associations
   element** to a pop-up lets you choose types, layers and preview count.
   Trade-off: that layer loses the **Contents** and **Container** actions.
6. **Field Maps Designer:** set which version the map uses and the offline options.

## Choosing the version for connected editing

The map author picks the branch version the app connects to and can offer a short
list for workers to switch between.

| Pattern | Version access | Good for |
|---|---|---|
| Read-only | Protected | Viewing and tracing |
| One version per worker | Private, worker owns it | Accountability and clean QA |
| One version per job | Public | Several people on one project, editing at the same time |

Set **DEFAULT to Protected** so nobody edits it by accident. Field edits still
need reconcile and post in Pro or a web app.

## Offline

**1. Choose the capability** (Offline settings in Field Maps Designer, or
"Offline: Advanced Options" in the map item settings, option **Utility Network
Offline Capabilities**):
- *Edit features and view associations*: smaller download, no tracing
- *Trace and edit features, and view associations*: also downloads topology

**2. Choose version creation** when publishing:

| Setting | Edits sync to | Use when |
|---|---|---|
| None | `sde.DEFAULT` directly | Rarely right for a UN: no review step |
| Create a version for each downloaded map | A private version per download, reconciled during sync | Normal choice: QA, then post |

**3. Service prerequisites** (Esri's offline series, native SDK view; the same
service rules apply):
- Publish with **Sync** and **Version Management** enabled.
- Include the **service territory** layer in the map. It is not added
  automatically with the UN and offline fails without it.
- Enable **replica tracking** on every layer.
- Enterprise **11.3 with the Offline Utility Network Patch 1**, or a later network
  management release (11.5, 12.1). Esri advises against 11.4 for this.
- Attribute rules are not included in offline geodatabases before Enterprise 11.5.

**4. After the crew returns:** sync, then a data steward validates, checks errors,
adds associations, updates subnetworks if needed, reconciles and posts.

## What a field edit does to the network

| Edit | Creates a dirty area? |
|---|---|
| Create, move or delete a network feature | Yes |
| Change a field used as a network attribute (phase, device status) | Yes |
| Change any other attribute (serial number, inspection date) | No |
| Edit a non-network layer in the same map | No |

So an inspection app that writes condition notes is low risk. An app that lets
crews open and close valves changes trace results as soon as it is validated.

## Problems and causes

| Symptom | Likely cause | Fix |
|---|---|---|
| No Trace tool on a feature | Named configurations not shared with the web map; map was not published from Pro with the UN | Share the configurations from Pro and republish |
| Trace shows only part of the network | 1,000-element cap | Aggregated geometry output, or raise `maxTraceResults` |
| Cannot trace offline | Map uses the edit-and-view capability set | Change the offline capability and download again |
| Cannot take the map offline | Service territory missing; Sync off; replica tracking off | Fix the prerequisites, republish |
| Editing unavailable | No Advanced Editing extension; version is Protected; Enterprise older than 11.2 | Licence, version access or upgrade |
| Contents / Container actions missing | An associations element is configured in the pop-up | Use the element, or remove it |
| New pole and transformer are not associated | Field Maps cannot create associations | Associate in Pro or Web Editor, or generate with attribute rules |
| App cannot open the network after an upgrade | App older than the dataset version, or a telecom domain network | Update the app; keep telecom out of the field map |

## How to answer

1. Ask: view, trace or edit? Online or offline? Enterprise release and UN version?
2. If they need to create **associations** in the field, Field Maps is the wrong
   tool. Offer a native app (`native-sdk/01-native-maps-sdks.md`) or an office step.
3. Recommend the per-download version workflow for any crew editing.
4. For offline tracing, confirm the service prerequisites before anything else.

## Sources
- https://doc.esri.com/en/arcgis-field-maps/latest/prepare-maps/prepare-utility-networks.html
- https://doc.esri.com/en/arcgis-field-maps/latest/use-maps/utility-network.html
- https://www.esri.com/arcgis-blog/products/field-maps/field-mobility/whats-new-in-arcgis-field-maps-november-2026
- https://www.esri.com/arcgis-blog/products/utility-network/announcements/offline-utility-networks-in-arcgis-maps-sdks-for-native-apps-part-4
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/utility-network-compatibility.html
