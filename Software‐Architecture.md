# Software Architecture & Extensibility

## Package Organization

The codebase strictly adheres to the root package `it.unicam.cs.mpgc.rpg132193` and follows a layered separation of concerns to decouple core game logic and data models from the JavaFX presentation layer:

- **`it.unicam.cs.mpgc.rpg132193.model`** — Pure domain entities and mutable session state:
  - `Circle.java`
  - `GameState.java`
- **`it.unicam.cs.mpgc.rpg132193.manager`** — Core game flow, rules, and interaction coordination:
  - `GameManager.java`
- **`it.unicam.cs.mpgc.rpg132193.utils`** — Data loading and persistence services (XML & JSON):
  - `LevelLoader.java`
  - `SaveManager.java`
- **`it.unicam.cs.mpgc.rpg132193.ui`** — JavaFX desktop presentation and application bootstrap:
  - `MainApp.java`
  - `MainLauncher.java`

Automated JUnit 5 tests mirror this structure under `src/test/java/it/unicam/cs/mpgc/rpg132193` with `GameManagerTest` and `LevelLoaderTest`.

---

## Classes and Responsibilities

Every class in the project has a single, well-defined responsibility and exposes methods strictly coherent with its role:

- **`Circle`** (`it.unicam.cs.mpgc.rpg132193.model`) — Represents a single Circle of Hell (level). Encapsulates its identifier, title, narrative description, background image path, Virgil's hint text, and the target interactive coordinates or items required to complete the stage.
- **`GameState`** (`it.unicam.cs.mpgc.rpg132193.model`) — Represents the player's current session state (current circle index or ID, collected items, unlocked progress, and completion status). Designed as a clean, serializable data model independent of any UI framework.
- **`GameManager`** (`it.unicam.cs.mpgc.rpg132193.manager`) — Acts as the central coordinator of the game logic. Manages level progression, validates user clicks against target coordinates in the active `Circle`, handles hint requests, updates `GameState`, and delegates save and load operations to `SaveManager`.
- **`LevelLoader`** (`it.unicam.cs.mpgc.rpg132193.utils`) — Parses external XML level definitions using Java's DOM parser (`javax.xml.parsers`), converting structured XML nodes into `Circle` domain objects decoupled from hardcoded Java logic.
- **`SaveManager`** (`it.unicam.cs.mpgc.rpg132193.utils`) — Handles local data persistence by serializing and deserializing `GameState` instances to and from JSON files using Google Gson, encapsulating file I/O and error handling.
- **`MainApp`** (`it.unicam.cs.mpgc.rpg132193.ui`) — Implements the JavaFX graphical user interface (`javafx.application.Application`). Renders the active circle's background, displays narrative text and Virgil's hints, captures mouse click coordinates, and forwards user actions to `GameManager`.
- **`MainLauncher`** (`it.unicam.cs.mpgc.rpg132193.ui`) — Provides a standard `main(String[] args)` entry point that delegates execution to `MainApp`, ensuring reliable launching without JavaFX module-path issues.

In this first version, no custom Java interfaces were needed because each class already has a clear, separate role (models hold the data, managers and utilities handle game logic, loading, and saving, and the UI handles the graphics). However, if new storage or data sources are added in the future—such as cloud saving or a database—interfaces can easily be introduced without rewriting the core game logic.

---

## SOLID Principles Applied

- **Single Responsibility Principle (SRP):** UI rendering (`MainApp`), game rules (`GameManager`), domain data (`Circle`, `GameState`), XML parsing (`LevelLoader`), and JSON serialization (`SaveManager`) are strictly isolated in separate classes.
- **Open/Closed Principle (OCP):** New Circles of Hell, dialogues, hints, or interactive coordinates can be added or modified directly in the XML configuration files without altering `GameManager` or `MainApp` source code.
- **Dependency Inversion and Layer Decoupling:** `model`, `manager`, and `utils` contain zero dependencies on `javafx` classes. `MainApp` depends on `GameManager`, never vice versa.

---

## Extensibility and Multi-Device Readiness

Although this version runs as a desktop application with JavaFX, the project is organized so that new features can be added easily and the core game can also support other devices in the future:

- **Game logic separated from graphics:** The classes in `model`, `manager`, and `utils` handle the game data, rules, level loading, and saving without using JavaFX. This makes it possible to reuse the core logic for a mobile app or a web version by building a new interface on top of it, without rewriting how the game works.
- **New levels and content through XML:** Circles, descriptions, Virgil's hints, images, and clickable areas come from XML data rather than being hard-coded inside Java classes. Adding new circles, extra story chapters, new languages, or different object positions is much easier and does not require changing the core code.
- **Flexible saving and loading:** All saving and loading of `GameState` happens inside `SaveManager`. Today it saves progress locally in JSON, and in the future it could be adapted to save on a cloud service or database so players can continue their progress across different devices.
- **Room for new gameplay features:** Because `GameManager` coordinates game progress and player interactions in one place, it is straightforward to add new features later—such as sound effects, an inventory view, timers, or extra dialogue options—without breaking what already works.