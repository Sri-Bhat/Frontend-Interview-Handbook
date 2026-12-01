# Greedy Algorithms and Intervals

> Greedy algorithms make the **locally optimal choice at every step and never look back** — when that works, they beat dynamic programming on both code length and runtime. This chapter covers when greedy is provably correct (and when it silently fails), the exchange-argument you can sketch in an interview to justify a greedy choice, and the single most interview-common greedy family: **interval problems** — scheduling, merging, and sweep-line counting. Greedy sits right next to [Dynamic Programming](14-dynamic-programming.md) in the decision tree: if greedy breaks, DP is almost always the fallback. Plain interval merging lives in [Arrays and Strings](02-arrays-and-strings.md), and the heap-based variants of these problems lean on [Heaps and Priority Queues](11-heaps-and-priority-queues.md).

## Table of Contents

1. [Quick Summary — Greedy and Intervals](#quick-summary--greedy-and-intervals)
2. [What Makes an Algorithm Greedy](#what-makes-an-algorithm-greedy)
3. [Interval Problems: The Two Canonical Sorts](#interval-problems-the-two-canonical-sorts)
4. [Sweep-Line: Event-Based Processing](#sweep-line-event-based-processing)
5. [Problem 1: Non-overlapping Intervals](#problem-1-non-overlapping-intervals)
6. [Problem 2: Meeting Rooms II](#problem-2-meeting-rooms-ii)
7. [Problem 3: Jump Game](#problem-3-jump-game)
8. [Problem 4: Jump Game II](#problem-4-jump-game-ii)
9. [Problem 5: Insert Interval](#problem-5-insert-interval)
10. [Problem 6: Gas Station](#problem-6-gas-station)
11. [The General Approach: How To Solve Any Greedy Problem](#the-general-approach-how-to-solve-any-greedy-problem)
12. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
13. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
14. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
15. [Key Terms Glossary](#key-terms-glossary)
16. [Related Topics](#related-topics)
17. [Further Reading](#further-reading)

---

## Quick Summary — Greedy and Intervals

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Maximum number of non-overlapping intervals" / "min removals" | Sort by **end time**, keep greedily | O(n log n) |
| "Merge intervals" / "insert an interval" | Sort by **start time**, sweep and extend | O(n log n) |
| "Minimum rooms / platforms / resources at once" | Sweep-line with +1/−1 events (or min-heap) | O(n log n) |
| "Can you reach the end" / "minimum jumps" | Track furthest reach greedily | O(n) |
| "Circular tour / find a valid starting point" | Total-feasibility check + reset-point greedy | O(n) |
| "Minimum coins for arbitrary denominations" | **Greedy fails** — use [Dynamic Programming](14-dynamic-programming.md) | O(amount · #coins) |

The one-sentence version: **a greedy algorithm commits to the locally best choice at each step and never revisits it — it is only correct when you can argue (via an exchange argument) that no future information could make that choice wrong, and intervals sorted by end time are the canonical example.**

---

## What Makes an Algorithm Greedy

A greedy algorithm builds a solution **one irreversible choice at a time**: at each step it picks whatever looks best *right now*, by some simple local criterion, and never reconsiders. No backtracking, no table of subproblems — which is why greedy solutions are usually a sort plus a single linear pass.

Greedy is **correct** only when the problem has two properties:

- **Greedy-choice property** — some globally optimal solution contains the locally optimal first choice. You don't lose anything by committing early.
- **Optimal substructure** — after making the greedy choice, what remains is a smaller instance of the same problem, and an optimal solution to it combines with the greedy choice to stay optimal.

The standard interview justification is the **exchange argument**: assume some optimal solution *doesn't* start with your greedy choice, then show you can *swap* the greedy choice in without making the solution worse. For interval scheduling: "Suppose the optimal set picks a meeting that ends later than the earliest-ending one. Swap in the earliest-ending meeting — it frees up at least as much time afterward, so the rest of the optimal set still fits. Therefore picking the earliest-ending meeting first is never wrong." Two sentences, and the interviewer knows you understand *why*, not just *what*.

**The classic trap — coin change.** For denominations like US coins `[1, 5, 10, 25]`, greedy (always take the largest coin that fits) happens to be optimal. For arbitrary denominations it **breaks**: with coins `[1, 3, 4]` and amount `6`, greedy takes `4 + 1 + 1` = 3 coins, but the optimum is `3 + 3` = 2 coins. The greedy choice (take the 4) destroys the better future — exactly what the greedy-choice property forbids. When denominations are arbitrary you need [Dynamic Programming](14-dynamic-programming.md), where this exact example is worked in full.

**Greedy vs DP — the decision guide:**

| Question to ask | If yes → | If no → |
|---|---|---|
| Can I state a sort order / local rule and defend it with an exchange argument? | Greedy | Keep probing |
| Do earlier choices change the *value* of later options (not just availability)? | DP | Greedy may work |
| Does a small counterexample break my local rule? | DP | Greedy |
| Do I need the count/value of *all* ways, not just one optimal? | DP (or counting) | Greedy possible |

Practical interview heuristic: **try greedy first, attack it with small counterexamples for two minutes, and fall back to DP the moment one survives.** Stating this plan out loud is itself a strong signal.

---

## Interval Problems: The Two Canonical Sorts

Nearly every interval problem starts with a sort, and *which field you sort by* determines the algorithm:

| Sort by | Use when | Classic problems |
|---|---|---|
| **End time** (ascending) | Selecting a **maximum set of non-overlapping** intervals | Non-overlapping Intervals, activity selection, "max meetings in one room" |
| **Start time** (ascending) | **Merging / sweeping** across intervals in timeline order | Merge Intervals (see [Arrays and Strings](02-arrays-and-strings.md)), Insert Interval, Meeting Rooms II |

Why end time for selection? The interval that **ends earliest leaves the most room** for everything after it — that's the exchange argument from the previous section. Why start time for merging? Because overlaps can only be detected when you process intervals in the order they *begin*; sorting by start guarantees each new interval can only overlap the one you're currently building.

In JavaScript, remember that `Array.prototype.sort` compares **as strings by default** — always pass a comparator: `intervals.sort((a, b) => a[1] - b[1])` for end-time, `(a, b) => a[0] - b[0]` for start-time. Sorting is O(n log n) time; V8's sort is stable, which occasionally matters for tie-breaking.

---

## Sweep-Line: Event-Based Processing

When the question is "how many intervals are **active at once**" — rooms, platforms, servers, overlapping bookings — convert each interval into two **events**: `(start, +1)` and `(end, −1)`. Sort all events by time, then sweep left to right keeping a **running counter**; its maximum is the answer.

```js
function maxConcurrent(intervals) {
  const events = [];
  for (const [start, end] of intervals) {
    events.push([start, 1], [end, -1]);
  }
  // At equal times, process -1 before +1 so [1,3] and [3,5] don't overlap.
  events.sort((a, b) => a[0] - b[0] || a[1] - b[1]);

  let active = 0;
  let peak = 0;
  for (const [, delta] of events) {
    active += delta;
    peak = Math.max(peak, active);
  }
  return peak;
}
```

The crucial detail is the **tie-break**: if one interval ends exactly when another starts, process the `−1` first (for half-open `[start, end)` semantics) so back-to-back intervals don't count as overlapping. Sweep-line runs in O(n log n) time and O(n) space, and generalizes to 2D problems (skyline, rectangle union), where it is typically paired with a heap or balanced tree holding the currently active items.

---

## Problem 1: Non-overlapping Intervals

**Problem statement:** Given an array of intervals `[start, end]`, return the **minimum number of intervals to remove** so the rest are non-overlapping. Touching endpoints (`[1,2]` and `[2,3]`) do **not** count as overlapping.

```text
Input:  intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: remove [1,3]; the remaining [[1,2],[2,3],[3,4]] don't overlap.
```

**Brute force:** Try every subset of intervals, keep the largest subset that is mutually non-overlapping, and return `n − size`. That's O(2ⁿ · n) — checking all subsets — and hopeless beyond ~20 intervals.

**Approach:** Flip the question: *minimum removals = n − maximum number of non-overlapping intervals you can keep*. Maximizing the kept set is classic **activity selection**: sort by **end time**, then scan — keep an interval whenever its start is ≥ the end of the last kept interval. The exchange argument: the earliest-ending interval can always be part of some optimal kept set, because swapping it in for whatever the optimal set chose first can only free up more room.

```js
function eraseOverlapIntervals(intervals) {
  if (intervals.length === 0) return 0;

  intervals.sort((a, b) => a[1] - b[1]); // sort by end time

  let kept = 1;
  let lastEnd = intervals[0][1];

  for (let i = 1; i < intervals.length; i++) {
    const [start, end] = intervals[i];
    if (start >= lastEnd) {
      kept++;
      lastEnd = end;
    }
    // else: overlaps the kept set — this interval is removed
  }
  return intervals.length - kept;
}
```

**Trace:** `[[1,2],[2,3],[3,4],[1,3]]` → sorted by end: `[[1,2],[2,3],[1,3],[3,4]]`.

| Interval | start ≥ lastEnd? | Action | kept | lastEnd |
|---|---|---|---|---|
| [1,2] | — (first) | keep | 1 | 2 |
| [2,3] | 2 ≥ 2 ✓ | keep | 2 | 3 |
| [1,3] | 1 ≥ 3 ✗ | remove | 2 | 3 |
| [3,4] | 3 ≥ 3 ✓ | keep | 3 | 4 |

Removals = 4 − 3 = **1** ✓

**Complexity:** O(n log n) time — dominated by the sort; the scan is O(n). O(1) extra space beyond the sort (sorting in place; V8's TimSort itself may use up to O(n) auxiliary memory).

**Edge cases:**
- Empty array or a single interval → 0 removals.
- All intervals identical, e.g. `[[1,2],[1,2],[1,2]]` → keep one, remove n − 1.
- Touching endpoints `[1,2],[2,3]` must **not** be treated as overlapping — hence `>=`, not `>`.
- Fully nested intervals like `[1,10],[2,3]` — sorting by end correctly keeps the short inner one.

---

## Problem 2: Meeting Rooms II

**Problem statement:** Given meeting time intervals `[start, end)`, return the **minimum number of conference rooms** required to hold all of them.

```text
Input:  intervals = [[0,30],[5,10],[15,20]]
Output: 2
Explanation: [0,30] occupies one room the whole time; [5,10] and [15,20]
share a second room.
```

**Brute force:** For each meeting, scan all other meetings to count how many overlap it, and take the max — O(n²) and also subtly wrong unless you count *simultaneous* overlap at a single point in time correctly. The sweep-line fixes both.

**Approach (sweep-line):** The minimum number of rooms equals the **maximum number of meetings active at any instant**. Emit `(start, +1)` and `(end, −1)` events, sort by time (ends before starts on ties, since `[5,10]` and `[10,12]` can share a room), and sweep with a running counter — its peak is the answer.

```js
function minMeetingRooms(intervals) {
  const events = [];
  for (const [start, end] of intervals) {
    events.push([start, 1], [end, -1]);
  }
  events.sort((a, b) => a[0] - b[0] || a[1] - b[1]); // ends (-1) before starts (+1)

  let rooms = 0;
  let maxRooms = 0;
  for (const [, delta] of events) {
    rooms += delta;
    maxRooms = Math.max(maxRooms, rooms);
  }
  return maxRooms;
}
```

**Min-heap alternative:** sort meetings by start time and keep a min-heap of **end times of occupied rooms**. For each meeting, if the heap's minimum end ≤ this start, pop it (that room frees up), then push this meeting's end; the heap's peak size is the answer. Same O(n log n) time, and it generalizes when you need to know *which* room each meeting gets — see [Heaps and Priority Queues](11-heaps-and-priority-queues.md) for the MinHeap implementation.

**Trace:** `[[0,30],[5,10],[15,20]]` → events sorted: `(0,+1) (5,+1) (10,−1) (15,+1) (20,−1) (30,−1)`.

| Event | rooms | maxRooms |
|---|---|---|
| (0, +1) | 1 | 1 |
| (5, +1) | 2 | 2 |
| (10, −1) | 1 | 2 |
| (15, +1) | 2 | 2 |
| (20, −1) | 1 | 2 |
| (30, −1) | 0 | 2 |

Answer: **2** ✓

**Complexity:** O(n log n) time — sorting 2n events; O(n) space for the event list.

**Edge cases:**
- Empty input → 0 rooms.
- Back-to-back meetings `[1,5],[5,9]` → 1 room — the tie-break (−1 before +1) is what makes this work.
- All meetings at the same time → n rooms.
- One meeting spanning everything (like `[0,30]` above) — it permanently holds a room; the counter never drops to 0 until the end.

---

## Problem 3: Jump Game

**Problem statement:** You're at index 0 of an array where `nums[i]` is the **maximum** jump length from position `i`. Return `true` if you can reach the last index.

```text
Input:  nums = [2,3,1,1,4]
Output: true          (0 → 1 → 4, or 0 → 2 → 3 → 4)

Input:  nums = [3,2,1,0,4]
Output: false         (every path lands on index 3, which has jump 0)
```

**Brute force:** DFS/backtracking over every possible jump from every position — O(2ⁿ) in the worst case. Memoizing positions gives O(n²), still unnecessary.

**Approach:** Track a single number — `furthest`, the furthest index reachable so far. Scan left to right: if the current index is beyond `furthest`, you're stranded and the answer is false; otherwise extend `furthest = max(furthest, i + nums[i])`. The greedy insight: **you don't care *how* you reached an index, only *whether* you can** — the set of reachable indices is always a prefix `[0..furthest]`, so one integer summarizes all paths.

```js
function canJump(nums) {
  let furthest = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > furthest) return false; // stranded — can't even reach index i
    furthest = Math.max(furthest, i + nums[i]);
    if (furthest >= nums.length - 1) return true;
  }
  return true; // single-element array
}
```

**Trace:** `nums = [2,3,1,1,4]`

| i | i > furthest? | i + nums[i] | furthest |
|---|---|---|---|
| 0 | 0 > 0 ✗ | 2 | 2 |
| 1 | 1 > 2 ✗ | 4 | 4 ≥ 4 → return true |

Answer: **true** ✓ — and for `[3,2,1,0,4]`: furthest goes 3, 3, 3, 3; at i = 4, `4 > 3` → **false** ✓

**Complexity:** O(n) time — one pass; O(1) space — a single variable.

**Edge cases:**
- Single element `[0]` → true (you're already at the last index).
- First element 0 with length > 1 → false immediately.
- Large values that overshoot the end — `furthest >= n − 1` handles it; no need to land exactly.
- Zeros that are never *forced* stops, like `[2,0,1]` → true.

---

## Problem 4: Jump Game II

**Problem statement:** Same setup as Jump Game, but now reaching the last index is guaranteed possible — return the **minimum number of jumps** to get there.

```text
Input:  nums = [2,3,1,1,4]
Output: 2             (jump 0 → 1, then 1 → 4)
```

**Brute force:** BFS over indices, or DP where `dp[i]` = min jumps to reach `i`, filled by checking all predecessors — O(n²). Works, but the greedy does it in one pass.

**Approach:** Think of it as **BFS in layers without a queue**. Everything reachable in `j` jumps forms a contiguous window; `currentEnd` marks where the current layer ends, and `farthest` tracks the furthest index anything in this layer can reach. When the scan hits `currentEnd`, the layer is exhausted — you *must* take another jump, so increment `jumps` and the next layer extends to `farthest`. Greedy justification: within a layer it never matters which exact index you jumped from, only the furthest frontier the whole layer can push to.

```js
function jump(nums) {
  let jumps = 0;
  let currentEnd = 0; // right edge of the current BFS layer
  let farthest = 0;   // furthest reach of the next layer

  for (let i = 0; i < nums.length - 1; i++) {
    farthest = Math.max(farthest, i + nums[i]);
    if (i === currentEnd) { // layer exhausted — must jump
      jumps++;
      currentEnd = farthest;
    }
  }
  return jumps;
}
```

Note the loop runs to `n − 2`: once you're standing on the last index you never jump again, and including it would overcount.

**Trace:** `nums = [2,3,1,1,4]` (n = 5, loop i = 0..3)

| i | i + nums[i] | farthest | i === currentEnd? | jumps | currentEnd |
|---|---|---|---|---|---|
| 0 | 2 | 2 | 0 === 0 ✓ | 1 | 2 |
| 1 | 4 | 4 | 1 === 2 ✗ | 1 | 2 |
| 2 | 3 | 4 | 2 === 2 ✓ | 2 | 4 |
| 3 | 4 | 4 | 3 === 4 ✗ | 2 | 4 |

Answer: **2** ✓

**Complexity:** O(n) time — single pass; O(1) space — three variables.

**Edge cases:**
- Single element → 0 jumps (the loop never runs).
- Two elements → always 1 jump.
- A long run of 1s — one jump per index; verifies the layer logic degenerates correctly.
- Don't include index `n − 1` in the loop, or you may count a phantom extra jump when `currentEnd` lands exactly on the last index.

---

## Problem 5: Insert Interval

**Problem statement:** Given a list of **non-overlapping intervals sorted by start**, insert a new interval and merge as necessary so the result stays sorted and non-overlapping. (Merging an *unsorted, mutually overlapping* list from scratch is the classic Merge Intervals problem, covered in [Arrays and Strings](02-arrays-and-strings.md) — this is its surgical cousin that exploits the pre-sorted input.)

```text
Input:  intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
```

**Brute force:** Append the new interval, re-sort, and run full Merge Intervals — O(n log n). Correct, but wastes the fact that the input is already sorted; an O(n) single pass exists.

**Approach:** Three phases in one left-to-right pass. **Phase 1:** copy every interval that ends strictly before the new one starts — untouched. **Phase 2:** every interval whose start ≤ the new interval's end *overlaps* it — absorb each by widening `newInterval` to the union (`min` of starts, `max` of ends). **Phase 3:** push the widened interval, then copy the rest. Each interval is examined once; the greedy "absorb while overlapping" is safe because the input's sorted order means overlapping intervals are contiguous.

```js
function insertInterval(intervals, newInterval) {
  const result = [];
  let [newStart, newEnd] = newInterval;
  let i = 0;
  const n = intervals.length;

  // Phase 1: strictly before the new interval
  while (i < n && intervals[i][1] < newStart) {
    result.push(intervals[i]);
    i++;
  }

  // Phase 2: absorb everything that overlaps
  while (i < n && intervals[i][0] <= newEnd) {
    newStart = Math.min(newStart, intervals[i][0]);
    newEnd = Math.max(newEnd, intervals[i][1]);
    i++;
  }
  result.push([newStart, newEnd]);

  // Phase 3: strictly after
  while (i < n) {
    result.push(intervals[i]);
    i++;
  }
  return result;
}
```

**Trace:** `intervals = [[1,3],[6,9]]`, `newInterval = [2,5]`

| Phase | Interval | Test | Action | newInterval |
|---|---|---|---|---|
| 1 | [1,3] | end 3 < 2? ✗ | stop phase 1 | [2,5] |
| 2 | [1,3] | start 1 ≤ 5? ✓ | absorb → [min(2,1), max(5,3)] | [1,5] |
| 2 | [6,9] | start 6 ≤ 5? ✗ | stop phase 2, push [1,5] | — |
| 3 | [6,9] | — | copy | — |

Result: `[[1,5],[6,9]]` ✓

**Complexity:** O(n) time — each interval visited exactly once; O(n) space for the output array (O(1) auxiliary).

**Edge cases:**
- Empty `intervals` → result is just `[newInterval]`.
- New interval before everything (`[0,0]` into `[[1,2]]`) or after everything — phases 2/1 are empty respectively.
- New interval swallowing the whole list — phase 2 absorbs everything.
- Touching endpoints: `[1,3]` and new `[3,5]` merge to `[1,5]` because the overlap tests use `<` / `<=` consistently with closed intervals.

---

## Problem 6: Gas Station

**Problem statement:** There are `n` gas stations on a circle. `gas[i]` is fuel available at station `i`; `cost[i]` is fuel needed to drive from station `i` to `i + 1`. Starting with an empty tank, return the index of the station from which you can complete one full circuit clockwise, or `−1` if impossible. The answer is guaranteed unique if it exists.

```text
Input:  gas = [1,2,3,4,5], cost = [3,4,5,1,2]
Output: 3
Explanation: start at station 3 with 4 fuel; the tank never goes negative
around the full loop.
```

**Brute force:** Simulate the full circuit from each of the n starting points — O(n²). Fine for small n, but the two greedy observations below collapse it to one pass.

**Approach:** Two facts carry the whole solution. **Feasibility:** if `sum(gas) >= sum(cost)` — i.e. the total balance is ≥ 0 — a valid start *must* exist (and it's unique by the problem's guarantee); if the total is negative, no start works. **Reset-point greedy:** scan stations accumulating `tank += gas[i] − cost[i]`; the moment `tank` drops below 0 at station `i`, **no station in the failed stretch can be the answer** — any start between the old candidate and `i` would arrive at `i` with *even less* fuel (it skips the non-negative prefix the old candidate had banked). So discard the whole stretch, set the candidate to `i + 1`, and reset `tank` to 0. One pass, and the surviving candidate is the answer whenever the total balance check passes.

```js
function canCompleteCircuit(gas, cost) {
  let totalBalance = 0;
  let tank = 0;
  let start = 0;

  for (let i = 0; i < gas.length; i++) {
    const balance = gas[i] - cost[i];
    totalBalance += balance;
    tank += balance;
    if (tank < 0) {   // stretch [start..i] cannot host the answer
      start = i + 1;
      tank = 0;
    }
  }
  return totalBalance >= 0 ? start : -1;
}
```

**Trace:** `gas = [1,2,3,4,5]`, `cost = [3,4,5,1,2]` → per-station balance: `[−2, −2, −2, +3, +3]`, total = 0 ≥ 0 → feasible.

| i | balance | tank | tank < 0? | start |
|---|---|---|---|---|
| 0 | −2 | −2 | ✓ reset | 1 |
| 1 | −2 | −2 | ✓ reset | 2 |
| 2 | −2 | −2 | ✓ reset | 3 |
| 3 | +3 | 3 | ✗ | 3 |
| 4 | +3 | 6 | ✗ | 3 |

Answer: **3** ✓ (sanity check: from 3 → tank 3 after leg to 4, 6 after leg to 0, 4 after leg to 1, 2 after leg to 2, 0 arriving back at 3 — never negative ✓)

**Complexity:** O(n) time — single pass; O(1) space — three accumulators.

**Edge cases:**
- Total gas < total cost → return −1 regardless of per-station pattern.
- Single station with `gas[0] >= cost[0]` → 0; otherwise −1.
- The answer can be the last index — `start = i + 1` may end at `n − 1` but never exceeds it when the total check passes.
- All balances zero → station 0 works.

---

## The General Approach: How To Solve Any Greedy Problem

1. **Restate the objective as a sequence of choices** — what decision is made at each step (keep/skip this interval, jump/don't jump, reset/continue)?
2. **Propose a local rule** — usually "sort by X, then scan": by end time for selection, by start time for merging, by ratio or deadline for scheduling variants.
3. **Attack it with small counterexamples for two minutes** — 3–5 element inputs with ties, nesting, and extremes. If a counterexample survives, pivot to [Dynamic Programming](14-dynamic-programming.md) and say so explicitly.
4. **Sketch the exchange argument** — "any optimal solution can be rewritten to start with my greedy choice without getting worse." One or two sentences is enough in an interview.
5. **Reduce state to the minimum** — great greedy solutions carry one or two variables (`furthest`, `lastEnd`, `tank`), not arrays. If you're tempted to store per-index results, you may actually be doing DP.
6. **Handle ties and boundaries deliberately** — `>=` vs `>` at touching endpoints, end-events before start-events in sweeps, loop bounds that exclude the final index.
7. **Dry-run the given example plus one adversarial input** before declaring victory — greedy bugs are overwhelmingly off-by-one and tie-break bugs, not logic bugs.

## Common Mistakes and Pitfalls

1. **Sorting by start time for selection problems.** "Max non-overlapping intervals" sorted by start fails on `[[1,100],[2,3],[4,5]]` — you'd keep the giant interval first. Selection sorts by **end**.
2. **Assuming greedy works because it worked on the sample input.** The provided example is friendly by design; coin change with `[1,3,4]` → 6 is the canonical trap. Always hunt for a counterexample before committing.
3. **Getting the sweep-line tie-break backwards.** Processing `+1` before `−1` at equal timestamps makes back-to-back meetings `[1,5],[5,9]` demand two rooms. End-events first (for half-open intervals).
4. **Forgetting JavaScript's default string sort.** `[[10,12],[2,3]].sort()` orders `10` before `2`. Always pass a numeric comparator.
5. **Confusing "touching" with "overlapping."** `[1,2]` and `[2,3]` don't overlap in most problem statements — using `>` where `>=` is needed silently removes valid intervals.
6. **Off-by-one in Jump Game II's loop bound.** Iterating through the last index can increment `jumps` after you've already arrived. Loop to `n − 2`.
7. **Skipping the total-feasibility check in Gas Station.** The reset-point scan alone returns a candidate even when no circuit is possible — the `totalBalance >= 0` guard is what makes it correct.
8. **Mutating the input without mentioning it.** In-place sorts destroy caller data; in an interview, say "I'll sort in place — tell me if the input must be preserved."

## Rapid-Fire Interview Q&A

**Q: When is a greedy algorithm provably correct?**
When the problem has the greedy-choice property (some optimal solution contains the local choice) and optimal substructure (the remainder is a smaller instance of the same problem). The standard proof is an exchange argument.

**Q: Why sort intervals by end time for activity selection?**
The earliest-ending interval leaves the maximum remaining room — swapping it into any optimal solution never shrinks the solution, so committing to it is always safe.

**Q: Greedy or DP for coin change?**
DP for arbitrary denominations — greedy fails on inputs like coins `[1,3,4]`, amount 6 (greedy: 3 coins, optimal: 2). Greedy happens to work for canonical systems like US coins, but you can't assume it.

**Q: What's the sweep-line tie-break rule and why?**
At equal timestamps, process end events (−1) before start events (+1), so an interval ending exactly when another starts doesn't inflate the concurrent count — matching half-open `[start, end)` semantics.

**Q: Why is Jump Game II described as "BFS-like"?**
Each jump count defines a layer — a contiguous window of reachable indices. The greedy tracks only each layer's right edge and the furthest reach of the next layer, which is exactly BFS by level without materializing a queue.

**Q: How do you quickly test whether a greedy idea is wrong?**
Build 3–5 element counterexamples that stress ties, nesting, and extreme values. If the local rule survives a couple of adversarial inputs *and* you can sketch an exchange argument, proceed; otherwise fall back to DP.

**Q: Meeting Rooms II — sweep-line or heap?**
Both are O(n log n). Sweep-line is less code and generalizes to skyline-type problems; the min-heap of end times is better when you must assign *specific* rooms to meetings.

**Q: Is interval scheduling greedy or DP?**
Unweighted (maximize count) — greedy by end time. **Weighted** interval scheduling breaks greedy and needs DP with binary search over compatible predecessors.

## Senior-Level Interview Scenarios

### S1. "Design the conflict check for a booking system with millions of events and constant updates."

The chapter's sort-then-scan solutions are **offline**: they re-sort everything per run. For online bookings, keep events in a **balanced ordered structure** (a sorted set or tree keyed by start). If bookings must be disjoint, a new request can only collide with its immediate predecessor and successor, so each check is a neighbour lookup plus an insert, both logarithmic. If overlaps are allowed and you need "everything overlapping this window", an **interval tree** (a BST augmented with the maximum end in each subtree) answers that. A sweep line stays the right tool for batch analytics such as peak concurrency. A plain sorted array has cheap lookups but costly mid-array inserts, and JavaScript has no built-in balanced tree. Partition by resource or tenant so each structure stays small. Verify with a differential test against a naive scan of all events, with touching endpoints and duplicates as explicit cases, and store instants in UTC so DST can't create phantom overlaps.

### S2. "Your greedy scheduler passed every sample and review. How do you find out whether it's actually correct?"

Passing samples proves nothing, because samples are friendly. Two moves: **try to prove it** with an exchange argument, and **try to break it** mechanically. For breaking, write a brute force that enumerates every subset of a small input (up to about a dozen intervals), then fuzz with small coordinate ranges so ties, nesting and touching endpoints occur constantly, and compare the greedy's result with the brute force's. On mismatch, shrink to the smallest failing input. Check validity (output is feasible) separately from optimality (it's the best). The classic catch is "pick the shortest interval first": on `[1,6]`, `[5,8]`, `[7,12]` it picks `[5,8]`, which blocks both others, so it keeps 1 where the optimum is 2. A failing case like that is also the signal to switch to [DP](14-dynamic-programming.md).

### S3. "Max-count scheduling is starving long or low-priority requests. Is that a bug?"

It's an **objective mismatch**, not a coding bug. Sorting by end time provably maximizes the *number* of accepted intervals, and that objective inherently favours short ones, so long requests lose systematically. Fairness or value isn't part of that objective. If requests carry weights, the problem becomes weighted interval scheduling, where greedy-by-end no longer works and you need DP. If the goal is fairness (per-tenant quotas, ageing of rejected requests), say so explicitly: those are different problems, and the exchange argument for the unweighted case no longer covers them. Pick the objective with the product owner first, then choose the algorithm. Verify with metrics per class of request (acceptance rate by duration or tenant), not just the total count.

### S4. "Capacity planning: how many rooms or servers does a year of bookings need, and what if bookings arrive live?"

Offline, a sweep line over sorted start/end events gives peak concurrency in O(n log n), dominated by the sort. If timestamps fall on a coarse grid (say minute slots), a difference array over slots avoids the comparison sort. Online, a min-heap of end times works when bookings arrive in start order, because the earliest-ending room is the only candidate to reuse. Out-of-order arrivals break that assumption and need the ordered structure from S1 or periodic batch recomputation. Assigning *specific* rooms (rather than just counting) also pushes you toward the heap. Pitfalls are the same as in the chapter: end-before-start at equal timestamps, half-open semantics, and agreeing on whether a cleaning buffer extends each interval. Verify by replaying historical data and comparing against a brute-force per-minute count.

## Key Terms Glossary

- **Greedy algorithm** — builds a solution by repeatedly making the locally optimal choice, never revisiting past decisions.
- **Greedy-choice property** — the guarantee that some globally optimal solution contains the locally optimal first choice.
- **Optimal substructure** — an optimal solution is composed of optimal solutions to its subproblems; shared by greedy and DP.
- **Exchange argument** — a correctness proof that swaps the greedy choice into an assumed optimal solution without making it worse.
- **Activity selection** — the canonical greedy problem: maximize the count of mutually non-overlapping intervals by sorting on end time.
- **Sweep-line** — processing sorted events (+1 at starts, −1 at ends) with a running counter to answer "how many active at once" questions.
- **Reset-point greedy** — discarding an entire failed prefix at once (Gas Station) because no element inside it can start a valid solution.
- **Weighted interval scheduling** — the DP variant of activity selection where intervals carry values and greedy-by-end fails.

## Related Topics

- [Dynamic Programming — Coin Change](14-dynamic-programming.md#problem-3-coin-change) — the canonical case where a greedy rule fails and DP takes over.
- [Arrays and Strings — Merge Intervals](02-arrays-and-strings.md#problem-3-merge-intervals) — the plain start-sorted merge that this chapter's insert and sweep problems build on.
- [Heaps and Priority Queues](11-heaps-and-priority-queues.md#heapify-heap-sort-and-when-a-heap-beats-sorting) — the min-heap alternative for room-assignment and online scheduling.
- [Sorting and Searching — Classic Binary Search](06-sorting-and-searching.md#problem-1-classic-binary-search) — the binary search used to find compatible predecessors in weighted interval scheduling.
- [Tries and Advanced Structures — Range Sum Query (Mutable)](16-tries-and-advanced-structures.md#problem-3-range-sum-query--mutable) — another tree-based structure for dynamic range queries when data changes.
- [Interview Problem-Solving Patterns](17-problem-solving-patterns.md) — where greedy fits among the other pattern families.

## Further Reading

- [Greedy algorithm — Wikipedia](https://en.wikipedia.org/wiki/Greedy_algorithm)
- [Activity selection problem — Wikipedia](https://en.wikipedia.org/wiki/Activity_selection_problem)
- [Interval scheduling — Wikipedia](https://en.wikipedia.org/wiki/Interval_scheduling)
- [Sweep line algorithm — Wikipedia](https://en.wikipedia.org/wiki/Sweep_line_algorithm)
- [Exchange argument (matroid theory background) — Wikipedia](https://en.wikipedia.org/wiki/Matroid)
- [Array.prototype.sort() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Math.max() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)
