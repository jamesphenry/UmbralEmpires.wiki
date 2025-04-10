# Contributing to the Umbral Empires Wiki

First off, thank you for considering contributing to the Umbral Empires wiki! This document serves as the living Game Design Document (GDD) and central knowledge base for the project. Your contributions help keep it accurate, comprehensive, and up-to-date as the game evolves.

We want to make contributing as easy and transparent as possible.

## How to Contribute

Since the wiki is managed alongside the main codebase (likely as a Git submodule) [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Repository-Structure.md], contributions should ideally follow a similar workflow to code contributions:

1.  **Fork & Clone:** (If applicable) Fork the main repository and clone your fork locally. Make sure you initialize the wiki submodule (`git submodule update --init --recursive`).
2.  **Create a Branch:** Create a new branch for your changes (e.g., `feature/update-combat-docs` or `fix/typo-in-economy`).
3.  **Make Changes:** Edit the relevant wiki files (`.md`) within the wiki submodule directory.
4.  **Commit Changes:** Commit your changes with clear and concise commit messages.
5.  **Push:** Push your branch to your fork.
6.  **Open a Pull Request:** Open a Pull Request against the main repository's `main` or `develop` branch (as appropriate for the project's Gitflow). Describe your changes clearly in the PR description.


## Wiki Contribution Guidelines

To maintain consistency and readability, please adhere to the following guidelines when editing or adding wiki pages:

* **File Naming:** Create new pages using the `Section-Name_Subsection-Name.md` convention (e.g., `Fleets-Combat_Advanced-Tactics.md`) [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Wiki-Structure.md].
* **Markdown:** Use standard Markdown formatting for text, lists, tables, code blocks, etc. Keep the style consistent with existing pages.
* **Linking:** Use relative wiki links for internal navigation: `[Link Text](Wiki_Page_Name)` (without the `.md` extension) [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Wiki-Structure.md]. Ensure links point to the correct page names.
* **Sidebar Updates:** If you add a new page that should be accessible from the main navigation, **please remember to update the `_Sidebar.md` file** to include a link to your new page in the appropriate section [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Wiki-Structure.md].
* **Table of Contents:** If your new page represents a major section, consider adding it to the `GDD-Table-of-Contents.md` as well.
* **Keep it Focused:** Each page should ideally cover a specific topic or sub-topic within the GDD structure [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Wiki-Structure.md].
* **Mark Incomplete Sections:** If a section needs more detail or is a placeholder, feel free to mark it clearly (e.g., using `(*)` or adding a `TODO:` comment) as seen in some existing documents [cite: uploaded:UmbralEmpires.wiki/GDD-Table-of-Contents.md, uploaded:UmbralEmpires.wiki/Base-Building-Management_Structures-Overview.md].
* **Tone:** Maintain a clear, informative, and objective tone suitable for design documentation.

## Licensing

By contributing, you agree that your contributions will be licensed under the project's **MIT License**, consistent with the rest of the project's code and documentation [cite: uploaded:UmbralEmpires.wiki/Development-Documentation-Process_Licensing.md].

---

Thank you again for helping make Umbral Empires awesome!