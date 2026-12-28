# The Last Haven — Prototype 0.2

A small browser-based 3D settlement-builder prototype using Three.js.

## Run locally
Open `index.html` from a local web server (ES modules are used, so opening the file directly may be blocked by some browsers).

## Deploy to Cloudflare Pages
This is a static site:
- Framework preset: None
- Build command: leave empty
- Build output directory: `.` (repository root)
- Root directory: leave default

The Three.js library is loaded from jsDelivr at runtime, so the browser needs an internet connection.

## Controls
- W / A / S / D: move the camera across the map
- Left mouse button + drag: pan camera
- Right mouse button + drag: rotate camera
- Mouse wheel: zoom
- Left click on open ground: place the selected building
- Hold Ctrl while clicking: keep the selected building active for repeated placement
- Without Ctrl, successful placement returns to Select mode

The pointer movement threshold prevents a camera pan from accidentally placing a building.
