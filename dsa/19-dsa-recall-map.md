# DSA — Master Mental Model & Last-Minute Recall Map

> Read this the night before / an hour before the interview. It ties chapters [01](01-complexity-analysis.md)–[18](18-frontend-coding-utilities.md) into one picture. It is **not** a substitute for reading them — each section points to the chapter that holds the full explanation, code and traces.

## How to Use This Page

1. Skim the **one-page mental model** (§1) and the **pattern decision map** (§2).
2. Drill the **complexity cheat tables** (§3) until you can recite them.
3. Run the **rapid-fire recall** (§5) out loud, then rehearse the **"say this" answers** (§6).
4. Check the **red flags** (§7) against your own habits.

---

## 1. The One-Page Mental Model

```mermaid
flowchart TD
  P["Problem statement"] --> C["Read constraints<br/>n decides the target complexity"]
  C --> B["State brute force aloud<br/>+ its complexity"]
  B --> BN["Name the bottleneck"]
  BN --> R1["Repeated search → hash / sort + binary search"]
  BN --> R2["Recomputed window → sliding window / prefix sums"]
  BN --> R3["Recomputed subproblem → memoize / DP"]
  BN --> R4["Repeated min/max → heap / monotonic stack or deque"]
  BN --> R5["Exploring all choices → backtracking + pruning"]
  R1 & R2 & R3 & R4 & R5 --> O["Code cleanly → trace one example<br/>→ state complexity → edge cases"]
```

**Five sentences to remember**
1. **Constraints pick the algorithm:** n ≤ ~20 → exponential; ≤ ~5,000 → O(n²); ≥ 10⁵ → O(n log n) or O(n) ([01](01-complexity-analysis.md)).
2. **Always say the brute force first**, then name what is being recomputed — the fix follows from the name ([17](17-problem-solving-patterns.md)).
3. **Almost every optimization is "trade memory for time"**: hash map, prefix sums, memo table, monotonic stack.
4. **JavaScript has no built-in heap, sorted map, or deque** — be ready to hand-roll a `MinHeap` ([11](11-heaps-and-priority-queues.md)); never `shift()` in a loop ([08](08-stacks-and-queues.md)).
5. **Trace your code on the example before declaring it done** — and name the edge cases (empty, single, duplicates, negatives).

---

## 2. Pattern Decision Map

```mermaid
flowchart LR
  S{"What does the problem look like?"}
  S --> A["Pair/complement to a target"] --> A1["Unsorted → Hash (03)<br/>Sorted → Two Pointers (04)"]
  S --> B["Longest/shortest contiguous subarray or substring"] --> B1["Sliding Window (05)<br/>negatives present → prefix sums + map (02)"]
  S --> C["Sorted input / monotonic yes-no answer"] --> C1["Binary search / search on answer (06)"]
  S --> D["Next greater/smaller, nesting, undo"] --> D1["Monotonic stack / stack (08)"]
  S --> E["All combinations / permutations / configurations"] --> E1["Backtracking (09)"]
  S --> F["Top / Kth largest, streams, merge K"] --> F1["Heap (11)"]
  S --> G["Hierarchy, traversal, BST property"] --> G1["Trees (10)"]
  S --> H["Connectivity, shortest path, dependencies"] --> H1["Graphs: BFS / DFS / topo / DSU / Dijkstra (12)"]
  S --> I["Count ways / min cost / feasible?"] --> I1["Dynamic Programming (14)"]
  S --> J["Locally best choice is provably safe, intervals"] --> J1["Greedy / sweep line (13)"]
  S --> K["Bits, parity, primes, powers"] --> K1["Bit manipulation & math (15)"]
  S --> L["Prefix lookup, range query with updates"] --> L1["Trie / Fenwick / Segment tree (16)"]
```

**Greedy vs DP:** if you can *prove* the local choice never needs reconsidering (exchange argument), greedy; if a counter-example like coin change `[1,3,4]` → 6 breaks it, DP ([13](13-greedy-and-intervals.md) → [14](14-dynamic-programming.md)).

