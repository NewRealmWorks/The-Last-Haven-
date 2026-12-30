# The Last Haven — Prototype 2.1

## Changes in Prototype 2.1

- Stockpiles and Stone Warehouses each add 100 capacity for both Wood and Stone; Granaries remain dedicated to Food.
- Each Stone Quarry automatically staffs up to two villagers, each with an independent 8-second work timer.
- Quarry workers visibly carry 2 Stone to a reachable Stone Warehouse. Inventory is credited only on delivery; if a warehouse is missing, unreachable, or full, the worker retains the load and retries safely.

## Changes in Prototype 2.0

- Added a Stone Quarry that produces Stone over time.
- Added Stone House construction (16 wood and 12 stone); it follows existing House behavior and adds two villagers.
- Added Stone Warehouse construction (12 wood and 8 stone); each adds 100 stone storage capacity. The settlement has 100 base stone capacity.
- Added a stone capacity display. The existing starting amount remains 25; quarry production adds stone over time.
- New buildings use existing placement, collision, route, and worker assignment systems.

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
