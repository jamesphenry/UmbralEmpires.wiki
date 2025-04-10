# 9.6 Solution Structure (*)

To ensure Separation of Concerns (SoC), maintainability, and **support for potential multiple user interface implementations**, the project will adopt a layered architecture reflected in the C# solution structure.

*(Initial proposed structure - subject to refinement)*

1.  **`UmbralEmpires.sln`**: The main solution file.

2.  **`UmbralEmpires.Core` (.NET Library):**
    * **Purpose:** Contains the core domain model and business logic, independent of UI and data persistence concerns. Defines the essential entities, value objects, and domain rules.
    * **Contents:** Domain entities (e.g., `Player`, `Astro`, `Base`, `Structure`, `Technology`), Value Objects, Enums, Core interfaces (e.g., `IRepository<T>`), Domain Services/Logic.
    * **Dependencies:** None on other project layers. Minimal external dependencies.

3.  **`UmbralEmpires.Data` (.NET Library):**
    * **Purpose:** Handles data persistence using Entity Framework Core with the SQLite provider [*](Technical-Specifications_Data-Storage). Implements data access interfaces defined in Core.
    * **Contents:** EF Core `DbContext` implementation, Entity Type Configurations (Fluent API), Repository implementations (implementing `IRepository<T>` from Core), Migrations.
    * **Dependencies:** `UmbralEmpires.Core`, `Microsoft.EntityFrameworkCore.Sqlite`.

4.  **`UmbralEmpires.Application` (.NET Library):** *(Recommended)*
    * **Purpose:** Orchestrates application use cases and mediates between the presentation layer(s) and the domain/data layers. **Defines a clear, UI-agnostic API** for interacting with the game's core functionality. Contains application-specific logic that doesn't belong in the domain core.
    * **Contents:** Application Services, Command/Query handlers (if using patterns like CQRS/Mediator), Data Transfer Objects (DTOs) to shape data for UIs, interface definitions for application-level concerns.
    * **Dependencies:** `UmbralEmpires.Core`, `IRepository` interfaces (from Core). **Crucially, this layer should have no dependency on any specific UI framework.**

5.  **`UmbralEmpires.ConsoleApp` (.NET Console Application):**
    * **Purpose:** The **initial presentation layer** and executable entry point, utilizing Console.Gui [*](Technical-Specifications_UI-Library) for the Text-based User Interface (TUI). It interacts with the game **solely through the API exposed by the `UmbralEmpires.Application` layer.**
    * **Contents:** `Program.cs` (DI setup), Console.Gui Windows, Views, Controls, UI-specific logic, mapping between Application DTOs and UI elements.
    * **Dependencies:** `UmbralEmpires.Application` (preferred, or directly Core/Data if Application layer is skipped, though not recommended for UI separation), `Terminal.Gui`.

6.  **`UmbralEmpires.Tests` (xUnit Test Project):**
    * **Purpose:** Contains unit tests, primarily focusing on the Core and Application layers. Uses Test-Driven Development (TDD) approach [*](TODO:-Add-Link-To-TDD-Preference-If-Stated).
    * **Contents:** xUnit tests targeting Core (domain logic), Application (use cases/services), Data (potentially with mocked/in-memory database).
    * **Dependencies:** Project(s) under test, `xunit`, mocking libraries.

> [!IMPORTANT]
> This layered structure, particularly the isolation of the `UmbralEmpires.Application` layer, is key to enabling future development of alternative front-ends (e.g., a Web UI [*](Design-Incubator_Scratchpad), graphical desktop UI) without needing to rewrite the core game logic. Any new UI project would simply consume the services and DTOs provided by the Application layer.

*(This structure promotes testability, modularity, and UI flexibility. We can refine naming and exact responsibilities as needed).*