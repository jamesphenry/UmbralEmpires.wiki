# 7.1 Fleet Composition & Size Limit

Fleets are groups of ships used for exploration, attack, defense, and other tasks.

* **Composition:** A fleet can consist of various types and quantities of ship units. Fleets arriving at the same location owned by the player automatically merge. Player and AI fleets can coexist at the same location unless hostile actions are taken.
* **Command:** Fleets require explicit commands to perform actions like moving or attacking.
* **Fleet Size:** The total value (sum of credit costs) of all ships within a single fleet.
* **Empire Fleet Limit:** There is a maximum total size (value) of *all* fleets a player's empire can support simultaneously.
    * **Calculation:** This limit is based on the empire's total Production Capacity (e.g., `Total Production Capacity * 2500`).
    * **Impact:** If the limit is reached, no new units can be built until the limit is increased or existing units are lost/scrapped.
