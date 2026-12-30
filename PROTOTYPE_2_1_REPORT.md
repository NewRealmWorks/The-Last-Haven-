# Prototype 2.1 — Implementation and Test Report

## Changes

- Stockpiles and Stone Warehouses now each add 100 Wood and 100 Stone capacity. Existing base capacities and building costs remain unchanged; Granaries still add Food capacity only.
- A Quarry automatically assigns up to two villagers. Each worker has an independent work timer and task state, mines 2 Stone per 8 seconds actually spent at the Quarry, then carries a visible Stone load to a reachable Stone Warehouse.
- Stone is credited only after the worker reaches a warehouse and capacity is available. Workers retain their cargo while storage is full, no warehouse is reachable, or a route fails; they retry, and building-layout changes invalidate delivery routes.

## Verification

An instrumented headless-Chrome simulation passed checks for starting resources and costs; capacity values and UI updates after Stockpile, Stone Warehouse, and Granary construction; one- and two-worker Quarry staffing and third-worker rejection; both workers' independent 8-second production; paused work timers while traveling; continued work by one miner while the other carries Stone; and delayed Stone credit until successful delivery. It also confirmed visible carried loads, retained cargo when no Warehouse was available or a route was blocked, retry after the Warehouse became available, Lumber production, farming/food delivery in the test run, and foot-traffic marks created by actual villager movement.

The page and module ran in Chrome without observed JavaScript errors. This was an automated browser simulation, not a manual gameplay session. No separate Node syntax check was run because Node.js is unavailable. No deployment or release was performed.
