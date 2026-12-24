# Utility Network — Building a Web Editing App with the JavaScript SDK (Deep Reference)
*Sources: Esri JS SDK guides "Version Management Service" and "Editing Utility Networks", the Editor and component references, and the published `@arcgis/core` / `@arcgis/map-components` 5.2.13 type definitions; full list at the end.*

> Last reviewed: 2026-12-24 (JS SDK 5.2.13 / Enterprise 12.2 docs). The TypeScript below was **compiled in strict mode against 5.2.13**; it was not run against a live service.

Read this for "build a UN editing portal". The single calls are in
`js-api/05-editing-associations-validation.md`, layers in `js-api/02`, tracing in `js-api/04`.

## Contents
1. Decide whether to build at all
2. Architecture
3. Versions, locks and sessions
4. The edit session, end to end
5. Reconcile and post
6. Editing UI: Editor, forms, associations, templates
7. Tracing and validation UI
8. Rules that prevent bad data
9. Failure table
10. Release checklist

## 1. Decide whether to build at all

**ArcGIS Web Editor** already covers standard UN editing in a browser
(`apps/02-web-editor.md`). Build a custom app when you need a guided workflow,
your own business rules, integration with other systems, or a restricted screen
for one role.

## 2. Architecture

```
Browser app (map components + your workflow)
  |-- UtilityNetworkServer      trace, validate, associations
  |-- FeatureServer             applyEdits, shared templates
  |-- VersionManagementServer   versions, locks, reconcile, post
Portal for ArcGIS: sign-in, licences, web map (layers, forms, named traces)
```

- **Start from a web map made in Pro.** It carries subtype group layers, forms,
  pop-ups and named trace configurations, so administrators can change the app
  without a code release.
- **Users sign in as themselves (OAuth).** The UN and version components do
  **not** support proxied services or stored credentials. A shared service
  account also destroys editor tracking and version ownership.
- **Licences:** editing, validate, reconcile and post need the **Advanced
  Editing** user type extension. Reconcile and post from JS need Enterprise **11.2+**.

## 3. Versions, locks and sessions

| Class | Use it when |
|---|---|
| `<arcgis-version-management>` | You want Esri's version UI (create, switch, alter, delete) |
| `VersioningState` (`getVersioningStates(view)` or `createVersioningStates(webMap, false)`) | Your own toolbar over one map: `startEditing()`, `undo()`, `redo()`, `stopEditing(save)`, `changeVersion()`, `state` (`lock-none`, `lock-read`, `lock-write`) |
| `VersionManagementService` | Full control in code, no map needed |

Lock rules:
- A **read** lock gives a consistent picture. An **edit** lock is exclusive and
  needs the read lock first: `startReading`, then `startEditing`.
- Releasing goes in reverse: `stopEditing(version, save)`, then `stopReading`.
- You cannot switch away from a version while you hold a lock on it.
- Call the `...WithResult` variants (4.30+). They return `{ success, error }`
  instead of a bare boolean, so you can tell the user **why** a lock failed.

**Without a session**, `applyEdits` commits at once: no undo, no discard, no read
consistency. That is fine for one attribute change. For drawing a new service
with a transformer and a pole attachment, use a session.

**Where the version is set.** `trace()` and `validateTopology()` have **no**
`gdbVersion` option. They read `utilityNetwork.gdbVersion`. Switch layers **and**
the network together with `changeVersion(webMap, from, to)`. If you only switch
the layers, the map shows your version while traces answer from DEFAULT.

## 4. The edit session, end to end

```typescript
import UtilityNetwork from "@arcgis/core/networks/UtilityNetwork.js";
import FeatureService from "@arcgis/core/rest/featureService/FeatureService.js";
import VersionManagementService from "@arcgis/core/versionManagement/VersionManagementService.js";
import type Extent from "@arcgis/core/geometry/Extent.js";
import type { ServiceEdits } from "@arcgis/core/rest/featureService/types.js";

export async function editInVersion(
  unLayerUrl: string,        // .../FeatureServer/<utilityNetworkLayerId>
  versionName: string,       // "owner.name"; the version must already exist
  buildEdits: (un: UtilityNetwork) => Promise<ServiceEdits[]>,
  workArea: Extent,          // must cover the dirty areas the edits create
) {
  const un = new UtilityNetwork({ layerUrl: unLayerUrl });
  await un.load();

  const service = new FeatureService({ url: un.featureServiceUrl });
  await service.load();
  if (!service.versionManagementServiceUrl) {
    throw new Error("Version Management was not enabled when this service was published");
  }
  const vms = new VersionManagementService({ url: service.versionManagementServiceUrl });
  await vms.load();

  const version = await vms.getVersionIdentifierFromName(versionName);
  if (!version) throw new Error(`Version ${versionName} not found or not visible to this user`);

  // The version lives on the network object: trace() and validateTopology() read it from there.
  await vms.changeVersion(un, vms.defaultVersionIdentifier, version);

  const reading = await vms.startReadingWithResult(version);
  if (!reading.success) throw new Error(reading.error?.message ?? "Version is being edited by someone else");
  try {
    const editing = await vms.startEditingWithResult(version);
    if (!editing.success) throw new Error(editing.error?.message ?? "Could not get the edit lock");
    let save = false;
    try {
      const results = await service.applyEdits(await buildEdits(un), {
        gdbVersion: version.name,
        globalIdUsed: true,
        honorSequenceOfEdits: true,
      });
      const failed = results.flatMap((r) =>
        [...r.addFeatureResults, ...r.updateFeatureResults, ...r.deleteFeatureResults].filter((f) => f.error));
      if (failed.length) throw new Error(`${failed.length} edits rejected: ${failed[0].error?.message}`);

      const validation = await un.validateTopology({ validateArea: workArea });
      save = true;
      return { errorsCreated: validation.validateErrorsCreated, dirtySubnetworks: validation.discoveredSubnetworks };
    } finally {
      await vms.stopEditingWithResult(version, save);  // false discards the whole session
    }
  } finally {
    await vms.stopReadingWithResult(version);          // always release the lock
  }
}
```

