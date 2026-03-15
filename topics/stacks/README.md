# Stacks

## What Is It?
A stack is a linear data structure that follows the **Last In, First Out (LIFO)** principle — the most recently added element is the first one removed. Think of a stack of plates: you place a new plate on top and always remove from the top. The call stack in your operating system works the same way: each function call is "pushed" when invoked and "popped" when it returns, which is why recursive algorithms map naturally onto stacks.

In Python, a plain `list` serves as an efficient stack. `append()` is push and `pop()` is pop — both O(1) amortized. There is no need for a separate `collections.deque` unless you need O(1) pops from both ends. Because Python lists are dynamic arrays, the only overhead is the occasional resize, which is amortized away.

## When to Use It
**LeetCode signal words:**
- "valid / matching parentheses / brackets"
- "next greater / smaller element"
- "monotonic" (increasing or decreasing sequence maintained)
- "undo" / "history" / "back button"
- "evaluate expression" / "reverse Polish notation"
- "DFS" without recursion (iterative tree/graph traversal)
- "largest rectangle" / "trapped water" (monotonic stack variants)
- "daily temperatures" / "stock span"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| push      | O(1) amortized | O(1) | list.append() |
| pop       | O(1) amortized | O(1) | list.pop() — raises IndexError if empty |
| peek/top  | O(1) | O(1) | stack[-1] without removing |
| is_empty  | O(1) | O(1) | len(stack) == 0 |
| size      | O(1) | O(1) | len(stack) |
| search    | O(n) | O(1) | must scan from top |

## Key Patterns / Variations
1. **Matching / Validity** — push opening brackets, pop and compare when a closing bracket is seen. If the stack is non-empty at the end, the expression is invalid.
2. **Monotonic Stack** — maintain a stack that is always increasing or always decreasing. Used for "next greater element", "largest rectangle", and "daily temperatures". Each element is pushed and popped at most once → O(n) total.
3. **Stack-based Iterative DFS** — replace the call stack with an explicit stack to traverse trees or graphs without recursion. Useful when recursion depth would exceed Python's default limit (~1000).
4. **Undo / History Simulation** — every action is pushed; undo pops the last action. Used in "Min Stack" (track minimums in parallel) and browser-history problems.

## Common Mistakes & Gotchas
- Forgetting to check `is_empty` before calling `pop()` or `peek()` — causes IndexError / KeyError.
- Off-by-one when checking the stack at the end of a loop (e.g., forgetting that leftover opening brackets mean an invalid string).
- Using `stack[0]` (bottom) instead of `stack[-1]` (top) in Python.
- In monotonic stack problems, deciding whether the comparison should be `<`, `<=`, `>`, or `>=` changes whether duplicates are handled correctly.
- Forgetting that `collections.deque` is needed for O(1) left-side operations; plain `list.pop(0)` is O(n).
- Building a max-stack / min-stack incorrectly by not storing snapshots — the auxiliary stack must mirror every push/pop on the main stack.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 20 | Valid Parentheses | Easy | Matching / Validity | |
| 155 | Min Stack | Medium | Undo / Auxiliary Stack | |
| 150 | Evaluate Reverse Polish Notation | Medium | Expression Evaluation | |
| 22 | Generate Parentheses | Medium | Backtracking with Stack State | |
| 739 | Daily Temperatures | Medium | Monotonic Stack | |
| 853 | Car Fleet | Medium | Monotonic Stack | |
| 84 | Largest Rectangle in Histogram | Hard | Monotonic Stack | |
| 42 | Trapping Rain Water | Hard | Monotonic Stack / Two Pointers | |
| 394 | Decode String | Medium | Stack-based Parsing | |
| 716 | Max Stack | Hard | Auxiliary Stack | |

## Related Topics
- [Queues](../queues/README.md)
- [Trees](../trees/README.md)

## References
- NeetCode 150 — Stack section (neetcode.io/practice)
- Blind 75 problem list
- Python docs: list as a stack — docs.python.org/3/tutorial/datastructures.html#using-lists-as-stacks
- "Cracking the Coding Interview" by Gayle Laakmann McDowell, Chapter 3
- "Introduction to Algorithms" (CLRS), Section 10.1
