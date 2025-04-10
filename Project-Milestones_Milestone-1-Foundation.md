# 10.1 Milestone 1 (v0.1.0 - "Foundation")

* **Goal:** Implement the foundational home base loop, including a data-driven architecture for core game definitions ("basemod"). Allow the player to start, manage basic resources, and build initial structures based on loaded data.

> [!NOTE]
> This milestone focuses purely on the single-player, single-base experience AND establishing the core data-driven architecture.

* **Player Start:**
    * Begins with one randomly located home astro (Planet, Earthly Terrain).
    * Astro stats define base potentials/capacities (loaded from basemod data).
    * Base starts with Lvl 1 Urban Structure, 5 Energy, 500 Credits (initial state, potentially configurable via starting conditions data).

* **Core Features Task List:**
    - [ ] **Architecture:** Design core data definition format (e.g., JSON) for structures, technologies, potentially units, resources, etc.
    - [ ] **Architecture:** Implement system to load and parse these data files at startup ("basemod").
    - [ ] **Architecture:** Ensure core game logic (building, resource calcs) uses the loaded data definitions, not hardcoded values.
    - [ ] **Resource/Limit Tracking:** Implement tracking for Credits, Energy, Construction Capacity, Production Capacity, Population, Area (values likely influenced by loaded data).
    - [ ] **Resource/Limit Tracking:** Define and implement starting base values/conditions (potentially from loaded data) [*](Economy-Resources_Starting-Conditions).
    - [ ] **Structure Building:** Allow building initial structures *defined in the basemod*.
    - [ ] **Structure Building:** Respect costs (Credits, Energy, Pop, Area) and limits based on loaded structure definitions.
    - [ ] **Structure Building:** Implement build time calculation (`Cost / Const. Capacity`) using loaded costs [*](Economy-Resources_Key-Stats-Limits).
    - [ ] **Basic Time Progression:** Implement hourly "tick" for resource generation (Credits income based on base economy, potentially influenced by loaded structure data).
    - [ ] **Basic UI (Console.Gui):** Display base status (resources, limits, structures based on current game state).
    - [ ] **Basic UI (Console.Gui):** Provide a list of buildable structures *dynamically populated from loaded basemod data*.
    - [ ] **Basic UI (Console.Gui):** Allow the player to select and initiate the construction of a structure.
    - [ ] **Basic UI (Console.Gui):** Display active construction queue(s).
    - [ ] **Basic UI (Console.Gui):** Show basic feedback/event messages.

> [!IMPORTANT]
> Successfully implementing the data-driven architecture (`Architecture` tasks above) is critical and foundational for most other features in this milestone.

<details>
<summary>Click to view Milestone 1 Exclusions</summary>

* **Exclusions:**
    * No research completion (can build labs, but research doesn't progress yet, even if defined in data).
    * No ship building/unit production (can define Shipyards/units in data, but production disabled).
    * No fleets/movement.
    * No combat.
    * No AI opponents.
    * No colonization.
    * No trade.
    * No commanders.
    * No *actual* mod loading beyond the initial "basemod" (i.e., no system yet for users to provide their own override/addition files).

</details>