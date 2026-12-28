# The Last Haven — Prototype 0.7

## Changes
- Lumber workers visibly carry a small log while returning to the stockpile. The log is removed when the wood is delivered.
- Farms automatically assign one available villager. The villager walks to the farm and works there.
- Each staffed farm completes a crop cycle every 10 seconds and harvests 3 food.
- A circular progress indicator above each farm fills during the crop cycle. Crops also visibly grow during the cycle and change appearance when ready.
- Food is consumed continuously according to population: 1.5 food per villager per minute.
- The resource HUD displays food production and consumption per minute. Each staffed farm produces 18 food per minute on average.
- With the starting population of 8 and one staffed farm, the settlement begins with a small food surplus.
- All other controls and systems from Prototype 0.6 are retained.

## Updating
1. Extract this ZIP.
2. Upload `index.html` and `README.md` to the root of the GitHub repository, replacing the previous versions.
3. Commit to `main` and wait for Cloudflare Pages to deploy.
4. Refresh https://the-last-haven.pages.dev/
