# RG Apps – Shared Backup & Export Rules

These rules are the standard for **all existing and future RG Apps** in this repository. Follow them whenever an app is created, updated, or its backup/export feature is changed.

## 1. Backup rules

- Every app must have its own dedicated `Backup` folder.
- Keep a maximum of **two backup files** in that folder:
  - `<AppName>_Latest_Backup.json`
  - `<AppName>_Previous_Backup.json`
- After a new backup is successfully created:
  1. Move or copy the current `Latest` backup to `Previous`.
  2. Write the new backup as `Latest`.
  3. Remove any other backup files from that app's dedicated `Backup` folder.
- Automatic Backup and Manual Backup must use the **same two files and the same rotation process**.
- Do not create separate backup naming/retention systems for Auto and Manual Backup.

## 2. Exported Data rules

- Every app must have its own `Exported Data` folder, separate from its `Backup` folder.
- Keep a maximum of **two files per export category/type**. This is not a two-file limit across the entire Exported Data folder.
- When a third file is exported in the same category, remove/replace the oldest file in that category so only the newest two remain.
- Export categories must be managed independently. Creating an export in one category must not delete files belonging to another category.
- Keep each app's existing export categories and folder structure.
- Export filenames and formats must continue to be determined by that app's existing export function. Do not force backup-style filenames on exported files.

## 3. Required folder structure

Each app should use this structure under the user's Downloads folder:

```text
Downloads/
└── Rg apps/
    └── <App Name>/
        ├── Backup/
        │   ├── <AppName>_Latest_Backup.json
        │   └── <AppName>_Previous_Backup.json
        └── Exported Data/
            └── <existing app-specific export categories/files>
```

## 4. Implementation and compatibility

- Apply these rules consistently to existing apps and every new RG App.
- Preserve the app's existing data, calculations, validation, authentication, UI, and other functionality while implementing backup/export changes.
- Do not remove or rename existing app-specific export categories or change their file formats without an explicit requirement.
- Prefer the File System Access API when supported and after the user grants folder permission.
- If the browser does not support persistent folder access or the user does not grant permission, explain that ordinary browser downloads may not be able to overwrite existing files reliably. Do not claim that exact two-file retention is guaranteed in this fallback mode.
- Test backup rotation, restore compatibility, and per-category export retention wherever a real browser/device test is available. A code syntax check alone is not a runtime test.

## 5. Acceptance checklist

- [ ] Each app writes backups only to its own `Backup` folder.
- [ ] Only `Latest` and `Previous` backup files remain after a successful backup.
- [ ] Auto Backup and Manual Backup share the same backup files and rotation logic.
- [ ] Each export category retains its newest two files.
- [ ] Exporting in one category does not remove another category's files.
- [ ] Existing app functionality and data formats remain intact.
