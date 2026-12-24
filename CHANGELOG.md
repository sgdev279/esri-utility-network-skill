# Changelog

## 3.1.0 — 2026-12-24
Release currency (Pro 3.8, Enterprise 12.2, JS SDK 5.2, Field Maps 26.3, Native SDK 300.1) plus the largest remaining gaps.

Added
- `pro-help/12` release delta that overrides older files.
- `pro-help/13` Enterprise version support, 10.8.1 to 12.2: highest dataset version served, Esri support dates, UN features per release, minimum version per capability, licensing and database limits.
- `js-api/07` building a web editing app: versions, locks, sessions, forms, associations, reconcile and post. The TypeScript was compiled in strict mode against `@arcgis/core` 5.2.13.
- `apps/01` Field Maps and offline work, `apps/02` ArcGIS Web Editor.
- `native-sdk/01` ArcGIS Maps SDKs for Native Apps (previously out of scope).
- `industry/01` to `04`: electric, gas, water/sewer/stormwater, telecom.
- 10 evals, 4 trigger queries, 3 tests. The trace checker warns when `validateConsistency` is missing.

Corrected
- Eight configuration tools no longer need topology disabled from Pro 3.8 (changed in about 15 files).
- REST trace `validateConsistency` defaults to false from Enterprise 12.2, not true.
- Field Maps: supports dataset v3 to v8 (not telecom), traces offline, connects to a chosen branch version, and caps selections at 1,000 (not 500). The old text came from a third-party mirror.
- `js-api/05`: `validateTopology` has no `gdbVersion` option; `ValidationType` is `force-rebuild` in JS; `returnServiceEditsInSourceSR` is not in the 5.2 type; the combine rule for grouped objects is confirmed.
- The linter now also checks links to `learn/`, `industry/`, `apps/` and `native-sdk/` files.

## 3.0.0 — Learn layer: the Utility Network fundamentals
A new `references/learn/` layer teaches how the Utility Network works (domain-neutral; gas, water, electric and telecom guides follow in later releases). Every file is paraphrased from current Esri documentation (Pro 3.7, Enterprise 12.1, UN dataset v8, JS SDK 5.1), carries a Last reviewed date and a Sources list, and was fact-checked by a reviewer who did not write it.
- `learn/01` mental model and the life of an edit; `02` data model; `03` topology engine, dirty areas and validation; `04` rules and connectivity design; `05` network attributes, categories and attribute rules; `06` tiers and subnetworks; `07` tracing in depth with a configuration library; `08` versioning and editing workflows; `09` failure anatomy with an error-code catalogue; `10` performance, scale and operations; `11` ten worked end-to-end scenarios; `12` glossary (about 140 terms), concept map and learning paths; `13` ArcGIS Pro fundamentals and the ordered build flow with owner and license per step; `14` developer surfaces and Pro SDK fundamentals with worked snippets; `15` editing in Pro (templates, connectivity, associations); `16` network diagrams in depth; `17` using a Utility Network in ArcGIS Enterprise.
- SKILL.md routes "how does X work" questions to `learn/` first and lists all new files.
- Reconciled older files after review: telecom policy tools (two tools, not one), Create Utility Network version option 8, owner lists, `arcpy.un.UpdateSubnetwork` signature and a 55-tool coverage list, `submitTopologyValidationJob` / `Job<T>` attribution, `supportsDifferencesFromMoment`.
- 14 new learn-layer evals (ids 21 to 34) and 5 trigger queries.
- Also corrected: `rest-api/03` (missing diagram operations, per-operation licensing), `pro-help/07` (shipped templates, rules, layouts), `experience-builder/01` (trace widget licence applies to 11.1-era services; Branch Version Management widget deprecated at 12.1), dirty-area edit-bit wording.
- Items Esri docs could not confirm remain marked "Verify against the Esri docs for your version".

## 2.3.0 — 2026-10-12
Accuracy release. Every correction below was checked against current Esri documentation (Pro 3.7, Enterprise 12.1, UN dataset v8, JS SDK 5.1); items that could not be verified are marked "Verify against the Esri docs for your version".

