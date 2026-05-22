# Technical Design page

## Improper tile swapping.
Initially, when you would try to swap two tiles into a match, it would remove every tile of one type on the board. That wasn't supposed to happen, of course.

**How did we fix this?**

Instead of checking the whole row, we used an flood fill algorithm to check if we should continue to check the tiles depending on if the type matches or not, rather than the whole tile.

---

## Individual score multiplied times the amount of tiles matching
We had a problem where the individual scores were multiplied, as if it was seeing 5 for each tile matched.

**How did we fix this?**
---

## Cascading.
At first, we had an issue that when you made a match at the top row, it would snap into position rather than smoothly cascade down.

**How did we fix this?**
---