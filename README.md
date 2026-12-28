# The Last Haven — Prototype 0.6

## Changes
- Villagers now have name tags in the format `(Status) Name`, e.g. `(Idle) Villager 1` or `(Lumber) Villager 1`.
- When a villager is assigned to a lumber camp, the tag changes from Idle to Lumber.
- When selecting a building to place, a translucent full-building silhouette follows the cursor.
- The placement silhouette is green when placement is valid and red when blocked, out of bounds, unaffordable, or missing the required stockpile.
- The preview is only visual; it does not consume resources or reserve space. Actual placement still uses the existing placement rules.
- Existing game systems and controls are retained.

## Updating
1. Extract this ZIP.
2. Upload `index.html` and `README.md` to the root of the GitHub repository, replacing the previous versions.
3. Commit to `main` and wait for Cloudflare Pages to deploy.
4. Refresh https://the-last-haven.pages.dev/
