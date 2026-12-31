# Prototype 2.7 — Wildlife Population and Forest Expansion

## Files in the separate 2.7 package

- `index.html` — updated prototype, based on the corrected Prototype 2.6 source.
- `README.md` — Prototype 2.7 overview and preserved version history.
- `PROTOTYPE_2_7_REPORT.md` — this implementation and validation report.
- `The_Last_Haven_Prototype_2_7.zip` — separate ZIP package containing the three files above.

## Changes

- Increased the four wildlife zones from 3 to 6 deer each: 24 maximum deer overall, with 2 protected deer per zone and 8 protected overall.
- Marked two living deer in each zone as protected. Per-zone target reservations prevent concurrent Hunters from selecting protected deer, and kill confirmation rechecks both the individual protection flag and population minimum. Hunters continue searching at a wider radius when a zone has no huntable deer.
- Preserved independent, game-speed-scaled recovery intervals of 45 simulated seconds per missing deer. Further harvests do not restart an active timer; failed spawns retry after 5 simulated seconds.
- Prevented duplicate wildlife spawn positions and tree overlap. Protected deer continue normal movement, grazing, and fleeing.
- Added 110 deterministic trees: up to 14 in each outer woodland, 8 in each of four map-corner clusters, and 22 scattered wilderness trees. The initial active count is 224, compared with 114 from the corrected 2.6 source (+96%). New trees stay outside the central settlement/build area and leave clearance around wildlife zones.
- Removed fully harvested trees from the active tree list so they no longer obstruct wildlife spawning or navigation. Lumber camps reserve trees during approach/chopping to avoid duplicate assignment.
- Preserved the 78×78 map, existing four zone locations, buildings, economy, and shared 0.5×/1×/2×/3× simulation timing.

## Validation

- All 32 focused headless-Chrome assertions passed. They covered four zones and 24 initial deer, protected-deer marking/selection, simultaneous reservations and kill enforcement, searching another zone, recovery cadence and retry behavior, all four game speeds, map bounds, unique tree positions, building clearances, deer/tree clearance, and removal of harvested trees from wildlife checks.
- A 150-simulated-second gameplay run assigned two Hunters, completed hunts without dropping any zone below two deer, delivered meat to a Granary, and delivered Lumber Camp wood to storage.
- A rendered browser view confirmed the 2.7 page/HUD, increased outer woodland clusters, and open center around the settlement.
- No matched JavaScript/runtime errors were reported during the browser run.

## Remaining limitations

- Manual extended-play testing and performance profiling are not included in this local prototype update.
- Automated browser validation used headless Chromium only; no cross-browser matrix was run.
- No deployment or publishing was performed.