---

## 3. Complexity Cheat Tables

### Growth ladder (n = 10⁶)

| Class | Example | Verdict |
|---|---|---|
| O(1) / O(log n) | hash lookup, binary search | trivial |
| O(n) | single pass | ~10⁶ ops — fine |
| O(n log n) | sort, heap-based top-k | ~2×10⁷ — fine |
| O(n²) | nested loops | ~10¹² — too slow |
| O(2ⁿ) / O(n!) | subsets / permutations | only for n ≤ ~20 / ~10 |

### Operation costs in JavaScript

| Operation | Cost |
|---|---|
| `arr[i]`, `push`, `pop` | O(1) |
| `shift`, `unshift`, `splice`, `indexOf`, `includes` | O(n) — measured: draining 10⁵ items with `shift()` took ~0.6 s |
| `Map`/`Set` `get`/`set`/`has` | O(1) average |
| `Array.prototype.sort` | O(n log n), stable (ES2019+), **default order is lexicographic** |
| String `+=` in a loop | can be O(n²) — use `push` + `join` |

### Algorithm reference

| Algorithm | Time | Space | Chapter |
|---|---|---|---|
| Binary search | O(log n) | O(1) | [06](06-sorting-and-searching.md) |
| Merge sort | O(n log n) | O(n) | [06](06-sorting-and-searching.md) |
| Quicksort | O(n log n) avg, O(n²) worst | O(log n) avg stack | [06](06-sorting-and-searching.md) |
| Quickselect | O(n) avg, O(n²) worst | O(1) | [06](06-sorting-and-searching.md) |
| Heap push / pop / peek | O(log n) / O(log n) / O(1) | — | [11](11-heaps-and-priority-queues.md) |
| Build heap (heapify) | O(n) | — | [11](11-heaps-and-priority-queues.md) |
| Top-k with a size-k heap | O(n log k) | O(k) | [11](11-heaps-and-priority-queues.md) |
| Tree DFS / BFS | O(n) | O(h) / O(width) | [10](10-trees-and-binary-search-trees.md) |
| BST operations | O(h) — O(n) if skewed | O(h) | [10](10-trees-and-binary-search-trees.md) |
| Graph BFS / DFS / Kahn's topo sort | O(V + E) | O(V) | [12](12-graphs.md) |
| Dijkstra (binary heap) | O((V + E) log V) | O(V) | [12](12-graphs.md) |
| Kruskal (MST) | O(E log E) | O(V) | [12](12-graphs.md) |
| Union-Find (rank + compression) | ≈ O(α(n)) per op | O(n) | [12](12-graphs.md) |
| Trie insert / search | O(L) | O(total chars) | [16](16-tries-and-advanced-structures.md) |
| Fenwick / segment tree query & update | O(log n) | O(n) | [16](16-tries-and-advanced-structures.md) |
| Sparse table query | O(1) after O(n log n) build | O(n log n) | [16](16-tries-and-advanced-structures.md) |
| Sieve of Eratosthenes | O(n log log n) | O(n) | [15](15-bit-manipulation-and-math.md) |
| Subsets / permutations | O(n·2ⁿ) / O(n·n!) | O(n) stack | [09](09-recursion-and-backtracking.md) |

---

## 4. Patterns at a Glance

