# Utility Network — Creation, Configuration, Attributes, Categories & Rules (Deep Reference)
*Source: ArcGIS Pro Help + Tool Reference, "Utility Network" book*

> Last reviewed: 2026-10-16 (Pro 3.7 / Enterprise 12.1 / UN dataset v8)

## Create a utility network

**`Create Utility Network`** geoprocessing tool creates the utility network
dataset in a feature dataset (and implicitly creates the structure network
alongside it, since the structure network is shared infrastructure).

**Prerequisites:**
- An existing **feature dataset** to hold the network.
- An existing **m- and z-enabled polygon feature class** to serve as the
  **service territory** feature class — its extent defines the network's spatial
  extent. Must live in the same input feature dataset (and use the dataset's
  spatial reference).
- The **Utility Network Version** parameter offers Compatible (default),
  Current, 8, 7, 6 and 5. Compatible creates the latest version compatible with
  the current deployment (single-user: follows Pro; enterprise: follows the
  federated ArcGIS Enterprise release). Current creates the latest version
  compatible with the current Pro release. Esri's dataset administration page
  states that at Pro 3.7 / Enterprise 12.1 both Compatible and Current still
  create version 7 and that version 8 (mainly for telecom domain networks) must
  be chosen explicitly. ArcGIS Server must be federated with Portal for ArcGIS.
- Enterprise geodatabase: the connection must be a database-authenticated user.
  The owner cannot be an operating-system-authenticated user, a database
  administrator, or the geodatabase administrator account. Minimum geodatabase
  version is 10.8.1.2.6 (UN version 6 or earlier) or 11.2.0.3.2 (UN version 7
  or later).
- Enterprise: sign in to an active portal account with publishing privileges
  (the default Publisher role has them) that is licensed with the **ArcGIS
  Advanced Editing** user type extension. The account is recorded as the
  **portal utility network owner** in network properties.

**Supported geodatabases:** enterprise, file, or mobile geodatabase. For
enterprise geodatabases, the underlying DB platform must meet the minimum
ArcGIS Enterprise support level. Supported platforms: **SQL Server, Oracle,
PostgreSQL, SAP HANA**.

**Steps in Pro:** Analysis tab → Geoprocessing group → Tools → search "Create
Utility Network" → run with the feature dataset + service territory inputs.

## Configure a utility network — the full workflow

Per Esri's own "Configure a utility network" topic, manual configuration
(as opposed to using Utility Network Foundations templates or the Migration
Wizard) involves these ordered steps:

1. **Add domain network(s)** — specify tier definition (partitioned/hierarchical)
   and subnetwork controller type (source/sink).
2. **Add subtypes / asset groups & asset types** on each feature class (via
   standard geodatabase subtype + attribute domain mechanisms — `ASSETGROUP` is
   the subtype field, `ASSETTYPE` is domain-constrained beneath it).
3. **Set edge connectivity** for line features (whether/how lines snap and
   connect at non-endpoint vertices — "midspan" connectivity).
4. **Set a terminal configuration** on devices/junction objects that need it.
   For a device/junction object to act as a subnetwork controller in a
   **partitioned traditional domain network**, its terminal configuration needs
   a **minimum of two terminals, with at least one configured as upstream**
   (and correspondingly at least one downstream).
5. **Create rules** — network rules at the asset group/asset type/terminal
   level (see "Network rules" below). Network topology **cannot be enabled**
   until rules exist.
6. **Create and assign network attributes** — see below. Note the built-in
   `LIFECYCLESTATUS` field/attribute pattern: preconfigured with an attribute
   domain for values like *Proposed* / *In service*, usable as a **network
   attribute filter** in a connected trace's traversability expression (e.g.,
   "only trace through in-service features").
7. **Create a Network Attribute**, **Set a network attribute** (assign the
   attribute you defined to specific feature classes/fields).
8. **Create and assign network categories** — tag asset group/asset type
   combinations with system-provided or user-defined categories (see below).

Steps 6–8 can be scripted via geoprocessing tools/arcpy for repeatability
across environments (dev → staging → production schema promotion).

## Network attributes (deep dive)

A network attribute models a characteristic of an asset with more than one
possible state (classic examples: **phase** on electric, **pressure** on
gas/water). Used for two advanced mechanisms:
- **Attribute propagation** — during a trace, calculated values propagate from
  one feature to the next along the traversal path.
- **Attribute substitution** — see below.

