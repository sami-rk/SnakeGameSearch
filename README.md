# Snake with Portals - AI Search Algorithm Comparison

## Project Overview

This project implements and compares various **uninformed and informed graph search algorithms** for solving a Snake game with portals. The snake must navigate a grid to eat all apples while avoiding walls and its own body, with the added complexity of **toroidal movement** (wrapping around edges) and **portal teleportation**.

## Project Structure

```
CA1/
├── snake_search_algorithms.ipynb  # Main implementation notebook
├── AI_CA1_810103434.ipynb         # Original notebook
├── game.py                        # Game engine (Map, Snake, Game classes)
├── index.html                     # Web-based GUI for visualization
├── maps/                          # Map files (map01.txt - map10.txt)
│   ├── map01.txt
│   ├── map02.txt
│   └── ...
├── assets/                        # Image assets for GUI rendering
│   ├── apple.png
│   ├── body.png
│   ├── head.png
│   ├── portalp.png
│   ├── portalq.png
│   └── wall.png
└── fonts/                         # Custom fonts for GUI
```

## Game Mechanics

- **Grid**: The snake moves on a toroidal grid (edges wrap around)
- **Apples**: Snake must eat all apples to win
- **Walls**: Hitting a wall ends the game
- **Self-collision**: Hitting the snake's own body ends the game
- **Portals**: P and Q portals teleport the snake between connected locations

## Algorithms Implemented

### Uninformed Search

| Algorithm | Optimal | Complete | Time Complexity | Space Complexity |
|-----------|---------|----------|-----------------|------------------|
| **BFS** | Yes | Yes | O(b^d) | O(b^d) |
| **DFS** | No | Yes* | O(b^m) | O(m) |
| **IDS** | Yes | Yes | O(b^d) | O(d) |

*b with cycle detection

- **BFS (Breadth-First Search)**: Explores level by level using a FIFO queue. Guarantees optimal path but uses exponential memory.

- **DFS (Depth-First Search)**: Explores as deep as possible using a LIFO stack. Uses minimal memory but doesn't guarantee optimal solution.

- **IDS (Iterative Deepening Search)**: Runs DFS with increasing depth limits. Combines BFS's optimality with DFS's low memory efficiency. Trade-off: redundant node expansion (~b/(b-1) overhead).

### Informed Search

| Algorithm | Optimal | Complete | Notes |
|-----------|---------|----------|-------|
| **A*** | Yes* | Yes | With admissible/consistent heuristic |
| **Weighted A*** | No | Yes | Faster, up to w times suboptimal |

- **A* Search**: Uses priority queue ordered by f(n) = g(n) + h(n). With admissible heuristic, finds optimal path while visiting fewer nodes than BFS/IDS.

- **Weighted A***: Uses f(n) = g(n) + w*h(n) where w > 1. Faster but sacrifices optimality guarantee.

## Heuristics Implemented

| Heuristic | Admissible | Consistent | Description |
|-----------|------------|------------|-------------|
| `dummy_heuristic` | Yes | Yes | Returns 0 (equivalent to UCS) |
| `apple_count_heuristic` | Yes | Yes | Number of remaining apples |
| `one_dist_heuristic` | Yes | Yes | Distance to first apple |
| `max_dist_heuristic` | Yes | Yes | Distance to furthest apple |
| `min_remaining_heuristic` | Yes | Yes | Distance to nearest apple + (N-1) |
| `sum_dist_heuristic` | No | No | Sum of distances to all apples |
| `prim_mst_heuristic` | Yes | Yes | MST weight using Prim's algorithm |
| `kruskal_mst_heuristic` | Yes | Yes | MST weight using Kruskal's algorithm |
| `bellman_ford_heuristic` | No | No | Shortest paths via Bellman-Ford |

### Admissibility and Consistency

- **Admissibility**: h(n) ≤ true cost from n to goal. Ensures A* doesn't overestimate.
- **Consistency**: h(n) ≤ cost(n, n') + h(n'). Required for optimal A* in graphs with cycles.

## Key Concepts

### State Representation
```python
class State:
    snake: list      # Snake body positions [(head), ..., (tail)]
    apples: set      # Remaining apple positions
    path: list       # Actions taken to reach this state
```

State is kept minimal (excluding static walls/portals) for memory efficiency.

### Portal Manhattan Distance
The heuristic accounts for:
1. Direct toroidal Manhattan distance
2. Shortest path through any portal pair

## Results Summary

Based on experimental results:

| Algorithm | Speed | Memory | Optimality |
|-----------|-------|--------|------------|
| DFS | Fastest | Lowest | Not optimal |
| BFS | Moderate | Highest | Optimal |
| IDS | Slowest | Low | Optimal |
| A* (good heuristic) | Fast | Moderate | Optimal |
| Weighted A* | Very Fast | Low | May not be optimal |

