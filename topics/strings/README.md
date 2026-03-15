# Strings

## What Is It?
A string is a sequence of characters. In Python, strings are **immutable**: once created, no character can be changed in place. Every operation that appears to modify a string — concatenation, replacement, slicing — actually allocates a brand-new string object. This has important performance implications: building a string with `+=` inside a loop is O(n²) because each concatenation copies all existing characters. The idiomatic fix is to accumulate parts in a list and call `"".join(parts)` at the end, which is O(n).

Internally Python represents strings as arrays of Unicode code points (using a compact Latin-1, UCS-2, or UCS-4 encoding depending on the widest character). Indexing is therefore O(1), and slicing `s[i:j]` copies j−i characters in O(j−i) time. The `collections.Counter` or a plain `dict` / length-26 array are standard tools for character frequency counting, which underlies anagram detection, window-based substring problems, and more.

## When to Use It
**LeetCode signal words:**
- "anagram" or "permutation of a string"
- "palindrome" or "mirror"
- "substring" or "subsequence"
- "sliding window" + characters or frequency
- "encode" / "decode" arbitrary strings
- "longest substring without repeating"
- "minimum window" containing all characters
- "valid" (parentheses, IP address, number format)
- "reverse words" or "reverse string"

## Core Operations & Complexity
| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| Index access `s[i]` | O(1) | O(1) | |
| Slice `s[i:j]` | O(j−i) | O(j−i) | Copies characters |
| Concatenation `s + t` | O(len(s)+len(t)) | O(n) | Creates new string |
| `"".join(list)` | O(n) | O(n) | Preferred for bulk build |
| `s.find(sub)` | O(n·m) worst | O(1) | n=len(s), m=len(sub) |
| `s.replace(old, new)` | O(n) | O(n) | Creates new string |
| `s.split(sep)` | O(n) | O(n) | Returns list |
| `s.lower()` / `s.upper()` | O(n) | O(n) | Creates new string |
| Character frequency count | O(n) | O(k) | k = alphabet size |

## Key Patterns / Variations
1. **Two Pointers on String** — Use left and right pointers moving inward (or in the same direction) to check palindromes, reverse in-place (on a char list), or find matching pairs without extra space.
2. **Sliding Window Substring** — Expand a right pointer while a condition holds; contract the left pointer when it breaks. Track counts in a hash map. Used for "longest substring without repeating chars", "minimum window substring", and "longest repeating character replacement".
3. **Character Frequency Map** — Count characters with `collections.Counter` or a 26-element array. Comparing two counters in O(26) = O(1) is the core of anagram problems. Sliding a window and updating counts incrementally is O(n) overall.
4. **Palindrome Check** — Either use two pointers (O(1) space) or expand around each center (for longest palindromic substring). Remember that palindromes can have odd or even length, so iterate over 2n−1 centers.
5. **Anagram / Permutation Detection** — Sort both strings and compare (O(n log n)), or compare frequency maps (O(n)). For sliding-window variants, maintain a running count and a "matched" counter.
6. **Encode / Decode** — Serialize a list of strings into one string with a length-prefix delimiter (e.g., `"5#hello3#foo"`) so arbitrary content including special characters is handled safely.

## Common Mistakes & Gotchas
- **String concatenation in a loop** is O(n²); always use `list.append` + `"".join()`.
- **Case sensitivity**: forget `s.lower()` and palindrome/anagram checks silently fail on mixed-case input like `"A man..."`.
- **Non-alphanumeric characters in palindrome checks**: `isalnum()` filter is needed for problems like LC #125.
- **Unicode vs ASCII**: `ord(c) - ord('a')` only works for lowercase ASCII letters; multi-byte or emoji characters will give wrong offsets.
- **Off-by-one in sliding window**: when the window size is exactly right, update the answer *before* contracting — or carefully track whether the condition is met.
- **Mutable operations on strings**: `s[0] = 'x'` raises `TypeError` in Python; convert to `list(s)`, mutate, then `"".join()`.
- **`split()` vs `split(' ')`**: `split()` (no arg) collapses consecutive whitespace and strips leading/trailing; `split(' ')` does not.

## LeetCode Problem List
| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 242 | Valid Anagram | Easy | Character Frequency Map | ☐ |
| 125 | Valid Palindrome | Easy | Two Pointers | ☐ |
| 3 | Longest Substring Without Repeating Characters | Medium | Sliding Window | ☐ |
| 424 | Longest Repeating Character Replacement | Medium | Sliding Window + Freq Map | ☐ |
| 76 | Minimum Window Substring | Hard | Sliding Window + Two Freq Maps | ☐ |
| 49 | Group Anagrams | Medium | Sort Key / Freq Map Key | ☐ |
| 271 | Encode and Decode Strings | Medium | Length-Prefix Encoding | ☐ |
| 5 | Longest Palindromic Substring | Medium | Expand Around Center | ☐ |
| 647 | Palindromic Substrings | Medium | Expand Around Center | ☐ |
| 20 | Valid Parentheses | Easy | Stack | ☐ |

## Related Topics
- ../arrays/README.md
- ../hash_maps_sets/README.md

## References
- NeetCode Sliding Window playlist: https://neetcode.io/roadmap
- LeetCode String explore card: https://leetcode.com/explore/learn/card/array-and-string/
- Python str documentation: https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str
- Wikipedia — String (computer science): https://en.wikipedia.org/wiki/String_(computer_science)
