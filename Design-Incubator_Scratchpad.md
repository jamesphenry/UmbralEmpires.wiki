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

### Modding Support (Type: Feature) (Complexity: High?) (Status: Raw Idea)

* **Concept:** Allow users to modify or add content/features to the game.
* **Scope (Examples):**
    * Adding new ships/structures/technologies via config files (JSON/XML?).
    * Scripting capabilities for new game logic/events (Lua? C# scripting?).
    * Allowing custom UI themes/layouts?
    * Replacing assets?
* **Architecture:** Would require designing core systems with moddability in mind from early on (e.g., data-driven design, clear APIs for scripting).
* **Priority:** Medium/Low (Consider during core architecture, implement later)

### (Add New Ideas Here)