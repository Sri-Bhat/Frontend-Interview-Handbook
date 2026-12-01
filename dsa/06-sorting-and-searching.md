# Sorting and Searching

> Sorting and binary search are the workhorses of interview problem solving — half of all "optimal" solutions begin with "sort the input" or "binary search over the answer". This chapter compares the classic sorting algorithms, demystifies JavaScript's `Array.prototype.sort`, and drills the binary search template plus its hardest variations. It leans on [Complexity Analysis](01-complexity-analysis.md) for the O(n log n) lower bound, feeds directly into [Greedy and Intervals](13-greedy-and-intervals.md) (sort-then-sweep), and pairs with [Heaps and Priority Queues](11-heaps-and-priority-queues.md) for top-K alternatives.

## Table of Contents

1. [Quick Summary — Sorting and Searching](#quick-summary--sorting-and-searching)
2. [Sorting Algorithms Compared](#sorting-algorithms-compared)
3. [JavaScript's Array.prototype.sort](#javascripts-arrayprototypesort)
4. [Merge Sort and Quicksort Implementations](#merge-sort-and-quicksort-implementations)
5. [The Binary Search Master Template](#the-binary-search-master-template)
6. [Problem 1: Classic Binary Search](#problem-1-classic-binary-search)
7. [Problem 2: First and Last Position of Element in Sorted Array](#problem-2-first-and-last-position-of-element-in-sorted-array)
8. [Problem 3: Search in Rotated Sorted Array](#problem-3-search-in-rotated-sorted-array)
9. [Problem 4: Koko Eating Bananas (Search on the Answer)](#problem-4-koko-eating-bananas-search-on-the-answer)
10. [Problem 5: Kth Largest Element via Quickselect](#problem-5-kth-largest-element-via-quickselect)
11. [The General Approach: How To Solve Any Sorting/Searching Problem](#the-general-approach-how-to-solve-any-sortingsearching-problem)
12. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
13. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
14. [Key Terms Glossary](#key-terms-glossary)
15. [Further Reading](#further-reading)

---

## Quick Summary — Sorting and Searching

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Sorted array" + "find/count a value" | Binary search | O(log n) |
| "Sorted array" + "first/last occurrence" | Lower/upper bound binary search | O(log n) |
| "Rotated sorted array" | Modified binary search (one half is always sorted) | O(log n) |
| "Minimum X such that condition holds" (monotonic) | Binary search on the answer | O(n log range) |
| "Kth largest/smallest" | Quickselect (or heap — see [Heaps](11-heaps-and-priority-queues.md)) | O(n) average |
| Unsorted input, answer depends on order | Sort first, then sweep | O(n log n) |

The one-sentence version: **if the data — or the answer space — is sorted or monotonic, you can discard half of it per step; otherwise sort it first in O(n log n) and unlock two pointers, greedy sweeps, and binary search.**

---

## Sorting Algorithms Compared

| Algorithm | Best | Average | Worst | Space | Stable? | Notes |
|---|---|---|---|---|---|---|
| Bubble sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Teaching tool only |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes | Great on small or nearly-sorted input |
| Selection sort | O(n²) | O(n²) | O(n²) | O(1) | No | Minimal swaps, otherwise avoid |
| Merge sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | Guaranteed; basis of many library sorts |
| Quicksort | O(n log n) | O(n log n) | O(n²) | O(log n) avg | No (typical) | Fastest in practice with random pivot |
| Heap sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Guaranteed + in-place, poor cache behavior |
| Counting sort | O(n + k) | O(n + k) | O(n + k) | O(k) | Yes | Non-comparison; k = value range |
| Radix sort | O(d(n + k)) | O(d(n + k)) | O(d(n + k)) | O(n + k) | Yes | d = digit count; integers/strings |

**Comparison sorts cannot beat O(n log n)** in the worst case — that's an information-theoretic lower bound. Counting and radix sort sidestep it by never comparing elements, at the price of assumptions about the value range.

**Stability** means equal elements keep their original relative order. It matters when records carry extra data: sort employees by name, then stably by department — within each department, names remain alphabetical. Multi-key sorts rely on this: **sort by the secondary key first, then stably by the primary key** (or use one compound comparator).

---

## JavaScript's Array.prototype.sort

Three facts every JS interview candidate must know cold:

1. **The default sort is lexicographic on strings** — `[10, 9, 1].sort()` yields `[1, 10, 9]` because elements are converted to strings. **Always pass a numeric comparator: `(a, b) => a - b`** for ascending, `(a, b) => b - a` for descending.
2. **`sort` is guaranteed stable since ES2019** — every modern engine complies (V8 uses TimSort).
3. **Complexity is typically O(n log n)** — the spec doesn't mandate it, but real engines deliver it. It sorts **in place** and returns the same array; use `toSorted()` (ES2023) for a sorted copy.

```js
const nums = [10, 9, 1, 40];
nums.sort((a, b) => a - b);          // [1, 9, 10, 40] — numeric ascending
const byAgeThenName = (a, b) =>
  a.age - b.age || a.name.localeCompare(b.name); // compound comparator
```

The comparator must be **consistent** (a total order): returning random or contradictory values produces implementation-defined garbage. Also note `a - b` misbehaves with `NaN` or mixed types — sanitize first.

---

## Merge Sort and Quicksort Implementations

**Merge sort** — divide, sort halves, merge. Guaranteed O(n log n) time (log n levels × O(n) merge per level — see [Complexity Analysis](01-complexity-analysis.md)), O(n) space, stable.

```js
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = arr.length >> 1;
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  const merged = [];
  let i = 0;
  let j = 0;
  while (i < left.length && j < right.length) {
    // <= keeps equal elements in original order → stability
    if (left[i] <= right[j]) merged.push(left[i++]);
    else merged.push(right[j++]);
  }
  while (i < left.length) merged.push(left[i++]);
  while (j < right.length) merged.push(right[j++]);
  return merged;
}
```

**Quicksort** — partition around a pivot so smaller elements end up left of it, then recurse on both sides. Shown with the **Lomuto partition** (simpler to write under pressure than Hoare's, at the cost of a few more swaps):

```js
function quickSort(arr, lo = 0, hi = arr.length - 1) {
  if (lo >= hi) return arr;
  const p = partition(arr, lo, hi);
  quickSort(arr, lo, p - 1);
  quickSort(arr, p + 1, hi);
  return arr;
}

function partition(arr, lo, hi) {
  // Randomized pivot defends against sorted/adversarial input
  const r = lo + Math.floor(Math.random() * (hi - lo + 1));
  [arr[r], arr[hi]] = [arr[hi], arr[r]];
  const pivot = arr[hi];
  let store = lo; // everything left of `store` is < pivot
  for (let i = lo; i < hi; i++) {
    if (arr[i] < pivot) {
      [arr[i], arr[store]] = [arr[store], arr[i]];
      store++;
    }
  }
  [arr[store], arr[hi]] = [arr[hi], arr[store]];
  return store;
}
```

Average **O(n log n)** time, **O(log n)** stack space. **Worst case O(n²)** when the pivot is consistently the min or max — each partition peels off one element, giving n levels of O(n) work. A fixed pivot (first/last element) hits this on already-sorted input, which is *common* in practice — hence the random pivot. Hoare's partition does ~3× fewer swaps but its invariants are fussier; naming the trade-off is enough in an interview.

---

## The Binary Search Master Template

```js
function binarySearchTemplate(nums, target) {
  let left = 0;
  let right = nums.length - 1; // inclusive bounds
  while (left <= right) {
    const mid = left + ((right - left) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

The **two genuinely hard parts** of binary search:

1. **Loop condition — `left <= right` vs `left < right`.** With *inclusive* bounds (`right = n - 1`) and exact-match search, use `left <= right` — a one-element range still needs checking. With *boundary-finding* searches (lower bound), it's cleaner to use `right = n` (exclusive) and `left < right`, converging to a single index with **no `-1` sentinel and no infinite-loop risk** as long as the range strictly shrinks every iteration. Pick one convention per problem and keep every line consistent with it — most binary search bugs are mixed conventions.
2. **Mid computation.** `(left + right) / 2` overflows fixed-width integers in C/Java; JavaScript numbers are 64-bit floats, so it's a **non-issue in JS** — but write `left + ((right - left) >> 1)` anyway, both as a portable habit and because interviewers notice.

**Variations to recognize on sight:**

- **First/last occurrence (lower/upper bound)** — Problem 2 below.
- **Rotated sorted array** — Problem 3 below.
- **Search on the answer** — when the array isn't sorted but a **predicate over candidate answers is monotonic** (false…false, true…true), binary search the answer space — Problem 4 below.
- **Quickselect** — Kth order statistic without fully sorting — Problem 5 below; the heap alternative is in [Heaps and Priority Queues](11-heaps-and-priority-queues.md).

---

## Problem 1: Classic Binary Search

**Problem statement:** Given a sorted (ascending) array of distinct integers and a target, return the target's index, or −1 if absent.

```text
Input:  nums = [-1, 0, 3, 5, 9, 12], target = 9
Output: 4
```

**Brute force:** linear scan — O(n) time. Fine for tiny arrays, but it ignores the sorted property entirely.

**Approach:** maintain an inclusive search range `[left, right]` guaranteed to contain the target if it exists. Compare the middle element: a match returns immediately; `nums[mid] < target` means the answer lies strictly right of mid, so discard the left half including mid; otherwise discard the right half including mid. Each step halves the range.

```js
function binarySearch(nums, target) {
  let left = 0;
  let right = nums.length - 1;
  while (left <= right) {
    const mid = left + ((right - left) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  return -1;
}
```

**Trace:** `nums = [-1, 0, 3, 5, 9, 12]`, target 9.
- left=0, right=5 → mid=2, nums[2]=3 < 9 → left=3
- left=3, right=5 → mid=4, nums[4]=9 === 9 → return 4 ✓

**Complexity:** O(log n) time — the range halves each iteration; O(1) space.

**Edge cases:**
- Empty array — the loop never runs, returns −1.
- Target smaller/larger than all elements — range collapses off either end, returns −1.
- Single-element array — `left <= right` ensures the lone element is still examined.

---

## Problem 2: First and Last Position of Element in Sorted Array

**Problem statement:** Given a sorted array with duplicates and a target, return `[firstIndex, lastIndex]` of the target, or `[-1, -1]` if absent — in O(log n).

```text
Input:  nums = [5, 7, 7, 8, 8, 10], target = 8
Output: [3, 4]
```

**Brute force:** linear scan recording first and last sighting — O(n). Also: find *any* occurrence with binary search, then expand outward — but with n/2 duplicates the expansion is O(n), defeating the purpose.

**Approach:** build a **lower bound** — the first index whose value is ≥ target — using the exclusive-bound template (`right = n`, loop while `left < right`). Then the first occurrence is `lowerBound(target)` (if it actually holds the target), and the last occurrence is `lowerBound(target + 1) − 1` — one helper, used twice. This lower/upper-bound pattern is the foundation of every "count occurrences in sorted array" question.

```js
function searchRange(nums, target) {
  // First index i with nums[i] >= value; returns nums.length if none.
  const lowerBound = (value) => {
    let left = 0;
    let right = nums.length;
    while (left < right) {
      const mid = left + ((right - left) >> 1);
      if (nums[mid] >= value) right = mid;
      else left = mid + 1;
    }
    return left;
  };

  const first = lowerBound(target);
  if (first === nums.length || nums[first] !== target) return [-1, -1];
  return [first, lowerBound(target + 1) - 1];
}
```

**Trace:** `nums = [5, 7, 7, 8, 8, 10]`, target 8.
- `lowerBound(8)`: left=0, right=6 → mid=3, nums[3]=8 ≥ 8 → right=3; left=0, right=3 → mid=1, nums[1]=7 < 8 → left=2; left=2, right=3 → mid=2, nums[2]=7 < 8 → left=3; left===right → 3. nums[3]=8 ✓, first=3.
- `lowerBound(9)`: left=0, right=6 → mid=3, nums[3]=8 < 9 → left=4; left=4, right=6 → mid=5, nums[5]=10 ≥ 9 → right=5; left=4, right=5 → mid=4, nums[4]=8 < 9 → left=5; returns 5 → last = 5 − 1 = 4.
- Result `[3, 4]` ✓

**Complexity:** O(log n) time — two binary searches; O(1) space.

**Edge cases:**
- Target absent but within range (e.g. 6 here) — `nums[first]` ≠ target → `[-1, -1]`.
- Target greater than every element — `first === nums.length`, guard before indexing.
- Entire array equals the target — returns `[0, n − 1]`.
- Empty array — lowerBound returns 0, guard catches it.

---

## Problem 3: Search in Rotated Sorted Array

**Problem statement:** A sorted array of distinct integers has been rotated at an unknown pivot (e.g. `[0,1,2,4,5,6,7]` → `[4,5,6,7,0,1,2]`). Find the target's index or return −1, in O(log n).

```text
Input:  nums = [4, 5, 6, 7, 0, 1, 2], target = 0
Output: 4
```

**Brute force:** linear scan, O(n) — correct but ignores the near-sorted structure the problem is testing.

**Approach:** the key invariant — **after any rotation, at least one half of any `[left, right]` range is properly sorted.** Compare `nums[left]` with `nums[mid]` to identify the sorted half, then check whether the target lies inside that half's value range: if yes, search it; if no, the target can only be in the other (possibly rotated) half. Either way, half the range is discarded per step — ordinary binary search with one extra case analysis.

```js
function searchRotated(nums, target) {
  let left = 0;
  let right = nums.length - 1;
  while (left <= right) {
    const mid = left + ((right - left) >> 1);
    if (nums[mid] === target) return mid;
    if (nums[left] <= nums[mid]) {
      // Left half [left..mid] is sorted
      if (nums[left] <= target && target < nums[mid]) right = mid - 1;
      else left = mid + 1;
    } else {
      // Right half [mid..right] is sorted
      if (nums[mid] < target && target <= nums[right]) left = mid + 1;
      else right = mid - 1;
    }
  }
  return -1;
}
```

**Trace:** `nums = [4, 5, 6, 7, 0, 1, 2]`, target 0.
- left=0, right=6 → mid=3, nums[3]=7 ≠ 0. nums[0]=4 ≤ 7 → left half sorted. Is 4 ≤ 0 < 7? No → left=4.
- left=4, right=6 → mid=5, nums[5]=1 ≠ 0. nums[4]=0 ≤ 1 → left half sorted. Is 0 ≤ 0 < 1? Yes → right=4.
- left=4, right=4 → mid=4, nums[4]=0 === 0 → return 4 ✓

**Complexity:** O(log n) time, O(1) space — one half is eliminated per iteration.

**Edge cases:**
- No rotation at all — the `nums[left] <= nums[mid]` branch always fires; degenerates to plain binary search.
- Two-element array — `<=` (not `<`) in the sorted-half test matters when `left === mid`.
- With **duplicates** allowed, `nums[left] === nums[mid] === nums[right]` is ambiguous — you must shrink both ends, degrading worst case to O(n); mention this follow-up unprompted.

---

## Problem 4: Koko Eating Bananas (Search on the Answer)

**Problem statement:** Koko has `piles[i]` bananas in each pile and `h` hours. Each hour she picks one pile and eats up to `k` bananas from it (a pile smaller than `k` still consumes the whole hour). Find the **minimum** integer speed `k` that finishes all piles within `h` hours.

```text
Input:  piles = [3, 6, 7, 11], h = 8
Output: 4
```

**Brute force:** try k = 1, 2, 3, … and simulate each — O(maxPile · n) time, because the answer can be as large as the biggest pile.

**Approach:** nothing here is sorted — but the **answer space is monotonic**: if speed k finishes in time, every speed above k also does. So the predicate `canFinish(k)` looks like `false, false, …, false, true, true, …` over k ∈ [1, max(piles)], and we binary search for the **first true** — exactly the lower-bound template, with the predicate replacing the array. Hours needed at speed k = Σ ⌈pile / k⌉, computed in O(n).

```js
function minEatingSpeed(piles, h) {
  const hoursNeeded = (speed) => {
    let hours = 0;
    for (const pile of piles) hours += Math.ceil(pile / speed);
    return hours;
  };

  let lo = 1;
  let hi = Math.max(...piles);
  while (lo < hi) {
    const mid = lo + ((hi - lo) >> 1);
    if (hoursNeeded(mid) <= h) hi = mid; // mid works — try slower
    else lo = mid + 1;                   // too slow — must speed up
  }
  return lo;
}
```

**Trace:** `piles = [3, 6, 7, 11]`, h = 8.
- lo=1, hi=11 → mid=6: ⌈3/6⌉+⌈6/6⌉+⌈7/6⌉+⌈11/6⌉ = 1+1+2+2 = 6 ≤ 8 → hi=6
- lo=1, hi=6 → mid=3: 1+2+3+4 = 10 > 8 → lo=4
- lo=4, hi=6 → mid=5: 1+2+2+3 = 8 ≤ 8 → hi=5
- lo=4, hi=5 → mid=4: 1+2+2+3 = 8 ≤ 8 → hi=4
- lo === hi = 4 → return 4 ✓

**Complexity:** O(n log m) time where m = max pile — O(log m) probes, each costing O(n); O(1) space.

**Edge cases:**
- h === piles.length — one hour per pile → answer is max(piles).
- A single pile — pure ⌈pile/k⌉ ≤ h arithmetic.
- h much larger than needed — answer converges down to 1 (lo starts at 1, never below).
- The same "first k where a monotonic predicate flips" shape solves ship-capacity, split-array-largest-sum, and minimum-days problems — recognize the family, not the costume.

---

## Problem 5: Kth Largest Element via Quickselect

**Problem statement:** Given an unsorted integer array, return the kth largest element (by sorted order, not distinctness) — faster than fully sorting.

```text
Input:  nums = [3, 2, 1, 5, 6, 4], k = 2
Output: 5
```

**Brute force:** sort descending and take index k−1 — O(n log n). The heap alternative — a size-k min-heap — gives O(n log k), ideal for streams; see [Heaps and Priority Queues](11-heaps-and-priority-queues.md).

**Approach:** **quickselect** — quicksort's partition, but recurse into only *one* side. The kth largest sits at index `n − k` in ascending order. Partition once: the pivot lands at its final sorted position `p`. If `p` is the target index, done; if `p < target`, the answer is strictly right of p; otherwise strictly left. Each round discards one side, so expected work is n + n/2 + n/4 + … = **O(n) average** — but **O(n²) worst case** with consistently bad pivots, which the random pivot makes vanishingly unlikely.

```js
function findKthLargest(nums, k) {
  const target = nums.length - k; // index in ascending order
  let lo = 0;
  let hi = nums.length - 1;
  while (true) {
    const p = partitionLomuto(nums, lo, hi);
    if (p === target) return nums[p];
    if (p < target) lo = p + 1;
    else hi = p - 1;
  }
}

function partitionLomuto(arr, lo, hi) {
  const r = lo + Math.floor(Math.random() * (hi - lo + 1));
  [arr[r], arr[hi]] = [arr[hi], arr[r]];
  const pivot = arr[hi];
  let store = lo;
  for (let i = lo; i < hi; i++) {
    if (arr[i] < pivot) {
      [arr[i], arr[store]] = [arr[store], arr[i]];
      store++;
    }
  }
  [arr[store], arr[hi]] = [arr[hi], arr[store]];
  return store;
}
```

**Trace:** `nums = [3, 2, 1, 5, 6, 4]`, k=2 → target index 4. (Assume the random pivot picks the last element each round.)
- partition(0,5), pivot=4: i=0 (3<4, store→1), i=1 (2<4, store→2), i=2 (1<4, store→3), i=3 (5≥4), i=4 (6≥4); final swap store=3 ↔ hi=5 → array `[3,2,1,4,6,5]`, p=3.
- p=3 < 4 → lo=4.
- partition(4,5), pivot=5: i=4 (6≥5, no move); final swap store=4 ↔ hi=5 → array `[3,2,1,4,5,6]`, p=4.
- p === target → return nums[4] = 5 ✓ (sorted array is [1,2,3,4,5,6]; 2nd largest is 5.)

**Complexity:** O(n) average time (geometric series of shrinking partitions), O(n²) worst case; O(1) auxiliary space with the iterative loop — but it **mutates the input**, worth stating aloud.

**Edge cases:**
- k = 1 (maximum) or k = n (minimum) — target index n−1 or 0; both work.
- All elements equal — Lomuto still terminates: nothing is `< pivot`, p = lo each round, and the target is eventually hit.
- Duplicates in general — "kth largest" counts positions, not distinct values; quickselect handles this naturally.
- Interview trade-off: quickselect O(n) average but mutating and worst-case fragile; heap O(n log k), non-mutating, stream-friendly. Offer both.

---

## The General Approach: How To Solve Any Sorting/Searching Problem

1. **Check whether the input is sorted or near-sorted** (rotated, two sorted halves, sorted matrix) — if so, binary search in some form is almost certainly intended.
2. **If unsorted, ask what sorting would buy you** — adjacency of equal or near-equal elements enables two pointers, greedy sweeps, and interval merging; O(n log n) is usually an acceptable price.
3. **If asked for "minimum/maximum value such that…", test the predicate for monotonicity** — if feasibility flips exactly once across the answer range, binary search the answer, not the array.
4. **Pick the template deliberately** — exact match: inclusive bounds + `left <= right`; boundary (first true / lower bound): exclusive bound + `left < right`, and never mix the two mid-problem.
5. **Define the invariant aloud** — e.g. "the answer, if it exists, is always within [left, right]" — and check that every branch preserves it and strictly shrinks the range.
6. **Verify on a 2-element input** — nearly every off-by-one and infinite-loop bug in binary search shows up at n = 2.
7. **State complexity and alternatives** — O(log n) vs O(n log n) vs quickselect-vs-heap, and why your choice fits the constraints (see [Reading the Constraints](01-complexity-analysis.md#reading-the-constraints)).

## Common Mistakes and Pitfalls

1. **Calling `.sort()` without a comparator on numbers** — lexicographic order silently sorts `[10, 9, 1]` into `[1, 10, 9]`.
2. **Mixing bound conventions** — `right = nums.length` with `left <= right`, or `right = mid` paired with inclusive bounds — both cause out-of-range reads or infinite loops.
3. **Infinite loop from a non-shrinking range** — if a branch assigns `left = mid` (not `mid + 1`) with a floor-mid, a 2-element range never shrinks.
4. **Expanding outward from a found index for first/last occurrence** — O(n) with heavy duplicates; use lower/upper bound instead.
5. **Forgetting quicksort's worst case** — always mention O(n²) and the randomized-pivot defense; sorted input with a fixed pivot is the classic trap.
6. **Assuming stability where there is none** — handwritten quicksort and selection sort reorder equal elements; JS's built-in sort is stable, your own may not be.
7. **Binary-searching a non-monotonic predicate** — search-on-answer is only valid when feasibility flips exactly once; justify monotonicity before using it.
8. **Mutating the caller's array silently** — `sort` and quickselect work in place; flag it or copy first.

## Rapid-Fire Interview Q&A

**Q: Why does `[10, 9, 1].sort()` return `[1, 10, 9]`?**
Without a comparator, elements are compared as strings — "10" < "9" lexicographically. Pass `(a, b) => a - b`.

**Q: Is JavaScript's built-in sort stable?**
Yes — guaranteed by the spec since ES2019; V8 implements TimSort.

**Q: When do you use `left < right` vs `left <= right`?**
`left <= right` with inclusive bounds for exact-match search (return on hit); `left < right` with an exclusive right bound for boundary-finding, converging to one index.

**Q: Why is quicksort O(n²) worst case and how do you prevent it?**
A pivot that's always the min/max shrinks the range by only 1, giving n levels of O(n) partitioning. Randomize the pivot (or use median-of-three) to make this astronomically unlikely.

**Q: Quickselect vs a heap for kth largest?**
Quickselect: O(n) average, O(n²) worst, in-place, mutates input. Size-k min-heap: O(n log k) guaranteed, works on streams. Pick by constraints.

**Q: What makes "search on the answer" valid?**
A monotonic feasibility predicate — once a candidate works, all larger (or all smaller) candidates work too, so the true/false boundary is binary-searchable.

**Q: Can anything sort faster than O(n log n)?**
Comparison sorts can't — it's a proven lower bound. Counting/radix sort reach O(n + k) by exploiting bounded integer ranges instead of comparisons.

**Q: Is integer overflow in `(left + right) / 2` a problem in JavaScript?**
Not for realistic array sizes — JS numbers are 64-bit floats, safe up to 2⁵³. Write `left + ((right - left) >> 1)` anyway as a portable habit.

## Key Terms Glossary

- **Stable sort** — equal elements retain their original relative order.
- **Comparator** — function `(a, b)` returning negative/zero/positive to define sort order; must be a consistent total order.
- **Partition** — rearranging a range around a pivot so smaller values precede it; the pivot ends at its final sorted index.
- **Lomuto / Hoare partition** — two partition schemes; Lomuto is simpler, Hoare does fewer swaps.
- **Lower bound** — first index whose value is ≥ target; **upper bound** — first index whose value is > target.
- **Search on the answer** — binary search over candidate answers using a monotonic feasibility predicate instead of a sorted array.
- **Quickselect** — partition-based selection of the kth order statistic in O(n) average time.
- **Monotonic predicate** — boolean function over an ordered domain that flips from false to true at most once.

## Further Reading

- [Array.prototype.sort() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Array.prototype.toSorted() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSorted)
- [Binary search algorithm — Wikipedia](https://en.wikipedia.org/wiki/Binary_search_algorithm)
- [Merge sort — Wikipedia](https://en.wikipedia.org/wiki/Merge_sort)
- [Quicksort — Wikipedia](https://en.wikipedia.org/wiki/Quicksort)
- [Quickselect — Wikipedia](https://en.wikipedia.org/wiki/Quickselect)
- [Timsort — Wikipedia](https://en.wikipedia.org/wiki/Timsort)
