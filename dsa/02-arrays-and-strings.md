# Arrays and Strings

> Arrays and strings are where almost every coding interview starts — they're the default container for every other pattern, and the highest-value questions you'll get tend to live here. This chapter covers the classic array problems every interviewer reaches for (Kadane's maximum subarray, buy/sell stock, merging intervals, in-place rotation, prefix/suffix products), then adds the two tools that unlock a whole family of follow-ups — **prefix sums** and **difference arrays** — and closes with what's genuinely different about **strings** in JavaScript. Several of these problems lean on patterns covered in their own chapters ([Hashing](03-hashing.md), [Two Pointers](04-two-pointers.md), [Sliding Window](05-sliding-window.md)) — cross-linked inline wherever that connection helps.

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
11. [Recognizing Which Technique an Array Problem Needs](#recognizing-which-technique-an-array-problem-needs)
12. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
13. [Key Terms Glossary](#key-terms-glossary)
14. [Further Reading](#further-reading)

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
- **Empty or single-price array** → guard `prices[0]` for the empty case; a single price correctly returns `0` (loop never runs).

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
  const result = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    const current = sorted[i];
    const lastMerged = result[result.length - 1];

    if (current[0] <= lastMerged[1]) {
      lastMerged[1] = Math.max(lastMerged[1], current[1]);
    } else {
      result.push(current);
    }
  }

  return result;
}
```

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

- **Strings are immutable.** Every `slice`, `toUpperCase`, or `s[i] = 'x'`-style "write" (which silently does nothing!) produces a new string or no-ops. For heavy editing, convert once to an array of characters, mutate, and `join('')` at the end.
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

## Recognizing Which Technique an Array Problem Needs

1. **"Best/largest/smallest running value over one pass"** (subarray sum, best profit) → track the relevant running state as you scan. Decide whether the state can *reset* when it stops helping (Kadane's "extend or restart") or must *monotonically* track one thing (the running minimum price).
2. **Ranges or intervals that might overlap** → sort by start value first, then make a single pass comparing each interval only to its immediate predecessor.
3. **Reorder/shift elements by a fixed offset, in place** → look for a reversal-based or index-math trick (like [Two Pointers'](04-two-pointers.md) reversal) before reaching for a second array.
4. **"Everything except the current element," with an operation disallowed (like division)** → prefix/suffix running products (or sums), computed in two linear passes.
5. **"How many subarrays / what's the sum of a range"** → prefix sums; add a hash map of prefix-sum counts when negatives rule out a sliding window. Many *range updates* followed by one read → a difference array.
6. **String questions** → first translate to the underlying array pattern (frequency count, two-pointer reversal, window), then apply JavaScript's string specifics (immutability, code-point iteration).
7. **Across all of the above:** name the brute-force complexity you're replacing (usually O(n²) or worse) before presenting the optimized solution — interviewers expect that comparison explicitly.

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
`split('')` cuts the string into UTF-16 code units, which splits surrogate pairs (emoji, many non-Latin characters) in half. Spreading (`[...s]`) iterates whole code points, so `[...s].reverse().join('')` survives them.

---

## Key Terms Glossary

- **Kadane's Algorithm** — the running "extend the current subarray, or restart at this element" technique for maximum-subarray-sum problems; the simplest common example of 1D dynamic programming.
- **Dynamic programming (DP)** — solving a problem by building its answer from the answers to smaller, overlapping subproblems, rather than recomputing from scratch each time.
- **Prefix product/sum** — a running product (or sum) of everything *before* the current index.
- **Suffix product/sum** — a running product (or sum) of everything *after* the current index.
- **Difference array** — the inverse of a prefix sum: record only the boundary deltas of each range update, then reconstruct the final array with one prefix-sum pass.
- **Surrogate pair** — two UTF-16 code units representing a single character outside the Basic Multilingual Plane (e.g. most emoji); the reason `.length` and `s[i]` can lie about "characters".
- **In place** — modifying a structure using only its own storage, without allocating a second structure proportional to the input size.

---

## Further Reading

- [MDN: Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [MDN: Array.prototype.fill()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/fill)
- [MDN: Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)
- [MDN: Math.max()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [MDN: Math.min()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
