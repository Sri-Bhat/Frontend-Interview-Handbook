# Two Pointers

> Two Pointers is the natural sibling of [Sliding Window](05-sliding-window.md): both move two indices through the data instead of nesting a second loop, but Two Pointers comes in two distinct flavors — pointers that start at *opposite ends* and converge inward, and pointers that move in the *same direction* at different speeds to compact an array in place. Its headline feature compared to [Hashing](03-hashing.md) and Sliding Window: many of these solutions need **zero extra data structures**, trading a sortedness requirement (or in-place mutation) for true O(1) space. This chapter covers both variants, eight classic problems solved end-to-end, and a framework for recognizing which variant a new problem needs.

## Table of Contents

1. [Quick Summary — The Two Pointers Pattern](#quick-summary--the-two-pointers-pattern)
2. [Why Two Pointers Matters](#why-two-pointers-matters)
3. [The Core Idea: Opposite-Ends vs Same-Direction Pointers](#the-core-idea-opposite-ends-vs-same-direction-pointers)
4. [Two Pointers in JavaScript: What You Actually Need](#two-pointers-in-javascript-what-you-actually-need)
5. [Problem 1: Find Pair With Target Sum](#problem-1-find-pair-with-target-sum)
6. [Problem 2: Remove Duplicates From Sorted Array](#problem-2-remove-duplicates-from-sorted-array)
7. [Problem 3: Move Zeroes](#problem-3-move-zeroes)
8. [Problem 4: Valid Palindrome](#problem-4-valid-palindrome)
9. [Problem 5: Container With Most Water](#problem-5-container-with-most-water)
10. [Problem 6: Three Sum](#problem-6-three-sum)
11. [Problem 7: Sort Colors (Dutch National Flag)](#problem-7-sort-colors-dutch-national-flag)
12. [Problem 8: Trapping Rain Water](#problem-8-trapping-rain-water)
13. [The General Approach: How To Solve Any Two Pointers Problem](#the-general-approach-how-to-solve-any-two-pointers-problem)
14. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
15. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
16. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
17. [Key Terms Glossary](#key-terms-glossary)
18. [Related Topics](#related-topics)
19. [Further Reading](#further-reading)

---

## Quick Summary — The Two Pointers Pattern

| Signal in the problem statement | Pointer variant | What moves |
|---|---|---|
| "find a pair in a **sorted** array that…" | Opposite-ends | `left++` if the sum is too small, `right--` if too large |
| "palindrome" / compare a sequence from the outside in | Opposite-ends | both pointers move inward together on a match; skip invalid characters individually |
| "largest area / most water between two lines" | Opposite-ends (greedy) | always move the pointer at the smaller/limiting value |
| "find all unique triplets/pairs that sum to a target" | Sort + anchor + opposite-ends | fix one element, run the converging-pair search on the rest |
| "remove / filter / compact an array in place" | Same-direction (fast-slow) | fast scans every element; slow marks the next write position |
| "trapped water between bars" | Opposite-ends (greedy, with running maxes) | move the pointer at the lower bar; its side's running max is its water level |
| "sort an array with only a few distinct values (0/1/2) in one pass" | Three-pointer partition (`low`/`mid`/`high`) | swap 0s to the front and 2s to the back; 1s end up in the middle |

The one-sentence version: **whenever you'd otherwise nest a second loop to search from the other end of sorted data, or shift array elements one at a time after a removal, two synchronized pointers usually replace it with O(n) time and O(1) space.**

---

## Why Two Pointers Matters

- It **builds directly on Sliding Window** — both move two indices through data, but Two Pointers' opposite-ends variant converges inward rather than only ever expanding forward, and its fast-slow variant compacts an array in place rather than tracking a window's aggregate.
- Its headline feature versus [Hashing](03-hashing.md) and [Sliding Window](05-sliding-window.md): many Two Pointers solutions need **no extra data structure at all** — true O(1) space, not just O(n) time. That's a strict space upgrade over HashMap's O(n) space, whenever the input is already sorted or can be mutated in place.
- It shows up constantly in two problem families: **pair-finding/comparison on sorted data**, and **in-place array mutation** (dedup, filter, reorder) without allocating a second array.

---

## The Core Idea: Opposite-Ends vs Same-Direction Pointers

"Two Pointers" actually covers two different techniques that share a name:

- **Opposite-ends (converging) pointers** — `left = 0`, `right = length - 1`, moving toward each other based on a comparison. Used for finding a pair, comparing a sequence against its own reverse (palindromes), or a greedy search for an optimal pair (container with most water). Every opposite-ends variant needs *something* that makes "which pointer do I move" a proven deduction rather than a guess: **sortedness** for sum-target problems (Find Pair, Three Sum), **symmetry** for palindromes (the outer characters must match), and a **greedy proof** for Container With Most Water and Trapping Rain Water (neither needs sorted input).
- **Same-direction (fast-slow) pointers** — both start near the beginning; `fast` scans every element, `slow` marks where the next *kept* element should be written. Used for in-place compaction: removing duplicates, filtering values, partitioning. Some fast-slow problems need sorted input for their comparison logic (Remove Duplicates); others don't care about input order at all (Move Zeroes).

```text
Brute force:               nested loop re-comparing pairs, or shifting the whole array after each removal  →  O(n²)
Two pointers (opposite):    move the pointer that can't possibly be part of a better answer                 →  O(n)
Two pointers (fast-slow):   fast visits every element once; slow only moves when an element is kept         →  O(n)
```

---

## Two Pointers in JavaScript: What You Actually Need

Just two index variables — often genuinely **no extra data structure**, which is the key difference from Hashing and Sliding Window (both needed a `Map`/`Set` to track "what's been seen" or "what's in the window").

| Variant | Starting positions | Movement | Typical use |
|---|---|---|---|
| Opposite-ends | `left = 0`, `right = length - 1` | Move toward each other | Find Pair, Valid Palindrome, Container With Most Water, Trapping Rain Water |
| Same-direction (fast-slow) | Both at/near `0` | Both move forward; fast stays ahead of slow | Remove Duplicates, Move Zeroes |

---

## Problem 1: Find Pair With Target Sum

**Problem statement:** Given a **sorted** array of integers and a target sum, find a pair of elements that add up to the target.

```text
Input:  nums = [1, 2, 3, 4, 6], target = 6
Output: [2, 4]             // 2 + 4 === 6
```

This is the same conceptual problem as [Hashing's Two Sum](03-hashing.md#problem-1-two-sum) — but because the array is already **sorted**, you can solve it with O(1) space instead of the HashMap approach's O(n)-space `Map`.

**Brute force:** two nested loops checking every pair — O(n²) time.

**Two pointer approach (opposite-ends):** start `left` at the beginning and `right` at the end. If `nums[left] + nums[right]` is too small, the only way to increase it is to move `left` forward (every element to the right is `>=` the current one, since the array is sorted). If the sum is too large, move `right` backward.

```js
function findPairWithSum(sortedNums, target) {
  let left = 0;
  let right = sortedNums.length - 1;

  while (left < right) {
    const sum = sortedNums[left] + sortedNums[right];
    if (sum === target) {
      return [sortedNums[left], sortedNums[right]];
    }
    if (sum < target) {
      left++;
    } else {
      right--;
    }
  }

  return []; // no pair found
}
```

**Trace:** `[1,2,3,4,6]`, target `6` → `(1,6)`→sum `7` too big→`right--` → `(1,4)`→sum `5` too small→`left++` → `(2,4)`→sum `6` → match, returns `[2, 4]`.

**Complexity:** O(n) time, **O(1) space** (versus the HashMap approach's O(n) time, O(n) space).

**Edge cases:**
- **Array must already be sorted** — if it isn't, either sort it first (O(n log n), which may erase the overall time advantage) or fall back to [Hashing's](03-hashing.md) approach.
- **If you do sort first**, the indices you find refer to positions in the *sorted* array, not the original — track original indices separately beforehand if the problem needs them. This is precisely why the HashMap approach (which needs no sorting) is preferable when original indices matter.
- **No pair found** → decide upfront whether to return `[]`, `null`, or throw.

---

## Problem 2: Remove Duplicates From Sorted Array

**Problem statement:** Given a **sorted** array, remove duplicates in place so each unique value appears only once, and return the count of unique values. The first *k* positions of the array should hold the unique values in order; anything beyond that doesn't matter.

```text
Input:  nums = [1, 1, 2, 2, 3]
Output: 3                      // nums now starts with [1, 2, 3, ...]
```

**Brute force:** shift every subsequent element left by one position each time a duplicate is found — O(n²) time in the worst case.

**Two pointer approach (fast-slow):** `insertPos` (slow) tracks where the next unique value should be written, starting at `1` (the first element is always unique by itself). `i` (fast) scans from index `1` onward; whenever `nums[i]` differs from the last *written* unique value, copy it to `nums[insertPos]` and advance `insertPos`.

```js
function removeDuplicates(nums) {
  if (nums.length === 0) return 0;

  let insertPos = 1;
  for (let i = 1; i < nums.length; i++) {
    if (nums[i] !== nums[insertPos - 1]) {
      nums[insertPos] = nums[i];
      insertPos++;
    }
  }

  return insertPos;
}
```

**Trace:** `[1,1,2,2,3]` → `i=1`: `nums[1]=1 === nums[0]=1` → skip. `i=2`: `nums[2]=2 !== nums[0]=1` → write → `[1,2,2,2,3]`, `insertPos=2`. `i=3`: `nums[3]=2 === nums[1]=2` → skip. `i=4`: `nums[4]=3 !== nums[1]=2` → write → `[1,2,3,2,3]`, `insertPos=3`. Returns `3`; first 3 elements are `[1,2,3]`. ✓

**Complexity:** O(n) time, O(1) extra space (in-place).

**Edge cases:**
- **Empty array** → guard and return `0` immediately.
- **Requires sorted input** — this is not optional. The algorithm only compares each element to the *immediately preceding unique* value, so it can only detect duplicates that are adjacent. On unsorted input like `[1, 2, 1]`, it silently returns the wrong count (`3`, as if all were unique) instead of erroring — always confirm sortedness before reaching for this exact technique.
- **All identical elements** (e.g. `[2,2,2,2]`) → `insertPos` never advances past `1`; correctly returns `1`.

---

## Problem 3: Move Zeroes

**Problem statement:** Given an array, move all zeroes to the end while preserving the relative order of the non-zero elements — in place.

```text
Input:  nums = [0, 1, 0, 3, 12]
Output: [1, 3, 12, 0, 0]
```

**Brute force:** repeatedly find a zero, shift everything after it left by one, and append a zero at the end — O(n²) time.

**Two pointer approach (fast-slow):** `insertPos` tracks where the next non-zero value should go. Scan with `i`; whenever `nums[i]` is non-zero, write it at `nums[insertPos]` and advance `insertPos`. Once the scan finishes, fill everything from `insertPos` to the end with `0`.

```js
function moveZeroes(nums) {
  let insertPos = 0;
  for (let i = 0; i < nums.length; i++) {
    if (nums[i] !== 0) {
      nums[insertPos] = nums[i];
      insertPos++;
    }
  }
  for (let i = insertPos; i < nums.length; i++) {
    nums[i] = 0;
  }
}
```

**Trace:** `[0,1,0,3,12]` → non-zero pass writes `1,3,12` to positions `0,1,2` → `[1,3,12,3,12]`, `insertPos=3` → zero-fill from index `3` → `[1,3,12,0,0]`. ✓

**Complexity:** O(n) time (two linear passes), O(1) extra space.

**Edge cases:**
- **No zeroes** → `insertPos` ends at `length`; the zero-fill loop does nothing.
- **All zeroes** → `insertPos` stays `0`; the zero-fill loop rewrites every position to `0` (a harmless no-op).
- **Optimization worth mentioning:** a single-pass variant swaps `nums[insertPos]` and `nums[i]` instead of overwriting-then-refilling, avoiding the second loop entirely — same O(n) complexity class, but a nice "I know a cleaner version" detail to offer after the straightforward solution above.

---

## Problem 4: Valid Palindrome

**Problem statement:** Given a string, determine whether it reads the same forwards and backwards, considering only letters and digits and ignoring case.

```text
Input:  s = "A man, a plan, a canal: Panama"
Output: true

Input:  s = "race a car"
Output: false
```

**Brute force:** build a cleaned copy (strip non-alphanumeric characters, lowercase everything), reverse it, and compare to the original cleaned string — O(n) time, but **O(n) extra space** for the copies.

**Two pointer approach (opposite-ends):** walk `left` and `right` inward from both ends. Skip over any character that isn't alphanumeric. Compare the lowercase form of the two characters — if they ever differ, it's not a palindrome.

```js
function isPalindrome(s) {
  let left = 0;
  let right = s.length - 1;
  const isAlphanumeric = (char) => /[a-z0-9]/i.test(char);

  while (left < right) {
    if (!isAlphanumeric(s[left])) {
      left++;
      continue;
    }
    if (!isAlphanumeric(s[right])) {
      right--;
      continue;
    }
    if (s[left].toLowerCase() !== s[right].toLowerCase()) {
      return false;
    }
    left++;
    right--;
  }

  return true;
}
```

**Trace:** `"race a car"` → `'r'`/`'r'` match → `'a'`/`'a'` match → `'c'`/`'c'` match → left lands on `'e'`, right skips the space to land on `'a'` → `'e'` vs `'a'` mismatch → returns `false`. ✓

**Complexity:** O(n) time, **O(1) extra space** — versus the brute force's O(n) space for building cleaned/reversed copies.

**Edge cases:**
- **Empty string or single character** → loop never runs (or exits immediately) → correctly returns `true`.
- **String with no alphanumeric characters at all** (e.g. `",,,"`) → both pointers skip everything and cross without ever comparing → returns `true` — a vacuous-truth edge case worth stating explicitly if asked.
- **Must handle both case-insensitivity and punctuation/whitespace skipping** — easy to implement only one and miss the other.
- **Non-ASCII letters** — `/[a-z0-9]/i` only matches ASCII, so a character like `é` is treated as punctuation and skipped (`isPalindrome('éa')` is `true`). That matches the classic problem's "alphanumeric" definition; for Unicode input, use `/[\p{L}\p{N}]/u` (and iterate by code point).

---

## Problem 5: Container With Most Water

**Problem statement:** Given an array of non-negative integers where each value is the height of a vertical line at that index, find two lines that, together with the x-axis, form a container holding the most water. Return the maximum amount of water it can hold.

```text
Input:  heights = [1, 8, 6, 2, 5, 4, 8, 3, 7]
Output: 49                  // lines at index 1 (height 8) and index 8 (height 7): width 7 × height 7
```

**Brute force:** check every pair of lines and compute the area — O(n²) time.

**Two pointer approach (opposite-ends, greedy):** start `left` and `right` at both ends. At each step, compute the area (`width × shorter height`) and track the max. Then move the pointer at the **shorter** line inward — the container's capacity is capped by the shorter line, so moving the taller line's pointer can only shrink the width while the cap stays the same or gets worse; moving the shorter line's pointer is the only move that could possibly find a taller line and raise the cap.

```js
function maxArea(heights) {
  let left = 0;
  let right = heights.length - 1;
  let maxWater = 0;

  while (left < right) {
    const width = right - left;
    const height = Math.min(heights[left], heights[right]);
    maxWater = Math.max(maxWater, width * height);

    if (heights[left] < heights[right]) {
      left++;
    } else {
      right--;
    }
  }

  return maxWater;
}
```

**Trace (abbreviated):** `[1,8,6,2,5,4,8,3,7]` → `(1,7)` width `8` height `1` → area `8`; move left past the `1` → `(8,7)` width `7` height `7` → area **`49`** (the max); every subsequent step produces a smaller area, so `49` is the final answer. ✓ (matches the well-known expected result)

**Complexity:** O(n) time (the pointers together move at most `n - 1` steps), O(1) space — versus brute force's O(n²).

**Edge cases:**
- **Fewer than 2 heights** → loop condition `left < right` is false immediately, correctly returns `0` with no special-case guard needed.
- **All heights equal** → ties are broken by moving `right` (the `else` branch) in the solution above — an arbitrary but valid choice; moving `left` on ties would also reach the correct max, just via a different path.
- **A height of `0`** → produces an area of `0` for any pairing that includes it, handled naturally without special-casing.

---

## Problem 6: Three Sum

**Problem statement:** Given an array of integers, return **all unique triplets** `[a, b, c]` such that `a + b + c === 0`. The solution set must not contain duplicate triplets.

```text
Input:  nums = [-1, 0, 1, 2, -1, -4]
Output: [[-1, -1, 2], [-1, 0, 1]]
```

**Brute force:** three nested loops checking every triplet, plus deduplication of the results — O(n³) time before you even deal with duplicates.

**Two pointer approach (sort + anchor + opposite-ends):** sort the array first — O(n log n), and the price of admission for everything that follows. Then walk an **anchor** index `i` across the array; for each anchor, the problem reduces to *"find a pair in the sorted remainder summing to `-nums[i]`"* — exactly [Problem 1](#problem-1-find-pair-with-target-sum), solved with converging `left`/`right` pointers. Two deduplication rules keep the output unique: skip an anchor equal to the previous anchor, and after recording a match, skip past any repeated `left`/`right` values.

```js
function threeSum(nums) {
  const sorted = [...nums].sort((a, b) => a - b);
  const result = [];

  for (let i = 0; i < sorted.length - 2; i++) {
    if (sorted[i] > 0) break; // anchor positive → no triplet can sum to 0
    if (i > 0 && sorted[i] === sorted[i - 1]) continue; // skip duplicate anchors

    let left = i + 1;
    let right = sorted.length - 1;
    const target = -sorted[i];

    while (left < right) {
      const sum = sorted[left] + sorted[right];
      if (sum === target) {
        result.push([sorted[i], sorted[left], sorted[right]]);
        while (left < right && sorted[left] === sorted[left + 1]) left++;
        while (left < right && sorted[right] === sorted[right - 1]) right--;
        left++;
        right--;
      } else if (sum < target) {
        left++;
      } else {
        right--;
      }
    }
  }

  return result;
}
```

**Trace:** `[-1,0,1,2,-1,-4]` → sorted `[-4,-1,-1,0,1,2]`. `i=0` (−4, target 4): pairs `(−1,2)=1`, `(−1,2)=1`, `(0,2)=2`, `(1,2)=3` — always too small, `left` catches `right`, no match. `i=1` (−1, target 1): `(−1,2)=1` → match, push `[-1,-1,2]`, move both → `(0,1)=1` → match, push `[-1,0,1]`, pointers cross. `i=2` (−1): equals previous anchor → skipped (this is what prevents a duplicate `[-1,0,1]`). `i=3` (0, target 0): `(1,2)=3` too big → `right--`, pointers meet. Final: `[[-1,-1,2],[-1,0,1]]`. ✓

**Complexity:** O(n²) time (the sort is O(n log n); the anchor loop times the converging scan dominates at O(n²)). Space: O(1) auxiliary beyond the sort and the output — apart from the O(n) sorted copy this implementation makes (`[...nums]`) to avoid mutating the caller's array; sorting `nums` in place instead would remove it.

**Edge cases:**
- **Fewer than 3 elements** → the anchor loop never runs, returns `[]`.
- **All zeros** (e.g. `[0,0,0,0]`) → exactly one triplet `[0,0,0]`; the duplicate-skipping rules prevent it being reported more than once.
- **No valid triplet** (e.g. `[1,2,3]`) → the `sorted[i] > 0` early exit fires immediately on an all-positive array.
- **Why not a hash-based solution?** A `Map` variant exists (anchor + Two Sum with a map), but deduplicating triplets without sorting is messy — sorting makes both the pair search *and* deduplication natural, which is why the two-pointer version is the canonical answer.

---

## Problem 7: Sort Colors (Dutch National Flag)

**Problem statement:** Given an array containing only `0`s, `1`s and `2`s (think red, white, blue), sort it in place so equal values are adjacent and the order is `0`s, then `1`s, then `2`s — in a single pass, without calling a library sort.

```text
Input:  nums = [2, 0, 2, 1, 1, 0]
Output: [0, 0, 1, 1, 2, 2]
```

**Brute force:** `nums.sort((a, b) => a - b)` is O(n log n) — correct, but it ignores the fact that there are only three distinct values. A **counting** pass (count the `0`s, `1`s and `2`s, then overwrite the array) is O(n) time and O(1) space, but it takes two passes.

**Three-pointer approach (Dutch national flag):** extend the fast-slow idea to *three* regions. `low` is the boundary of the finished `0`s, `high` is the boundary of the finished `2`s, and `mid` scans the unknown middle. The invariant: everything before `low` is `0`, everything in `[low, mid)` is `1`, everything after `high` is `2`, and `[mid, high]` is unexamined. Look at `nums[mid]`:

- **`0`** → swap it with `nums[low]` (which is a `1` or `mid` itself), then advance both `low` and `mid`.
- **`1`** → already in the right region; advance `mid`.
- **`2`** → swap it with `nums[high]` and shrink `high`. Do **not** advance `mid` — the element just swapped in from the right has not been examined yet.

```js
function sortColors(nums) {
  let low = 0;
  let mid = 0;
  let high = nums.length - 1;

  while (mid <= high) {
    if (nums[mid] === 0) {
      [nums[low], nums[mid]] = [nums[mid], nums[low]];
      low++;
      mid++;
    } else if (nums[mid] === 1) {
      mid++;
    } else {
      [nums[mid], nums[high]] = [nums[high], nums[mid]];
      high--;
    }
  }
}
```

**Trace:** `[2,0,2,1,1,0]`, `low=0, mid=0, high=5`.

| Step | `nums[mid]` | Action | Array after | `low, mid, high` |
|---|---|---|---|---|
| 1 | `2` | swap with `nums[5]`, `high--` | `[0,0,2,1,1,2]` | `0, 0, 4` |
| 2 | `0` | swap with `nums[low]` (itself), `low++`, `mid++` | `[0,0,2,1,1,2]` | `1, 1, 4` |
| 3 | `0` | swap with `nums[low]` (itself), `low++`, `mid++` | `[0,0,2,1,1,2]` | `2, 2, 4` |
| 4 | `2` | swap with `nums[4]`, `high--` | `[0,0,1,1,2,2]` | `2, 2, 3` |
| 5 | `1` | `mid++` | `[0,0,1,1,2,2]` | `2, 3, 3` |
| 6 | `1` | `mid++` — now `mid > high`, loop ends | `[0,0,1,1,2,2]` | `2, 4, 3` |

Result `[0,0,1,1,2,2]`. ✓

**Complexity:** O(n) time — every iteration either advances `mid` or shrinks `high`, so there are at most `n` iterations; O(1) space, one pass.

**Edge cases:**
- **Empty or single-element array** → the loop never runs, or runs once without changing anything.
- **Already sorted, or all equal** → every step is an advance with no real swaps (`low` and `mid` move together on `0`s).
- **The classic bug: advancing `mid` after swapping with `high`.** The swapped-in value could be a `0` that still has to go to the front. Advancing `mid` there leaves it stranded.
- This is the same three-way partition used inside quicksort variants that handle many equal keys — see [Sorting and Searching](06-sorting-and-searching.md).

---

## Problem 8: Trapping Rain Water

**Problem statement:** Given an array of non-negative integers representing an elevation map where each bar has width `1`, compute how much water it can trap after raining.

```text
Input:  height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
Output: 6
```

**Brute force:** for every index, scan left for the tallest bar and right for the tallest bar; the water above that index is `min(leftMax, rightMax) - height[i]` (if positive) — O(n²) time. Precomputing `leftMax[]` and `rightMax[]` arrays removes the repeated scans: O(n) time, but O(n) extra space.

**Two pointer approach (opposite-ends, running maxima):** the water above a bar depends on the *lower* of the tallest walls on its two sides. Walk `left` and `right` inward, keeping `leftMax` and `rightMax` for the bars seen so far on each side, and always process the side with the **lower current bar**. If `height[left] < height[right]`, then a wall at least as tall as `height[right]` exists somewhere to the right of `left`, so `leftMax` is guaranteed to be the limiting wall for the left bar — whatever the true right-side maximum is, it can only be larger. That lets you finalize the left bar's water immediately (`leftMax - height[left]`), without knowing the exact right maximum. The `else` branch is the mirror image.

```js
function trap(height) {
  let left = 0;
  let right = height.length - 1;
  let leftMax = 0;
  let rightMax = 0;
  let water = 0;

  while (left < right) {
    if (height[left] < height[right]) {
      if (height[left] >= leftMax) leftMax = height[left];
      else water += leftMax - height[left];
      left++;
    } else {
      if (height[right] >= rightMax) rightMax = height[right];
      else water += rightMax - height[right];
      right--;
    }
  }

  return water;
}
```

**Trace:** `[0,1,0,2,1,0,1,3,2,1,2,1]`, `left=0, right=11`.

| Step | Side processed | Bar | Max after | Water added | Total |
|---|---|---|---|---|---|
| 1 | left, index 0 (`0 < 1`) | `0` | `leftMax=0` | 0 (new max) | 0 |
| 2 | right, index 11 (`1 < 1` is false) | `1` | `rightMax=1` | 0 (new max) | 0 |
| 3 | left, index 1 (`1 < 2`) | `1` | `leftMax=1` | 0 (new max) | 0 |
| 4 | left, index 2 (`0 < 2`) | `0` | `leftMax=1` | `1 - 0 = 1` | 1 |
| 5 | right, index 10 (`2 < 2` is false) | `2` | `rightMax=2` | 0 (new max) | 1 |
| 6 | right, index 9 (`2 < 1` is false) | `1` | `rightMax=2` | `2 - 1 = 1` | 2 |
| 7 | right, index 8 (`2 < 2` is false) | `2` | `rightMax=2` | 0 (new max) | 2 |
| 8 | left, index 3 (`2 < 3`) | `2` | `leftMax=2` | 0 (new max) | 2 |
| 9 | left, index 4 (`1 < 3`) | `1` | `leftMax=2` | `2 - 1 = 1` | 3 |
| 10 | left, index 5 (`0 < 3`) | `0` | `leftMax=2` | `2 - 0 = 2` | 5 |
| 11 | left, index 6 (`1 < 3`) | `1` | `leftMax=2` | `2 - 1 = 1` | **6** |

`left` reaches `right` (index 7, the tallest bar) → loop ends, `6`. ✓

**Complexity:** O(n) time (each step moves one pointer inward), O(1) space — versus O(n) space for the prefix/suffix-maximum arrays.

**Edge cases:**
- **Fewer than 3 bars** → nothing can be trapped; returns `0` (the loop either doesn't run or adds nothing).
- **Monotonic or flat heights** (`[1,2,3,4]`, `[3,3,3]`) → every bar sets a new max or ties it, so no water is added.
- **Compare with Container With Most Water** ([Problem 5](#problem-5-container-with-most-water)): both move the pointer at the lower bar, but Container maximizes one rectangle between two lines, while Trapping Rain Water sums the water over *every* bar.

---

## The General Approach: How To Solve Any Two Pointers Problem

1. **Decide: finding/comparing a pair, or compacting/filtering in place?** That answers which variant you need — opposite-ends for the former, fast-slow for the latter.
2. **For opposite-ends problems, identify what justifies the movement rule.** Sum-target problems need sorted input (sort first if the problem allows it and you don't need original indices); palindromes rely on symmetry; container/rain-water problems rely on a greedy argument and need no sorting. Whatever it is, that justification is what makes "move `left` forward" or "move `right` backward" a *correct* deduction instead of a guess.
3. **Decide the movement rule for opposite-ends problems** — this is the crux of the whole pattern:
   - Comparing a sum against a target → move whichever pointer moves the sum toward the target (too small → `left++`; too large → `right--`).
   - Comparing values at both ends directly (palindromes) → advance both pointers together on a match; skip over invalid/irrelevant positions individually.
   - Optimizing a value capped by the smaller of two bounds (container problems) → always move the pointer at the *limiting* (smaller) value.
4. **For fast-slow problems:** `slow` always marks "the next position to write a kept element." `fast` scans every element once; whenever it finds something worth keeping, write it at `slow` and advance `slow`.
5. **State the complexity trade explicitly.** Brute force is typically O(n²) (nested loop, or re-shifting the array after every removal). Two pointers is O(n) time — and frequently **O(1) extra space**, unlike HashMap and Sliding Window, because the pointers themselves do the "remembering" a hash structure would otherwise need to do.
6. **Check the shared edge cases:** empty or single-element input, the pointer-crossing stopping condition (`left >= right`), and — specifically for opposite-ends problems — whether sortedness is actually guaranteed or merely assumed.

Two Pointers' opposite-ends variant is often "the [Hashing](03-hashing.md) problem, but the input happens to be sorted" — recognizing when sortedness turns an O(n)-*space* solution into an O(1)-*space* one is one of the highest-value instincts in this whole handbook.

---

## Common Mistakes and Pitfalls

1. **Using opposite-ends sum logic on unsorted input** — "sum too small → `left++`" is only a valid deduction when everything to the right of `left` is ≥ `nums[left]`. On unsorted data the pointers silently skip the answer. Sort first (and lose original indices) or use a hash map.
2. **Using fast-slow dedup on unsorted input** — Remove Duplicates only compares against the last *written* value, so `[1, 2, 1]` returns `3`. It is a sorted-array algorithm.
3. **Off-by-one in the stopping condition** — `left < right` (pair problems, palindromes, Container) versus `mid <= high` (Sort Colors, where `nums[mid]` is still unexamined when `mid === high`). Mixing them up either skips the last element or compares an element with itself.
4. **Advancing `mid` after swapping with `high` in Sort Colors** — the element swapped in from the right has never been examined. Only advance `mid` after swapping with `low`.
5. **Forgetting duplicate skipping in Three Sum** — you need *both* the anchor skip (`sorted[i] === sorted[i - 1]`) and the `left`/`right` skip after recording a match. Leaving out either yields repeated triplets; skipping the anchor with the wrong comparison (`sorted[i] === sorted[i + 1]`) drops valid triplets such as `[-1, -1, 2]`.
6. **Moving the wrong pointer in greedy problems** — in Container With Most Water and Trapping Rain Water, move the pointer at the *lower* bar. Moving the taller one can only shrink the width without any chance of raising the limiting height.
7. **Reusing a global (`g`/`y`) regex across calls** — it keeps `lastIndex` between `.test()` calls and silently skips matches; character-class helpers such as `isAlphanumeric` should use a non-global regex.

---

## Rapid-Fire Interview Q&A

**Q: What are the two variants of Two Pointers, and how do you tell them apart?**
Opposite-ends (converging): starts at both ends, moves inward, used for pair-finding/comparison. Same-direction (fast-slow): both start near the beginning and only move forward, used for in-place compaction.

**Q: Why does "Find Pair With Target Sum" require a sorted array, but "Move Zeroes" doesn't?**
"Find Pair" decides whether to move `left` or `right` by comparing the current sum to the target — that comparison is only meaningful if the array's order is known. "Move Zeroes" decides purely from each element's own value (zero or not), independent of any other element, so input order doesn't affect correctness — only output order, which must be *preserved*, not sorted.

**Q: Does "Remove Duplicates from Sorted Array" also require sorted input, even though it's a fast-slow problem?**
Yes — it only compares each element to the immediately preceding *unique* element, which only correctly detects duplicates if equal values are guaranteed to be adjacent. On unsorted input it silently returns a wrong answer rather than erroring.

**Q: In Container With Most Water, why move the pointer at the smaller height instead of the larger one?**
The container's capacity is capped by the shorter line. Moving the taller line's pointer can only reduce the width while the cap stays the same or worsens. Moving the shorter line's pointer is the only move that could possibly raise the cap.

**Q: What's the space-complexity difference between Hashing's Two Sum and this chapter's Find Pair?**
HashMap Two Sum: O(n) space, works on unsorted input, preserves original indices. Two-pointer Find Pair: O(1) space, but requires sorted input — and if you sort an unsorted array first, you lose the original indices unless you track them separately beforehand.

**Q: Is reusing the regular expression in `isAlphanumeric` safe to call repeatedly in a loop, like in Valid Palindrome?**
Yes here, because the regex has no `g`/`y` flag. A **global** regex (`/pattern/g`) is stateful — it remembers `lastIndex` between calls — so reusing the same global regex instance across unrelated calls can silently skip matches. Without `g`, every `.test()` call is independent.

**Q: Why does Sort Colors use `mid <= high` instead of `mid < high`, and why doesn't it advance `mid` after swapping with `high`?**
When `mid === high` that one cell is still unexamined, so the loop must run once more. And the value swapped in from `high` has never been looked at — it may be a `0` that belongs at the front — so `mid` must stay put and re-examine it. After swapping with `low`, the swapped-in value is a `1` (or `mid` itself) that has already been classified, so advancing is safe.

**Q: How can Trapping Rain Water finalize a bar's water before it knows the true maximum on the other side?**
It always processes the side with the lower current bar. If `height[left] < height[right]`, a wall at least `height[right]` tall exists to the right, so the right-side maximum is ≥ `height[left]` and the water above the left bar is limited by `leftMax` alone — whatever the exact right maximum turns out to be.

---

## Senior-Level Interview Scenarios

### S1. "An upstream service promises sorted data, and your pair-sum helper occasionally returns wrong answers in production. How do you handle that?"
The two-pointer logic silently trusts its precondition: on unsorted input it returns a plausible-looking wrong answer, never an error. Decide who owns the guarantee. At a trust boundary, pay an O(n) check (one pass comparing neighbours) before the O(n) search, or assert in development builds only. If you must sort first, sort a copy (never the caller's array) with an explicit numeric comparator, because the default sort is lexicographic. If the same data is queried many times, sort once and reuse; for a single query on unsorted data, a hash set is O(n) and needs no precondition. Verify with randomized tests against an O(n²) brute force, including empty, single-element and duplicate-heavy inputs.

### S2. "Valid Palindrome must now work on user-generated text in many languages. What breaks?"
`s[i]` indexes UTF-16 code units, so an emoji or other astral character is two units and two pointers will compare its halves separately, producing wrong answers. Iterate by code point (`Array.from(s)` costs O(n) extra space, which you must be honest about versus the O(1) claim), or step over surrogate pairs manually. Visually identical text may also differ in encoding: `é` can be one code point or `e` plus a combining accent, so normalize (`normalize('NFC')`) first. Lowercasing is language-sensitive too: `'İ'.toLowerCase()` yields two code units. Finally, agree the product definition of "alphanumeric" and "same letter" before coding, then pin it down with a table of test strings.

### S3. "You need to compact a huge array (or a stream) in place without freezing the UI or corrupting shared state. How do you adapt Move Zeroes or Remove Duplicates?"
Same-direction pointers read forward only, so the algorithm works on a stream: `fast` is the read cursor, `slow` is the write cursor, and memory stays O(1) regardless of input size. The entire state is two integers, so the work can be chunked and resumed (yield between slices, or run in a Web Worker on a transferred buffer) without restarting. The hazards are ownership ones: in-place mutation changes every other reference to that array, fails on a frozen array (it throws in strict mode), and is a bug if the array is framework state that must be treated as immutable. Return a new array in those cases and accept the O(n) space. Test that the input is untouched when copying is promised, and that the relative order of kept elements is preserved.

### S4. "In review, someone asks why 3Sum uses sort-plus-two-pointers instead of a hash map. How do you justify it, and what are the failure modes?"
Both approaches are O(n²) time; the sorted version needs O(1) extra space beyond the sort, and duplicate handling is structural: skip equal values at the anchor and after each match, instead of de-duplicating results through a set of string keys. The output itself can be quadratic in size for adversarial inputs, so O(n²) is not just an implementation artifact. Trade-offs: sorting mutates (or copies) the input and loses original indices, so it fits "return values" problems but not "return indices" ones. Failure modes are missed duplicate-skip guards, infinite loops when a pointer is not advanced after a match, and comparator mistakes. Verify by comparing normalized results against an O(n³) brute force on small random arrays with many repeated values.

---

## Key Terms Glossary

- **Opposite-ends (converging) pointers** — two indices starting at both ends of a structure, moving toward each other based on a comparison.
- **Same-direction (fast-slow) pointers** — two indices both moving forward through a structure; one (fast) scans every element, the other (slow) marks the next write position for a kept element.
- **In-place** — modifying a structure using only its own storage, without allocating a second structure proportional to the input size (O(1) extra space).
- **Greedy choice** — committing to the locally-optimal move at each step without reconsidering it later; correct here because it's provable that no better answer is ever lost by doing so (e.g. Container With Most Water).
- **Dutch national flag (three-way partition)** — partitioning an array into three regions (`<`, `=`, `>` a pivot, or `0`/`1`/`2`) in one pass using `low`, `mid` and `high` pointers.
- **Stateful regex** — a `RegExp` instance with the `g` or `y` flag, which remembers `lastIndex` between `.test()`/`.exec()` calls; reusing one across unrelated calls can cause silently wrong results.

---

## Related Topics

- [Two Sum](03-hashing.md#problem-1-two-sum) — the unsorted-input alternative: O(n) space with a hash map instead of a sortedness precondition.
- [Sliding Window](05-sliding-window.md) — the same-direction relative where both indices move forward over a contiguous range.
- [Sorting and Searching](06-sorting-and-searching.md) — most opposite-ends solutions begin by sorting, so comparator and stability details apply here.
- [Rotate Array](02-arrays-and-strings.md#problem-4-rotate-array) — an in-place array problem that reuses opposite-ends reversal as a helper.
- [Detect Cycle](07-linked-lists.md#problem-2-detect-cycle) — fast/slow pointers applied to a linked list instead of an array.
- [Next Greater Element](08-stacks-and-queues.md#problem-2-next-greater-element) — the monotonic-stack technique, an alternative way to solve Trapping Rain Water.

---

## Further Reading

- [MDN: Math.min()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/min)
- [MDN: Math.max()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
- [MDN: RegExp.prototype.test()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/test)
- [MDN: String.prototype.toLowerCase()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLowerCase)