| Chapter | Core trick | Canonical problems |
|---|---|---|
| [02 Arrays & Strings](02-arrays-and-strings.md) | Kadane (extend-or-restart), running min, prefix/suffix, `{0:1}` prefix-count map | Maximum Subarray, Stock, Merge Intervals, Product Except Self, Subarray Sum = K, Spiral Matrix, Rotate Image, Set Matrix Zeroes |
| [03 Hashing](03-hashing.md) | Check complement **before** inserting; frequency `Map` | Two Sum, First Unique Char, Intersection, Group Anagrams, Longest Consecutive Sequence |
| [04 Two Pointers](04-two-pointers.md) | Converge on sorted data; fast/slow to compact in place | Pair Sum, Move Zeroes, Container With Most Water, 3Sum, Sort Colors, Trapping Rain Water |
| [05 Sliding Window](05-sliding-window.md) | Expand right, shrink left while invalid | Longest Substring Without Repeats, Max Sum of Size K, Minimum Window Substring, At-Most-K-Distinct |
| [06 Sorting & Searching](06-sorting-and-searching.md) | Binary search on index **or on the answer** | Rotated Array, First/Last Position, Koko Bananas, Kth Largest, Find Peak, Sqrt(x) |
| [07 Linked Lists](07-linked-lists.md) | Save `next` before overwrite; dummy head; fast/slow | Reverse, Cycle (+ cycle start), Merge Two Lists, Middle, Remove Nth From End |
| [08 Stacks & Queues](08-stacks-and-queues.md) | Monotonic stack/deque; index-pointer queue | Valid Parentheses, Next Greater, Min Stack, Sliding Window Max, Largest Rectangle in Histogram |
| [09 Backtracking](09-recursion-and-backtracking.md) | choose → explore → un-choose; prune | Subsets, Permutations, Combination Sum, Word Search, N-Queens, Palindrome Partitioning |
| [10 Trees & BSTs](10-trees-and-binary-search-trees.md) | Inorder of BST is sorted; bounds, not parent-only checks | Level Order, Validate BST, LCA, Serialize, Construct from Pre+Inorder, Kth Smallest, Max Path Sum |
| [11 Heaps](11-heaps-and-priority-queues.md) | Size-k heap; two heaps for median | Kth Largest, Top K Frequent, Merge K, Median Stream, Reorganize String |
| [12 Graphs](12-graphs.md) | Visited set; indegree queue; DSU; Dijkstra | Islands, Course Schedule, Components, Network Delay, Rotting Oranges, Clone Graph, Pacific Atlantic, Word Ladder |
| [13 Greedy & Intervals](13-greedy-and-intervals.md) | Sort by end (selection) / by start (merging); sweep line | Non-Overlapping, Meeting Rooms II, Jump Game I/II, Gas Station |
| [14 Dynamic Programming](14-dynamic-programming.md) | State → recurrence → base → order → compress | Climbing Stairs, Robber, Coin Change, LIS, LCS, Word Break, Unique Paths, Partition Equal Subset Sum, Edit Distance |
| [15 Bits & Math](15-bit-manipulation-and-math.md) | `n & (n-1)`, XOR cancels pairs, sieve | Single Number, Counting Bits, Pow, Count Primes |
| [16 Tries & Advanced](16-tries-and-advanced-structures.md) | Prefix tree; BIT for prefix aggregates with updates | Implement Trie, Add & Search Words, Range Sum Mutable, Word Search II |
| [18 Frontend Utilities](18-frontend-coding-utilities.md) | Closures hold private state | Debounce, Throttle, Memoize, Deep Clone |

### Structure chooser

| Need | Use |
|---|---|
| O(1) membership / counts | `Set` / `Map` |
| FIFO | index-pointer queue (not `shift()`) |
| LIFO / matching / undo | array `push` / `pop` |
| Repeated min/max or top-k | hand-rolled heap |
| Prefix search | Trie |
| Range sum, static | prefix sums |
| Range sum, with updates | Fenwick / segment tree |
| Connectivity under merges | Union-Find |

---

## 5. Rapid-Fire Recall

