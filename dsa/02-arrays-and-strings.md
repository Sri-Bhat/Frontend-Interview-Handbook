# Arrays and Strings

> Arrays and strings are where almost every coding interview starts — they're the default container for every other pattern, and the highest-value questions you'll get tend to live here. This chapter covers the classic array problems every interviewer reaches for (Kadane's maximum subarray, buy/sell stock, merging intervals, in-place rotation, prefix/suffix products), then adds the two tools that unlock a whole family of follow-ups — **prefix sums** and **difference arrays** — and closes with what's genuinely different about **strings** in JavaScript, plus a compact set of **matrix** problems (spiral traversal, in-place rotation, in-place zeroing). Several of these problems lean on patterns covered in their own chapters ([Hashing](03-hashing.md), [Two Pointers](04-two-pointers.md), [Sliding Window](05-sliding-window.md)) — cross-linked inline wherever that connection helps.

## Table of Contents

1. [Quick Summary — Arrays and Strings](#quick-summary--arrays-and-strings)
2. [Problem 1: Maximum Subarray](#problem-1-maximum-subarray)
3. [Problem 2: Best Time to Buy/Sell Stock](#problem-2-best-time-to-buysell-stock)
4. [Problem 3: Merge Intervals](#problem-3-merge-intervals)
5. [Problem 4: Rotate Array](#problem-4-rotate-array)
6. [Problem 5: Product of Array Except Self](#problem-5-product-of-array-except-self)
7. [Prefix Sums and Difference Arrays](#prefix-sums-and-difference-arrays)
8. [Problem 6: Subarray Sum Equals K](#problem-6-subarray-sum-equals-k)
9. [Strings in JavaScript Interviews](#strings-in-javascript-interviews)
10. [Problem 7: Valid Anagram](#problem-7-valid-anagram)
11. [Matrix Problems](#matrix-problems)
12. [Problem 8: Spiral Matrix](#problem-8-spiral-matrix)
13. [Problem 9: Rotate Image](#problem-9-rotate-image)
14. [Problem 10: Set Matrix Zeroes](#problem-10-set-matrix-zeroes)
15. [Recognizing Which Technique an Array Problem Needs](#recognizing-which-technique-an-array-problem-needs)
16. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
17. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
18. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
19. [Key Terms Glossary](#key-terms-glossary)
20. [Related Topics](#related-topics)
21. [Further Reading](#further-reading)

---

## Quick Summary — Arrays and Strings

| Problem | Core technique | Complexity |
|---|---|---|
| Maximum Subarray | Running "extend-or-restart" sum (Kadane's Algorithm) | O(n) time, O(1) space |
| Best Time to Buy/Sell Stock | Running minimum price + running best profit | O(n) time, O(1) space |
| Merge Intervals | Sort by start, then a single merging pass | O(n log n) time, O(n) space |
| Rotate Array | Reverse the whole array, then reverse each half | O(n) time, O(1) space |
| Product of Array Except Self | Prefix products, then suffix products | O(n) time, O(1) extra space |
| Subarray Sum Equals K | Prefix sums + hash map of counts | O(n) time, O(n) space |
| Valid Anagram | Frequency counting | O(n) time, O(k) space |
| Spiral Matrix | Four shrinking boundaries (`top`/`bottom`/`left`/`right`) | O(m·n) time, O(1) extra space |
| Rotate Image | Transpose, then reverse every row | O(n²) time, O(1) space |
| Set Matrix Zeroes | First row/column as in-place markers (+ two flags) | O(m·n) time, O(1) space |

---

## Problem 1: Maximum Subarray

**Problem statement:** Given an array of integers (positive, negative, or zero), find the contiguous subarray with the largest sum, and return that sum.

```text
Input:  nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
Output: 6                      // subarray [4, -1, 2, 1]
```

**Brute force:** check the sum of every possible subarray — O(n²) (or O(n³) if you recompute each sum from scratch instead of extending the previous one).

**Approach (Kadane's Algorithm):** walk the array once, tracking two values: `currentSum` (the best sum of a subarray *ending at the current index*) and `maxSum` (the best sum seen anywhere so far). At each element, decide whether to extend the existing subarray (`currentSum + nums[i]`) or abandon it and start fresh at this element (`nums[i]` alone) — whichever is larger. This is the simplest example of a **1D dynamic programming** idea: the best answer ending *here* only depends on the best answer ending at the *previous* position, not on recomputing anything from scratch.

```js
function maxSubArray(nums) {
  let currentSum = nums[0];
  let maxSum = nums[0];

  for (let i = 1; i < nums.length; i++) {
    currentSum = Math.max(nums[i], currentSum + nums[i]);
    maxSum = Math.max(maxSum, currentSum);
  }

  return maxSum;
}
```

**Trace:** `[-2,1,-3,4,-1,2,1,-5,4]` → start `currentSum=maxSum=-2`. `1`: `currentSum=max(1,-2+1=-1)=1`, `maxSum=1`. `-3`: `currentSum=max(-3,1-3=-2)=-2`, `maxSum=1`. `4`: `currentSum=max(4,-2+4=2)=4`, `maxSum=4`. `-1`: `currentSum=max(-1,4-1=3)=3`, `maxSum=4`. `2`: `currentSum=max(2,3+2=5)=5`, `maxSum=5`. `1`: `currentSum=max(1,5+1=6)=6`, `maxSum=6`. `-5`: `currentSum=max(-5,6-5=1)=1`, `maxSum=6`. `4`: `currentSum=max(4,1+4=5)=5`, `maxSum=6`. Final `maxSum=6`. ✓

**Complexity:** O(n) time, O(1) space — versus brute force's O(n²)/O(n³).

**Edge cases:**
- **All-negative array** (e.g. `[-3,-1,-2]`) → the algorithm still works without a special case, because restarting at a single element is always allowed: it correctly returns `-1` (the largest single element), since adding more negative numbers can only make a subarray sum worse.
- **Empty array** → `nums[0]` is `undefined`; guard explicitly and decide what to return (there's no valid subarray).
- **Single-element array** → loop never runs, returns `nums[0]` directly.

---

## Problem 2: Best Time to Buy/Sell Stock

**Problem statement:** Given an array `prices` where `prices[i]` is the stock price on day `i`, find the maximum profit from buying on one day and selling on a *later* day (one transaction only). Return `0` if no profit is possible.

```text
Input:  prices = [7, 1, 5, 3, 6, 4]
Output: 5                      // buy at 1, sell at 6
```

**Brute force:** check every pair of buy/sell days — O(n²).

**Approach:** exactly the pattern this topic is known for — **track the minimum price seen so far, and the maximum profit so far**. Walking left to right, at each price ask "if I sold today, having bought at the lowest price I've seen up to now, what's my profit?" — then update the running minimum.

```js
function maxProfit(prices) {
  let minPrice = prices[0];
  let bestProfit = 0;

  for (let i = 1; i < prices.length; i++) {
    bestProfit = Math.max(bestProfit, prices[i] - minPrice);
    minPrice = Math.min(minPrice, prices[i]);
  }

  return bestProfit;
}
```

**Trace:** `[7,1,5,3,6,4]` → `minPrice=7`, `bestProfit=0`. `1`: profit `1-7=-6` → `bestProfit=0`; `minPrice=1`. `5`: profit `5-1=4` → `bestProfit=4`; `minPrice=1`. `3`: profit `3-1=2` → `bestProfit=4`; `minPrice=1`. `6`: profit `6-1=5` → `bestProfit=5`; `minPrice=1`. `4`: profit `4-1=3` → `bestProfit=5`; `minPrice=1`. Final `bestProfit=5`. ✓

**Complexity:** O(n) time, O(1) space.

**Edge cases:**
- **Strictly decreasing prices** (e.g. `[7,6,4,3,1]`) → `bestProfit` never rises above `0`, correctly signaling "don't transact" rather than returning a negative number.
- **Empty or single-price array** → both correctly return `0`: `prices[0]` is `undefined` for an empty array, but the loop never runs, so `bestProfit` stays `0` (an explicit `if (prices.length < 2) return 0;` makes the intent obvious).

---

## Problem 3: Merge Intervals

**Problem statement:** Given an array of intervals `[start, end]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the input ranges.

```text
Input:  intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

**Brute force:** repeatedly scan for any overlapping pair, merge it, and restart the scan until nothing changes — O(n²) or worse.

**Approach:** sort the intervals by start value, then make one pass, keeping a "current merged interval." If the next interval's start is `<=` the current merged interval's end, they overlap — extend the end to whichever is larger. Otherwise, the current merged interval is finished; push it and start a new one.

```js
function mergeIntervals(intervals) {
  if (intervals.length === 0) return [];

  const sorted = [...intervals].sort((a, b) => a[0] - b[0]);
  const result = [[...sorted[0]]];

  for (let i = 1; i < sorted.length; i++) {
    const current = sorted[i];
    const lastMerged = result[result.length - 1];

    if (current[0] <= lastMerged[1]) {
      lastMerged[1] = Math.max(lastMerged[1], current[1]);
    } else {
      result.push([...current]);
    }
  }

  return result;
}
```

`[...intervals]` is only a **shallow** copy — the inner `[start, end]` arrays are still the caller's. That is why `result` stores *copies* of each interval (`[...sorted[0]]`, `[...current]`): otherwise `lastMerged[1] = …` would silently overwrite the end values of the caller's original intervals.

The numeric comparator `(a, b) => a[0] - b[0]` is required here, not optional — `sort()`'s *default* order is lexicographic string order (covered in [javascript/02](../javascript/02-arrays-objects-collections-and-modern-syntax.md)), which would sort these intervals incorrectly.

**Trace:** `[[1,3],[2,6],[8,10],[15,18]]` is already sorted by start. `result=[[1,3]]`. `[2,6]`: `2 <= 3` → merge, extend end to `max(3,6)=6` → `result=[[1,6]]`. `[8,10]`: `8 <= 6`? no → push → `result=[[1,6],[8,10]]`. `[15,18]`: `15 <= 10`? no → push → `result=[[1,6],[8,10],[15,18]]`. ✓

**Complexity:** O(n log n) time (dominated by the sort), O(n) space (the sorted copy plus the result).

**Edge cases:**
- **Empty input** → returns `[]` immediately (guarded).
- **One interval fully inside another**, e.g. `[[1,4],[2,3]]` → `Math.max(4, 3) = 4` correctly keeps the larger end instead of shrinking it.
- **Touching intervals**, e.g. `[[1,3],[3,5]]` → this implementation treats a shared endpoint as overlapping (`3 <= 3` is true) and merges them to `[1,5]`. If your interviewer's definition of "overlapping" excludes touching endpoints, changing `<=` to `<` is the one-line fix.

---

## Problem 4: Rotate Array

**Problem statement:** Given an array, rotate it to the right by `k` steps, in place.

```text
Input:  nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
```

**Brute force:** rotate one step at a time, `k` times, shifting every element right by one and wrapping the last to the front — O(n·k).

**Approach (three reversals, O(1) space):** reverse the *entire* array, then reverse the first `k` elements, then reverse the remaining `n - k` elements. This reuses the opposite-ends reversal idea from [Two Pointers](04-two-pointers.md) as a helper.

```js
function rotateArray(nums, k) {
  const n = nums.length;
  k = k % n;

  reverse(nums, 0, n - 1);
  reverse(nums, 0, k - 1);
  reverse(nums, k, n - 1);
}

function reverse(arr, left, right) {
  while (left < right) {
    [arr[left], arr[right]] = [arr[right], arr[left]];
    left++;
    right--;
  }
}
```

A simpler, less space-efficient alternative: slice off the last `k` elements and place them in front of the rest — easier to write, but O(n) extra space instead of O(1).

**Trace:** `[1,2,3,4,5,6,7]`, `k=3` (already `< n=7`, so `k % n` leaves it unchanged). Reverse whole array → `[7,6,5,4,3,2,1]`. Reverse first `k=3` elements (`[7,6,5]`) → `[5,6,7,4,3,2,1]`. Reverse remaining `n-k=4` elements (`[4,3,2,1]`, indices 3–6) → `[5,6,7,1,2,3,4]`. ✓ Matches the expected output exactly.

**Complexity:** O(n) time (three linear passes), O(1) extra space — versus O(n) space for the slice-based alternative.

**Edge cases:**
- **`k` larger than the array length** (e.g. `k=10` for a 7-element array) → `k % n` normalizes it (`10 % 7 = 3`) before any reversing happens.
- **`k = 0`** → reversing the whole array and then reversing it again (the third reversal covers the same full range when `k=0`) cancels out, correctly leaving the array unchanged.
- **Empty array** → `n = 0` makes `k % n` evaluate to `NaN`, but every comparison involving `NaN` (like `left < right` inside `reverse`) is `false`, so every reversal silently no-ops rather than crashing. Relying on this is fragile — an explicit `if (n === 0) return;` guard is clearer and recommended.
- **Negative `k`** (rotate *left*) → not supported as written: `-1 % 5` is `-1` in JavaScript, which corrupts the array. Normalize with `k = ((k % n) + n) % n` if the problem allows it.

---

## Problem 5: Product of Array Except Self

**Problem statement:** Given an array `nums`, return an array `output` where `output[i]` is the product of every element in `nums` *except* `nums[i]` — without using division, in O(n) time.

```text
Input:  nums = [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

**Brute force:** for each index, multiply every other element — O(n²). A tempting "optimization" (multiply everything, then divide by `nums[i]`) is disallowed here and also breaks if any element is `0`.

**Approach (prefix × suffix products):** make two passes. The first pass fills `output[i]` with the product of everything to its *left* (a running `prefix` product). The second pass, walking right to left, multiplies in the product of everything to its *right* (a running `suffix` product). No division, and no array except the required output.

```js
function productExceptSelf(nums) {
  const n = nums.length;
  const output = new Array(n).fill(1);

  let prefix = 1;
  for (let i = 0; i < n; i++) {
    output[i] = prefix;
    prefix *= nums[i];
  }

  let suffix = 1;
  for (let i = n - 1; i >= 0; i--) {
    output[i] *= suffix;
    suffix *= nums[i];
  }

  return output;
}
```

**Trace:** `[1,2,3,4]` → prefix pass: `output[0]=1` (empty product), `prefix=1`; `output[1]=1`, `prefix=2`; `output[2]=2`, `prefix=6`; `output[3]=6`, `prefix=24`. After prefix pass: `output=[1,1,2,6]`. Suffix pass (right to left, `suffix` starts at `1`): `output[3] *= 1 = 6`, `suffix=4`; `output[2] *= 4 = 8`, `suffix=12`; `output[1] *= 12 = 12`, `suffix=24`; `output[0] *= 24 = 24`, `suffix=24`. Final `output=[24,12,8,6]`. ✓

**Complexity:** O(n) time (two linear passes), O(1) extra space, not counting the required output array.

**Edge cases:**
- **Array contains a single `0`** (e.g. `[1,2,0,4]`) → works correctly with no special-casing: tracing it through gives `[0,0,8,0]` (every index except the `0`'s own position ends up `0`, since their product still includes that `0`). This is exactly why prefix/suffix beats the "divide by `nums[i]`" shortcut, which would divide by zero here.
- **Two or more zeros** → every output entry becomes `0` (excluding one zero from the product still leaves at least one other zero in it).
- **Single-element array** → `output=[1]` — the "product of everything except itself" in a 1-element array is the empty product, `1`.
- **Negative numbers next to a zero** can produce `-0` entries (e.g. `[-1, 2, 0]` → `[0, -0, -2]`). `-0 === 0` is `true`, so comparisons and most output are unaffected, but `Object.is` and `assert.deepStrictEqual` distinguish them.

---

## Prefix Sums and Difference Arrays

Problem 5 already used the idea informally — here it is as a named, reusable tool.

A **prefix sum array** stores, at each index, the sum of everything up to (and usually excluding) that index: `prefix[i] = nums[0] + … + nums[i-1]`, with `prefix[0] = 0`. Build it once in O(n), and the sum of **any** range `[l, r]` becomes a single O(1) subtraction:

```js
function buildPrefixSums(nums) {
  const prefix = new Array(nums.length + 1).fill(0);
  for (let i = 0; i < nums.length; i++) {
    prefix[i + 1] = prefix[i] + nums[i];
  }
  return prefix; // sum of nums[l..r] === prefix[r + 1] - prefix[l]
}
```

That turns "answer Q range-sum queries on a static array" from O(n) per query into O(1) per query after O(n) preprocessing — the same precompute-then-lookup trade as [Hashing](03-hashing.md), but for *ranges* instead of membership. (If the array also needs **updates** between queries, prefix sums break down — that's the cue for a Fenwick or segment tree, covered in [Tries and Advanced Data Structures](16-tries-and-advanced-structures.md).)

The **difference array** is the mirror image, for the opposite workload — *many range updates, one final read*. Instead of adding `amount` to every element of `[start, end]` (O(n) per update), record just the two boundary changes, then recover the final array with one prefix-sum pass:

```js
function applyRangeIncrements(length, updates) {
  const diff = new Array(length + 1).fill(0);
  for (const [start, end, amount] of updates) {
    diff[start] += amount;     // takes effect from `start` onward…
    diff[end + 1] -= amount;   // …and is cancelled after `end`
  }

  const result = new Array(length);
  let running = 0;
  for (let i = 0; i < length; i++) {
    running += diff[i];
    result[i] = running;
  }
  return result;
}
```

Each update is O(1) regardless of range width; the single reconstruction pass is O(n). This is the backbone of "booking/calendar" style problems and the array form of the **sweep line** technique covered in [Greedy Algorithms and Intervals](13-greedy-and-intervals.md).

---

## Problem 6: Subarray Sum Equals K

**Problem statement:** Given an array of integers `nums` (positives *and* negatives allowed) and an integer `k`, return the **count** of contiguous subarrays whose elements sum to exactly `k`.

```text
Input:  nums = [1, 2, 3], k = 3
Output: 2                       // [1, 2] and [3]
```

**Brute force:** check every subarray — O(n²) with running sums (or O(n³) recomputing each from scratch). Note that [Sliding Window](05-sliding-window.md) does **not** apply here: negative numbers mean growing the window doesn't monotonically grow the sum, so there's no valid shrink rule.

**Approach (prefix sums + hash map):** a subarray `[j+1 .. i]` sums to `k` exactly when `prefixSum(i) - prefixSum(j) === k` — i.e. when an **earlier** prefix sum equal to `runningSum - k` exists. Walk the array once, keeping a `Map` of *how many times each prefix sum has occurred so far*; at each element, add the count of earlier prefix sums equal to `runningSum - k`. Seeding the map with `{0: 1}` counts subarrays that start at index 0.

```js
function subarraySumEqualsK(nums, k) {
  const prefixCounts = new Map([[0, 1]]); // empty prefix, seen once
  let runningSum = 0;
  let count = 0;

  for (const num of nums) {
    runningSum += num;
    count += prefixCounts.get(runningSum - k) ?? 0;
    prefixCounts.set(runningSum, (prefixCounts.get(runningSum) ?? 0) + 1);
  }

  return count;
}
```

**Trace:** `[1,2,3]`, `k=3` → map `{0:1}`, sum `0`, count `0`. `1`: sum `1`; need `1-3=-2` → not present; map `{0:1, 1:1}`. `2`: sum `3`; need `0` → present once → count `1`; map `{0:1, 1:1, 3:1}`. `3`: sum `6`; need `3` → present once → count `2`; map `{…, 6:1}`. Final count `2`. ✓

**Complexity:** O(n) time (one pass, O(1) average map operations), O(n) space for the prefix-sum counts.

**Edge cases:**
- **Negative numbers** — handled naturally; this is precisely the case where sliding window fails and this approach is required.
- **`k = 0`** with zeros in the array (e.g. `[0,0]`) → repeated identical prefix sums; counting *occurrences* (not just existence) in the map is what makes this correct (`[0]`, `[0]`, `[0,0]` → 3).
- **Whole array sums to `k`** → caught by the `{0: 1}` seed — forgetting the seed is the classic bug here.

---

## Strings in JavaScript Interviews

Most string questions are array questions wearing a costume — frequency counts ([Hashing](03-hashing.md)), reversal ([Two Pointers](04-two-pointers.md)), longest-substring windows ([Sliding Window](05-sliding-window.md)). What's genuinely string-specific in JavaScript:

- **Strings are immutable.** Every `slice`, `toUpperCase`, or `s[i] = 'x'`-style "write" produces a new string or fails — in sloppy mode the assignment silently does nothing, and in strict mode (modules, classes) it throws a `TypeError`. For heavy editing, convert once to an array of characters, mutate, and `join('')` at the end.
- **Repeated `+=` in a loop** *can* degrade to O(n²) (each concat may copy everything built so far). Engines optimize common cases, but the interview-safe pattern is `parts.push(piece)` then `parts.join('')`.
- **Indexing is by UTF-16 code unit, not by character.** Emoji and many non-Latin characters are surrogate *pairs*: `"💡".length === 2`, and `s[0]` can be half a character. Iterate with `for…of` or spread (`[...s]`), which walk code points — so `[...s].reverse().join('')` is the safe string reversal, while `s.split('').reverse().join('')` corrupts surrogate pairs.
- **Comparison:** `'b' > 'a'` compares code units — fine for ASCII, wrong for locale-aware ordering (`'é'`, `'ä'`); use `localeCompare` when human ordering matters.
- **The usual toolkit:** `split`/`join`, `slice`, `includes`/`startsWith`/`endsWith`, `codePointAt`, `repeat`, `padStart` — knowing these cold avoids reimplementing them under pressure.

---

## Problem 7: Valid Anagram

**Problem statement:** Given two strings `s` and `t`, return `true` if `t` is an anagram of `s` — the same characters with the same frequencies, in any order.

```text
Input:  s = "anagram", t = "nagaram"
Output: true

Input:  s = "rat", t = "car"
Output: false
```

**Brute force:** sort both strings and compare — O(n log n) time, and perfectly acceptable to *mention* first: `[...s].sort().join('') === [...t].sort().join('')`.

**Approach (frequency counting):** an anagram is purely a frequency question — the exact pattern from [Hashing](03-hashing.md). Count characters of `s` into a `Map`, then walk `t` decrementing; any missing or over-consumed character means "not an anagram". A length check up front settles the rest.

```js
function isAnagram(s, t) {
  if (s.length !== t.length) return false;

  const counts = new Map();
  for (const char of s) {
    counts.set(char, (counts.get(char) ?? 0) + 1);
  }
  for (const char of t) {
    const remaining = counts.get(char);
    if (!remaining) return false; // missing entirely, or already used up
    counts.set(char, remaining - 1);
  }
  return true;
}
```

**Trace:** `s="anagram"`, `t="nagaram"` → counts `{a:3, n:1, g:1, r:1, m:1}`. Consuming `t`: `n`→0, `a`→2, `g`→0, `a`→1, `r`→0, `a`→0, `m`→0 — never hits a missing/zero entry mid-consume → `true`. ✓ For `"rat"`/`"car"`: lengths match, but consuming `c` finds no entry → `false`. ✓

**Complexity:** O(n) time (two linear passes), O(k) space for k distinct characters.

**Edge cases:**
- **Different lengths** → settled by the O(1) guard before any counting.
- **Unicode** — `for…of` iterates code points, so astral characters count correctly; normalize case (`toLowerCase()`) and accents (`normalize('NFC')`) only if the problem says to.
- **Group Anagrams follow-up** → the sorted string (or a `#`-joined count signature) becomes a `Map` key grouping words — the Group By pattern from [Frontend Coding Utilities](18-frontend-coding-utilities.md#problem-6-group-by).

---

## Matrix Problems

A matrix is just an array of arrays, so everything above still applies — the new difficulty is **index bookkeeping in two dimensions**. Three problems cover nearly every matrix question in interviews: walking a grid in a non-row-major order, transforming it in place, and using the grid's own cells as scratch space. Throughout, `matrix[row][col]` is used, `m` is the number of rows, and `n` the number of columns. (Grid *traversals* such as flood fill and shortest path are graph problems — see [Graphs](12-graphs.md).)

---

## Problem 8: Spiral Matrix

**Problem statement:** Given an `m × n` matrix, return all of its elements in spiral order — clockwise, starting at the top-left corner.

```text
Input:  matrix = [[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]]
Output: [1, 2, 3, 6, 9, 8, 7, 4, 5]
```

**Brute force:** simulate a walker — keep an `m × n` `visited` grid and a direction, and turn clockwise whenever the next cell is out of bounds or already visited. It is O(m·n) time (already optimal — every cell must be output), but it spends O(m·n) extra memory on `visited` and the turning rules are easy to get wrong.

**Approach (shrinking boundaries):** the spiral peels the matrix one ring at a time, so track the four edges of the not-yet-visited rectangle — `top`, `bottom`, `left`, `right`. Walk the top row left→right and shrink `top`; walk the right column top→bottom and shrink `right`; walk the bottom row right→left and shrink `bottom`; walk the left column bottom→top and shrink `left`. Repeat until the edges cross. No `visited` grid is needed — the boundaries *are* the visited record.

```js
function spiralOrder(matrix) {
  const result = [];
  if (matrix.length === 0) return result;

  let top = 0;
  let bottom = matrix.length - 1;
  let left = 0;
  let right = matrix[0].length - 1;

  while (top <= bottom && left <= right) {
    for (let col = left; col <= right; col++) result.push(matrix[top][col]);
    top++;
    for (let row = top; row <= bottom; row++) result.push(matrix[row][right]);
    right--;
    if (top <= bottom) {
      for (let col = right; col >= left; col--) result.push(matrix[bottom][col]);
      bottom--;
    }
    if (left <= right) {
      for (let row = bottom; row >= top; row--) result.push(matrix[row][left]);
      left++;
    }
  }

  return result;
}
```

The two `if` guards matter: after the top row and right column are consumed, the remaining rectangle may be a single row or a single column, and without the guards that row/column would be walked a second time in reverse.

**Trace:** `[[1,2,3,4],[5,6,7,8],[9,10,11,12]]` (3 × 4), initial `top=0, bottom=2, left=0, right=3`. Ring 1: top row → `1,2,3,4` (`top=1`); right column rows 1–2 → `8,12` (`right=2`); bottom row, columns 2→0 → `11,10,9` (`bottom=1`); left column, rows 1→1 → `5` (`left=1`). Ring 2 (`top=1, bottom=1, left=1, right=2`): top row, columns 1–2 → `6,7` (`top=2`); right column rows 2–1 → nothing (`right=1`); `top <= bottom` is `2 <= 1`, false → bottom row **skipped**; left column, rows 1→2 → nothing (`left=2`); loop ends since `top > bottom`. Result `[1,2,3,4,8,12,11,10,9,5,6,7]`. ✓

**Complexity:** O(m·n) time (each cell is visited exactly once), O(1) extra space beyond the output.

**Edge cases:**
- **Empty matrix** (`[]` or `[[]]`) → `[]`; `[]` is caught by the explicit guard, and `[[]]` gives `right = -1`, so the loop never runs.
- **Single row or single column** (`[[1,2,3]]`, `[[1],[2],[3]]`) → the `if` guards prevent re-walking: without them `[[1,2,3]]` returns `[1,2,3,2,1]`.
- **Non-square matrices** → handled with no special case; the boundaries cross at different times for rows and columns, which is exactly what the guards cover.

---

## Problem 9: Rotate Image

**Problem statement:** Given an `n × n` matrix representing an image, rotate it **90° clockwise, in place** — modify the matrix itself rather than returning a new one.

```text
Input:  matrix = [[1, 2, 3],
                  [4, 5, 6],
                  [7, 8, 9]]
Output: [[7, 4, 1],
         [8, 5, 2],
         [9, 6, 3]]
```

**Brute force:** allocate a second `n × n` matrix and copy each cell to its rotated position, `rotated[col][n - 1 - row] = matrix[row][col]` — O(n²) time, but O(n²) extra space, which the "in place" requirement forbids.

**Approach (transpose, then reverse each row):** a clockwise rotation sends cell `(row, col)` to `(col, n - 1 - row)`. That is two simple moves composed: **transpose** (mirror across the main diagonal, `(row, col) → (col, row)`), then **reverse every row** (`col → n - 1 - col`). Both are in-place swaps, and the reversal reuses the `reverse` helper from [Problem 4](#problem-4-rotate-array). Transposing must swap each pair only once, so the inner loop starts at `col = row + 1` — starting at `0` would swap every pair twice and undo the transpose.

```js
function rotateImage(matrix) {
  const n = matrix.length;

  for (let row = 0; row < n; row++) {
    for (let col = row + 1; col < n; col++) {
      [matrix[row][col], matrix[col][row]] = [matrix[col][row], matrix[row][col]];
    }
  }

  for (const row of matrix) reverse(row, 0, n - 1);
}
```

**Trace:** `[[1,2,3],[4,5,6],[7,8,9]]` → transpose swaps `(0,1)↔(1,0)`, `(0,2)↔(2,0)`, `(1,2)↔(2,1)` → `[[1,4,7],[2,5,8],[3,6,9]]`. Reverse each row → `[[7,4,1],[8,5,2],[9,6,3]]`. ✓ Matches the expected output.

**Complexity:** O(n²) time (every cell is touched a constant number of times — linear in the number of cells), O(1) extra space.

**Edge cases:**
- **`n = 0` or `n = 1`** → nothing to swap; the matrix is returned unchanged.
- **Counter-clockwise** → transpose, then reverse the *order of the rows* (`matrix.reverse()`) instead of each row's contents.
- **Non-square matrices** cannot be rotated in place — the rotated shape differs (`m × n` becomes `n × m`), so you must allocate a new matrix.

---

## Problem 10: Set Matrix Zeroes

**Problem statement:** Given an `m × n` matrix, if an element is `0`, set its **entire row and entire column** to `0`. Do it in place.

```text
Input:  matrix = [[1, 1, 1],
                  [1, 0, 1],
                  [1, 1, 1]]
Output: [[1, 0, 1],
         [0, 0, 0],
         [1, 0, 1]]
```

**Brute force:** the tempting one-pass version — "when you see a `0`, immediately zero its row and column" — is **wrong**: the freshly written zeros are indistinguishable from original ones, so they trigger more zeroing (on the example above it cascades to `[[1,0,0],[0,0,0],[0,0,0]]`). A correct brute force copies the matrix and zeroes cells in the copy — O(m·n) extra space. Better: record which rows and columns contain a zero in two sets, then apply them — O(m + n) extra space.

**Approach (reuse the first row and column as the markers):** the two "which rows/columns" sets can live *inside the matrix*. Scan the interior; whenever `matrix[row][col] === 0`, write a `0` into `matrix[row][0]` (the row's marker) and `matrix[0][col]` (the column's marker). Then zero every interior cell whose row marker or column marker is `0`. One wrinkle: the first row and column double as markers, so you cannot tell afterwards whether they originally held a zero — record that in two booleans *before* marking, and zero the first row/column **last**.

```js
function setZeroes(matrix) {
  const rows = matrix.length;
  if (rows === 0) return;
  const cols = matrix[0].length;

  let firstRowHasZero = false;
  let firstColHasZero = false;
  for (let col = 0; col < cols; col++) if (matrix[0][col] === 0) firstRowHasZero = true;
  for (let row = 0; row < rows; row++) if (matrix[row][0] === 0) firstColHasZero = true;

  for (let row = 1; row < rows; row++) {
    for (let col = 1; col < cols; col++) {
      if (matrix[row][col] === 0) {
        matrix[row][0] = 0;
        matrix[0][col] = 0;
      }
    }
  }

  for (let row = 1; row < rows; row++) {
    for (let col = 1; col < cols; col++) {
      if (matrix[row][0] === 0 || matrix[0][col] === 0) matrix[row][col] = 0;
    }
  }

  if (firstRowHasZero) matrix[0].fill(0);
  if (firstColHasZero) for (let row = 0; row < rows; row++) matrix[row][0] = 0;
}
```

**Trace:** `[[1,2,3],[4,0,6],[7,8,9]]` → `firstRowHasZero = false`, `firstColHasZero = false`. Marking pass: the only interior zero is `(1,1)` → `matrix[1][0] = 0` and `matrix[0][1] = 0` → `[[1,0,3],[0,0,6],[7,8,9]]`. Zeroing pass over the interior: `(1,1)` already `0`; `(1,2)` — row marker `matrix[1][0]` is `0` → `0`; `(2,1)` — column marker `matrix[0][1]` is `0` → `0`; `(2,2)` — markers are `7` and `3` → unchanged. Both flags are `false`, so the first row/column are left as the markers wrote them. Final `[[1,0,3],[0,0,0],[7,0,9]]`. ✓ (If `matrix[0]` had originally held a zero, `firstRowHasZero` would make the final step zero the entire first row, e.g. `[[0,1,2,0],[3,4,5,2],[1,3,1,5]]` → `[[0,0,0,0],[0,4,5,0],[0,3,1,0]]`.)

**Complexity:** O(m·n) time (a constant number of passes over the grid), O(1) extra space — versus O(m + n) for the sets and O(m·n) for the copy.

**Edge cases:**
- **No zeroes** → the marking pass writes nothing, so the matrix is unchanged.
- **Zero in the first row or column** (including `matrix[0][0]`) → handled by the two booleans captured *before* any marking; skipping them is the classic bug.
- **Single row or single column** → the interior loops run zero times; only the flags and final fills act, and the result is still correct (`[[1,0]]` → `[[0,0]]`).
- **Empty matrix** → returns immediately.

---

## Recognizing Which Technique an Array Problem Needs

1. **"Best/largest/smallest running value over one pass"** (subarray sum, best profit) → track the relevant running state as you scan. Decide whether the state can *reset* when it stops helping (Kadane's "extend or restart") or must *monotonically* track one thing (the running minimum price).
2. **Ranges or intervals that might overlap** → sort by start value first, then make a single pass comparing each interval only to its immediate predecessor.
3. **Reorder/shift elements by a fixed offset, in place** → look for a reversal-based or index-math trick (like [Two Pointers'](04-two-pointers.md) reversal) before reaching for a second array.
4. **"Everything except the current element," with an operation disallowed (like division)** → prefix/suffix running products (or sums), computed in two linear passes.
5. **"How many subarrays / what's the sum of a range"** → prefix sums; add a hash map of prefix-sum counts when negatives rule out a sliding window. Many *range updates* followed by one read → a difference array.
6. **String questions** → first translate to the underlying array pattern (frequency count, two-pointer reversal, window), then apply JavaScript's string specifics (immutability, code-point iteration).
7. **Grid cells that must be read and written in the same pass** (rotate, zero rows/columns, spiral) → find an order of operations that never reads a value you've already overwritten: transpose-then-reverse, marker rows/columns processed last, or boundaries that shrink instead of a `visited` grid.
8. **Across all of the above:** name the brute-force complexity you're replacing (usually O(n²) or worse) before presenting the optimized solution — interviewers expect that comparison explicitly.

---

## Common Mistakes and Pitfalls

1. **Unguarded empty input** — `nums[0]` is `undefined` for `[]` (Kadane's returns `undefined`), and `k % nums.length` is `NaN` when the array is empty. Decide the empty-input answer before writing the loop.
2. **Calling `.sort()` without a comparator on numbers** — the default order is lexicographic, so `[10, 9, 1].sort()` gives `[1, 10, 9]`. Always pass `(a, b) => a - b` (or `a[0] - b[0]` for intervals).
3. **Believing `[...arr]` isolates the caller's data** — it is a *shallow* copy. Interval pairs and matrix rows are still shared references, so mutating `merged[1]` mutates the input (`mergeIntervals` above copies each interval for exactly this reason).
4. **Off-by-one in prefix arrays** — a prefix array has length `n + 1`, and the range sum is `prefix[r + 1] - prefix[l]` (not `prefix[r] - prefix[l]`). A difference array needs the same extra slot for `end + 1`.
5. **Forgetting the `{0: 1}` seed — or storing existence instead of counts — in Subarray Sum Equals K.** Without the seed you miss subarrays starting at index 0; with a `Set` you undercount repeated prefix sums (`[0, 0]`, `k = 0` must give `3`).
6. **Treating JavaScript strings as arrays of characters** — they are immutable (`s[0] = 'x'` does nothing in sloppy mode and throws in strict mode) and indexed by UTF-16 code unit, so `length`, `s[i]` and `split('')` all mis-handle emoji.
7. **Writing results into a grid while still reading it** — a naive "zero the row and column as soon as you see a `0`" cascades into the whole matrix, and transposing with `col` starting at `0` swaps every pair twice and undoes itself. Mark first, apply second; start the inner loop at `row + 1`.

---

## Rapid-Fire Interview Q&A

**Q: In Kadane's Algorithm, why compare `nums[i]` against `currentSum + nums[i]` instead of always extending the subarray?**
Because once `currentSum` goes negative, adding it to any future element can only make that element's contribution *worse*, not better. Restarting fresh at the current element is always at least as good as dragging along a negative running sum.

**Q: Why does Best Time to Buy/Sell Stock track a running *minimum* instead of sorting the prices first?**
Sorting would destroy the day-order information — you can only sell *after* you buy, so the minimum must be the lowest price seen *before* the current day, not the lowest price anywhere in the array.

**Q: Why must Merge Intervals sort first?**
The merging pass only ever compares an interval to the *one immediately before it* in `result`. That's only a valid overlap check if intervals arrive in start order — otherwise an overlapping pair could be far apart in the array and never get compared.

**Q: Why is the three-reversal Rotate Array trick preferred over the slice-and-concatenate version?**
Both are O(n) time, but the three-reversal version uses O(1) extra space by rearranging the array in place, while slicing and concatenating allocates a second array of size `n`.

**Q: Why can't Product of Array Except Self just compute the total product and divide by `nums[i]`?**
The problem disallows division outright, and it would also break on any input containing a `0` (division by zero), which the prefix/suffix approach handles without any special-casing.

**Q: Why can't Subarray Sum Equals K use a sliding window?**
Negative numbers break the window's shrink rule — expanding the window no longer monotonically increases the sum, so "too big → shrink" stops being a valid deduction. Prefix sums with a count map handle arbitrary signs in one pass.

**Q: Why is `s.split('').reverse().join('')` an unsafe way to reverse a string?**
`split('')` cuts the string into UTF-16 code units, which splits surrogate pairs (emoji, many non-Latin characters) in half. Spreading (`[...s]`) iterates whole code points, so `[...s].reverse().join('')` survives them. (Multi-code-point *grapheme clusters* — flags, family emoji, letters with combining accents — still break; `Intl.Segmenter` iterates real user-perceived characters.)

**Q: Why does Rotate Image transpose and then reverse each row instead of moving cells directly?**
A direct rotation moves each cell into a position still occupied by another unread cell, forcing 4-way swaps with fiddly index math. Transpose and row-reversal are each a plain in-place swap, and together they send `(row, col)` to `(col, n - 1 - row)` — exactly the clockwise destination — with O(1) extra space.

**Q: In Set Matrix Zeroes, why must the first row and column be zeroed *last*?**
They double as the marker storage for every other row and column. Zeroing them early would overwrite markers that haven't been applied yet — and a zero that was *originally* in the first row/column must be remembered separately (the two booleans) because it is otherwise indistinguishable from a marker.

---

## Senior-Level Interview Scenarios

### S1. "The array is a stream or a file too large for memory. Which of these problems still work?"
Sort each problem by the state it needs. Maximum Subarray (Kadane's) and Best Time to Buy/Sell Stock keep O(1) state (a running sum or minimum plus the best answer so far), so they stream naturally, and you can checkpoint that tiny state to resume after a failure. Subarray Sum Equals K does *not*: its map grows with the number of distinct prefix sums, which can approach n. If every value is non-negative, switch to a sliding window with O(1) state; otherwise you must bound memory some other way, for example by partitioning the work or by agreeing on a limit. Merge Intervals needs sorted input, so unsorted data means an external sort first. In an interview, state which algorithms are single-pass and which hide O(n) memory.

### S2. "Your `mergeIntervals` is called from several places with shared data. How do you make it safe and prove it is correct?"
Decide the contract: does it mutate its argument? `arr.sort()` sorts in place, and copying with `[...arr]` is shallow, so interval pairs are still shared with the caller (see the Common Mistakes list above). Either document in-place mutation or copy each interval, and where your runtime supports the ES2023 `toSorted`, use it to avoid mutating the outer array. To verify, test against an obviously correct O(n²) oracle on many randomly generated inputs, include edge cases (empty input, a single interval, touching endpoints, fully nested intervals, duplicates), and pass deeply frozen input so any accidental mutation throws in strict mode. The same oracle approach works for Kadane's and Subarray Sum Equals K.

### S3. "Workloads differ: static queries, batched updates, or interleaved updates and queries. How do you choose between prefix sums, a difference array, and something heavier?"
Match the structure to the access pattern. Many range-sum queries on unchanging data: a prefix-sum array, O(n) once and O(1) per query. Many range updates followed by one read: a difference array. Updates and queries *interleaved*, with each of them needing to be cheap: neither works, because one rebuild per update costs O(n); use a Fenwick or segment tree for O(log n) per operation (see [Tries and Advanced Data Structures](16-tries-and-advanced-structures.md)). Also watch numeric limits: prefix sums and products are JavaScript doubles, so beyond 2^53 integers lose exactness (use `BigInt` or a modulus if the problem asks for one), and a very large product can overflow to `Infinity`.

### S4. "Your feature reverses, truncates, or compares user text from many languages. What breaks with the usual array-of-characters approach?"
`length`, `s[i]`, and `split('')` count UTF-16 code units, so emoji are split in half; `[...s]` fixes surrogate pairs but not *grapheme clusters* (a letter plus combining accent, a flag), where `Intl.Segmenter` is the right tool. The same visible text can have different code-point sequences (precomposed `é` versus `e` plus a combining mark), so normalize with `normalize('NFC')` before comparing or using a string as a key. Case mapping is locale-sensitive in places (Turkish dotted and dotless I), so use locale-aware methods when users' languages matter. A 26-slot array for Valid Anagram only works for lowercase ASCII; for general text, count in a `Map` and test with emoji and combining characters.

---

## Key Terms Glossary

- **Kadane's Algorithm** — the running "extend the current subarray, or restart at this element" technique for maximum-subarray-sum problems; the simplest common example of 1D dynamic programming.
- **Dynamic programming (DP)** — solving a problem by building its answer from the answers to smaller, overlapping subproblems, rather than recomputing from scratch each time.
- **Prefix product/sum** — a running product (or sum) of everything *before* the current index.
- **Suffix product/sum** — a running product (or sum) of everything *after* the current index.
- **Difference array** — the inverse of a prefix sum: record only the boundary deltas of each range update, then reconstruct the final array with one prefix-sum pass.
- **Surrogate pair** — two UTF-16 code units representing a single character outside the Basic Multilingual Plane (e.g. most emoji); the reason `.length` and `s[i]` can lie about "characters".
- **Transpose** — mirroring a square matrix across its main diagonal so `(row, col)` becomes `(col, row)`; the first half of an in-place 90° rotation.
- **In place** — modifying a structure using only its own storage, without allocating a second structure proportional to the input size.

---

## Related Topics

- [Two Sum](03-hashing.md#problem-1-two-sum) — the same "remember what you've seen in a map" idea that powers Subarray Sum Equals K, applied to single values.
- [Move Zeroes](04-two-pointers.md#problem-3-move-zeroes) — in-place compaction with a read and a write pointer, the same discipline as the in-place matrix problems here.
- [Trapping Rain Water](04-two-pointers.md#problem-8-trapping-rain-water) — prefix and suffix maxima, the max-based cousin of prefix and suffix products.
- [Maximum Sum Subarray of Size K](05-sliding-window.md#problem-2-maximum-sum-subarray-of-size-k) — the window technique that replaces prefix sums when all values are non-negative or the size is fixed.
- [Insert Interval](13-greedy-and-intervals.md#problem-5-insert-interval) — builds on the sort-and-merge idea from Merge Intervals.
- [House Robber](14-dynamic-programming.md#problem-2-house-robber) — another "best answer ending here" recurrence in the spirit of Kadane's Algorithm.
- [Range Sum Query — Mutable](16-tries-and-advanced-structures.md#problem-3-range-sum-query--mutable) — what prefix sums become when updates are allowed.

---

## Further Reading

- [MDN: Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [MDN: Array.prototype.fill()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
- [MDN: Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN: Math.max()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [MDN: Math.min()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
