# RG Accounting Entry — Source-of-Truth README

> **IMPORTANT — Read this before changing the app.** This document records the styling, layout, interaction and keyboard behaviour found in the current `index.html`, plus PWA configuration in `manifest.webmanifest` and `sw.js`. It is documentation, not a request to redesign the app. Preserve the existing UI unless a change is explicitly requested.

## 1. App identity and deployment

- App: **RG Accounting Entry**
- App/About version currently displayed: **1.0**
- Repository: `rgramu15-maker/rg-apps`
- App folder: `Rg-Accounting-Entry/`
- GitHub Pages path (when Pages serves this folder): `https://rgramu15-maker.github.io/rg-apps/Rg-Accounting-Entry/`
- Main app implementation is a single, large `index.html` (HTML, CSS and JavaScript are embedded).
- PWA files: `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.png`.

## 2. IMPORTANT — Styling specification (preserve)

### Theme tokens

The main design is a light-green accounting interface:

| Token | Current value | Use |
|---|---|---|
| `--green` / `--blue` | `#4f9b70` | Primary green and header/action colour |
| `--green2` / `--blue2` | `#e8f5ec` | Pale green surfaces |
| `--line` | `#d4e5d8` | Borders and separators |
| `--ink` | `#203329` | Main text |
| `--muted` | `#68796e` | Secondary text |
| `--red` | `#a33333` | Destructive/error accent |
| Body background | `#f1f7f2` | Page background |

- Font stack: system UI / Apple system font with **Noto Sans Devanagari** fallback.
- Base text size: 15px.
- Main content maximum width: 1050px in the compact/mobile layout.
- Panels: white background, 1px pale-green border, 14px radius, 18px padding (reduced on narrow screens), subtle shadow.
- Inputs/selects/textareas: white, green-grey border, 8px radius, inherited font, minimum height 44px; textarea minimum height 78px.
- Primary buttons: green with white text. Secondary buttons: pale green. Outline buttons: white with pale-green border.
- Tables: collapsed borders, pale-green header fill, horizontal row separators, numeric columns right aligned with tabular numerals; first/S.N. column centered.
- Searchable option list: white popup, border and shadow, scrollable list; active/hover option has pale-green/blue emphasis.
- Main button hover/active/focus effects are intentionally neutralised in CSS. Do not add decorative hover, pressed, transform, shadow or tap-highlight effects without explicit approval.

### Header, page layout and navigation

- Header is green, with a 56px app mark, app title/subtitle and a settings control.
- On narrow screens, navigation is a fixed bottom bar; page content reserves bottom space.
- At widths of 900px and above, navigation becomes a fixed left rail (220px wide, starting below the header); main content shifts right.
- Navigation selected state is shown primarily through green text/icon, not a filled button background.
- Floating action buttons are fixed near the lower-right area and shown only where applicable.
- Main greeting panel is green with white text and date tiles.
- Dashboard summary uses a four-column grid of pale-green cards; cards reflow on smaller screens.
- Standard page panels are stacked vertically. Tables with wide content scroll horizontally on small screens.
- Print styles intentionally hide navigation, buttons, filters/actions and non-print content, and isolate the requested report/ledger output.

### Responsive breakpoints found

- `max-width: 899px`: single-column form grid, tighter panel/header padding, mobile-oriented tables.
- `min-width: 900px`: left navigation rail and desktop content offset.
- `max-width: 560px`: action buttons use a two-column grid.
- `max-width: 520px`: greeting date tiles stack and action buttons remain two-up.

## 3. IMPORTANT — Pages and structure

The current app page containers include:

