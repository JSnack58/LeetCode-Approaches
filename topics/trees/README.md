# Trees

## What Is It?
A tree is a hierarchical, acyclic data structure composed of **nodes** connected by **edges**. Every tree has exactly one **root** node (no parent), and every other node has exactly one parent. Nodes with no children are called **leaves**. The **height** of a tree is the number of edges on the longest path from root to a leaf; the **depth** of a node is its distance from the root. A **binary tree** restricts each node to at most two children (left and right). A **Binary Search Tree (BST)** adds the invariant that every node in the left subtree is strictly less than the current node, and every node in the right subtree is strictly greater — this property makes search, insert, and delete O(log n) on a balanced tree.

Tree problems dominate technical interviews because they naturally test recursive thinking. The three depth-first traversal orders — **preorder** (root → left → right), **inorder** (left → root → right), and **postorder** (left → right → root) — each expose different structural properties. Inorder traversal of a BST yields a sorted sequence. Level-order (BFS) traversal processes nodes layer by layer using a queue. Most tree problems reduce to choosing the right traversal and deciding what information to propagate up or down the recursion.

## When to Use It
**LeetCode signal words:**
- "binary tree" / "BST" / "root" / "leaf"
- "inorder" / "preorder" / "postorder"
- "depth" / "height" / "diameter" / "balanced"
- "lowest common ancestor" (LCA)
- "path sum" / "root-to-leaf"
- "level order" / "right side view" / "zigzag"
- "serialize / deserialize"
- "construct tree from traversal"
- "validate BST" / "kth smallest in BST"

## Core Operations & Complexity
| Operation | Time (avg BST) | Time (worst) | Space | Notes |
|-----------|---------------|--------------|-------|-------|
| Search    | O(log n) | O(n) | O(h) call stack | O(n) worst on skewed tree |
| Insert    | O(log n) | O(n) | O(h) | |
| Delete    | O(log n) | O(n) | O(h) | Replace with inorder successor |
| Inorder   | O(n) | O(n) | O(h) | Yields sorted order for BST |
| Preorder  | O(n) | O(n) | O(h) | Root processed first |
| Postorder | O(n) | O(n) | O(h) | Root processed last |
| Level-order | O(n) | O(n) | O(w) | w = max width; uses queue |
| Height    | O(n) | O(n) | O(h) | Single DFS pass |

## Key Patterns / Variations
1. **Recursive DFS (preorder / inorder / postorder)** — the most natural tree pattern. Identify what value to return from each recursive call (height, bool, count) and how to combine left and right results.
2. **Iterative DFS with Stack** — avoids Python's recursion limit for very deep trees. Push right child before left so left is processed first.
3. **BFS / Level-order** — use a `collections.deque`; process exactly `len(queue)` nodes per level to group by depth. Useful for right side view, zigzag, and level averages.
4. **BST Properties** — exploit the sorted-inorder property for problems like validating a BST, finding the kth smallest, or converting a BST to a sorted array without extra space.
5. **Path Problems (root-to-leaf)** — carry a running total or path list down via parameters; backtrack in postorder. Applies to path sum, max path sum, and all root-to-leaf paths.
6. **Lowest Common Ancestor (LCA)** — for BST: compare node values to navigate left/right. For general binary tree: return the node itself when found; the first node where both left and right are non-null is the LCA.

## Common Mistakes & Gotchas
- Forgetting the base case `if node is None: return ...` — almost every tree function needs this.
- Returning the wrong thing from a recursive helper (e.g., returning a boolean when you need a height).
- Not handling the case where the tree has only one node (root is also a leaf).
- In BST validation, using a simple left < root < right check at each node — this misses cases where a left-subtree node is greater than an ancestor. Pass down `lo` and `hi` bounds.
- Confusing height (edges) with depth (edges from root) and with number of nodes (height + 1 for a full path).
- In iterative preorder, pushing left before right onto the stack (left gets processed last); push right first so left is processed first.
- When building a tree from a LeetCode list representation, index `2*i+1` (left) and `2*i+2` (right) only work for complete trees; use BFS-style construction for sparse trees.
- Diameter is not always the path through the root — it can be entirely within a subtree.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 226 | Invert Binary Tree | Easy | Recursive DFS | |
| 104 | Maximum Depth of Binary Tree | Easy | Recursive DFS | |
| 543 | Diameter of Binary Tree | Easy | Postorder DFS | |
| 110 | Balanced Binary Tree | Easy | Postorder DFS | |
| 100 | Same Tree | Easy | Recursive DFS | |
| 572 | Subtree of Another Tree | Easy | Recursive DFS | |
| 235 | Lowest Common Ancestor of BST | Medium | BST Properties | |
| 102 | Binary Tree Level Order Traversal | Medium | BFS / Level-order | |
| 199 | Binary Tree Right Side View | Medium | BFS / Level-order | |
| 1448 | Count Good Nodes in Binary Tree | Medium | Preorder DFS | |
| 98 | Validate Binary Search Tree | Medium | BST Bounds | |
| 230 | Kth Smallest Element in a BST | Medium | Inorder DFS | |
| 105 | Construct Binary Tree from Preorder and Inorder Traversal | Medium | Divide & Conquer | |
| 297 | Serialize and Deserialize Binary Tree | Hard | BFS / Preorder | |

## Related Topics
- [Stacks](../stacks/README.md) — iterative DFS uses an explicit stack
- [Queues](../queues/README.md) — BFS / level-order uses a queue
- [Heaps](../heaps/README.md) — heap is a complete binary tree stored in an array

## References
- NeetCode 150 — Trees section (neetcode.io/practice)
- Blind 75 problem list
- "Introduction to Algorithms" (CLRS), Chapters 12–13 (BSTs and Red-Black Trees)
- "Cracking the Coding Interview" by Gayle Laakmann McDowell, Chapter 4
- Python docs: No built-in BST; see sortedcontainers.SortedList for a production-grade alternative
