# Dynamic Programming (DP)

## What Is It?
Dynamic Programming solves problems by breaking them into **overlapping subproblems** and storing the results so each subproblem is solved only once. It applies when a problem has:
1. **Optimal substructure** — an optimal solution can be built from optimal solutions to subproblems.
2. **Overlapping subproblems** — the same subproblems recur many times (distinguishes DP from divide-and-conquer).

There are two equivalent formulations:
- **Top-down (memoization)** — write the natural recursion; cache results in a hash map or array.
- **Bottom-up (tabulation)** — fill a table iteratively from base cases up to the answer; often more space-efficient.

**The key insight in every DP problem is defining the state**: what information do you need to characterize a subproblem uniquely?

## When to Use It
Use DP when the problem asks for:
- **Count** the number of ways to do something
- **Maximum / minimum** value achievable under some constraints
- **Is it possible** (boolean reachability)
- **Optimal sequence** (LCS, LIS, edit distance)
- Problems on sequences, grids, subsets, or intervals where choices at each step affect future choices

**LeetCode signal words:**
- "number of ways" / "how many"
- "minimum cost / steps / coins"
- "maximum profit / sum / length"
- "can you reach" / "is it possible"
- "longest subsequence / substring"
- "partition" / "subset sum"
- "edit distance" / "decode"
- "burst" / "palindrome" (interval DP)

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| 1D DP (linear) | O(N) | O(N) → O(1) | Often reducible to O(1) with rolling vars |
| 2D DP (grid N×M) | O(N·M) | O(N·M) → O(min(N,M)) | Row-by-row reduction common |
| Knapsack (0/1, capacity W) | O(N·W) | O(W) | Iterate capacity backwards for 0/1 |
| LCS (len m, len n) | O(m·n) | O(min(m,n)) | Rolling array optimization |
| LIS (length N) | O(N²) / O(N log N) | O(N) | Patience sorting gives N log N |
| Interval DP (length N) | O(N³) | O(N²) | Iterate by subproblem length |
| DP on subsets (N items) | O(2^N · N) | O(2^N) | Bitmask DP |

## Key Patterns / Variations
1. **1D DP (linear sequence)** — State is a single index `i`; `dp[i]` depends on a constant number of prior states. Examples: Fibonacci, Climbing Stairs, House Robber. Often reducible to two variables.
2. **2D DP (grid)** — State is `(row, col)`; transitions come from adjacent cells. Examples: Unique Paths, Minimum Path Sum. Often reducible to a 1D rolling array.
3. **Knapsack (0/1 and Unbounded)** — State is `(item_index, remaining_capacity)`. 0/1: each item used at most once (iterate capacity *backwards*). Unbounded: items reusable (iterate capacity *forwards*). Examples: Coin Change, Partition Equal Subset Sum.
4. **LCS / LIS (subsequence DP)** — LCS state: `dp[i][j]` = LCS of `s1[:i]` and `s2[:j]`. LIS state: `dp[i]` = length of LIS ending at index `i`; O(N log N) via patience sort.
5. **Interval DP** — State is `(l, r)` representing a subarray/substring. Iterate by *length* of interval. Examples: Palindromic Substrings, Burst Balloons, Matrix Chain Multiplication.
6. **DP on Strings** — State often `(i, j)` for two string positions. Examples: Edit Distance (insert/delete/replace transitions), Interleaving Strings, Distinct Subsequences.

## Common Mistakes & Gotchas
- **Wrong state definition** — the most common source of bugs; if your recurrence doesn't feel clean, reconsider what the state should encode.
- **Wrong base cases** — off-by-one in array sizing (`dp` of length `n` vs `n+1`) or forgetting to initialize boundary rows/columns for 2D DP.
- **0/1 knapsack iterating forwards** — must iterate capacity *backwards* (or use a copy) to prevent using the same item twice.
- **Unbounded knapsack iterating backwards** — must iterate capacity *forwards* to allow reuse.
- **Memoization key collisions** — when caching with tuples, make sure all varying state is included in the key.
- **Integer overflow** — Python handles big integers natively, but watch for it in other languages; mod `10^9+7` when asked for count modulo a prime.
- **Confusing "at index i" vs "of length i"** — be consistent; `dp[i]` means the answer for the first `i` elements (length) or for the element at index `i`? Pick one and stick to it.
- **Not considering all transitions** — draw the recurrence tree; ensure every valid previous state feeds into the current state.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 70 | Climbing Stairs | Easy | 1D DP | ✅ |
| 198 | House Robber | Medium | 1D DP | ✅ |
| 213 | House Robber II | Medium | 1D DP (circular) | ✅ |
| 5 | Longest Palindromic Substring | Medium | Interval DP / Expand | ✅ |
| 647 | Palindromic Substrings | Medium | Interval DP / Expand | ✅ |
| 91 | Decode Ways | Medium | 1D DP | ✅ |
| 322 | Coin Change | Medium | Knapsack (Unbounded) | ✅ |
| 152 | Maximum Product Subarray | Medium | 1D DP (track min+max) | ✅ |
| 139 | Word Break | Medium | 1D DP | ✅ |
| 300 | Longest Increasing Subsequence | Medium | LIS | ✅ |
| 62 | Unique Paths | Medium | 2D DP (Grid) | ✅ |
| 55 | Jump Game | Medium | 1D DP / Greedy | ✅ |
| 416 | Partition Equal Subset Sum | Medium | Knapsack (0/1) | ✅ |
| 494 | Target Sum | Medium | Knapsack / DFS + Memo | ✅ |
| 72 | Edit Distance | Hard | DP on Strings | ✅ |
| 115 | Distinct Subsequences | Hard | DP on Strings | ✅ |
| 1143 | Longest Common Subsequence | Medium | LCS | ✅ |
| 312 | Burst Balloons | Hard | Interval DP | ✅ |

## Related Topics
- **Greedy** — when greedy choice property holds, DP reduces to greedy; always verify greedy is correct
- **Recursion / Backtracking** — top-down DP is memoized recursion; backtracking explores without caching
- **Graphs** — DP on DAGs; shortest/longest path on DAG is DP
- **Trees** — tree DP (rerooting, subtree states)
- **Bit Manipulation** — bitmask DP for small N (≤ 20) subset problems

## References
- [CLRS Chapter 15 — Dynamic Programming](https://mitpress.mit.edu/9780262046305/)
- [LeetCode Explore: Dynamic Programming](https://leetcode.com/explore/learn/card/dynamic-programming/)
- [Tushar Roy DP Playlist](https://www.youtube.com/playlist?list=PLrmLmBdmIlpsHaNTPP_jHHDx_os9ItYXr)
- [Atcoder DP Contest](https://atcoder.jp/contests/dp) — 26 classic DP problems
