# Bit Manipulation

## What Is It?
Bit manipulation works directly with the binary representation of integers using bitwise operators. Operations run in O(1) time on modern hardware since they map to single CPU instructions.

**Bitwise operators:**
| Operator | Symbol | Effect |
|----------|--------|--------|
| AND | `a & b` | 1 only if both bits are 1 |
| OR | `a \| b` | 1 if either bit is 1 |
| XOR | `a ^ b` | 1 if bits differ |
| NOT | `~a` | flip all bits (in Python: `~a = -(a+1)`) |
| Left shift | `a << k` | multiply by 2^k |
| Right shift | `a >> k` | divide by 2^k (floor for non-negative) |

**XOR properties (essential):**
- `a ^ a = 0` — XOR with itself cancels
- `a ^ 0 = a` — XOR with 0 is identity
- Commutative and associative: `a ^ b ^ a = b`

**Two's complement:** negative integers are represented as `~n + 1`. In Python integers are arbitrary precision, so `~a = -(a+1)` always.

## When to Use It
- The problem involves finding a single/missing number in a sequence (XOR trick)
- The problem involves subsets (each element is either in or out → bitmask)
- Counting set bits, checking divisibility by powers of 2
- Minimising space by packing booleans into integers
- The problem asks about powers of 2

**LeetCode signal words:**
- "single number", "appears once/twice"
- "missing number", "find the duplicate"
- "number of 1 bits", "count bits", "Hamming weight/distance"
- "reverse bits"
- "power of two / four"
- "sum without + operator"
- "subsets", "bitmask"

## Core Operations & Complexity

| Operation | Expression | Time | Notes |
|-----------|-----------|------|-------|
| Get bit k | `(n >> k) & 1` | O(1) | Returns 0 or 1 |
| Set bit k | `n \| (1 << k)` | O(1) | Forces bit k to 1 |
| Clear bit k | `n & ~(1 << k)` | O(1) | Forces bit k to 0 |
| Toggle bit k | `n ^ (1 << k)` | O(1) | Flips bit k |
| Count set bits (naive) | loop 32 times | O(1) / O(log n) | Fixed width |
| Count set bits (Kernighan) | `while n: n &= n-1` | O(number of set bits) | Fast for sparse |
| Lowest set bit | `n & (-n)` | O(1) | Also `n & ~(n-1)` |
| Clear lowest set bit | `n & (n-1)` | O(1) | Used in Kernighan's |
| Is power of two | `n > 0 and (n & (n-1)) == 0` | O(1) | |

## Key Patterns / Variations

1. **XOR trick (find unique/missing)** — XOR all numbers; duplicates cancel (a^a=0); what remains is the answer.
2. **Bit Masking for subsets** — For n elements, iterate `mask` from 0 to `2^n - 1`; bit `i` of `mask` indicates whether element `i` is included.
3. **Brian Kernighan's algorithm (count set bits)** — Repeatedly clear the lowest set bit with `n &= (n-1)` until `n == 0`.
4. **Power of two check** — `n > 0 and (n & (n-1)) == 0`.
5. **Bit DP** — Use bitmask as DP state to represent which subset of items has been processed. Common in TSP-style problems.
6. **Prefix XOR** — Like prefix sum but with XOR; `prefix[i] ^ prefix[j]` = XOR of `arr[i..j-1]`.

## Common Mistakes & Gotchas

- In Python, integers are arbitrary precision — `~n = -(n+1)`, not a 32-bit flip. For problems that expect 32-bit behaviour, mask with `0xFFFFFFFF`.
- Right-shifting negative numbers in Python performs **arithmetic** shift (sign-extending), so the loop `while n` may never terminate for negative n — use `n & 0xFFFFFFFF` first.
- `n & (n-1)` clears the **lowest** set bit, not the highest.
- Bit counting with `bin(n).count('1')` is perfectly valid in Python contests but is O(log n); Kernighan's is O(set bits).
- Integer overflow: in Python this is not an issue; in C/Java it is — use `long` or unsigned masks.
- `1 << 31` is negative in Java (int); use `1 << 31` as a `long`.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 136 | Single Number | Easy | XOR all elements | ☐ |
| 137 | Single Number II | Medium | Bit counting mod 3 | ☐ |
| 191 | Number of 1 Bits | Easy | Brian Kernighan / bin().count | ☐ |
| 338 | Counting Bits | Easy | DP with bit trick `dp[i] = dp[i>>1] + (i&1)` | ☐ |
| 190 | Reverse Bits | Easy | Shift and OR 32 times | ☐ |
| 268 | Missing Number | Easy | XOR 0..n with array | ☐ |
| 371 | Sum of Two Integers | Medium | Add without `+` using carry simulation | ☐ |
| 1318 | Min Flips to Make a OR b Equal c | Medium | Check each bit pair | ☐ |

## Related Topics
- **Math** — Bitwise AND/OR/XOR relate to modular arithmetic (powers of 2)
- **Dynamic Programming** — Bitmask DP (TSP, set cover)
- **Arrays** — XOR tricks for duplicate/missing element problems

## References
- Hacker's Delight (Henry S. Warren Jr.) — comprehensive bit manipulation tricks
- Sean Anderson's "Bit Twiddling Hacks": https://graphics.stanford.edu/~seander/bithacks.html
- Python `int.bit_count()` (Python 3.10+): counts set bits natively