## Time Complexity Analysis

### Uninformed Search Performance

| Algorithm | Time (ms) | Visited Nodes | Path Length | Notes |
|-----------|-----------|---------------|-------------|-------|
| **BFS** | 6-36 | 396-1664 | Optimal | Explores all nodes at each level |
| **DFS** | 2-35 | 146-541 | Non-optimal | Fast but path can be much longer |
| **IDS** | 168-15799 | 3684-6205 | Optimal | Redundant expansion causes slowness |

**Key observations:**
- DFS is fastest but finds suboptimal paths (e.g., depth 43 vs optimal 25)
- BFS guarantees optimal path but uses exponential memory
- IDS is 100-400x slower than BFS due to redundant node expansion

### Informed Search: A* with Different Heuristics

| Heuristic | Time (ms) | Visited Nodes | Admissible | Performance |
|-----------|-----------|---------------|------------|-------------|
| dummy (h=0) | 7-39 | 400-1672 | Yes | Equivalent to UCS |
| apple_count | 7-26 | 396-1260 | Yes | Weak heuristic |
| one_dist | 5-11 | 336-515 | Yes | Moderate |
| max_dist | 4-9 | 212-395 | Yes | Good |
| min_remaining | 5-12 | 336-465 | Yes | Good |
| sum_dist | 1-5 | 101-335 | **No** | Fast but not optimal |
| prim_mst | 1-5 | 76-335 | Yes | **Best balanced** |
| kruskal_mst | 2-6 | 76-335 | Yes | Similar to prim |
| bellman_ford | 2-6 | 101-335 | **No** | Degenerates to sum_dist |

**Heuristic strength ranking:**
```
prim_mst ≥ kruskal_mst > max_dist > one_dist > min_remaining > apple_count > dummy
```

### Weighted A* Performance

| Heuristic | Weight | Time (ms) | Visited Nodes | Path Length |
|-----------|--------|-----------|---------------|-------------|
| prim_mst | 1.2 | 0.80 | 55 | 14 (optimal) |
| prim_mst | 1.5 | 0.79 | 55 | 14 (optimal) |
| prim_mst | 2.0 | 0.80 | 55 | 14 (optimal) |
| sum_dist | 2.0 | 1.24 | 96 | 15 (suboptimal) |

**Key findings:**
- Weighted A* with strong heuristics finds optimal paths even with w > 1
- Higher weight reduces visited nodes but may increase path length
- Non-admissible heuristics (sum_dist) can lead to suboptimal solutions

### Time-Accuracy Trade-off in Heuristics

Some heuristics are faster but less accurate:
- **sum_dist**: Very fast (1-2ms) but not admissible
- **prim_mst**: Slightly slower (1-5ms) but admissible and consistent
- **kruskal_mst**: Similar to prim but better for sparse graphs

The heuristic computation time matters:
- Simple heuristics (apple_count, one_dist): ~0.1ms per call
- Complex heuristics (prim_mst, kruskal_mst): ~0.5-1ms per call
- For large search spaces, the time saved by guiding search outweighs heuristic computation cost

### Memory Usage Analysis

| Algorithm | Space Complexity | Actual Memory |
|-----------|------------------|---------------|
| BFS | O(b^d) | Stores all frontier nodes |
| DFS | O(m) | Stores current path only |
| IDS | O(d) | Stores current path only |
| A* | O(b^d) worst case | Stores visited + frontier |

**Key finding:** IDS achieves BFS's optimality with DFS's memory efficiency, but at the cost of ~100-400x more time due to redundant expansion.

## How to Run

### Prerequisites
- Python 3.x
- Jupyter Notebook
- websockets library

### Steps
1. Open `snake_search_algorithms.ipynb` in Jupyter Notebook
2. Run all cells sequentially
3. Web GUI will open automatically in your browser
4. Use the GUI to:
   - Play manually with arrow keys
   - Test different AI algorithms
   - Compare performance across maps
   - Run batch tests

### Manual Play
- Arrow keys or WASD to move
- Eat all apples to win
- Avoid walls and your own body

### AI Solving
1. Select algorithm from dropdown
2. For A*/Weighted A*, select heuristic and weight
3. Click "Start Solve" to run the algorithm
4. Watch the snake follow the computed path

## Map Format

Maps use a simple text format:
- `W` - Wall
- `A` - Apple
- `S` - Snake start position
- `P` - Portal type P
- `Q` - Portal type Q
- `.` - Empty space

Example:
```
W W W W W W W W W W
W . S . . W . . A W
W . W W . W . W . W
W . W . . . . W . W
W . W . W W . W . W
W . . . W . . . . W
W W W . W W W W . W
W . . . . . . W . W
W A W W W W . . . W
W W W W W W W W W W
```

## License

See LICENSE file for details.