Why it is written this way:
- **Validate inside the session.** The SDK attaches the session ID to
  `validateTopology` when a session is open for that version. Without the lock
  the call can be refused.
- **`save` stays false until validation returns**, so any exception discards the
  whole session instead of leaving half a design in the version.
- **Validation errors do not throw.** `validateErrorsCreated: true` means the
  edits were saved but break a rule. Show the user the dirty areas layer.
- **`finally` releases the locks.** A browser that dies keeps its lock on the
  server; show the lock owner from `getVersionInfoExtended()` (`lockOwner`, `isBeingEdited`).
- For large areas use `submitTopologyValidationJob` to avoid a timeout.

## 5. Reconcile and post

```typescript
export async function reconcileAndPost(vms: VersionManagementService, versionName: string) {
  const version = await vms.getVersionIdentifierFromName(versionName);
  if (!version) throw new Error("Version not found");
  await vms.startReading(version);
  await vms.startEditing(version);
  try {
    const result = await vms.reconcile(version, {
      abortIfConflicts: true,
      conflictDetection: "by-attribute",
      withPost: true,
    });
    return { posted: result.didPost, conflicts: result.hasConflicts };
  } finally {
    await vms.stopEditing(version, true);
    await vms.stopReading(version);
  }
}
```

- Reconcile needs you to be the **only** editor of the version and to have
  rights on every feature class changed in it.
- **From ArcGIS Server 12.0, reconcile saves pending edits** as part of the
  operation, and `stopEditing` then **blocks `post` until another reconcile**.
  `withPost: true` does both in one call and avoids that trap.
- With `abortIfConflicts: true` nothing is posted when conflicts exist. The SDK
  has no conflict-resolution UI, so send conflicts to Pro, or build a review
  screen on the REST `conflicts` and `differences` operations (`rest-api/04`).
- Many organisations let the app only **submit** a version and leave reconcile,
  validation of DEFAULT and Update Subnetwork to a scheduled job or a data steward.
- **Subnetwork names** on new features stay empty until **Update Subnetwork**
  runs, which has no JS method: call REST (`rest-api/02`) or schedule it.

## 6. Editing UI

`<arcgis-editor>` is a UN editor once the map is set up properly:

| Need | How |
|---|---|
| Create, view and delete **associations** | Form contains a `utilityNetworkAssociations` element (4.32+). The Editor offers only the layers and features the **network rules** allow, and asks for settings such as midspan position |
| Group and preset templates | **Shared templates** (4.32+): read from the feature service when Shared Template Editing is on and Store Templates has been run in Pro |
| Hide types a role must not edit | `layerInfos` with `addEnabled`, `updateEnabled`, `deleteEnabled`, `geometryUpdatesEnabled` |
| Choices that depend on other data | Dynamic choice inputs driven by Arcade (5.2) |

Limits in Esri's docs: editing related records is not supported on layers that
use preset or group templates; to delete an association the feature's layer must
allow deletes; a layer missing from the map does not appear in the association list.

Form and association code:

