# 6.1 Structures Overview & Building Process (*)

Structures are the core components of a base, enabling resource generation, production, research, and defense.

* **Purpose:** Each structure provides specific benefits, such as increasing economic output, boosting construction/production/research speed, providing energy, increasing population/area limits, enabling unit production, or contributing to base defense.
* **Levels:** Most structures can be upgraded through multiple levels, with each level typically increasing the structure's benefits but also costing more credits, potentially requiring more energy/population/area, and taking longer to build.
* **Requirements:** Many structures have prerequisites, such as specific technology levels or existing base structures.
* **Building Process (Needs Detail):**
    * **Initiation:** Player selects structure/upgrade via UI.
    * **Cost Deduction:** Credit cost deducted immediately *(TBC)*.
    * **Resource Check:** Requires sufficient Energy, Population, Area.
    * **Construction Queue:** Each base has its own queue *(TBC)*. One item active per queue.
    * **Time Calculation:** `Build Time (hours) = Structure Credit Cost / Base Construction Capacity`.
    * **Completion:** Structure level finishes, effects applied.
    * **Downgrading/Scrapping:** Possible, yields partial refund/discount *(TBC)*.

*(This section requires further discussion on TBC items: cost deduction timing, queue details, exact capacity calcs, scrapping mechanics).*