Corrected
- `pro-sdk/01`: the `Job<T>` / `UtilityNetworkValidationJob` section described the Maps SDK, not the Pro SDK. Replaced with the real `ValidateNetworkTopology` / `ValidationResult` / `ServiceSynchronizationType` behaviour; `HasValidNetworkTopology` is arcpy-only (C# uses `GetState()`); subnetwork update and export live on `Subnetwork`, not the manager.
- `rest-api/07`: circuits and unit identifiers arrived at Enterprise 12.1 (not 11.5); create uses `startLocation`/`stopLocation` with `firstUnit`/`lastUnit`; `returnConsumingCircuits` does not exist (use `circuitHierarchy`).
- `rest-api/02`/`06`: the validate response property is `discoveredSubnetworks`; required parameters added for associations, locations, controllers, enable/disable topology and synthesizeAssociationGeometries; export acknowledgement semantics fixed.
- `rest-api/01`/`08`: trace types `path` and `circuit`, `stoppingPoint` locations, `paths`/`circuits`/`relatedRecords` result types, 12.1 configuration keys; `shortestPath` deprecated.
- `js-api/*`: `generateAddAssociations` (plural) replaces an invented name; the three imperative UN widgets are deprecated since 5.0 and the web components are documented; `submitTraceJob` exists; wrong npm package name fixed.
- `arcpy/01`: "Set a Subnetwork Controller" is not a tool; use `EnableSubnetworkController` or the Import/Export Subnetwork Controllers tools; Advanced Editing history.
- `pro-help/03`, `04`, `05`, `10`: Apportionable is Double only; error-ID tables rewritten from Esri's; Num Paths / Max Hops / Infer Connectivity scoped to the right trace types; Enable/Disable topology needs both owners; Update Subnetwork needs neither; publishing prerequisites corrected.

Tooling
- `build_trace_request.py` accepts `path`, `circuit`, `stoppingPoint` and the 12.1 configuration keys, warns on deprecated `shortestPath`, and states the `sessionId` lock rule as Esri words it.
- Nine new evals (ids 12 to 20) cover the corrected facts. 20 reference files now carry a `Last reviewed` date and a Sources list; 9 remain undated and are scheduled for review.

## 2.2.0 — 2026-09-30
Repository
- This repository is now the skill only. The MCP server (`mcp-server/`, `scripts/un_mcp_server.py`, its mock-service tests, and the PyPI and MCP Registry release steps) has been removed and moves to its own repository.
- All MCP content is removed from the skill: `references/mcp/*`, the MCP section and answer format in SKILL.md (answer formats are now five), the MCP evals and trigger queries, and the MCP scenario in the README and docs. The SKILL.md description no longer mentions MCP or AI-agent integration.
- CI, issue templates, labels, tools, SECURITY, CONTRIBUTING, README, banner and roadmap updated to match.
- `utility-network-mcp` 0.2.0 on PyPI and its MCP Registry entry are not affected by this change and are no longer maintained from here.

## 2.1.0 — 2026-09-29
Skill
- New reference `pro-help/11-migration-and-schema-mapping.md`: choosing between Foundation, Migration Wizard, Migrate To Utility Network tool and manual setup; schema mapping vs object mapping; the mapping-workbook loading workflow; Migrate To Utility Network parameters and limits; Analyze Network Data / Apply Error Resolutions loop; relationship classes to associations (`C_Associations`, Sync the C Tables); pre-load QC rules; post-migration order.
- Corrected `pro-help/08`: source-to-target mapping lives in a mapping workbook, not the asset package tables; migration section now points to file 11.
- `github-ecosystem/01`: added Create Simple Data Mapping, Load Data Using Workspace and Sync the C Tables to the UDMS table.
- SKILL.md description and index now route migration and schema-mapping questions.
- Evals: 3 migration evals (ids 7-9), four specific scenario evals (ids 10-13) and 4 trigger queries.
- Corrected `sessionId` semantics for trace (only when the caller holds the exclusive edit session), documented the trace element fields, and added the rule that Validate ignores error-only dirty areas (Status 8, 16, 32, 40).
- Full Subnetworks table field list in `pro-help/02` (`ISDIRTY` codes flagged as unverified).
- `decode_dirty_status.py` reports whether validate will evaluate each Status and the next action, and fails cleanly on bad input.
- `build_trace_request.py` now separates PROBLEMS from WARNINGS, and checks condition names, GUID format, sessionId shape and category shape.

MCP server 0.2.0
- New `find_features` tool: asset ID (for example CB-1042) to globalId plus asset group and type names. Field set by `UN_ASSET_ID_FIELD`.
- `trace` summaries add asset group and type names when the service exposes them.
- `dirty_area_summary` classifies each Status (edit only, error only, edit + error) and reports how many error-only rows validate will ignore.

Repository
- `tests/`: 25 tests including an end-to-end MCP test against a mock service; runs in CI. `examples/isolation-trace/` and `docs/EXAMPLES.md` and `docs/TESTING.md` replace the generic README examples with specific, verified ones.

## 2.0.0 — 2026-09-28
Repository
- Professional README with banner, badges, examples and architecture diagram; social preview image.
- Contribution pipeline: CONTRIBUTING guide, issue forms (add knowledge, correction, bug), PR template, knowledge inbox.
- Maintainer tools: `tools/new_reference.py` (scaffold + index), `tools/lint_references.py` (CI), `tools/freshness_report.py` (docs/FRESHNESS.md).
- Monthly Freshness workflow that refreshes the report and opens a review issue.
- ROADMAP, SECURITY and CODE_OF_CONDUCT.
- MCP server pinned to MCP Python SDK 1.x (`mcp<2`); SDK 2.x renamed FastMCP.

Skill
- Rewrote SKILL.md: broader trigger description, request workflow, six answer formats, MCP as a first-class section.
- New references: asset packages & Foundations, dataset versions & compatibility, publishing/ownership/licensing, full REST trace configuration schema, building a UN MCP server.
- Fixed: licensing contradiction, incomplete arcpy `UtilityNetwork` class, association-type encodings, REST updateSubnetwork/exportSubnetwork/validateNetworkTopology/associations parameters, stale cross-references.
- Added scripts: dirty-area Status decoder, association-type converter, trace request checker, MCP server template.
- Added evals (6 task prompts, 20 trigger queries).

MCP server
- 0.1.0: first release of `utility-network-mcp`.

## 1.0.0
- Original skill.
