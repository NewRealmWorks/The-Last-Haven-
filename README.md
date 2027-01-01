# The Last Haven — Prototype 2.8.2

## Changes in Prototype 2.8.2

- Added an articulated wrist pivot so the lumberjack's axe remains attached to the hand while the shoulder, elbow, and wrist coordinate the backswing, forward/downward strike, impact, and recovery.
- Repositioned the axe handle through the hand for a firmer grip and corrected the resting blade orientation.
- Added slightly varied, simulation-timed chopping cadence. The existing 2.8-second gathering timer and lumber work cycle are unchanged.
- Preserved tree working positions, tree transforms, resource rates, movement, delivery, and all non-lumber features.

## Changes in Prototype 2.8.1

- Repositioned lumber loads onto a raised supporting hand, using two shared-geometry logs carried over the shoulder and behind the head; walking keeps the support pose while legs continue to stride.
- Reworked axe and hoe grip transforms. Lumberjacks lift the axe outward, drive it forward and down, and pitch the diagonally set blade through the stroke; farming uses a simulation-timed ground-directed hoe stroke.
- Lumberjacks now select a reachable, tree-size-aware work position outside the foliage, leave clearance from neighboring trees, and face the trunk before chopping.
- Added a restrained quarry striking motion and a slight forward lean while existing stones are carried on the back; stone and hunter-meat load models/placements remain unchanged.
- Added more persistent villager clothing, hair, facial-feature, headband/hat, and proportion variants. All added variants reuse shared geometries and materials.
- Existing gameplay mechanics, movement speeds, job timers, gathering rates, resources, deliveries, map, wildlife, buildings, terrain, and UI are unchanged.

## Prototype 2.8 — Villager Model and Animation Overhaul

## Changes in Prototype 2.8

- Replaced the placeholder villagers with one shared, articulated low-poly character construction featuring separate torso, head, arms, hands, legs, and feet; simple faces; textured medieval clothing; and persistent color, hair, and proportion variation.
- Added simulation-time idle, walking, lumber chopping, and farming poses with blended movement transitions and direction-facing preserved by the existing movement system.
- Added hand-attached axe, hoe, and bow equipment that follows job assignment and hides for idle villagers. Hunter meat loads remain attached to the hand and replace the bow while carried.
- Reused shared model geometry, clothing texture, and materials; retained the existing villager root groups, names, status labels, jobs, pathfinding, and resource logic.

## Prototype 2.7 — Wildlife Population and Forest Expansion

## Changes in Prototype 2.7

- Expanded each of the four independent wildlife zones to 6 deer, with a protected minimum of 2 per zone (24 maximum and 8 protected overall).
- Marked two deer per zone as protected, reserved eligible targets before pursuit, and rechecked protection and population before a kill, preventing concurrent Hunters from hunting below the minimum.
- Kept the 45-second per-deer recovery cadence, with independent zone timers, safe 5-second spawn retries, and no reset when another deer is harvested during an active countdown.
- Increased wilderness tree density with irregular outer-woodland and corner clusters plus scattered edge trees, while leaving the central buildable area and deer spawn clearings open.
- Removed fully harvested trees from wildlife obstruction checks and reserve trees while Lumber workers travel to and chop them.
- Increased the active tree count from 114 in the corrected 2.6 source to 224 at startup (+110, about 96%).

## Prototype 2.6 corrections

- Replaced the indistinct animal silhouette with a low-poly deer model featuring a long neck, slender legs, and antlers.
- Corrected chase speeds so hunters can catch fleeing deer; deer now graze, stay inside map bounds, and do not move once caught or fallen.
- Improved the bow/hand attachment and use a single meat bundle that switches in place for delivery.
- Hunters expand their search radius from 22 to the 78-unit map width as local deer become scarce; population recovery remains capped by each wildlife zone and waits 45 simulated seconds after a harvest.
- Confirmed hunting, harvest, retries, deer movement, and recovery continue using the shared game-speed simulation.

# The Last Haven — Prototype 2.5

## Changes in Prototype 2.5

- Added a compact four-choice game-speed selector (0.5×, 1×, 2×, 3×), defaulting to 1×.
- Simulation systems share scaled game-time delta. Faster settings use bounded substeps so villager movement and job timers remain synchronized without large frame steps.
- Camera controls, UI responsiveness, rendering cadence, and gameplay balance values are unchanged.

## Changes in Prototype 2.4

- Buildings may now be placed over trees. A tree is removed only after placement checks pass and the building is successfully created.
- Tree clearing uses the building footprint and accounts for building yaw; the Farm uses its plot and shed geometry because it intentionally has no villager collision footprint.
- Removed trees are deleted from the scene and resource list. Lumber workers targeting a cleared tree are safely returned to idle; workers already carrying Wood can finish delivery.
- Clearing grants no Wood. Construction costs, placement boundaries, building overlap rules, and camera controls are unchanged.

## Changes in Prototype 2.3

- Added soft, irregular green ground shading and scattered exposed-soil patches using a single non-repeating canvas texture.
- Added sparse, clustered grass tufts and small wildflowers using shared geometries and three instanced meshes.
- Kept all new vegetation decorative and outside existing building clearances. The ground remains flat so building, villager, resource, and footpath coordinates behave as before.

## Changes in Prototype 2.2

- Expanded the terrain and footpath surface from 60×60 to 78×78 world units (+30%).
- Expanded the buildable boundary from ±17 to ±22 units, keeping the starting village and its layout unchanged.
- Added 48 trees in four irregular outer woodland clusters and a low-poly outer terrain rim, with clear land around the village for settlement growth.
- Increased maximum camera zoom-out and bounded camera panning to the expanded map; press **R** to return to the starting village.
- Extended the existing footpath coordinate mapping across the larger terrain. No fog-of-war or map unlocking was added.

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
