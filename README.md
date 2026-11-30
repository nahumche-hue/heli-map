# Israel Helicopter Map (offline PWA)

Chart: IAF  helicopter routes map, May 2026 (1:250,000), georeferenced to UTM 36N.

## Publish on GitHub Pages
1. Put all files from this folder in the **root** of a GitHub repo (or a subfolder, e.g. `heli-map/`).
2. Repo -> Settings -> Pages -> Source: *Deploy from a branch* -> Branch `main`, folder `/ (root)` -> Save.
3. Wait ~1 minute, open `https://<user>.github.io/<repo>/` on the phone (Safari on iPhone, Chrome on Android).
4. Open it once with internet and wait a few seconds so it caches, then Share -> **Add to Home Screen**.
5. Allow Location, and tap the compass button once for heading.

After the first load it works fully offline (airplane mode; GPS still works).

## Updating
Replace `index.html`, then change `VERSION` in `sw.js` (e.g. `heli-map-v2`) so phones refresh.
