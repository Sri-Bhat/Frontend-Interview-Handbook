# DSA Interview Handbook

A complete, language-independent Data Structures and Algorithms preparation guide for software engineering interviews — frontend, backend, full stack, React/React Native, senior and lead roles alike. Concepts are explained independently of any language; implementations use modern JavaScript (consistent with the rest of this repository), with JS-specific gotchas (no built-in heap, lexicographic default `sort`, 32-bit bitwise coercion, `shift()` cost) called out wherever they bite. Each file covers **one topic end-to-end**: concept, internals, operation complexities, classic problems with brute force → optimized solutions, hand-verified traces, edge cases, pitfalls, rapid-fire Q&A and a glossary. File 19 is the **last-minute recall map**.

## Who This Is For

- Engineers preparing for **product-company coding rounds** (the problem set tracks the most frequently asked interview questions: Two Sum, Merge Intervals, Course Schedule, Coin Change, LRU-style designs and friends).
- **Frontend/React engineers** who want DSA without switching languages — plus one bonus chapter ([18](18-frontend-coding-utilities.md)) for the frontend-specific utility round (debounce, throttle, memoize, deep clone).
- **Senior engineers and leads** brushing up on the reasoning interviewers probe at higher levels: complexity trade-offs, why a greedy choice is safe, when a heap beats sorting, how to narrate brute-force-to-optimal.

## Documents

| # | File | Covers |
|---|---|---|
| 01 | [01-complexity-analysis.md](01-complexity-analysis.md) | Big O/Ω/Θ, growth ladder, time vs space, amortized analysis, JS operation costs, reading constraints to pick a target complexity |
| 02 | [02-arrays-and-strings.md](02-arrays-and-strings.md) | Kadane's maximum subarray, buy/sell stock, merge intervals, in-place rotation, product except self, prefix sums and difference arrays, Subarray Sum = K, JS string specifics, valid anagram, **matrix problems** (spiral traversal, rotate image, set matrix zeroes) |
| 03 | [03-hashing.md](03-hashing.md) | Hash tables, `Map`/`Set`/`Object` trade-offs, Two Sum, first non-repeating character, frequency counting, duplicates, array intersection, group anagrams, longest consecutive sequence |
| 04 | [04-two-pointers.md](04-two-pointers.md) | Opposite-ends vs fast-slow pointers, pair with target sum, remove duplicates, move zeroes, valid palindrome, container with most water, 3Sum, sort colors (Dutch flag), trapping rain water |
| 05 | [05-sliding-window.md](05-sliding-window.md) | Fixed vs variable windows, longest substring without repeating characters, max sum subarray of size k, minimum window substring, at-most-K-distinct |
| 06 | [06-sorting-and-searching.md](06-sorting-and-searching.md) | Sorting algorithm comparison, stability, JS `sort` gotchas, merge/quick sort, binary search template and variations, rotated arrays, search on the answer, quickselect, find peak element, integer square root |
| 07 | [07-linked-lists.md](07-linked-lists.md) | Reverse list, Floyd's cycle detection and cycle start, merge two sorted lists, middle of list, remove Nth from end, doubly linked lists and sentinel nodes |
| 08 | [08-stacks-and-queues.md](08-stacks-and-queues.md) | Valid parentheses, monotonic stack / next greater element, Min Stack, postfix evaluation, O(1) queues in JS, monotonic deque / sliding window maximum, largest rectangle in histogram |
| 09 | [09-recursion-and-backtracking.md](09-recursion-and-backtracking.md) | Recursion fundamentals, choose-explore-unchoose template, subsets, permutations, combination sum, letter combinations, word search, N-Queens, palindrome partitioning, pruning |
| 10 | [10-trees-and-binary-search-trees.md](10-trees-and-binary-search-trees.md) | Traversals (DFS orders + BFS), level order, validate BST, lowest common ancestor, serialize/deserialize, construct from preorder+inorder, kth smallest in BST, max path sum, balanced-tree concepts |
| 11 | [11-heaps-and-priority-queues.md](11-heaps-and-priority-queues.md) | Hand-rolled MinHeap (JS has none built in), heapify, kth largest, top-k frequent, k-way merge, median from a stream, reorganize string |
| 12 | [12-graphs.md](12-graphs.md) | Representations, BFS/DFS, grids as graphs, number of islands, topological sort / course schedule, union-find, Dijkstra, MSTs, multi-source BFS, clone graph, Pacific Atlantic, word ladder |
| 13 | [13-greedy-and-intervals.md](13-greedy-and-intervals.md) | When greedy is provably safe, non-overlapping intervals, meeting rooms II, jump game I/II, insert interval, gas station, sweep line |
| 14 | [14-dynamic-programming.md](14-dynamic-programming.md) | Memoization vs tabulation, the 5-step DP recipe, climbing stairs, house robber, coin change, LIS, LCS, word break, unique paths, 0/1 knapsack (partition equal subset sum), edit distance, space optimization |
| 15 | [15-bit-manipulation-and-math.md](15-bit-manipulation-and-math.md) | Bitwise operators and JS's 32-bit coercion, XOR patterns, bit tricks, bitmasks, GCD/LCM, sieve of Eratosthenes, modular arithmetic, fast exponentiation |
| 16 | [16-tries-and-advanced-structures.md](16-tries-and-advanced-structures.md) | Trie, wildcard word search, Word Search II, segment tree, Fenwick tree (BIT), sparse table, DSU recap, choosing between them |
| 17 | [17-problem-solving-patterns.md](17-problem-solving-patterns.md) | Signal → pattern recognition tables, constraints → complexity, brute-force-to-optimal narration, data-structure selection, interview execution framework, famous-problem index |
| 18 | [18-frontend-coding-utilities.md](18-frontend-coding-utilities.md) | *(Frontend-specific bonus)* Debounce, throttle, memoize, deep clone, flatten, group by, dedupe, frequency counter |
| 19 | [19-dsa-recall-map.md](19-dsa-recall-map.md) | Master mental model, pattern decision map, complexity cheat tables, mnemonics, rapid-fire recall, red flags |

