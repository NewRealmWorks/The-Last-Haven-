# Prototype 2.6 — Wildlife and Hunters

## Implemented

- Added an initial population of deer in four outer woodland regions. Deer wander independently, change direction occasionally, avoid building obstacles, and flee from nearby Hunters.
- Added gradual wildlife recovery. A harvested deer reduces its local zone population, and the zone attempts to spawn one replacement after 45 seconds of simulated recovery time.
- Added a low-poly Hunter's Shack at an economy cost of **14 wood and 4 stone**. Each shack supports up to two assigned Hunter workers.
- Added Hunter bow equipment and a visible meat bundle during transport.
- Added a complete sequence: search, pursue, hunt, fallen deer, harvest, carry meat, and Granary delivery. Food is credited only after successful delivery.
- Hunting, harvesting, search retries, meat retry delays, deer movement, and recovery are all advanced through the shared simulation delta and therefore respect every game speed.

## Hunting Rules

- Hunters search for living, unclaimed deer within 22 world units of their shack.
- One Hunter claims one deer; a claimed deer cannot be claimed by another Hunter.
- Hunting takes 2.2 simulated seconds. The deer then visibly falls and remains in the scene.
- Harvesting takes 3 simulated seconds. The body disappears after harvest and 4 units of meat enter the Hunter's carried load.
- Meat is delivered to the nearest reachable Granary. Full storage or an unavailable route retains the load and retries.
- Deer population recovery adds one deer at a time to underfilled local zones after 45 simulated seconds.

## Tests

- Chrome smoke test loaded the page without matched JavaScript, network, or syntax errors.
- Desktop screenshot visually confirmed the 2.6 UI, Hunter Shack tool, deer models, and existing village.
- Instrumented headless-Chromium assertions passed: 17 checks covering the 2.6 title and tool, construction cost, initial deer population and map spawning, bow equipment, deer claiming, fallen and harvest states, meat cargo, successful Granary delivery, bow restoration, population recovery, deer flee updates, and all 0.5×/1×/2×/3× speed settings.
- Existing Prototype 2.5 movement, camera, Farm, Lumber Camp, Quarry, food, speed, and building-placement loops remain in place and use the same shared simulation delta.

## Limitations

- Manual gameplay playtesting was not performed.
- Hunting target movement and recovery should be validated with a full manual session.
- No automated browser-engine matrix beyond headless Chromium was performed.
- No deployment or live-site modification was performed.
