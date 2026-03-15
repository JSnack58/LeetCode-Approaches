# Sliding Window

## What Is It?
Sliding Window is a technique for processing contiguous subarrays or substrings by maintaining a window defined by a left and right pointer. The right pointer expands the window one element at a time; the left pointer contracts it when a constraint is violated. This avoids recomputing the window contents from scratch on every step, reducing many O(n²) brute-force solutions to O(n).

Two variants exist:
- **Fixed-size window** — the window always has exactly k elements; slide both pointers in lockstep.
- **Variable-size window** — expand right unconditionally, then shrink left until the window is valid again; track the best (min or max) valid window seen.

## When to Use It
- You need the longest/shortest subarray or substring satisfying some constraint
- You need to compute a running aggregate (sum, product, frequency) over a contiguous range
- The problem asks about subarrays of size k
- A brute-force O(n²) or O(n³) solution enumerates all subarrays

**LeetCode signal words:**
- "subarray", "substring", "contiguous"
- "maximum/minimum length", "longest", "shortest"
- "at most k distinct", "no repeating characters"
- "window of size k", "sliding window"
- "contains all characters of", "permutation of"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Fixed-size window | O(n) | O(1) or O(k) | Space O(k) if tracking a frequency map |
| Variable-size window | O(n) | O(alphabet) | Each element enters and leaves the window at most once |
| Window with frequency map | O(n) | O(alphabet) | HashMap tracks character counts |
| Minimum window (covers target) | O(n + m) | O(m) | m = size of target string/set |
| Sliding Window Maximum (deque) | O(n) | O(k) | Monotone deque keeps candidates |

## Key Patterns / Variations
1. **Fixed-Size Window** — Initialise the first window of size k, then slide: add `arr[r]`, remove `arr[r - k]`. Used for: max/min/average of subarray of size k, detecting anagrams.
2. **Variable-Size Window (shrink on violation)** — Expand `right` each step. While the window violates the constraint, shrink from `left`. Record `right - left + 1` (or `right - left`) as a candidate answer. Used for: Longest Substring Without Repeating Characters, Fruits Into Baskets.
3. **Window with Frequency Map** — Keep a `Counter` for the window contents. Track a `formed` count to know when the window satisfies the constraint without iterating the map. Used for: Permutation in String, Minimum Window Substring.
4. **Minimum Window** — Two-phase: expand until valid, contract as far as possible while still valid, record minimum, then expand again. Used for: #76 Minimum Window Substring.

## Common Mistakes & Gotchas
- Off-by-one: window size is `right - left + 1`, not `right - left`
- Forgetting to shrink `left` before checking the window length in variable-size problems
- Decrementing a character count to zero and not removing it from the map — leads to incorrect 'distinct character' counts
- Using a fixed-size template for a variable-size problem (or vice versa)
- Not resetting window state (e.g., frequency map) when re-reading examples
- Sliding Window Maximum: forgetting to pop indices from the front of the deque that are outside the window

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 121 | Best Time to Buy and Sell Stock | Easy | Variable window / running min | ☐ |
| 3 | Longest Substring Without Repeating Characters | Medium | Variable-size window | ☐ |
| 424 | Longest Repeating Character Replacement | Medium | Variable-size + frequency map | ☐ |
| 567 | Permutation in String | Medium | Fixed-size + frequency map | ☐ |
| 76 | Minimum Window Substring | Hard | Minimum window | ☐ |
| 239 | Sliding Window Maximum | Hard | Fixed-size + monotone deque | ☐ |
| 904 | Fruit Into Baskets | Medium | Variable-size, at most 2 distinct | ☐ |

## Related Topics
- Two Pointers (sliding window is a specialised two-pointer technique)
- Hash Map / Counter (frequency tracking inside the window)
- Monotone Deque (for maximum/minimum queries over a window)
- Prefix Sums (alternative for static range-sum queries)

## References
- [LeetCode Explore — Sliding Window](https://leetcode.com/explore/)
- *Grokking the Coding Interview* — Sliding Window pattern
- [NeetCode Sliding Window playlist](https://neetcode.io/roadmap)
