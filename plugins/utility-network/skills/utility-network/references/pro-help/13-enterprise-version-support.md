# Utility Network — ArcGIS Enterprise Version Support, Release by Release (Deep Reference)
*Sources: Esri ArcGIS Enterprise life cycle page (read 2026-12-24), Pro 3.8 "Utility network compatibility", REST "What's new" 10.8.1 to 12.2, network management release plans 2021 to 2026, Advanced Editing licensing posts; full list at the end.*

> Last reviewed: 2026-12-24 (Pro 3.8 / Enterprise 12.2 docs)

Use this for "does Enterprise 11.x support …", "which Enterprise should we be on",
"can Pro 3.x publish to Enterprise 11.x" and "what do we gain or lose by upgrading".

## Contents
1. Three version numbers, and why they get mixed up
2. The support matrix
3. How support works: the rules
4. Pro and Enterprise pairings, worked examples
5. What each Enterprise release added for the UN
6. Capability look-up: minimum Enterprise version
7. Licensing by release
8. Database platforms and the geodatabase
9. Which version to choose or upgrade to
10. Problems caused by version mismatch
11. How to answer

## 1. Three version numbers, and why they get mixed up

| Number | Example | Decides | Where to find it |
|---|---|---|---|
| **UN dataset version** | 7 | Schema and what the network can store | Network Properties, General; `Describe().schemaGeneration`; JS `utilityNetwork.schemaGeneration` |
| **ArcGIS Enterprise release** | 11.5 | What the **services** can do, and the highest dataset version they can serve | Portal help/about; `<server>/rest/info` |
| **ArcGIS Pro release** | 3.5 | What the **tools** can do, and which dataset version is created | Pro, Settings, About |

The **enterprise geodatabase** has a fourth, separate version (section 8).
Upgrading Enterprise does **not** upgrade the dataset or the geodatabase.

## 2. The support matrix

NMR = Esri **network management release**, the ones with utility network patches.
Status is as of **2026-12-24**.

| Enterprise | Released | Same-generation Pro | Highest UN dataset version served | NMR | Status on 2026-12-24 | Retires |
|---|---|---|---|---|---|---|
| 10.8.1 | 2020 | 2.6 | 4 | No | Retired | Already |
| 10.9 | 2021-05-06 | 2.7 / 2.8 | 5 | No | **Retired** | 2024-06-01 |
| **10.9.1** | 2021-11-18 | 2.9 | 5 | **Yes (2021)** | Mature | 2027-12-01 |
| 11.0 | 2022-07-22 | 3.0 | 6 | No | **Retired** | 2025-08-01 |
| **11.1** | 2023-04-20 | 3.1 | 6 | **Yes (2023)** | Extended until 2027-04-30, then Mature | 2029-05-01 |
| 11.2 | 2023-11-09 | 3.2 | 6 | No | **Retired** | 2026-12-01 |
| **11.3** | 2024-05-23 | 3.3 | **7** | **Yes (2024)** | Extended until 2028-05-31 | 2030-06-01 |
| 11.4 | 2024-11-07 | 3.4 | 7 | No | Mature | 2027-12-01 |
| **11.5** | 2025-05-22 | 3.5 | 7 | **Yes (2025)** | **General availability** until 2027-05-31 | 2031-06-01 |
| 12.0 | 2025-11-18 | 3.6 | 7 | No | **Retired** | 2026-12-01 |
| **12.1** | 2026-05-21 | 3.7 | **8** | **Yes (2026)** | Supported; about 3 more years after the next long-term release | Not set |
| 12.2 | 2026-11-17 | 3.8 | 8 | No plan found naming it | **General availability**; short-term | 6 months after the next release |

How to read it:
- "Highest UN dataset version" is derived from Esri's minimums: v4 needs 10.8.1,
  v5 10.9, v6 11.0, v7 11.3, v8 12.1. **All lower versions also work.**
- Long-term releases since 11.0 are the odd ones up to 11.5 (11.1, 11.3, 11.5)
  and, in the new numbering, 12.1. The others are short-term.
- The life cycle table prints 12.1 as General Availability "until Next Release".
  Esri's policy post says a long-term release stays there until the next
  **long-term** release. Check the live page.
- Dates apply to Windows and Linux. **Kubernetes has its own life cycle.**
- 10.6 to 10.8 used dataset versions 1 to 3. They are retired, and **UN version 3
  is deprecated**.

