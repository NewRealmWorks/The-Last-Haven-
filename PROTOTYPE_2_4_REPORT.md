# Prototype 2.4 — Implementation and Test Report

## Changes

- Removed the Lumber Camp-only tree proximity rejection from both preview validity and construction confirmation.
- Added footprint intersection checks, including rotated footprints and the Farm plot/shed geometry. Trees are cleared only after a building has been created successfully.
- Removed cleared trees from the scene and tree list. A Lumber Camp targeting a removed tree resets safely; any Wood already being delivered is preserved.
- No Wood is awarded for clearing. Building costs, map limits, building overlap checks, and camera controls are unchanged.

## Verification

- **Automated browser tests:** 50 assertions passed in headless Chrome. Covered valid tree-overlap previews for all nine building types; preview movement and cancellation; failed-resource and out-of-bounds construction; building overlap rules; rotated footprint detection and construction; Farm plot/shed bounds; exact tree removal from the scene/list; and unchanged construction costs/no Wood reward.
- **Lumber safety:** Confirmed a visible tree remains available to Lumber Camps, a removed tree is no longer selectable, and a worker targeting a cleared tree returns to idle with its cached route cleared. Existing workers already carrying Wood are not cancelled by the clearing code.
- **Regression comparison:** 16 navigation, path, farming, lumber, quarry, hunger, and camera functions match Prototype 2.3 exactly. Starting tree distribution, starting building layout, camera setup, map dimensions, build limit, and costs also match.
- **Runtime smoke check:** The uninstrumented page rendered in Chrome without observed JavaScript errors.
- **Not performed:** Manual gameplay or full end-to-end production/delivery playthroughs. Prototype 2.3 has no player-facing building-rotation control; yaw handling was tested by rotating the preview in the isolated browser test. Trees were not movement obstacles in 2.3 (`pointBlocked()` checks building obstacles only), so no tree movement-collision system was added or changed.
