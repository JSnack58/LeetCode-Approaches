# Binary Search

## What Is It?
Binary Search is a divide-and-conquer algorithm that locates a target in a **sorted** (or monotone) search space by repeatedly halving the remaining candidates. Each comparison eliminates half of the space, yielding O(log n) time regardless of input size.

The core invariant is: maintain a `lo` and `hi` such that the answer (if it exists) lies within `[lo, hi]`. At each step, inspect the midpoint `mid = lo + (hi - lo) // 2` (avoids integer overflow vs `(lo + hi) // 2`) and move one boundary toward mid.

Binary search also generalises beyond arrays: if you can define a monotone predicate `f(x)` such that `f` is False for all x below some threshold and True for all x above (or vice versa), you can binary search on the *answer space* directly — even when no array is given.

## When to Use It
- Input is sorted or can be treated as monotone
- You need to find a specific value, or the first/last position of a value
- Brute-force scan would be O(n) but the search space is huge (e.g., answer in [1, 10^9])
- The problem asks for the *minimum* value that satisfies a condition

**LeetCode signal words:**
- "sorted array", "sorted matrix"
- "find the position of", "search for target"
- "minimum / maximum … such that …"
- "rotated sorted array"
- "eat k bananas per hour", "ship packages within d days" (binary search on answer)
- "log n expected", "O(log n)"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Classic find (lo <= hi) | O(log n) | O(1) | Returns index or -1 |
| Left bound (first occurrence) | O(log n) | O(1) | `hi = mid - 1` when equal |
| Right bound (last occurrence) | O(log n) | O(1) | `lo = mid + 1` when equal |
| Binary search on answer | O(log(range) · f) | O(1) | f = cost of checking one candidate |
| Rotated array search | O(log n) | O(1) | Determine which half is sorted |

## Key Patterns / Variations
1. **Classic Search (lo ≤ hi)** — Terminates when `lo > hi`; returns `mid` when found or `-1`. Use when looking for an exact match.
2. **Left Bound (first occurrence)** — When `nums[mid] == target`, set `hi = mid - 1` and continue; `lo` converges to the leftmost index. Use for "first position ≥ target".
3. **Right Bound (last occurrence)** — When `nums[mid] == target`, set `lo = mid + 1` and continue; `hi` converges to the rightmost index.
4. **Binary Search on Answer** — Define a monotone feasibility predicate. Search the answer range `[lo, hi]` where lo/hi are the minimum/maximum possible answers. Use for Koko Eating Bananas, Ship Within D Days.
5. **Rotated Sorted Array** — At least one half of `[lo, mid]` or `[mid, hi]` is always sorted; use that fact to decide which half to discard.

## Common Mistakes & Gotchas
- Using `mid = (lo + hi) // 2` — safe in Python (arbitrary precision ints) but wrong in languages with fixed-width integers; prefer `lo + (hi - lo) // 2` as a habit
- Infinite loop when `lo < hi` and you forget to update `lo = mid + 1` (not `lo = mid`) — `mid` rounds down, so `lo = mid` can stall
- Off-by-one on boundary conditions: `lo <= hi` vs `lo < hi` depend on the template
- Choosing the wrong template for the problem (classic vs left-bound vs right-bound)
- Forgetting to check feasibility at the final value after the loop in "binary search on answer"
- In rotated array search: not handling the case where `nums[lo] == nums[mid]` (duplicates variant)

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 704 | Binary Search | Easy | Classic Search | ☐ |
| 74 | Search a 2D Matrix | Medium | Classic Search (flatten) | ☐ |
| 875 | Koko Eating Bananas | Medium | Binary Search on Answer | ☐ |
| 153 | Find Minimum in Rotated Sorted Array | Medium | Rotated Array | ☐ |
| 33 | Search in Rotated Sorted Array | Medium | Rotated Array | ☐ |
| 981 | Time Based Key-Value Store | Medium | Right Bound | ☐ |
| 162 | Find Peak Element | Medium | Classic / Converging | ☐ |
| 4 | Median of Two Sorted Arrays | Hard | Binary Search on Partition | ☐ |

## Related Topics
- Two Pointers (both use lo/hi indices; binary search is O(log n), two pointers is O(n))
- Divide and Conquer (binary search is the simplest D&C algorithm)
- Sorted Arrays / Sorting (binary search requires sorted input)
- Segment Trees / Fenwick Trees (for dynamic range queries where binary search is used internally)

## References
- [LeetCode Explore — Binary Search](https://leetcode.com/explore/learn/card/binary-search/)
- *Introduction to Algorithms* (CLRS) § 2.3 — Binary Search
- [labuladong Binary Search template](https://labuladong.gitbook.io/algo-en/iii.-algorithmic-thinking/binarysearch)
- [NeetCode Binary Search playlist](https://neetcode.io/roadmap)
