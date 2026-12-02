# LBSNAA Folio — UPSC Endless Notebook

A touch-friendly, installable notebook for UPSC preparation, designed for tablets such as the Redmi Pad 2. It runs in the browser, stores notes on your device, and supports offline use after the first visit.

## Run or install on your Redmi Pad 2

1. Publish this repository with GitHub Pages (or serve it over HTTPS from another static host). A service worker and installable PWA require HTTPS, except when testing on localhost.
2. Open the hosted site in Chrome on your tablet and wait for it to load once.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
4. Open **LBSNAA Folio** from the home screen. After the first successful load, the app shell is available offline.

Opening `index.html` directly as a `file://` URL will not enable service-worker installation or offline caching. For local testing, use a local HTTP server, for example `python3 -m http.server 8080`.

## Notebook features

- Separate topics for GS I–IV, Essay, Current Affairs, and an Optional subject; add your own subjects and topic sheets.
- Long, auto-extending pages with dotted, Cornell, ruled, grid, and plain templates.
- Stylus-first handwriting with pen, highlighter, eraser, line, and box tools; touch scrolling is enabled by default, and finger drawing can be toggled on.
- Sticky-note cards, revision stars, topic search, undo, PNG export, and print/PDF.
- Notes persist in IndexedDB on the device. Use **Export notes backup** regularly to save a portable JSON backup; restore it from the same sidebar.

Notes are stored locally in the browser profile and are not synced to an account. Clearing browser data can remove them, so keep backups.
