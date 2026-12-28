# The Last Haven — Prototype 1.0

A browser-based low-poly 3D settlement-builder prototype.

## Controls
- WASD: move camera
- Left mouse drag: pan
- Right mouse drag: rotate
- Mouse wheel: zoom
- Left click: place selected building
- Ctrl + click: keep the selected building active for repeated placement

## Prototype 1.0
- Villagers have generic fantasy names instead of numbered labels.
- Each villager gets hungry every 40 seconds (staggered so they do not all visit at once).
- Hungry villagers pause their current activity, walk to the nearest stockpile, consume 1 food, and then resume their previous activity.
- Villagers show `(Getting Food)`, `(Eating)`, or `(Hungry)` status while handling food needs.
- Food is deducted when a villager reaches the stockpile. If there is no stockpile or no food available, the villager remains hungry and retries when possible.
- The existing farm harvest/delivery and lumber gathering/delivery loops remain in place.

Extract the ZIP and upload `index.html` and `README.md` to the GitHub repository's `main` branch. Do not upload the ZIP itself.
