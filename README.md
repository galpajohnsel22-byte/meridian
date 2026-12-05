# Meridian — Secure Classroom Assessments

A single-page quiz and assessment app for students and teachers, built on Firebase.

## What's in this folder

| File | What it is |
|---|---|
| `Meridian.html` | **The whole app in one file**, with the Firebase settings included. Open this to run it. |
| `index.html` | The same app for hosting, but it loads settings from `firebase-config.js`. |
| `firebase-config.js` | Your Firebase web settings (public by design). Used by `index.html` only. |
| `manifest.webmanifest` | Makes the app installable (name, colours, icons). |
| `icon-192.png`, `icon-512.png` | App icons. |
| `icon-maskable-512.png` | Android adaptive icon (safe-zone artwork). |
| `apple-touch-icon.png` | iPhone / iPad home-screen icon. |
| `favicon.svg` | Browser tab icon. |
| `MeridianBanner.png`, `MeridianBanner2.png` | Link-preview images for sharing. |
| `firestore.rules` | Database security rules. |
| `scripts/` | Regenerates the icons/banners and the single-file build. |

## Run it

**Quickest:** open `Meridian.html` in a browser. Everything is in that one file.

**As a local site** (needed for "Install app" and for links to work properly):

```sh
python3 -m http.server 8000
# then open http://localhost:8000/
```

## Install it as an app

Install prompts need the app served over **HTTPS** (or `localhost`), not opened from a file.

- **Android / Chrome / Edge:** open the site, then menu → *Install app* (or the install icon in the address bar).
- **iPhone / iPad (Safari):** open the site → Share → *Add to Home Screen*.
- **Desktop Chrome / Edge:** install icon in the address bar, or menu → *Install*.

It then opens in its own window with the Meridian icon.

## Hosting

Upload the files to any static host (Firebase Hosting, Netlify, Vercel, GitHub Pages, or your
school's server). Then:

1. In the Firebase console → **Authentication → Settings → Authorized domains**, add your new domain.
   Sign-in fails on domains that aren't listed.
2. Keep `firestore.rules` deployed as-is unless you intend to change access rules.

## Regenerating assets

```sh
node scripts/make-assets.mjs        # icons, banners, favicon
node scripts/build-standalone.mjs   # rebuild Meridian.html from index.html
```

## Notes

- The Firebase project ID and the existing `onrender.com` web address still contain the old
  name. They were left alone so existing links and teacher accounts keep working.
- The app records integrity signals (tab switches, paste attempts, screenshots, device type)
  during a quiz. The in-app Privacy Notice describes this; your school should review it with
  its Data Protection Officer.
