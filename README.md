# The Last Haven — Prototype 0.1

A small browser-based 3D settlement-builder prototype using Three.js.

## Run locally
Open `index.html` from a local web server (ES modules are used, so opening the file directly may be blocked by some browsers).

## Deploy to Cloudflare Pages
This is a static site:
- Framework preset: None
- Build command: leave empty
- Build output directory: `/` (or `.` if the dashboard asks for a relative directory)
- Root directory: leave default

The Three.js library is loaded from jsDelivr at runtime, so the browser needs an internet connection.

## Controls
- Drag: rotate camera
- Pinch / mouse wheel: zoom
- Right-drag: pan
- Choose a building button, then tap/click open terrain to place it
