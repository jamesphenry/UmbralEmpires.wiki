# 10.1 Milestone 1 (v0.1.0 - "Foundation")

* **Goal:** Implement the foundational home base loop. Allow the player to start, manage basic resources, and build initial structures.

* **Player Start:**
    * Begins with one randomly located home astro (Planet, Earthly Terrain).
    * Astro stats define base potentials/capacities.
    * Base starts with Lvl 1 Urban Structure, 5 Energy, 500 Credits.

* **Core Features:**
    * **Resource/Limit Tracking:** Implement tracking for Credits, Energy, Construction Capacity, Production Capacity, Population, Area. Define starting base values (e.g., Const. Capacity).
    * **Structure Building:** Allow building initial structures (Metal Refineries, Solar/Gas Plants, Research Labs, Shipyards, Urban Structures). Respect costs, limits (Energy, Pop, Area). Implement build time calc (`Cost / Const. Capacity`).
    * **Basic Time Progression:** Implement hourly "tick" for resource generation (Credits income based on base economy).
    * **Basic UI (Console.Gui):** Display base status, list buildable structures, allow build initiation, show construction queue, basic messages.

* **Exclusions:** No research completion, no ship building (only placing Shipyards), no fleets/movement, no combat, no AI, no colonization, no trade, no commanders.