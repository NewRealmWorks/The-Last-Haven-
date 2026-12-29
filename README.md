# The Last Haven — Prototype 1.2

A browser-based, low-poly 3D settlement-builder prototype.

## What's new in 1.2
- Villagers gradually wear visible dirt paths into the grass through repeated movement.
- Footpaths form automatically around frequently travelled routes; no manual road tool is required.
- Existing villager movement and work routines are preserved; this lightweight implementation does not add road pathfinding or movement bonuses.
- Redesigned starting settlement: a loose village cluster around the Town Hall, with homes, farm, storage, well and lumber camp arranged to encourage organic paths.

## Existing systems retained
- Separate Stockpiles for wood and Granaries for food, each with 100 capacity.
- Workers pause collection when storage is full.
- Farmers walk around inside their fields while working.

## Controls
- WASD: move camera
- Q/E: rotate camera
- Left mouse drag: pan
- Right mouse drag: rotate
- Mouse wheel: zoom
- Left click: place selected building
- Ctrl + click: keep the selected building tool active

## Notes
Paths are visual traces of repeated foot traffic. Villagers do not yet use paths for route planning or receive speed bonuses. This is intentionally a small, low-cost step toward a more organic settlement simulation.
