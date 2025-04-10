# 10.1 Milestone 1 (v0.1.0 - "Foundation")

* **Goal:** Implement the foundational home base loop. Allow the player to start, manage basic resources, and build initial structures.

> [!NOTE]
> This milestone focuses purely on the single-player, single-base experience to establish the core economic and construction engine.

* **Player Start:**
    * Begins with one randomly located home astro (Planet, Earthly Terrain).
    * Astro stats define base potentials/capacities.
    * Base starts with Lvl 1 Urban Structure, 5 Energy, 500 Credits.

* **Core Features Task List:**
    - [ ] **Resource/Limit Tracking:** Implement tracking for Credits, Energy, Construction Capacity, Production Capacity, Population, Area.
    - [ ] **Resource/Limit Tracking:** Define and implement starting base values (e.g., Base Const. Capacity = 15 [*](Economy-Resources_Starting-Conditions), Base Prod. Capacity = 0 [*](Economy-Resources_Key-Stats-Limits)).
    - [ ] **Structure Building:** Allow building initial structures (Metal Refineries, Solar/Gas Plants, Research Labs, Shipyards, Urban Structures).
    - [ ] **Structure Building:** Respect costs (Credits, Energy, Pop, Area) and limits during build validation.
    - [ ] **Structure Building:** Implement build time calculation (`Cost / Const. Capacity` [*](Economy-Resources_Key-Stats-Limits)).
    - [ ] **Basic Time Progression:** Implement hourly "tick" for resource generation (Credits income based on base economy).
    - [ ] **Basic UI (Console.Gui):** Display base status (resources, limits, structures).
    - [ ] **Basic UI (Console.Gui):** Provide a list of buildable structures.
    - [ ] **Basic UI (Console.Gui):** Allow the player to select and initiate the construction of a structure.
    - [ ] **Basic UI (Console.Gui):** Display active construction queue(s).
    - [ ] **Basic UI (Console.Gui):** Show basic feedback/event messages.

<details>
<summary>Click to view Milestone 1 Exclusions</summary>

* **Exclusions:**
    * No research completion (can build labs, but research doesn't progress).
    * No ship building (can build Shipyards, but unit production disabled).
    * No fleets/movement.
    * No combat.
    * No AI opponents.
    * No colonization.
    * No trade.
    * No commanders.

</details>