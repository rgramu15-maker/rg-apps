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

<badge>Source-inspected UI specification</badge>

**App identity and package**
- **Display title:** RG Sales Report 1.0; short name: RG Sales.
- **Entry:** `index.html` (single-file HTML app with embedded CSS and JavaScript).
- **PWA files:** `manifest.json`, `service-worker.js`, `Icon/icon-192.png`, and `Icon/icon-512.png`.
- **Supporting documentation:** `README.txt`.
- **Purpose:** Offline, company-wise vehicle sales and weight-record management using Nepal BS dates and fiscal years.
- **Important:** This section describes the existing source UI and its current hierarchy. It is a reference for documenting/rebuilding the same structure, not permission to redesign or change the deployed app.

#### A. Screen and navigation hierarchy

```text
RG Sales Report 1.0
├── App Header (fixed/sticky)
│   ├── RG logo
│   ├── RG Sales Report brand
│   ├── "Offline sales & weight records" subtitle
│   └── Header Settings shortcut (⚙)
│
├── Company Selection / Company List (before login)
│   ├── Create Company form (expand/collapse)
│   ├── Company cards
│   │   ├── Company name
│   │   ├── Address
│   │   ├── Fiscal year
│   │   ├── Account name
│   │   └── Company action menu: Edit / Duplicate / Delete
│   └── Select a company → Company Login
│       ├── Password
│       ├── Show/Hide password
│       ├── Forget password?
│       └── Log In / Cancel
│
├── Main Workspace (after company login)
│   ├── Main navigation
│   │   ├── Entry
│   │   ├── Report
│   │   ├── Masters
│   │   └── Settings
│   │
│   ├── Entry
│   │   ├── Page title + active Fiscal Year
│   │   ├── Greeting Box
│   │   ├── Action Box: Print / Import (.xlsx) / Export (.xlsx)
│   │   ├── New Entry / Update Entry form (initially hidden)
│   │   ├── Incomplete Entry Reminders table
│   │   └── Entries table
│   │
│   ├── Report
│   │   ├── Page title: Sales Report
│   │   ├── Filter panel
│   │   │   ├── Transaction From (BS date)
│   │   │   ├── Transaction To (BS date)
│   │   │   ├── Status
│   │   │   ├── Item
│   │   │   └── Rate
│   │   └── Preview Box
│   │       ├── Company name and address
│   │       ├── Report title and period
│   │       ├── Account name
│   │       ├── Summary groups
│   │       └── Detailed report table
│   │
│   ├── Masters
│   │   ├── Add Item / Edit Item form (initially hidden)
│   │   ├── Search Items
│   │   └── Preview Box → Item List table
│   │
│   ├── Settings
│   │   ├── Language → Nepali / English
│   │   ├── Backup
│   │   ├── Set Auto Backup Folder
│   │   ├── Restore
│   │   ├── About Us
│   │   └── Log out
│   │
│   └── About Us
│       ├── Developer profile / hero
│       ├── Application description
│       ├── Main features
│       └── Developer information
│
├── Mobile navigation (Entry / Report / Masters / Settings)
├── Footer: app name, version, local-device data notice
└── Shared message / confirmation dialog
```

#### B. Overall visual design and layout

- **Theme:** Green-accented business application with a light/dark system colour scheme.
- **Colour tokens:** Background `#f4f7fb` / dark `#0d1424`; surface white / dark navy; secondary surface pale grey / dark blue; text dark charcoal / near-white; muted grey; green accent `#138a55` / dark-mode mint `#52d6a0`; red for destructive/error states; amber for warning states.
- **Typography:** System UI font stack for the application UI. The report preview/print sheet uses Arial/Helvetica; company name and address use Georgia/Times New Roman.
- **Panels:** White/dark surface panels with fine borders, rounded corners, and restrained shadows. Form controls have rounded borders and visible labels above fields.
- **Page hierarchy:** Page title first; then labelled sections and panels. The Entry and Masters forms are conditionally displayed. Report has a separate filter panel followed by a clearly labelled Preview Box.
- **Touch behaviour:** Tap highlight and default focus glow are deliberately suppressed in the current stylesheet. Do not add hover/tap decoration as an unsolicited redesign.
- **Searchable selects:** Native select controls are enhanced with a text search field and a filtered option list.
- **Messages:** A shared modal-style message/confirmation surface uses a dimmed backdrop, icon, heading, message text, and action buttons. Escape closes the message surface.

