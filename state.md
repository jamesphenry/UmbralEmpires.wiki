# Umbral Empires - Project Status (April 10, 2025 ~02:30 AM CDT)

## 1. Overall Goal & Scope (Milestone 1: Foundation)

* **Goal:** Implement the foundational home base loop for a single-player version of Astro Empires.
* **Target:** C# Console Application using Terminal.Gui.
* **Milestone 1 Scope:** Player start, basic resource/limit tracking, building initial structures (Refineries, Power, Labs, Shipyards, Urban), basic time progression (hourly tick), basic UI for display and queueing builds. Excludes research completion, ship building/movement, combat, AI, colonization, etc.

## 2. Project Structure & Technology

* **Architecture:** Layered solution structure is in place:
    * `UmbralEmpires.Core`: Domain entities, core types.
    * `UmbralEmpires.Application`: Service interfaces, implementations (`BaseStatsCalculatorService`, `ConstructionService`, `GameTimeService`), static game data (`StructureDataLookup`).
    * `UmbralEmpires.Data`: EF Core (`UmbralDbContext`), Repositories (`BaseRepository`, `AstroRepository`, `PlayerRepository`), Migrations.
    * `UmbralEmpires.ConsoleApp`: Entry point (`Program.cs`), UI (`MainUserInterface.cs`).
    * `UmbralEmpires.Tests`: xUnit test project (contains `UnitTest1.cs` template).
* **Framework:** .NET 9 (Preview).
* **Database:** EF Core with `Microsoft.EntityFrameworkCore.Sqlite`. Migrations created and applied for `Astros`, `Bases`, and `Players` tables. `UmbralDbContext` uses direct `ValueComparer` instantiation workaround for JSON properties.
* **UI:** `Terminal.Gui` library.
* **Testing:** `xUnit` and `Moq`.
* **DI:** `Microsoft.Extensions.DependencyInjection` configured in `Program.cs`.
* **Static Data:** `StructureDataLookup` class in Application layer holds base costs/requirements (populated based on GDD). Structure Credit Cost scaling defined (`BaseCost * 1.5^(L-1)`).

## 3. Core Domain & Services

* **Entities:** `Player`, `Astro`, `Base`, `ConstructionQueueItem` (class), `AstroCoordinates` (record), `TerrainType` (enum), `StructureType` (enum) are defined in `.Core`.
* **Repositories:** Interfaces (`IBaseRepository`, `IAstroRepository`, `IPlayerRepository`) defined in `.Application`. Implementations using `UmbralDbContext` exist in `.Data`.
* **`BaseStatsCalculatorService`:** Implemented in `.Application`. Calculates derived base stats (Economy, Energy, Capacities, Pop/Area limits) based on Base structures, Astro potentials, and passed-in tech levels.
* **`ConstructionService`:** Implemented in `.Application`. Handles `QueueStructureAsync` request: validates queue limit and current resource limits (Energy, Pop, Area - simplified M1 check), calculates cost/time, adds valid items to `Base.ConstructionQueue`.
* **`GameTimeService`:** Implemented in `.Application`. Handles `TickAsync`: calculates player income, processes construction queue (advances timers, handles completion, implements pause-on-credit-deficit logic).

## 4. User Interface (`ConsoleApp`)

* Refactored into `MainUserInterface` class inheriting from `Window`.
* Basic layout with Frames for Status, Structures, Queue implemented.
* Menu bar (File->Quit) and Status bar added in `Program.cs`.
* `UpdateUIData` method fetches game state, calculates stats, and updates UI Labels and ListViews (Existing Structures, Build Options, Queue) via `Application.MainLoop.Invoke`.
* Build button (`BuildButton_Clicked`) calls `ConstructionService` asynchronously. Selection logic uses helper record (`BuildOptionDisplay`).
* Game loop timer set up in `MainUserInterface` calls `GameTimeService.TickAsync` and triggers UI updates via `UpdateUIData`.
* **Current Status:** Code exists but is explicitly **on hold** per user request while unit testing is completed. May contain minor build errors resolved in conversation but potentially not in the uploaded files.

## 5. Testing (`Tests` Project)

* **Focus:** Unit testing Application layer services.
* **`BaseStatsCalculatorServiceTests`:** Contains multiple passing tests (verified via conversation) covering initial state, various single/multi-level structure combinations, limit modifications (Terraform), and tech multipliers. Considered well-covered for M1.
* **`ConstructionServiceTests`:** Contains passing tests (verified via conversation) for valid requests, queue full, insufficient energy, insufficient population, and insufficient area scenarios. Basic M1 validation paths covered.
* **`GameTimeServiceTests`:** Contains one passing test (verified via conversation) for basic income calculation. Next step is testing construction queue processing (timer decrement, completion, pausing).

## 6. Documentation (GDD/Wiki)

* GDD structure defined using `Section_Page.md` file naming convention for wiki.
* Wiki structure (`Home.md`, `GDD-Table-of-Contents.md`, `_Sidebar.md`) defined.
* Initial content populated across all GDD sections based on discussions and data dumps.
* Key M1 mechanics (Resource Calcs, Building Process) detailed comprehensively.

## 7. Current Focus & Next Steps

* **Current Focus:** Completing Unit Tests for `GameTimeService`.
* **Next Test:** Verify construction timer decrement logic in `GameTimeService.TickAsync`.