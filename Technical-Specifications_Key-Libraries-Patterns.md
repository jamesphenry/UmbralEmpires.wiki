# 9.5 Key Libraries & Patterns

Adherence to good software design principles is preferred.

* **Coding Principles:**
    * **SOLID:** Adherence to the SOLID principles (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion) is strongly encouraged to create maintainable, scalable, and understandable code.
* **Code Style:**
    * Top-level statements.
    * File-scoped namespaces (`namespace MyNamespace;`).
* **Design Patterns:** Utilize relevant design patterns where appropriate:
    * Repository Pattern (for data access abstraction [*](Technical-Specifications_Solution-Structure)).
    * Service Layer / Application Services (to orchestrate use cases [*](Technical-Specifications_Solution-Structure)).
    * State Pattern (potentially for managing game states, entity states).
    * Data-Driven Design (e.g., Loading core game definitions like units, structures, techs from external files instead of hardcoding, enabling the "basemod" concept and future moddability).
* **Separation of Concerns (SoC):** Structure the application logically (e.g., UI, Core Logic, Data Access, Data Definitions [*](Technical-Specifications_Solution-Structure)).
* **Fluent API:** Employ Fluent API design patterns **wherever it significantly enhances readability and maintainability**, particularly for object configuration, builders, or defining complex setup logic. (Example: EF Core entity configuration [*](Technical-Specifications_Data-Storage), but applicable elsewhere).
* **Dependency Injection (DI):** Utilize .NET's built-in DI container.
* **Project Structure:** Maintain a well-structured solution [*](Technical-Specifications_Solution-Structure).
* **Package Management:** Use `dotnet add package` for adding dependencies.