#### C. Header, navigation, and responsive layout

**Header**
- Displays the embedded RG logo, app title, short offline-sales subtitle, and a gear-shaped Settings shortcut.
- Header is fixed while scrolling: approximately 82px high on desktop and 76px on mobile.
- Brand/logo area is informational; the header Settings control is the interactive shortcut.

**Desktop (min-width: 901px)**
- Fixed header across the top.
- Fixed left navigation rail, approximately 220px wide, below the header.
- Main page content begins to the right of the navigation rail.
- Navigation contains icon + label for Entry, Report, Masters, and Settings.
- Main content scrolls independently in the page flow; footer aligns with the main-content offset.

**Tablet/mobile (max-width: 900px)**
- Header is fixed at the top; workspace reserves space below it.
- Navigation becomes a horizontal, scrollable row beneath the header.
- The separate fixed bottom navigation is hidden at this breakpoint; the top horizontal navigation is used.
- Main content uses compact side padding.
- Floating form action sits near the lower-right corner, above the bottom safe area/navigation region.
- Company cards and forms use a single-column layout on narrow screens.
- Small-screen styles include additional compact spacing at 430px and 560px breakpoints; login card has a further compact treatment below 380px.
- Preserve the actual breakpoint behaviour; do not assume a conventional bottom tab bar is active just because a mobile-nav element exists in the markup.

#### D. Entry screen — detailed UI and behaviour

**Top-to-bottom structure**
1. Page heading: **Entry**, with a short description and active fiscal year.
2. Greeting Box: time-sensitive greeting (Good Morning/Afternoon/Evening/Night), company name, welcome line, BS Miti, Gregorian date, weekday, and live Nepal time. Clock refreshes every second.
3. **Action Box:** Print, Import (.xlsx), Export (.xlsx). These actions apply to the active Entry tab.
4. **New Entry / Update Entry form:** hidden until opened; fields are arranged in a responsive grid.
5. **Incomplete Entry Reminders:** rows needing attention, with MITI sort control.
6. **Entries:** current fiscal-year entry count, View Report shortcut, and entry table.

**Entry form fields**
- MITI (BS date picker)
- VEHICLE NO
- BILL NO
- ITEM (Item Master selection)
- RATE
- BILLED WEIGHT
- ACTUAL WEIGHT
- DEDUCTION (%)
- Save Entry / Update Entry and Cancel

The form hint distinguishes a blank Actual Weight (Pending) from an Actual Weight of zero (Returned). Billed Weight is required; the other required fields and numeric limits are validated by the application.

**Entry list columns**
- S.N., MITI, VEHICLE NO, BILL NO, ITEM, RATE, BILLED WEIGHT, ACTUAL WEIGHT, DEDUCTION (%), STATUS, ACTION.
- Each row has a three-dot action menu with Edit and Delete.
- The table is intentionally wider than a phone viewport and uses its own horizontal-scroll wrapper.

**Incomplete reminder table**
- Uses the same transaction identity/weight fields plus status and row actions.
- MITI heading toggles ascending/descending sort.
- Clicking or keyboard-selecting a reminder row opens the entry for editing.
- Status badges display GAIN, LOSS, or EQUAL; Pending/Incomplete are internal completion states and are not shown as those weight-result labels.

**Weight calculation model documented by the source**
- Net Weight = Actual Weight × (1 − Deduction% ÷ 100), when Actual Weight is supplied.
- Net Amount = Net Weight × Rate.
- Weight Difference = Net Weight − Billed Weight.
- Difference Amount = Weight Difference × Rate.
- Weight result is Gain, Loss, or Equal according to the sign of Weight Difference.
- Completion status separately distinguishes Incomplete, Pending, Returned (Actual Weight = 0), and Complete.
- Do not conflate completion status with Gain/Loss/Equal.

#### E. Report screen — detailed UI and output

**Filters**
- Transaction From and Transaction To use BS `yyyy-mm-dd` dates.
- Status: ALL, Gain, Loss.
- Item: ALL plus items available in the filtered date/status range.
- Rate: ALL plus rates available in the currently filtered date/status/item range.
- Changing filters updates the report automatically.

