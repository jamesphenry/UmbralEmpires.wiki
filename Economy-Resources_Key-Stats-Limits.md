# 4.3 Key Stats & Limits (*)

Beyond Credits, several key statistics and limits govern a base's capabilities and the player's overall empire constraints. *(Detailed calculation methods TBD)*

* **Energy:** Production vs Consumption balance. Needed for structures/defenses. Produced by Power Plants. Base starts with 5 production. Insufficiency likely disables functions.
* **Construction Capacity:** Speed of structure building (Credits/hr). Increased by specific structures (Refineries, Factories). Base starts with default value (e.g., 12/hr?). Build Time = Cost / Capacity.
* **Production Capacity:** Speed of unit building (Credits/hr). Increased by Shipyards & production structures. Base starts with default value? Build Time = Cost / Capacity.
* **Research Capacity:** Speed of tech research (Credits/hr). Increased by Research Labs. Starts at 0? Research Time = Cost / Capacity.
* **Population:** Base limit vs usage. Limit increased by Urban Structures/Orbital Bases (uses Fertility). Usage required by most structures/defenses. Base starts with capacity from 1 Urban Structure.
* **Area:** Base limit vs usage. Limit based on Terrain Type, increased by Terraforming/Platforms. Usage required by most ground structures.
* **Fleet Size Limit:** Max total fleet value (Credits) supported by empire. Based on total Production Capacity (e.g., `Total Prod * 2500`).

*(This section requires significant further detail on specific calculation formulas and base values).*