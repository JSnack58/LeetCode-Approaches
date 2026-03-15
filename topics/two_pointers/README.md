# Two Pointers

## What Is It?
Two Pointers is a technique that uses two indices to traverse a data structure (usually an array or string) simultaneously. Rather than using nested loops — which would be O(n²) — two pointers can often reduce the problem to a single O(n) pass. The pointers can start at opposite ends and move toward each other, or start together and move in the same direction at different speeds.

## When to Use It
- The input is a sorted array or string, and you need to find a pair/triplet that meets a target condition
- You need to remove duplicates or partition elements in-place
- You need to detect a cycle in a linked list (fast/slow pointer variant)
- A brute-force nested loop solution exists but feels too slow

**LeetCode signal words:**
- "sorted array", "sorted list"
- "find a pair / triplet / subset that sums to target"
- "in-place", "without extra space"
- "palindrome", "reverse"
- "remove duplicates", "move zeroes"
- "container", "trap water" (max-area type problems)

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Opposite-ends scan | O(n) | O(1) | Requires sorted input for sum problems |
| Same-direction scan | O(n) | O(1) | Fast/slow or read/write pointer |
| Partition (one pass) | O(n) | O(1) | Dutch National Flag — three regions |
| Three Sum | O(n²) | O(1) excl. output | Outer loop O(n), inner two-pointer O(n) |
| K Sum (general) | O(n^(k-1)) | O(1) excl. output | Recurse down to two-sum base case |

## Key Patterns / Variations
1. **Opposite Ends** — Left pointer at index 0, right pointer at index n-1; move them inward based on comparison with a target. Classic use: Two Sum on sorted array, Valid Palindrome.
2. **Same Direction (Fast/Slow)** — Both pointers start at 0; fast pointer advances every iteration while slow pointer advances only when a condition is met. Classic use: Remove Duplicates, Move Zeroes, Linked-List cycle detection.
3. **Partition (Dutch National Flag)** — Three pointers carve the array into three regions (low / mid / high) in a single pass. Classic use: Sort Colors (#75).
4. **Three Sum / K Sum** — Fix one element with an outer loop, then apply opposite-ends two-pointer on the remainder. Generalises to K-sum by recursion.

## Common Mistakes & Gotchas
- Forgetting to sort the array first when using opposite-ends for a sum problem
- Off-by-one errors: using `<` vs `<=` in the `while left < right` guard
- Not skipping duplicate values in 3Sum / K Sum, causing duplicate triplets in output
- Mutating the array when the problem expects a non-destructive result
- Using two pointers on an unsorted array and expecting correct sum results
- In the fast/slow (Floyd's) cycle detection variant: starting both pointers at `head` vs `head.next` changes the meeting point logic

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 125 | Valid Palindrome | Easy | Opposite Ends | ☐ |
| 167 | Two Sum II - Input Array Is Sorted | Medium | Opposite Ends | ☐ |
| 15 | 3Sum | Medium | Three Sum | ☐ |
| 11 | Container With Most Water | Medium | Opposite Ends | ☐ |
| 42 | Trapping Rain Water | Hard | Opposite Ends / prefix max | ☐ |
| 283 | Move Zeroes | Easy | Same Direction (Fast/Slow) | ☐ |
| 26 | Remove Duplicates from Sorted Array | Easy | Same Direction (Fast/Slow) | ☐ |
| 75 | Sort Colors | Medium | Partition (Dutch National Flag) | ☐ |

## Related Topics
- Sliding Window (same-direction two pointers with a window constraint)
- Binary Search (alternative O(log n) approach for sorted arrays)
- Linked List (fast/slow pointer for cycle detection, finding midpoint)
- Sorting (prerequisite for many two-pointer problems)

## References
- [LeetCode Explore — Two Pointers](https://leetcode.com/explore/learn/card/array-and-string/205/array-two-pointer-technique/)
- *Grokking the Coding Interview* — Two Pointers pattern
- [NeetCode Two Pointers playlist](https://neetcode.io/roadmap)
