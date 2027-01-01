# Prototype 2.8.2 — Lumberjack Chopping Animation

## Baseline and deliverables

- Based on the repository's Prototype 2.8.1 source (`index.html`, README, and report).
- Kept the 2.8.1 report and source history unchanged. No 2.8.1 ZIP was present in the repository checkout.
- Added the 2.8.2 source, release notes, this report, and a separate `The_Last_Haven_Prototype_2_8_2.zip`.

## Changes

- Added a wrist pivot while preserving the existing hand position and the axe's hand attachment.
- Repositioned the axe so its handle passes through the hand, with its blade oriented forward from the grip.
- Replaced the repeated simple stroke with a simulation-timed sequence: backswing, short anticipation, forward/downward strike, impact settle, and recovery. Shoulder, elbow, wrist, supporting arm, and torso move together.
- Added a small per-worker cadence variation. The existing 2.8-second gathering timer, tree work point, lumber yield, movement, and delivery logic are unchanged.
- Updated the in-game version label and README. No farming, hunting, quarry, building, terrain, economy, or UI behavior was intentionally changed.

## Validation

- JavaScript module syntax check passed.
- Pose-curve checks passed at backswing, strike, and recovery keyframes; sampled pose values remained finite.
- Confirmed `updateLumberJobs()` is byte-for-byte identical to the 2.8.1 baseline.
- Confirmed the axe remains parented to the hand, and the hand remains under the new wrist pivot.
- Attempted a local browser run, but Three.js and OrbitControls could not load because the environment could not resolve `cdn.jsdelivr.net`. The UI shell loaded, but the game scene did not render.

## Remaining limitations

- Visual checks of multiple full chops, camera angles/distances, walking/chopping transitions, all four speed settings, and simultaneous lumberjacks could not be completed because the baseline's external Three.js CDN dependencies were unavailable in this environment.
- As a result, axe-to-trunk contact and clipping across character variants still need in-game visual confirmation.
