# Polyend Synth Field Guide - PWA

An installable, offline-capable version of the sound design field guide.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The guide itself. Everything is inline apart from the web fonts. |
| `manifest.webmanifest` | Name, icons, colours, standalone display mode. |
| `sw.js` | Service worker. Caches the shell and the fonts for offline use. |
| `icon-192.png`, `icon-512.png` | Standard app icons. |
| `icon-512-maskable.png` | Extra padding so Android's round mask does not crop it. |
| `apple-touch-icon.png` | iOS home screen icon. |

All paths are relative, so it works at a domain root or in a GitHub Pages
project subpath without editing anything.

## Deploying to GitHub Pages

```bash
# from the folder containing these files
git init
git add .
git commit -m "Polyend Synth field guide PWA"
git branch -M main
git remote add origin https://github.com/wkathomson/polyend-guide.git
git push -u origin main
```

Then on GitHub: **Settings → Pages → Source: Deploy from a branch →
`main` / `/ (root)` → Save.**

It goes live at `https://wkathomson.github.io/polyend-guide/` after a minute
or two. HTTPS is automatic, which matters because service workers refuse to
register over plain HTTP.

## Installing on your phone

**iOS (Safari only - Chrome on iOS cannot install PWAs)**
1. Open the URL in Safari.
2. Share button → Add to Home Screen.
3. It launches without browser chrome and works offline once opened.

**Android (Chrome)**
1. Open the URL.
2. Either accept the install prompt, or menu → Add to Home screen / Install app.

## Updating it later

The service worker is network-first for the app shell, so an edited
`index.html` will normally appear on the next launch while online.

If a phone stubbornly serves an old copy, **bump the version string in
`sw.js`**:

```js
const CACHE = 'polyend-guide-v2';   // was v1
```

Changing that value forces the old cache to be deleted on activation.

## Notes storage

The per-engine notes use `localStorage` when self-hosted, and the artifact
storage API when the same file is opened inside Claude - it detects which is
available, so one file works in both places.

`localStorage` is per origin and per browser. Two consequences worth knowing:

- Clearing site data wipes the notes.
- Notes do not sync between your phone and your laptop.

Both are handled by the **Export all** and **Import** buttons under the notes
field. Export writes a JSON file; Import merges it into the existing notes
rather than replacing them, so you can move notes between devices without
losing anything.

## Offline behaviour

The fonts (Archivo and IBM Plex) are fetched from Google Fonts on first load
and then cached. So open the guide once while online before relying on it in
a studio with no signal. If the fonts ever fail, the CSS falls back to system
faces and the layout still holds.
