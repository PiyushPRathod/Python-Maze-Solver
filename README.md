<div align="center">

<img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/NetworkX-3.0-orange?style=for-the-badge"/>
<img src="https://img.shields.io/badge/SVG-Rendering-ff6b6b?style=for-the-badge"/>

<br/>
<br/>

```
███╗   ███╗ █████╗ ███████╗███████╗    ███████╗ ██████╗ ██╗    ██╗   ██╗███████╗██████╗
████╗ ████║██╔══██╗╚══███╔╝██╔════╝    ██╔════╝██╔═══██╗██║    ██║   ██║██╔════╝██╔══██╗
██╔████╔██║███████║  ███╔╝ █████╗      ███████╗██║   ██║██║    ██║   ██║█████╗  ██████╔╝
██║╚██╔╝██║██╔══██║ ███╔╝  ██╔══╝      ╚════██║██║   ██║██║    ╚██╗ ██╔╝██╔══╝  ██╔══██╗
██║ ╚═╝ ██║██║  ██║███████╗███████╗    ███████║╚██████╔╝███████╗╚████╔╝ ███████╗██║  ██║
╚═╝     ╚═╝╚═╝  ╚═╝╚══════╝╚══════╝    ╚══════╝ ╚═════╝ ╚══════╝ ╚═══╝  ╚══════╝╚═╝  ╚═╝
```

### *A graph-powered maze solver that finds the shortest path — and renders it beautifully in your browser.*

<br/>

