# Prototype 2.8.1 — Villager Equipment, Animation, and Appearance Polish

## Baseline and inspection

- Based exclusively on the existing Prototype 2.8 package (`index.html`, `README.md`, and report); 2.8 files and ZIP were left unchanged.
- The prototype uses Three.js articulated hand/arm pivots. Axe and hoe equipment are attached to the right hand; lumber logs were a single horizontal root-level prop; quarry stones and Hunter meat are separate existing loads.

## Changes

- Moved lumber transportation to a two-log bundle parented to the left support hand. The raised arm carries the bundle above and behind the shoulder/head while the legs continue the existing walking cycle. Logs use shared geometry and stay in place until delivery.
- Replaced the fixed trunk-overlapping lumber destination with a reachable radial work point based on each tree's scaled canopy radius. Candidate points leave body clearance from the target and nearby trees, avoid building/path obstructions, and use a tighter work-arrival tolerance; workers continue to orient toward the trunk while chopping. Tree transforms and harvesting duration/rates are unchanged.
- Reversed the chopping pose from an inward across-the-torso swing to an outward lift followed by a forward/downward strike. Rotated the blade diagonally relative to the handle and added a simulation-time wrist pitch so the axe head leads toward the trunk, then returns to its neutral carry angle after chopping.
- Adjusted axe and hoe grips relative to the right hand. Lumber chopping now has a timed raised-to-downward strike; farmers make a distinct rhythmic forward/down hoe stroke synchronized to simulated farm time.
- Added a simulation-synchronized quarry strike pose. Stone carrying only adds a restrained forward lean; the existing back load geometry and placement are untouched.
- Preserved the Hunter's meat-load geometry, appearance, hand attachment, and switching logic.
- Expanded persistent, seed-based character appearance with clothing/hair/eye colors, five hairstyles, four face details, hats/headbands, and subtle independent body proportions. Reused shared model geometries and fabric textures.
- Kept the existing character model, root groups, game movement/pathfinding, status/name labels, job assignment, delivery logic, timers, speeds, and UI. No resource rates, economy, map or environment changes.

## Separate 2.8.1 deliverables

- `index.html` — updated prototype based directly on Prototype 2.8.
- `README.md` — release notes and retained version history.
- `PROTOTYPE_2_8_1_REPORT.md` — this report.
- `The_Last_Haven_Prototype_2_8_1.zip` — separate archive beside the package folder in the workspace root.

## Validation

- Opened and rendered the package in the browser; visually inspected the updated low-poly character and shoulder-supported log-carry pose.
- 12 browser-side assertions passed: six villagers have articulated models; seeded clothing/hair are varied and persistent; hand attachment points are correct; the two-log shared-geometry bundle attaches to the support hand, sits behind the face, and reaches the raised pose; axe/chop and hoe/farm poses move; quarry strike pose moves; existing stone/meat load arrangements remain intact; and animation state stays finite at 0.5×, 1×, 2×, and 3×.
- Advanced the existing settlement for 120 simulated seconds with multiple villagers active. The farm harvested/carried food and the lumber camp created a carried-log load; no non-finite animation state was observed.
- Confirmed the original hunter meat-load child positions were unchanged and the stone load still attaches at the villager root with its existing two-piece layout.
- Twelve browser checks passed for tree positioning and the refined chopping pose: reachable work points for 0.70× and 1.12× trees; two lumberjacks chopping different trees simultaneously; visible axes and animated strokes; at least 0.517 world units between worker roots and target-canopy edges; forward arm movement; blade drop from 1.82 to 0.66 world units; 0.429 units of forward axe-head travel; and return to neutral tool pitch after work.
- Rendered and visually inspected separate wind-up and strike frames in the browser; the axe now lifts beside the head and sweeps forward/down instead of lying across the torso.
- In the live gameplay view at 3× speed, a lumberjack reached a tree and raised the gathering event; the Wood inventory advanced, confirming the revised route still reaches the existing harvest/delivery flow.

## Remaining limitations

- Animations and carried props use procedural Three.js transforms; no skeletal animation pipeline exists in the 2.8 baseline.
- The quarry pose and stone-load structure were checked directly, but a full quarry-to-warehouse delivery cycle was not part of this browser run.
- Manual extended play, exhaustive multi-angle clipping checks for every randomized appearance, and cross-browser/device frame-rate profiling are not included.
- No deployment or publishing was performed.
