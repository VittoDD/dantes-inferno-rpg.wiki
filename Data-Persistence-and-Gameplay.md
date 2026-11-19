# Data Persistence and Gameplay

## How Gameplay Works

The game takes the player through Dante's Circles of Hell as a sequence of interactive scenes. Each circle presents its own setting, story context, and hidden targets or elements to find on screen:

- **Starting or resuming a session:** When the application starts, the player can begin a new adventure or load a previously saved game state so they can pick up where they left off.
- **Exploring and clicking coordinates:** In the JavaFX interface (`MainApp`), the player views the active circle and clicks on areas of the scene. The click coordinates are passed to `GameManager`, which checks whether the player found a valid target or item for that circle.
- **Asking Virgil for help:** Whenever the player needs guidance, Virgil can provide a hint or quote related to the current circle to help narrow down what to look for.
- **Advancing through the circles:** Finding the required elements updates `GameState` (such as collected items and current progress) and unlocks movement to the next circle until the journey is complete.

---

## XML Level Loading (`LevelLoader`)

Level data is stored in XML files rather than written directly inside Java classes. This makes it easy to inspect, edit, or expand the story and puzzles without touching the game logic:

- **What XML defines:** Each circle entry can hold information such as its identifier, title, narrative text, background image reference, Virgil's hint, and the coordinates or items tied to that stage.
- **How `LevelLoader` processes it:** `LevelLoader` reads the XML structure and converts each level definition into `Circle` objects in `it.unicam.cs.mpgc.rpg132193.model`.
- **Why this helps:** Changing a hint, adjusting a coordinate, or adding a new circle is a matter of updating the XML data and reloading the levels, keeping content separate from code.

---

## JSON Game State Persistence (`SaveManager` and Gson)

Player progress is saved locally in JSON format using the Google Gson library, keeping serialization and file handling isolated from both the user interface and the main gameplay rules:

- **What gets saved:** `GameState` stores the player's current progress, such as the active circle, collected items, and completion state.
- **How `SaveManager` works:** `SaveManager` converts `GameState` into JSON when saving a game and reads the JSON back into a `GameState` object when loading a saved run.
- **Error handling and safety:** File reading and writing are handled inside `SaveManager`, allowing missing files, invalid data, or I/O issues to be managed cleanly without crashing the interface.

---

## Unit Testing (`GameManagerTest` and `LevelLoaderTest`)

Automated JUnit tests verify key parts of the core logic and data loading independently from the JavaFX window:

- **`LevelLoaderTest`:** Checks that level data from XML is parsed properly into expected `Circle` objects and properties.
- **`GameManagerTest`:** Verifies core game behavior —such as progression, coordinate validation, hints, and state updates— in a repeatable way during `./gradlew build`.