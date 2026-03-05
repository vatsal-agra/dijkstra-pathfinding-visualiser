# Dijkstra Pathfinding Visualiser

An interactive visualisation of Dijkstra's shortest path algorithm — select a source and multiple destinations on a grid, watch the algorithm explore in real time, and get a clean breakdown of the shortest distance to every destination.

## What It Does

You place a source node and one or more destination nodes on a 15x15 grid. Dijkstra's algorithm then runs visually — showing explored nodes in yellow and the shortest paths in red. Once complete, a separate window opens displaying the calculated shortest distance from the source to every destination in a clean table.

## Why Dijkstra Over A*

A* is fast but relies on a heuristic — it assumes a straight-line estimate of remaining distance, which works well in controlled environments but can mislead in real-world scenarios (e.g. road maps where a shorter path may have worse conditions). Dijkstra explores all paths exhaustively and guarantees the true shortest path with no heuristic assumptions, making it more reliable when all routes need to be evaluated accurately.

## Features

- Interactive grid — click to place source (S) and multiple targets (T1, T2, ...)
- Real-time visual exploration (yellow = explored, red = shortest path)
- Separate Tkinter window showing distances from source to all destinations in a table
- 4-directional movement, each block = 1 unit weight
- Reset and re-run without restarting

## Tech Stack

- **Python**
- **Pygame** — grid rendering and real-time visualisation
- **heapq** — priority queue (min-heap) for Dijkstra's algorithm
- **Tkinter** — distances results window
- **Threading** — Tkinter window runs on a separate thread so Pygame stays responsive

## Key Concepts Demonstrated

- Dijkstra's algorithm with priority queue
- Min-heap implementation using heapq
- Real-time algorithm visualisation
- Multi-threaded GUI (Pygame + Tkinter simultaneously)
- Graph traversal and path reconstruction

## How to Run

```bash
# Install dependencies (pygame only — heapq and tkinter are built-in)
pip install pygame

# Run the visualiser
python dijkstra_visualiser.py
```

## Controls

| Action | Input |
|--------|-------|
| Place source node | Left click (1st click) |
| Place destination node | Left click (subsequent clicks) |
| Run algorithm | Press ENTER |
| Reset grid | Press R |
| Quit | Press ESC |

---

**Author:** Vatsal Agrawal  
**GitHub:** [github.com/vatsal-agra](https://github.com/vatsal-agra)  
**LinkedIn:** [linkedin.com/in/vatsal-agrawal-a7a9641b0](https://linkedin.com/in/vatsal-agrawal-a7a9641b0)
