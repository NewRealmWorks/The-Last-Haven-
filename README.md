# The Last Haven — Prototype 1.9.2

## Changes in Prototype 1.9.2

- Corrected the dirt-path canvas mapping so trails render at their actual world Z coordinates.

## Changes in Prototype 1.9.1

- Farms no longer add a villager movement-collision footprint, so villagers can walk through the plot to internal work positions.
- Farm placement restrictions, farm visuals, and collision footprints for every other building are unchanged.

## Changes in Prototype 1.9

- Villagers use cached multi-waypoint routes around building collision footprints.
- Building interaction points are selected only when a complete route is available.
- Starting and newly created villagers are moved to nearby clear spawn positions when needed.
- Food gathering and farming retry unreachable destinations, and harvest progress advances only while the farmer is at a valid work point.
- Existing terrain, buildings, manually designed scene elements, and foot-traffic path drawing are preserved.

## Prototype 1.8 notes

- Footpaths are drawn from small, actual villager position changes, including farmers walking around their plots. Large jumps and movement through building footprints are rejected.
- Starting trees that overlap building footprints are removed from the initial layout; newly placed Lumber Camps are rejected when too close to a tree.
- Existing worker navigation and building interaction logic from Prototype 1.7 is retained.

Open `index.html` in a modern browser. This is a local prototype package; it does not deploy or change the Cloudflare Pages site automatically.