```typescript
import FormTemplate from "@arcgis/core/form/FormTemplate.js";
import type SubtypeSublayer from "@arcgis/core/layers/support/SubtypeSublayer.js";
import Association from "@arcgis/core/rest/networks/support/Association.js";
import type UtilityNetwork from "@arcgis/core/networks/UtilityNetwork.js";

export function setPoleForm(sublayer: SubtypeSublayer) {
  sublayer.formTemplate = new FormTemplate({
    title: "Pole {assetid}",
    elements: [
      { type: "field", fieldName: "assettype", label: "Asset type" },
      { type: "field", fieldName: "assetid", label: "Asset ID" },
      {
        type: "utilityNetworkAssociations",
        label: "Attached equipment",
        associationTypes: [{ type: "attachment", title: "Attachments" }, { type: "content", title: "Contents" }],
      },
    ],
  });
}

export async function attach(un: UtilityNetwork, structure: { source: number; id: string }, item: { source: number; id: string }) {
  const association = new Association({
    globalId: `{${crypto.randomUUID().toUpperCase()}}`,
    associationType: "attachment",
    fromNetworkElement: { networkSourceId: structure.source, globalId: structure.id, terminalId: 1 },
    toNetworkElement: { networkSourceId: item.source, globalId: item.id, terminalId: 1 },
  });
  if (!(await un.canAddAssociation(association))) throw new Error("No network rule allows this attachment");
  return un.generateAddAssociations([association]);
}
```
Send the result with `featureService.applyEdits([edits], { gdbVersion })` inside
the session. For attachment, **from = structure, to = attachment**. For
containment, **from = container, to = content**. Terminal ID 1 is the single
terminal; for a device with several terminals use
`utilityNetwork.getTerminalConfiguration(graphic)`.

## 7. Tracing and validation UI

| Component | Use |
|---|---|
| `<arcgis-utility-network-trace-analysis>` (5.0+) | Complete trace panel. No circuit traces and no `paths`/`circuits` results |
| `-picker`, `-trace-configuration-picker`, `-trace-inputs`, `-trace-locations`, `-trace-results` (5.2) | Pieces for your own layout |
| `<arcgis-utility-network-validate-network-topology>` (5.1+) | Validate. Set `disable-execute-on-default-version` to stop people validating DEFAULT |
| `<arcgis-utility-network-associations>` | Draw association lines |

Do not start new work on `arcgis-utility-network-trace` (deprecated 5.0),
`arcgis-utility-network-validate-topology` (deprecated 5.1) or any widget class:
**6.0, planned for Q1 2027, removes the widgets.**

Set `validateConsistency` yourself in custom trace configurations. It starts as
`null` and falls back to the server default, which became `false` at Enterprise 12.2.

## 8. Rules that prevent bad data

1. Never edit DEFAULT from the app. Set it to Protected.
2. One version per job or user, named so a steward can find it.
3. Snap to vertices or edges. A line that stops 2 cm from a device is not connected.
4. Call `canAddAssociation` before generating an association.
5. Order is always **edit, validate, trace**.
6. Validate the smallest extent that covers the work, not the whole network.
7. Warn before editing fields that are network attributes (phase, device status):
   they create dirty areas and can change who is shown as energised.
8. Do not write `SUBNETWORKNAME`, `ISCONNECTED` or association status fields. The system owns them.
9. Attribute rules run on the server. Read back the edited features after
   `applyEdits`, because values may have changed.

## 9. Failure table

| Symptom | Likely cause | Fix |
|---|---|---|
| Trace ignores new features | Not validated, or the network is still on DEFAULT | Validate; `changeVersion` on the web map |
| `startEditing` returns `success: false` | Someone else holds the lock, or no read lock first | Show the lock owner; call `startReading` first |
| `post` fails after `stopEditing` | 12.0+ behaviour | Reconcile again, or use `withPost` |
| `versionManagementServiceUrl` is null | Version Management not enabled when publishing | Republish with the capability |
| Associations missing in the form | No associations element, or layer not in the map | Add both |
| Group templates missing | Shared Template Editing off, or templates not stored | See `apps/02-web-editor.md` steps 1 and 3 |
| TypeScript rejects `returnServiceEditsInSourceSR` | Not a member of `ServiceEditOptions` in 5.2, though Esri samples show it | Remove it |
| Deleting an association fails | Delete payload needs `globalIdUsed: true` | Set it |
| Validation times out | Extent too large | Smaller extent or the job method |
| Works for the admin only | Missing user type extension, or the version is Private | Licence and version access |

## 10. Release checklist

- [ ] OAuth app registered; no proxy, no stored credentials
- [ ] Every editor has Advanced Editing; tested with a non-admin account
- [ ] DEFAULT is Protected
- [ ] Locks released on tab close and on error; tested by killing the browser mid-edit
- [ ] Two people editing the same version and the same feature in two versions tested
- [ ] An edit that breaks a rule tested, and the user sees why
- [ ] Someone owns reconcile, post and Update Subnetwork
- [ ] Only components used, no widget classes, ready for 6.0

## Sources
- https://developers.arcgis.com/javascript/latest/utility-network/version-management-service/
- https://developers.arcgis.com/javascript/latest/utility-network/editing-utility-networks/
- https://developers.arcgis.com/javascript/latest/references/core/form/elements/UtilityNetworkAssociationsElement/
- https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-version-management/
- https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-utility-network-trace-analysis/
- https://developers.arcgis.com/javascript/latest/references/map-components/components/arcgis-editor/
- https://developers.arcgis.com/javascript/latest/release-notes/
- npm packages `@arcgis/core` 5.2.13 and `@arcgis/map-components` 5.2 (type definitions)
