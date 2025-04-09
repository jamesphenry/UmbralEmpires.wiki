# 6.1 Structures Overview & Building Process (*)

Structures are the core components of a base, enabling resource generation, production, research, and defense.

* **Purpose:** Each structure provides specific benefits, such as increasing economic output, boosting construction/production/research speed, providing energy, increasing population/area limits, enabling unit production, or contributing to base defense.
* **Levels:** Most structures can be upgraded through multiple levels, with each level typically increasing the structure's benefits but also costing more credits, potentially requiring more energy/population/area, and taking longer to build.
* **Requirements:** Many structures have prerequisites, such as specific technology levels or existing base structures.
* **Building Process:**
    * **Selection:** Player selects a structure type to build/upgrade via UI (target level = Current Level + 1).
    * **Queueing:** Add orders to a base-specific queue (Limit: 5 items).
        * **Predictive Validation:** On queue add, check if future Tech/limits (Energy, Pop, Area) will be met based on projected queue completions. Fails if prediction shows insufficient resources/limits. Credits not checked here.
    * **Starting Construction (Dequeue):** When item reaches queue front:
        * **Credit Check & Deduction:** Check `Player Credits >= Cost`. If NO, **Pause** queue; resume when affordable. If YES, deduct Credits.
        * **Final Limit Check:** Final check for Energy, Pop, Area limits *(safeguard)*.
    * **Active Building & Timer:**
        * **Timer:** `Build Time (seconds) = (Structure Credit Cost / Base Construction Capacity) * 3600`. Uses granular real-time timer.
    * **Completion:** Structure level increments; base stats update. Next queued item attempts to start.
    * **Queue Management:**
        * **Cancellation:** Can cancel from queue before start (no cost/refund).
        * **Invalidation:** Items automatically removed if prerequisites become invalid due to other completions/cancellations.
* **Downgrading/Scrapping:**
    * Players can choose to downgrade (one level) or demolish (all levels) structures.
    * **Process:** This is an **instant** action.
    * **Credit Refund:** Immediately refunds **75%** of the **original Credit cost** paid for the level(s) being removed.
    * **Validation:** Action fails if it would violate **any** base limit (i.e., cause Energy Consumption > Production, OR Population Used > Max Population, OR Area Used > Max Area).