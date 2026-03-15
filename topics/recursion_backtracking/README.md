# Recursion & Backtracking

## What Is It?
**Recursion** is the technique of solving a problem by having a function call itself on a strictly smaller subproblem, until it reaches a base case. The call stack implicitly stores all intermediate state.

**Backtracking** is a refinement of recursion applied to combinatorial search: explore all possible choices, and whenever a choice leads to an invalid or suboptimal state, *undo* it (backtrack) and try the next option. Mentally, picture a **decision tree** where each node represents a partial solution and each edge represents one choice. Backtracking prunes branches that cannot lead to a valid result.

```
Decision tree mental model for Subsets of [1,2,3]:
                         []
              /                    \
           [1]                     []
          /    \                 /    \
       [1,2]  [1]            [2]      []
       /  \   /  \          /  \     /  \
   [1,2,3][1,2][1,3][1] [2,3][2] [3]  []
```

Each leaf is a complete subset.

## When to Use It
- You need to enumerate *all* possible arrangements, combinations, or subsets
- The problem involves making a sequence of decisions where each decision constrains later ones
- A solution can be built incrementally and invalid prefixes can be detected early (pruning)
- Problems involving "generate all …", "find all paths …", "count arrangements …"

**LeetCode signal words:**
- "all subsets", "power set"
- "all permutations"
- "all combinations that sum to"
- "generate all valid …" (parentheses, expressions)
- "word search", "path exists"
- "N-Queens", "place N …"
- "partition into palindromes"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Subsets / Power Set | O(2ⁿ · n) | O(n) recursion stack | 2ⁿ subsets, O(n) to copy each |
| Permutations | O(n! · n) | O(n) | n! permutations, O(n) to copy |
| Combinations (choose k from n) | O(C(n,k) · k) | O(k) | C(n,k) = n!/(k!(n-k)!) |
| Combination Sum (unbounded) | O(n^(T/min) · T/min) | O(T/min) | T = target, exponential in depth |
| N-Queens | O(n!) | O(n) | With column/diagonal pruning |
| Word Search | O(m·n·4^L) | O(L) | L = word length, 4 directions |

## Key Patterns / Variations
1. **Subsets / Power Set** — At each index, make a binary choice: include or exclude. Alternatively, iterate from a `start` index and add each element in turn. Handle duplicates by sorting and skipping equal siblings.
2. **Permutations** — Swap elements in-place (or use a `used[]` boolean array). At each level, try each unused element. Duplicates: sort and skip if `nums[i] == nums[i-1]` and `nums[i-1]` was not used in this call.
3. **Combinations** — Like Subsets but stop recursing when the current path reaches size k. Pass a `start` index to avoid re-using earlier elements.
4. **N-Queens / Constraint Satisfaction** — Prune with O(1) column and diagonal lookup sets. Place one queen per row; check constraints before recursing to the next row.
5. **Palindrome Partitioning** — At each position, try all substrings starting here; recurse only if the substring is a palindrome. Optionally precompute a 2D palindrome table.
6. **Word Search (Grid Backtracking)** — DFS on a 2D grid; mark cells visited before recursing and unmark (restore) on backtrack.

## Common Mistakes & Gotchas
- Forgetting to undo the choice before returning (the "undo" is what makes it backtracking, not just DFS)
- Appending a *reference* to the current path instead of a *copy* — all results end up pointing to the same list
- Not skipping duplicates in problems like Subsets II or Permutations II — produces duplicate results
- The `start` index trick: for combinations/subsets, always pass `start = i + 1` to avoid reuse; for combination sum with repetition allowed, pass `start = i`
- Stack overflow on very deep recursion in Python — may need `sys.setrecursionlimit` or an iterative approach
- In Word Search: forgetting to restore the visited cell to its original character after backtracking

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 78 | Subsets | Medium | Subsets / Power Set | ☐ |
| 90 | Subsets II | Medium | Subsets with duplicates | ☐ |
| 46 | Permutations | Medium | Permutations | ☐ |
| 47 | Permutations II | Medium | Permutations with duplicates | ☐ |
| 39 | Combination Sum | Medium | Combinations (reuse allowed) | ☐ |
| 40 | Combination Sum II | Medium | Combinations (no reuse, duplicates) | ☐ |
| 79 | Word Search | Medium | Grid Backtracking | ☐ |
| 51 | N-Queens | Hard | Constraint Satisfaction | ☐ |
| 131 | Palindrome Partitioning | Medium | Palindrome Partitioning | ☐ |
| 17 | Letter Combinations of a Phone Number | Medium | Combinations / mapping | ☐ |

## Related Topics
- Dynamic Programming (many backtracking problems have DP equivalents when only a count is needed)
- Depth-First Search (backtracking on graphs/trees is DFS with undo)
- Pruning / Branch and Bound (advanced optimisation of backtracking)
- Memoisation (cache overlapping subproblems to turn exponential backtracking into polynomial DP)

## References
- [LeetCode Explore — Recursion I & II](https://leetcode.com/explore/learn/card/recursion-i/)
- *The Algorithm Design Manual* (Skiena) § 7 — Combinatorial Search and Heuristic Methods
- [NeetCode Backtracking playlist](https://neetcode.io/roadmap)
- [labuladong Backtracking framework](https://labuladong.gitbook.io/algo-en/iii.-algorithmic-thinking/backtracking)
