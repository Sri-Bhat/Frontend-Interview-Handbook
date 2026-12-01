# Bit Manipulation and Math

> Bit manipulation problems are rare but high-leverage — they tend to show up as "can you do this in O(1) space?" follow-ups, and in JavaScript they come with a trap that most candidates walk straight into: **bitwise operators silently coerce to signed 32-bit integers**. This chapter covers the operator toolkit, the core bit tricks, and the math essentials (GCD, primes, modular arithmetic, fast exponentiation) that interviewers expect you to produce without hesitation. Bitmasks also power subset enumeration — the iterative sibling of the recursion in [Recursion and Backtracking](09-recursion-and-backtracking.md) — and complexity reasoning throughout leans on [Complexity Analysis](01-complexity-analysis.md).

## Table of Contents

1. [Quick Summary — Bit Manipulation and Math](#quick-summary--bit-manipulation-and-math)
2. [JavaScript's Number Reality](#javascripts-number-reality)
3. [The Operator Table](#the-operator-table)
4. [The Core Trick Kit](#the-core-trick-kit)
5. [Bitmask as Subset Representation](#bitmask-as-subset-representation)
6. [Math Toolkit: GCD, LCM, Primes, Mod, Fast Power, nCr](#math-toolkit-gcd-lcm-primes-mod-fast-power-ncr)
7. [Problem 1: Single Number](#problem-1-single-number)
8. [Problem 2: Number of 1 Bits](#problem-2-number-of-1-bits)
9. [Problem 3: Counting Bits](#problem-3-counting-bits)
10. [Problem 4: Missing Number](#problem-4-missing-number)
11. [Problem 5: Pow(x, n)](#problem-5-powx-n)
12. [Problem 6: Count Primes](#problem-6-count-primes)
13. [The General Approach: How To Solve Any Bit/Math Problem](#the-general-approach-how-to-solve-any-bitmath-problem)
14. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
15. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
16. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
17. [Key Terms Glossary](#key-terms-glossary)
18. [Related Topics](#related-topics)
19. [Further Reading](#further-reading)

---

## Quick Summary — Bit Manipulation and Math

| Signal in the problem | Technique | Complexity |
|---|---|---|
| "Every element appears twice except one" | XOR everything | O(n) time, O(1) space |
| "Count set bits" / "hamming weight" | `n & (n - 1)` loop | O(k) per number, k = set bits |
| "Is it a power of two?" | `n > 0 && (n & (n - 1)) === 0` | O(1) |
| "Missing / duplicate number in 0..n" | XOR with indices, or Gauss sum | O(n) time, O(1) space |
| "All subsets of a small set (n ≤ 20)" | Iterate masks 0 to 2ⁿ − 1 | O(2ⁿ · n) |
| "Compute xⁿ for large n" | Binary exponentiation | O(log n) |
| "All primes below n" | Sieve of Eratosthenes | O(n log log n) |
| "Reduce a fraction" / "cycle lengths" | Euclid's GCD | O(log min(a, b)) |

The one-sentence version: **XOR cancels pairs, `n & (n - 1)` kills the lowest set bit, masks encode subsets — and in JavaScript every bitwise op runs through a signed 32-bit window, so reach for `>>>` or `BigInt` the moment values approach 2³¹.**

---

## JavaScript's Number Reality

Every JavaScript `number` is an **IEEE-754 double-precision float (float64)**. There is no integer type. Integers are exact only up to `Number.MAX_SAFE_INTEGER` = 2⁵³ − 1 = 9,007,199,254,740,991; beyond that, additions silently lose precision.

Bitwise operators add a second, stricter limit: before any `&`, `|`, `^`, `~`, `<<`, `>>`, or `>>>`, the operand is **coerced to a signed 32-bit integer**. This is the single most important JS-specific gotcha in this chapter:

```js
console.log(1 << 31);        // -2147483648  — sign bit set, so negative
console.log(1 << 32);        // 1            — shift amount taken mod 32!
console.log((2 ** 31) | 0);  // -2147483648  — coercion wraps around
console.log(-1 >>> 0);       // 4294967295   — >>> zero-fills, reads as unsigned
```

Practical rules:

- **Use `>>>` (unsigned right shift)** when you want zero-fill instead of sign extension; `x >>> 0` is the idiom for "reinterpret as unsigned 32-bit".
- **Bit tricks silently break beyond 2³¹.** If the problem involves values or masks that may exceed 32 bits, switch to `BigInt` (`1n << 40n` works fine) or avoid bitwise ops entirely.
- `>>` is **arithmetic** right shift: it copies the sign bit, so `-8 >> 1 === -4` but `-8 >>> 1` is a huge positive number.
- `Math.floor(x / 2)` and `x >> 1` agree for every integer inside the signed 32-bit range (including negatives: `-3 >> 1 === -2 === Math.floor(-1.5)`), but `x >> 1` silently wraps once |x| reaches 2³¹, and neither matches `Math.trunc(x / 2)` for negative odd x — use the explicit `Math.floor`/`Math.trunc` for general arithmetic, keep shifts for bit work.

---

## The Operator Table

| Operator | Name | One-line use |
|---|---|---|
| `a & b` | AND | Mask out bits: `x & 0xFF` keeps the low byte |
| `a \| b` | OR | Set bits: `x \| (1 << i)` turns bit i on |
| `a ^ b` | XOR | Toggle / cancel pairs: `x ^ x === 0` |
| `~a` | NOT | Flip all bits; `~x === -x - 1` |
| `a << b` | Left shift | Multiply by 2ᵇ (within 32 bits); build `1 << i` masks |
| `a >> b` | Arithmetic right shift | Divide by 2ᵇ, preserving sign |
| `a >>> b` | Unsigned right shift | Divide by 2ᵇ with zero-fill — JS-only, no BigInt support |

---

## The Core Trick Kit

All of these are O(1) time, O(1) space.

```js
// Check bit i:  true if bit i of n is set
const hasBit = (n, i) => (n & (1 << i)) !== 0;

// Set bit i
const setBit = (n, i) => n | (1 << i);

// Clear bit i
const clearBit = (n, i) => n & ~(1 << i);

// Toggle bit i
const toggleBit = (n, i) => n ^ (1 << i);
```

**`n & (n - 1)` clears the lowest set bit.** Subtracting 1 flips the lowest set bit to 0 and all bits below it to 1; ANDing wipes them all. Two classic consequences (both **32-bit only** — `&` coerces operands to signed 32-bit, so they are valid for |n| < 2³¹: `isPowerOfTwo(3 * 2 ** 32)` wrongly returns `true` and `popcount(2 ** 32 + 7)` returns 3 instead of 4; use `BigInt` such as `n > 0n && (n & (n - 1n)) === 0n` for larger values):

```js
// Power of two: exactly one set bit
const isPowerOfTwo = (n) => n > 0 && (n & (n - 1)) === 0;

// Popcount: loop runs once per set bit, not once per bit
function popcount(n) {
  let count = 0;
  while (n !== 0) {
    n &= n - 1;
    count++;
  }
  return count;
}
```

**`n & -n` isolates the lowest set bit** (two's complement: `-n` is `~n + 1`, so only the lowest set bit survives the AND). This powers the Fenwick tree stepping in [Tries and Advanced Structures](16-tries-and-advanced-structures.md).

```js
console.log(12 & -12); // 4   (12 = 0b1100, lowest set bit is 0b100)
```

**XOR properties** — the backbone of several O(1)-space problems:

- `x ^ x === 0` — pairs cancel.
- `x ^ 0 === x` — identity.
- Commutative and associative — order never matters, so you can XOR a whole array in any order and duplicates vanish.

---

## Bitmask as Subset Representation

A set of n items (n ≤ ~25 in practice; `1 << n` goes negative at n = 31, so the loop below silently returns `[]`) maps to an integer mask: bit i set ⇔ item i included. Iterating all 2ⁿ masks enumerates every subset:

```js
function allSubsets(items) {
  const n = items.length;
  const result = [];
  for (let mask = 0; mask < (1 << n); mask++) {
    const subset = [];
    for (let i = 0; i < n; i++) {
      if (mask & (1 << i)) subset.push(items[i]);
    }
    result.push(subset);
  }
  return result;
}
```

**Complexity:** O(2ⁿ · n) time, O(2ⁿ · n) space for the output. This is the iterative alternative to the recursive subset generation in [Recursion and Backtracking](09-recursion-and-backtracking.md) — same output, different mental model. Masks also serve as visited-state keys in bitmask DP ("traveling salesman over ≤ 20 cities").

---

## Math Toolkit: GCD, LCM, Primes, Mod, Fast Power, nCr

### Euclid's GCD and LCM

`gcd(a, b) === gcd(b, a % b)` until b hits 0. Iterative version — no recursion depth to worry about:

```js
function gcd(a, b) {
  while (b !== 0) {
    [a, b] = [b, a % b];
  }
  return a;
}

// LCM via gcd — divide first to limit intermediate size
const lcm = (a, b) => (a / gcd(a, b)) * b;
```

These assume non-negative inputs: `gcd(48, -18)` returns `-6` (wrap arguments in `Math.abs`), and `lcm(0, 0)` is `NaN` (`0 / 0`) — guard zero if it can occur.

Modulo trace for `gcd(48, 18)`: (48, 18) → (18, 48 % 18 = 12) → (12, 18 % 12 = 6) → (6, 12 % 6 = 0) → **6** ✓. Runs in O(log min(a, b)) — each pair of steps at least halves the smaller argument.

### Primality testing to √n

A composite n has a factor ≤ √n, so trial division only needs to go that far:

```js
function isPrime(n) {
  if (n < 2) return false;
  if (n < 4) return true;        // 2 and 3
  if (n % 2 === 0) return false;
  for (let i = 3; i * i <= n; i += 2) {
    if (n % i === 0) return false;
  }
  return true;
}
```

O(√n) time, O(1) space. For *many* queries below a bound, precompute with a sieve instead — see [Problem 6](#problem-6-count-primes).

### Modular arithmetic basics

Mod keeps intermediate values small — counting problems often ask for answers "mod 10⁹ + 7" precisely because the true count overflows every fixed-width type. The key identity is that `%` distributes over addition and multiplication: `(a + b) % m === ((a % m) + (b % m)) % m`, so you can reduce *after every step* instead of only at the end.

**The JS negative-operand gotcha:** `%` in JavaScript is a *remainder*, not a mathematical modulo — it takes the sign of the dividend. `-5 % 3 === -2`, not `1`. The standard fix:

```js
const mod = (x, m) => ((x % m) + m) % m;
console.log(mod(-5, 3)); // 1
```

### Fast exponentiation (binary exponentiation)

xⁿ in O(log n) by squaring: write n in binary; square the base each bit, multiply into the result when the bit is set. See [Problem 5](#problem-5-powx-n) for the full treatment. For large integer results (e.g. modular exponentiation where intermediates exceed 2⁵³), do the same algorithm in `BigInt` — `(base * base) % m` stays exact.

### Combinatorics quick kit: nCr via Pascal's row

Computing factorials overflows float64 fast (`19!` is the first factorial above 2⁵³). Building Pascal's triangle row by row keeps every intermediate value equal to an actual binomial coefficient — as small as possible:

```js
function nCr(n, r) {
  r = Math.min(r, n - r);
  let row = [1];                 // row 0 of Pascal's triangle
  for (let i = 1; i <= n; i++) {
    const next = [1];
    for (let j = 1; j < i; j++) next.push(row[j - 1] + row[j]);
    next.push(1);
    row = next;
  }
  return row[r];
}
```

O(n²) time, O(n) space — fine for n ≤ 56, where every binomial coefficient (the largest, C(56, 28) ≈ 7.6 × 10¹⁵) is still a safe integer; from n = 57 the middle entries (e.g. C(57, 25)) exceed 2⁵³ and come out inexact. Beyond that, use `BigInt`.

---

## Problem 1: Single Number

**Problem statement:** Every element in an array appears exactly twice except one, which appears once. Find it in O(n) time and O(1) extra space.

```text
Input:  [4, 1, 2, 1, 2]
Output: 4
```

**Brute force:** Count frequencies in a `Map` and return the key with count 1 — O(n) time but O(n) space, which violates the space constraint. Sorting and scanning for the lone element is O(n log n).

**Approach:** XOR is commutative and associative, and `x ^ x === 0`. XOR the entire array: every paired element cancels itself, leaving exactly the single number. No ordering, no extra memory.

```js
function singleNumber(nums) {
  let acc = 0;
  for (const num of nums) acc ^= num;
  return acc;
}
```

**Trace:** `[4, 1, 2, 1, 2]` — acc: 0 ^ 4 = 4 → 4 ^ 1 = 5 → 5 ^ 2 = 7 → 7 ^ 1 = 6 → 6 ^ 2 = 4. Returns 4 ✓ (check in binary: 100 ^ 001 = 101, ^ 010 = 111, ^ 001 = 110, ^ 010 = 100 ✓).

**Complexity:** O(n) time — one pass; O(1) space — a single accumulator.

**Edge cases:**
- Single-element array → returns that element.
- Negative numbers → XOR works bit-for-bit on the 32-bit representation, still correct.
- Values near 2³¹ or beyond → 32-bit coercion breaks this; the "appears three times" variant needs a different bit-counting trick.

---

## Problem 2: Number of 1 Bits

**Problem statement:** Given an integer, return the number of set bits in its 32-bit representation (the Hamming weight).

```text
Input:  11      (binary 1011)
Output: 3
```

**Brute force:** Check all 32 bit positions with `(n >>> i) & 1` — O(32) always, fine but misses the elegant trick interviewers want to see.

**Approach:** `n & (n - 1)` clears the lowest set bit. Loop until n is 0; the loop body runs exactly once per set bit. Use `>>> 0` first so negative inputs are treated as their unsigned 32-bit pattern.

```js
function hammingWeight(n) {
  n = n >>> 0;                   // treat as unsigned 32-bit
  let count = 0;
  while (n !== 0) {
    n &= n - 1;                  // clear lowest set bit
    count++;
  }
  return count;
}
```

**Trace:** n = 11 = `1011`. Iteration 1: 1011 & 1010 = 1010, count = 1. Iteration 2: 1010 & 1001 = 1000, count = 2. Iteration 3: 1000 & 0111 = 0000, count = 3. Loop ends, returns 3 ✓.

**Complexity:** O(k) time where k = number of set bits (≤ 32); O(1) space.

**Edge cases:**
- n = 0 → loop never runs, returns 0.
- n = −1 → `>>> 0` turns it into 4294967295 (all 32 bits set) → returns 32.
- n = 2³¹ (sign bit only) → returns 1, thanks to the unsigned reinterpretation.

---

## Problem 3: Counting Bits

**Problem statement:** Given n, return an array `ans` of length n + 1 where `ans[i]` is the number of set bits in i.

```text
Input:  5
Output: [0, 1, 1, 2, 1, 2]
```

**Brute force:** Run popcount on each of the n + 1 numbers — O(n · k) where k is bits per number. Works, but there's a one-line DP.

**Approach:** `i >> 1` drops i's lowest bit, and that lowest bit is `i & 1`. So the bit count of i is the (already computed) bit count of `i >> 1` plus the dropped bit: `dp[i] = dp[i >> 1] + (i & 1)`. Each entry costs O(1).

```js
function countBits(n) {
  const dp = new Array(n + 1).fill(0);
  for (let i = 1; i <= n; i++) {
    dp[i] = dp[i >> 1] + (i & 1);
  }
  return dp;
}
```

**Trace:** n = 5. dp[0] = 0. dp[1] = dp[0] + 1 = 1. dp[2] = dp[1] + 0 = 1. dp[3] = dp[1] + 1 = 2. dp[4] = dp[2] + 0 = 1. dp[5] = dp[2] + 1 = 2. Result `[0, 1, 1, 2, 1, 2]` ✓ (5 = 101 has two set bits ✓).

**Complexity:** O(n) time — one O(1) step per index; O(n) space for the output (O(1) auxiliary).

**Edge cases:**
- n = 0 → `[0]`.
- Powers of two → dp value is exactly 1, a quick sanity check.
- An equivalent recurrence `dp[i] = dp[i & (i - 1)] + 1` works too — mention it as the connection to Problem 2.

---

## Problem 4: Missing Number

**Problem statement:** An array contains n distinct numbers drawn from 0..n (so exactly one value in that range is missing). Find it in O(n) time and O(1) space.

```text
Input:  [3, 0, 1]
Output: 2
```

**Brute force:** Put everything in a `Set`, then scan 0..n for the absent value — O(n) time but O(n) space. Sorting and looking for the gap is O(n log n).

**Approach:** XOR all indices 0..n together with all array values. Every present number appears once as a value and once as an index, cancelling; only the missing number survives. The alternative is the **Gauss sum formula**: expected sum n(n+1)/2 minus actual sum. In JavaScript the sum approach is actually overflow-safe for realistic n (n ≤ 10⁸ keeps the sum far below 2⁵³), but XOR never even raises the question — show XOR, mention the sum.

```js
function missingNumber(nums) {
  let acc = nums.length;         // seed with index n, which the loop skips
  for (let i = 0; i < nums.length; i++) {
    acc ^= i ^ nums[i];
  }
  return acc;
}
```

**Trace:** `[3, 0, 1]`, n = 3. acc = 3. i = 0: 3 ^ 0 ^ 3 = 0. i = 1: 0 ^ 1 ^ 0 = 1. i = 2: 1 ^ 2 ^ 1 = 2. Returns 2 ✓.

**Complexity:** O(n) time — single pass; O(1) space.

**Edge cases:**
- `[0]` → missing is 1 (acc seeded with 1, then 1 ^ 0 ^ 0 = 1 ✓).
- Missing number is 0 → the seed/index XORs cancel and 0 falls out correctly.
- Array in any order — XOR is order-independent.

---

## Problem 5: Pow(x, n)

**Problem statement:** Implement `pow(x, n)` computing xⁿ for integer n, including negative exponents, without calling `Math.pow` or `**`.

```text
Input:  x = 2, n = 10
Output: 1024

Input:  x = 2, n = -2
Output: 0.25
```

**Brute force:** Multiply x into a result n times — O(n). For n = 2³¹ − 1 that's two billion multiplications; the interviewer wants O(log n).

**Approach:** **Binary exponentiation.** Write n in binary. Repeatedly square the base; whenever the current lowest bit of n is 1, multiply the base into the result. Each iteration halves n, so there are O(log n) steps. For negative n, replace x with 1/x and n with −n, then compute the positive power. For exact huge integer results (or modular power), run the identical loop in `BigInt`.

```js
function myPow(x, n) {
  if (n < 0) {
    x = 1 / x;
    n = -n;
  }
  let result = 1;
  while (n > 0) {
    if (n % 2 === 1) result *= x;   // current lowest bit is set
    x *= x;                          // square the base
    n = Math.floor(n / 2);           // avoid >> — n can exceed 2^31 territory
  }
  return result;
}
```

**Trace:** x = 2, n = 10 = `1010`. Step 1: n = 10 even → x = 4, n = 5. Step 2: n = 5 odd → result = 4; x = 16, n = 2. Step 3: n = 2 even → x = 256, n = 1. Step 4: n = 1 odd → result = 4 · 256 = 1024; x = 65536, n = 0. Returns 1024 ✓.

**Complexity:** O(log n) time — n halves each iteration; O(1) space (the iterative form; the recursive form costs O(log n) stack).

**Edge cases:**
- n = 0 → returns 1 (loop never runs), including 0⁰ by convention.
- n = −2³¹ — negating overflows a signed 32-bit int in other languages; in JS `Math.floor(n / 2)` sidesteps the 32-bit shift trap, which is why the code avoids `n >> 1`.
- x = 0 with negative n → Infinity (division by zero), worth flagging aloud.

---

## Problem 6: Count Primes

**Problem statement:** Count the prime numbers strictly less than n.

```text
Input:  10
Output: 4      (2, 3, 5, 7)
```

**Brute force:** Run the O(√k) primality test on every k < n — O(n√n) overall. At n = 10⁶ that's on the order of 10⁹ operations; too slow.

**Approach:** **Sieve of Eratosthenes.** Start with everything ≥ 2 marked prime. For each prime p, cross off its multiples starting at p² (smaller multiples were already crossed off by smaller primes). Only sieve while p² < n. The total crossing-off work is n · Σ(1/p) over primes p ≤ √n, which is **O(n log log n)**.

```js
function countPrimes(n) {
  if (n < 3) return 0;
  const isComposite = new Uint8Array(n);   // 0 = assumed prime
  let count = 0;
  for (let p = 2; p < n; p++) {
    if (isComposite[p]) continue;
    count++;
    for (let multiple = p * p; multiple < n; multiple += p) {
      isComposite[multiple] = 1;
    }
  }
  return count;
}
```

**Trace:** n = 10. p = 2: prime (count 1), mark 4, 6, 8. p = 3: prime (count 2), mark 9 (p² = 9 < 10). p = 4: marked, skip. p = 5: prime (count 3); p² = 25 ≥ 10, no marking. p = 6: marked. p = 7: prime (count 4). p = 8, 9: marked. Returns 4 ✓.

**Complexity:** O(n log log n) time — the harmonic sum over primes; O(n) space for the sieve array (`Uint8Array` keeps it compact).

**Edge cases:**
- n = 0, 1, 2 → 0 (no primes strictly below 2).
- `p * p` stays within float64 exact range for any realistic n — no overflow concern in JS, unlike `int` in C-family languages.
- "Primes ≤ n" vs "primes < n" — clarify the boundary before coding.

---

## The General Approach: How To Solve Any Bit/Math Problem

1. **Check the constraints against 32 bits.** If values or counts can exceed 2³¹, decide up front: `>>>`-safe tricks, `Math.floor` arithmetic, or `BigInt`.
2. **Look for pair-cancellation.** "Appears twice except..." is XOR almost every time.
3. **Reach for the trick kit before loops.** Power of two, lowest set bit, popcount — these have O(1)/O(k) idioms; writing a 32-iteration loop is acceptable but naming `n & (n - 1)` scores higher.
4. **For counting/combinatorial answers, ask about the modulus.** "Mod 10⁹ + 7" means reduce after every operation and remember the negative-`%` fix.
5. **For exponents and repeated structure, think halving.** xⁿ, matrix powers, repeated doubling — binary exponentiation turns linear into logarithmic.
6. **Verify with tiny binary examples.** Trace 2–3 small values in binary by hand; bit bugs are invisible in decimal.

---

## Common Mistakes and Pitfalls

1. **Assuming bitwise ops work on full JS numbers.** They truncate to signed 32 bits — `1 << 31` is negative and `1 << 32` is 1.
2. **Using `>>` when you meant `>>>`.** Arithmetic shift drags the sign bit along; hash-mixing and unsigned work need zero-fill.
3. **Trusting `%` with negative operands.** `-5 % 3 === -2` in JS. Wrap with `((x % m) + m) % m` whenever the dividend can go negative.
4. **Computing factorials for nCr.** `19!` already exceeds 2⁵³ — use Pascal's row or `BigInt`.
5. **Sieving multiples from `2 * p` instead of `p * p`.** Correct but wasteful — and it signals you don't know *why* the sieve is fast.
6. **Forgetting the n = 0 / negative-exponent branches** in fast power — the loop structure is easy, the boundaries are where it fails.
7. **Mixing `BigInt` and `number`.** `1n + 1` throws a `TypeError`; convert explicitly at the boundary.
8. **Off-by-one on "less than n" vs "up to n"** in prime counting and sum formulas.

---

## Rapid-Fire Interview Q&A

**Q: Why does `1 << 31` give a negative number in JavaScript?**
A: Bitwise operands are coerced to *signed* 32-bit integers; bit 31 is the sign bit, so the result reads as −2³¹.

**Q: How do you check if n is a power of two in O(1)?**
A: `n > 0 && (n & (n - 1)) === 0` — a power of two has exactly one set bit, and `n & (n - 1)` clears it.

**Q: What does `n & -n` return?**
A: The lowest set bit of n, isolated — e.g. `12 & -12 === 4`. It drives Fenwick-tree index stepping.

**Q: XOR of an array where every value appears twice except one — why does it work?**
A: XOR is commutative and associative with `x ^ x = 0` and `x ^ 0 = x`, so all pairs cancel regardless of order.

**Q: What's the complexity of the Sieve of Eratosthenes and why?**
A: O(n log log n) — total marking work is n times the sum of reciprocals of primes up to n, which grows as log log n.

**Q: When do you need BigInt in these problems?**
A: When exact integers exceed 2⁵³ − 1 (products, factorials, modular exponentiation intermediates) or when a bitmask needs more than 31 usable bits.

**Q: How does binary exponentiation reach O(log n)?**
A: Each loop iteration halves the exponent while squaring the base — one multiply per binary digit of n.

**Q: What's wrong with `-5 % 3` in JS, and the fix?**
A: It returns −2 (remainder follows the dividend's sign); normalize with `((x % m) + m) % m` to get 1.

---

## Senior-Level Interview Scenarios

### S1. "We store user permissions as a bitmask in one integer column. What breaks as the product grows?"
Three things. **Ceiling:** JS bitwise operators work on signed 32-bit values, so a plain `number` mask gives you at most 31 safe flags (bit 31 flips the sign). Past that you need `BigInt`, several mask words, or a `Set` of names. **Serialization:** `BigInt` can't go through `JSON.stringify` (it throws a `TypeError`), so persist it as a string or hex. **Evolution:** bit positions become a wire/storage contract — never reorder or reuse a retired bit, and keep a name-to-bit registry in one module. Readability also suffers in logs, so add a `describe(mask)` helper. Test with property tests: grant/revoke are idempotent, and `has` agrees with a `Set`-based reference.

### S2. "An API returns 64-bit order IDs and prices. How do you handle them in JavaScript?"
`JSON.parse` turns every number into a float64, so `9007199254740993` silently comes back as `9007199254740992` — past 2⁵³ − 1, distinct IDs collide. Treat IDs as **opaque strings** end to end, ask the backend to serialize them as strings, and use `BigInt` only if you truly need arithmetic. For money, never use floats: `19.99 * 100` evaluates to `1998.9999999999998`. Store **integer minor units (cents)**, round once at a defined boundary, and remember currencies differ in minor-unit digits. When splitting a total, allocate the leftover cents explicitly so parts sum to the whole. Verify with `Number.isSafeInteger` assertions and tests that allocations always sum to the original.

### S3. "You're implementing a hash or checksum in JS and results differ from the Java/C backend. Why, and how do you fix it?"
Those languages wrap on fixed-width overflow; JS doesn't. A product of two 32-bit values can exceed 2⁵³ and silently lose low bits (`0xffffffff * 0xffffffff` is not exact as a `number`). For 32-bit wraparound use `Math.imul` and finish with `>>> 0` to read the result as unsigned. For "mod 10⁹ + 7"-style math, intermediate products can pass 2⁵³, so reduce with `BigInt` or split the multiplication; `BigInt` is exact but slower, which only matters in hot loops. Validate against published test vectors and a `BigInt` reference over random inputs. Also state the scope: such hashes detect accidental corruption and spread keys; they offer no security against an adversary.

### S4. "A teammate wants a custom prime-based scheme for tokens, and a sieve for 'is this ID prime' checks. Your view?"
Separate the two. For range queries, a sieve in a `Uint8Array` is compact (one byte per entry); if `n` outgrows memory, a segmented sieve processes it in blocks. For single checks, trial division up to √n suffices for modest sizes, and the cost is the size of the input, not a hidden constant. For **security-relevant** work (tokens, key generation, primes for encryption), don't roll your own: use the platform's Web Crypto / `crypto.getRandomValues` and vetted libraries — `Math.random` isn't cryptographically secure, and `BigInt` arithmetic isn't designed to be constant-time. Review focus: where randomness comes from, and who maintains the primitives.

---

## Key Terms Glossary

- **IEEE-754 float64** — the single number format behind every JS `number`; exact integers only up to 2⁵³ − 1.
- **Signed 32-bit coercion** — the truncation applied to operands of JS bitwise operators.
- **Popcount / Hamming weight** — the number of set bits in an integer.
- **Two's complement** — the signed-integer encoding where `-n === ~n + 1`; the reason `n & -n` isolates the lowest set bit.
- **Bitmask** — an integer whose bits encode membership of a subset.
- **Binary exponentiation** — computing xⁿ in O(log n) by squaring per binary digit of n.
- **Sieve of Eratosthenes** — bulk prime generation by crossing off multiples; O(n log log n).
- **Modular arithmetic** — arithmetic reduced mod m after every step to bound intermediate values.
- **GCD / LCM** — greatest common divisor (Euclid's algorithm) and least common multiple (`a / gcd · b`).

---

## Related Topics

- [Recursion and Backtracking](09-recursion-and-backtracking.md) — recursive subset generation is the counterpart to bitmask subset enumeration.
- [Complexity Analysis](01-complexity-analysis.md) — the framework behind the O(log n) and O(n log log n) claims here.
- [Fenwick Tree (Binary Indexed Tree)](16-tries-and-advanced-structures.md#fenwick-tree-binary-indexed-tree) — its index stepping is built on the `i & -i` lowest-set-bit trick.
- [Sqrt(x) — Integer Square Root](06-sorting-and-searching.md#problem-7-sqrtx--integer-square-root) — another integer-math problem where overflow and exactness matter.
- [Hashing](03-hashing.md) — hash-map usage, as opposed to the checksum-style hashing arithmetic discussed here.
- [Web Security](../web-security/README.md) — context for why cryptographic primitives should come from vetted libraries.

---

## Further Reading

- [MDN — Bitwise operators (Expressions and operators)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators#bitwise_operators)
- [MDN — Unsigned right shift (>>>)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Unsigned_right_shift)
- [MDN — Number.MAX_SAFE_INTEGER](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)
- [MDN — BigInt](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt)
- [MDN — Remainder (%)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Remainder)
- [Wikipedia — Two's complement](https://en.wikipedia.org/wiki/Two%27s_complement)
- [Wikipedia — Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
- [Wikipedia — Euclidean algorithm](https://en.wikipedia.org/wiki/Euclidean_algorithm)
- [Wikipedia — Exponentiation by squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring)