**Preview Box**
- Company name centred in a large serif heading.
- Company address centred below it.
- Sales Report title and selected transaction period.
- Account name.
- Four grouped summary columns.
- Detailed table columns: S.N., MITI, VEHICLE NO, BILL NO, ITEM, RATE, BILLED WEIGHT, NET WEIGHT, NET AMOUNT, STATUS, WEIGHT DIFFERENCE, DIFFERENCE AMOUNT.
- Summary includes bill count, returned/pending/delivered vehicle counts, total billed/net weight, gain/loss weight and amount, and net gain/loss values.
- The report preview table has its own horizontal scroll on screen and remains vertically scrollable with the page.

**Print**
- Report Print uses a dedicated print-only container; the rest of the app is hidden while printing.
- A4 portrait, white background, company heading/address, report period, grouped summary, and detailed table.
- Print stylesheet repeats the table header and avoids breaking a data row across pages where possible.
- Screen preview uses a wide table; print mode constrains the table to printable page width.

#### F. Masters screen

- Page heading: **Masters** with the description “Manage item master records”.
- Add Item / Edit Item form is initially hidden.
- Fields: ITEM NAME and UNIT (default unit shown as KG).
- Search Items panel filters the visible item rows by item name or unit.
- Preview Box contains Item List table: S.N., ITEM, UNIT, ACTION.
- Item row action menu contains Edit and Delete.
- An item referenced by an existing entry cannot be deleted.
- Editing an item name updates matching saved entry item names.
- The source implements keyboard row selection and double-click-to-edit.

#### G. Company setup, login, and password recovery

**Create Company**
- Company Name, Account Name, Fiscal Year (format such as 2083/84), Address, Telephone, Email, Password, Confirm Password.
- Password recovery setup requires three distinct security questions and answers.
- Company cards display company name, address, fiscal year, and account name.
- Company menu: Edit, Duplicate, Delete.

**Login**
- Company Login card shows selected company and password field.
- Password has a show/hide eye control.
- Forget password flow verifies all three saved security answers before allowing a password reset.
- Cancel returns to the company list.

#### H. Settings and About Us

**Settings options**
1. Language: Nepali / English; selected language shows a tick.
2. Backup.
3. Set Auto Backup Folder.
4. Restore.
5. About Us.
6. Log out (when a company is logged in).

**About Us**
- Branded hero/profile card.
- About the application, main features, developer information, and privacy note.
- The source describes the app as an offline vehicle-wise sales/weight-record application whose data is stored in the browser on the current device.

#### I. Keyboard navigation — source-confirmed

| Focus / context | Key | Result |
|---|---|---|
| Searchable dropdown | Type text | Filter available options |
| Searchable dropdown | Arrow Down / Arrow Up | Move highlighted option |
| Searchable dropdown | Enter | Select highlighted option |
| Searchable dropdown | Escape | Close list and restore selected value |
| Entry form | Enter / Go | Move to next enabled form field; final field flow reaches Save/Cancel |
| Masters Item form | Enter / Go | Move to next enabled field; final field flow reaches Save/Cancel |
| Incomplete reminder row | Arrow Up / Arrow Down | Move active row selection |
| Incomplete reminder row | Enter / Space | Open selected entry for editing |
| Item Master row | Arrow Up / Arrow Down | Move active row selection |
| Item Master row | Enter / Space | Edit selected item |
| Item Master row | Double-click | Edit selected item |
| App message/confirmation | Escape | Close message surface |

**Important keyboard boundary:** The source does not establish a universal set of application-wide shortcuts. The behaviours above are control-specific. Do not invent Ctrl+S, Ctrl+P, global arrow navigation, or other shortcuts.

#### J. Data, backup, import/export, and offline behaviour

**Local data and company separation**
- Browser-side data is stored per app on the current device; company records are held separately and each company carries its own fiscal-year data, item master, and entries.
- App language preference is stored separately in browser local storage.
- Auto-backup directory handle is retained in IndexedDB so the user can re-authorise/use the chosen folder.

