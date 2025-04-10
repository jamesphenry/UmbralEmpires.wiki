# 9.7 Code Style Guidelines

This document outlines the preferred coding style and conventions for the Umbral Empires C# codebase to ensure consistency, readability, and maintainability.

## General Principles

* **Clarity & Simplicity:** Write code that is easy to understand. Favor clear and straightforward logic over overly complex or "clever" solutions.
* **Consistency:** Adhere to the established styles and patterns within the codebase.
* **Formatting:** Use an `.editorconfig` file (to be added to the repository root) to define and enforce basic formatting rules (indentation, spacing, etc.). Rider and other .NET IDEs will automatically use this file.

## C# Language & Formatting Conventions

* **Namespaces:**
    * Use file-scoped namespaces (`namespace MyNamespace;`) [*].
* **Top-Level Statements:**
    * Use top-level statements for the main `Program.cs` file [*].
* **Naming Conventions:** (Generally follow [Microsoft C# Coding Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions))
    * Use `PascalCase` for classes, records, structs, enums, methods, properties, events, and constants.
    * Use `camelCase` for local variables and method parameters.
    * Use `_camelCase` for private instance fields (when necessary).
    * Prefer descriptive names. Avoid excessive abbreviations.
    * Interfaces should typically start with `I` (e.g., `IRepository<T>`).
* **`var` Usage:**
    * Use `var` when the assigned type is obvious from the right-hand side of the expression (e.g., `var player = new Player();`).
    * Use the explicit type name when the type is not immediately apparent or when it improves clarity.
* **Async/Await:**
    * Suffix asynchronous methods with `Async` (e.g., `LoadPlayerDataAsync`).
    * Use `await` to consume asynchronous operations rather than blocking (e.g., avoid `.Result` or `.Wait()`).
    * Consider using `ConfigureAwait(false)` in library code (Core, Application, Data layers) unless context synchronization is specifically needed.
* **Bracing:**
    * Use Allman style braces (opening brace on a new line) for readability in type and method definitions. *(Self-correction: User preference might lean towards K&R, but Allman is common in C#. We can adjust this if needed).*
    ```csharp
    public class MyClass
    {
        public void MyMethod()
        {
            if (condition)
            {
                // ...
            }
        }
    }
    ```
* **Null Handling:**
    * Enable nullable reference types (`<Nullable>enable</Nullable>` in `.csproj`) for the projects.
    * Minimize nulls where possible. Use appropriate checks (`is not null`, `?.`, `??`) when interacting with potentially null values.
* **Usings:**
    * Keep `using` directives at the top of the file, outside the namespace declaration.
    * Remove unused `using` directives.
    * Consider enabling implicit usings for SDK-default namespaces in `.csproj` files (`<ImplicitUsings>enable</ImplicitUsings>`).

---
*This document can be expanded as more specific style decisions are made.*