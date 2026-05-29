# Iced Out

A minimalist mobile arcade game built in Godot 4. You play as a penguin on a 7×7 grid — swipe to dodge ice chunks sliding across rows and columns. Survive as long as you can.

**Target platforms:** iOS + Android

---

## Gameplay

- Swipe to move the penguin one tile per input
- Ice chunks spawn off-screen with a warning arrow, then slide across the full row or column
- Score increases each wave; multiplier scales with wave number
- One revive available per run
- Difficulty ramps as wave number increases: more chunks per wave, faster movement
- **Blizzard:** from wave 6 onward, waves can trigger a blizzard — rapid successive sub-waves with a score bonus on completion. Sub-wave count and blizzard frequency scale with wave number (capped at 75% chance, 15 sub-waves max)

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
│   ├── MainMenu.tscn        # Main menu
│   ├── Game.tscn            # Core gameplay
│   ├── GameOver.tscn        # Game over screen
│   ├── ReviveOverlay.tscn   # Mid-run revive prompt
│   ├── Settings.tscn        # Settings screen
│   └── IceChunk.tscn        # Ice chunk scene
├── scripts/
│   ├── GameManager.gd       # Wave spawning, blizzard logic, scoring
│   ├── Grid.gd              # 7x7 grid, tile management
│   ├── Penguin.gd           # Player movement, swipe input, death/revive
│   ├── IceChunk.gd          # Chunk movement, warning flash, collision
│   ├── ReviveOverlay.gd     # Revive UI logic
│   ├── Settings.gd          # Settings UI logic
│   ├── GameOver.gd          # Game over screen logic
│   ├── MainMenu.gd          # Main menu logic
│   ├── BackgroundFX.gd      # Animated background effects
│   └── MusicManager.gd      # Music + SFX autoload
├── assets/
│   ├── sprites/
│   ├── audio/
│   └── fonts/
└── autoload/
    └── SaveData.gd          # High score persistence (user://save.cfg)
```

---

## Scene Flow

```
Main Menu → Game → (Revive Overlay?) → Game Over → (Play Again / Main Menu)
Main Menu → Settings → Main Menu
```

---

## Difficulty Scaling

Difficulty scales by wave number, not time.

| Parameter | Wave 1 | Cap |
|---|---|---|
| Chunks per wave | 1 | 5 (wave 18+) |
| Chunk speed | 200 px/s | 500 px/s |
| Blizzard chance | 0% | 75% (wave 30+) |
| Blizzard sub-waves | 3 | 15 (late game) |

Chunk speed uses a square root curve: `200 + sqrt(wave - 1) * 55`, capped at 500 px/s.

Blizzard sub-wave count uses a power-biased roll — skewed low early, skewed high late game.

---

## Scoring

- +1 point per wave cleared, multiplied by `1 + wave_number / 5`
- Blizzard completion awards a bonus equal to the sum of per-sub-wave multipliers
- High score saved locally via `SaveData.gd`

---

## Source

Full source code available on request.