## 3. How support works: the rules

1. **Backward: always fine.** A newer Enterprise serves every older dataset
   version. Enterprise 12.2 can serve v4. You are not forced to upgrade the dataset.
2. **Forward: never.** An Enterprise release cannot serve a dataset version newer
   than its maximum. Pro 3.7 cannot share v8 to 11.1.
3. **A newer Pro with an older Enterprise is supported.** Esri gives Pro 3.3 with
   Enterprise 10.9.1. New Pro options that need a newer server are unavailable or fail.
4. **An older Pro can edit a newer dataset, but only through the service**, if the
   Enterprise supports that version and the data uses nothing the old Pro cannot
   read (64-bit object IDs, big integers, newer Arcade functions). It **cannot
   open it from a database connection and cannot publish it**.
5. **The service reports what it can do.** Read `capabilities` on
   `UtilityNetworkServer` and `VersionManagementServer` instead of assuming from a
   version number (section 6).
6. **Upgrade the dataset only for a feature you need.** v8, for example, is only
   needed for telecom domain networks or propagator resetters.

### Which dataset version gets created

- **Enterprise:** Pro and the **federated ArcGIS Server** together decide. With
  several federated servers, Esri checks them all and uses the latest release available.
- **Compatible** (default) gives the newest version that both sides support.
  **Current** follows Pro: Esri's own example creates **v7** from Pro 3.7 while
  Enterprise is 11.1, which cannot serve v7. Choose Compatible, or name a version.
- **Single-user:** only Pro decides. If the network will later move to Enterprise,
  pick a version that server supports.
- Choosing the version is possible from Pro 3.5 (create, migrate) and Pro 3.7
  (upgrade). v8 must always be chosen explicitly.

## 4. Pro and Enterprise pairings, worked examples

From Esri's compatibility page:

| Pro | Dataset | Enterprise | Works? |
|---|---|---|---|
| 3.7 | 8 | 12.1 | Yes, edit and share |
| 3.7 | 8 | 11.1 | **No**, cannot share |
| 3.5 | 7 | 11.5 | Yes |
| 3.5 | 7 | 12.1 | Yes, through the service |
| 3.3 | 7 | 11.5 | Yes, through the service |
| 3.3 | 5 | 11.3 | Yes |
| 3.3 | 4 | 10.9.1 | Yes |
| 3.1 | 6 | 11.3 or 11.5 | Yes |
| 3.1 | 7 | any | **No** sharing: cannot open v7 locally |

What create or upgrade produces:

| Pro + Enterprise | Setting | Result |
|---|---|---|
| 3.7 + 12.1 | Compatible | v7 |
| 3.7 + 12.1 | 8 chosen | v8 |
| 3.5 + 11.5 | Compatible | v7 |
| 3.3 + 11.3 | (no choice) | v7 |
| 3.1 + 11.3 | (no choice) | v6 |
| 3.5 + 11.1, upgrading v3 | | v6 |

## 5. What each Enterprise release added for the UN

| Release | Added or changed |
|---|---|
| **10.8.1** | Dataset v4: new dirty-area and error model, nonspatial junction and edge objects. `capabilities` on UN, version and validation services. Conflict detection by attribute |
| **10.9** | Dataset v5: **named trace configurations**. Validate types rebuild and force rebuild; validation sets |
| **10.9.1** | **`async=true`** for trace, enable and disable topology, export, update is connected, locations query; async reconcile, post and differences; connectivity trace results; domain descriptions in export |
| **11.0** | Dataset v6 (internal, helps diagrams). ArcMap-based services retired |
| **11.1** | `outSR` on trace, validate, export and controller operations. **Invalid** subnetwork status |
| **11.2** | **Licensing change:** Advanced Editing replaces the Utility Network extension; **tracing needs no extension**. `f=pbf` for trace. Reconcile and post available to JS apps. Field Maps can edit network features |
| **11.3** | Dataset v7: 64-bit object IDs, trace by **digitised direction**. Synthesised geometries. `applyEdits` can skip association validation for bulk loads. **Offline networks** (with the Offline Utility Network Patch 1) |
| **11.4** | No UN service change listed. Validation service can write errors with sketch geometry. Esri does not recommend it for offline UN work |
| **11.5** | **Related records** in trace and export; **partial post**; associations element in pop-ups; attribute rules included in offline data; diagrams viewable without the extension |
| **12.0** | **Many readers with one writer** on a version (before: many readers *or* one editor). Reconcile saves pending edits, and stopping the edit session then blocks post until the next reconcile. Association deletes through `deleteAssociations` |
| **12.1** | Dataset v8, **telecom** circuits and unit identifiers, **path** and circuit traces, flow directions and propagated values in results, function names, propagator resetters, lock information, create a version at a past moment |
| **12.2** | **`validateConsistency` defaults to false in REST traces**; `failureNetworkFeatures` results; **`force`** on update subnetwork; `pbf` for associations; export metadata |

