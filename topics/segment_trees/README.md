# Segment Trees

## What Is It?

A **segment tree** is a binary tree built over an array where each node stores an aggregate value (sum, min, max, GCD, etc.) for a contiguous sub-array (segment). It supports both **range queries** and **point/range updates** in O(log n) time.

**Structure:**

- The root covers the full array `[0, n-1]`.
- Each internal node at index `i` covers a range; its left child covers the left half and its right child covers the right half.
- Leaf nodes correspond to individual array elements.
- With a 1-indexed array-backed tree, node `i` has children `2i` (left) and `2i+1` (right); the backing array has size `4n` to be safe.

**Comparison to prefix sums:**

| Feature | Prefix Sum Array | Segment Tree | Fenwick Tree (BIT) |
|---------|-----------------|--------------|---------------------|
| Build | O(n) | O(n) | O(n log n) or O(n) |
| Range query | O(1) | O(log n) | O(log n) |
| Point update | O(n) rebuild | O(log n) | O(log n) |
| Range update | O(n) rebuild | O(log n) lazy | O(log n) with BIT trick |
| Implementation | Trivial | Moderate | Simple |

Use prefix sums when the array is **static** (no updates). Use a segment tree or Fenwick tree when the array is **dynamic** (updates mixed with queries).

**Fenwick Tree (Binary Indexed Tree, BIT):**

A BIT is a simpler, more cache-friendly alternative to a segment tree for prefix sum queries and point updates. It uses a clever bit-manipulation trick (`i & (-i)`) to navigate the tree implicitly. It cannot do arbitrary range min/max queries as easily as a full segment tree.

**Lazy Propagation:**

For range updates (e.g., add 5 to all elements in `[l, r]`), naive update costs O(n). Lazy propagation defers updates: store a "pending" value on each node and push it down only when the node's children are actually queried, keeping range updates at O(log n).

## When to Use It

**LeetCode signal words:**

- "range sum query", "range minimum query", "range maximum"
- "mutable" array with both updates and range queries
- "count of elements smaller/larger than x" (with coordinate compression)
- "number of inversions"
- "dynamic range queries"

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Build | O(n) | O(n) | Fill all nodes bottom-up |
| Point update | O(log n) | O(1) | Update leaf; recompute ancestors |
| Range query | O(log n) | O(1) | Decompose range into O(log n) nodes |
| Range update (lazy) | O(log n) | O(1) | Tag node; push down lazily |
| BIT point update | O(log n) | O(1) | `i += i & (-i)` |
| BIT prefix query | O(log n) | O(1) | `i -= i & (-i)` |
| BIT range query | O(log n) | O(1) | `prefix(r) - prefix(l-1)` |

## Key Patterns / Variations

1. **Range Sum Query (dynamic)** — canonical use; supports `update(i, val)` and `query(l, r)` both in O(log n). BIT is sufficient and simpler here.

2. **Range Minimum / Maximum Query (RMQ)** — segment tree where each node stores min or max of its range. BIT cannot easily support this.

3. **Range Update + Range Query (Lazy Propagation)** — add a delta to a range and later query the sum/min of a range. Requires lazy tags propagated on demand.

4. **Count of Range / Order Statistics** — coordinate-compress the values, then use a segment tree to count how many elements fall in a value range. Used in Count of Smaller Numbers After Self.

5. **Coordinate Compression + Segment Tree** — when values are large but the number of distinct values is small, compress values to indices `[0, k)` before building the tree.

## Common Mistakes & Gotchas

- Allocating the backing array as `2n` instead of `4n` — for non-power-of-two sizes, children can exceed index `2n`, causing index out-of-bounds errors.
- Forgetting to push down lazy tags before recursing into children — results in stale aggregate values.
- Off-by-one errors in range boundaries — consistently use inclusive `[l, r]` or half-open `[l, r)` throughout and never mix them.
- BIT is 1-indexed by convention; queries on index 0 require an offset of `+1` throughout.
- Using a segment tree when a simple prefix sum array would suffice (no updates) — unnecessary complexity.
- In Python, recursive segment trees on large inputs (n ~ 10^5) may hit the recursion limit; use `sys.setrecursionlimit` or an iterative implementation.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 307 | Range Sum Query - Mutable | Medium | Point update + range sum | ☐ |
| 315 | Count of Smaller Numbers After Self | Hard | Coordinate compression + BIT/seg tree | ☐ |
| 1649 | Create Sorted Array through Instructions | Hard | BIT order statistics | ☐ |
| 729 | My Calendar I | Medium | Interval insertion / segment tree | ☐ |
| 218 | The Skyline Problem | Hard | Segment tree / multiset | ☐ |

## Related Topics

- `arrays` — segment trees are built on top of arrays; prefix sum is the simpler static alternative
- `trees` — a segment tree is a complete binary tree; traversal patterns are identical
- `heaps` — both use array-backed binary trees with index arithmetic

## References

- [cp-algorithms: Segment Tree](https://cp-algorithms.com/data_structures/segment_tree.html)
- [cp-algorithms: Fenwick Tree](https://cp-algorithms.com/data_structures/fenwick.html)
- [NeetCode Advanced Data Structures](https://www.youtube.com/watch?v=rYBtViWXYeI)
- [USACO Guide: Segment Tree](https://usaco.guide/gold/segtree)
