# RG Calendar

A reusable, dependency-free JavaScript calendar for Nepali Bikram Sambat (BS) and Gregorian (AD) dates. It is based on the tested BS calendar data and conversion logic already used in RG Electricity Calculator.

## Files
- `index.html` — live demo page.
- `rg-calendar.js` — reusable calendar component and conversion API.
- `rg-calendar.css` — component styles.
- `bs-calendar-data.js` — standalone copy of the BS calendar dataset for reference/data maintenance. The current component bundles the same dataset so it works with only its JS and CSS files.

## Use in another RG app
Add the stylesheet and script:
```html
<link rel="stylesheet" href="https://rgramu15-maker.github.io/rg-apps/RG-Calendar/rg-calendar.css">
<script src="https://rgramu15-maker.github.io/rg-apps/RG-Calendar/rg-calendar.js"></script>
<div id="my-date"></div>
<script>
const calendar = new RGCalendar({
  container: '#my-date',
  mode: 'BS',          // or 'AD'
  language: 'en',      // or 'ne'
  value: '2083-09-14',
  onChange: function(date) {
    console.log(date.bs, date.ad, date.adDisplay);
  }
});
</script>
```

## API
- `new RGCalendar(options)` — mount the picker.
- Options: `container` (element or selector), `value` (BS YYYY-MM-DD or AD DD-Mmm-YYYY), `mode` (`BS`/`AD`), `language` (`en`/`ne`), `onChange(result)`.
- `calendar.getValue()` — returns `{bs, ad}`.
- `calendar.setValue(value)` — set a valid BS or AD date.
- `calendar.destroy()` — remove the component.
- `RGCalendar.convert.bsToAd(year, month, day)`, `RGCalendar.convert.adToBs(year, month, day)`, `RGCalendar.convert.daysInBSMonth(year, month)`, `RGCalendar.convert.isValidBSDate(year, month, day)`.

## Supported range
BS years **1991–2200**, using the same month-day dataset carried in the RG Electricity Calculator at extraction time. AD dates are selectable only when they convert into this supported BS range.

## Notes
The library is standalone and does not depend on RG Electricity Calculator's database, language globals, or app-specific DOM IDs. Each RG app can load it independently. Keep this library's conversion dataset synchronized if the source calendar dataset is updated later.

## Install as an app (PWA)
The demo is also configured as a Progressive Web App:
- `manifest.webmanifest` provides the app name, standalone display, theme, and icons.
- `sw.js` caches the app shell and calendar assets for repeat/offline loading.
- `icons/icon.svg` is the install/app icon.
- On supported browsers, use the browser's **Install app** / **Add to Home screen** option. The in-page Install button appears when the browser exposes the install prompt.

## Use the reusable JavaScript in another app
The PWA files are only for installing the standalone RG Calendar demo. Other RG apps can continue using the shared component directly with the CSS and JS URLs above; they do not need to install this PWA or register its service worker.