- **Big O vs Ω vs Θ?** Upper bound, lower bound, tight bound — interviews say "Big O" for the tight one.
- **Amortized O(1) example?** Dynamic-array `push`; monotonic stack (each element pushed/popped once).
- **Why does Two Sum check the complement before inserting?** So an element can't pair with itself.
- **Two pointers vs hashing on a pair problem?** Sorted → O(1) space; unsorted and indices needed → hash.
- **Why is sliding window O(n)?** Each element enters and leaves the window at most once.
- **Sliding window fails when…** negatives break monotonic window sums → use prefix sums + hash map.
- **Binary search loop condition?** `left <= right` with `mid ± 1`, or `left < right` with a half-open update — pick one and stay consistent.
- **Search on the answer works when…** the feasibility predicate is monotonic.
- **JS `sort()` default?** Lexicographic strings — always pass `(a, b) => a - b` for numbers.
- **Reverse a linked list?** `prev`, `curr`, and a saved `next`.
- **Floyd's cycle detection?** Slow +1, fast +2; they meet iff there's a cycle.
- **Why monotonic stack is O(n)?** Each index pushed once, popped at most once.
- **Min Stack trick?** A parallel stack of "min so far" pushed on **every** push.
- **Backtracking template?** choose → recurse → un-choose; copy the path when recording a result.
- **Validate BST bug?** Comparing only to the parent — pass min/max bounds down (or check inorder is strictly increasing).
- **Heap array indexing?** Parent `(i-1)>>1`, children `2i+1`, `2i+2`.
- **Why is heapify O(n)?** Most nodes sit near the bottom and sift only a short distance.
- **Cycle detection in directed graphs?** Three-color DFS or Kahn's (processed count < V).
- **When Dijkstra breaks?** Negative edge weights → Bellman-Ford.
- **When greedy breaks?** No exchange argument — coin change `[1,3,4]`, target 6.
- **LIS in O(n log n)?** Maintain `tails`; binary-search the first tail ≥ x.
- **Space-optimize 2D DP?** Keep only the previous row (or one rolling array).
- **`n & (n-1)`?** Clears the lowest set bit — power-of-two check, popcount.
- **JS bitwise gotcha?** Operands coerce to **signed 32-bit**; use `>>>` for unsigned, BigInt beyond 2³¹.
- **Negative modulo in JS?** `-5 % 3 === -2` → `((x % m) + m) % m`.
- **Debounce vs throttle?** Debounce fires after quiet; throttle caps the rate during activity.

---

## 6. "Say This" Model Answers

**"How would you approach this problem?"**
> "Let me clarify the input constraints and a couple of examples first. The brute force is [X], which is O(…). The bottleneck is [repeated search / recomputed window / overlapping subproblems], so I can use [pattern] to get to O(…) time and O(…) space. Let me code it, then trace the example and walk through edge cases."

**"Why this data structure?"**
> "I need [operation] to be [complexity]. A [structure] gives that at the cost of [space / ordering / implementation effort]; the alternative is [X], which is simpler but O(…)."

**"Can you do better?"**
> "The current bound is [time/space]. Time can't go below [lower bound, e.g. reading the input is O(n)], so the remaining lever is [space / constants]. If the input were sorted / constrained to [range], I could use [technique]."

**"What if the input is huge or streaming?"**
> "I'd keep only bounded state — a size-k heap, a running window, or a Fenwick tree — instead of materializing everything, and discuss external sort or sharding if it doesn't fit in memory."

---

## 7. Red Flags (Check Yourself)

- Starting to code before stating the brute force and complexity.
- Skipping empty / single-element / duplicate / negative-number cases.
- `arr.shift()` inside a loop, or `arr.sort()` on numbers with no comparator.
- Forgetting to un-choose in backtracking, or pushing the shared `path` instead of a copy.
- Marking BFS nodes visited on **dequeue** instead of enqueue (duplicates, blow-up).
- Using `<` instead of `<=` (or vice versa) in binary search without checking termination.
- Claiming greedy without an argument — or DP without defining the state.
- Using `JSON.stringify` as a cache/dedupe key without noting order sensitivity and `NaN`/`null` collisions.
- Stating a complexity without saying *what n is* (nodes? edges? string length? alphabet?).
- Never running a trace on the actual example before saying "done".

---

## 8. Related Material in This Repository

- Full chapter index and learning order: [dsa/README.md](README.md).
- JavaScript language mechanics behind the implementations: [javascript/10 recall map](../javascript/10-javascript-recall-map.md).
- Algorithms in real designs (autocomplete trie, feed pagination, caching): [system-design/](../system-design/README.md).
