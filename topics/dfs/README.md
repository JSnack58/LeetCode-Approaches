# Depth-First Search (DFS)

## What Is It?
DFS explores a graph or tree by going **as deep as possible** along each branch before backtracking. It uses a **stack** — either the call stack (recursive DFS) or an explicit stack (iterative DFS). DFS is the go-to algorithm for **exhaustive search**, cycle detection, topological ordering, and problems where you need to explore all paths.

Time complexity is **O(V + E)** for general graphs and **O(N)** for trees, where visiting each node and edge exactly once. Space is **O(V)** for the visited set plus **O(H)** for the recursion stack (H = max depth / height).

## When to Use It
Use DFS when the problem asks for:
- **All paths** from source to destination
- Whether a path **exists** satisfying some condition
- **Connected components** / counting isolated regions
- **Cycle detection** in directed or undirected graphs
- **Topological ordering** of tasks with dependencies
- **Subtree** properties (height, diameter, path sums)

**LeetCode signal words:**
- "all paths" / "find a path"
- "number of islands" / "connected regions"
- "can you finish" / "detect cycle"
- "topological order" / "course schedule"
- "path sum" / "root to leaf"
- "surrounded regions" / "flood fill"
- "clone" a graph

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| DFS traversal (graph) | O(V + E) | O(V) | Visited set + recursion stack |
| DFS traversal (tree) | O(N) | O(H) | H = height; O(N) worst case (skewed) |
| DFS on M×N grid | O(M·N) | O(M·N) | Each cell visited once |
| Topological sort (DFS) | O(V + E) | O(V) | Reverse post-order |
| Cycle detection | O(V + E) | O(V) | Track rec_stack for directed graphs |
| Count connected components | O(V + E) | O(V) | One DFS per unvisited node |

## Key Patterns / Variations
1. **Connected Components / Island Count** — Iterate over all nodes; when an unvisited node is found, launch a DFS from it and increment the component counter. Mark all reachable nodes as visited during that DFS.
2. **Path Existence / Path Sum** — Recurse down all branches; carry accumulated state (sum, path list). Return True as soon as a valid path is found, or collect all valid paths.
3. **Topological Sort (DFS-based)** — Post-order DFS: after all descendants are processed, push the current node onto a stack. Reverse the stack for topological order.
4. **Cycle Detection** — For directed graphs: maintain a "recursion stack" of nodes on the current DFS path. A back edge (to a node in rec_stack) means a cycle.
5. **Tree Paths (root-to-leaf)** — Pass current path down the recursion; on reaching a leaf, check/record the path. Backtrack by popping from the path after returning.

## Common Mistakes & Gotchas
- **Not marking visited before recursing** — can cause infinite loops on cyclic graphs or exponential work on DAGs.
- **Confusing directed and undirected cycle detection** — for undirected graphs, skip the parent node (don't mark it as a cycle); for directed graphs use a recursion-stack set.
- **Stack overflow on deep inputs** — Python's default recursion limit is 1000; use `sys.setrecursionlimit` or convert to iterative DFS for large inputs.
- **Iterative DFS visits in reverse order vs recursive** — an explicit stack naturally reverses neighbor order; this is fine for most problems but matters if order is required.
- **Modifying the input grid in-place** — safe as an implicit visited marker, but remember to restore if multiple DFS calls need the original (e.g., Pacific Atlantic).
- **Topological sort on a graph with cycles** — always check for cycles first, or detect them during the sort (Kahn's / DFS post-order will leave unprocessed nodes).
- **Off-by-one in path sum** — check the leaf condition correctly: `not node.left and not node.right`, not just `not node`.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 200 | Number of Islands | Medium | Connected Components | ✅ |
| 695 | Max Area of Island | Medium | Connected Components | ✅ |
| 417 | Pacific Atlantic Water Flow | Medium | Multi-source DFS | ✅ |
| 207 | Course Schedule | Medium | Cycle Detection | ✅ |
| 210 | Course Schedule II | Medium | Topological Sort | ✅ |
| 112 | Path Sum | Easy | Tree Path | ✅ |
| 113 | Path Sum II | Medium | Tree Path | ✅ |
| 797 | All Paths From Source to Target | Medium | All Paths | ✅ |
| 130 | Surrounded Regions | Medium | Flood Fill / DFS | ✅ |
| 133 | Clone Graph | Medium | Graph DFS | ✅ |

## Related Topics
- **BFS** — level-order / shortest-path counterpart; use BFS when minimum distance matters
- **Backtracking** — DFS + explicit undo step; used for combinatorial search
- **Topological Sort** — DFS-based ordering of a DAG
- **Union-Find** — alternative for connected-components queries
- **Trees** — DFS is the natural traversal for tree problems (pre/in/post-order)
- **Graphs** — DFS underpins most advanced graph algorithms (SCC, bridges, articulation points)

## References
- [CLRS Chapter 22.3 — Depth-First Search](https://mitpress.mit.edu/9780262046305/)
- [LeetCode Explore: Graph — DFS](https://leetcode.com/explore/learn/card/graph/619/depth-first-search-in-graph/)
- [CP-Algorithms: DFS](https://cp-algorithms.com/graph/depth-first-search.html)
