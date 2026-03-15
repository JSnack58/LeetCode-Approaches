# Graphs

## What Is It?

A graph is a collection of **nodes (vertices)** connected by **edges**. Graphs generalize trees by allowing arbitrary connections — including cycles — and multiple connected components.

Key distinctions:

- **Directed vs Undirected** — edges have direction (one-way) or are bidirectional.
- **Weighted vs Unweighted** — edges may carry a numeric cost/distance.
- **Cyclic vs Acyclic** — a Directed Acyclic Graph (DAG) has no cycles and supports topological ordering.
- **Connected vs Disconnected** — all nodes reachable from one node vs multiple isolated components.

Representation choices:

- **Adjacency List** `{node: [neighbors]}` — O(V+E) space; efficient for sparse graphs (most LeetCode problems).
- **Adjacency Matrix** `grid[i][j]` — O(V²) space; O(1) edge lookup; efficient for dense graphs or implicit grids.

## When to Use It

Use graph algorithms whenever the problem involves relationships, reachability, ordering, or grouping between entities.

**LeetCode signal words:**

- "connected components", "islands", "regions"
- "shortest path", "minimum steps", "levels"
- "cycle", "prerequisite", "course schedule", "dependency"
- "topological order", "build order"
- "bipartite", "two-colorable"
- "transform one word into another" (word ladder)
- grid problems with flood-fill semantics

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Add vertex | O(1) | O(1) | Append key to adjacency list |
| Add edge (undirected) | O(1) | O(1) | Two list appends |
| BFS traversal | O(V + E) | O(V) | Queue + visited set |
| DFS traversal | O(V + E) | O(V) | Stack / recursion + visited |
| Topological sort (Kahn's) | O(V + E) | O(V) | Requires DAG |
| Topological sort (DFS) | O(V + E) | O(V) | Post-order reversal |
| Cycle detection (undirected) | O(V + E) | O(V) | DFS with parent tracking |
| Cycle detection (directed) | O(V + E) | O(V) | DFS with color/recursion stack |
| Bipartite check | O(V + E) | O(V) | BFS/DFS 2-coloring |
| Dijkstra (weighted shortest path) | O((V + E) log V) | O(V) | Min-heap; non-negative weights |

## Key Patterns / Variations

1. **BFS for shortest path (unweighted)** — expand layer by layer; the first time a node is reached is the shortest path. Use a queue and a visited set. Essential for grid problems like Rotting Oranges.

2. **DFS for connected components** — iterate all nodes; for each unvisited node, run DFS and mark the entire reachable component. Count how many DFS calls you make.

3. **Cycle detection — undirected** — during DFS, if a neighbor is already visited and is not the direct parent, a cycle exists.

4. **Cycle detection — directed (recursion stack)** — track nodes in the current DFS path. If you revisit a node on the same path, there is a cycle (used in Course Schedule).

5. **Topological Sort (Kahn's / BFS)** — compute in-degrees; start from all zero-in-degree nodes; repeatedly remove a node and decrement neighbors' in-degrees. If all nodes are processed, the graph is a DAG.

6. **Topological Sort (DFS post-order)** — run DFS; append each node to a result list after all its descendants are visited; reverse at the end.

7. **Bipartite Check** — attempt 2-coloring via BFS/DFS. If two adjacent nodes share a color, the graph is not bipartite.

8. **Multi-source BFS** — seed the queue with multiple starting nodes simultaneously (e.g., all rotten oranges, all gates in Walls and Gates).

9. **Union-Find for components** — an alternative to DFS/BFS for dynamic connectivity; covered in detail in the `union_find` topic.

## Common Mistakes & Gotchas

- Forgetting to mark a node **visited before** enqueuing (not after dequeuing) causes duplicate processing and TLE in BFS.
- In **directed** graphs, cycle detection requires a recursion stack, not just a visited set — a node can be visited in an earlier DFS call without implying a cycle.
- **Disconnected graphs** — always iterate over all nodes when looking for components; a single BFS/DFS from one node won't cover the whole graph.
- Topological sort is only valid on a **DAG**; always verify there is no cycle (if not all nodes are output, a cycle exists).
- Grid problems often use an implicit adjacency list (4 or 8 directions); remember to bounds-check before accessing `grid[r][c]`.
- **Modifying the grid in-place** (marking visited by changing the cell value) is a common trick but can lead to bugs if the original grid must be preserved.
- Word Ladder and similar problems require **exact BFS level tracking** — use a level counter or a deque with sentinels.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 200 | Number of Islands | Medium | DFS/BFS connected components | ☐ |
| 133 | Clone Graph | Medium | DFS/BFS with node mapping | ☐ |
| 695 | Max Area of Island | Medium | DFS connected components | ☐ |
| 417 | Pacific Atlantic Water Flow | Medium | Multi-source BFS/DFS | ☐ |
| 130 | Surrounded Regions | Medium | Multi-source DFS from border | ☐ |
| 994 | Rotting Oranges | Medium | Multi-source BFS | ☐ |
| 286 | Walls and Gates | Medium | Multi-source BFS | ☐ |
| 207 | Course Schedule | Medium | Cycle detection (directed) | ☐ |
| 210 | Course Schedule II | Medium | Topological sort | ☐ |
| 684 | Redundant Connection | Medium | Union-Find / cycle detection | ☐ |
| 323 | Number of Connected Components | Medium | DFS/Union-Find | ☐ |
| 261 | Graph Valid Tree | Medium | Cycle detection + connectivity | ☐ |
| 127 | Word Ladder | Hard | BFS shortest path | ☐ |

## Related Topics

- `union_find` — alternative approach to connected components and cycle detection
- `trees` — trees are acyclic connected graphs; many tree algorithms are special cases of graph algorithms
- `heaps` — used in Dijkstra's algorithm for weighted shortest paths
- `arrays` — grids are implicit graphs

## References

- [CP-Algorithms: Graph traversal](https://cp-algorithms.com/graph/depth-first-search.html)
- [NeetCode Graphs playlist](https://www.youtube.com/watch?v=EgI5nU9etnU)
- [CLRS Chapter 22-23](https://mitpress.mit.edu/9780262046305/)
