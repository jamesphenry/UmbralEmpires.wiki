## Umbral Empires Prototype - Milestone 1: Foundation

This document outlines the initial steps for prototyping the "Umbral Empires" game based on the provided Game Design Document (GDD). The focus will be on achieving the goals set in **Milestone 1 (v0.1.0 - "Foundation")**.

### Core Objectives for this Prototype:

1.  **Player Start:** Implement the scenario where the player begins with a single home astro (Earthly Planet). The astro's stats should define the base's initial potentials and capacities. The starting base should have a Level 1 Urban Structure, 5 Energy, and 500 Credits.
2.  **Resource/Limit Tracking:** Establish tracking mechanisms for the following key stats and limits:
    * Credits
    * Energy
    * Construction Capacity (initial value needs definition, see notes below)
    * Production Capacity (initial value needs definition, see notes below)
    * Population
    * Area
3.  **Structure Building:** Enable the construction of the following initial structures:
    * Metal Refineries
    * Solar Plants
    * Gas Plants
    * Research Labs
    * Shipyards (note: only placement, no ship building yet)
    * Urban Structures
    Ensure that the building process respects the costs and limits for Energy, Population, and Area. Implement the calculation for build time: `Cost / Construction Capacity`.
4.  **Basic Time Progression:** Implement an hourly "tick" that generates Credits income based on the base's economy. The initial base economy starts at 0 and will increase as economic structures are built.
5.  **Basic UI (Console.Gui):** Develop a rudimentary text-based user interface using the [Console.Gui library](https://github.com/gui-cs/Terminal.Gui) to:
    * Display the current status of the player's home base (resources, limits, existing structures).
    * Present a list of structures that can be built.
    * Allow the player to select a structure and initiate its construction.
    * Show the active construction queue.
    * Provide basic feedback and event messages.

### Technical Considerations:

* **Language and Platform:** Use **C#** and **.NET 8** for development. The target platform is a Desktop Console Application.
* **Data Storage:** Utilize **Entity Framework Core (EF Core)** with **SQLite** for data persistence. Install the necessary package using `dotnet add package Microsoft.EntityFrameworkCore.Sqlite`.
* **UI Library:** Employ the **Console.Gui** library for building the user interface. Install it using `dotnet add package Terminal.Gui`.
* **Testing:** Implement **Unit Tests** using **xUnit** to verify the core game logic. Create a separate test project within the solution.
* **Project Structure:** Follow the proposed layered architecture:
    * `UmbralEmpires.Core` (Domain model and business logic)
    * `UmbralEmpires.Data` (Data persistence with EF Core)
    * `UmbralEmpires.Application` (Optional: Application-specific logic)
    * `UmbralEmpires.ConsoleApp` (Console UI)
    * `UmbralEmpires.Tests` (xUnit tests)
* **Code Style:** Adhere to the preferred code style, including top-level statements and file-scoped namespaces.
* **Design Patterns and Separation of Concerns:** Apply relevant design patterns and ensure a clear separation of concerns between different parts of the codebase.

### Next Steps for Development:

1.  **Set up the Solution:** Create a new solution in Rider IDE with the recommended project structure.
2.  **Define Core Entities:** Create C# classes in the `UmbralEmpires.Core` project to represent the key game entities like `Player`, `Astro`, `Base`, and `Structure`.
3.  **Implement Resource Tracking:** In the `UmbralEmpires.Core` project, create services or classes to manage the tracking of resources (Credits, Energy, Population, Area) and capacities (Construction, Production). Determine the initial value for Production Capacity based on the GDD (currently TBD). For Construction Capacity, the base value is 15 Credits/hr.
4.  **Implement Structure Logic:** Define classes for each buildable structure in `UmbralEmpires.Core`, including their costs, resource requirements, and effects on base stats (refer to the [Structure List](file:///UmbralEmpires.wiki/Base-Building-Management_Structure-List.md) and [Structures Overview](file:///UmbralEmpires.wiki/Base-Building-Management_Structures-Overview.md)).
5.  **Implement Building Process:** Create logic in `UmbralEmpires.Core` to handle the structure building process, including checking for resource availability, deducting costs, and calculating build time as per the formula. Use a queue to manage concurrent construction orders.
6.  **Implement Basic Time Tick:** Create a mechanism (e.g., a simple loop or timer in the console app) to simulate the passage of time and trigger hourly resource generation based on the `Total Base Economy`. The `Total Base Economy` is the sum of contributions from specific structures.
7.  **Develop Basic UI:** Using Console.Gui in the `UmbralEmpires.ConsoleApp` project, create the initial screens to display base information, list buildable structures, allow structure selection for building, and show the construction queue.
8.  **Set up Data Persistence:** Configure EF Core in the `UmbralEmpires.Data` project to map the core entities to SQLite database tables. Implement repositories to handle data access.
9.  **Write Unit Tests:** In the `UmbralEmpires.Tests` project, write unit tests to verify the correctness of the core game logic, such as resource calculations and the building process.

### Open Questions and Considerations:

* The initial value for **Production Capacity** needs to be defined based on the GDD. The [Starting Conditions](file:///UmbralEmpires.wiki/Economy-Resources_Starting-Conditions.md) mention a need for a defined base value.
* The exact calculation details for initial **Energy Production** need to be clarified. The [Starting Conditions](file:///UmbralEmpires.wiki/Economy-Resources_Starting-Conditions.md) state a base of 5 units. The [Key Stats & Limits](file:///UmbralEmpires.wiki/Economy-Resources_Key-Stats-Limits.md) section provides more detailed calculations for energy production from different plant types. For Milestone 1, focusing on the base value and Solar/Gas Plants might be sufficient.
* The initial **Construction Capacity** is stated as 15 Credits/hr.

By focusing on these initial objectives, we can establish a functional foundation for the "Umbral Empires" prototype and iteratively build upon it in future milestones. Remember, this is the current gitflow feature, so our discussion should remain within the constraints of this initial prototype. Let me know if you have any questions as we proceed!