[🚀 Quick Start](#-quick-start) · [🧩 How It Works](#-how-it-works) · [📁 Project Structure](#-project-structure) · [🗺️ Sample Mazes](#%EF%B8%8F-sample-mazes) · [⚙️ Configuration](#%EF%B8%8F-configuration)

</div>

---

## 🎯 What This Project Does

This project reads a **binary maze file**, transforms it into a **weighted directed graph**, solves it using **graph traversal algorithms**, and renders the solution as an **SVG image** that opens automatically in your browser.

It handles everything from dead ends and intersections to enemies, rewards, and multiple shortest paths.

```
📂 maze file  →  🧠 graph model  →  🔍 shortest path  →  🌐 SVG in browser
```

---

## ✨ Features

| Feature | Details |
|---|---|
| 🗺️ **Binary maze format** | Custom `.maze` file format — compact, fast, portable |
| 🔗 **Graph-based solving** | Maze converted to a weighted directed graph using NetworkX |
| ⚖️ **Weighted paths** | Enemies add penalty cost, rewards reduce path cost |
| 🔀 **Multiple solutions** | Finds ALL shortest paths, not just one |
| 🖼️ **SVG rendering** | Clean, scalable vector output with emoji icons for roles |
| 🌐 **Browser preview** | Auto-opens result in your default web browser |
| 🧱 **Object-oriented design** | Fully modular: models, persistence, view, graphs |
| ✅ **Built-in validation** | Mazes are validated on load — exactly one entrance, one exit |

---

## 🚀 Quick Start

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/python-maze-solver.git
cd python-maze-solver
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Mac / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install the project

```bash
pip install --editable .
```

### 4. Solve a maze

```bash
solve mazes/pacman.maze
```

Or equivalently:

```bash
python -m maze_solver mazes/pacman.maze
```

> Your browser will open automatically with the rendered solution.

---

## 🧩 How It Works

### Step 1 — Load the Maze

The `.maze` file is a binary file with a custom format:

```
[ MAZE ]  [ version: 1B ]  [ width: 4B ]  [ height: 4B ]  [ squares: N bytes ]
```

Each square is stored in **1 byte**: 4 bits for the border pattern, 3 bits for the role.

```python
# Packing a square into 1 byte
square_value = (role << 4) | border.value

# Unpacking it back
border = Border(square_value & 0xF)
role   = Role(square_value >> 4)
```

---

### Step 2 — Build the Object Model

The maze is represented as a grid of `Square` objects. Each square has:

- `border` — which sides have walls (`TOP`, `BOTTOM`, `LEFT`, `RIGHT`)
- `role` — what the square is (`ENTRANCE`, `EXIT`, `WALL`, `ENEMY`, `REWARD`, `EXTERIOR`, or `NONE`)

```
Border pattern examples:

  ┌──┐     ──┐       │        ┌──
  │  │      │       │        │
  └──┘     ──┘      │        └──

 CLOSED    SE     LEFT ONLY   NW corner
```

---

### Step 3 — Convert to a Graph

Key squares become **nodes**: intersections, dead ends, corners, and special roles.

```
Maze grid                     Graph nodes (●)

 ┌──┬──┬──┐                     ●──●──●
 │  │  │  │         →               │
 └──┤  ├──┘                     ●   ●
    │  │                            │
    └──┘                            ●
```

Edges are added between nodes that can "see" each other horizontally or vertically without a wall in the way.

Edge weights account for **enemies** (higher cost) and **rewards** (lower cost).

---

### Step 4 — Find the Shortest Path

NetworkX does the heavy lifting:

```python
# Find ONE shortest path
nx.shortest_path(graph, source=maze.entrance, target=maze.exit, weight="weight")

# Find ALL shortest paths
nx.all_shortest_paths(graph, source=maze.entrance, target=maze.exit, weight="weight")
```

---

### Step 5 — Render to SVG

The solution is drawn as a red polyline with an arrow pointing to the exit. Special squares get emoji icons:

| Role | Icon |
|------|------|
| Entrance | 🚶 |
| Exit | 🏁 |
| Enemy | 👻 |
| Reward | ⭐ |
| Wall | ░░ (gray fill) |
| Exterior | white fill |

---

## 📁 Project Structure

```
python-maze-solver/
│
├── mazes/                          ← Sample maze binary files
│   ├── miniature.maze              ← Small 3×4 maze (good for testing)
│   ├── pacman.maze                 ← Pac-Man inspired maze
│   ├── labyrinth.maze              ← Large complex maze
│   ├── pacman_empty.maze           ← Pac-Man layout without walls
│   ├── impossible.maze             ← Maze with no solution
│   └── *.py                        ← Scripts that generated each .maze file
│
├── src/
│   └── maze_solver/
│       │
│       ├── __main__.py             ← Entry point: loads, solves, renders
│       │
│       ├── models/                 ← Core data structures
│       │   ├── border.py           ← Border patterns (IntFlag bit field)
│       │   ├── role.py             ← Square roles (IntEnum)
│       │   ├── square.py           ← Single maze cell (frozen dataclass)
│       │   ├── maze.py             ← Full maze grid with validation
│       │   └── solution.py         ← Ordered path from entrance to exit
│       │
│       ├── persistence/            ← Binary file I/O
│       │   ├── file_format.py      ← FileHeader + FileBody definitions
│       │   └── serializer.py       ← compress / decompress square values
│       │
│       ├── graphs/                 ← Graph logic
│       │   ├── converter.py        ← Maze → NetworkX directed graph
│       │   └── solver.py           ← Shortest path finder
│       │
│       └── view/                   ← SVG rendering
│           ├── primitives.py       ← Point, Line, Rect, Polygon, etc.
│           ├── decomposer.py       ← Border pattern → SVG primitive
│           ├── renderer.py         ← Main SVG + HTML renderer
│           └── renderer_extras.py  ← Extended renderer (shows graph overlay)
│
├── pyproject.toml                  ← Project config + `solve` command
└── requirements.txt
```

---

## 🗺️ Sample Mazes

| File | Description | Difficulty |
|------|-------------|------------|
| `miniature.maze` | 3×4 grid — best for debugging | ⭐ |
| `pacman_empty.maze` | Pac-Man layout, open corridors | ⭐⭐ |
| `pacman.maze` | Full Pac-Man with enemies and rewards | ⭐⭐⭐ |
| `labyrinth.maze` | Large, complex maze | ⭐⭐⭐⭐ |
| `impossible.maze` | No solution exists — tests error handling | 🚫 |

Run any of them:

```bash
solve mazes/labyrinth.maze
solve mazes/impossible.maze    # prints "No solution found"
```

---

## ⚙️ Configuration

### Renderer settings

You can customize the SVG output size in code:

```python
from maze_solver.view.renderer import SVGRenderer

renderer = SVGRenderer(
    square_size=100,   # pixels per cell (default: 100)
    line_width=6       # wall stroke width (default: 6)
)
```

### Extended renderer (with graph overlay)

Use `ExtendedSVGRenderer` to visualize the graph nodes and edges on top of the maze:

```python
from maze_solver.view.renderer_extras import ExtendedSVGRenderer

renderer = ExtendedSVGRenderer(
    show_grid=True,
    show_nodes=True,       # shows blue dots at graph nodes
    show_edges=True,       # shows blue lines for graph edges
    show_solution=True,
    show_roles=True,
    show_borders=True,
)
```

### Enemy and reward weights

In `graphs/converter.py`, you can tune how much enemies and rewards affect the path cost:

```python
def weight(self, bonus=1, penalty=2) -> float:
    match self.node2.role:
        case Role.REWARD: return self.distance - bonus   # cheaper path
        case Role.ENEMY:  return self.distance + penalty # more expensive path
        case _:           return self.distance
```

---

## 🛠️ Build Your Own Maze

Look at any `.py` file in `mazes/` to see how a maze is constructed programmatically:

```python
from maze_solver.models.border import Border
from maze_solver.models.maze import Maze
from maze_solver.models.role import Role
from maze_solver.models.square import Square
from pathlib import Path

maze = Maze(squares=(
    Square(0, 0, 0, Border.TOP | Border.LEFT),
    Square(1, 0, 1, Border.TOP | Border.RIGHT),
    Square(2, 0, 2, Border.LEFT | Border.RIGHT, Role.EXIT),
    # ... more squares
    Square(8, 2, 0, Border.TOP | Border.LEFT, Role.ENTRANCE),
))

maze.dump(Path("my_maze.maze"))
```

Then solve it:

```bash
solve my_maze.maze
```

---

## 🧪 Key Concepts Used

| Concept | Where |
|---------|-------|
| `IntEnum` | `Role` — mutually exclusive square roles |
| `IntFlag` | `Border` — combinable bit field for wall sides |
| Frozen `dataclass` | `Square`, `Maze`, `Solution` — immutable objects |
| `cached_property` | `Maze.width`, `Maze.height`, `Maze.entrance` — lazy evaluation |
| Binary file I/O | `persistence/` — `struct.pack` / `struct.unpack` |
| Bit manipulation | `compress()` / `decompress()` — packing border + role into 1 byte |
| Graph theory | `graphs/converter.py` — directed weighted graph via NetworkX |
| Protocol / duck typing | `Primitive` protocol in `view/primitives.py` |
| SVG generation | `view/` — pure string-based XML construction |

---

## 📦 Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `networkx` | `>= 3.0` | Graph construction and shortest-path algorithms |

Everything else uses Python's standard library only.

---

## 📋 Requirements

- Python **3.10 or higher** (uses structural pattern matching and `IntFlag.bit_count()`)
- Works on **macOS, Linux, and Windows**

---
**⭐ Star this repo if you found it useful.**

</div>

