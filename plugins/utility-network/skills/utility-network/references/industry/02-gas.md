# Utility Network — Gas and Pipeline Networks (Industry Guide)
*Sources: Esri Gas and Pipeline Referencing Utility Network Foundation page and change log, Pro help on tiers, Esri blogs on gas subnetworks, isolation and pressure networks; full list at the end.*

> Last reviewed: 2026-12-24 (Gas and Pipeline Foundation 4.0, March 2026, based on UPDM)

The Foundation uses Esri's **Utility and Pipeline Data Model (UPDM)**. Its online
data dictionary could not be read in this review (it needs a browser), so exact
codes here are limited to those in the published change log. **Read the person's
own domains before writing code.**

## The network in one table

| Property | Gas |
|---|---|
| Domain network tier definition | **Hierarchical**: a pipe can be in a system, a pressure zone and an isolation zone at once |
| Direction | **Source** |
| Topology type | **Mesh only** (hierarchical tiers support nothing else) |
| Class prefix in the Foundation | `Pipeline` (`PipelineDevice`, `PipelineLine`, `PipelineJunction`, `PipelineAssembly`) |

## Tiers

| Tier | What it is | Controllers in Esri's example |
|---|---|---|
| **System** | Gathering, transmission or distribution system | Wellheads (Outlet), compressors (High Pressure Out), town border station meter (outlet) |
| **Pressure** | Zone held at one pressure | District regulators, **Low Pressure Out** terminal |
| **Isolation** | Area closed off by a known set of valves | Critical valves around the area |
| **Cathodic Protection** | Electrically continuous steel protected together | Protection source such as a rectifier or anode (check your configuration) |

Isolation zones sit inside pressure zones, which sit inside systems. Cathodic
protection crosses those boundaries, because it follows **metal**, not gas flow.

Every controller needs at least two terminals. Work from the network edges
inward, or a large zone absorbs the small ones inside it.

## Attributes that decide how traces behave

| Attribute | Role |
|---|---|
| Device status | Closed valve stops gas |
| **Asset State** (4.0) | New inline attribute used by the tier definitions |
| CP traceability | Whether a feature conducts for cathodic protection. Plastic pipe and insulated fittings break the zone |
| Operable, Accessible | Isolation filters: a valve that cannot be turned is no use |
| Odorized, Piggable | Output filters and reports |

**Foundation 4.0 changes (March 2026):** *Lifecycle Status* renamed **Asset
Lifecycle Status**; new **Asset State** field; rules adjusted for connectivity;
Generate Asset ID attribute rules removed in favour of template attribute rules.
Note that the electric and water Foundations renamed the same field to *Asset
State*, so the names do **not** mean the same thing across industries.

Asset group codes confirmed in the 2.0 change log: PipelineDevice Excess Flow
Valve 1, Grounding Point 4, Relief Valve 5, Decoupler 53; PipelineLine Storage
Pipe 8, CP Cable 52, Linear Anode 53, AC Mitigation Wire 54; PipelineJunction
Flange 5, Tap 25, Pipe Bend 30; PipelineAssembly Cathodic Assembly 11.

## Isolation trace: the one people ask for

1. Trace type **Isolation**, tier **Pressure** (area that loses pressure).
2. **Filter barrier** (mandatory): the isolating category, plus Operable = true,
   Accessible = true and, if you share assets, Owned By = you.
3. **Include isolated features** to list customers. Without it you get only valves.
4. Lines not split at the valve are returned whole and overstate the area: use
   **aggregated geometry**.
5. Add functions: count of service points, total pipe length.

**Two-way feed:** pressure networks are meshed, so the answer often includes
several valves. If one is inoperable, run again with that valve filtered out to
get the next ones.

**Safety:** a trace result is planning support. It reflects the mapped normal
state, may be out of date, and does not replace the control room or the written
emergency procedure. Say this whenever the answer could be used to operate valves.

## Questions and the trace that answers them

| Question | Trace | Key settings |
|---|---|---|
| Which valves isolate this leak? | Isolation | Tier Pressure; filter barrier as above |
| How many customers are affected? | Isolation with isolated features | Output service types; count |
| Which regulators feed this zone? | Subnetwork controller | Tier Pressure |
| What is in this CP zone? | Subnetwork | Tier Cathodic Protection |
| Where does the CP zone break? | Connected | Barrier: CP traceability is not traceable |
| Which plastic pipe has a risky vintage? | Subnetwork, then query | Material and install date output conditions |

## Typical gas problems

| Symptom | Usual cause |
|---|---|
| Two pressure zones merge | Regulator bypass drawn open, or the regulator is connected on the wrong terminal |
| Zone includes only the station | Controller set on the inlet terminal |
| CP zone leaks into the next | Insulating fitting not marked as non-traceable |
| Isolation returns nothing | Filter barrier missing, or valves lack the category |
| Update Subnetwork is slow | Large mesh, plus containers and structures being updated. The Foundation switched these off in all tiers |

## Pipeline Referencing

Linear referencing for transmission pipelines (routes, stationing, class
locations) uses **Pipeline Referencing**, a separate extension for Pro and
Enterprise that can work with the same Foundation. It is not part of the UN, so
route and calibration questions need that documentation.

## Sources
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-gas-and-pipeline-referencing-utility-network-foundation.htm
- https://doc.arcgis.com/en/arcgis-solutions/11.5/reference/pdf/GasAndPipelineReferencingUtilityNetworkFoundationChangeLogv2.pdf
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/network-hierarchies-with-tiers.html
- https://www.esri.com/arcgis-blog/products/utility-network/electric-gas/creating-gas-subnetworks
- https://www.esri.com/arcgis-blog/products/utility-network/data-management/isolating-arcgis-utility-network
- https://community.esri.com/discussion/1593831/pressure-networks-advanced-configuration
- https://community.esri.com/discussion/887393/managing-cathodic-protection-with-updm-2019-the-basics
