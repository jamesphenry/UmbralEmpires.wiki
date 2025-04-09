# 9.6 Solution Structure (*)

To ensure Separation of Concerns (SoC) and maintainability, the project will adopt a layered architecture reflected in the C# solution structure.

*(Initial proposed structure - subject to refinement)*

1.  **`UmbralEmpires.sln`**: The main solution file.

2.  **`UmbralEmpires.Core` (.NET Library):**
    * **Purpose:** Contains the core domain model and business logic, independent of UI and data persistence concerns.
    * **Contents:** Domain entities (e.g., `Player`, `Astro`, `Base`, `Structure`, `Technology`), Value Objects, Enums, Core interfaces (e.g., `IRepository<T>`), Domain Services/Logic.
    * **Dependencies:** None on other project layers. Minimal external dependencies.

3.  **`UmbralEmpires.Data` (.NET Library):**
    * **Purpose:** Handles data persistence using Entity Framework Core.
    * **Contents:** EF Core `DbContext` implementation, Entity Type Configurations (Fluent API), Repository implementations (implementing interfaces from Core), Migrations.
    * **Dependencies:** `UmbralEmpires.Core`, `Microsoft.EntityFrameworkCore.Sqlite`.

4.  **`UmbralEmpires.Application` (.NET Library):** *(Optional but Recommended)*
    * **Purpose:** Orchestrates application use cases, mediates between UI and domain/data layers. Contains application-specific logic.
    * **Contents:** Application Services, Command/Query handlers (if used), DTOs (if needed).
    * **Dependencies:** `UmbralEmpires.Core`, `IRepository` interfaces (from Core).

5.  **`UmbralEmpires.ConsoleApp` (.NET Console Application):**
    * **Purpose:** Executable entry point and UI layer using Console.Gui.
    * **Contents:** `Program.cs` (DI setup), Console.Gui Windows, Views, Controls, UI logic.
    * **Dependencies:** `UmbralEmpires.Application` (preferred), `Terminal.Gui`.

6.  **`UmbralEmpires.Tests` (xUnit Test Project):**
    * **Purpose:** Contains unit tests.
    * **Contents:** xUnit tests targeting Core, Application, Data (mocked/in-memory).
    * **Dependencies:** Project(s) under test, `xunit`, mocking libraries.

*(This structure promotes testability and modularity. We can refine naming and exact responsibilities as needed).*