12.0 and 12.2 changed **behaviour**, not only features. Test edit sessions and
trace error handling in custom apps before moving to them.

## 6. Capability look-up: minimum Enterprise version

| Need | Minimum | Capability flag to read |
|---|---|---|
| Named traces in web and field apps | 10.9 (dataset v5) | `supportsTraceConfigurations` |
| Asynchronous trace, enable, export | 10.9.1 | `supportsAsyncTrace`, `supportsAsyncEnableTopology`, `supportsAsyncExportSubnetwork` |
| Asynchronous reconcile and post | 10.9.1 | `supportsAsyncReconcile`, `supportsAsyncPost` |
| Trace without a user type extension | 11.2 | |
| JS reconcile and post | 11.2 | |
| Edit network features in Field Maps | 11.2 | |
| Digitised-direction trace | 11.3 (dataset v7) | `supportsFlowDirections` |
| Offline UN with tracing | 11.3 + Patch 1; 11.5 preferred | `SupportsUtilityNetworkTopologySync` (native SDK) |
| Web Editor UN workflow | Tested by Esri on 11.5 | |
| Related records in export | 11.5 | `supportsRelatedRecordResults` |
| Post part of a version | 11.5 | `supportsPartialPostOperation` |
| Reading a version while someone edits it | 12.0 | `supportsMultipleReadersSingleWriterLocking` |
| Path trace | 12.1 | `supportsPathTrace` |
| Telecom domain network | 12.1 (dataset v8) | `supportsCircuits`, `supportsUnitIdentifiers` |
| See who holds a version lock | 12.1 | `supportsLockInfos` |
| Force update of a clean subnetwork | 12.2 | `supportsForceUpdate` |
| Features that made a trace fail | 12.2 | `supportsFailureNetworkFeatureResults` |

A flag also depends on the **dataset version**: a v6 network on Enterprise 12.2
reports no telecom support.

## 7. Licensing by release

| | 11.1 and earlier | 11.2 to 11.5 | 12.0 and later |
|---|---|---|---|
| Extension name | Utility Network | **Advanced Editing** | Advanced Editing |
| View and query | Check that release's help | No extension | No extension |
| **Trace** | **Extension needed** | None | None |
| Edit, validate, update subnetwork | Extension | Extension | Extension |
| Reconcile and post | See the release's help | Extension | Extension |
| Branch versions with **simple** data only | See the release's help | Extension, unless 11.3 or 11.5 has the *Branch Versioning License* patch | None |

- Moving to 11.2 or later needs **new licence files** from My Esri, then unassign
  the old extensions and assign Advanced Editing. Plan it as part of the upgrade.
- The relaxed rule for branch versions covers simple points, lines and polygons.
  **Utility network data still needs Advanced Editing in every release.**
- From 11.5, viewing existing network diagrams needs no extension.

## 8. Database platforms and the geodatabase

- UN data is supported on **SQL Server, Oracle, PostgreSQL and SAP HANA**.
- **Geodatabase version:** dataset v7 and v8 need the enterprise geodatabase at
  **11.2.0 or later**. Upgrade the geodatabase first, then the dataset.
- **64-bit object IDs and big integers** need Enterprise **11.3+** to publish, and
  Pro 3.1 or earlier cannot open those tables.

Retired databases that can block an upgrade:

| Database | Last Enterprise release |
|---|---|
| SQL Server 2017 | 11.5 |
| PostgreSQL 13 | 11.5 |
| PostgreSQL 14 | 12.1 |

## 9. Which version to choose or upgrade to (December 2026)

