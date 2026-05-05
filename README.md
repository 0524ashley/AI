# AI Maze Solver Visualizer

## Project Description

This project is an AI-based maze solving visualizer. The user can generate a random maze, add or remove walls, and then choose an AI search algorithm to solve the maze.

The project compares three search algorithms:

1. Breadth-First Search
2. Depth-First Search
3. A* Search with Manhattan Distance heuristic

## AI Concepts Used

- Search algorithms
- Heuristics
- Intelligent agents
- Pathfinding
- Experimental evaluation

## How to Run

### Step 1: Install Python

Make sure Python 3 is installed.

### Step 2: Run the Program

Open a terminal in this folder and run:

```bash
python maze_solver.py
```

If that does not work, try:

```bash
python3 maze_solver.py
```

## How to Use

1. Click **Generate Maze** to create a random maze.
2. Click cells to manually add or remove walls.
3. Click **Solve BFS**, **Solve DFS**, or **Solve A***.
4. Watch the algorithm search for a path.
5. Record the runtime, nodes visited, and path length.

## Evaluation Metrics

The program displays:

- Runtime
- Nodes visited
- Path length
- Whether a path was found

Example results:

| Algorithm | Runtime | Nodes Visited | Path Length | Notes |
|---|---:|---:|---:|---|
| BFS | 0.042s | 155 | 48 | Finds shortest path |
| DFS | 0.031s | 200 | 71 | Does not always find shortest path |
| A* | 0.018s | 87 | 48 | Usually fastest and shortest |

## Files

- `maze_solver.py` — main project code
- `README.md` — setup and usage instructions


## Team Roles Example

| Member | Role |
|---|---|
| Ashley | UI design, presentation, documentation |
| Nick   | BFS and DFS implementation |
| Lawrence| A* algorithm and heuristic |