### Data types and their supported options
| Attribute Type | In Line | Apportionable | Nullable | Substitution |
|---|---|---|---|---|
| Short | ✅ (needs domain) | — | ✅ | — |
| Long | ✅ (needs domain) | — | ✅ | ✅ (only when In Line is off) |
| Double | — | ✅ | ✅ | — |
| Date | — | — | ✅ | — |
| Big integer *(UN version 7+ only)* | — | — | ✅ | — |

**Apportionable is Double-only.** Esri: "Only Double attributes can be set as
apportionable." It splits the value across the edge elements of one line
feature by each edge's percentage along the original feature (junction classes
may carry the attribute, but only line features are apportioned). Do not offer
Short or Long as apportionable.

- **In Line** — persists the attribute's value packed directly into the network
  topology's internal bitset representation (fast to read during a trace) rather
  than requiring a separate field lookup. Only available for **Short/Long**
  integer types. Requires an **attribute domain** to compute the bit size:
  ```
  bit_size = ceiling(log2(max_domain_coded_value + 1))
  ```
  Nullable In-Line attributes require **one additional bit**. The domain must
  be a coded value domain with sequential codes starting at 0, the same domain
  must be set on the field, and field values must be positive. The topology has
  64 bits for In Line attributes in total; user-defined In Line attributes get
  25 bits (datasets created in Pro 3.0+; 21 bits for 2.9, 20 bits for 2.8 and
  earlier).
- **Substitution** — only settable **True** for **Long, out-of-line** network
  attributes. Lets a feature dynamically remap propagated values as a trace
  passes through it (see "Attribute substitution" below) instead of physically
  editing every downstream feature's attribute. The `Network Attribute to
  Substitute` must be an in-line integer attribute of 8 bits or fewer.
- Esri: "You can only assign network attributes that do not allow nulls to
  fields that are not nullable"; the field data type must also match, and an
  attribute maps to one field per class.
- One network attribute can be assigned across **multiple feature
  classes/tables**.

### Attribute substitution mechanics
- Configured via `Add Network Attribute` with `Substitution=True` and a
  `Network Attribute to Substitute` pointing at the target bitset attribute.
- Computationally: substitution maps **each bit** of the target bitset network
  attribute to a new bit — e.g., remapping "phase" so a single device can
  present a different phase value downstream without editing every feature.
- Applied per-tier via the asset type's **attribute substitution** network
  category; the default/standard substitution definition for a tier is set with
  **Set Subnetwork Definition**; can be overridden per-operation via
  ModelBuilder or Python.
- The final propagated (and substituted, if applicable) value writes to the
  attribute's designated **Propagated Attribute field** (e.g., a
  `phaseenergized` field in Esri's worked example).

### Inspecting network attributes via arcpy (read-only reporting pattern)
```python
import arcpy
UN = r"C:\MyProject\databaseConn.sde\mygdb.USER1.Naperville\mygdb.USER1.ElectricNetwork"
d = arcpy.Describe(UN)
for na in d.networkAttributes:
    print(f"ID: {na.Id}")
    print(f"Name: {na.name}")
    print(f"Network Attribute To Substitute: {na.networkAttributeToSubstitute}")
    print(f"Data Type: {na.dataType}")
    print(f"Field Type: {na.fieldType}")
    print(f"Usage Type: {na.usageType}")
    print(f"isEmbedded: {na.isEmbedded}")        # roughly corresponds to "In Line"
    print(f"isApportionable: {na.isApportionable}")
    print(f"isOverridable: {na.isOverridable}")   # Esri: not used in the current release; ignored
    print(f"isSubstitution: {na.isSubstitution}")
    print(f"Domain name: {na.domainName}")