1. **Main** — greeting/date information, accounting summary cards and quick links to Ledger, Income & Expense, and Payable & Receivable.
2. **Entry** — Actions box (Excel import/export, Print/PDF, Share as Text, Scan Duplicates), initially hidden Entry Form, Filter Box (BS from/to dates and account), then Preview table.
3. **Ledger** — BS date range and account filters, followed by ledger preview.
4. **Reports** — report selection menu.
5. **All Entries Report** — filter panel and report preview, with Share as Text and Print/PDF actions.
6. **Report Detail** — generated report result and back navigation.
7. **Settings** — language, Auto Entry Settings, Masters, negative Cash/Bank policy, backup, device backup folder, restore, About Us and Log Out.
8. **Auto Entry Settings** — recurrence form and Auto Entry preview table.
9. **Language** — English / नेपाली selection; choice is saved on the device.
10. **Masters** — one company record and account master/search.
11. **About Us** — app/developer information.

The company portal also has company list, create company, login, forgot-password recovery, and edit-company screens.

## 4. IMPORTANT — Interaction and behaviour

### Entry and account fields

- Entry fields: BS Miti, Entry Type, Dr Account, Cr Account, Amount and Narration.
- Entry form is hidden until opened.
- Entry type choices in the current source: Receipt, Payment, Contra and Journal.
- Account selectors are converted into searchable custom option fields; the underlying native select is visually hidden.
- Account-side filtering and validation are implemented in JavaScript. Do not change those rules as a side effect of styling/documentation work.
- Entry save validates the BS date and requires a positive amount; form validation and account checks run before save.
- The current `openEntryForm()` implementation resets the form, opens the Entry page, reveals and scrolls to the form, then focuses the Miti field.
- Entry edit/copy/action behaviour is handled by delegated click handlers and the entry preview rendering code; verify the actual handler before changing action labels or behaviour.

### Searchable dropdown behaviour

- Focus/click opens the list and clears the search text.
- Typing filters options live.
- First matching option is highlighted by default.
- Clicking an option selects it.
- Selecting an option dispatches a change event and, in a form, moves focus to the next eligible control (with a specific exclusion for `newAccountName`).
- When focus leaves the dropdown, the list closes and the selected label is restored.

### Auto Entry

- Supports BS or AD calendar selection, recurrence interval, start date, default day selection where relevant, entry type, Dr/Cr accounts, amount and narration.
- Auto Entry preview shows recurrence, action and enabled state.
- Processing runs on app startup and is checked again while the app remains open (15-second interval) and when the page becomes visible. Browser timers do not run when the app is fully closed.
- Amount edits apply to future generated entries; already-posted entries are not retroactively changed (as stated in the form).

### Settings, messages and data

- Negative Cash/Bank policy offers **Allow with Warning** and **Block Transaction**.
- Backup/restore includes app storage data. Automatic on-device backup uses IndexedDB; downloadable JSON backup/restore is also supported.
- Automatic backup is scheduled after successful data-changing actions; it is not a watcher on every localStorage write.
- Company portal password and recovery answers are stored as salted PBKDF2 hashes on the device (as described by the implementation).
- English and Nepali UI labels are supported; language preference is stored locally.
- Custom message and confirmation dialogs are present, with OK and Cancel/confirm actions.
- Browser storage is device-local unless a separate synchronisation/backend layer is added. Do not describe this app as cloud-synchronised or multi-device synced based only on this source.

## 5. IMPORTANT — Keyboard navigation (verified behaviour)

### Searchable option fields

When focus is inside a custom searchable dropdown:

| Key | Implemented behaviour |
|---|---|
| **Arrow Down** | Move highlight to the next option (wraps at the end). |
| **Arrow Up** | Move highlight to the previous option (wraps at the beginning). |
| **Enter** | Select the highlighted option, or the first option if none is highlighted; then move focus to the next eligible form control. |
| **Escape** | Close the option list and restore the currently selected label. |
| **Typing** | Filter available options live. |

The same general keyboard handling is also present in the company portal's searchable select implementation.

### General keyboard use and limitations

