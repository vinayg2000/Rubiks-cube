# 3D Rubik's Cube Simulation (OpenGL / GLUT)

An interactive 3D Rubik's Cube simulator built in C using OpenGL and the GLUT (OpenGL Utility Toolkit) library.

## Features
- **Full 3D Rendering**: 27 individual cubies with face coloring and black borders.
- **Interactive Camera**: Click and drag with the left mouse button or use number keys to rotate the cube view.
- **Face Rotations**: Rotate Top, Bottom, Left, Right, Front, and Back faces clockwise or counter-clockwise via keyboard shortcuts or the right-click context menu.
- **Undo / Auto-Solve History**: Tracks moves (`solve[]` stack) and reverses them step-by-step.
- **Speed Control & Speedometer**: Adjust rotation animation speed dynamically with an on-screen visual speedometer bar.

## Controls

### Face Rotations
| Face | Clockwise | Counter-Clockwise (Inverted) |
| :--- | :---: | :---: |
| **Top** | `a` | `q` |
| **Right** | `s` | `w` |
| **Front** | `d` | `e` |
| **Left** | `f` | `r` |
| **Back** | `g` | `t` |
| **Bottom** | `h` | `y` |

### Camera, Speed & Undo
- **Left Mouse Drag**: Orbit / rotate the 3D view
- **Right Mouse Click**: Open rotation menu
- **`2` / `8`**: Tilt camera up / down
- **`4` / `6`**: Pan/rotate camera left / right
- **`1` / `9`**: Roll camera
- **`5`**: Reset camera orientation
- **`m` / `n`**: Increase / decrease rotation speed
- **`o`**: Undo last move (step-by-step solve)

## Build & Run

### Linux (using FreeGLUT)
Note: Update `#include<glut.h>` to `#include <GL/glut.h>` if using standard Linux headers.
```bash
sudo apt-get install freeglut3-dev
gcc rubiks_cube.c -o rubiks_cube -lGL -lGLU -lglut -lm
./rubiks_cube
```

### Windows (MinGW / Code::Blocks / Visual Studio)
Link against `freeglut`, `opengl32`, and `glu32`:
```bash
gcc rubiks_cube.c -o rubiks_cube.exe -lfreeglut -lopengl32 -lglu32
```

### macOS
Update `#include<glut.h>` to `#include <GLUT/glut.h>`:
```bash
gcc rubiks_cube.c -o rubiks_cube -framework OpenGL -framework GLUT
./rubiks_cube
```
