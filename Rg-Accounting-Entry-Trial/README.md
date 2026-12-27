# RG Accounting Entry — Trial Cloud Version

> **Purpose:** This folder is the separate Trial Cloud Version of RG Accounting Entry. It is kept separate from the existing RG Accounting Entry app. The Trial version is the development and verification environment for the planned cloud multi-user workflow.

## 1. Required application workflow

The application must follow this order:

1. **Open Trial App** — launch the Trial Cloud Version from its web link or installed PWA.
2. **User Login** — authenticate the individual user.
3. **Company List** — after successful user login, show only the companies that the user is authorised to access.
4. **Company Login** — the user selects a company and completes the company/workspace access step.
5. **Company Workspace** — open the selected company's accounting workspace and load that company's records.

Do not skip or rearrange these steps without an explicit workflow decision.

## 2. Cloud database, backup and sync

- Use **Supabase** as the cloud backend for authentication, company access, database storage and cloud synchronisation.
- Keep company data separated. A user must never read or change another company's data unless explicitly authorised.
- Apply access control at the database level (including Supabase Row Level Security), not only by hiding items in the interface.
- Synchronise authorised company data between devices.
- Keep a local database/cache so the app can continue supporting the agreed offline workflow.
- Queue offline changes safely and synchronise them when the connection returns.
- Handle sync conflicts deliberately; do not silently overwrite newer records.
- Provide reliable backup/recovery for cloud data.

## 3. Concurrent device-session rule

- One user account may be active on **a maximum of TWO devices at the same time**.
- A third device must not be allowed to start another active session while two sessions are already active.
- The user may sign in on another device only after logging out of, or revoking, one existing device session.
- Enforce this limit on the server/backend. A client-side-only check is not sufficient.
- Provide a way to identify and revoke an existing session when appropriate.

## 4. PWA and installation

- Trial must be installable independently from the main RG Accounting Entry app.
- Keep the Trial manifest, service worker, cache name, start URL and scope specific to this Trial folder.
- The Trial installation must not take over or clear the main app's service-worker cache.
- Use the shared RG app icon assets where appropriate, while retaining Trial-specific app naming.
- Support the hosted HTTPS version and the agreed offline app-shell behaviour.

## 5. Data safety and compatibility

- Keep the existing accounting features, forms, validations, calculations, reports, masters and established data structures intact unless a change is explicitly approved.
- Do not replace existing page-specific actions with generic New/Add/Edit/Delete/Save actions.
- Do not overwrite or delete the existing main app while developing the Trial Cloud Version.
- Keep Trial data and configuration separate from production data.
- Preserve user and company ownership on every stored and synchronised record.

## 6. Development and release sequence

1. Inspect the current Trial source and its existing functionality before editing.
2. Preserve a recoverable checkpoint before significant changes.
3. Implement the cloud authentication and user-to-company access workflow.
4. Implement company-level data isolation and Supabase security policies.
5. Implement local storage, offline operation, cloud sync and backup/recovery.
6. Implement and verify the two-device session limit.
7. Verify Trial PWA installation, update behaviour and offline app-shell loading.
8. Test with separate users, multiple companies, two devices and a third-device attempt.
9. Fix issues and re-test existing accounting features to prevent regressions.
10. Only after successful verification should a production release or replacement be considered.

## 7. Current implementation status

This README records the **agreed target workflow and requirements**. It is not a claim that every cloud feature is already implemented or tested.

The Trial folder currently has its own PWA manifest and service worker setup. Supabase authentication, company-level cloud data isolation, full cloud sync/backup and the two-device server-side session limit must each be implemented and verified before they can be marked complete.

## 8. Trial app link

https://rgramu15-maker.github.io/rg-apps/Rg-Accounting-Entry-Trial/

---

**Core rule:** Preserve the working app, build the Cloud Version separately, follow the agreed workflow, and verify changes before release.