| Situation | Suggestion | Reason |
|---|---|---|
| New UN deployment | **12.1** with Pro 3.7 or later | Newest network management release, long-term |
| Need 12.2 features (force update, failure features) | 12.2, with a plan to upgrade again soon | Short-term release |
| On 11.5 | Can stay | General availability to May 2027, supported to 2031 |
| On 11.3 | Can stay; plan for 12.1 | Extended support to May 2028 |
| On 11.1 | **Plan now** | Extended support ends April 2027 |
| On 10.9.1 | **Upgrade** | Mature; retires December 2027 |
| On 11.0, 11.2 or 12.0 | **Upgrade now** | Retired |
| On 11.4 | Move to 11.5 or 12.1 | Mature, and weak for offline UN |
| Crews use Field Maps or native apps | Dataset **v7** on 11.5 or 12.1 | Widest client support |
| Telecom | 12.1+ and v8 | Required |

These suggestions follow from the support dates and features above. They are not an Esri
statement. Esri's own advice is to stay on network management releases and move
to the most recent one.

**Order of an upgrade:** check the database and operating system, check partner
extensions (ArcFM and others) and custom apps, get licence files, rehearse on a
copy, upgrade Enterprise, upgrade the geodatabase, install UN patches, test, and
only then upgrade the dataset if a feature needs it (`pro-help/09-*.md`).

## 10. Problems caused by version mismatch

| Symptom | Version cause | Fix |
|---|---|---|
| "Cannot share" from Pro | Dataset newer than Enterprise supports, or Pro older than the dataset | Matrix in section 2 |
| New network came out too new for the server | *Current* was used, or it was built single-user in a newer Pro | Recreate with an explicit version. No downgrade path was found in Esri's docs |
| Pro opens the service but not the database copy | Pro older than the dataset version | Update Pro, or work through the service |
| Tool option greyed out or errors on a service | Needs a newer Enterprise | Section 6 |
| Tracing suddenly asks for a licence | Enterprise 11.1 or earlier | Assign the extension, or upgrade |
| Editors lose rights after an upgrade to 11.2+ | Old extension not replaced | Assign Advanced Editing |
| Post fails after stop editing | 12.0+ behaviour | Reconcile again, or reconcile with post |
| Traces stop reporting dirty areas | 12.2 default | Send `validateConsistency: true` |
| A script reads object IDs or `ERRORCODE` wrongly | v7 made them 64-bit | Update the code |
| Upgrade installer rejects the database | Retired database version | Section 8 |

## 11. How to answer

1. Ask for **Enterprise, Pro and dataset version**, plus the database platform.
2. Answer from section 2 (can it be served?), then section 6 (does the feature
   exist?), then section 7 (is the user licensed?).
3. Say clearly when a release is retired, even if it was not asked.
4. Support dates move. For a decision that costs money, point to Esri's live life
   cycle page.
5. Not verified here: UN services on Enterprise for **Kubernetes** by release.
   Esri's architecture guide describes pairing it with a federated ArcGIS Server
   site on a network management release. Also check supported direct upgrade paths
   between releases.

## Sources
- https://support.esri.com/en-us/products/arcgis-enterprise/life-cycle
- https://www.esri.com/arcgis-blog/products/arcgis-enterprise/announcements/update-to-arcgis-enterprise-product-lifecycle-2
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/utility-network-compatibility.html
- https://doc.esri.com/en/arcgis-pro/latest/help/data/utility-network/utility-network-upgrade-history.html
- https://developers.arcgis.com/rest/services-reference/enterprise/whats-new/
- https://www.esri.com/arcgis-blog/products/utility-network/data-management/announcing-the-2026-network-management-release-plan
- https://www.esri.com/arcgis-blog/products/utility-network/data-management/announcing-the-2025-network-management-release-plan
- https://www.esri.com/arcgis-blog/products/utility-network/announcements/announcing-the-2024-network-management-release-plan
- https://www.esri.com/arcgis-blog/products/utility-network/announcements/whats-new-with-the-network-management-release-plan
- https://www.esri.com/arcgis-blog/products/arcgis-enterprise/administration/arcgis-advanced-editing-ute
- https://www.esri.com/arcgis-blog/products/arcgis-enterprise/data-management/licensing-update-for-branch-versioning
- https://doc.esri.com/en/arcgis-enterprise/latest/introduction/deprecations-and-retirements.html
- https://pro.arcgis.com/en/pro-app/3.6/help/data/geodatabases/overview/client-geodatabase-compatibility.htm
- https://architecture.arcgis.com/en/architectures/network-management/deployment-patterns/kubernetes.html
