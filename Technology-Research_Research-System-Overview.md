# 5.1 Research System Overview

Researching new technologies is crucial for unlocking advanced capabilities, structures, and units, forming a core part of empire progression.

* **Purpose:**
    * Increase the capabilities of ships and bases (e.g., passive bonuses to speed, armor, energy output, construction rates via specific techs like Stellar Drive, Armour, Energy, Cybernetics).
    * Unlock new structures (e.g., Computer unlocks Robotic Factories).
    * Unlock new ship units (e.g., various drive/weapon techs are prerequisites).
    * Grant access to more advanced tiers of technology.
* **Mechanics:**
    * Requires **Research Labs:** Technologies can only be researched at bases with Research Labs built. Most technologies require multiple Research Lab levels across the empire (sum of levels from all bases likely).
    * **Research Capacity:** The speed of research is determined by the empire's total Research Capacity (measured in Credits/hour). This capacity is increased primarily by Research Labs (each providing +8 research points/level) and the Artificial Intelligence technology (+5% boost per level). Base Research Capacity starts at 0.
    * **Cost & Time:** Each technology has a Credit cost. The time required to research is calculated as: `Research Time (hours) = Tech Credit Cost / Empire Research Capacity`.
    * **Prerequisites:** Many technologies require specific levels of other technologies to be researched first, creating a branching technology tree as detailed in the [Technology List](Technology-Research_Technology-List).
    * **Queue:** Players manage a single research queue for their empire. Only one technology can be actively researched at a time.