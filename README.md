# The Last Haven — Prototype 1.7

Prototype 1.7 focuses on worker navigation and building interactions.

## Changes
- Added dedicated interaction positions just outside building collision footprints for food collection and resource deliveries.
- Increased clearance around interaction positions so villagers do not need to stand against building walls.
- Expanded obstacle waypoint search from four corners to corners plus side approaches, improving navigation through tighter building layouts.
- Kept building collision boundaries in place; villagers should route around buildings rather than walk through them.
- Farm work targets are checked against solid building footprints before movement.

## Notes
This is a browser prototype. Please test the farmer, food-gathering villagers, and lumber worker around the Granary, Stockpile, and Lumber Camp. The live hosted version has not been changed; this ZIP is a separate prototype.
