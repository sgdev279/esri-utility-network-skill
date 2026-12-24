# Utility Network — Electric Networks (Industry Guide)
*Sources: Esri Electric Utility Network Foundation page and data dictionaries, ArcGIS Pro help on tiers, Esri blogs on creating electric subnetworks and basic electric configuration; full list at the end.*

> Last reviewed: 2026-12-24 (Electric Foundation 5.1, March 2026; Expanded data dictionary exported 2024-08 with later changes from the release notes)

Read `learn/06` first for what tiers and subnetworks are. This file says how they
look for **electric**. Codes and names come from Esri's Foundation. **A real
network may be customised, so read the person's own domains before writing code.**

## The network in one table

| Property | Electric |
|---|---|
| Domain network tier definition | **Partitioned**: a feature belongs to one tier |
| Direction | **Source**: flow runs from the controller to customers |
| Topology types | Radial and mesh are both allowed |
| Typical controllers | Circuit breaker (medium voltage), transformer secondary or network protector (low voltage) |

## Tiers

Esri's Pro help shows three generic tiers: transmission (rank 1), medium voltage
(2), low voltage (3). The Foundation is more detailed:

| Code | Tier in Electric Expanded | Controller example from Esri |
|---|---|---|
| 1 | Electric Generation | |
| 2 | Electric Transmission | Generation device, terminal *CBD:Line Side* |
| 3 | Electric Subtransmission | Power transformer, terminal *2wXFR:Secondary* |
| 4 | Electric Distribution Primary | |
| 5 | Electric Distribution | Feeder circuit breaker, *CBD:Line Side* |
| 6 | Electric Secondary | Distribution transformer *2wXFR:Secondary*; low-voltage breaker for spot or mesh networks |

Foundation models to choose from: **Unbalanced Distribution Essentials**
(phase tracked per conductor), **Balanced Distribution Essentials** (three
phases treated together), **Transmission Essentials**, and **Expanded**.

**Order for creating subnetworks:** highest voltage first, then feeders, then
secondaries, with zero errors and zero dirty areas before starting. Controllers
that feed the same network share the subnetwork name; every controller name is unique.

## Attributes that decide how traces behave

**Phase** is a bitmask, so combinations add up:

| Value | Phases | Value | Phases |
|---|---|---|---|
| 0 | De-energised | 4 | A |
| 1 | C | 5 | A, C |
| 2 | B | 6 | A, B |
| 3 | B, C | 7 | A, B, C |

**A is 4, not 1.** Some source systems number A=1, B=2, C=4. Loading those codes
unchanged swaps A and C across the network. Check this in every migration.

**Operating status** (Foundation): 0 closed, 1 open, 2 open but traceable.
**Closed means conducting** in electric. In a pipe network closed means blocked,
so never copy a device-status barrier between industries.

**Lifecycle** (combined domain, also bits): 0 out of service, 1 proposed, 2 in
service, 4 planned removal, 3 = 1+2, 6 = 2+4. A barrier "does not include any 6"
stops at anything that is neither in service nor awaiting removal.

**Renames in Foundation 5.1 (March 2026):** *Lifecycle Status* became **Asset
State**, and *Construction Status* became **Asset Lifecycle Status**. The
construction status **network attribute was removed**, so status edits create fewer
dirty areas. Queries and trace configurations written for 5.0 or earlier need
their names checked.

## Configuration that usually works

- **Condition barrier on open devices** in the distribution tier. Without it a
  normally open tie switch joins two feeders, which shows up as an inconsistent
  subnetwork name.
- **Propagate phase** with a bitwise AND, so a B-phase lateral does not report ABC.
- **Phase swaps** (transpositions, low-voltage legs) use **attribute
  substitution**; the Foundation ships a low-voltage phase substitution domain.
- **Aggregated lines:** medium and high voltage only. Including services makes
  SubnetLine slow to draw.
- **Manage IsDirty** is off by default. Turn it on where you want status tracking,
  and leave it off for very large subnetworks.
- Foundation 5.0 added the **E:Relay** category to stop traces and subnetworks
  crossing at relays, and a **Backbone** attribute for exporting a feeder backbone.

## Questions and the trace that answers them

| Question | Trace | Key settings |
|---|---|---|
| Who loses power if this switch opens? | Downstream from the switch | Tier Distribution; output Service Point; count function |
| Which breaker feeds this meter? | Subnetwork controller, or upstream | Tier Distribution |
| What do I open to work safely here? | Isolation | Filter barrier: disconnecting category; include isolated features |
| Which fuse clears this fault? | Upstream | Filter: Protective category, nearest one |
| How much load is on this transformer? | Downstream | Add function on connected load |
| Are two feeders tied? | Loops, or connected with open devices ignored | Compare with the open-device barrier on |
| What is on B phase only? | Downstream or subnetwork | Output condition on propagated phase |

For live switching decisions use the ADMS or SCADA system. The UN usually holds
the **normal** state, not the current one.

## Typical electric problems

| Symptom | Usual cause |
|---|---|
| Two feeder names on one line | Open point not a barrier, or its status is wrong |
| Feeder stops at a transformer | Expected: the tier ends there. Use the target tier or the secondary tier |
| Phase missing downstream | Upstream line has the wrong phase, so the AND result drops it |
| Low-voltage customers not returned | Trace ran in the distribution tier only |
| Transformer bank will not connect | Line attached to the wrong terminal, or a rule missing for that terminal |

## Sources
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/introduction-to-electric-utility-network-foundation.htm
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/other/ElectricExpanded_DataDictionary.html
- https://doc.arcgis.com/en/arcgis-solutions/latest/reference/other/ElectricTransmissionEssentials_UtilityNetwork.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/network-hierarchies-with-tiers.html
- https://www.esri.com/arcgis-blog/products/utility-network/electric-gas/electric-creating-subnetworks
- https://community.esri.com/t5/arcgis-utility-network-blog/electric-networks-basic-configuration/ba-p/1592852
- https://www.esri.com/arcgis-blog/products/utility-network/data-management/isolating-arcgis-utility-network
