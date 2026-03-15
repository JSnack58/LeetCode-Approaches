# Sorting

## What Is It?
Sorting algorithms reorder elements of a collection according to a comparison criterion. Understanding sorting is foundational — many problems reduce to "sort first, then apply a simpler algorithm." The choice of sorting algorithm depends on data size, data distribution, stability requirements, and space constraints.

## When to Use It
- The problem involves finding pairs, triplets, or groups with a target sum/difference (sort + two pointers)
- You need to process intervals or ranges in order (sort by start or end)
- The problem asks for a custom ordering (e.g., largest number formed by digits)
- You need the k-th largest/smallest element
- Data has a bounded range and counting sort / radix sort would be O(n)

**LeetCode signal words:**
- "sort", "arrange", "order", "rank"
- "meeting rooms", "intervals", "overlapping"
- "kth largest / smallest"
- "two sum" variants (sort + two pointers)
- "custom comparison" or "lexicographic order"
- "minimum number of swaps to sort"

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Merge Sort | O(n log n) | O(n) | Stable; best general-purpose |
| Quick Sort | O(n log n) avg, O(n²) worst | O(log n) stack | In-place; not stable; fast in practice |
| Heap Sort | O(n log n) | O(1) | Not stable; good when space is tight |
| Counting Sort | O(n + k) | O(k) | k = value range; only for integers |
| Radix Sort | O(nk) | O(n + k) | k = number of digits |
| Bucket Sort | O(n + k) avg | O(n + k) | Good for uniformly distributed data |
| Python `sort()` / `sorted()` | O(n log n) | O(n) | Timsort — stable, highly optimised |
| Partial Sort (heapq.nlargest) | O(n log k) | O(k) | Find top-k without full sort |

## Key Patterns / Variations

1. **Merge Sort** — Recursively split in half, sort each half, merge. Stable and predictable O(n log n). Foundation for counting inversions.
2. **Quick Sort** — Pick pivot, partition, recurse. Average O(n log n); use random pivot to avoid O(n²) on sorted input.
3. **Heap Sort** — Build a max-heap in-place, repeatedly extract max. O(n log n) with O(1) extra space.
4. **Counting Sort** — Allocate frequency array of size k; prefix-sum to place elements. Only works for small integer ranges.
5. **Custom Comparator Sort** — Use `functools.cmp_to_key` to define arbitrary total orders (e.g., Largest Number #179).
6. **Sort + Two Pointers** — Sort array, then use left/right pointers to find pairs/triplets in O(n) per pass.
7. **Partial Sort / Top-K via Heap** — `heapq.nsmallest(k, arr)` or maintain a size-k heap for O(n log k).
8. **Bucket Sort for Range Problems** — When values lie in [0, 1) or a bounded integer range, distribute into buckets and sort within buckets.

## Common Mistakes & Gotchas

- Forgetting that Python's `sort` is **stable** but not all sort algorithms are — stability matters when sorting by multiple keys.
- Quick sort worst case O(n²) on already-sorted input with a fixed pivot — always randomise the pivot.
- Counting sort assumes **non-negative integers** within a known range; negative values require an offset.
- `cmp_to_key` comparators must be **transitive** — an inconsistent comparator can produce wrong results silently.
- Modifying a list while iterating over it during a custom sort causes undefined behaviour.
- Heap sort is not cache-friendly — in practice it is slower than merge sort or quick sort despite the same asymptotic complexity.
- Off-by-one in merge: when merging two halves, use `mid + 1` as the start of the right half.
- `sorted()` returns a **new list**; `.sort()` mutates in-place and returns `None`.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 75 | Sort Colors | Medium | Three-way partition (Dutch National Flag) | ☐ |
| 56 | Merge Intervals | Medium | Sort by start + linear merge | ☐ |
| 148 | Sort List | Medium | Merge sort on linked list | ☐ |
| 179 | Largest Number | Medium | Custom comparator sort | ☐ |
| 252 | Meeting Rooms | Easy | Sort by start, check overlap | ☐ |
| 253 | Meeting Rooms II | Medium | Sort + min-heap (or sweep line) | ☐ |
| 215 | Kth Largest Element in an Array | Medium | Quickselect or heap | ☐ |

## Related Topics
- **Divide and Conquer** — Merge sort and quick sort are canonical D&C algorithms
- **Two Pointers** — Many problems use sort as a preprocessing step before two-pointer scan
- **Heap / Priority Queue** — Partial sort, top-k problems
- **Intervals** — Almost all interval problems begin with a sort step
- **Greedy** — Many greedy proofs rely on exchange arguments that implicitly sort

## References
- CLRS Chapter 2 (Insertion Sort), Chapter 6 (Heap Sort), Chapter 7 (Quick Sort), Chapter 8 (Linear Sorts)
- Python `functools.cmp_to_key` docs: https://docs.python.org/3/library/functools.html#functools.cmp_to_key
- Tim Peters' Timsort description: https://bugs.python.org/file4451/timsort.txt
