# Design Incubator & Scratchpad

> [!NOTE]
> This page serves as a central repository for future ideas, brainstorms, "what ifs," and potential features for Umbral Empires that are not currently part of the active development scope or formal Game Design Document (GDD).

## Purpose

The goal of this page is to:
* Capture raw or undeveloped ideas before they get lost.
* Provide a space to briefly outline potential future features or directions.
* Keep track of concepts that might be revisited or explored after core milestones are met.
* Act as a low-pressure "scratchpad" for design thinking without requiring immediate formalization.

## How to Use

* Add new major ideas using `##` Headings.
* Use bullet points to elaborate briefly on an idea.
* Feel free to use tags like `(Type: Feature)`, `(Type: Mechanic)`, `(Priority: Low/Medium/High)`, `(Complexity: Low/Medium/High?)`, `(Status: Raw Idea)`, `(Status: Needs Research)` etc., to add context.
* Link to relevant existing GDD pages if applicable using `[*](Wiki_Page_Name)`.

---

## Incubator Ideas

### Optional "No Man's Sky" Style Multiplayer (Type: Feature) (Complexity: Very High?) (Status: Raw Idea)

* **Concept:** Allow players to optionally enable network connectivity.
* **Functionality:** If enabled, potentially allow visiting the galaxies/systems of other players who also have it enabled.
* **Interaction:** Unclear how interaction would work. Purely observational? Limited interaction? Potential for conflict (might go against SP focus)?
* **Technical Challenges:** Significant networking architecture needed. Synchronization, instancing, persistence models TBD. Would likely require moving away from SQLite [*](Technical-Specifications_Data-Storage) for shared state.
* **Priority:** Low (Post-Core SP Experience)

### Modding Support (Type: Feature) (Complexity: High?) (Status: Foundational Architecture in M1 / Full Support Future Goal)

* **Concept:** Allow users to modify or add content/features to the game.
* **Milestone 1 Scope:** The core data-driven architecture (loading definitions from external files, the "basemod" concept) is included in Milestone 1 [*](Project-Milestones_Milestone-1-Foundation) specifically to enable this long-term goal.
* **Future Scope (Examples):**
    * Actual loading of user-provided mod files/overrides.
    * Adding new ships/structures/technologies via config files (JSON/XML?).
    * Scripting capabilities for new game logic/events (Lua? C# scripting?).
    * Allowing custom UI themes/layouts?
    * Replacing assets?
* **Architecture:** Core systems need to be designed with moddability in mind from early on (e.g., data-driven design, clear APIs for scripting) - *This is being addressed starting in M1*.
* **Priority:** Foundational Architecture: M1 / Full Mod Support: Medium/Low (Post-M1)


### Modding Tools / Custom Editors (Type: Tooling) (Complexity: High) (Status: Related to Modding Support)

* **Concept:** Develop and release official tools alongside the game to facilitate mod creation.
* **Purpose:** Lower the barrier to entry for modders, encourage higher quality mods, reduce errors from manual file editing.
* **Examples:**
    * A Ship Editor (GUI for defining stats, requirements, models?).
    * A Technology Editor (GUI for tech tree layout, costs, effects?).
    * A Structure Editor (GUI for defining structures, costs, effects?).
    * Potentially a UI layout editor?
    * Tools for validating mod files.
* **Platform:** Could these be separate applications (e.g., using WPF, WinForms, Avalonia?) or integrated into the game's debug/dev mode?
* **Priority:** Low (Dependent on successful implementation of Modding Support itself)

### (Add New Ideas Here)