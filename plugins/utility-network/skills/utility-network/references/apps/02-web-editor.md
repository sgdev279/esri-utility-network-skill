# Utility Network — Editing in ArcGIS Web Editor (Deep Reference)
*Sources: ArcGIS Web Editor 12.2 requirements; Esri two-part blog series on UN editing in Web Editor (tested on Enterprise 11.5 / Pro 3.5); full list at the end.*

> Last reviewed: 2026-12-24 (Enterprise 12.2 docs; workflow steps from the 11.5-era series)

ArcGIS Web Editor is Esri's ready-made browser editor that ships with
Enterprise. **Check it before building a custom editing portal**: it already
creates features from group templates, works in branch versions, validates,
shows and edits associations, and traces.

## What it does for a utility network

| Capability | Notes |
|---|---|
| Create and edit features | Snapping on all layers |
| **Group and preset templates** | One drawn line can create the conductor, the poles and the attachments |
| Branch versions | Create, open and set access; DEFAULT edits are live |
| Validate | By current extent, from the utility network toolbar |
| Associations | Created by templates; shown on the map; viewed per asset. An **Associations** form element lets users view and edit them |
| Trace | Named trace configurations assigned to the map |
| Dirty areas | Visible if the map author adds the layer |

## Requirements

- Enterprise (Windows, Linux or Kubernetes). Not ArcGIS Online UN data, because
  UN services live on Enterprise.
- User type Creator, Professional or Professional Plus, with an editing role.
- **Advanced Editing** user type extension for UN editing.
- **Version Management** privilege to manage versions.
- Layers published with version management enabled.
- Browser with WebGL2, at least 1024 px wide: a desktop tool, not a phone tool.

## Setup checklist

1. **Server Manager:** UN service, Capabilities, Feature Access, tick **Shared
   Template Editing**, Save and Restart. The service restarts, so do it when idle.
2. **Pro:** build an editing map with **subtype group layers**, symbology,
   pop-ups, display filters and templates. Subtype group layers can only be added in Pro.
3. **Pro:** run **Store Templates** (find it with Command Search). Templates are
   saved in the enterprise geodatabase so web clients can read them. Delete
   unwanted ones (dirty areas, subnetline) with Manage Templates.
4. **Pro:** share as a web map. Error **00230** means a projection mismatch: use
   Web Mercator or a custom basemap. Each *Share as Web Map* creates a **new item**;
   use **Save Web Map** to update, and tick *keep existing forms* or the Map
   Viewer forms are lost.
5. **Map Viewer:** confirm the network under Map Properties; add **dirty areas**
   and move them to the bottom; **Configure traces**; build forms and add the
   **Associations** element.
6. **Web Editor:** open the map. You should see the Versioning tab and the
   Utility Network tools icon. If not, revisit steps 2 to 5.

## A normal edit session

Open the map, create or open a named version, turn on snapping, pick a group
template, draw, complete attributes, validate the current extent, save, check
associations, run a trace, then reconcile and post.

## Web Editor, custom JS app or Pro?

| Need | Choose |
|---|---|
| Standard office editing in a browser, no code | **Web Editor** |
| Guided workflow, own business rules, other systems (work orders, SAP), restricted screens | Custom JS app: `js-api/07-building-a-web-editing-app.md` |
| Network configuration, bulk edits, error resolution, migration, diagrams editing | **ArcGIS Pro** |
| Field work on a phone | Field Maps: `apps/01-field-maps-and-offline.md` |

Not confirmed in the sources read: modifying terminal connections, updating
subnetworks or resolving conflicts in Web Editor. Check the help for the
person's release.

## Problems and causes

| Symptom | Cause |
|---|---|
| Group templates do not appear | Shared Template Editing off, or Store Templates not run |
| Utility network tools icon missing | The map does not contain the UN layer |
| No traces offered | Not configured in Map Viewer, or no named configurations exist |
| Forms vanished after a Pro update | Saved without *keep existing forms* |
| Cannot create a version | Missing Version Management privilege |
| Edits refused | No Advanced Editing extension, or the version is Protected |

## Sources
- https://doc.arcgis.com/en/web-editor/12.2/get-started/requirements.htm
- https://www.esri.com/arcgis-blog/products/web-editor/electric-gas/edit-a-utility-network-with-arcgis-web-editor
- https://www.esri.com/arcgis-blog/products/web-editor/electric-gas/configure-utility-network-editing-in-arcgis-web-editor
