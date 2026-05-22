# Technical Design page

## Improper tile swapping.
Initially, when you would try to swap two tiles into a match, it would remove every tile of one type on the board. That wasn't supposed to happen, of course.

**How did we fix this?**

Instead of checking the whole row, we used an flood fill algorithm to check if we should continue to check the tiles depending on if the type matches or not, rather than the whole tile.

---

## Individual score multiplied times the amount of tiles matching
We had a problem where the individual scores were multiplied, as if it was seeing 5 for each tile matched.
**How did we fix this?**
The root cause was that GameData.CurrentPoints and GameData.ScorePerType were being tracked independently and getting out of sync with each other. CurrentPoints was being incremented directly in MedicineMatch with GameData.CurrentPoints += points, while ScorePerType was being updated separately — meaning the total shown in the UI did not reflect the actual sum of the individual type scores.

The fix was to stop tracking CurrentPoints independently altogether. Instead, UpdateTotalPointsDisplay in GameUI now calculates the total by summing all values in GameData.ScorePerType on every UI update, and then assigns that sum to GameData.CurrentPoints. This guarantees the total is always derived from the same source as the individual scores and can never drift out of sync.

> The GameData.CurrentPoints += points line was removed from MedicineMatch entirely since the total is now always calculated from ScorePerType rather than being maintained as a separate running value.
---

## Cascading.
At first, we had an issue that when you made a match at the top row, it would snap into position rather than smoothly cascade down.

**How did we fix this?**
---