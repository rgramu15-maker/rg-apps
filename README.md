# RG Apps — Repository Documentation

> **Repository:** `rgramu15-maker/rg-apps`  
> **Branch documented:** `main`  
> **Purpose:** Root-level documentation and shared standards for every application stored in this repository.

This README is the repository-wide reference. App-specific README files remain in their own folders and describe their respective apps. The documentation below is based on the files currently present in the repository; where a folder contains only a placeholder, icon, or README, its implementation details are marked as not yet verifiable.

---

## 1. Repository map

| Folder | App / contents | Source files currently present |
|---|---|---|
| `RG Payroll Manager/` | RG Attendance / Payroll Manager | `RG_Attendance_Manager_1.0.html` |
| `RG-Bank-Diary/` | RG Bank Diary | README and icon asset; no app entry HTML currently listed |
| `RG-Calendar/` | RG Calendar | HTML entry, CSS, JS calendar module, BS calendar data, manifest, service worker |
| `RG-Interest-Calculator/` | RG Interest Calculator | HTML app, shared calendar CSS/JS, manifest, service worker, icons, print sample |
| `Rg-Accounting-App/` | Accounting app placeholder | `.github/` directory only in current tree |
| `Rg-Accounting-Entry-Trial/` | RG Accounting Entry Trial | Single-file HTML app, manifest, service worker, README |
| `Rg-Accounting-Entry/` | RG Accounting Entry | Single-file HTML app, manifest, service worker, icons, README |
| `rg-accounting/` | RG Accounting | Single-file HTML app, manifest, service worker, icons, README |
| `rg-sales-report/` | RG Sales Report | Single-file HTML app, manifest, service worker, icons, README |
| `rgec/` | RG Electricity Calculator | Single-file HTML app, manifest, service worker, app image |

**Important:** Folder names and app titles are not interchangeable. Keep each app's existing folder name, entry filename, manifest paths, asset paths, and deployment URL stable unless an explicit change is requested.

---

## 2. App documentation

### 2.1 RG Payroll Manager — `RG Payroll Manager/`

- **Entry file:** `RG_Attendance_Manager_1.0.html`
- **Packaging:** One HTML application file in the repository.
- **Implementation note:** The repository currently contains no separate CSS, JavaScript, manifest, or service-worker file in this folder. The app's implementation is therefore contained in the HTML file.
- **Documentation boundary:** Detailed page names, business rules, print templates, and keyboard shortcuts must be confirmed against the relevant HTML source before being treated as guaranteed behaviour.

### 2.2 RG Bank Diary — `RG-Bank-Diary/`

- **Repository contents:** `README.md` and `icon.svg`.
- **Important:** No `index.html`, manifest, or service worker is currently listed in this folder. Do not describe it as a working/deployable PWA based only on the folder name or icon.
- Keep the existing README and icon unless a specific update is requested.

### 2.3 RG Calendar — `RG-Calendar/`

- **Entry file:** `index.html`
- **Supporting files:** `rg-calendar.css`, `rg-calendar.js`, `bs-calendar-data.js`, `manifest.webmanifest`, `sw.js`, and `icons/icon.svg`.
- **Purpose and visible UI:** RG Calendar page with an install action and a reusable BS/AD calendar/date-picker module.
- **Date picker behaviour confirmed in source:**
  - Supports Bikram Sambat (BS) and Gregorian (AD) modes.
  - The calendar title control switches between BS and AD mode.
  - Year and month fields support typing/searching and filtering options.
  - Up/Down arrow keys move the active year/month option; Enter selects the active option; Escape closes the option list.
  - Enter commits a typed date; Escape cancels the current typed edit and restores the rendered date.
  - Selecting a day updates the selected date; clicking outside the open picker closes it.
  - The weekday labels support English and Nepali display.
- **Styling:** System UI font stack; responsive small-screen layout with a compact page/card treatment at narrow widths.
- **PWA:** Registers `sw.js` and handles the browser's install prompt when available.
- **Offline note:** The service worker is responsible for caching. Actual offline success must be verified in a browser after installation and a successful first online load.

### 2.4 RG Interest Calculator — `RG-Interest-Calculator/`

