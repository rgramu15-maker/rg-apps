# RG Apps – Shared Backup & Export Rules

These rules are the standard for **all existing and future RG Apps** in this repository. Follow them whenever an app is created, updated, or its backup/export feature is changed.

## 1. Backup rules

- Every app that stores user/business data must have its own dedicated `Backup` folder.
- Keep a maximum of **two backup files** in that folder:
  - `<AppName>_Latest_Backup.json`
  - `<AppName>_Previous_Backup.json`
- After a new backup is successfully created:
  1. Move or copy the current `Latest` backup to `Previous`.
  2. Write the new backup as `Latest`.
  3. Remove any other backup files from that app's dedicated `Backup` folder.
- Automatic Backup and Manual Backup must use the **same two files and the same rotation process**.

- **Automatic backup trigger condition:** An automatic backup/download must run only after a successful data-changing operation: **Add, Edit, Import, Delete, or a saved Settings change**.
- Do **not** automatically create or download a backup merely because the app is opened/reloaded, a page or tab is visited, records are viewed, or filters/search/sorting are changed.
- Run the automatic backup only after the relevant operation has completed successfully and its changes have been saved. Failed, cancelled, or unchanged operations must not trigger an automatic backup.
- Manual Backup remains available only when the user explicitly requests it.
- **Manual Backup destination:** Clicking Manual Backup must prompt the user to select/authorize the destination folder (or reuse the already-authorized app-specific backup folder). The folder picker must start at the device's `Downloads` folder (`startIn: 'downloads'` where supported), and the user selects the `Downloads` folder as the base folder. From that selected folder, the app itself creates/uses `Selected folder/Rg apps/<App Name>/Backup/` and saves the backup there. The user should not need to manually create or select the `Rg apps`, app-name, or `Backup` subfolders. Do not ask the user to choose a folder outside Downloads, and never download a backup directly into the general Downloads root. If the browser cannot establish/verify that the selected folder is within Downloads, do not write there; explain the limitation and request a supported selection.
- **Shared destination:** Manual Backup and Automatic Backup must use the same app-specific `Backup` folder and the same latest/previous rotation. Keep each app's backup files isolated from every other app.
- If the browser cannot use the folder picker or folder permission is unavailable, do not silently fall back to a direct Downloads-root download; explain the limitation and ask the user to choose a supported destination.
- Do not create separate backup naming/retention systems for Auto and Manual Backup.

## 2. Exported Data rules

- Every app that provides data export must have its own `Exported Data` folder, separate from its `Backup` folder.
- Keep a maximum of **two files per export category/type**. This is not a two-file limit across the entire Exported Data folder.
- When a third file is exported in the same category, remove/replace the oldest file in that category so only the newest two remain.
- Export categories must be managed independently. Creating an export in one category must not delete files belonging to another category.
- Keep each app's existing export categories and folder structure.
- Export filenames and formats must continue to be determined by that app's existing export function. Do not force backup-style filenames on exported files.

## 3. RG Calendar applicability

- `RG-Calendar` is included in the shared RG Apps standards and must follow the common UI, coding, and maintenance standards that apply to it.
- If RG Calendar stores user data or adds backup/export features in the future, apply the Backup and Exported Data rules above.
- If it remains a static calendar/date utility with no user data to back up and no data export feature, do **not** add unnecessary Backup or Exported Data functionality just to satisfy the folder structure.

## 4. Required folder structure

For an app that stores user data and supports backup/export, use this structure inside the folder selected by the user (normally `Downloads`):

```text
Selected folder/
└── Rg apps/
    └── <App Name>/
        ├── Backup/
        │   ├── <AppName>_Latest_Backup.json
        │   └── <AppName>_Previous_Backup.json
        └── Exported Data/
            └── <existing app-specific export categories/files>
```

## 5. Implementation and compatibility

- Apply these rules consistently to all applicable existing apps and every new RG App.
- Preserve the app's existing data, calculations, validation, authentication, UI, and other functionality while implementing backup/export changes.
- Do not remove or rename existing app-specific export categories or change their file formats without an explicit requirement.
- Prefer the File System Access API when supported and after the user grants folder permission. Open the directory picker at `Downloads` using `startIn: 'downloads'` where supported. Treat the user's selected `Downloads` folder as the base and create all app folders underneath it: `Selected folder/Rg apps/<App Name>/...`. Do not ask the user to select the app-specific subfolders manually.
- If the browser does not support persistent folder access or the user does not grant permission, explain that ordinary browser downloads may not be able to overwrite existing files reliably. Do not claim that exact two-file retention is guaranteed in this fallback mode.
- Test backup rotation, restore compatibility, and per-category export retention wherever a real browser/device test is available. A code syntax check alone is not a runtime test.

## 6. Acceptance checklist

- [ ] Each applicable app writes backups only to its own `Backup` folder.
- [ ] Only `Latest` and `Previous` backup files remain after a successful backup.
- [ ] Auto Backup and Manual Backup share the same backup files and rotation logic.
- [ ] Each export category retains its newest two files.
- [ ] Exporting in one category does not remove another category's files.
- [ ] RG Calendar follows applicable shared standards without adding unnecessary data features.
- [ ] Existing app functionality and data formats remain intact.
