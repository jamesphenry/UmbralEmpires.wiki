# 6.1 Structures Overview & Building Process

Structures are the core components of a base, enabling resource generation, production, research, and defense. Defenses are a special type of structure.

* **Purpose:** Each structure provides specific benefits, such as increasing economic output, boosting construction/production/research speed, providing energy, increasing population/area limits, enabling unit production, or contributing to base defense. Effects generally scale with the structure's level.

* **Levels:** Most structures can be upgraded through multiple levels. Building or upgrading increases the level by 1.

* **Requirements:** Many structures have prerequisites, such as specific technology levels having been researched (See [Technology List](Technology-Research_Technology-List)). All structures have resource costs and potentially consume Energy, Population, and Area per level.

* **Cost Scaling:**
    * The **Credit** cost listed in the [Structure List](Base-Building-Management_Structure-List) and [Defense List](Base-Building-Management_Defense-List) represents the cost for Level 1 (`BaseCost`). The cost to build the specific `Level L` increases exponentially:
        * `Cost(Level L) = floor(BaseCost * (1.5 ^ (L - 1)))`
    * **Resource Requirements (E/P/A):** The Energy, Population, and Area values listed in the tables represent the requirement *per level*. The total requirement for a structure at Level L is `RequirementPerLevel * L` (handling structures with 0 requirement per level). See [Structure Data Lookup](TODO-Link-To-DataLookup) for details.

* **Building Process:**
    * **Selection:** Player selects a structure type to build/upgrade via UI (target level = Current Level + 1).
    * **Queueing:** Add orders to a base-specific queue (Limit: 5 items).
        * **Predictive Validation:** On queue add, check if future Tech/limits (Energy, Pop, Area) will be met based on projected queue completions. Fails if prediction shows insufficient resources/limits. Credits not checked here.
        * **Queue Display:** UI should show items, estimated times, and potential conflicts.
    * **Starting Construction (Dequeue):** When item reaches queue front:
        * **Credit Check & Deduction:** Check `Player Credits >= Cost(TargetLevel)`. If NO, **Pause** queue; resume when affordable. If YES, deduct Credits.
        * **Final Limit Check:** Final check for Energy, Pop, Area limits *(safeguard)*. If fails, pause/error TBD.
    * **Active Building & Timer:**
        * **Timer:** `Build Time (seconds