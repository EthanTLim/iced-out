# Iced Out

A minimalist mobile arcade game built in Godot 4. You play as a penguin trapped on a 7×7 grid — swipe to dodge ice chunks sliding across rows and columns. Survive as long as you can.

**Target platforms:** iOS + Android

---

## Gameplay

- Swipe in any direction to move the penguin one tile
- Ice chunks approach with a warning flash, then slide across the full row or column
- Get hit — you're done
- Difficulty ramps every 15 seconds: chunks spawn faster, move faster, warn for less time

---

## Controls

| Platform | Input |
|---|---|
| Mobile | Swipe (min 30px) |
| Desktop | Arrow keys |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Godot 4 | Game engine |
| GDScript | Scripting |
| AdMob (plugin) | Banner ads on game over |

---

## Project Structure

```
iced_out/
├── project.godot
├── scenes/
│   ├── Main.tscn          # Main menu
│   ├── Game.tscn          # Core gameplay
│   └── GameOver.tscn      # Game over screen
├── scripts/
│   ├── GameManager.gd     # Spawning, difficulty, score timer
│   ├── Grid.gd            # 7x7 grid logic
│   ├── Penguin.gd         # Player movement + death
│   └── IceChunk.gd        # Chunk movement + warning flash
├── assets/
│   ├── sprites/
│   ├── audio/
│   └── fonts/
└── autoload/
    └── SaveData.gd        # High score persistence
```

---

## Scene Flow

```
Main Menu → Game → Game Over → (Play Again / Main Menu)
```

---

## Difficulty Parameters

| Parameter | Start | Cap |
|---|---|---|
| Spawn interval | 2.0s | min 0.5s |
| Chunk speed | 200 px/s | max 600 px/s |
| Warning duration | 0.8s | min 0.4s |
| Simultaneous chunks | 1 | max 4 |

---

## Visual Style

| Element | Color |
|---|---|
| Background | `#1a1a2e` |
| Grid tiles | `#16213e` / `#0f3460` border |
| Ice chunk | `#a8e6f0` |
| Warning flash | `#ff6b6b` |
| Penguin | Flat white/black/orange |

---

## Running Locally

1. Clone the repo
2. Open `project.godot` in Godot 4
3. Run the project — use arrow keys to test on desktop

---

## High Score

Saved locally to `user://save.cfg` via Godot's `ConfigFile` API. No network required.

---

## Source Code

This repository contains the project overview only. Full source code available on request.