## Important Algorithms and Patterns

| Family | Algorithms and techniques | Where |
|---|---|---|
| **Analysis** | Big O/Ω/Θ, amortized analysis, reading constraints to pick a complexity target | [01](01-complexity-analysis.md) |
| **Array and string patterns** | Kadane, prefix sums, difference arrays, hash-map counting, two pointers (converging and fast/slow), sliding window (fixed and variable), matrix traversal | [02](02-arrays-and-strings.md), [03](03-hashing.md), [04](04-two-pointers.md), [05](05-sliding-window.md) |
| **Searching and sorting** | Binary search and its variations, search on the answer, merge sort, quicksort, quickselect | [06](06-sorting-and-searching.md) |
| **Linear structures** | Pointer re-wiring, Floyd's cycle detection, dummy nodes, monotonic stack and deque, O(1) queues | [07](07-linked-lists.md), [08](08-stacks-and-queues.md) |
| **Search and enumeration** | Recursion, backtracking with pruning (subsets, permutations, N-Queens), constraint search | [09](09-recursion-and-backtracking.md) |
| **Trees** | DFS orders, BFS level order, BST invariants, lowest common ancestor, serialization, tree construction | [10](10-trees-and-binary-search-trees.md) |
| **Heaps** | Heap sift operations, heapify, top-K, k-way merge, two-heap median | [11](11-heaps-and-priority-queues.md) |
| **Graphs** | BFS/DFS, topological sort (Kahn's), union-find, Dijkstra, Kruskal, multi-source BFS, grid flood fill | [12](12-graphs.md) |
| **Optimization** | Greedy with exchange arguments, interval sweep line, memoization vs tabulation, 1D/2D DP, knapsack, LIS/LCS, edit distance | [13](13-greedy-and-intervals.md), [14](14-dynamic-programming.md) |
| **Low-level and specialist** | Bit tricks and XOR, GCD, sieve, fast exponentiation, trie, Fenwick tree, segment tree, sparse table | [15](15-bit-manipulation-and-math.md), [16](16-tries-and-advanced-structures.md) |
| **Interview execution** | Signal → pattern tables, brute-force-to-optimal narration, data-structure selection | [17](17-problem-solving-patterns.md) |

## Suggested Order

1. **Foundations:** 01 → 02 → 03 — complexity vocabulary, then the two most-asked topics.
2. **Core patterns:** 04 → 05 → 06 → 07 → 08 — the techniques behind the majority of easy/medium questions.
3. **Recursive structures:** 09 → 10 → 11 → 12 — backtracking, trees, heaps, graphs build directly on one another.
4. **Optimization:** 13 → 14 — greedy first (and when it breaks), then DP.
5. **Specialist topics:** 15 → 16 — common in senior rounds and follow-ups.
6. **Before interviews:** 17 (pattern recognition) and, the day before, 19 only.
7. **Frontend rounds:** add 18 for the utility-function coding round.

## Interview Preparation Guidance

- **Per problem, practice the full narration**, not just the code: brute force and its complexity → the bottleneck → the pattern that removes it → optimized complexity → edge cases. Every problem writeup in these chapters models that sequence.
- **Don't memorize solutions; memorize signals.** The per-chapter "Quick Summary" tables and [17-problem-solving-patterns.md](17-problem-solving-patterns.md) exist precisely for mapping a never-seen problem onto a known pattern.
- **Re-derive, don't re-read.** After reading a chapter, close it and re-implement the problems from the statement alone; the hand-verified traces let you check your own dry runs.
- **The night before:** read [19-dsa-recall-map.md](19-dsa-recall-map.md) only.

## Related Material in This Repository

- JavaScript language mechanics used throughout (closures, `Map`/`Set`, `sort`, iteration protocols): [javascript/](../javascript/README.md), especially [02 Arrays/objects/syntax](../javascript/02-arrays-objects-collections-and-modern-syntax.md) and [09 Coding challenges](../javascript/09-coding-challenges-polyfills-and-output-prediction.md) (fuller debounce/throttle variants, LRU cache, mini-Promise).
- UI machine-coding rounds: [react/07 §12](../react/07-component-patterns-and-architecture.md#12-classic-ui-coding-round-components) and [html-and-css/08](../html-and-css/08-html-css-coding-round-and-debugging-scenarios.md).
- Applied algorithm design at system scale (autocomplete/tries, feeds, caching): [system-design/](../system-design/README.md).
- Testing your implementations: [testing/02](../testing/02-unit-testing-and-test-doubles.md).