- **Entry file:** `index.html`
- **Supporting files:** `rg-calendar.css`, `rg-calendar.js`, `manifest.webmanifest`, `sw.js`, app icons, and print-sample assets.
- **Visible app sections confirmed in source:** Main Page, Calculator, Reports, Settings, About Us, and Loan Profile.
- **Calculator/report scope visible in source:** Simple interest, compound interest, EMI/loan repayment schedule, loan profile management, and repayment reports.
- **Data and settings:** The source uses browser `localStorage` for at least the calendar-language setting. The settings UI includes calendar language, loan-profile, backup, backup-folder, restore, About, and Log Out actions. Do not assume every menu item is fully cloud-backed.
- **Actions visible in UI:** Print, Excel export, and Excel import controls are present in the app source. Report printing has dedicated print CSS and a report-only print layout.
- **Styling:** Green palette with white panels/cards, bordered rounded controls, system font stack, sticky top header, desktop side navigation, and compact mobile navigation. Responsive breakpoints include 760px and 430px; print styles hide navigation/actions and format report tables.
- **Date support:** Reuses the RG BS/AD date-picker module and supports English/Nepali calendar language.
- **Keyboard:** The shared date picker supports the keyboard behaviour documented under RG Calendar. Do not claim global calculator keyboard shortcuts unless they are explicitly implemented in the source.

### 2.5 RG Accounting Entry Trial — `Rg-Accounting-Entry-Trial/`

- **Entry file:** `index.html`
- **Supporting files:** `manifest.webmanifest`, `sw.js`, and `README.md`.
- **Packaging:** Large single-file HTML application with embedded styles and application logic.
- **Visible accounting areas confirmed from source:** Main/dashboard, Entry, Ledger, Reports, Masters, Settings, Language, About, and detailed report pages.
- **Accounting UI characteristics:** Green/soft-green visual theme, panel-based forms, action grids, responsive form layouts, ledger tables, and report/ledger print-specific CSS.
- **Responsive behaviour:** Form grids collapse to one column on narrower screens; action buttons use a two-column layout on small screens; desktop and mobile navigation layouts differ.
- **Printing:** Dedicated print modes exist for ledger and report output. Print styles hide controls and navigation and format company header, report title, tables, and footer content.
- **Important:** This is a separate Trial app folder. Do not silently replace, redirect, or merge it with the published RG Accounting Entry folder.

### 2.6 RG Accounting Entry — `Rg-Accounting-Entry/`

- **Entry file:** `index.html`
- **Supporting files:** `manifest.webmanifest`, `sw.js`, `README.md`, app icons, and favicon/touch icon.
- **Packaging:** Large single-file HTML application with embedded CSS and JavaScript.
- **Visible pages confirmed in source:** Main Page, Ledger, Reports, Entry, Settings, Language, Masters, About, All Entries Report, and Report Detail.
- **Styling:** Green accounting theme using CSS variables; panel/card layout; responsive form and navigation rules; desktop/mobile layout differences; fixed mobile bottom navigation; action grids and ledger filter/table layouts.
- **Accounting and data handling:** The app source contains entry, ledger, report, master/settings, and browser-side data logic. Exact accounting rules must be documented from the current implementation, not inferred from page labels.
- **Printing:** Dedicated print CSS supports current-page and ledger/report print modes, company letterhead, report headings, tables, and print footer elements. Print-only styles hide app controls and unrelated pages.
- **PWA:** Has a web app manifest, service worker, and install icon assets. Offline behaviour must be tested in the actual deployed browser; the presence of a service worker alone is not proof that every route and feature works offline.
- **Important:** Keep this app separate from `Rg-Accounting-Entry-Trial/` and `rg-accounting/`. Do not copy code or data between these folders unless explicitly requested.

### 2.7 RG Accounting — `rg-accounting/`

