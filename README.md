# Nodexa Mind Map App
Connect your thoughts

Static PWA. No build step.

## Upload
Upload all files to the root of the GitHub repository (same names), then wait about 5 minutes.
GitHub Pages: branch `main`, folder root. Open the app twice with internet to get the update.

## Files
index.html, manifest.json, sw.js (cache nodexa-v18), icon-192.png, icon-512.png, icon-maskable.png, nodexa-title.png, README.md

## This update
- Bottom toolbar: Delete | Shape | Add | Note | Colour
- Boxes resize to fit text; shapes are redrawn, not stretched
- Fixed: theme Save & Apply / Cancel buttons were not showing
- Fixed: false zoom after multi-select or group drag
- 3-line button now closes the sidebar as well as opening it
- Close animation for sidebar and dialogs, slide animation for the left toolbar
- Image/PDF export includes the full width of large boxes

Tested in automated phone-size Chromium with touch emulation. Not tested on a real phone.

Icons: white corners removed; separate maskable icon added (needs a new APK).