```
This `arcpy.Describe(utility_network).networkAttributes` pattern is the
general approach for auditing/documenting an existing network's schema —
useful for building any "explain this network's configuration" tooling.

## Network categories (deep dive)

A network category is a **tag** applied to specific asset group/asset type
combinations (not whole feature classes) — used by **Update Subnetwork,
Export Subnetwork, Verify Circuits, Export Circuits, and Trace** to decide
which features are considered.

- **System-provided categories** exist by default per network type and
  **cannot be deleted** (only optionally assigned):
  - Traditional domain network: **Subnetwork Controller**, **Subnetwork Tap**,
    **Attribute Substitution** and **Propagator Resetter** (UN version introduced: verify against the Esri docs for your version).
  - Telecom domain network: **Circuit Location**, **Conflict Container**,
    **Mux/Demux**, **Connector Junction**, **Splitter**, **Edge Unit
    Container**, **Junction Unit Container** and **Unit Identifiable**.
- **User-defined categories** (e.g., "Protective," "Disconnect") are created
  with `Add Network Category` and have **no limit** on how many can apply to
  one asset group/asset type combination (e.g., a fuse can be both
  "Disconnect" and "Protective" simultaneously).
- Assignment tool: **`Set Network Category`** — replaces the *entire* category
  set for that asset type (pass an empty/omitted list to unassign all).
  ```python
  import arcpy
  arcpy.un.SetNetworkCategory(
      "Utility Network", "ElectricDistribution",
      "ElectricDistributionDevice", "Fuse", "Air Powered",
      ["Disconnect", "Protective"]
  )
  ```
- **Topology state**: `Add Network Category` needs topology **disabled**.
  `Set Network Category` needed that before Pro 3.8; from Pro 3.8 it runs in
  either state and can mark features dirty (`pro-help/12-*.md`).
- **Subnetwork Controller category gotcha**: only assignable on
  **traditional** domain networks, on the **device feature class or junction
  object table**. In a **partitioned** traditional domain network, the target
  asset type must *already* have a directional terminal configuration with
  **at least one upstream and one downstream terminal** before the category
  can be assigned — this is a common configuration-order trap (people try to
  assign the category before configuring terminals and the option doesn't
  appear in the UI dropdown at all).

## Network rules (deep dive)

Rules are the mechanism that actually constrains **which asset group/asset
type combinations are allowed to connect or associate**, on top of the
broader "feature restrictions" (which define which relationship types are
even structurally possible, e.g., only Device/Junction can have terminals).
**Network topology cannot be enabled without at least one rule present.**
Before Pro 3.8 rules can only be added or removed with topology **disabled**;
from Pro 3.8 topology may stay enabled and affected features become dirty
(`pro-help/12-*.md`).

### `Add Rule` — Rule Type options
| Rule Type | From parameter represents | To parameter represents | Notes |
|---|---|---|---|
| **Junction-junction connectivity** | A junction/junction object | Another junction/junction object | Point-to-point connectivity association |
| **Junction-edge connectivity** | Junction/junction object | Line feature | Coincident-geometry connectivity, or connectivity association for edge objects |
| **Edge-junction-edge connectivity** | A line | Another line | Requires a **Via Table** (the junction/junction object the two edges connect through) — 3 classes participate |
| **Containment** | The **container** | The **contents** | From = container, To = contents |
| **Structural attachment** | The **structure** | The **attachment** | From = structure feature/object, To = attached feature/object |

### Key parameters
- `From Table` / `From Asset Group` / `From Asset Type` — for containment and
  structural attachment rules, `From Table` **must** be the container or
  structure network feature.
- `To Table` / `To Asset Group` / `To Asset Type` — the other side of the
  relationship.
- `From Terminal` / `To Terminal` — **required** when the asset type in that
  role has terminals (e.g., specify "high-side" as the From Terminal when
  defining how a transformer connects upstream). These parameters are
  **inactive/disabled** for structural attachment and containment rule types
  (those associations are not terminal-aware, consistent with the structure
  network reference above).
- `Via Table` / `Via Asset Group` / `Via Asset Type` — **only** used for
  **Edge-junction-edge connectivity** rules, since that rule type requires
  three participating classes (edge–junction–edge).

### Practical implication for trace/edit troubleshooting
If a feature "won't connect" to a neighboring feature in the editor, or a
trace unexpectedly stops/skips a feature, the root cause is very often: (a)
a missing `Add Rule` entry for that specific asset-type-to-asset-type pairing,
or (b) a `From Terminal`/`To Terminal` mismatch on a terminal-bearing device.
Both are administrator configuration operations — they cannot be
fixed by editing feature data alone.

## Sources

- https://pro.arcgis.com/en/pro-app/3.6/tool-reference/utility-networks/create-utility-network.htm
- https://doc.esri.com/en/arcgis-pro/latest/tool-reference/utility-networks/create-utility-network.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/utility-network-dataset-administration.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/about-network-categories.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/create-a-utility-network.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/network-attributes.html
- https://pro.arcgis.com/en/pro-app/3.6/tool-reference/utility-networks/add-network-attribute.htm
- https://pro.arcgis.com/en/pro-app/3.6/tool-reference/utility-networks/add-rule.htm
- https://pro.arcgis.com/en/pro-app/3.6/tool-reference/utility-networks/set-network-category.htm
