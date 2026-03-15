# Math

## What Is It?
Mathematical algorithms for competitive programming and interview problems. Core topics include:

- **GCD / LCM** — Euclidean algorithm for greatest common divisor; LCM = a*b // gcd(a,b)
- **Prime Sieve** — Sieve of Eratosthenes finds all primes up to n in O(n log log n)
- **Modular Arithmetic** — `(a + b) % m`, modular inverse, Fermat's little theorem (`a^(p-1) ≡ 1 mod p` for prime p)
- **Fast Exponentiation** — compute `a^n mod m` in O(log n) by repeated squaring
- **Combinatorics** — nCr = n! / (r! * (n-r)!), compute modularly with modular inverse
- **Digit Manipulation** — extracting digits, digit sums, reversing numbers

## When to Use It
- The problem involves divisibility, GCD, LCM, or factors
- Counting/combinatorics: "how many ways", "number of combinations"
- The problem requires operations modulo a large prime (10^9 + 7)
- The problem involves prime numbers or prime factorization
- The answer involves `x^n` (fast exponentiation)
- The problem involves decimal/digit properties

**LeetCode signal words:**
- "gcd", "lcm", "divisible", "divisors"
- "prime", "count primes"
- "power", "x^n", "modulo", "(mod 10^9+7)"
- "digit", "sum of digits", "reverse integer", "palindrome number"
- "number of ways", "combinations", "choose"
- "happy number", "fraction"

## Core Operations & Complexity

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| GCD (Euclidean) | O(log(min(a,b))) | O(1) | `gcd(a, b) = gcd(b, a % b)` |
| LCM | O(log(min(a,b))) | O(1) | `a * b // gcd(a, b)` |
| Prime check (trial division) | O(√n) | O(1) | Check divisors up to √n |
| Sieve of Eratosthenes | O(n log log n) | O(n) | All primes up to n |
| Fast exponentiation | O(log n) | O(1) | Repeated squaring |
| nCr (with factorials) | O(n) precompute | O(n) | Precompute factorials + inverses |
| Digit sum | O(log n) | O(1) | Number of digits = floor(log10(n))+1 |

## Key Patterns / Variations

1. **GCD / LCM** — Euclidean GCD; LCM from GCD. Used to reduce fractions, find periods, synchronise cycles.
2. **Prime Factorization** — Trial divide up to √n; if remainder > 1, it's a prime factor. Used in simplification and LCM.
3. **Sieve of Eratosthenes** — Mark multiples starting from p², yielding all primes ≤ n. Segmented sieve for very large ranges.
4. **Modular Arithmetic** — `(a * b) % m` to prevent overflow. Modular inverse: `pow(a, m-2, m)` when m is prime (Fermat).
5. **Fast Exponentiation (Binary Exponentiation)** — `x^n = (x^(n//2))^2` if n even; `x * x^(n-1)` if odd. Handles negative exponents via reciprocal.
6. **Digit Manipulation** — Extract digits with `% 10` and `// 10`. Useful for reversing integers, checking palindrome numbers.
7. **Geometry basics** — Euclidean distance, area of polygon (shoelace formula), point-in-polygon.

## Common Mistakes & Gotchas

- Integer overflow in `a * b // gcd(a, b)` for large a, b — use Python's arbitrary-precision ints or compute carefully in other languages.
- `math.gcd` returns 0 if both inputs are 0; handle edge case `gcd(0, x) = x`.
- Sieve of Eratosthenes: start marking multiples from `p*p` (not `2*p`) for efficiency.
- `pow(base, exp, mod)` in Python is the built-in fast modular exponentiation — prefer it over manual implementation.
- For Fermat's little theorem modular inverse, `m` must be **prime**; for non-prime m, use extended Euclidean algorithm.
- When reversing an integer, check for 32-bit overflow (constraint in problem #7).
- `math.isqrt(n)` gives exact integer square root; avoid `int(math.sqrt(n))` which can have floating-point error.
- "Happy number" cycle detection: use Floyd's cycle detection or a visited set.

## LeetCode Problem List

| # | Title | Difficulty | Pattern | Solved? |
|---|-------|------------|---------|---------|
| 202 | Happy Number | Easy | Digit sum cycle detection (Floyd's or set) | ☐ |
| 66 | Plus One | Easy | Digit-by-digit carry | ☐ |
| 50 | Pow(x, n) | Medium | Fast exponentiation (binary exponent) | ☐ |
| 43 | Multiply Strings | Medium | Grade-school multiplication on digit arrays | ☐ |
| 7 | Reverse Integer | Medium | Digit reversal with overflow check | ☐ |
| 9 | Palindrome Number | Easy | Reverse half the number | ☐ |
| 168 | Excel Sheet Column Number | Easy | Base-26 encoding | ☐ |
| 204 | Count Primes | Medium | Sieve of Eratosthenes | ☐ |
| 166 | Fraction to Recurring Decimal | Medium | Long division + cycle detection via remainder map | ☐ |

## Related Topics
- **Bit Manipulation** — Powers of two, GCD-like properties with AND/XOR
- **Dynamic Programming** — Combinatorics (nCr) often appears in DP state counts
- **Number Theory** — GCD, primes, modular arithmetic underpin many hard problems

## References
- CLRS Chapter 31 — Number-Theoretic Algorithms (GCD, modular arithmetic, primality)
- Python `math` module: `math.gcd`, `math.lcm`, `math.isqrt`, `math.comb`
- Python built-in `pow(base, exp, mod)` — fast modular exponentiation
