# 8.1 User Interface (UI)

The primary interface for Umbral Empires will be built using the [Console.Gui (gui.cs)](https://github.com/gui-cs/Terminal.Gui) library, providing a rich text-based user interface (TUI) suitable for strategic gameplay within a console environment.

* **Goal:** To present complex game information clearly and allow intuitive control over base management, fleet command, research, and other core activities.
* **Style:** Leverage Console.Gui's widgets (Windows, Frames, Buttons, Lists, Text Fields, etc.) to create distinct screens or panels for different game contexts (e.g., Galaxy Map, System View, Base Management screen, Fleet Details, Research Tree).
* **Milestone 1 Scope:** The initial UI for Milestone 1 ("Foundation") will focus on:
    * Displaying the status of the player's home base (resources, limits, existing structures).
    * Providing a list of buildable structures.
    * Allowing the player to select and initiate the construction of a structure.
    * Displaying active construction queue(s).
    * Basic feedback/event messages.
* **Future Development:** Subsequent milestones will expand the UI to cover galaxy/system map navigation, fleet controls, combat interface, research screen, etc.