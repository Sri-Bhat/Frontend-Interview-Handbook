# Complexity Analysis

> Complexity analysis is the vocabulary of every technical interview — before you write a single line of code, the interviewer wants to hear "brute force is O(n²), but with a hash map we can do O(n)". This chapter covers Big O notation precisely, how to derive complexity from loops and recursion, amortized analysis, and the complexity of JavaScript's built-in operations. Master it here once, because every other chapter — from [Arrays and Strings](02-arrays-and-strings.md) to [Dynamic Programming](14-dynamic-programming.md) — states its results in this language.

## Table of Contents

1. [Quick Summary — Complexity Analysis](#quick-summary--complexity-analysis)
2. [Big O, Big Omega, Big Theta](#big-o-big-omega-big-theta)
3. [The Growth-Rate Ladder](#the-growth-rate-ladder)
4. [Time vs Space Complexity](#time-vs-space-complexity)
5. [Analyzing Loops and Recursion](#analyzing-loops-and-recursion)
6. [Worked Example 1: Nested Loop with a Shrinking Inner Loop](#worked-example-1-nested-loop-with-a-shrinking-inner-loop)
7. [Worked Example 2: A Halving Loop](#worked-example-2-a-halving-loop)
8. [Amortized Analysis](#amortized-analysis)
9. [Complexity of Common JavaScript Operations](#complexity-of-common-javascript-operations)
10. [Reading the Constraints](#reading-the-constraints)
11. [Classic Algorithm Complexity Reference](#classic-algorithm-complexity-reference)
12. [The General Approach: How To Analyze Any Piece of Code](#the-general-approach-how-to-analyze-any-piece-of-code)
13. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
14. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
15. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
16. [Key Terms Glossary](#key-terms-glossary)
17. [Related Topics](#related-topics)
18. [Further Reading](#further-reading)

---

## Quick Summary — Complexity Analysis

| Signal in the code | Likely complexity | Why |
|---|---|---|
| Single pass over the input | O(n) | One unit of work per element |
| Nested loops over the same input | O(n²) | n work for each of n elements |
| Loop variable halves (or doubles) each step | O(log n) | Only log₂ n halvings until 1 |
| Sort, then do something linear | O(n log n) | Sorting dominates |
| Recursion that branches twice per level, n levels | O(2ⁿ) | The recursion tree doubles each level |
| Try every ordering of n items | O(n!) | Permutations explode factorially |
| Hash map lookups inside a single loop | O(n) average | Map/Set operations are O(1) average |

The one-sentence version: **Big O describes how running time or memory grows as the input grows, ignoring constants and lower-order terms — and your job in an interview is to name it, justify it, and know whether it fits the constraints.**

---

## Big O, Big Omega, Big Theta

Three related notations describe growth rates — interviews use one of them loosely, but you should know what each actually means:

- **Big O (upper bound)** — f(n) = O(g(n)) means f grows **no faster** than g, up to a constant factor, for large n. Binary search is O(log n), but it is *also* O(n) and O(n²) — technically any upper bound qualifies.
- **Big Omega (lower bound)** — f(n) = Ω(g(n)) means f grows **at least as fast** as g. Comparison-based sorting is Ω(n log n) in the worst case — no comparison sort can beat that.
- **Big Theta (tight bound)** — f(n) = Θ(g(n)) means f is bounded **above and below** by g: it is both O(g) and Ω(g).

**In interviews, "Big O" almost always means Big Theta** — when someone says "this is O(n log n)", they mean the tight bound, not merely "an upper bound". Follow that convention, but if an interviewer probes the formal definitions, give the three-way distinction above.

Two simplification rules govern everything:

1. **Drop constants** — O(3n) is O(n); O(n/2) is O(n). Constants matter in practice but not in asymptotic notation.
2. **Drop lower-order terms** — O(n² + n + log n) is O(n²). For large n, the dominant term swamps everything else.

When there are multiple inputs, **keep them separate**: iterating over an n-element array for each of m queries is O(n · m), not "O(n²)". Never collapse distinct variables.

---

## The Growth-Rate Ladder

Concrete numbers make the ladder visceral. Each cell is the approximate number of basic operations:

| Complexity | n = 10 | n = 1,000 | n = 10⁶ | Typical example |
|---|---|---|---|---|
| O(1) | 1 | 1 | 1 | Hash map lookup, array index |
| O(log n) | ~3 | ~10 | ~20 | Binary search |
| O(n) | 10 | 1,000 | 10⁶ | Single scan, Kadane's |
| O(n log n) | ~33 | ~10,000 | ~2 × 10⁷ | Merge sort, sort-then-sweep |
| O(n²) | 100 | 10⁶ | 10¹² — too slow | Nested loops, bubble sort |
| O(2ⁿ) | 1,024 | ~10³⁰¹ — impossible | impossible | Naive subsets, naive Fibonacci |
| O(n!) | ~3.6 × 10⁶ | impossible | impossible | Brute-force permutations |

Notice the cliffs: at n = 10⁶, O(n log n) is comfortably fast while O(n²) needs a trillion operations — hours of compute (10¹² ÷ 10⁸ ops/sec ≈ 10⁴ seconds). And O(2ⁿ) stops being feasible around n ≈ 25, O(n!) around n ≈ 11. **The ladder tells you which algorithms are even on the table before you start designing.**

---

## Time vs Space Complexity

**Time complexity** counts basic operations; **space complexity** counts memory. Three conventions trip people up:

1. **Does the output count?** By convention, **required output space usually does not count** against you. If the problem asks you to return all 2ⁿ subsets of an n-element set (n·2ⁿ⁻¹ elements in total), the output is inherently exponential — what interviewers care about is **auxiliary space**: the *extra* memory beyond input and output. Say "O(n) auxiliary space" to be precise.
2. **Recursion stack counts.** A recursive DFS that goes n levels deep uses O(n) space even if it allocates nothing — each stack frame is memory. Reversing a linked list recursively is O(n) space; iteratively it's O(1). See [Linked Lists](07-linked-lists.md).
3. **In-place does not mean zero space.** "In-place" typically means O(1) or O(log n) auxiliary space (quicksort's recursion stack is O(log n) on average and still called in-place).

**Time–space trade-offs are the heart of interviewing.** Two Sum goes from O(n²) time / O(1) space to O(n) time / O(n) space by adding a hash map — see [Hashing](03-hashing.md). Being able to articulate *why you're spending memory to buy time* is exactly what senior interviews reward.

---

## Analyzing Loops and Recursion

### Simple and nested loops

- A loop running n times doing O(1) work per iteration → **O(n)**.
- Two independent sequential loops → O(n) + O(n) = **O(n)** (sum, take the max).
- A loop nested inside another, both over n → **O(n²)** (multiply nested work).
- Nested loops over *different* inputs of sizes n and m → **O(n · m)**.

### Halving loops

A loop whose variable is halved (or doubled) each iteration runs **O(log n)** times — ask "how many times can I halve n before reaching 1?" The answer is log₂ n. Binary search, and heights of balanced trees and heaps, all come from this.

### Recursion — draw the tree

For recursion, sketch the **recursion tree**: each node is one call, annotated with its own (non-recursive) work. Total time = sum over all nodes.

- **Fibonacci, naive:** `fib(n)` calls `fib(n-1)` and `fib(n-2)` — the tree branches ×2 per level with depth ≈ n → **O(2ⁿ)** time (a valid upper bound; the tight bound is Θ(φⁿ) ≈ 1.618ⁿ, since the two branches are not the same size — interviews accept "exponential, ~2ⁿ"), O(n) space (deepest stack path).
- **Merge sort:** T(n) = 2T(n/2) + O(n). The tree has log n levels and **each level does O(n) total work** (the merge work at a level sums to n regardless of how many pieces it is split across) → **O(n log n)**.
- **Binary search:** T(n) = T(n/2) + O(1). One branch, log n levels, O(1) each → **O(log n)**.

That's the informal **Master theorem intuition** — compare work *per level* across the tree:

| Recurrence | Levels | Work per level | Total |
|---|---|---|---|
| T(n) = 2T(n/2) + O(n) | log n | O(n) everywhere | O(n log n) — merge sort |
| T(n) = T(n/2) + O(1) | log n | O(1) | O(log n) — binary search |
| T(n) = 2T(n/2) + O(1) | log n | doubles downward, leaves dominate | O(n) — tree traversal |
| T(n) = T(n−1) + O(n) | n | shrinks linearly | O(n²) — worst-case quicksort |

You rarely need the formal theorem in an interview — "log n levels times O(n) per level" is a complete justification.

---

## Worked Example 1: Nested Loop with a Shrinking Inner Loop

A common trap: the inner loop shrinks, so people guess "less than O(n²), maybe O(n log n)?" Derive it instead.

```js
// Counts pairs (i, j) with i < j whose values sum to zero.
function countZeroSumPairs(nums) {
  let count = 0;
  for (let i = 0; i < nums.length; i++) {
    for (let j = i + 1; j < nums.length; j++) {
      if (nums[i] + nums[j] === 0) count++;
    }
  }
  return count;
}
```

**Derivation:** for `i = 0` the inner loop runs n−1 times; for `i = 1`, n−2 times; … down to 0. Total inner iterations:

```text
(n−1) + (n−2) + … + 1 + 0 = n(n−1)/2 ≈ n²/2
```

Drop the constant ½ and the −n term → **O(n²)**. Sanity check with n = 5: 4 + 3 + 2 + 1 = 10 = 5·4/2 ✓. A shrinking inner loop whose length decreases *linearly* still averages n/2 iterations — that halves the constant, not the exponent. Space is **O(1)** — one counter.

---

## Worked Example 2: A Halving Loop

```js
// How many times can n be halved before reaching 1?
function countHalvings(n) {
  let steps = 0;
  while (n > 1) {
    n = Math.floor(n / 2);
    steps++;
  }
  return steps;
}
```

**Derivation:** after k iterations the value is n/2ᵏ. The loop stops when n/2ᵏ ≤ 1, i.e. k ≥ log₂ n → **O(log n)** time, O(1) space.

Trace with n = 16: 16 → 8 (step 1) → 4 (step 2) → 2 (step 3) → 1 (step 4). Four steps, and log₂ 16 = 4 ✓. This is exactly the shape of binary search — see [Sorting and Searching](06-sorting-and-searching.md) — and of heap sift operations — see [Heaps](11-heaps-and-priority-queues.md).

---

## Amortized Analysis

Some operations are occasionally expensive but cheap **on average over a sequence** — that average is the **amortized cost**.

- **Dynamic array push.** JavaScript arrays grow by reallocating to a larger buffer when full — growing capacity by a constant factor (doubling in the textbook model; V8 uses roughly 1.5×). A single push that triggers a resize copies all n elements: O(n). But geometric growth means each resize is paid for by the many cheap pushes since the previous one (with doubling, a resize at size n follows n/2 cheap pushes) — total cost of n pushes is O(n), so **push is amortized O(1)**.
- **Hash table resize.** `Map` and `Set` similarly rehash all entries when the load factor is exceeded — individual `set` can be O(n), but **amortized O(1)**.
- **Monotonic stack.** In "next greater element"-style algorithms, one loop iteration may pop many elements — but each element is pushed once and popped at most once across the *whole* run, so total work is O(n) and each iteration is **amortized O(1)**. See [Stacks and Queues](08-stacks-and-queues.md).

**Interview phrasing:** "worst case for a single push is O(n) during a resize, but amortized over any sequence of pushes it's O(1)." Distinguish amortized (guaranteed average over a sequence) from *average case* (probabilistic over inputs) — hash lookups are average-case O(1); dynamic-array push is amortized O(1).

---

## Complexity of Common JavaScript Operations

| Operation | Complexity | Notes |
|---|---|---|
| `arr[i]` (index access) | O(1) | Direct access |
| `arr.push(x)` / `arr.pop()` | O(1) amortized | Operates at the end |
| `arr.shift()` / `arr.unshift(x)` | O(n) | Every element re-indexed — **avoid in loops** (measured in Node 24: draining a 100k-element array with `shift()` took ~0.6 s, and a 400k-element one ~10 s — quadratic growth) |
| `arr.splice(i, k)` | O(n) | Shifts everything after index i |
| `arr.indexOf(x)` / `arr.includes(x)` | O(n) | Linear scan — use a `Set` for repeated membership tests |
| `arr.slice(a, b)` | O(b − a) | Copies the subrange |
| `arr.concat(other)` / spread `[...arr]` | O(n + m) | Full copy |
| `arr.sort(cmp)` | O(n log n) | Stable since ES2019 |
| `map.get/set/has`, `set.add/has/delete` | O(1) average, O(n) worst | Hash-based; worst case under pathological collisions |
| `str + str2` (concat) | O(n + m) | Strings are immutable — in the interview cost model, repeated concat in a loop is O(n²); collect parts and `join`. (V8 often hides this with rope strings, so a plain `+=` loop can measure linear — state the safe model, don't rely on the optimization.) |
| `str.slice(a, b)` | O(b − a) typically | Engine-dependent; treat as linear in the slice length |

Two habits that silently wreck complexity: using `shift()` as a queue dequeue (makes BFS O(n²) — use an index pointer or a deque, see [Graphs](12-graphs.md)), and using `includes()` inside a loop instead of a `Set` (turns O(n) into O(n²)).

---

## Reading the Constraints

Constraints are the problem whispering its intended complexity. With the rule of thumb of **~10⁸ simple operations per second** in a modern JS engine:

| Max input size n | Target complexity | What that implies |
|---|---|---|
| n ≤ ~20 | O(2ⁿ) or O(n · 2ⁿ) | Backtracking / bitmask enumeration is intended — see [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| n ≤ ~10 | O(n!) may pass | Full permutation search |
| n ≤ ~500 | O(n³) | Often DP on intervals/matrices |
| n ≤ ~5,000 | O(n²) | Nested loops, quadratic DP are fine |
| n ≤ ~10⁵–10⁶ | O(n log n) or O(n) | Sorting, heaps, two pointers, sliding window, hashing |
| n ≥ ~10⁷ | O(n) or O(log n) | Only linear scans or math/binary search survive |

Use this both ways: it tells you what **will pass**, and it tells you when to **stop optimizing** — if n ≤ 1,000, don't burn interview minutes replacing a clean O(n²) with a fiddly O(n log n).

---

## Classic Algorithm Complexity Reference

| Algorithm | Time | Space | Chapter |
|---|---|---|---|
| Binary search | O(log n) | O(1) | [Sorting and Searching](06-sorting-and-searching.md) |
| Merge sort | O(n log n) | O(n) | [Sorting and Searching](06-sorting-and-searching.md) |
| Quicksort | O(n log n) avg, O(n²) worst | O(log n) avg | [Sorting and Searching](06-sorting-and-searching.md) |
| Heap sort | O(n log n) | O(1) | [Heaps](11-heaps-and-priority-queues.md) |
| Build a heap from an array | **O(n)** — not O(n log n) | O(1) | [Heaps](11-heaps-and-priority-queues.md) |
| Heap push / pop | O(log n) | O(1) | [Heaps](11-heaps-and-priority-queues.md) |
| BFS / DFS on a graph | O(V + E) | O(V) | [Graphs](12-graphs.md) |
| Dijkstra (binary heap) | O((V + E) log V) | O(V) | [Graphs](12-graphs.md) |
| Union-Find (path compression + rank) | ~O(α(n)) ≈ O(1) per op | O(n) | [Graphs](12-graphs.md) |
| Binary search tree ops (balanced) | O(log n) | — | [Trees and BSTs](10-trees-and-binary-search-trees.md) |
| Trie insert/lookup (word length L) | O(L) | O(total chars) | [Tries](16-tries-and-advanced-structures.md) |

---

## The General Approach: How To Analyze Any Piece of Code

1. **Identify the input size variables** — n, m, matrix dimensions, string lengths. Keep multiple variables separate.
2. **Find the dominant structure** — the deepest loop nest or the recursion. Everything else is lower-order.
3. **Count iterations × work per iteration.** For shrinking loops, write the sum and simplify (arithmetic series → n², halving → log n).
4. **For recursion, draw the tree** — branching factor, depth, and work per node; multiply levels by per-level work.
5. **Check hidden costs** — library calls (`sort` is O(n log n), `includes` is O(n), `shift` is O(n), string concat copies), and recursion stack space.
6. **State time AND space**, noting amortized or average-case where relevant, and whether output space is excluded.
7. **Compare against the constraints** — does the complexity fit the input bounds at ~10⁸ ops/sec? If not, go back to step 2.

---

## Common Mistakes and Pitfalls

1. **Assuming a shrinking inner loop beats O(n²)** — a linearly shrinking inner loop is n²/2 iterations, still O(n²).
2. **Collapsing distinct variables** — O(n · m) is not O(n²) unless n and m are genuinely the same size.
3. **Forgetting hidden linear operations** — `includes`, `indexOf`, `shift`, `splice`, spread copies, and string concatenation inside a loop each silently add a factor of n.
4. **Ignoring recursion stack space** — "O(1) space" recursive solutions usually aren't; the call stack is O(depth).
5. **Confusing amortized, average, and worst case** — push is *amortized* O(1); hash lookup is *average* O(1) with an O(n) worst case; quicksort is average O(n log n) with an O(n²) worst case. Name the right one.
6. **Saying heapify is O(n log n)** — building a heap bottom-up from an array is O(n); only n sequential pushes cost O(n log n).
7. **Counting output space against the algorithm** — generating all subsets *must* produce O(n · 2ⁿ) output; quote auxiliary space separately.
8. **Over-optimizing against the constraints** — if n ≤ 1,000, an O(n²) solution is a perfectly good final answer; say so and move on.

---

## Rapid-Fire Interview Q&A

**Q: What's the difference between Big O and Big Theta?**
Big O is an upper bound, Big Theta a tight (upper and lower) bound. Interviews use "Big O" colloquially to mean the tight bound.

**Q: Why is `Array.prototype.push` O(1) if resizing copies the whole array?**
Capacity grows geometrically on resize (doubling in the textbook model), so an O(n) copy happens only after ~n cheap pushes — amortized over any sequence, each push is O(1).

**Q: Is O(2n + 10) different from O(n)?**
No — constants and additive terms are dropped. Both are O(n).

**Q: What's the space complexity of a recursive function with no allocations?**
O(d) where d is the maximum recursion depth — each active call holds a stack frame.

**Q: Why is Map lookup "average" O(1) and not just O(1)?**
Hashing distributes keys across buckets; with pathological collisions every key lands in one bucket and lookup degrades toward O(n). In practice it's O(1).

**Q: What complexity should I aim for if n ≤ 10⁵?**
O(n log n) or better — O(n²) is 10¹⁰ operations, far beyond the ~10⁸ ops/sec budget.

**Q: Two sequential O(n) loops — O(n) or O(2n)?**
O(n). Sequential work adds; you keep the maximum term and drop the constant.

**Q: What's the complexity of nested loops over two different arrays?**
O(n · m) — never merge independent size variables.

---

## Senior-Level Interview Scenarios

### S1. "This O(n log n) job passed every test, but in production it is slow and its latency is spiky. What do you check?"
Big O drops constants, memory behaviour and allocation cost, so it only predicts the *shape* of growth. First **measure**: run the code at n, 2n, 4n on realistic data. A linear algorithm roughly doubles per step, a quadratic one roughly quadruples; a ratio worse than expected exposes a hidden cost (a `shift()`, an `includes()` inside a loop, a spread inside `reduce`). Then profile for allocation and garbage-collection pressure. For spikes, remember that **amortized O(1) is not worst-case O(1)**: the single push that triggers a resize or rehash is O(n), which matters for latency-sensitive paths even though the average is fine. Report percentiles, not just the mean.

### S2. "You can have O(n log n) time with O(1) extra space, or O(n) time with O(n) extra space. Which do you ship?"
There is no universal winner; ask for constraints first. How large can n get? Is memory capped (a mobile device, a worker with a heap limit)? May the input be mutated or reordered? Does the caller need the original order back? Sorting in place is cheap on memory but destroys order; a hash structure preserves order but carries real per-entry overhead beyond a plain array slot. For small n the asymptotically "worse" option is often simpler and just as fast, which is why [Reading the Constraints](#reading-the-constraints) says to stop optimizing once the limits are comfortable. In an interview, present both, state the trade-off, pick one against the stated constraints, and mention what would flip the decision.

### S3. "Analyze this recursive tree function. A teammate says it is O(n) because it visits each node once."
Check what each visit costs, not just how many visits happen. If every call does `[...path, node.val]` or `path.slice()`, each visit copies O(depth) data, so the total is O(n · depth), which is O(n²) on a skewed tree. Comparing or hashing strings adds the string length as a second variable (O(n · L)); say so rather than merging variables. Also report **space**: recursion uses O(depth) call-stack frames, so a degenerate (list-shaped) input can overflow the stack in production even though the time bound looks fine. The fixes are to pass an index or mutate a shared array with backtracking, and to convert to an explicit stack when depth is unbounded. Verify with a skewed input, not only balanced ones.

### S4. "Your service uses quicksort-style partitioning and hash tables on user-supplied data. Is average-case complexity enough?"
Not when an attacker controls the input. Average-case bounds assume inputs that are not adversarial; crafted inputs can force worst-case behaviour (colliding hash keys, bad pivots, regexes with catastrophic backtracking), turning cheap requests into CPU-burning ones, an *algorithmic complexity attack*. Mitigations: cap input size and key counts, enforce timeouts, pick algorithms with guaranteed worst-case bounds (merge sort or heap sort rather than naive quicksort), randomize pivots, and validate or bound untrusted keys. Don't assume your runtime protects you; check what it documents. To test, build the worst-case input deliberately and assert the running time stays within budget.

---

## Key Terms Glossary

- **Big O** — asymptotic upper bound on growth rate; colloquially, the tight bound.
- **Big Omega (Ω)** — asymptotic lower bound.
- **Big Theta (Θ)** — tight bound: both O and Ω.
- **Auxiliary space** — extra memory beyond input and required output.
- **Amortized complexity** — guaranteed average cost per operation over a worst-case *sequence* of operations.
- **Average-case complexity** — expected cost over a distribution of inputs (probabilistic, unlike amortized).
- **Recursion tree** — diagram of recursive calls used to sum total work level by level.
- **In-place** — using O(1) (or sometimes O(log n)) auxiliary space.
- **Recurrence relation** — equation like T(n) = 2T(n/2) + O(n) describing a recursive algorithm's cost.

---

## Related Topics

- [JavaScript's Array.prototype.sort](06-sorting-and-searching.md#javascripts-arrayprototypesort) — the O(n log n) sort whose cost model you apply most often.
- [Queues and Deques in JavaScript](08-stacks-and-queues.md#queues-and-deques-in-javascript) — the fix for the O(n) `shift()` trap flagged above.
- [Complexity of Backtracking](09-recursion-and-backtracking.md#complexity-of-backtracking) — applies recurrence-style analysis to exponential search trees.
- [Heapify, Heap Sort, and When a Heap Beats Sorting](11-heaps-and-priority-queues.md#heapify-heap-sort-and-when-a-heap-beats-sorting) — a classic case where the tighter bound is not the obvious one.
- [Memoization vs Tabulation](14-dynamic-programming.md#the-two-ingredients-and-memoization-vs-tabulation) — trading space for time to collapse an exponential recurrence.
- [Constraints → Complexity Table](17-problem-solving-patterns.md#constraints--complexity-table) — the same constraint-to-target mapping, used across all patterns.
- [HashMap in JavaScript: Object vs Map vs Set](03-hashing.md#hashmap-in-javascript-object-vs-map-vs-set) — where the average-case O(1) lookups come from.

---

## Further Reading

- [Big O notation — Wikipedia](https://en.wikipedia.org/wiki/Big_O_notation)
- [Master theorem (analysis of algorithms) — Wikipedia](https://en.wikipedia.org/wiki/Master_theorem_(analysis_of_algorithms))
- [Amortized analysis — Wikipedia](https://en.wikipedia.org/wiki/Amortized_analysis)
- [Analysis of algorithms — Wikipedia](https://en.wikipedia.org/wiki/Analysis_of_algorithms)
- [Array.prototype.sort() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Map — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
