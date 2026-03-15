# Monotonic Stack

## What Is It?
A monotonic stack is a stack that maintains its elements in either strictly increasing or strictly decreasing order from bottom to top. Whenever a new element would violate the monotone property, elements are **popped** from the stack until the property is restored, then the new element is pushed.

The key insight is that each element is pushed at most once and popped at most once, giving **O(n) overall time** even though there is a nested loop in the implementation.

Two variants:
- **Monotonically increasing stack** (bottom → top: small → large): pop when new element is **smaller** than top → useful for finding the **next smaller element**
- **Monotonically decreasing stack** (bottom → top: large → small): pop when new element is **larger** than top → useful for finding the **next greater element**

## When to Use It
- You need the **next/previous greater or smaller element** for each position
- The problem involves "spans" or ranges (stock span, largest rectangle in histogram)
- You need to process elements and maintain a running maximum/minimum efficiently
- The problem asks for "visible buildings", "water trapping", or "removing digits"

**LeetCode signal words:**
- "next greater element", "next smaller element"
- "daily temperatures", "stock span"
- "largest rectangle", "maximal rectangle"
- "trapping rain water"
- "remove k digits", "lexicographically smallest"
- "car fleet", "buildings with ocean view"

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Next Greater Element | O(n) | O(n) | Monotone decreasing stack |
| Next Smaller Element | O(n) | O(n) | Monotone increasing stack |
| Previous Greater Element | O(n) | O(n) | Process left-to-right, decreasing stack |
| Previous Smaller Element | O(n) | O(n) | Process left-to-right, increasing stack |
| Largest Rectangle in Histogram | O(n) | O(n) | Track bars with unresolved left boundaries |
| Stock Span | O(1) amortised per query | O(n) | Online — no need for full array upfront |

## Key Patterns / Variations

1. **Next Greater Element** — Iterate left to right with a decreasing stack. When `arr[i] > stack.top`, pop top: `arr[i]` is the next greater for the popped element.
2. **Next Smaller Element** — Same but with an increasing stack; pop when `arr[i] < stack.top`.
3. **Previous Greater / Smaller Element** — Same stacks but record the answer at push time (current stack top is the previous greater/smaller).
4. **Circular Array** — Iterate twice (indices `0..2n-1`, use `i % n`) to handle wrap-around (e.g., Next Greater Element II #503).
5. **Histogram / Rectangle Problems** — Push bar indices; when a shorter bar is encountered, pop taller bars and compute rectangle width using the new stack top as left boundary.
6. **Stock Span** — Online variant: push `(price, span)` pairs; merge spans of equal-or-smaller prices.
7. **Remove K Digits / Lexicographic Minimum** — Maintain an increasing stack; pop larger digits greedily.

## Common Mistakes & Gotchas

- Confusing **increasing** vs **decreasing** stack for the problem at hand — draw an example first.
- For "next greater element", the stack stores **indices**, not values — you need the index to record the answer and compute distances.
- Forgetting to handle elements still in the stack **after the loop** — they have no next greater element (answer = -1 or 0 depending on problem).
- Circular array: iterate for `2n` steps and use `i % n` for array access, but only record answers for `i < n`.
- Largest rectangle: the width calculation is `i - stack[-1] - 1`; when the stack is empty after a pop, the width extends to index 0 (use a sentinel `-1` on the stack bottom).
- Off-by-one when computing span: include the current bar in the width.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 739 | Daily Temperatures | Medium | Next greater element (store indices) | ☐ |
| 901 | Online Stock Span | Medium | Decreasing stack with merged spans | ☐ |
| 84 | Largest Rectangle in Histogram | Hard | Increasing stack, pop on shorter bar | ☐ |
| 85 | Maximal Rectangle | Hard | Per-row histogram heights + #84 | ☐ |
| 496 | Next Greater Element I | Easy | Monotone decreasing stack + hash map | ☐ |
| 503 | Next Greater Element II | Medium | Circular — iterate 2n steps | ☐ |
| 42 | Trapping Rain Water | Hard | Monotone stack or two pointers | ☐ |
| 853 | Car Fleet | Medium | Sort by position, decreasing stack of times | ☐ |
| 402 | Remove K Digits | Medium | Increasing stack, remove k larger digits | ☐ |

## Related Topics
- **Stack** — Monotonic stack is a constrained use of a plain stack
- **Arrays / Sliding Window** — Many problems use monotonic deque for sliding window max/min
- **Greedy** — Removing digits and building lexicographic strings are greedy decisions
- **Dynamic Programming** — Trapping rain water and histogram problems also have DP solutions

## References
- LeetCode discuss: "A comprehensive guide on monotonic stack" (community articles)
- CLRS does not cover monotonic stacks directly; the pattern is more competitive-programming lore
