# Heaps

## What Is It?
A heap is a **complete binary tree** stored implicitly in an array that satisfies the **heap property**: in a **min-heap**, every parent is less than or equal to its children, so the minimum element is always at the root. In a **max-heap**, every parent is greater than or equal to its children, keeping the maximum at the root. Because the tree is always complete, a node at index `i` has its left child at `2*i+1`, right child at `2*i+2`, and parent at `(i-1)//2` — no pointers needed. This makes heaps extremely cache-friendly and simple to implement.

Python's `heapq` module provides a **min-heap** only. To simulate a max-heap, negate all values before inserting and negate again when popping (`heapq.heappush(h, -val)` / `-heapq.heappop(h)`). Heaps are the foundation of **priority queues**, which are used wherever you need to repeatedly extract the highest (or lowest) priority item: Dijkstra's shortest path, A* search, event-driven simulation, and the classic "top K elements" interview pattern. `heapq.heapify` converts an existing list to a heap in O(n) time — faster than inserting elements one by one (O(n log n)).

## When to Use It
**LeetCode signal words:**
- "top K" / "K largest" / "K smallest" / "K most frequent"
- "K closest points"
- "merge K sorted lists / arrays"
- "median of a data stream"
- "find the running median"
- "task scheduler" / "least recently used"
- "Dijkstra" / "shortest path with weights"
- "always need the minimum (or maximum) quickly"
- "priority queue"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| push (heappush) | O(log n) | O(1) | Sift up from last position |
| pop min (heappop) | O(log n) | O(1) | Swap root with last, sift down |
| peek min | O(1) | O(1) | heap[0] — do NOT pop |
| heapify | O(n) | O(1) | Build heap from unsorted list in-place |
| heappushpop | O(log n) | O(1) | Push then pop — more efficient than two calls |
| nlargest(k, iterable) | O(n log k) | O(k) | heapq.nlargest |
| nsmallest(k, iterable) | O(n log k) | O(k) | heapq.nsmallest |

## Key Patterns / Variations
1. **Top K Elements** — push every element; if heap size exceeds K, pop the minimum (for K largest, use a min-heap of size K). Final heap contains the K largest. O(n log k) time, O(k) space — better than full sort when k << n.
2. **K-way Merge** — seed a min-heap with the first element from each of the K sorted lists (storing value, list index, element index). Repeatedly pop the minimum and push the next element from the same list. O(n log k) where n = total elements.
3. **Median of Data Stream (Two Heaps)** — maintain a max-heap for the lower half and a min-heap for the upper half, keeping them balanced in size (differ by at most 1). The median is the top of one or the average of both tops. Each insert is O(log n).
4. **Dijkstra's Shortest Path** — use a min-heap of (distance, node) pairs. Always expand the unvisited node with the smallest known distance. O((V + E) log V).

## Common Mistakes & Gotchas
- Forgetting to negate values for a max-heap with `heapq` — `heapq` is always a min-heap.
- Calling `heap[0]` on an empty list causes an IndexError — always check `if heap` first.
- Not realizing `heapq.heappop` modifies the list in-place and is not a method on a heap object.
- In the two-heaps median pattern, getting the rebalancing logic wrong — always rebalance after every push.
- Using a heap when a sorted list or `collections.Counter.most_common()` would be simpler (e.g., for a one-time top-K query on a small dataset).
- Tuple comparison in Python heaps: `(priority, item)` works fine until two priorities are equal and `item` is not comparable. Use a tie-breaking counter: `(priority, counter, item)`.
- Heap size is not updated automatically — if you mark elements as "deleted" lazily, you must skip stale entries when popping.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 215 | Kth Largest Element in an Array | Medium | Top K / Min-Heap of size K | |
| 973 | K Closest Points to Origin | Medium | Top K | |
| 347 | Top K Frequent Elements | Medium | Top K / Bucket Sort | |
| 621 | Task Scheduler | Medium | Greedy + Max-Heap | |
| 355 | Design Twitter | Medium | K-way Merge | |
| 295 | Find Median from Data Stream | Hard | Two Heaps | |
| 23 | Merge K Sorted Lists | Hard | K-way Merge | |

## Related Topics
- [Trees](../trees/README.md) — a heap is a complete binary tree stored in an array
- [Queues](../queues/README.md) — heaps implement priority queues

## References
- NeetCode 150 — Heap / Priority Queue section (neetcode.io/practice)
- Blind 75 problem list
- Python docs: heapq — docs.python.org/3/library/heapq.html
- "Introduction to Algorithms" (CLRS), Chapter 6 (Heapsort) and Chapter 23 (Dijkstra)
- "Cracking the Coding Interview" by Gayle Laakmann McDowell, Chapter 10 (Sorting and Searching)
