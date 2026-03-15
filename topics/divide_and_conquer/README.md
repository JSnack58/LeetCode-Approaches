# Divide and Conquer

## What Is It?
Divide and Conquer (D&C) is an algorithm design paradigm that recursively breaks a problem into two or more smaller subproblems of the same type, solves each subproblem independently, and combines their solutions to solve the original problem.

Three steps:
1. **Divide** — split the input into smaller subproblems (often at the midpoint)
2. **Conquer** — recursively solve each subproblem (base case: trivially small input)
3. **Combine** — merge the subproblem solutions into the answer for the original problem

The recurrence `T(n) = aT(n/b) + f(n)` is analysed with the **Master Theorem**.

## When to Use It
- The problem has **optimal substructure**: the solution to the whole can be built from solutions to parts
- The subproblems are **independent** (no shared state — unlike dynamic programming)
- You need O(n log n) time and the problem naturally splits in half (e.g., sort, binary search)
- The problem involves a tree or recursive structure

**LeetCode signal words:**
- "sorted array" or "sorted list" (binary search, merge sort)
- "count inversions", "smaller numbers after self"
- "find median", "k-th element in merged sorted arrays"
- "expression evaluation", "different ways to add parentheses"
- "merge k sorted …"
- "maximum subarray" (Kadane's is DP, but D&C is also valid)

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge Sort | O(n log n) | O(n) | Canonical D&C sort |
| Quick Sort | O(n log n) avg | O(log n) | D&C with partition step |
| Binary Search | O(log n) | O(1) | D&C on sorted range |
| Count Inversions | O(n log n) | O(n) | Merge sort variant |
| Closest Pair of Points | O(n log n) | O(n) | Geometric D&C |
| Matrix Multiply (Strassen) | O(n^2.81) | O(n²) | Beats naive O(n³) |

## Key Patterns / Variations

1. **Sort-based D&C (Merge Sort)** — Split at mid, sort halves, merge. Stable O(n log n). Great for counting inversions and linked list sorts.
2. **Sort-based D&C (Quick Sort)** — Partition around pivot, recurse. Average O(n log n); randomise pivot.
3. **Search-based D&C (Binary Search)** — Eliminate half the search space each step. Requires sorted or monotone structure.
4. **Tree-based recursion** — Each recursive call processes a subtree; combine returns bubble up. Classic for tree problems.
5. **Count Inversions** — Modified merge sort: while merging, if right element is taken before a left element, add the remaining left count to inversions.
6. **Expression / Partition enumeration** — Try every possible split point; combine left and right results (e.g., Different Ways to Add Parentheses #241).

## Common Mistakes & Gotchas

- Forgetting the **base case** or writing a base case that doesn't terminate (infinite recursion).
- Computing `mid = (lo + hi) // 2` — correct in Python (arbitrary integers); in C/Java use `lo + (hi - lo) // 2` to avoid integer overflow.
- In merge sort, cutting the list at `mid` vs `mid+1` — be consistent between divide and conquer steps.
- **Stack overflow** on very large inputs with recursive implementations — consider iterative (bottom-up) merge sort.
- Assuming D&C always gives O(n log n) — the combine step must be O(n) or better; an O(n²) combine gives O(n² log n).
- Count Inversions: the count must add `len(left) - i` (remaining left elements), not just 1, when a right element is chosen during merge.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 23 | Merge K Sorted Lists | Hard | D&C merge (divide list of lists in half repeatedly) | ☐ |
| 53 | Maximum Subarray | Medium | D&C (find max crossing midpoint) | ☐ |
| 241 | Different Ways to Add Parentheses | Medium | Enumerate split points, combine L×R results | ☐ |
| 295 | Find Median from Data Stream | Hard | Two-heap (related; uses sorted structure) | ☐ |
| 315 | Count of Smaller Numbers After Self | Hard | Merge sort with index tracking | ☐ |
| 932 | Beautiful Array | Medium | D&C construction | ☐ |

## Related Topics
- **Sorting** — Merge sort and quick sort are the two canonical D&C sorting algorithms
- **Binary Search** — A special case of D&C where one subproblem is always discarded
- **Dynamic Programming** — DP also uses optimal substructure but subproblems overlap; D&C subproblems are independent
- **Recursion / Trees** — Tree traversals are D&C; DFS is divide and conquer on a tree

## References
- CLRS Chapter 4 — Divide-and-Conquer (Master Theorem)
- CLRS Chapter 2.3 — Merge Sort
- CLRS Chapter 4.1 — Maximum Subarray by D&C
