LBSNAA Folio — Installable UPSC Endless Notebook (PWA)
====================================================

How to install as an app on your Redmi Pad 2 (Android Tablet):

Option A: Host locally or on any free static host (e.g., GitHub Pages / Netlify / local server)
1. Open the hosted URL in Google Chrome on your Redmi Pad 2.
2. Tap the three-dot menu (⋮) in Chrome -> select "Add to Home screen" or "Install app".
3. Launch "LBSNAA Folio" from your tablet home screen—it opens in full-screen standalone app mode and works offline using IndexedDB.

Note on local file:// URLs:
Chrome blocks Service Workers and some offline PWA install prompts over raw file:// paths, so serving the folder via a simple local HTTP server (for example: `python3 -m http.server 8080`) or any web host gives full offline PWA app behavior.