- **Entry file:** `index.html`
- **Supporting files:** `manifest.webmanifest`, `sw.js`, `README.md`, icons, and favicon/touch icon.
- **Packaging:** Large single-file HTML application with embedded styles and JavaScript.
- **Styling:** Light/dark colour-scheme CSS variables, responsive dashboard cards, forms, tables, desktop sidebar, and mobile bottom navigation.
- **Visible UI elements confirmed in source:** Dashboard metrics, company selection, navigation, data-entry forms, searchable select controls, report tabs, backup/import/logout controls, and toast messages.
- **Responsive behaviour:** Sidebar is hidden on smaller screens and replaced by bottom navigation; dashboard cards and form grids adapt to tablet/mobile widths.
- **Printing:** Source includes print-specific letterhead, report/ledger table formatting, and styles that hide navigation, inputs, and interactive controls.
- **Important:** This is a distinct RG Accounting app folder, not an alias for RG Accounting Entry. Preserve its own data namespace, assets, and deployment path.

### 2.8 RG Sales Report — `rg-sales-report/`

- **Entry file:** `index.html`
- **Supporting files:** `manifest.json`, `service-worker.js`, icon assets, and `README.txt`.
- **Packaging:** Single-file HTML app with a PWA manifest and service worker.
- **Documentation boundary:** Detailed report fields, import/export behaviour, data persistence, and keyboard controls must be checked against the app source before being documented as guaranteed features.

### 2.9 RG Electricity Calculator — `rgec/`

- **Entry file:** `index.html`
- **Supporting files:** `manifest.webmanifest`, `sw.js`, and `rg_electricity_calculator.png`.
- **Visible UI confirmed in source:** RG Electricity Calculator branding, Settings menu, Nepali/English language selection, Consumer Management, Tariff Management, Rebate/Penalty/VAT, Backup, Restore, About Us, and Log out controls.
- **Styling:** Single-file app with embedded styles; the source includes responsive and mobile-oriented layout rules.
- **PWA:** Includes a manifest and service worker.
- **Documentation boundary:** Calculation formula details and exact persistence/backup behaviour should be confirmed against the relevant application logic before being stated as specifications.

---

## 3. Styling and responsive UI standards

These are documentation and maintenance expectations, not permission to redesign existing apps.

1. **Preserve each app's current identity.** Do not impose one app's colours, typography, navigation, spacing, or page structure on another app.
2. Preserve existing CSS variables, font stacks, borders, shadows, radii, spacing, icons, and responsive breakpoints unless the user explicitly requests a design change.
3. Preserve the existing mobile and desktop navigation model for each app. Do not replace bottom navigation with a sidebar or vice versa without an explicit request.
4. Keep forms, filters, action areas, previews, tables, and print areas in their existing order and locations.
5. Respect device safe-area insets where the app already uses them.
6. Keep touch targets usable on mobile and avoid introducing horizontal page overflow. Tables may use their existing internal horizontal-scroll wrappers.
7. Preserve accessibility labels and semantic controls such as `button`, `label`, `input`, `select`, and navigation labels.
8. Do not add decorative backgrounds, borders, animations, or extra cards to an existing UI unless requested.

## 4. Behaviour and keyboard documentation rules

- Document only keyboard shortcuts that are actually bound in the current source.
- Where keyboard navigation is implemented, record the exact key, focused control, and result. Do not generalise a date-picker shortcut into a global app shortcut.
- Preserve Enter, Escape, Arrow-key, Tab, and focus behaviour already implemented.
- Do not introduce automatic focus, cursor movement, or keyboard interception as an unrelated change.
- For searchable dropdowns, document filtering, active-option movement, selection, and dismissal separately.
- For dialogs and menus, preserve existing open/close, outside-click, and Escape behaviour where implemented.

## 5. Shared Backup and Export rules

These repository-wide rules apply to apps that store user/business data and implement the relevant feature.

### 5.1 Backup files and retention

- Each applicable app must have its own dedicated `Backup` folder.
- Keep at most two backup files per app:
  - `<AppName>_Latest_Backup.json`
  - `<AppName>_Previous_Backup.json`
- On a successful new backup, rotate the current Latest file to Previous, then write the new Latest file.
- Remove other backup files from that app's dedicated Backup folder after a successful rotation.
- Automatic Backup and Manual Backup must use the same two files and rotation process.

### 5.2 Automatic backup trigger

Automatic backup/download must occur only after a successful data-changing operation:
- Add
- Edit
- Import
- Delete
- A saved Settings change

