# Nodexa Mind Map App

Static PWA mind-mapping app. Upload the contents of this folder to the root of a GitHub repository and enable **Settings → Pages → Deploy from a branch → main / root**.

## Included
- `index.html` — app UI and functionality
- `manifest.json` — PWA name and install metadata
- `sw.js` — offline caching (includes the Nodexa title PNG)
- `icon-192.png`, `icon-512.png` — app icons
- `nodexa-title.png` — Nodexa wordmark PNG
- `BatMap-handoff.txt` — original project reference / handoff notes (not required by deployment)

## Requested Nodexa updates
1. Smooth UI, menu, sidebar, and dialog transitions
2. Drag selected boxes and move multi-selected groups
3. Two-finger pinch zoom + pan; single-finger canvas pan without zoom
4. Animated sidebar collapse/expand arrow
5. Bottom toolbar order: Delete, Add, Note, Shape, Colour
6. Theme preview with Save & Apply / Cancel
7. Random layout moved to the Work page's left tools
8. Box dimensions grow with longer text
9. Red note marker at the box bottom center
10. Smaller connector/port dots
11. Sidebar title uses the Nodexa title PNG
12. “Connect your thoughts” tagline below Nodexa

Existing app features and theme set are preserved; no framework/build step is required.
