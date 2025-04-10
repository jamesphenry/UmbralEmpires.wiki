# 9.4 Testing Strategy

* **Methodology:** **Test-Driven Development (TDD)** is the prioritized approach for implementing new features and logic. Unit tests (using xUnit) should generally be written *before* the corresponding implementation code.
* **Primary Framework:** xUnit
* **Assertion Library:** **FluentAssertions** is preferred for writing assertions due to its readability and expressiveness (`using FluentAssertions;`). The necessary package is `FluentAssertions`.
* **Focus:** Unit testing for core game logic, calculations, state management, data access components, and application services. Test applications are not desired unless specifically requested.
* **Test Projects:** Separate test project(s) within the solution structure [*](Technical-Specifications_Solution-Structure).