# Union-Find (Disjoint Set Union)

## What Is It?

**Union-Find** (also called Disjoint Set Union, DSU) is a data structure that tracks a collection of elements partitioned into disjoint (non-overlapping) sets. It supports two core operations in nearly constant amortized time:

- `find(x)` — return the **representative (root)** of the set containing x.
- `union(x, y)` — **merge** the sets containing x and y.

Two critical optimizations make these operations nearly O(1):

- **Path compression** — during `find`, make every node on the path point directly to the root, flattening the tree for future lookups.
- **Union by rank** (or union by size) — always attach the smaller tree under the root of the larger tree, keeping the tree shallow.

Together these yield an amortized time complexity of **O(α(n))** per operation, where α is the inverse Ackermann function — for all practical n, α(n) ≤ 4, effectively O(1).

**Use cases:**

- Counting connected components in an undirected graph
- Detecting cycles in an undirected graph
- Kruskal's Minimum Spanning Tree algorithm
- Merging accounts / grouping equivalent elements
- Dynamic connectivity queries

## When to Use It

**LeetCode signal words:**

- "connected components", "how many groups"
- "merge", "union", "join", "same group"
- "detect cycle" in an undirected graph
- "minimum spanning tree" (Kruskal's)
- "accounts merge", "friend circles"
- problems where BFS/DFS would work but edges arrive incrementally (online/dynamic)

**Prefer Union-Find over BFS/DFS when:**

- Edges are added one at a time and you need to answer connectivity queries after each addition.
- You only need component membership (not the actual path).
- You want simpler code than iterative DFS for cycle detection.

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Initialize | O(n) | O(n) | Each element is its own root |
| find(x) | O(α(n)) ≈ O(1) | O(1) | With path compression |
| union(x, y) | O(α(n)) ≈ O(1) | O(1) | With union by rank |
| connected(x, y) | O(α(n)) ≈ O(1) | O(1) | Same as find(x) == find(y) |
| count_components | O(1) | O(1) | Maintained as a running counter |

## Key Patterns / Variations

1. **Connected Components** — initialize each node as its own component; for each edge, call `union`; at the end, the number of distinct roots equals the number of components.

2. **Cycle Detection (undirected graph)** — before calling `union(u, v)`, check `find(u) == find(v)`. If they are already in the same component, adding this edge creates a cycle.

3. **Minimum Spanning Tree (Kruskal's)** — sort all edges by weight; greedily add the cheapest edge that connects two different components (i.e., `find(u) != find(v)`); stop after V-1 edges.

4. **Dynamic Connectivity** — edges arrive in a stream; after each edge, answer "are nodes x and y connected?" in O(α(n)) without rerunning BFS/DFS from scratch.

5. **Weighted / Relative Union-Find** — augment each node with a weight relative to its parent to track ratios or distances (useful for Evaluate Division problems).

## Common Mistakes & Gotchas

- Forgetting path compression or union by rank — without both optimizations, worst-case degrades to O(n) per operation (a degenerate chain).
- Calling `union` without checking `find` first — you lose the ability to detect cycles or know whether a merge actually reduced the component count.
- Off-by-one with node numbering — LeetCode problems often use 1-indexed nodes; initialize the `parent` array of size n+1 to avoid index errors.
- Decrementing the component count when `union` is called even if the nodes were already in the same set — always check `find(x) != find(y)` first.
- Union-Find does not support **split** (un-merge) efficiently; use a different structure if edges can be removed.
- When mapping non-integer keys (strings, tuples) to union-find indices, maintain a separate dictionary.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 323 | Number of Connected Components in an Undirected Graph | Medium | Connected components | ☐ |
| 684 | Redundant Connection | Medium | Cycle detection | ☐ |
| 261 | Graph Valid Tree | Medium | Cycle detection + single component | ☐ |
| 721 | Accounts Merge | Medium | Grouping by shared element | ☐ |
| 827 | Making a Large Island | Hard | Component size tracking | ☐ |
| 1101 | The Earliest Moment When Everyone Becomes Friends | Medium | Dynamic connectivity | ☐ |

## Related Topics

- `graphs` — Union-Find solves many of the same problems as BFS/DFS on graphs
- `heaps` — Kruskal's MST uses a min-heap (or sorted edge list) alongside Union-Find
- `arrays` — the parent and rank arrays are the underlying storage

## References

- [cp-algorithms: DSU](https://cp-algorithms.com/data_structures/disjoint_set_union.html)
- [NeetCode Union Find](https://www.youtube.com/watch?v=8f1XPm4WOUc)
- [CLRS Chapter 21: Data Structures for Disjoint Sets](https://mitpress.mit.edu/9780262046305/)
