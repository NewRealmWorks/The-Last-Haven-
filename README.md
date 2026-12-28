# The Last Haven — Prototype 0.3

A small browser-based 3D settlement-builder prototype using Three.js.

## Run locally
Serve `index.html` from a local web server (ES modules are used, so opening the file directly may be blocked by some browsers).

## Deploy to Cloudflare Pages
Static site settings:
- Framework preset: None
- Build command: leave empty
- Build output directory: `.` (repository root)
- Root directory: default

Three.js is loaded from jsDelivr at runtime, so the browser needs an internet connection.

## Controls
- W / A / S / D: move camera
- Q / E: rotate camera
- Left mouse + drag: pan camera
- Right mouse + drag: rotate camera
- Mouse wheel: zoom
- Left click: place selected building
- Hold Ctrl while clicking: keep selected building active

## Lumber gathering
1. Build a **Stockpile** (8 wood).
2. Build a **Lumber camp** (10 wood).
3. An available villager will automatically work at each lumber camp.
4. The worker walks to a nearby tree, chops it, carries 3 wood back to the stockpile, and repeats.
5. Trees can be harvested three times before disappearing.

The stockpile is currently a functional delivery destination; stored resources are not visually represented inside it. This is an early prototype: workers are assigned automatically, one per lumber camp, and there is no manual job assignment or storage capacity yet.
