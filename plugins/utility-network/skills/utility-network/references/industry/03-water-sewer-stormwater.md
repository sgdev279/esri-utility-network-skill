# Utility Network — Water, Sewer and Stormwater Networks (Industry Guide)
*Sources: Esri Water, Sewer and Stormwater Foundation pages and data dictionaries, Esri blogs on water subnetworks, wastewater networks and isolation; full list at the end.*

> Last reviewed: 2026-12-24 (Water Foundation 2.3, March 2026; Sewer Essentials dictionary 2024-06; Stormwater dictionary 11.4)

Three networks that look alike on a map and behave differently. **Read the
person's own domains before writing code**: Foundations are often customised.

## Side by side

| | Water | Sewer | Stormwater |
|---|---|---|---|
| Direction | **Source** | **Sink** | **Sink** |
| Tier definition | Hierarchical (typical, per Esri) | **Hierarchical**, tier group *Sewer Collection* | **Partitioned** |
| Tiers | System, Pressure, District Metered Area, Isolation, Cathodic Protection | 1 *Sewer Collection System*, 2 *Sewershed* | 1 *Stormwater Management Area* |
| Topology type | Mesh | Mesh | Radial, disjoint subnetworks allowed |
| Controllers | Treatment plant, well, bulk meter, tank, pump, PRV | Treatment plant, lift station, overflow, directional manhole | Outlets and similar end points (check yours) |

## Sink networks reverse your intuition

In a sewer, the controller is the **treatment plant at the end**, not the
customer. So:
- **Downstream** runs towards the plant. **Upstream** finds everyone who contributes.
- Rank 1 is the whole collection system. Rank 2 is a sub-basin draining to a lift station.
- Controllers use an **upstream** terminal, because flow enters them.

Esri chooses the plant as controller because plants are few and well mapped,
while sources (houses, infiltration) are many and incomplete.

## Water: tiers and controllers

| Tier | Meaning | Example |
|---|---|---|
| Water System | Area sharing the same sources | Treatment plant *Supply-1*, subnetwork *Naperville Distribution* |
| Water Pressure | Zone kept at one pressure by pumps, gravity or a PRV | Tanks and towers (Port Two), PRV (*Low Pressure Out*) |
| District Metered Area | Metered area for leakage analysis | Bulk meters |
| Water Isolation | Area a known set of valves can close | Boundary valves |
| Cathodic Protection | Protected metal pipe | |

Pressure zones are the hard part: pumps and PRVs have distribution mains on
**both** sides, so nothing in the drawing says where one zone ends. Set
controllers from the edges inward, and select the terminal **before** adding the
device, because the pane defaults to Port One.

**Isolation in water:** use the **Pressure** tier for a short outage. Esri points
out that the System tier includes more features and does not model how tanks
supply an area. For long outages use a hydraulic model.

## Sewer Foundation details (Sewer Essentials)

**Barriers in both tiers:** `P:Device Status` equal 0, or `Lifecycle Status` does
not include any of 6 (that is, not in service (2) and not awaiting removal (4)).

| Class | Asset groups (code) |
|---|---|
| SewerDevice | Check Valve 1, System Valve 2, Relief Valve 3, Service Connection 7, Treatment 15, Cleanout 21, Outlet 22, Grease Trap 30, Manhole 54, Station 55 |
| SewerLine | Gravity Main 1, Force Main 2, Lateral 3, Inverted Siphon 4 |
| SewerJunction / Object | Fitting 20 / Monitoring 1, Pump 2 |

**Terminals:** pressure reducing (High Pressure In, Low Pressure Out), pressure
increasing (Low Pressure In, High Pressure Out), pipe directional (Inlet,
Outlet), pipe bidirectional (Port One, Port Two), and **Directional Manhole**
(Upstream, Upstream 2, Downstream, Downstream 2) with four valid paths. The
manhole paths model two channels crossing in one structure without mixing.

**Network attributes** include upstream and downstream elevation, so a trace or a
report can find pipes that run uphill.

## Stormwater Foundation details

| Class | Asset groups (code) |
|---|---|
| StormwaterDevice | Pump 5, Cleanout 21, Outlet 22, Connection 23, Weir 26, Catch Basin 28, BMP Point 29, BMP Inlet 30, Manhole Channel 32 |
| StormwaterLine | Pipe 4, Open Channel 5, Culvert 6, Linear Drain 7 |
| StructureBoundary | BMP Boundary 401, Storm Lift Station Boundary 404 |

BMP means best management practice (a treatment or infiltration asset). The tier
also has a barrier on features whose `S:Activate Value` is above 0. That appears
to model features that only work in wet weather (our reading, not stated by Esri).

## Changes to know about

- **Water 2.3 (March 2026):** *Lifecycle Status* became **Asset State**;
  *Construction Status* became **Asset Lifecycle Status**; the construction status
  network attribute was removed.
- Water 2.0 renamed the solution from *Water Distribution* to *Water* and removed
  subnetwork **summaries** to speed up Update Subnetwork.
- Foundations support Pro **3.5 or 3.7**. Pro 3.8 was not listed when read.

## Questions and the trace that answers them

| Question | Network | Trace | Key settings |
|---|---|---|---|
| Which valves close for this main break? | Water | Isolation | Tier Pressure; filter: isolating, operable, accessible |
| Who loses water, which hydrants? | Water | Isolation with isolated features | Output services and hydrants; count |
| Where does this spill go? | Sewer, storm | **Downstream** | Tier Collection System or Management Area |
| Where could this contamination come from? | Sewer, storm | **Upstream** | Same tier |
| What does this lift station serve? | Sewer | Upstream, or subnetwork | Tier Sewershed |
| Which source feeds this customer? | Water | Subnetwork controller | Tier System |
| Which pipes slope the wrong way? | Sewer | Not a trace | Compare elevation fields |

## Typical problems

| Symptom | Usual cause |
|---|---|
| Upstream and downstream look swapped | Forgot the network is sink-based, or the controller is on the wrong terminal |
| Two pressure zones merge | Closed boundary valve recorded as open, or PRV on the wrong terminal |
| Sewershed covers the whole city | Lift station is not a controller |
| Force main flow is indeterminate | No directional terminals on the pump; loops |
| Trace crosses at a manhole where pipes only pass | Manhole path left at the default |
| Abandoned pipe is still traced | Lifecycle value outside the barrier, or field renamed after a Foundation upgrade |

## Sources
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-water-distribution-utility-network-foundation.htm
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/other/SewerEssentials_DataDictionary.html
- https://doc.arcgis.com/en/arcgis-solutions/11.4/reference/other/Stormwater_DataDictionary.html
- https://doc.arcgis.com/en/arcgis-solutions/11.5/reference/introduction-to-stormwater-utility-network-foundation.htm
- https://www.esri.com/arcgis-blog/products/utility-network/water/creating-subnetworks-water
- https://www.esri.com/arcgis-blog/products/utility-network/water/utility-network-wastewater-networks/
- https://www.esri.com/arcgis-blog/products/utility-network/data-management/isolating-arcgis-utility-network
