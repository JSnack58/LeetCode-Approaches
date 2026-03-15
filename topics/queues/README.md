# Queues

## What Is It?
A queue is a linear data structure that follows the **First In, First Out (FIFO)** principle — the element added earliest is the first one removed. Picture a checkout line at a grocery store: customers join at the back and are served from the front. Queues appear throughout systems programming (job schedulers, print queues, network packet buffers) and are the natural data structure behind **Breadth-First Search (BFS)**, because BFS must process nodes level by level in the order they were discovered.

In Python, `collections.deque` (double-ended queue) is the standard choice. Unlike a `list`, a `deque` provides O(1) appends and pops from **both** ends, making it ideal not only for plain FIFO queues but also for the **monotonic deque** pattern used in sliding-window problems. A circular buffer is another classic queue implementation — it uses a fixed-size array with head and tail pointers that wrap around, giving O(1) operations with no dynamic allocation.

## When to Use It
**LeetCode signal words:**
- "level by level" / "level order traversal"
- "BFS" / "shortest path in unweighted graph"
- "sliding window maximum / minimum"
- "first in, first out" / "order preserved"
- "design a hit counter / rate limiter"
- "task scheduling" / "round robin"
- "recent calls" / "time window"
- "rotten oranges" / "walls and gates" (multi-source BFS)

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| enqueue (append right) | O(1) | O(1) | deque.append() |
| dequeue (pop left)     | O(1) | O(1) | deque.popleft() |
| peek front             | O(1) | O(1) | deque[0] |
| peek rear              | O(1) | O(1) | deque[-1] |
| is_empty               | O(1) | O(1) | len(dq) == 0 |
| size                   | O(1) | O(1) | len(dq) |
| appendleft / pop right | O(1) | O(1) | deque as double-ended |

## Key Patterns / Variations
1. **BFS Traversal** — seed the queue with a starting node, then repeatedly dequeue a node, process it, and enqueue its unvisited neighbors. Guarantees shortest path in unweighted graphs. Each node enters and leaves the queue exactly once → O(V + E).
2. **Sliding Window Maximum (Monotonic Deque)** — maintain a deque of indices in decreasing order of their values. When the window slides, remove indices that fall outside the window from the front; remove smaller elements from the back before inserting a new index. Front always holds the maximum. O(n) total.
3. **Level-order Tree Traversal** — standard BFS on a binary tree. Track level boundaries either by enqueueing a sentinel `None` or by processing exactly `len(queue)` nodes per iteration.
4. **Task Scheduling** — use a queue (sometimes combined with a heap) to simulate CPU scheduling, cooldown periods, or round-robin assignment.

## Common Mistakes & Gotchas
- Using `list.pop(0)` instead of `deque.popleft()` — the former is O(n) and will TLE on large inputs.
- Forgetting to check `is_empty` before peeking or dequeuing.
- In BFS, forgetting to mark a node as visited **before** enqueueing it (not after dequeuing) — leads to duplicate entries and infinite loops.
- Confusing the front and rear of the deque; `deque[0]` is the front (oldest), `deque[-1]` is the rear (newest).
- In monotonic deque problems, mixing up whether to use a max-deque or min-deque, and forgetting to remove out-of-window indices from the front.
- Off-by-one in circular queue implementations when distinguishing "full" from "empty" — the classic fix is to leave one slot empty or store a separate `size` counter.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 933 | Number of Recent Calls | Easy | FIFO / Time Window | |
| 622 | Design Circular Queue | Medium | Circular Buffer | |
| 239 | Sliding Window Maximum | Hard | Monotonic Deque | |
| 621 | Task Scheduler | Medium | Greedy / Queue Simulation | |
| 362 | Design Hit Counter | Medium | Sliding Window / Deque | |
| 102 | Binary Tree Level Order Traversal | Medium | BFS / Level-order | |
| 994 | Rotting Oranges | Medium | Multi-source BFS | |
| 286 | Walls and Gates | Medium | Multi-source BFS | |

## Related Topics
- [Stacks](../stacks/README.md)
- [Trees](../trees/README.md)
- [Heaps](../heaps/README.md)

## References
- NeetCode 150 — Sliding Window and BFS sections (neetcode.io/practice)
- Python docs: collections.deque — docs.python.org/3/library/collections.html#collections.deque
- "Introduction to Algorithms" (CLRS), Section 10.1 (queues) and Chapter 22 (BFS)
- "Cracking the Coding Interview" by Gayle Laakmann McDowell, Chapter 3
