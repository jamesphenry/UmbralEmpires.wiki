# 3.3 Coordinate System

A specific coordinate system is used to denote locations within the universe: `Galaxy:Region:System:Astro`

* **Galaxy:** Represents the specific galaxy (e.g., `A00`). For the single-player focus, we can initially use a fixed prefix, like `U00`.
* **Region:** A two-digit number representing the 10x10 grid location within the galaxy (row-column, e.g., `51` for row 5, column 1).
* **System:** A two-digit number representing the location of the star system within the region's grid (row-column, e.g., `09` for top-right).
* **Astro:** A two-part number representing the orbital position.
    * First digit: Star orbit number (e.g., `1` for the first orbit).
    * Second digit(s): Planetary orbit number within the star orbit (e.g., `0` for the main planet, `1`, `2`, etc., for moons).

**Example:** `U00:51:09:10` represents the first planet (`10`) in the star system at `09` within region `51` of galaxy `U00`. `U00:51:09:11` would be the first moon of that planet.