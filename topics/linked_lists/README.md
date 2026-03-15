# Linked Lists

## What Is It?
A linked list is a linear data structure made of **nodes**, where each node stores a value and one or more pointers to adjacent nodes. In a **singly linked list** each node has a single `next` pointer; in a **doubly linked list** each node also has a `prev` pointer, enabling O(1) backward traversal and deletion without needing a predecessor reference. Unlike arrays, linked list nodes are scattered across the heap — there is no contiguous memory block, so index-based random access is impossible. Reaching the k-th element requires walking k steps from the head, making access O(n).

The key advantage of linked lists over arrays is O(1) insertion and deletion **once you have a pointer to the relevant node** — you only re-wire a constant number of pointers rather than shifting elements. Prepending to the head is always O(1). Appending to the tail is O(1) if a tail pointer is maintained, or O(n) otherwise. Python does not have a built-in singly linked list (though `collections.deque` is a doubly linked list under the hood), so LeetCode problems supply the `ListNode` class definition.

## When to Use It
**LeetCode signal words:**
- "reverse a linked list" or "reverse in groups of k"
- "detect a cycle" or "find the start of a cycle"
- "merge two sorted lists" or "merge k sorted lists"
- "remove the n-th node from end"
- "reorder list" (interleave first and second half)
- "LRU cache" (doubly linked list + hash map)
- "intersection of two linked lists"
- "palindrome linked list"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Access by index | O(n) | O(1) | Must walk from head |
| Search | O(n) | O(1) | Linear scan |
| Insert at head | O(1) | O(1) | Re-wire one pointer |
| Insert at tail (no tail ptr) | O(n) | O(1) | Must walk to end first |
| Insert at tail (with tail ptr) | O(1) | O(1) | |
| Insert after a given node | O(1) | O(1) | Pointer already in hand |
| Delete at head | O(1) | O(1) | |
| Delete a given node | O(1) | O(1) | Need predecessor for singly LL |
| Reverse entire list | O(n) | O(1) | Three-pointer iterative |
| Find middle (fast/slow) | O(n) | O(1) | |

## Key Patterns / Variations
1. **Fast & Slow Pointers (Floyd's Cycle Detection)** — Move one pointer one step and another two steps per iteration. They meet inside a cycle if one exists. Useful for cycle detection, finding the cycle entry point, and locating the middle of the list.
2. **Dummy Head Node** — Prepend a sentinel node before the real head so that edge cases (inserting/deleting at the actual head) use the same code path as interior operations. Return `dummy.next` at the end.
3. **In-Place Reversal** — Track three pointers (`prev`, `curr`, `nxt`). At each step: save `curr.next`, point `curr.next` to `prev`, advance `prev` to `curr`, advance `curr` to saved next. O(n) time, O(1) space.
4. **Merge Two Sorted Lists** — Compare head values, attach the smaller node to the result, and advance that list's pointer. A dummy head makes the merge loop uniform.
5. **Two-Pass Trick** — First pass measures the length (or reaches the end); second pass acts at the computed position. Used in "remove n-th node from end": advance one pointer n steps, then move both until the lead hits null.
6. **Split & Recombine** — Find the midpoint with fast/slow, reverse the second half, interleave or compare with the first half, then optionally restore. Core pattern for Reorder List and Palindrome Linked List.

## Common Mistakes & Gotchas
- **Losing the rest of the list**: always save `curr.next` before overwriting `curr.next` during reversal.
- **Off-by-one when finding the n-th from end**: carefully count whether the fast pointer should be n or n+1 steps ahead to land the slow pointer on the predecessor vs. the node itself.
- **Forgetting to null-terminate**: after splitting a list at the midpoint, set the first half's tail's `next` to `None`, or cycle-detection may loop forever.
- **Cycle in input**: if the problem does not guarantee no cycle, iterating naively to find the tail will loop forever.
- **Modifying nodes vs. values**: swapping node values is usually simpler than relinking pointers for pair-swap problems, but some problems forbid it.
- **Empty list / single node**: reversal, cycle detection, and merge all need guards for `head is None` or `head.next is None`.
- **Doubly linked list `prev` updates**: when inserting or deleting, update both `next` and `prev` pointers or the structure becomes corrupted.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 206 | Reverse Linked List | Easy | In-Place Reversal | ☐ |
| 21 | Merge Two Sorted Lists | Easy | Dummy Head + Merge | ☐ |
| 141 | Linked List Cycle | Easy | Fast & Slow Pointers | ☐ |
| 19 | Remove Nth Node From End of List | Medium | Two-Pass / Two Pointers | ☐ |
| 143 | Reorder List | Medium | Split + Reverse + Merge | ☐ |
| 23 | Merge K Sorted Lists | Hard | Heap / Divide & Conquer | ☐ |
| 146 | LRU Cache | Medium | Doubly Linked List + Hash Map | ☐ |
| 142 | Linked List Cycle II | Medium | Floyd's — find entry point | ☐ |
| 2 | Add Two Numbers | Medium | Carry + Dummy Head | ☐ |
| 287 | Find the Duplicate Number | Medium | Floyd's on array as implicit list | ☐ |

## Related Topics
- ../arrays/README.md
- ../hash_maps_sets/README.md

## References
- NeetCode Linked List playlist: https://neetcode.io/roadmap
- LeetCode Linked List explore card: https://leetcode.com/explore/learn/card/linked-list/
- Wikipedia — Linked list: https://en.wikipedia.org/wiki/Linked_list
- Floyd's cycle detection algorithm: https://en.wikipedia.org/wiki/Cycle_detection#Floyd's_tortoise_and_hare