- Ordinary inputs, buttons, links and form controls rely on browser-native keyboard behaviour and DOM order (normally Tab / Shift+Tab; Enter or Space on native buttons).
- No app-wide keyboard shortcut system was found in the inspected source.
- No custom global Tab-order manager was found; navigation and forms follow their rendered DOM order.
- **Accessibility caveat — IMPORTANT:** broad CSS rules explicitly remove outlines/focus-visible styling from buttons and navigation controls. This means keyboard focus may be difficult to see even though controls can still receive focus. Do not claim full keyboard accessibility or visible focus support.
- The source includes explicit focus calls in some flows (for example opening Entry focuses Miti; selecting a searchable option advances focus). Focus behaviour should be tested before modifying it.
- This README records the current implementation; it does not certify every page, dialog or browser combination as fully keyboard-accessible.

## 6. Reports and printing

- Report families include Ledger, Income & Expense, Payable & Receivable and All Entries Report.
- Report filters use BS date ranges and account selection where applicable.
- Print CSS targets A4 portrait with 10mm side/top and 18mm bottom margins, and page-number/app-name footer rules.
- Print output uses a company header, report title, tables and report-specific footer where applicable.
- Wide on-screen tables are converted to print-friendly width; table headers repeat and rows are kept together where possible.
- Print mode hides navigation, FABs, buttons, dialogs, form/filter controls and other non-print UI.
- Validate actual browser print preview/PDF for pagination; CSS cannot guarantee identical output across all browsers/printers.

## 7. PWA and offline behaviour

- Manifest: standalone display, any orientation, relative `./` start URL and scope, RG app icons at 192px and 512px.
- Service worker cache name currently: `rg-accounting-entry-shell-v6`.
- App shell cached: `./`, `index.html`, manifest and app icon assets.
- Nepali calendar JS/CSS CDN assets are opportunistically cached during service-worker installation when CORS/network access succeeds.
- Same-origin GET assets use cache-first after navigation handling; navigation is network-first with cached `index.html` fallback when offline.
- Service worker registration is restricted to HTTPS or localhost.
- Offline availability depends on a successful prior service-worker install/cache. Test first install online, then reload offline on each target browser/device.
- Accounting records remain in browser-local storage/IndexedDB on that device; service-worker caching does not synchronise user data between devices.

## 8. Change-control rules

1. **Do not redesign or restyle existing screens** unless the user explicitly requests it.
2. Preserve colours, spacing, typography, panels, page order, navigation placement, mobile/desktop breakpoints, button surface behaviour and print layout.
3. Keep changes limited to the requested function/bug. Avoid unrelated refactoring in the large `index.html`.
4. Do not silently change accounting rules, data keys, backup format, company login/recovery behaviour, BS date handling or report calculations.
5. Before a code change, inspect the exact function and its callers. After a change, run syntax checks and focused regression tests for the affected workflow.
6. When documenting behaviour, distinguish source-verified implementation from untested browser/device behaviour.
7. Keep this README in sync whenever styling, interactions, keyboard handling, storage, PWA or print behaviour changes.

## 9. Verification checklist

- [ ] Mobile bottom navigation and desktop left navigation both render correctly.
- [ ] Existing green/white theme, panel spacing, typography and button appearance remain unchanged.
- [ ] Entry, edit, account filtering, save and validation workflows work.
- [ ] Searchable selects support typing, Arrow Up/Down, Enter and Escape.
- [ ] Tab / Shift+Tab order is sensible; focus visibility limitation is understood.
- [ ] Auto Entry recurrence and generated-entry rules work.
- [ ] Reports and ledger filters/calculations work.
- [ ] Print preview contains only the intended report and has correct pagination.
- [ ] JSON backup and restore work; automatic local backup is available.
- [ ] PWA installs and previously cached app shell opens offline.
- [ ] No claim of cloud sync is made unless a real backend/sync implementation is added and verified.

---
**Scan basis:** `Rg-Accounting-Entry/index.html`, `manifest.webmanifest`, and `sw.js` on the repository `main` branch. This README documents the source snapshot inspected for this update.
