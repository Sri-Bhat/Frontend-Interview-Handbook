# Dynamic Programming

> Dynamic programming is **recursion plus memory**: solve each subproblem once, store the answer, and reuse it — turning exponential recursion trees into linear or polynomial work. Interviewers love DP because it tests whether you can *define a state* precisely, not whether you've memorized solutions. This chapter builds a repeatable 5-step recipe, shows memoization and tabulation side by side, maps the major DP families, and works nine canonical problems in full. DP is the fallback when [Greedy](13-greedy-and-intervals.md) breaks (coin change is the classic case), the simplest DP of all — Kadane's algorithm — lives in [Arrays and Strings](02-arrays-and-strings.md), and the O(n log n) LIS upgrade leans on binary search from [Sorting and Searching](06-sorting-and-searching.md).

## Table of Contents

1. [Quick Summary — Dynamic Programming](#quick-summary--dynamic-programming)
2. [The Two Ingredients, and Memoization vs Tabulation](#the-two-ingredients-and-memoization-vs-tabulation)
3. [The 5-Step DP Recipe](#the-5-step-dp-recipe)
4. [The Major DP Families](#the-major-dp-families)
5. [JavaScript Notes for DP](#javascript-notes-for-dp)
6. [Problem 1: Climbing Stairs](#problem-1-climbing-stairs)
7. [Problem 2: House Robber](#problem-2-house-robber)
8. [Problem 3: Coin Change](#problem-3-coin-change)
9. [Problem 4: Longest Increasing Subsequence](#problem-4-longest-increasing-subsequence)
10. [Problem 5: Longest Common Subsequence](#problem-5-longest-common-subsequence)
11. [Problem 6: Word Break](#problem-6-word-break)
12. [Problem 7: Unique Paths](#problem-7-unique-paths)
13. [Problem 8: Partition Equal Subset Sum](#problem-8-partition-equal-subset-sum)
14. [Problem 9: Edit Distance](#problem-9-edit-distance)
15. [The General Approach: How To Solve Any DP Problem](#the-general-approach-how-to-solve-any-dp-problem)
16. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
17. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
18. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
19. [Key Terms Glossary](#key-terms-glossary)
20. [Related Topics](#related-topics)
21. [Further Reading](#further-reading)

---

## Quick Summary — Dynamic Programming

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Number of ways to..." / "count paths" | 1D or grid DP, sum of subproblem counts | O(n) / O(m·n) |
| "Minimum/maximum cost, coins, steps" | DP with min/max over choices | O(n·choices) |
| "Can you partition / segment / form X?" | Boolean DP over prefixes (Word Break) or over reachable sums (Partition Equal Subset Sum) | O(n²) typical; O(n·target) for subset sum |
| "Longest subsequence / common subsequence" | 1D or 2D subsequence DP | O(n²) or O(m·n) |
| "Rob/skip adjacent", "take or leave each item" | Take/skip DP (knapsack family) | O(n) / O(n·W) |
| "Edit one string into another" | 2D string DP (Edit Distance) | O(m·n) |
| Greedy counterexample found | Fall back to DP | problem-dependent |

The one-sentence version: **DP applies when a problem has overlapping subproblems and optimal substructure — define the state, write the recurrence, nail the base cases, pick an evaluation order, then optimize space.**

---

## The Two Ingredients, and Memoization vs Tabulation

DP is justified by exactly two properties:

- **Overlapping subproblems** — the naive recursion solves the *same* subproblem many times. `fib(5)` calls `fib(3)` twice, `fib(2)` three times; the recursion tree has O(2ⁿ) nodes but only n *distinct* subproblems.
- **Optimal substructure** — the optimal answer is built from optimal answers to subproblems. (Greedy needs this too — the difference is DP *tries every choice* at each step instead of committing to one; see the decision guide in [Greedy and Intervals](13-greedy-and-intervals.md).)

Watch the blowup on climbing stairs (`ways(n) = ways(n−1) + ways(n−2)`):

```text
ways(5)
├── ways(4)
│   ├── ways(3)
│   │   ├── ways(2) ├── ways(1)
│   ├── ways(2)                     ← recomputed
├── ways(3)                         ← recomputed entirely
    ├── ways(2) ├── ways(1)         ← recomputed again
```

Naive recursion: **O(2ⁿ) time**. There are only n distinct inputs — caching them gives **O(n)**. Two ways to cache:

**Memoization (top-down)** — keep the natural recursion, add a cache checked on entry:

```js
function climbMemo(n, memo = new Map()) {
  if (n <= 2) return n;
  if (memo.has(n)) return memo.get(n);
  const result = climbMemo(n - 1, memo) + climbMemo(n - 2, memo);
  memo.set(n, result);
  return result;
}
```

**Tabulation (bottom-up)** — kill the recursion entirely; fill a table from base cases upward:

```js
function climbTab(n) {
  if (n <= 2) return n;
  const dp = new Array(n + 1);
  dp[1] = 1;
  dp[2] = 2;
  for (let i = 3; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  return dp[n];
}
```

| | Memoization (top-down) | Tabulation (bottom-up) |
|---|---|---|
| Structure | Recursion + cache | Explicit loop + table |
| Computes | Only subproblems actually needed | Every subproblem in range |
| Deriving it | Easier — mirrors the recurrence directly | Needs correct evaluation order |
| JS hazard | **Stack overflow** for large n (~10⁴ frames; ≈8,000 for these functions in Node 24) | None — iterative |
| Space optimization | Hard | Easy — keep only recent rows |

Interview strategy: **derive the recurrence as memoized recursion (it's the natural way to think), then convert to tabulation if n is large or the interviewer asks for space optimization.**

---

## The 5-Step DP Recipe

Every DP problem in this chapter follows the same skeleton:

1. **Define the state** — what does `dp[i]` (or `dp[i][j]`) *mean*, in one precise English sentence? This is 80% of the work. "`dp[i]` = minimum coins to make amount `i`." If you can't state it, you can't code it.
2. **Write the recurrence** — express `dp[i]` in terms of smaller states, enumerating every *last choice*: "the last coin used was `c`, so `dp[i] = 1 + dp[i − c]`, minimized over all `c`."
3. **Set the base cases** — the smallest states with known answers (`dp[0] = 0`), plus the "impossible" sentinel (`Infinity`, `false`, …).
4. **Pick the evaluation order** — ensure every state is computed *after* the states it depends on. 1D: left to right. 2D: usually row by row. (Memoization sidesteps this — the recursion finds the order for you.)
5. **Optimize space** — if `dp[i]` only reads `dp[i−1]` (or row `i` only reads row `i−1`), collapse the table to two variables or one rolling row. Do this *last*, after the full-table version works.

---

## The Major DP Families

| Family | One-line description | Worked here |
|---|---|---|
| **1D DP** | State is a single index/amount; answer at `dp[n]` | Climbing Stairs, House Robber |
| **2D / grid DP** | State is a cell; transitions from neighbors | Unique Paths |
| **Knapsack — 0/1** | Each item used at most once; iterate amounts *downward* (or add an item dimension) | House Robber is a disguised 0/1 take/skip; Partition Equal Subset Sum is the textbook 1D 0/1 knapsack |
| **Knapsack — unbounded** | Items reusable; iterate amounts upward | Coin Change |
| **Subsequence DP** | State over prefixes, elements kept or dropped | LIS, LCS |
| **String DP** | 2D over prefixes of two strings, or 1D over one string's prefixes | Word Break (1D over prefixes); Edit Distance (2D, same shape as LCS with substitute/insert/delete transitions) |
| **Interval DP** | State is a range `[i, j]`, solved shortest-range first | concept only — below |
| **Tree DP** | State per node computed from children via post-order DFS | concept only — below |

**Interval DP in one paragraph.** When the answer for a range depends on *where you split or what you process last* inside it, the state is `dp[i][j]` = best answer for the subarray `i..j`, filled in increasing range length. Burst Balloons is the showcase: popping balloon `k` **last** in `(i, j)` earns `nums[i]·nums[k]·nums[j]` plus the already-independent subranges `dp[i][k] + dp[k][j]` — choosing the *last* action (not the first) is what makes the subproblems independent. O(n³) time, O(n²) space; recognize the shape, derive it live if asked.

**Tree DP in one paragraph.** Each node returns a small tuple of answers for its subtree, combined from children in post-order. House Robber III (houses on a binary tree, no robbing parent+child) sketches as: each node returns `[ifRobbed, ifSkipped]` where `ifRobbed = node.val + left[1] + right[1]` and `ifSkipped = max(left) + max(right)`; answer is `max` at the root. One DFS, O(n) time, O(height) stack — see [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md) for traversal mechanics.

---

## JavaScript Notes for DP

- **Recursion depth limits favor tabulation.** JS engines cap call stacks around ~10⁴ frames (about 8,000 for the memoized climbing-stairs functions in Node 24; the exact limit depends on engine and frame size) and there's no reliable tail-call optimization — memoized recursion on `n = 10⁵` throws `RangeError: Maximum call stack size exceeded`. For large n, tabulate.
- **Table initialization:** `Array.from({ length: rows }, () => new Array(cols).fill(0))` builds a 2D table safely. The classic bug is `new Array(rows).fill(new Array(cols))` — every row is the **same array object**, and writing one cell writes the whole column.
- **Memo keys for multi-argument states:** a `Map` keyed by a composite string — `memo.set(`${i},${j}`, value)` — is the idiomatic cache for `(i, j)` states. Plain objects coerce keys to strings anyway; `Map` makes it explicit and iterates faster for big caches.
- **`Infinity` is a clean "impossible" sentinel** — it survives `Math.min` arithmetic (`Infinity + 1 === Infinity`), so unreachable states never masquerade as answers.
- **Counting problems overflow:** path/way counts grow fast; past `Number.MAX_SAFE_INTEGER` (≈9×10¹⁵) switch to `BigInt` or apply the modulus the problem specifies.

---

## Problem 1: Climbing Stairs

**Problem statement:** You climb a staircase of `n` steps, taking 1 or 2 steps at a time. How many distinct ways can you reach the top?

```text
Input:  n = 5
Output: 8
Explanation: ways(n) follows 1, 2, 3, 5, 8 — the Fibonacci pattern.
```

**Brute force:** Recurse on both choices at every step: `ways(n) = ways(n−1) + ways(n−2)` with no caching — O(2ⁿ) time, O(n) stack. Unusable past n ≈ 40.

**Approach:** **State:** `dp[i]` = ways to reach step `i`. **Recurrence:** the last move was a 1-step from `i−1` or a 2-step from `i−2`, so `dp[i] = dp[i−1] + dp[i−2]`. **Base cases:** `dp[1] = 1`, `dp[2] = 2`. This *is* Fibonacci. All three implementations below are the same recurrence at increasing levels of optimization — present them in this order in an interview:

```js
// 1) Memoization — O(n) time, O(n) space (cache + stack)
function climbStairsMemo(n, memo = new Map()) {
  if (n <= 2) return n;
  if (memo.has(n)) return memo.get(n);
  const ways = climbStairsMemo(n - 1, memo) + climbStairsMemo(n - 2, memo);
  memo.set(n, ways);
  return ways;
}

// 2) Tabulation — O(n) time, O(n) space, no recursion
function climbStairsTab(n) {
  if (n <= 2) return n;
  const dp = new Array(n + 1);
  dp[1] = 1;
  dp[2] = 2;
  for (let i = 3; i <= n; i++) {
    dp[i] = dp[i - 1] + dp[i - 2];
  }
  return dp[n];
}

// 3) Two variables — O(n) time, O(1) space
function climbStairs(n) {
  if (n <= 2) return n;
  let prev = 1;  // dp[i-2]
  let curr = 2;  // dp[i-1]
  for (let i = 3; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}
```

**Trace:** `n = 5`, two-variable version:

| i | prev | curr |
|---|---|---|
| (init) | 1 | 2 |
| 3 | 2 | 3 |
| 4 | 3 | 5 |
| 5 | 5 | 8 |

Answer: **8** ✓ (matches dp table `[_, 1, 2, 3, 5, 8]`)

**Complexity:** O(n) time for all three; space O(n) → O(n) → **O(1)** as you optimize.

**Edge cases:**
- `n = 1` → 1, `n = 2` → 2 — the base cases, hit before any loop.
- Large n (≥ 78) exceeds `Number.MAX_SAFE_INTEGER` — mention BigInt if asked.
- Large n with memoization risks stack overflow — the tabulated/O(1) versions don't.

---

## Problem 2: House Robber

**Problem statement:** Houses on a street hold `nums[i]` cash each. You can't rob two **adjacent** houses. Maximize the total you rob.

```text
Input:  nums = [2,7,9,3,1]
Output: 12
Explanation: rob houses 0, 2, 4 → 2 + 9 + 1 = 12.
```

**Brute force:** At each house, branch on rob-it (skip the next) vs skip-it — O(2ⁿ). Memoizing by index gives O(n) immediately, which is the hint this is a take/skip DP.

**Approach:** **State:** `dp[i]` = max loot from the first `i + 1` houses. **Recurrence:** at house `i`, either **skip** it (`dp[i−1]`) or **take** it, which forbids house `i−1` (`nums[i] + dp[i−2]`) — so `dp[i] = max(dp[i−1], nums[i] + dp[i−2])`. Only two previous states are read, so two rolling variables suffice. This take/skip shape is the 0/1 knapsack decision in its purest form.

```js
function rob(nums) {
  let skipPrev = 0; // best up to i-2
  let best = 0;     // best up to i-1
  for (const money of nums) {
    const withCurrent = skipPrev + money;
    skipPrev = best;
    best = Math.max(best, withCurrent);
  }
  return best;
}
```

**Trace:** `nums = [2,7,9,3,1]`

| money | withCurrent = skipPrev + money | skipPrev (new) | best (new) |
|---|---|---|---|
| 2 | 0 + 2 = 2 | 0 | max(0, 2) = 2 |
| 7 | 0 + 7 = 7 | 2 | max(2, 7) = 7 |
| 9 | 2 + 9 = 11 | 7 | max(7, 11) = 11 |
| 3 | 7 + 3 = 10 | 11 | max(11, 10) = 11 |
| 1 | 11 + 1 = 12 | 11 | max(11, 12) = 12 |

Answer: **12** ✓ (= 2 + 9 + 1, full dp table `[2, 7, 11, 11, 12]`)

**Complexity:** O(n) time — one pass; O(1) space — two variables.

**Edge cases:**
- Empty array → 0; single house → its value.
- Two houses → max of the two, not the sum.
- All equal values like `[5,5,5,5]` → take alternating houses (10).
- The circular variant (House Robber II) runs this twice — once excluding the first house, once excluding the last.

---

## Problem 3: Coin Change

**Problem statement:** Given coin denominations (unlimited supply of each) and a target `amount`, return the **fewest coins** that sum to `amount`, or `−1` if impossible.

```text
Input:  coins = [1,3,4], amount = 6
Output: 2
Explanation: 3 + 3. Greedy (largest first) picks 4 + 1 + 1 = 3 coins — wrong.
```

**Brute force:** Recursively try every coin at every step — O(coinsᵃᵐᵒᵘⁿᵗ). And the tempting shortcut — **greedy, largest coin first — is simply incorrect** for arbitrary denominations: for `[1,3,4]` making 6, taking the 4 forces `4+1+1` (3 coins) when `3+3` (2 coins) wins. This is the canonical greedy-vs-DP boundary flagged in [Greedy and Intervals](13-greedy-and-intervals.md); the greedy-choice property fails because taking the biggest coin can ruin the remainder.

**Approach:** **State:** `dp[a]` = fewest coins to make amount `a`. **Recurrence:** the *last* coin used was some `c`, so `dp[a] = 1 + min(dp[a − c])` over all coins `c ≤ a`. **Base case:** `dp[0] = 0`; initialize everything else to `Infinity` (unreachable). Evaluate amounts in increasing order. Because coins are reusable, this is **unbounded knapsack** — amounts iterate upward so a coin may contribute multiple times (0/1 knapsack would iterate downward to prevent reuse).

```js
function coinChange(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;

  for (let a = 1; a <= amount; a++) {
    for (const coin of coins) {
      if (coin <= a && dp[a - coin] + 1 < dp[a]) {
        dp[a] = dp[a - coin] + 1;
      }
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}
```

**Trace:** `coins = [1,3,4]`, `amount = 6` — filled table:

| a | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| dp[a] | 0 | 1 | 2 | 1 | 1 | 2 | **2** |

Spot-checks: `dp[5] = min(dp[4], dp[2], dp[1]) + 1 = min(1, 2, 1) + 1 = 2` (4+1); `dp[6] = min(dp[5], dp[3], dp[2]) + 1 = min(2, 1, 2) + 1 = 2` (3+3). Answer: **2** ✓

**Complexity:** O(amount × coins) time — each cell scans every coin; O(amount) space for the table.

**Edge cases:**
- `amount = 0` → 0 coins (empty sum).
- Impossible targets, e.g. `coins = [2]`, `amount = 3` → `dp[3]` stays `Infinity` → −1.
- A coin larger than `amount` is harmlessly skipped by `coin <= a`.
- Duplicate denominations in the input don't break correctness, just waste iterations.

---

## Problem 4: Longest Increasing Subsequence

**Problem statement:** Return the length of the longest **strictly increasing subsequence** (not necessarily contiguous) of `nums`.

```text
Input:  nums = [10,9,2,5,3,7,101,18]
Output: 4
Explanation: [2,3,7,101] (also [2,5,7,101] and [2,3,7,18]).
```

**Brute force:** Enumerate all 2ⁿ subsequences and keep the longest increasing one — O(2ⁿ · n).

**Approach (O(n²) DP):** **State:** `dp[i]` = length of the longest increasing subsequence **ending exactly at** index `i`. **Recurrence:** extend any earlier subsequence whose tail is smaller — `dp[i] = 1 + max(dp[j])` over `j < i` with `nums[j] < nums[i]` (or just 1 if none). The answer is `max(dp)`, not `dp[n−1]` — the LIS can end anywhere.

```js
function lengthOfLISQuadratic(nums) {
  if (nums.length === 0) return 0;
  const dp = new Array(nums.length).fill(1);
  let longest = 1;
  for (let i = 1; i < nums.length; i++) {
    for (let j = 0; j < i; j++) {
      if (nums[j] < nums[i] && dp[j] + 1 > dp[i]) {
        dp[i] = dp[j] + 1;
      }
    }
    longest = Math.max(longest, dp[i]);
  }
  return longest;
}
```

**Approach (O(n log n) — patience/tails):** Maintain `tails`, where `tails[k]` is the **smallest possible tail** of any increasing subsequence of length `k + 1`. `tails` is always sorted, so for each number, **binary-search** (see [Sorting and Searching](06-sorting-and-searching.md)) for the first element `>= num` and overwrite it — or append if the number beats every tail. Overwriting with a smaller tail keeps future options maximally open; appending means a strictly longer subsequence exists. `tails.length` is the LIS length (`tails` itself is *not* an actual LIS — only its length is meaningful).

```js
function lengthOfLIS(nums) {
  const tails = []; // tails[k] = smallest tail of an increasing subsequence of length k+1
  for (const num of nums) {
    let lo = 0;
    let hi = tails.length; // find leftmost index with tails[index] >= num
    while (lo < hi) {
      const mid = (lo + hi) >> 1;
      if (tails[mid] < num) lo = mid + 1;
      else hi = mid;
    }
    tails[lo] = num; // overwrite, or append when lo === tails.length
  }
  return tails.length;
}
```

**Trace:** `nums = [10,9,2,5,3,7,101,18]` — O(n²) dp table: `[1, 1, 1, 2, 2, 3, 4, 4]` → max **4**. Tails version:

| num | binary search lands at | tails after |
|---|---|---|
| 10 | 0 (append) | [10] |
| 9 | 0 (replace 10) | [9] |
| 2 | 0 (replace 9) | [2] |
| 5 | 1 (append) | [2, 5] |
| 3 | 1 (replace 5) | [2, 3] |
| 7 | 2 (append) | [2, 3, 7] |
| 101 | 3 (append) | [2, 3, 7, 101] |
| 18 | 3 (replace 101) | [2, 3, 7, 18] |

`tails.length` = **4** ✓

**Complexity:** O(n²) time / O(n) space for the DP; **O(n log n) time / O(n) space** for tails — n binary searches over an array that never exceeds n.

**Edge cases:**
- Empty array → 0; single element → 1.
- Strictly decreasing input `[5,4,3,2,1]` → 1 (tails keeps shrinking its single slot).
- Duplicates: for *strictly* increasing LIS, equal values must **replace**, not extend — the `tails[mid] < num` comparison (lower bound) handles this; switching to `<=` would give the non-decreasing variant.
- Already-sorted input → n, with tails just appending each time.

---

## Problem 5: Longest Common Subsequence

**Problem statement:** Given two strings, return the length of their longest **common subsequence** — characters in order in both strings, not necessarily contiguous.

```text
Input:  text1 = "abcde", text2 = "ace"
Output: 3
Explanation: "ace" appears (non-contiguously) in both.
```

**Brute force:** Compare all 2ᵐ subsequences of one string against the other — exponential. The recursive formulation (`match → 1 + lcs of both prefixes shrunk; mismatch → max of shrinking either`) has only m·n distinct states, which is the DP.

**Approach:** **State:** `dp[i][j]` = LCS length of the first `i` chars of `text1` and the first `j` chars of `text2`. **Recurrence:** if the last characters match, they extend the LCS of both shorter prefixes — `dp[i][j] = dp[i−1][j−1] + 1`; otherwise drop one character from either string — `dp[i][j] = max(dp[i−1][j], dp[i][j−1])`. **Base cases:** row 0 and column 0 are all 0 (empty prefix). Row `i` reads only row `i−1`, so the m×n table collapses to **two rolling rows**.

```js
// Full table — clearest for interviews
function longestCommonSubsequence(text1, text2) {
  const m = text1.length;
  const n = text2.length;
  const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (text1[i - 1] === text2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  return dp[m][n];
}

// Rolling two rows — O(min side) space if you put the shorter string on columns
function longestCommonSubsequenceRolling(text1, text2) {
  const n = text2.length;
  let prevRow = new Array(n + 1).fill(0);
  let currRow = new Array(n + 1).fill(0);

  for (let i = 1; i <= text1.length; i++) {
    for (let j = 1; j <= n; j++) {
      currRow[j] = text1[i - 1] === text2[j - 1]
        ? prevRow[j - 1] + 1
        : Math.max(prevRow[j], currRow[j - 1]);
    }
    [prevRow, currRow] = [currRow, prevRow]; // swap, reuse buffers
  }
  return prevRow[n];
}
```

**Trace:** `"abcde"` vs `"ace"` — filled table (rows = prefixes of "abcde", cols = prefixes of "ace"):

| | "" | a | c | e |
|---|---|---|---|---|
| **""** | 0 | 0 | 0 | 0 |
| **a** | 0 | 1 | 1 | 1 |
| **b** | 0 | 1 | 1 | 1 |
| **c** | 0 | 1 | 2 | 2 |
| **d** | 0 | 1 | 2 | 2 |
| **e** | 0 | 1 | 2 | **3** |

Diagonal +1 fires at (a,a), (c,c), (e,e); everything else is a max of up/left. Answer: **3** ✓

**Complexity:** O(m·n) time — every cell computed once; O(m·n) space, or **O(min(m, n))** with rolling rows.

**Edge cases:**
- Either string empty → 0 (the base row/column).
- Identical strings → their full length (the diagonal fires every step).
- No common characters, e.g. `"abc"` vs `"xyz"` → 0.
- To recover the actual subsequence (not just length), keep the full table and backtrack from `dp[m][n]` — rolling rows forfeit this.

(Edit distance is the same 2D prefix table with three transitions — replace `dp[i−1][j−1]` (+1 only on mismatch), delete `dp[i−1][j]` (+1), insert `dp[i][j−1]` (+1) — worked in full as [Problem 9](#problem-9-edit-distance).)

---

## Problem 6: Word Break

**Problem statement:** Given a string `s` and a dictionary of words, return `true` if `s` can be segmented into a sequence of one or more dictionary words (words may be reused).

```text
Input:  s = "leetcode", wordDict = ["leet","code"]
Output: true          ("leet" + "code")
```

**Brute force:** Try every dictionary word at every position recursively — O(2ⁿ) worst case on inputs like `"aaaa…b"` with dict `["a","aa","aaa"]`, where the same suffix is re-solved exponentially many times.

**Approach:** **State:** `dp[i]` = can the **prefix** `s[0..i)` (first `i` characters) be segmented? **Recurrence:** the prefix of length `i` is breakable if some earlier breakable prefix `j` is followed by a dictionary word: `dp[i] = OR over j < i of (dp[j] AND s.slice(j, i) ∈ dict)`. **Base case:** `dp[0] = true` (empty prefix). Put the dictionary in a `Set` for O(1) membership (see [Hashing](03-hashing.md)), and skip inner iterations early once `dp[i]` turns true.

```js
function wordBreak(s, wordDict) {
  const words = new Set(wordDict);
  const maxLen = Math.max(...wordDict.map((w) => w.length));
  const dp = new Array(s.length + 1).fill(false);
  dp[0] = true; // empty prefix is trivially segmentable

  for (let i = 1; i <= s.length; i++) {
    // only look back at most maxLen characters — longer slices can't be words
    for (let j = Math.max(0, i - maxLen); j < i; j++) {
      if (dp[j] && words.has(s.slice(j, i))) {
        dp[i] = true;
        break;
      }
    }
  }
  return dp[s.length];
}
```

**Trace:** `s = "leetcode"`, dict = {leet, code} (maxLen = 4):

| i | prefix | winning split (dp[j] ✓ and s[j..i) in dict) | dp[i] |
|---|---|---|---|
| 1–3 | "l", "le", "lee" | none | false |
| 4 | "leet" | j = 0: dp[0] ✓, "leet" ∈ dict | **true** |
| 5–7 | "leetc", "leetco", "leetcod" | none ("c", "co", "cod", "etc"… not words) | false |
| 8 | "leetcode" | j = 4: dp[4] ✓, "code" ∈ dict | **true** |

`dp[8]` = **true** ✓

**Complexity:** O(n · maxLen · L) time — n positions, up to maxLen lookbacks, each slicing/hashing up to L = maxLen chars; O(n) space for the table (plus the word Set).

**Edge cases:**
- `s` fully consumed by one dictionary word → true via `j = 0` directly.
- Reused words: `"aaaa"` with `["a"]` → true; the recurrence naturally allows repetition.
- Breakable pieces that don't tile the *whole* string — `"cars"` with `["car","ca","rs"]` → true via "ca"+"rs", but `"carz"` → false; only `dp[n]` matters, not intermediate trues.
- Empty dictionary → `Math.max(...[])` is `-Infinity`, which makes the inner loop start at `Infinity` and never run, so the function returns `false` for any non-empty `s` without a guard. Note that spreading a very large dictionary into `Math.max(...)` can itself throw `RangeError` (≈200k words in Node 24) — use `reduce` in that case.

---

## Problem 7: Unique Paths

**Problem statement:** A robot starts at the top-left of an `m × n` grid and moves only **right or down**. How many distinct paths reach the bottom-right?

```text
Input:  m = 3, n = 7
Output: 28
```

**Brute force:** Recurse on both moves from every cell — O(2^(m+n)). (There's also a closed form — the answer is the binomial coefficient C(m+n−2, m−1) — but the DP is what interviews are testing.)

**Approach:** **State:** `dp[r][c]` = number of paths reaching cell `(r, c)`. **Recurrence:** every path arrives from above or from the left — `dp[r][c] = dp[r−1][c] + dp[r][c−1]`. **Base cases:** the entire first row and first column are 1 (only one straight-line way). Fill row by row. **Space optimization:** row `r` reads only row `r−1`, and within a row only the cell to the left — so a **single 1D array** works: `dp[c] += dp[c−1]`, where `dp[c]` still holds the value from the previous row (the "from above" term) at the moment it's updated.

```js
// Full grid — O(m·n) space
function uniquePathsGrid(m, n) {
  const dp = Array.from({ length: m }, () => new Array(n).fill(1)); // first row/col stay 1
  for (let r = 1; r < m; r++) {
    for (let c = 1; c < n; c++) {
      dp[r][c] = dp[r - 1][c] + dp[r][c - 1];
    }
  }
  return dp[m - 1][n - 1];
}

// Rolling 1D array — O(n) space
function uniquePaths(m, n) {
  const dp = new Array(n).fill(1); // row 0: one path to each cell
  for (let r = 1; r < m; r++) {
    for (let c = 1; c < n; c++) {
      dp[c] += dp[c - 1]; // dp[c] = (from above, old value) + (from left, new value)
    }
  }
  return dp[n - 1];
}
```

**Trace:** a 3×3 grid (small enough to verify fully):

| | c=0 | c=1 | c=2 |
|---|---|---|---|
| **r=0** | 1 | 1 | 1 |
| **r=1** | 1 | 2 | 3 |
| **r=2** | 1 | 3 | **6** |

Spot-check: `dp[2][2] = dp[1][2] + dp[2][1] = 3 + 3 = 6` ✓. For m=3, n=7 the bottom row fills to `[1, 3, 6, 10, 15, 21, 28]` → **28** ✓ (matches C(8, 2) = 28).

**Complexity:** O(m·n) time — each cell once; O(m·n) space for the grid, **O(n)** with the rolling array (iterate over the shorter dimension for O(min(m, n))).

**Edge cases:**
- `m = 1` or `n = 1` → exactly 1 path (the loops never run; the fill(1) is the answer).
- Large grids overflow `Number.MAX_SAFE_INTEGER` — e.g. C(60, 30) ≈ 1.18×10¹⁷; use BigInt when dimensions are big.
- The "Unique Paths II" variant adds obstacles: an obstacle cell gets `dp = 0`, and the first row/column stop propagating 1s past an obstacle.

---

## Problem 8: Partition Equal Subset Sum

**Problem statement:** Given an array of **positive** integers `nums`, return `true` if it can be split into two subsets with **equal sums**.

```text
Input:  nums = [1,5,11,5]
Output: true
Explanation: [1,5,5] and [11] both sum to 11.

Input:  nums = [1,2,3,5]
Output: false         (total 11 is odd — no equal split exists)
```

**Brute force:** Try all 2ⁿ ways to assign each number to a side and check whether some subset sums to half the total — O(2ⁿ · n).

**Approach:** If the total is odd the answer is immediately `false`. Otherwise the question becomes: *is there a subset that sums to `target = total / 2`?* (The rest then sums to `target` too.) That is **0/1 knapsack** in boolean form. **State:** `dp[s]` = can some subset of the numbers seen so far sum to exactly `s`. **Recurrence:** for each new number `num`, `dp[s] = dp[s] OR dp[s − num]` — either skip `num`, or take it on top of a subset summing to `s − num`. **Base case:** `dp[0] = true` (the empty subset). Because row *k* of the conceptual 2D table (`items 0..k` × `sums`) only reads row *k − 1*, one 1D array suffices — **provided you iterate `s` downward**, so `dp[s − num]` is still the value from *before* `num` was considered.

```js
function canPartition(nums) {
  const total = nums.reduce((a, b) => a + b, 0);
  if (total % 2 !== 0) return false;
  const target = total / 2;

  const dp = new Array(target + 1).fill(false);
  dp[0] = true;
  for (const num of nums) {
    for (let s = target; s >= num; s--) { // DOWNWARD: each num is used at most once
      if (dp[s - num]) dp[s] = true;
    }
  }
  return dp[target];
}
```

**What goes wrong with forward iteration.** Flip the inner loop to ascend and `dp[s − num]` may already include `num` itself from this very pass — the same number gets used again and again. The array silently turns into an **unbounded** knapsack (the Coin Change loop direction):

```js
function canPartitionForward(nums) { // WRONG — for demonstration only
  const total = nums.reduce((a, b) => a + b, 0);
  if (total % 2 !== 0) return false;
  const target = total / 2;

  const dp = new Array(target + 1).fill(false);
  dp[0] = true;
  for (const num of nums) {
    for (let s = num; s <= target; s++) { // UPWARD: num can be reused
      if (dp[s - num]) dp[s] = true;
    }
  }
  return dp[target];
}
```

For `nums = [2,6]` the total is 8, so `target = 4`. The correct answer is `false` (the only splits are `{2}|{6}` and `{}|{2,6}`), but the forward loop sets `dp[2] = true` and then, still in the same pass, `dp[4] = dp[2]` — using the single `2` twice — and returns `true`.

**Trace:** `nums = [1,5,11,5]`, total 22, `target = 11`. Reachable sums (`dp[s] = true`) after each number, downward loop:

| After number | Sums with `dp[s] = true` |
|---|---|
| (init) | {0} |
| 1 | {0, 1} |
| 5 | {0, 1, 5, 6} |
| 11 | {0, 1, 5, 6, 11} |
| 5 | {0, 1, 5, 6, 10, 11} |

`dp[11]` = **true** ✓ (`11` alone, or `1 + 5 + 5`). Forward trace on `[2,6]` (target 4): after `2` → {0, 2, 4} (the bug: 4 = 2 + 2); after `6` → unchanged (6 > target) → `dp[4]` = true, which is wrong.

**Complexity:** O(n · target) time — each number sweeps the sums array once; O(target) space. This is *pseudo-polynomial*: it is polynomial in the numeric value of `target`, not in the input's bit length.

**Edge cases:**
- Odd total → `false` before any DP.
- Empty array → `true` (total 0, `target = 0`, `dp[0]` is already true; both sides are empty).
- Single positive element → `false` (the other side would be empty with sum 0).
- A number larger than `target` is never usable — its inner loop (`s >= num`) doesn't run, and the answer is correctly `false` when it exists.
- Zeros are harmless (`dp[s] = dp[s − 0]` is a no-op).

---

## Problem 9: Edit Distance

**Problem statement:** Given strings `word1` and `word2`, return the **minimum number of operations** to convert `word1` into `word2`. Allowed operations: **insert** a character, **delete** a character, or **replace** a character.

```text
Input:  word1 = "horse", word2 = "ros"
Output: 3
Explanation: horse → rorse (replace 'h' with 'r')
             rorse → rose  (delete 'r')
             rose  → ros   (delete 'e')
```

**Brute force:** Recurse on the first mismatching position, branching into the three operations — O(3^(m+n)) in the worst case, since the same `(i, j)` suffix pairs are re-solved many times. Only `m · n` distinct pairs exist, which is the DP.

**Approach:** Same 2D prefix table as LCS. **State:** `dp[i][j]` = minimum operations to turn the first `i` characters of `word1` into the first `j` characters of `word2`. **Recurrence:** look at the last characters.
- If `word1[i−1] === word2[j−1]` they already agree: `dp[i][j] = dp[i−1][j−1]` (no operation needed).
- Otherwise take the cheapest of three, each costing 1: **replace** (`dp[i−1][j−1] + 1`), **delete** `word1[i−1]` (`dp[i−1][j] + 1`), or **insert** `word2[j−1]` at the end (`dp[i][j−1] + 1`).

**Base cases:** `dp[i][0] = i` (delete all `i` characters) and `dp[0][j] = j` (insert all `j` characters). Row *i* reads only row *i − 1* and the cell to its left, so the table collapses to one rolling row.

```js
// Full table — clearest, and lets you backtrack the actual operations
function minDistance(word1, word2) {
  const m = word1.length;
  const n = word2.length;
  const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));

  for (let i = 0; i <= m; i++) dp[i][0] = i; // delete i characters
  for (let j = 0; j <= n; j++) dp[0][j] = j; // insert j characters

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (word1[i - 1] === word2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1];
      } else {
        dp[i][j] = 1 + Math.min(
          dp[i - 1][j - 1], // replace
          dp[i - 1][j],     // delete
          dp[i][j - 1]      // insert
        );
      }
    }
  }
  return dp[m][n];
}

// Rolling row — O(n) space
function minDistanceRolling(word1, word2) {
  const n = word2.length;
  let prev = Array.from({ length: n + 1 }, (_, j) => j); // row 0: insert j characters

  for (let i = 1; i <= word1.length; i++) {
    const curr = new Array(n + 1);
    curr[0] = i; // delete i characters
    for (let j = 1; j <= n; j++) {
      curr[j] = word1[i - 1] === word2[j - 1]
        ? prev[j - 1]
        : 1 + Math.min(prev[j - 1], prev[j], curr[j - 1]);
    }
    prev = curr;
  }
  return prev[n];
}
```

**Trace:** `"horse"` → `"ros"` — filled table (rows = prefixes of `"horse"`, columns = prefixes of `"ros"`):

| | "" | r | o | s |
|---|---|---|---|---|
| **""** | 0 | 1 | 2 | 3 |
| **h** | 1 | 1 | 2 | 3 |
| **o** | 2 | 2 | 1 | 2 |
| **r** | 3 | 2 | 2 | 2 |
| **s** | 4 | 3 | 3 | 2 |
| **e** | 5 | 4 | 4 | **3** |

Spot-checks: `dp[1][1]` ("h" vs "r", mismatch) = 1 + min(0, 1, 1) = 1 (replace); `dp[2][2]` ("ho" vs "ro", `o = o`) = `dp[1][1]` = 1; `dp[5][3]` ("horse" vs "ros", `e ≠ s`) = 1 + min(`dp[4][2]` = 3, `dp[4][3]` = 2, `dp[5][2]` = 4) = **3** ✓.

**Complexity:** O(m·n) time — every cell is computed once in O(1); O(m·n) space for the full table, **O(n)** for the rolling row (put the shorter string on the columns for O(min(m, n))).

**Edge cases:**
- Both strings empty → 0.
- One string empty → the other's length (the base row/column).
- Identical strings → 0 (the diagonal copies every step).
- Completely different strings of equal length → that length (all replacements); different lengths → at least the length difference.
- Unlike LCS, a match **doesn't** need a `max` — copying the diagonal is already optimal — but a mismatch must consider all three operations; forgetting one (usually replace) gives answers that are too high.
- The rolling version cannot reconstruct *which* operations were used; keep the full table and backtrack from `dp[m][n]` for that.

---

## The General Approach: How To Solve Any DP Problem

1. **Confirm DP is warranted** — look for "count ways", "min/max over sequences of choices", or a greedy idea you just broke with a counterexample (see [Greedy and Intervals](13-greedy-and-intervals.md)).
2. **Write the brute-force recursion first** — the decision at each step ("take or skip", "which coin last", "match or drop") *is* the recurrence; don't try to conjure the table from thin air.
3. **Name the state precisely** — one English sentence per dimension. If the sentence needs "and also…", you may need another dimension.
4. **Derive recurrence + base cases from the recursion** — each recursive branch becomes a term; each recursion-stopper becomes a base case (don't forget the `Infinity`/`false` sentinel for impossible states).
5. **Memoize to validate, then tabulate** — a `Map` cache proves the recurrence correct; convert to loops when n is large or space optimization is coming.
6. **Trace a tiny example by hand** — a 3–5 cell table catches off-by-one and base-case bugs before you run anything.
7. **Optimize space last** — identify which previous rows/cells the recurrence actually reads; collapse to variables or a rolling row only after the full version passes.

## Common Mistakes and Pitfalls

1. **Vague state definitions.** "`dp[i]` is the answer for i" is not a definition. Is it the best *ending at* i (LIS) or best *among the first* i (House Robber)? The two need different final answers (`max(dp)` vs `dp[n−1]`).
2. **Wrong loop order for knapsack variants.** Unbounded (Coin Change): amounts ascend so coins can repeat. 0/1 (each item once): iterate capacity **descending** per item, or you'll silently reuse items (demonstrated in [Problem 8](#problem-8-partition-equal-subset-sum)).
3. **`new Array(m).fill(new Array(n))`** — one shared row object; writing `dp[1][2]` writes every row's column 2. Use `Array.from({ length: m }, () => new Array(n).fill(0))`.
4. **Returning the wrong cell.** LIS's answer is `max(dp)`, not `dp[n−1]`. Off-by-one between "length i prefix" and "index i" tables (`dp[n]` vs `dp[n−1]`) is the most common DP bug in practice.
5. **Memoized recursion on huge inputs.** JS stack limits (~10⁴ frames) turn a correct top-down solution into a `RangeError`. Tabulate for large n.
6. **Forgetting the impossible sentinel.** Coin Change initialized to 0 instead of `Infinity` makes the `dp[a − coin] + 1 < dp[a]` test never fire, so every amount — including unreachable ones — reports 0 coins. Sentinels must never win a `min`.
7. **Space-optimizing before the full table works** — rolling arrays overwrite exactly the values you'd need for debugging; get the 2D version correct first.
8. **Reaching for DP when greedy suffices.** Jump Game II has an O(n²) DP and an O(n) greedy; stating both and picking the greedy shows judgment, not just pattern-matching.

## Rapid-Fire Interview Q&A

**Q: What two properties must a problem have for DP to apply?**
Overlapping subproblems (the naive recursion recomputes the same states) and optimal substructure (optimal answers compose from optimal sub-answers). Without overlap, plain divide-and-conquer suffices.

**Q: Memoization vs tabulation — when do you pick which?**
Memoization is easier to derive and skips unneeded states; tabulation avoids stack-overflow risk in JS and enables rolling-array space optimization. Derive top-down, ship bottom-up for large n.

**Q: Why does greedy fail for coin change but DP succeeds?**
With coins [1,3,4] and amount 6, greedy's 4+1+1 (3 coins) loses to 3+3 (2 coins) — the largest-coin choice ruins the remainder. DP tries *every* last coin per amount, so no choice is ever locked in prematurely.

**Q: How do you cut LIS from O(n²) to O(n log n)?**
Maintain a `tails` array where `tails[k]` is the smallest tail of any increasing subsequence of length k+1; binary-search each element's lower bound and overwrite (or append). The array's length is the answer — though it isn't itself a valid LIS.

**Q: What's the difference between 0/1 and unbounded knapsack in code?**
One loop direction. Unbounded iterates capacity ascending (reuse allowed); 0/1 iterates capacity descending per item so each item is counted at most once. [Partition Equal Subset Sum](#problem-8-partition-equal-subset-sum) shows the failure mode: flipping its loop to ascend turns `[2,6]` into a false "true".

**Q: When can you drop a 2D DP table to one or two rows?**
When the recurrence for row i reads only row i−1 (and already-computed cells of row i) — true for LCS, edit distance, and Unique Paths. You lose the ability to backtrack the actual solution, only the value survives.

**Q: Kadane's algorithm — is that DP?**
Yes — it's `dp[i] = max(nums[i], dp[i−1] + nums[i])` with O(1) rolling state, arguably the simplest useful DP. It's covered in [Arrays and Strings](02-arrays-and-strings.md).

**Q: How do you memoize a function of two arguments in JavaScript?**
A `Map` keyed by a composite string like `` `${i},${j}` `` — or a nested Map for heavy workloads. Plain objects work but coerce keys implicitly; Map is explicit and faster at scale.

## Senior-Level Interview Scenarios

### S1. "You're diffing two very large sequences and the O(n·m) table doesn't fit in memory. What do you do?"

First separate **value** from **solution**. If only the score is needed (similarity, edit distance), a rolling row cuts memory to one or two rows while time stays the same. But the diff itself needs the alignment, and a rolling row discards the information needed to walk back. Options: keep the full table only if it fits; store compact parent choices (a few bits per cell) to reconstruct by walking back from the last cell; or use a **divide-and-conquer approach in the spirit of Hirschberg's algorithm**, which finds a midpoint with rolling rows and recurses on each half, recovering the alignment in linear extra space for a modest constant-factor time increase. If you expect the sequences to be nearly identical, restricting the computation to a band around the diagonal can help. Verify by checking that every variant returns the same value as the full table on small inputs, and that the reconstructed solution is valid.

### S2. "A memoized solver runs inside a long-lived Node service. Months later it's slow and memory keeps growing. Why?"

A module-level `Map` cache never forgets: each distinct state adds an entry, and composite string keys like `` `${i},${j}` `` also allocate a key per entry. In a one-off script that's harmless; in a server it's an unbounded leak that grows with input variety. Fixes: scope the cache to a single call so it's garbage-collected afterwards; bound a shared cache with an eviction policy such as LRU; or tabulate so there's no cache at all. Separately, make sure composite keys are unambiguous: joining arbitrary strings with a comma can collide, so use a delimiter that can't appear in the parts or a structured key. Deep recursion is the other failure mode, since JavaScript's call stack is finite (see the chapter's note), so tabulate or use an explicit stack for large n. Verify with a long-running soak test while watching heap size and cache entry counts, plus a maximum-depth input.

### S3. "The exact DP is infeasible on production inputs. What are your options?"

Start by naming *why* it's infeasible. The subset-sum and knapsack DPs in this chapter are **pseudo-polynomial**: they scale with the numeric value of the target or capacity, not with the number of bits in it, so huge values blow up the table even for few items. Options, in rough order: exploit structure (bounded values, sparse reachable states, or storing only reachable sums in a set); switch to a different exact technique such as meet-in-the-middle for few items; **scale and round** values to shrink one DP dimension, trading a bounded, quantifiable error for speed; or fall back to a heuristic (greedy by ratio, beam search) with no worst-case guarantee. Be explicit with stakeholders about which guarantee you're giving up. Verify by measuring the approximate answer against the exact DP on instances small enough to solve both ways, and track that gap in production.

### S4. "How would you test a DP implementation so you trust it?"

DP bugs are usually off-by-one, base-case and sentinel errors, and they often produce plausible-looking numbers, so spot checks aren't enough. Write the **naive exponential recursion** (no caching) as an oracle and compare it with the DP on every small input you can enumerate, plus randomized ones, keeping values small so ties and duplicates are common. Include edge cases: empty input, a single element, and unreachable targets (the `Infinity` sentinel). Cross-check the memoized, tabulated and space-optimized versions against each other, since an optimization that breaks only the rolling variant is a classic regression. When the function returns a solution rather than a value, check it with a **certificate test**: assert the solution is feasible and its cost equals the reported value. Failing cases should be shrunk and kept as regression tests.

## Key Terms Glossary

- **Dynamic programming (DP)** — solving a problem by combining stored solutions to overlapping subproblems instead of recomputing them.
- **Overlapping subproblems** — the same subproblem appears repeatedly in the naive recursion tree, making caching profitable.
- **Optimal substructure** — an optimal solution contains optimal solutions to its subproblems.
- **Memoization** — top-down caching: recurse naturally, store each result on first computation, return the cache on repeats.
- **Tabulation** — bottom-up evaluation: fill a table from base cases in dependency order, no recursion.
- **State** — the minimal set of parameters that uniquely identifies a subproblem (an index, an amount, a pair of prefix lengths).
- **Recurrence** — the equation expressing a state's answer in terms of smaller states, derived from enumerating the last choice.
- **Rolling array** — space optimization that keeps only the previous row(s) a recurrence actually reads.
- **Knapsack (0/1 / unbounded)** — the take-or-skip family; 0/1 uses each item once, unbounded allows repetition — distinguished by loop direction.
- **Patience sorting / tails array** — the O(n log n) LIS technique tracking the smallest possible tail per subsequence length.

## Related Topics

- [Greedy and Intervals](13-greedy-and-intervals.md) — the cheaper alternative when a greedy-choice property holds, and weighted interval scheduling is where it breaks.
- [Recursion and Backtracking](09-recursion-and-backtracking.md#recursion-fundamentals) — the brute-force recursion that every memoized DP is derived from.
- [Arrays and Strings — Maximum Subarray](02-arrays-and-strings.md#problem-1-maximum-subarray) — Kadane's algorithm, the simplest rolling-state DP.
- [Sorting and Searching — Classic Binary Search](06-sorting-and-searching.md#problem-1-classic-binary-search) — the binary search behind the O(n log n) LIS and weighted interval scheduling.
- [Graphs](12-graphs.md) — DP states and transitions form a graph, and DP over a dependency order mirrors processing a DAG in topological order.
- [Complexity Analysis](01-complexity-analysis.md) — for reasoning about the time and space cost of tables and rolling arrays.

## Further Reading

- [Dynamic programming — Wikipedia](https://en.wikipedia.org/wiki/Dynamic_programming)
- [Memoization — Wikipedia](https://en.wikipedia.org/wiki/Memoization)
- [Knapsack problem — Wikipedia](https://en.wikipedia.org/wiki/Knapsack_problem)
- [Longest increasing subsequence — Wikipedia](https://en.wikipedia.org/wiki/Longest_increasing_subsequence)
- [Longest common subsequence — Wikipedia](https://en.wikipedia.org/wiki/Longest_common_subsequence)
- [Edit distance — Wikipedia](https://en.wikipedia.org/wiki/Edit_distance)
- [Array.from() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from)
- [Map — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [Number.MAX_SAFE_INTEGER — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER)
