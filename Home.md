# Dante's Inferno RPG — Project Wiki

Welcome to the official documentation for **Dante's Inferno RPG**, a desktop role-playing adventure written in Java and JavaFX inspired by Dante Alighieri's *Inferno*.

All classes developed for this project belong to the mandatory root package `it.unicam.cs.mpgc.rpg132193`, organized into cohesive sub-packages separating the domain model, game logic, persistence utilities, and graphical user interface.

---

## Implemented Features

The application provides an interactive graphical experience through which the player can:

- **Explore the Nine Circles of Hell:** Progress sequentially across Dante's *Inferno* through dedicated 2D graphical scenes, each characterized by its own setting, narrative atmosphere, and guardians/souls.
- **Interact via Coordinate-Based Exploration:** Click directly on specific points of interest (hidden objects, relics, or key scene elements) within each circle's background using 2D hitbox detection.
- **Receive Narrative Guidance from Virgil:** Request contextual hints and literary quotes from Virgil when stuck in a level, helping the player identify what to look for without breaking immersion.
- **Track Inventory and Progress:** Automatically collect discovered items and update the current circle and progression flags in real time.
- **Save and Resume Gameplay:** Persist the current game state locally in JSON format and reload a saved session at any time, or start a fresh playthrough.

---

## Wiki Structure

- **[Software Architecture](Software-Architecture):** Package structure (`it.unicam.cs.mpgc.rpg132193`), complete breakdown of all classes and responsibilities, SOLID principles applied, and architectural mechanisms for future extensibility and multi-device support.
- **[Data Persistence and Gameplay](Data-Persistence-and-Gameplay):** How level definitions (XML) and player progress (JSON via Gson) are structured, loaded, and persisted, along with the core gameplay flow and unit testing strategy.
- **[AI Usage Report](AI-Usage-Report):** Detailed declaration of the Artificial Intelligence tools used during development, their specific purposes, and the extent of personal review and implementation.
