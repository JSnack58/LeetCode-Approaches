# Greedy Algorithms

## What Is It?
A greedy algorithm makes the **locally optimal choice at each step** and never reconsiders previous decisions. It works when the problem has:
1. **Greedy choice property** — a locally optimal choice is also part of some globally optimal solution.
2. **Optimal substructure** — an optimal solution to the problem contains optimal solutions to subproblems.

**Proof technique — exchange argument**: Assume an optimal solution differs from the greedy solution at some step. Show that swapping the greedy choice in does not worsen the solution. Repeat until the two solutions are identical — this proves greedy is optimal.

Greedy is often *faster* than DP (O(N log N) vs O(N²)) but requires a correctness proof; DP is the safer fallback when greedy feels wrong.

## When to Use It
Use Greedy when:
- You can **sort** the input and make decisions in that order
- A **local decision** is provably safe (exchange argument holds)
- The problem involves **intervals**, **scheduling**, or **resource allocation**
- Choosing the **largest/smallest available** at each step leads to the global optimum

**LeetCode signal words:**
- "minimum number of" (jumps, arrows, intervals)
- "maximum number of" (events, tasks)
- "can you reach the end"
- "schedule tasks"
- "partition / split into parts"
- "merge intervals"
- "assign" (workers to tasks, gas stations)

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Sort + single pass | O(N log N) | O(1)–O(N) | Most interval / scheduling greedy |
| Single pass (no sort) | O(N) | O(1) | Jump Game, Gas Station, Kadane |
| Two-pointer greedy | O(N) | O(1) | Matching two sorted arrays |
| Priority queue greedy | O(N log N) | O(N) | Task Scheduler, event scheduling |

## Key Patterns / Variations
1. **Interval Scheduling (sort by end time)** — To maximize the number of non-overlapping intervals, always pick the interval that ends earliest. This leaves the most room for future intervals. Proof: any other choice can only end later, blocking at least as many future intervals.
2. **Jump Game (track maximum reach)** — Maintain the farthest index reachable so far. Iterate left to right; if current index > max_reach, it's unreachable. For Jump Game II, greedily jump when you reach the end of the current "level."
3. **Gas Station (running sum / circular)** — If total gas ≥ total cost a solution exists. Track running surplus; when it goes negative, reset the starting position to the next station. The last valid start is the answer.
4. **Two Arrays Greedy Matching** — Sort both arrays; match smallest available resource to smallest requirement, or largest task to largest worker, depending on the objective. Proof by exchange argument on the sorted order.

## Common Mistakes & Gotchas
- **Greedy is not always correct** — always verify with a small counterexample or exchange argument before committing. Coin change with arbitrary denominations is NOT greedy (requires DP).
- **Wrong sort key** — interval scheduling requires sort by *end time*, not start time; sorting by start time gives the wrong answer.
- **Not handling ties** — when two choices are equally optimal locally, ensure the tie-breaking rule doesn't break global optimality.
- **Greedy on the wrong subproblem** — e.g., Jump Game II: greedy on "jump as far as possible each time" (BFS levels) is correct, but "always jump to max index" is not.
- **Gas Station off-by-one** — the circular nature means you need to verify total gas ≥ total cost separately; the greedy gives the start index but doesn't itself verify feasibility.
- **Confusing greedy with DP** — if the problem has the form "is it *possible*" or "count the ways," it's usually DP; "find the *optimal* schedule/assignment" is more likely greedy.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 53 | Maximum Subarray | Medium | Kadane's (Greedy + DP) | ✅ |
| 55 | Jump Game | Medium | Track Max Reach | ✅ |
| 45 | Jump Game II | Medium | BFS Levels / Greedy | ✅ |
| 134 | Gas Station | Medium | Running Sum / Circular | ✅ |
| 846 | Hand of Straights | Medium | Greedy + Sorted Map | ✅ |
| 1899 | Merge Triplets to Form Target | Medium | Greedy (skip bad triplets) | ✅ |
| 763 | Partition Labels | Medium | Track Last Occurrence | ✅ |
| 678 | Valid Parenthesis String | Medium | Track lo/hi range | ✅ |
| 621 | Task Scheduler | Medium | Priority Queue / Math | ✅ |
| 452 | Minimum Number of Arrows to Burst Balloons | Medium | Interval Scheduling | ✅ |

## Related Topics
- **Dynamic Programming** — DP is the general solution; greedy is DP where only one subproblem matters at each step
- **Sorting** — most greedy algorithms start with a sort
- **Heaps** — used when greedy needs to repeatedly find the local minimum/maximum
- **Two Pointers** — often combined with greedy for matching problems
- **Graphs** — Dijkstra and Prim's MST are greedy algorithms on graphs

## References
- [CLRS Chapter 16 — Greedy Algorithms](https://mitpress.mit.edu/9780262046305/)
- [LeetCode Explore: Greedy](https://leetcode.com/tag/greedy/)
- [CP-Algorithms: Greedy](https://cp-algorithms.com/greedy/)
- [Exchange Argument Proof Technique](https://web.stanford.edu/class/archive/cs/cs161/cs161.1166/lectures/lecture14.pdf)
