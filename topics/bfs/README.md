# Breadth-First Search (BFS)

## What Is It?
BFS explores a graph or tree **level by level**, visiting all neighbors of a node before moving to the next depth. It uses a **queue (FIFO)** to track which nodes to visit next. Because it exhausts all nodes at distance `d` before any node at distance `d+1`, BFS **guarantees the shortest path** in unweighted (or uniformly-weighted) graphs.

## When to Use It
Use BFS when the problem asks for:
- **Shortest path / minimum steps** in an unweighted graph or grid
- **Level-order** processing of a tree
- **Minimum distance** from one or many sources
- Reachability within a fixed number of moves

**LeetCode signal words:**
- "minimum number of steps / moves"
- "shortest path"
- "nearest / closest"
- "level by level" / "level order"
- "minimum depth"
- "how many steps to reach"
- "rotting" / "spreading" (multi-source)

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| BFS traversal (graph) | O(V + E) | O(V) | V = vertices, E = edges; queue + visited set |
| BFS traversal (tree) | O(N) | O(N) | N = nodes; widest level dominates space |
| BFS on M×N grid | O(M·N) | O(M·N) | Each cell visited at most once |
| Multi-source BFS | O(V + E) | O(V) | All sources enqueued at step 0 |
| 0-1 BFS (deque) | O(V + E) | O(V) | Edge weight ∈ {0,1}; replaces Dijkstra |

## Key Patterns / Variations
1. **Shortest Path (unweighted)** — Enqueue `(node, distance)` or track distance layer-by-layer; first time a node is reached is its shortest distance.
2. **Level-Order Tree Traversal** — Drain the entire queue level by level using `for _ in range(len(queue))` inside the outer `while` loop.
3. **Multi-Source BFS** — Seed the queue with *all* source nodes at distance 0 simultaneously; propagates outward from every source at once (e.g., Rotting Oranges).
4. **BFS on Grid/Matrix** — Treat each cell `(r, c)` as a node; neighbors are the 4 (or 8) adjacent cells; use a visited set or in-place mutation to avoid revisiting.
5. **0-1 BFS (deque)** — When edges have weight 0 or 1, use `collections.deque`: weight-0 edges `appendleft`, weight-1 edges `append`. Gives O(V+E) vs Dijkstra's O((V+E) log V).

## Common Mistakes & Gotchas
- **Not marking visited on enqueue** — marking on *dequeue* instead causes the same node to be enqueued multiple times, blowing up to O(V²) or worse.
- **Forgetting the visited set entirely** — leads to infinite loops in graphs with cycles.
- **Using a list as a queue** — `list.pop(0)` is O(N); always use `collections.deque` with `popleft()`.
- **Off-by-one on distance** — when storing `(node, dist)` pairs, make sure the initial distance matches what "not yet moved" means for the problem.
- **Multi-source BFS initialization** — all sources must be added *before* the BFS loop starts, not one at a time.
- **Grid bounds checking** — always check `0 <= r < rows` and `0 <= c < cols` before accessing a cell.
- **Modifying the grid mid-BFS** — safe only if you don't need the original values; use a separate visited set when in doubt.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 102 | Binary Tree Level Order Traversal | Medium | Level-Order Tree | ✅ |
| 199 | Binary Tree Right Side View | Medium | Level-Order Tree | ✅ |
| 637 | Average of Levels in Binary Tree | Easy | Level-Order Tree | ✅ |
| 127 | Word Ladder | Hard | Shortest Path (unweighted) | ✅ |
| 994 | Rotting Oranges | Medium | Multi-Source BFS | ✅ |
| 286 | Walls and Gates | Medium | Multi-Source BFS | ✅ |
| 1197 | Minimum Knight Moves | Medium | BFS on Grid | ✅ |
| 909 | Snakes and Ladders | Medium | Shortest Path / BFS on Board | ✅ |
| 1926 | Nearest Exit from Entrance in Maze | Medium | BFS on Grid | ✅ |

## Related Topics
- **DFS** — alternative graph traversal; better for exhaustive search, cycle detection, topological sort
- **Graphs** — BFS is a fundamental graph algorithm
- **Trees** — level-order traversal is BFS on a tree
- **Heaps / Dijkstra** — generalization of BFS to weighted graphs
- **Union-Find** — alternative for connectivity queries
- **Sliding Window / Two Pointers** — unrelated but also use queue-like thinking

## References
- [CLRS Chapter 22.2 — Breadth-First Search](https://mitpress.mit.edu/9780262046305/)
- [LeetCode Explore: Graph — BFS](https://leetcode.com/explore/learn/card/graph/620/breadth-first-search-in-graph/)
- [CP-Algorithms: BFS](https://cp-algorithms.com/graph/bfs.html)