**JSON backup / restore**
- Full backup format identifier: `RG_SALES_REPORT_BACKUP`, version 2.
- Includes all company records and their data, active company, and language preference.
- Restore accepts the full multi-company backup and includes backward compatibility for older single-company backups.
- Restore explicitly warns that current company data will be replaced.
- Folder-based backup path: `Downloads/Rg apps/RG Sales Report/Backup/`.
- Rotation files: `RG_Sales_Report_Latest_Backup.json` and `RG_Sales_Report_Previous_Backup.json`; previous Latest is copied to Previous before writing the new Latest.
- Folder selection uses the File System Access API where available and asks for Downloads as the starting location. Browser support and permission are required.

**Excel**
- Entry import accepts `.xlsx`; it looks for an Entries worksheet first, otherwise the first worksheet.
- Import maps common heading variants for Miti, Vehicle No, Bill No, Item, Rate, Billed Weight, Actual Weight, and Deduction.
- Import validates records and skips invalid and duplicate rows, then reports imported/skipped/duplicate counts.
- Entry export is scoped to the current Entry or filtered Report page.
- Masters export/import is scoped to the current master type; the current visible Masters page is Item Master.
- An embedded offline XLSX reader/writer is present; do not assume an external network Excel library is required for the built-in workbook engine.

**PWA/offline**
- Manifest uses `start_url: ./`, `scope: ./`, standalone display, any orientation, green theme colour, and the two PNG app icons.
- Service worker cache name currently is `rg-sales-report-v1.0.6-pwa`.
- App shell cache includes `./`, `./index.html`, `./manifest.json`, and both icon PNG files.
- Same-origin GET requests are cache-first; successful network responses are cached; a failed fetch falls back to the cached app entry.
- The package README instructs users to open the HTTPS app online once and let the service worker finish installing before offline use.
- **Offline limitation:** The service worker shell list does not explicitly list a separate external asset bundle. Test real offline launch, refresh, page navigation, Excel import/export, and backup-folder access on the target browser. Folder APIs may require renewed permission and are not guaranteed offline.

#### K. Structure blueprint for future maintenance

Keep the existing single-file implementation and its page boundaries intact unless the user explicitly asks for a refactor. The conceptual modules are:

```text
rg-sales-report/
├── index.html                 # App shell, styles, page templates, logic, translations, XLSX engine
├── manifest.json              # Install metadata, app scope, icon references
├── service-worker.js          # App-shell cache and offline fetch handling
├── README.txt                 # Deployment and installation notes
└── Icon/
    ├── icon-192.png
    └── icon-512.png

Inside index.html (conceptual module map)
├── Theme tokens and responsive CSS
├── Shared header / navigation / workspace
├── Company management and authentication
├── Entry form, incomplete reminders, entry table
├── BS date input and date picker
├── Sales calculation and report filtering
├── Report preview and print layout
├── Item Master and searchable dropdown enhancement
├── Settings, language, About Us, messages
├── Local data persistence and fiscal-year handling
├── JSON backup / restore and backup-folder rotation
├── XLSX import / export
└── Offline XLSX engine and Nepali translation support
```

**Do not split the single-file app into separate modules as part of a documentation update.** If a future refactor is requested, preserve all existing IDs, selectors, event flows, local-storage keys, IndexedDB backup handle, manifest paths, service-worker scope, and data compatibility.

#### L. Important preservation requirements

- **IMPORTANT — UI must remain source-faithful:** Preserve the green theme, header, desktop fixed sidebar, mobile horizontal navigation, page order, floating form control, labelled boxes, forms, tables, and print design.
- **IMPORTANT — no unrelated changes:** A request about RG Sales Report does not authorise edits to Accounting, Calendar, Interest Calculator, Payroll, or other app folders.
- **IMPORTANT — data safety:** Never clear or overwrite local company data except during a user-confirmed restore or an explicitly approved migration.
- **IMPORTANT — calculation accuracy:** Keep completion status (Incomplete/Pending/Returned/Complete) separate from weight result (Gain/Loss/Equal).
- **IMPORTANT — keyboard behaviour:** Preserve the exact control-specific key navigation listed above; do not introduce global shortcuts.
- **IMPORTANT — documentation vs implementation:** This root README documents the current RG Sales Report source. It does not mean any new UI or code has been created by this README update.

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
