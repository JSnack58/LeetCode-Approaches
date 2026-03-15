# Hash Maps & Sets

## What Is It?
A hash map (also called a hash table or dictionary) maps keys to values using a **hash function** that converts a key into a bucket index. In the ideal case each key lands in its own bucket, giving O(1) average-time insert, lookup, and delete. In practice, two keys can hash to the same bucket — a **collision**. Python's `dict` resolves collisions with **open addressing** (probing for the next free slot), while many textbook implementations use **separate chaining** (each bucket holds a linked list of entries). The load factor (ratio of entries to buckets) governs performance: Python resizes the table when the load factor exceeds about 2/3, keeping operations amortized O(1). Worst-case is O(n) if all keys collide (e.g., a crafted adversarial input), but this is rare in practice.

A **set** is a hash map without values — it stores only keys. Python's `set` shares the same underlying hash table implementation as `dict`. Both `dict` and `set` require keys to be **hashable** (immutable): `int`, `str`, `tuple` of hashables are fine; `list` and `dict` are not. Lookups in Python `dict`/`set` are O(1) average, making them the go-to structure whenever you need fast "have I seen this before?" checks, frequency counting, or grouping.

## When to Use It
**LeetCode signal words:**
- "two sum" or "find a pair that sums to target"
- "contains duplicate" or "find duplicates"
- "group anagrams" or "group by some key"
- "top K frequent" elements or words
- "first unique" character or element
- "valid sudoku" (row/col/box uniqueness)
- "longest consecutive sequence" (no sorting allowed)
- "subarray sum equals k" (prefix sum + hash map)
- "encode / decode" or "word pattern"
- "intersection" or "union" of two arrays/sets

## Core Operations & Complexity
| Operation | Average Time | Worst Time | Space | Notes |
|-----------|-------------|------------|-------|-------|
| Insert `d[k] = v` | O(1) | O(n) | O(1) | Worst case: all collisions |
| Lookup `d[k]` | O(1) | O(n) | O(1) | |
| Delete `del d[k]` | O(1) | O(n) | O(1) | |
| Membership `k in d` | O(1) | O(n) | O(1) | |
| Iterate over keys | O(n) | O(n) | O(1) | |
| Set union `a | b` | O(len(a)+len(b)) | — | O(n) | |
| Set intersection `a & b` | O(min(len(a),len(b))) | — | O(n) | |

## Key Patterns / Variations
1. **Frequency Count** — Build a `Counter` or `defaultdict(int)` in one pass to count occurrences. Use it for anagram detection (compare two counters), Top K Frequent (heap on counter values), and character-window problems.
2. **Two-Pass Hash Map** — First pass populates the map; second pass queries it. Classic in Two Sum: first pass stores `{value: index}`, second pass checks `target - num` for each element (or do both in one pass).
3. **Group By Key** — Map a canonical form of each element to a list of originals. For Group Anagrams the key is `tuple(sorted(word))`; for anagram detection by frequency the key is a length-26 tuple. O(n · k) where k is key-computation cost.
4. **Existence Check with Set** — Convert one collection to a set, then iterate the other checking membership. Used in Longest Consecutive Sequence: put all numbers in a set, then for each number that has no left neighbor (`n-1 not in s`) walk right counting the streak. O(n) total.
5. **Prefix Sum + Hash Map** — Store the count (or index) of each prefix sum seen so far. At each position check whether `prefix - target` exists in the map. Turns "subarray sum equals k" from O(n²) to O(n).
6. **Inverse Index** — Map values back to their positions/indices. Useful for "find the element that appears only once" or reconstructing original positions.

## Common Mistakes & Gotchas
- **Unhashable keys**: using a `list` as a dict key raises `TypeError`; convert to `tuple` first.
- **Missing key vs. zero value**: `d[k]` raises `KeyError` if k is absent; use `d.get(k, default)` or `defaultdict` to avoid crashes.
- **Modifying a dict while iterating**: raises `RuntimeError`; iterate over `list(d.keys())` or collect changes and apply after the loop.
- **Hash collisions in worst case**: if you need guaranteed O(1) and the key space is adversarial, consider a different structure.
- **`Counter` subtraction quirks**: `Counter` subtraction drops zero and negative counts; use `collections.Counter` arithmetic carefully.
- **Ordered vs. unordered**: Python `dict` preserves insertion order (CPython 3.7+), but relying on this is fragile; use `collections.OrderedDict` if order is semantically meaningful.
- **Set vs. frozenset**: `set` is mutable and unhashable; `frozenset` is immutable and can be used as a dict key or set element.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 1 | Two Sum | Easy | Two-Pass / One-Pass Hash Map | ☐ |
| 217 | Contains Duplicate | Easy | Existence Check with Set | ☐ |
| 49 | Group Anagrams | Medium | Group By Sorted Key | ☐ |
| 347 | Top K Frequent Elements | Medium | Frequency Count + Heap/Bucket Sort | ☐ |
| 36 | Valid Sudoku | Medium | Existence Check — row/col/box sets | ☐ |
| 128 | Longest Consecutive Sequence | Medium | Existence Check with Set | ☐ |
| 271 | Encode and Decode Strings | Medium | Length-Prefix Scheme | ☐ |
| 560 | Subarray Sum Equals K | Medium | Prefix Sum + Hash Map | ☐ |
| 383 | Ransom Note | Easy | Frequency Count | ☐ |

## Related Topics
- ../arrays/README.md
- ../strings/README.md
- ../linked_lists/README.md

## References
- NeetCode Arrays & Hashing playlist: https://neetcode.io/roadmap
- Python dict implementation notes: https://docs.python.org/3/glossary.html#term-dictionary
- Python collections.Counter docs: https://docs.python.org/3/library/collections.html#collections.Counter
- Wikipedia — Hash table: https://en.wikipedia.org/wiki/Hash_table
- CPython dict source: https://github.com/python/cpython/blob/main/Objects/dictobject.c
