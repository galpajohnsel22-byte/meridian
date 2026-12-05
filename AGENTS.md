# Meridian — project notes

Single-file app: `index.html` (markup, styles, and all logic). Firebase web config lives in
`firebase-config.js`; security rules in `firestore.rules`.

Design decisions (academic restyle):
- Light theme, indigo accent (#3a5bbf), navy text (#1b2437): chosen for classroom
  projectors and printable reports. The dark neon theme was removed on purpose.
- UI text uses Inter; headings, score numerals and question copy use Source Serif 4.
- The stylesheet is inline in `index.html` (one `<style>` block) because the app is shipped
  as a single file. Keep it that way rather than splitting into an external CSS file.
- All element IDs, generated classes and inline style hooks used by the script must stay
  intact when restyling; JS writes markup in several places (quiz cards, gradebook rows,
  roster, item analysis, modals).
- Product name is Meridian (renamed from NebulaGuard). The Firebase project ID
  (`nebulaguard-b740a`) and deployment domain (`nebulaguard.onrender.com`) keep the old
  name on purpose — changing them would break auth and shared links.
- Brand assets are generated, not hand-edited: run `node scripts/make-assets.mjs` to rebuild
  `MeridianBanner.png`, `MeridianBanner2.png`, the PNG icons, and `favicon.svg` in the
  current palette. The script checks for overflow and overlapping blocks.
- Palette for assets matches the UI: #3a5bbf accent, #24407f deep, #1b2437 ink, #f6f7fb bg.

Standalone build: `node scripts/build-standalone.mjs` writes `Meridian.html`, the same app
with the Firebase config inlined so it works as a single file (no sibling `firebase-config.js`).
Rebuild it after editing `index.html`. Keep `index.html` + `firebase-config.js` as the source
of truth for hosting.

Run: `python3 -m http.server 3000` and open the preview.
