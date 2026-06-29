# 🧩 The Maze Runner (8086 Assembly Game)

## Overview

**The Maze Runner** is a console-based maze game developed in **8086 Assembly Language**. The player must navigate through randomly selected mazes while collecting items, avoiding enemies, and reaching the final destination before the timer expires.

The game demonstrates low-level programming concepts including BIOS interrupts, keyboard handling, timer interrupts, screen manipulation, random maze generation, and game state management.

---

## Features

* 🎮 10 unique maze layouts
* ⏱️ 60-second countdown timer
* 🦸 Superman Mode (temporary invincibility)
* 🔑 Collectible keys
* ⚔️ Weapons that increase score
* 👾 Enemies that reduce score
* 🏆 Score tracking
* ⏸️ Pause and Resume functionality
* 📈 High score system
* 🎯 Win by reaching the Pi (π) destination
* ⌨️ Keyboard controls using WASD

---

## Controls

| Key   | Action                 |
| ----- | ---------------------- |
| W     | Move Up                |
| A     | Move Left              |
| S     | Move Down              |
| D     | Move Right             |
| Space | Activate Superman Mode |
| Esc   | Pause Game             |
| Enter | Start / Restart        |

---

## Scoring

| Item       | Points |
| ---------- | ------ |
| Key        | +8     |
| Bonus Item | +5     |
| Weapon     | +3     |
| Enemy      | -10    |

---

## Technologies Used

* 8086 Assembly Language
* DOS Interrupts
* BIOS Interrupts
* Text Mode Graphics
* Timer Interrupts
* Keyboard Interrupt Handling

---

## Project Structure

```
MazeRunner/
│
├── proj.asm
├── README.md
├── screenshots/
│   ├── menu.png
│   ├── gameplay.png
│   └── win-screen.png
└── executable (optional)
```

---

## How to Run

1. Install DOSBox.
2. Install an 8086 assembler (MASM or TASM).
3. Mount your project folder inside DOSBox.
4. Assemble the program.
5. Link the executable.
6. Run the game.

Example:

```
tasm proj.asm
tlink proj.obj
proj.exe
```

---

## Learning Outcomes

This project demonstrates:

* Assembly Language Programming
* Interrupt Handling
* Memory Management
* Keyboard Input Processing
* Timer Programming
* Game Logic
* Screen Rendering
* Data Structures in Assembly

---

## Future Improvements

* Multiple difficulty levels
* Sound effects
* Save/Load progress
* Better enemy AI
* Animated graphics
* Multiplayer mode

---

## Authors

* Abdul Hayee
* Tayyaba Taqi

---

## License

This project is developed for educational purposes.
