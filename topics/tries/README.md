# Tries

## What Is It?

A **trie** (pronounced "try", from re**trie**val) is a tree-shaped data structure where each node represents a single character, and paths from the root to marked nodes spell out stored strings.

Key structural properties:

- The **root** is an empty node representing the empty string.
- Each **edge** corresponds to one character.
- A node can be shared by multiple words with a common prefix (e.g., "apple" and "app" share four nodes).
- A boolean flag `is_end` (or `is_word`) on a node marks whether the path to that node forms a complete stored word.
- Children are typically stored in a hash map `{char: TrieNode}` (flexible) or a fixed array of size 26 (fast for lowercase English letters).

Compared to a hash set of strings, a trie uses more memory per word but allows **prefix queries in O(m)** time, which a hash set cannot do efficiently.

**Use cases:**

- Autocomplete / typeahead search
- Spell checking
- IP routing (longest prefix match)
- Word games (Boggle, Word Search II)
- Replace Words (find shortest root in a corpus)

## When to Use It

**LeetCode signal words:**

- "prefix", "starts with", "autocomplete"
- "dictionary of words", "word search in a board"
- "replace words with their root"
- "search with wildcard" (`.` matches any character)
- "longest word", "shortest prefix"
- multiple queries all starting from the beginning of a string

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Insert word | O(m) | O(m) | m = length of word; creates at most m new nodes |
| Search word (exact) | O(m) | O(1) | Follow chars, check `is_end` |
| Search prefix | O(m) | O(1) | Follow chars, return True if path exists |
| Delete word | O(m) | O(1) | Clear `is_end`; prune childless nodes optionally |
| Build trie from n words | O(n · m_avg) | O(n · m_avg) | Total characters stored |

## Key Patterns / Variations

1. **Prefix Matching** — store a dictionary; answer "does any stored word start with prefix P?" in O(|P|). Backbone of autocomplete.

2. **Wildcard / Regex Search** — when a `.` can match any character (LC #211), do a recursive DFS over all children at the wildcard position.

3. **Word Search II on a grid** — insert all dictionary words into a trie, then DFS on the board; use the trie to prune paths that cannot lead to any dictionary word early.

4. **Replace Words** — for each word in a sentence, walk the trie character by character; the first `is_end` node encountered is the shortest matching root.

5. **Search Suggestions System** — after inserting all products, for each prefix collect all words under the prefix node via DFS; maintain a heap or sort to return top-k suggestions.

6. **Counting prefix occurrences** — augment each node with a `count` field incremented on every insert pass-through; enables "how many words share this prefix?" in O(m).

## Common Mistakes & Gotchas

- Confusing `search` (requires `is_end = True` at the final node) with `startsWith` (only requires the path to exist, regardless of `is_end`).
- Forgetting to initialize children as an empty dict (or array) — accessing a missing key on an uninitialized node raises a `KeyError`/`AttributeError`.
- In Word Search II, not removing a found word from the trie causes it to be reported multiple times if visited again.
- Using a fixed-size array of 26 without handling uppercase letters or non-alpha characters when the input is mixed-case.
- Deleting a word naively by clearing `is_end` is safe; physically pruning nodes is complex and usually unnecessary in interviews.
- Deep recursion in large tries (Word Search II) can hit Python's default recursion limit — use `sys.setrecursionlimit` or an iterative approach.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 208 | Implement Trie (Prefix Tree) | Medium | Core trie insert/search/prefix | ☐ |
| 211 | Design Add and Search Words Data Structure | Medium | Wildcard DFS search | ☐ |
| 212 | Word Search II | Hard | Trie + DFS on grid | ☐ |
| 648 | Replace Words | Medium | Shortest prefix lookup | ☐ |
| 1268 | Search Suggestions System | Medium | Prefix + sorted suggestions | ☐ |
| 720 | Longest Word in Dictionary | Medium | Trie prefix property | ☐ |

## Related Topics

- `graphs` — Word Search II uses DFS graph traversal on the grid in combination with the trie
- `hash_maps_sets` — hash map is the natural backing structure for trie children
- `strings` — all trie operations are fundamentally string-processing operations

## References

- [Wikipedia: Trie](https://en.wikipedia.org/wiki/Trie)
- [NeetCode Trie playlist](https://www.youtube.com/watch?v=oobqoCJlHA0)
- [cp-algorithms: Trie](https://cp-algorithms.com/string/aho_corasick.html)
