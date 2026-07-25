# Aim High Gadgets Hub — Mother Site

Static, dependency-free HTML/CSS/JS. No build step, no Node
required — this is a single self-contained index.html (logo and
favicon are embedded as base64, so it works even if you move or
zip the file on its own).

## Preview locally
Just double-click `index.html`, or serve it:

    python3 -m http.server 8000

Then open http://localhost:8000

## Deploy
Drag-and-drop the whole `aimhigh-mother-site/` folder onto Netlify,
or push it to a GitHub Pages repo root. Works as-is on either.

## Structure
    index.html                  → the mother/hub site
    aimhigh-empire/              → placeholder for the tech division site
    aimhigh-gadgets-hub/         → placeholder for the gadgets division site

The two "Enter site" buttons on the hub page link to
`./aimhigh-empire/` and `./aimhigh-gadgets-hub/` respectively —
once you build out those two sites and place them in these
folders, the links go live automatically. Until then they'll show
a directory listing or 404 depending on host, which is expected.
