# 🐍 Console-Based Snake Game in C

A classic terminal-based **Snake Game** written in C. This project demonstrates core programming concepts including real-time non-blocking input, coordinate tracking with arrays, game loop architecture, and persistent data storage via file handling.

---

## ✨ Features
- **Real-Time Controls:** Smooth movement without pressing `Enter` using `<conio.h>`.
- **Dynamic Growth:** Snake tail grows dynamically as you collect food (`F`).
- **Collision Detection:** Game ends if the snake hits the boundary walls or its own body.
- **Persistent High Score:** Automatically saves and loads your highest score in a local `highscore.txt` file.
- **Flicker-Free Rendering:** Uses Windows Console API cursor positioning instead of clearing the whole terminal every frame.

---

## 🛠️ C Concepts Used
- **Arrays:** Tracking snake tail coordinates (`tailX[]`, `tailY[]`).
- **Enums & Control Flow:** Managing movement states (`UP`, `DOWN`, `LEFT`, `RIGHT`).
- **File Handling:** Reading and writing high scores (`fopen`, `fscanf`, `fprintf`).
- **Standard & Windows Libraries:** `<stdio.h>`, `<stdlib.h>`, `<conio.h>`, `<windows.h>`, `<time.h>`.

---

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **W** | Move Up |
| **A** | Move Left |
| **S** | Move Down |
| **D** | Move Right |
| **X** | Quit Game |

---

## 🚀 How to Compile and Run

### Prerequisites
- Windows OS
- GCC Compiler (MinGW) or an IDE like Code::Blocks / Dev-C++

### Steps
1. Clone this repository:
   ```bash
   git clone https://github.com
   cd snake-game-c
   ```
2. Compile the source code:
   ```bash
   gcc snake_game.c -o snake_game
   ```
3. Run the executable:
   ```bash
   snake_game.exe
   ```

---

## 📸 Gameplay Preview
```text
################################
#                              #
#          Oooo                #
#                              #
#                  F           #
#                              #
################################
Score: 30   |   High Score: 80
Controls: W (Up), A (Left), S (Down), D (Right), X (Exit)
```

