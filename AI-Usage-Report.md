# AI Usage Report

## Purpose of AI Assistance

During the development of **Dante's Inferno RPG**, Artificial Intelligence tools were used selectively as a learning aid, creative brainstorming partner, and productivity helper. Every decision regarding software architecture, class organization, game flow, and final integration was made and verified personally.

---

## Tools Used and How They Were Applied

- **Gemini (Creative Assets, Narrative Brainstorming, and Documentation Support):**
  - Used to generate concept background images for the different Circles of Hell screens.
  - Used to brainstorm ideas for Virgil's hints and literary quotes, as well as to select thematic hidden objects for each scene.
  - Used as a writing aid to review and structure project documentation clearly in English.

- **GitHub Copilot:**
  - Used to speed up the writing of repetitive standard Java methods, such as getters, setters, and `toString` implementations in model classes (`Circle` and `GameState`).

- **ChatGPT (JavaFX Learning and UI Guidance):**
  - Used as an interactive study reference to clarify core JavaFX concepts, layout containers, event handling (such as capturing mouse click coordinates), and scene management.

---

## Personal Intervention and Verification

- **Architecture and Core Logic:** The package layout (`it.unicam.cs.mpgc.rpg132193`), separation between UI and core game logic, XML level structure (`LevelLoader`), JSON persistence (`SaveManager`), and gameplay rules (`GameManager`) were designed, written, and debugged personally.
- **Review and Adaptation:** All code suggestions, texts, hints, and visual assets produced with AI support were carefully checked, modified, resized or adapted to fit the exact coordinates, XML tags, and requirements of the project.
- **Testing:** The application and its JUnit test suite (`GameManagerTest` and `LevelLoaderTest`) were executed and verified personally via `./gradlew build` and `./gradlew run` to ensure full understanding and complete control over every file in the repository.