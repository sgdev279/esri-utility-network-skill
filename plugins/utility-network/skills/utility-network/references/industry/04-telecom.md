# Utility Network — Telecom Domain Networks (Industry Guide)
*Sources: ArcGIS Pro 3.8 help on telecom domain networks, Pro SDK ProConcepts Telecom Domain Network, JS SDK telecom guide, REST "What's new" 12.1; full list at the end.*

> Last reviewed: 2026-12-24 (Pro 3.8 / Enterprise 12.2 / UN dataset v8 docs)

Telecom works differently from electric, gas and water. **Forget tiers and
subnetworks: telecom has neither.** It manages **circuits**. REST parameters are
in `rest-api/07-circuits-and-unit-identifiers-telecom.md`.

## Requirements

| Item | Minimum |
|---|---|
| UN dataset | **v8**, chosen explicitly |
| Pro / Enterprise | 3.7 / 12.1 |
| JS SDK | Circuit and unit managers since 4.34; divide and combine since 5.1 |
| Field Maps, native SDKs | **Telecom not supported** |

A telecom domain network can live beside traditional ones in the same network,
for example utility fibre on the same poles as the electric lines.

## Traditional versus telecom

| | Traditional | Telecom |
|---|---|---|
| Managed unit | Subnetwork in a tier | **Circuit** |
| Start and end | Subnetwork controller | Circuit start and stop locations |
| Refresh | Update Subnetwork | **Verify circuit** |
| Many identical parts | One record each | **Grouped**: one record for many units |
| Associations | Associations table | Mostly **foreign key fields**; the table is a fallback |
| Main traces | Upstream, downstream, isolation | **Path** and **Circuit** |
| Extra fields | | Colour schemes, wavelength schemes, unit fields |

## Classes and tables

Device, Line, Junction and Assembly feature classes; JunctionObject (chassis,
card, port, splice) and EdgeObject (strand, wireless signal) tables; and three
system-managed tables: **Circuit**, **CircuitSection**, **Subcircuit**. Names
carry the domain network prefix, for example `TelecomDevice`.

## Unit identifiers, explained with a cable

A 96-fibre cable does not need 96 strand records. One **EdgeObject** holds First
unit 1, Last unit 96. When you splice only strands 1 to 12, the record is
**divided** into 1-12 and 13-96. When the parts are the same again, they can be **combined**.

| Operation | Purpose |
|---|---|
| Query | Shows used ranges and **gaps** in a container |
| Reserve | Holds a range for future use |
| Resize | Changes how many units an object covers |
| Reset | Removes gaps and closes up the numbering |
| Divide / Combine | Splits or merges grouped records |

Rules: container types need the **Junction Unit Container** or **Edge Unit
Container** category; the system tracks `NEXTUNITID`; combined objects must have
consecutive units, sit in the same table and container, and have equal attributes.

**Query and reporting trap:** counting EdgeObject rows does not count fibres. Sum
`last unit - first unit + 1`.

## Circuits

- **Physical** circuit: runs on real fibres and ports. **Virtual** circuit: runs
  on capacity provided by other circuits (its **subcircuits**).
- A circuit has either one start and stop, **or** a set of sections, never both.
  Sections can run in series or in parallel (protection paths).
- **Status:** *Dirty* after an edit, *Clean* after a successful verify, *Invalid*
  when verify finds errors, *Deleted* when logically deleted.
- **Delete is logical.** The row stays until an **export with acknowledgement**.
  This is the usual reason for "I deleted it but it is still there".

Workflow: build plant, set unit IDs, connect ports and splices, validate topology,
create the circuit, **verify**, trace to check, export to other systems.

## Path trace versus circuit trace

| | Path | Circuit |
|---|---|---|
| Asks | "What routes exist between A and B?" | "What does circuit X use?" |
| Reads | Network topology | Topology **and** the circuit tables |
| Virtual circuits | Fails between their end points | Works |
| Use for | Finding a route, planning | Impact analysis, documentation |

`maxHops` defaults to 100, so long routes with many splices return nothing until
you raise it. The `numPaths` default differs by surface (1 in REST and the Trace
tool, 2 in the Pro SDK documentation), so set it. `inferConnectivity` lets a path
trace continue where connections are not recorded yet: good for planning, wrong
for documenting what exists.

Wavelengths use a propagator with **bitwise AND** and the *includes any*
operator. MIN and MAX propagation are not supported in telecom.

## Which API

| Surface | Entry points |
|---|---|
| Pro | Telecom Circuits group: Find Circuits, Create Circuit, Manage Unit IDs |
| REST | `circuits` and `unitIdentifiers` resources |
| JS | `utilityNetwork.hasTelecomNetwork`, `getCircuitManager(domainNetworkName)`, `getUnitIdentifierManager()`, `TelecomNetworkElement` |
| Pro SDK | `GetCircuitManager(telecomDomainNetwork)`, `GetUnitIdentifierManager()`, `TelecomElement`, `PathTracer`, `CircuitTracer` |

The JS trace-analysis component does not run circuit traces or return paths and
circuits, so a telecom web app needs its own trace code.

## Typical telecom problems

| Symptom | Usual cause |
|---|---|
| "Where are my subnetworks?" | Telecom has none |
| Association table looks almost empty | Containment and connectivity are stored in foreign key fields |
| Association has a null global ID | Normal for a foreign key association. Delete it with the association delete payload, not by GUID |
| Second container for one object behaves oddly | A foreign key holds one container; extra ones go to the associations table |
| Path trace finds nothing on a long route | `maxHops` |
| Reserve fails | The range falls inside a group or a connected range |
| Field app cannot open the network | Telecom is unsupported there |

## Sources
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/telecom-domain-networks.html
- https://doc.esri.com/en/arcgis-pro/latest/sdk/api-reference/conceptdocs/docs/ProConcepts-Telecom-Domain-Network.html
- https://developers.arcgis.com/javascript/latest/utility-network/telecom-domain-network/
- https://developers.arcgis.com/rest/services-reference/enterprise/whats-new/