Do **not** trigger automatic backup merely because the app opens/reloads, a page or tab is visited, records are viewed, or filters/search/sorting change. Failed, cancelled, or unchanged operations must not trigger a backup. Manual Backup remains user-initiated.

### 5.3 Manual backup destination

- Manual Backup must ask the user to select/authorise the base destination folder, or reuse an already-authorised app-specific backup folder.
- Where supported, open the picker at Downloads using `startIn: 'downloads'`.
- The selected Downloads folder is the base. The app creates/uses:
  `Selected folder/Rg apps/<App Name>/Backup/`
- The user should not need to create the `Rg apps`, app-name, or `Backup` subfolders manually.
- Never write directly into the general Downloads root.
- If the browser cannot verify/use the selected Downloads folder or permission is unavailable, explain the limitation. Do not silently fall back to a direct Downloads-root download.

### 5.4 Exported Data

- Each applicable app must keep `Exported Data` separate from `Backup`.
- Keep a maximum of two files **per export category/type**, not two files across the whole Exported Data folder.
- When a third file is exported in a category, remove/replace the oldest file in that category.
- Export categories are independent: exporting one category must not delete files from another.
- Preserve each app's existing export categories, filenames, and formats.

### 5.5 Compatibility and testing

- Preserve existing data, calculations, validation, authentication, UI, and export formats while changing backup/export behaviour.
- Prefer the File System Access API when supported and after permission is granted.
- Ordinary browser downloads may not reliably overwrite old files; do not claim exact two-file retention in that fallback mode.
- Test backup rotation, restore compatibility, and category-specific export retention on a real supported browser/device. A syntax check alone is not a runtime test.

## 6. PWA, deployment, and offline rules

- Preserve each app's own manifest, service-worker filename, cache strategy, icon paths, and relative asset paths.
- Do not assume all apps use the same manifest filename: this repository contains both `manifest.webmanifest` and `manifest.json`.
- A service worker being present does not prove complete offline support. Verify first-load caching, reload while offline, navigation between app pages, and access to required assets.
- Do not change cache names or asset lists without checking the corresponding app's actual files and deployment base path.
- Keep app folders independent so one app's service worker/cache scope does not unintentionally control another app.
- When deploying under GitHub Pages subpaths, verify all links and assets are relative to the app's folder.
- Do not rename or move app folders without checking links, manifest start URLs, service-worker scope, and existing shared URLs.

## 7. Print and export rules

- Print only the intended report, ledger, certificate, or other selected content; do not print unrelated navigation or app controls.
- Preserve app-specific company headers, report titles, table layouts, signatures, footers, and page-break rules.
- Do not apply another app's print template to the current app.
- Preserve existing Excel/CSV/JSON formats and export categories unless the user explicitly requests a format change.
- Verify print preview for blank pages, clipped columns, missing headings, and unintended UI content.

## 8. Change-control rules — IMPORTANT

1. **Change only what the user explicitly requests.**
2. **Do not redesign an app or make unrelated improvements.**
3. Do not modify another app folder when the request concerns one specific app.
4. Do not merge Trial and production app folders or reuse another app's storage namespace.
5. Before changing code, inspect the actual current source and identify the exact relevant function, styles, and event handlers.
6. Preserve existing data and backwards compatibility. Do not clear, reset, or migrate user data without an explicit requirement and a safe migration plan.
7. Do not claim a feature is implemented or tested unless source inspection or a real test supports the claim.
8. Update this root README when repository structure or shared standards change. Keep app-specific implementation details in that app's own README as well.
9. If an app folder contains only a README, icon, placeholder, or partial source, state that fact rather than inventing implementation details.

## 9. Acceptance checklist

- [ ] Root README describes all app folders currently present in the repository.
- [ ] App-specific README files remain in their respective app folders.
- [ ] Each app's source files, manifest, service worker, and assets remain in their existing paths unless explicitly changed.
- [ ] Styling, responsive behaviour, page structure, and keyboard controls are documented only where source-confirmed.
- [ ] Backup and export retention rules are applied only to apps that implement those features.
- [ ] Each app's data remains isolated from other apps.
- [ ] Print output contains only the intended content.
- [ ] Offline behaviour is tested, not inferred from the existence of a service worker.
- [ ] No unrelated app functionality or design is changed.
