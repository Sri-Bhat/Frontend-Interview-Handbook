# Sliding Window

> Sliding Window is the natural second pattern after [Hashing](03-hashing.md): it's for any problem about **contiguous** subarrays or substrings where a brute-force solution would keep re-scanning overlapping data. Instead of recomputing each window from scratch, you slide its boundaries and update its state incrementally. This chapter covers the core idea, the fixed-size vs variable-size distinction, four classic interview problems solved end-to-end (including the two most-asked variable-window follow-ups, Minimum Window Substring and At-Most-K-Distinct), and a repeatable framework for recognizing this pattern on a new problem.

## Table of Contents

1. [Quick Summary — The Sliding Window Pattern](#quick-summary--the-sliding-window-pattern)
2. [Why Sliding Window Matters](#why-sliding-window-matters)
3. [The Core Idea: Fixed Window vs Variable Window](#the-core-idea-fixed-window-vs-variable-window)
4. [Sliding Window in JavaScript: What You Actually Need](#sliding-window-in-javascript-what-you-actually-need)
5. [Problem 1: Longest Substring Without Repeating Characters](#problem-1-longest-substring-without-repeating-characters)
6. [Problem 2: Maximum Sum Subarray of Size K](#problem-2-maximum-sum-subarray-of-size-k)
7. [Problem 3: Minimum Window Substring](#problem-3-minimum-window-substring)
8. [Problem 4: Longest Substring With At Most K Distinct Characters](#problem-4-longest-substring-with-at-most-k-distinct-characters)
9. [The General Approach: How To Solve Any Sliding Window Problem](#the-general-approach-how-to-solve-any-sliding-window-problem)
10. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
11. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
12. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
13. [Key Terms Glossary](#key-terms-glossary)
14. [Related Topics](#related-topics)
15. [Further Reading](#further-reading)

---

## Quick Summary — The Sliding Window Pattern

| Signal in the problem statement | Window type | What you track |
|---|---|---|
| "subarray/substring of size **K**" (K given) | Fixed-size window | A running numeric aggregate (sum, count) |
| "**longest/shortest** subarray/substring such that…" | Variable-size window | A `Set`/`Map` of what's currently inside the window |
| "contains no repeating / at most K distinct characters" | Variable-size window | `Set` (existence) or `Map` (existence + count) |
| "**shortest** substring that contains all of T" | Variable-size window (shrink while valid) | A `Map` of still-needed counts + a `missing` counter |
| "maximum/minimum sum/average of contiguous elements" | Fixed-size (if size given) | A running sum, updated incrementally |

The one-sentence version: **whenever brute force would repeatedly re-scan overlapping contiguous ranges, maintain a moving window and update its state in O(1) per step instead of recomputing it from scratch.**

---

## Why Sliding Window Matters

- It's a **natural extension of HashMap** (the [Hashing](03-hashing.md) chapter): most variable-size window problems use a `Set`/`Map` internally to answer "what's currently in my window?" in O(1) — the window decides *which* elements are in play, the map/set tracks *what's inside it*.
- It collapses a huge class of "contiguous subarray/substring" problems from **O(n²) or O(n·k) brute force down to O(n)**.
- There are exactly **two flavors** — fixed-size (the window length is given) and variable-size (the window grows/shrinks based on a condition) — and correctly identifying which flavor you're facing is most of the battle.

---

## The Core Idea: Fixed Window vs Variable Window

Brute force for "every contiguous subarray/substring" problems typically re-examines overlapping data from scratch: generating all O(n²) subarrays, or re-summing each fixed-size window independently (O(n·k)).

The sliding window insight: keep two pointers, `left` and `right`, that define a contiguous window. Moving `right` forward **expands** the window; moving `left` forward **shrinks** it. Because the window is contiguous, you can update its running total/contents in O(1) per step (add what just entered, remove what just left) instead of recomputing the whole window again.

```text
Brute force:       for each window start, recompute the whole window's sum/contents  →  O(n·k) or O(n²)
Sliding window:     maintain running state; add the incoming element, remove the outgoing one  →  O(n)
```

- **Fixed-size window** — the size `k` is given up front. Slide by exactly one step at a time: subtract the element leaving, add the element entering.
- **Variable-size window** — no fixed size. Grow the right edge until the window becomes invalid, then shrink the left edge until it's valid again, recording the best window seen along the way.

---

## Sliding Window in JavaScript: What You Actually Need

Just two pointers (plain variables), plus — only when the window's *contents* need tracking rather than a single number — a `Set` or `Map`, the exact same structures from [Hashing](03-hashing.md).

| Window type | What moves | What you track | Example |
|---|---|---|---|
| Fixed-size | Both pointers move together, one step at a time | A running numeric aggregate | Maximum Sum Subarray of Size K |
| Variable-size | Right pointer expands; left pointer shrinks only when needed | A `Set`/`Map` of the window's contents | Longest Substring Without Repeating Characters |

---

## Problem 1: Longest Substring Without Repeating Characters

**Problem statement:** Given a string `s`, return the length of the longest substring that contains no repeating characters.

```text
Input:  s = "abcabcbb"
Output: 3                 // "abc"

Input:  s = "pwwkew"
Output: 3                 // "wke" — must be contiguous, so "pwke" doesn't count
```

**Brute force:** check every substring for uniqueness — O(n²) substrings, each taking up to O(n) to verify, so O(n³) naively.

**Sliding window approach (variable-size):** expand `right` one character at a time, adding each character to a `Set`. If the incoming character is already in the `Set` (a repeat), shrink from `left` — removing characters from the `Set` — until that repeat is gone. Record the window size after every expansion.

```js
function lengthOfLongestSubstring(s) {
  const windowChars = new Set();
  let left = 0;
  let maxLength = 0;

  for (let right = 0; right < s.length; right++) {
    while (windowChars.has(s[right])) {
      windowChars.delete(s[left]);
      left++;
    }
    windowChars.add(s[right]);
    maxLength = Math.max(maxLength, right - left + 1);
  }

  return maxLength;
}
```

**Trace:** `"abcabcbb"` → `a`, `b`, `c` enter one by one (window `"abc"`, length `3`). Second `a` at index `3`: already in the `Set` → remove `s[0]='a'`, `left=1`, add `a` → `"bca"` (3). `b` at `4`: remove `b`, `left=2` → `"cab"` (3). `c` at `5`: remove `c`, `left=3` → `"abc"` (3). `b` at `6`: the `while` loop runs **twice** — remove `s[3]='a'` (`b` still inside), then remove `s[4]='b'`, `left=5` → add `b` → `"cb"` (2). `b` at `7`: remove `c`, then `b`, `left=7` → `"b"` (1). `maxLength = 3`. ✓

**Complexity:** O(n) time — every character is added to and removed from the `Set` at most once across the *entire* run, even though the `while` loop can fire more than once per outer iteration. Space: O(min(n, alphabet size)) for the `Set`.

**Edge cases:**
- **Empty string** → loop never runs, correctly returns `0`.
- **All unique characters** (e.g. `"abcdef"`) → the `while` loop never triggers; the window grows to cover the whole string.
- **All identical characters** (e.g. `"aaaa"`) → the window collapses back to size `1` on every step; answer is `1`.
- **Astral characters** — `s[right]` is a UTF-16 code unit, so `"💡😀"` (which share a high surrogate) is measured as `3` code units, not `2` characters. Iterate by code point (`[...s]`) if that matters.
- **Optimization worth mentioning:** a `Map<char, lastIndex>` lets you jump `left` directly to `lastIndex + 1` instead of shrinking one character at a time, removing the inner `while` loop entirely — same O(n) complexity class, fewer operations in practice:

```js
function lengthOfLongestSubstringJump(s) {
  const lastSeen = new Map();
  let left = 0;
  let maxLength = 0;

  for (let right = 0; right < s.length; right++) {
    const previous = lastSeen.get(s[right]);
    if (previous !== undefined && previous >= left) left = previous + 1;
    lastSeen.set(s[right], right);
    maxLength = Math.max(maxLength, right - left + 1);
  }

  return maxLength;
}
```

The `previous >= left` guard is essential: `lastSeen` also remembers characters that already left the window. On `"abba"`, the final `a` has `previous = 0`, but `left` is already `2`; jumping to `previous + 1 = 1` would move `left` *backward* and report `3` instead of the correct `2`.

---

## Problem 2: Maximum Sum Subarray of Size K

**Problem statement:** Given an array of integers `arr` and a positive integer `k`, find the maximum sum achievable from any contiguous subarray of exactly `k` elements.

```text
Input:  arr = [2, 1, 5, 1, 3, 2], k = 3
Output: 9                            // the subarray [5, 1, 3]
```

**Brute force:** for every one of the `n - k + 1` starting positions, sum the next `k` elements from scratch — O(n·k) time.

**Sliding window approach (fixed-size):** compute the sum of the first window once. Then slide one step at a time: subtract the element leaving the window (the current leftmost), add the element entering it (the new rightmost) — each slide becomes O(1) instead of O(k).

```js
function maxSumSubarrayOfSizeK(arr, k) {
  let windowSum = 0;
  for (let i = 0; i < k; i++) {
    windowSum += arr[i];
  }

  let maxSum = windowSum;
  for (let end = k; end < arr.length; end++) {
    windowSum += arr[end] - arr[end - k]; // add incoming, remove outgoing
    maxSum = Math.max(maxSum, windowSum);
  }

  return maxSum;
}
```

**Trace:** `[2,1,5,1,3,2]`, `k=3` → first window `2+1+5 = 8`, `maxSum=8`. Slide to `end=3`: `+arr[3] - arr[0] = +1 - 2` → `7` (window `[1,5,1]`). `end=4`: `+3 - 1` → `9` (window `[5,1,3]`), `maxSum=9`. `end=5`: `+2 - 5` → `6` (window `[1,3,2]`). Final `maxSum = 9`. ✓

**Complexity:** O(n) time (one pass to build the first window, one more to slide it), O(1) extra space — no `Set`/`Map` needed here, since the window's entire "state" is a single running number.

**Edge cases:**
- **`arr.length < k`** → no valid window exists; **as written the function returns `NaN`** (the first loop reads past the end and adds `undefined`), so add an explicit guard and decide whether to return `null`, `-Infinity`, or throw — there's no universal convention.
- **`k === arr.length`** → only one possible window: the sum of the entire array.
- **Negative numbers** → work unchanged; the running sum absorbs negative contributions the same way as positive ones, with no special-casing needed.
- **Non-integer values** → a long running sum accumulates floating-point rounding error; prefer integers (or scaled integers) when exact results matter.

---

## Problem 3: Minimum Window Substring

**Problem statement:** Given strings `s` and `t`, return the **shortest** substring of `s` that contains every character of `t`, counting duplicates (if `t` has two `'a'`s, the window needs at least two). If no such window exists, return `""`.

```text
Input:  s = "ADOBECODEBANC", t = "ABC"
Output: "BANC"
```

**Brute force:** check every substring of `s` and keep the shortest one that covers `t` — O(n²) substrings, each needing an O(n + m) coverage check, so O(n³) overall.

**Sliding window approach (variable-size, shrink while valid):** this is the mirror image of Problem 1. There, the window shrinks while it is *invalid*; here, it **expands until it is valid, then shrinks for as long as it stays valid**, recording the shortest valid window along the way. Track coverage with a `need` map (`need[c]` = how many more copies of `c` the window still requires; it goes **negative** when the window holds surplus copies) and one integer, `missing` — the number of characters of `t` not yet covered. Checking validity is then O(1): `missing === 0`.

```js
function minWindow(s, t) {
  if (t.length === 0 || s.length < t.length) return '';

  const need = new Map();
  for (let i = 0; i < t.length; i++) need.set(t[i], (need.get(t[i]) ?? 0) + 1);

  let missing = t.length; // characters of t still not covered by the window
  let left = 0;
  let bestStart = 0;
  let bestLength = Infinity;

  for (let right = 0; right < s.length; right++) {
    const incoming = s[right];
    if (need.has(incoming)) {
      if (need.get(incoming) > 0) missing--; // only a *needed* copy reduces `missing`
      need.set(incoming, need.get(incoming) - 1);
    }

    while (missing === 0) {
      if (right - left + 1 < bestLength) {
        bestLength = right - left + 1;
        bestStart = left;
      }
      const outgoing = s[left];
      if (need.has(outgoing)) {
        need.set(outgoing, need.get(outgoing) + 1);
        if (need.get(outgoing) > 0) missing++; // we just dropped a required copy
      }
      left++;
    }
  }

  return bestLength === Infinity ? '' : s.slice(bestStart, bestStart + bestLength);
}
```

The `> 0` checks are what make duplicates work: a surplus copy (`need` already `<= 0`) is added and removed without touching `missing`.

**Trace:** `s = "ADOBECODEBANC"`, `t = "ABC"` → `need = {A:1, B:1, C:1}`, `missing = 3`. `right` expands through `A, D, O, B, E, C` → at `right=5` `missing` hits `0`: window `"ADOBEC"` (length 6) is the first valid one → `best = "ADOBEC"`. Shrink: dropping `A` makes `missing = 1` → stop, `left = 1`. `right` continues; at `right=10` (`'A'`) the window `s[1..10]` is valid again, and shrinking keeps it valid while dropping `D, O, B, E` (the window `s[5..10] = "CODEBA"` has length 6 — not shorter than the best, so no update); dropping `C` at `left=5` breaks it, `left = 6`. At `right=12` (`'C'`) the window `s[6..12] = "ODEBANC"` (7) is valid; shrinking passes through `"DEBANC"` (6), `"EBANC"` (5 → new best) and `"BANC"` (4 → new best); dropping `B` at `left=9` breaks it. Result `"BANC"`. ✓

**Complexity:** O(n + m) time — `right` visits each index once and `left` only moves forward, so each index enters and leaves the window at most once (O(m) to build `need`); O(k) space for the `need` map, where k is the number of distinct characters in `t`.

**Edge cases:**
- **`t` longer than `s`**, or any character of `t` missing from `s` → `missing` never reaches `0`; returns `""`.
- **Duplicates in `t`** (`s = "aa"`, `t = "aa"`) → needs both copies; the `> 0` guards ensure a single `a` is not counted twice.
- **Several shortest windows** → the strict `<` keeps the leftmost one.
- **Empty `t`** → returns `""` here (conventions differ; confirm with the interviewer).
- **Case-sensitive, and code-unit based** — `'A'` and `'a'` are different characters, and `s[i]` indexes UTF-16 code units, which is fine for ASCII input.

---

## Problem 4: Longest Substring With At Most K Distinct Characters

**Problem statement:** Given a string `s` and an integer `k`, return the length of the longest substring that contains at most `k` distinct characters.

```text
Input:  s = "eceba", k = 2
Output: 3                 // "ece"
```

**Brute force:** for every start index, extend the end while the number of distinct characters stays `<= k`, tracking the length — O(n²) time (each extension is an O(1) `Set` add; the O(n³) variant recounts distinct characters from scratch).

**Sliding window approach (variable-size, `Map` of counts):** expand `right`, adding the character to a `Map<char, count>`. If the map now has more than `k` keys, shrink from `left`, decrementing counts and **deleting a key when its count reaches `0`** — that is exactly why a `Set` is not enough here (see the Q&A below): removing `s[left]` must not evict a character that still appears later in the window. Record the window length after every expansion.

```js
function longestSubstringKDistinct(s, k) {
  if (k === 0) return 0;

  const counts = new Map();
  let left = 0;
  let best = 0;

  for (let right = 0; right < s.length; right++) {
    counts.set(s[right], (counts.get(s[right]) ?? 0) + 1);

    while (counts.size > k) {
      const outgoing = s[left];
      const remaining = counts.get(outgoing) - 1;
      if (remaining === 0) counts.delete(outgoing);
      else counts.set(outgoing, remaining);
      left++;
    }

    best = Math.max(best, right - left + 1);
  }

  return best;
}
```

**Trace:** `"eceba"`, `k=2` → `e`: `{e:1}`, window `"e"` (1). `c`: `{e:1, c:1}`, `"ec"` (2). `e`: `{e:2, c:1}`, `"ece"` (3) → `best=3`. `b`: `{e:2, c:1, b:1}` has 3 keys > 2 → remove `s[0]='e'` (`e:1`, still 3 keys) → remove `s[1]='c'` (`c` hits 0 → deleted) → `{e:1, b:1}`, `left=2`, window `"eb"` (2). `a`: `{e:1, b:1, a:1}` → remove `s[2]='e'` (deleted) → `{b:1, a:1}`, `left=3`, window `"ba"` (2). Final `best = 3`. ✓

**Complexity:** O(n) time (each index enters and leaves the window once), O(k) space — the map never holds more than `k + 1` keys.

**Edge cases:**
- **`k = 0`** → no non-empty substring qualifies; the explicit guard returns `0` (without it the `while` would shrink the window to empty and still return `0`, but the guard makes the intent clear).
- **`k` ≥ the number of distinct characters in `s`** → the shrink loop never runs; the answer is `s.length`.
- **Empty string** → `0`.
- **The same template solves "at most K distinct" for arrays of numbers**, "fruit into baskets" (`k = 2`), and — with `Map` size replaced by a different validity check — most "longest window such that…" problems.

---

## The General Approach: How To Solve Any Sliding Window Problem

1. **Confirm the elements are contiguous.** Sliding window only applies to a contiguous subarray/substring. If the problem allows picking a non-contiguous subset, this is the wrong pattern.
2. **Decide fixed vs variable size.**
   - Window size given explicitly (a `k` in the problem) → fixed-size window.
   - Window must grow/shrink to satisfy some condition ("longest/shortest such that…") → variable-size window.
3. **Fixed-size:** compute the first window's aggregate once, then slide one step at a time, updating it in O(1) — add what's entering, remove what's leaving — instead of recomputing.
4. **Variable-size:** expand `right` to grow the window. For "longest such that…" problems, the moment it becomes invalid, shrink `left` until it's valid again, then record the best window after every expansion. For "shortest such that…" problems (Minimum Window Substring) it flips: once the window is valid, shrink `left` for as long as it *stays* valid, recording the best window at each step.
5. **Decide what window "state" to track.**
   - Just a number (sum, count) → a running variable is enough.
   - "What distinct things are currently inside the window" → `Set` (existence) or `Map` (existence + count), exactly like [Hashing](03-hashing.md).
6. **State the complexity trade explicitly.** Brute force is typically O(n·k) or O(n²) because it recomputes each window from scratch; sliding window is O(n) because every element enters and leaves the window at most once.
7. **Check the shared edge cases:** window larger than the input, empty input, all-identical elements (a variable window may collapse to size 1 repeatedly), and negative numbers if you're summing.

Sliding Window frequently works *together* with the [Hashing](03-hashing.md) pattern — the window decides *which* elements are currently in play, and a `Map`/`Set` answers *what's inside it* in O(1).

---

## Common Mistakes and Pitfalls

1. **Using `if` instead of `while` to shrink** — one removal may not restore validity (the duplicate can sit several positions in from `left`). Shrink in a loop until the window is valid again.
2. **Recording the best window at the wrong moment** — for "longest" problems record *after* restoring validity; for "shortest" problems (Minimum Window Substring) record *inside* the shrink loop, while the window is still valid.
3. **Jumping `left` backward in the `lastSeen` optimization** — the map still remembers characters that already left the window; always use `left = Math.max(left, previous + 1)` (or the equivalent `previous >= left` guard). `"abba"` is the classic failing input.
4. **Mishandling duplicate requirements** — in Minimum Window Substring a `Set` of required characters is wrong when `t` has repeats; count needs per character and only decrement `missing` while a copy is still *needed* (`need > 0`).
5. **Applying a window to the wrong problem** — sliding window needs a monotone validity rule (growing the window never fixes an invalid window, shrinking never breaks a valid one, or vice versa). Arrays with negative numbers and "sum equals K" break that rule; use prefix sums + a hash map ([Arrays and Strings](02-arrays-and-strings.md#problem-6-subarray-sum-equals-k)).
6. **Unguarded boundaries** — `k > arr.length` makes the fixed-window sum `NaN`, `k = 0` has no meaningful answer, and an empty string should return the empty answer, not crash. Decide these before the loop.
7. **Claiming O(n²) because of the nested loop** — `while` inside `for` is still O(n) when `left` only moves forward; say "each index enters and leaves the window at most once".

---

## Rapid-Fire Interview Q&A

**Q: How do you tell a fixed-size from a variable-size sliding window problem?**
Fixed-size: the problem gives you an explicit window length (a `k`). Variable-size: the problem asks for the longest/shortest window satisfying some condition, with no size given.

**Q: Why is sliding window O(n) instead of O(n²) or O(n·k)?**
Every element enters and leaves the window at most once across the whole run, so the total work across all expansions and shrinks is bounded by `n` — even though that work is spread unevenly across iterations.

**Q: In "Longest Substring Without Repeating Characters," why use a `while` loop instead of a single `if` to shrink the window?**
A single repeat can require shrinking past one or more earlier characters that sit *before* the actual duplicate in the window, before that duplicate itself finally leaves and the window becomes valid again. A `while` handles this correctly; a one-time `if` would stop too early and leave a hidden duplicate inside the window.

**Q: What's the complexity of brute force vs sliding window for "Maximum Sum Subarray of Size K"?**
Brute force: O(n·k), re-summing every window. Sliding window: O(n) time, O(1) space, since the window update is a single subtraction and addition.

**Q: Can sliding window be used for non-contiguous selections?**
No — contiguity is the defining requirement. Non-contiguous subset problems need a different pattern entirely (e.g. dynamic programming, backtracking).

**Q: When do you reach for a `Map` instead of a `Set` inside a variable-size window?**
When you need more than "is this in the window" — e.g. "at most K **distinct** characters" problems need a count per character (to know when a character's count drops to zero and can be fully removed), not just presence.

**Q: In Minimum Window Substring, why track a `missing` counter instead of checking the whole `need` map after every move?**
Re-checking the map would cost O(k) per step. `missing` is updated in O(1) at the only two moments it can change — when a *needed* copy enters (`need > 0` before decrement) and when a needed copy leaves (`need > 0` after increment) — so validity is just `missing === 0`.

**Q: What are the other common sliding-window variants worth knowing?**
Longest Repeating Character Replacement (window valid while `length - maxCount <= k`), Permutation in String / Find All Anagrams (fixed window of `t.length` with a frequency comparison), and Sliding Window Maximum (fixed window plus a monotonic deque — see [Stacks and Queues](08-stacks-and-queues.md)).

---

## Senior-Level Interview Scenarios

### S1. "A teammate used a shrinking window for 'shortest subarray with sum at least K', and it fails on real data. What went wrong?"
Variable windows rely on **monotonicity**: expanding must never make a window "less valid" and shrinking must never make it "more valid". With non-negative numbers, adding an element can only raise the sum, so shrinking from the left is safe. Negative values break this: after shrinking, a later element could still rescue a shorter window you already discarded, so the greedy pointer movement skips correct answers. The fix is a different tool, such as prefix sums with a monotonic deque (see [Sliding Window Maximum](08-stacks-and-queues.md#problem-5-sliding-window-maximum) for the deque technique). Before reaching for a window, state the invariant and check it holds for the full input domain; then test against an O(n²) brute force on arrays that include negatives and zeros.

### S2. "Your fixed-window running average is slowly drifting from the true value on financial data. Why, and what do you do?"
Incremental update (`sum += incoming - outgoing`) is exact in real arithmetic but not in floating point. Each step rounds, and a small value can vanish entirely: adding `1` to `1e16` and later subtracting `1e16` gives `0`, not `1`. The error accumulates over a long-lived window. Options: keep money in integer minor units (cents), use `BigInt` once values could exceed 2^53 − 1, or periodically recompute the window sum from scratch to bound the drift, trading a little time for correctness. Verify by comparing the incremental result with a from-scratch recompute on adversarial inputs that mix very large and very small magnitudes.

### S3. "'At most K distinct characters' runs on user text containing emoji and accents. Does the window still count correctly?"
Only if you define "character". `s[i]` walks UTF-16 code units, so an astral emoji counts as two keys in the `Map`, and `e` plus a combining accent counts as two separate "characters" visually shown as one. Decide the unit: code points (`Array.from(s)`) or user-perceived graphemes (`Intl.Segmenter`, available in modern engines). Either way, pre-split the text into an array and run the window over that array, at the cost of O(n) extra space and a more complicated mapping back to original string offsets if you must return a substring. Test with strings such as a flag or skin-tone emoji and decomposed accents, and document the chosen definition.

### S4. "Design 'at most N requests per user per 60 seconds'. How does sliding window apply, and what are the trade-offs?"
The window boundary is time, not an index: keep a queue of timestamps per user, evict from the front while older than the cutoff, and accept if the queue length is below N. That is an exact sliding window, with O(N) memory per active user and amortized O(1) per request, because each timestamp is enqueued and dequeued once. A cheaper fixed-window counter uses O(1) memory per user but can allow a burst across a window boundary of up to twice the limit. A hybrid weights the previous and current counters to approximate the window. Failure modes: clock skew between servers, unbounded memory if idle users are never evicted, and non-monotonic clocks. Test with an injected clock and boundary timestamps.

---

## Key Terms Glossary

- **Sliding window** — maintaining a contiguous range over an array/string and incrementally updating its state as the window's boundaries move, instead of recomputing from scratch.
- **Fixed-size window** — a sliding window whose length is constant and given up front (a `k` in the problem).
- **Variable-size window** — a sliding window whose length grows/shrinks dynamically based on whether a condition currently holds.
- **Window invariant** — the condition that must stay true for the current window to be considered valid (e.g. "contains no repeating characters").
- **Two-pointer technique** — the broader family sliding window belongs to: maintaining two indices over the data. In a sliding window both indices only move forward; other two-pointer problems move them toward each other (see [Two Pointers](04-two-pointers.md)).
- **Amortized complexity** — the average cost per operation across an entire sequence of operations, even if individual operations occasionally cost more (the inner `while` loop in Problem 1 can run several iterations in one step, but totals O(n) across the whole run).

---

## Related Topics

- [Hashing](03-hashing.md) — the frequency maps and sets that hold window state come from this chapter.
- [Two Pointers](04-two-pointers.md) — the broader two-index family; sliding window is the same-direction, contiguous-range case.
- [Subarray Sum Equals K](02-arrays-and-strings.md#problem-6-subarray-sum-equals-k) — the prefix-sum plus hash map approach for cases where negatives break the shrinking-window invariant.
- [Sliding Window Maximum](08-stacks-and-queues.md#problem-5-sliding-window-maximum) — a fixed window combined with a monotonic deque.
- [Problem Solving Patterns](17-problem-solving-patterns.md) — how to recognize "contiguous range" signals among other patterns.
- [Complexity Analysis](01-complexity-analysis.md#amortized-analysis) — why the inner shrink loop still totals O(n).

---

## Further Reading

- [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN: Math.max()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
