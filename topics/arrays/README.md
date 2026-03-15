# Arrays

## What Is It?
An array is a contiguous block of memory where elements are stored sequentially. Because elements occupy adjacent memory addresses, the CPU can compute the address of any element in O(1) time using the formula `base_address + index * element_size`. This makes random access extremely fast. In Python, the built-in `list` is a dynamic array: it allocates a backing buffer of some capacity, and when that buffer fills up it allocates a new buffer roughly twice the size and copies all elements over. This doubling strategy makes appending amortized O(1) even though individual appends occasionally trigger an O(n) copy.

Dynamic arrays trade off some memory (the unused capacity in the buffer) for fast appends. Insertion or deletion in the middle of the array is O(n) because all subsequent elements must be shifted. Searching without a sorted guarantee is O(n) linear scan; with a sorted array, binary search brings this down to O(log n).

## When to Use It
**LeetCode signal words:**
- "contiguous subarray" or "subarray with maximum/minimum sum"
- "index" or "in-place"
- "rotate array" or "circular"
- "sorted array" or "binary search"
- "prefix sum" or "running total"
- "product of array except self"
- "buy and sell" (price array indexed by day)
- "find duplicate" or "contains duplicate"
- "merge intervals" or "overlapping intervals"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Access by index | O(1) | O(1) | Direct address calculation |
| Search (unsorted) | O(n) | O(1) | Linear scan |
| Search (sorted) | O(log n) | O(1) | Binary search |
| Insert at end | O(1) amortized | O(1) | Occasional O(n) resize |
| Insert at middle/front | O(n) | O(1) | Must shift elements right |
| Delete at end | O(1) | O(1) | Just decrement length |
| Delete at middle/front | O(n) | O(1) | Must shift elements left |
| Build prefix sum array | O(n) | O(n) | One pass |

## Key Patterns / Variations
1. **Prefix Sum** — Precompute a running total so that any subarray sum `[i, j]` can be answered in O(1) as `prefix[j+1] - prefix[i]`. Essential for range-sum queries and "subarray sum equals k" problems.
2. **Kadane's Algorithm (Max Subarray)** — Maintain `current_sum` and `best_sum` in a single pass. At each index, decide whether to extend the current subarray or start fresh: `current_sum = max(num, current_sum + num)`. O(n) time, O(1) space.
3. **Index Tricks / Two Pointers** — Use two indices (left/right, slow/fast) moving through the array to avoid O(n²) nested loops. Common for removing duplicates in-place, partitioning, or finding pairs that sum to a target.
4. **Sorting-Based** — Sort first to turn an O(n²) search into an O(n log n) problem. Group Anagrams, 3Sum, and interval merging all benefit from this approach.
5. **Sliding Window** — Maintain a window `[left, right]` expanding right and contracting left to track a subarray satisfying some constraint. O(n) for problems like maximum sum subarray of fixed size or longest subarray without repeating elements.
6. **Binary Search on Answer** — When searching a rotated or sorted array, use the invariant that at least one half is always sorted to decide which side to recurse into.

## Common Mistakes & Gotchas
- **Off-by-one in prefix sums**: a prefix array of length n+1 (with `prefix[0] = 0`) avoids index gymnastics; forgetting this leads to subtle index bugs.
- **Mutating the input while iterating**: removing or inserting elements while looping causes skipped or double-visited indices.
- **Integer overflow in product problems**: Python ints are arbitrary precision, but in other languages multiplying large arrays causes overflow; keep that in mind when translating solutions.
- **Rotated array edge cases**: when left == mid or right == mid the usual sorted-half logic breaks; test single-element and two-element arrays.
- **Empty array / single element**: Kadane's algorithm, sliding window, and binary search all need explicit guards for empty input.
- **Modifying a list during `for x in lst` iteration**: always iterate over a copy or use index-based loops when mutating.
- **Forgetting that Python slicing is O(k)**: `arr[i:j]` copies k elements; using it inside a loop turns O(n) into O(n²).

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 1 | Two Sum | Easy | Hash Map / Index Trick | ☐ |
| 121 | Best Time to Buy and Sell Stock | Easy | Kadane's variant / One Pass | ☐ |
| 217 | Contains Duplicate | Easy | Hash Set / Sorting | ☐ |
| 238 | Product of Array Except Self | Medium | Prefix + Suffix Product | ☐ |
| 53 | Maximum Subarray | Medium | Kadane's Algorithm | ☐ |
| 152 | Maximum Product Subarray | Medium | Kadane's variant (track min too) | ☐ |
| 153 | Find Minimum in Rotated Sorted Array | Medium | Binary Search | ☐ |
| 33 | Search in Rotated Sorted Array | Medium | Binary Search | ☐ |
| 11 | Container With Most Water | Medium | Two Pointers | ☐ |
| 15 | 3Sum | Medium | Sorting + Two Pointers | ☐ |
| 56 | Merge Intervals | Medium | Sorting + Greedy | ☐ |
| 57 | Insert Interval | Medium | Linear Scan + Merge | ☐ |

## Related Topics
- ../strings/README.md
- ../hash_maps_sets/README.md
- ../linked_lists/README.md

## References
- NeetCode Arrays & Hashing playlist: https://neetcode.io/roadmap
- LeetCode Arrays explore card: https://leetcode.com/explore/learn/card/array-and-string/
- Python list internals (CPython source): https://github.com/python/cpython/blob/main/Objects/listobject.c
- Wikipedia — Dynamic array: https://en.wikipedia.org/wiki/Dynamic_array
