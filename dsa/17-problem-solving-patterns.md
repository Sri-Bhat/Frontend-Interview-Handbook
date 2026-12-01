# Interview Problem-Solving Patterns

> You don't solve 500 problems in an interview — you recognize which of ~15 patterns the one in front of you belongs to. This is the meta chapter: it maps problem-statement **signals** to the right chapter, maps **constraints** to target complexity (building on [Complexity Analysis](01-complexity-analysis.md)), and gives you the brute-force-to-optimal narration and the in-interview execution framework that senior loops actually grade. There is deliberately little new code here — the algorithms live in their own chapters; this one teaches you to pick the right door fast.

## Table of Contents

1. [Quick Summary — Pattern Recognition](#quick-summary--pattern-recognition)
2. [Signals → Pattern Master Table](#signals--pattern-master-table)
3. [Constraints → Complexity Table](#constraints--complexity-table)
4. [The Brute-Force-to-Optimal Ladder](#the-brute-force-to-optimal-ladder)
5. [Choosing the Right Data Structure](#choosing-the-right-data-structure)
6. [The 7-Step In-Interview Execution Framework](#the-7-step-in-interview-execution-framework)
7. [Famous Problems and Where They Live in This Handbook](#famous-problems-and-where-they-live-in-this-handbook)
8. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
9. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
10. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
11. [Key Terms Glossary](#key-terms-glossary)
12. [Related Topics](#related-topics)
13. [Further Reading](#further-reading)

---

## Quick Summary — Pattern Recognition

| Situation | What to do | Where it's covered |
|---|---|---|
| Problem statement contains a telltale phrase | Match it in the [signals table](#signals--pattern-master-table) | this chapter |
| You know n but not the target complexity | Read it off the [constraints table](#constraints--complexity-table) | [01](01-complexity-analysis.md) |
| You have a brute force but it's too slow | Name the bottleneck, apply the [ladder](#the-brute-force-to-optimal-ladder) | this chapter |
| You need a container and JS doesn't obviously have it | Check the [structure table](#choosing-the-right-data-structure) | per-chapter |
| You're actually in the room | Run the [7-step framework](#the-7-step-in-interview-execution-framework) | this chapter |

The one-sentence version: **read the signals in the statement, let the constraints dictate the complexity budget, state the brute force, name its bottleneck, and the pattern names itself.**

---

## Signals → Pattern Master Table

The phrases below are near-deterministic tells. Train yourself to hear them.

| Signal in the problem statement | Pattern / structure | Chapter |
|---|---|---|
| "Pair/complement that sums to a target" | Hash map of seen values; two pointers if sorted | [Hashing](03-hashing.md), [Two Pointers](04-two-pointers.md) |
| "Longest/shortest **contiguous** subarray/substring such that…" | Sliding window | [Sliding Window](05-sliding-window.md) |
| "Top / largest / smallest / most frequent **K**" | Heap (or quickselect for one-shot kth) | [Heaps](11-heaps-and-priority-queues.md), [Sorting and Searching](06-sorting-and-searching.md) |
| "Sorted input" (array or lists) | Binary search or two pointers | [Sorting and Searching](06-sorting-and-searching.md), [Two Pointers](04-two-pointers.md) |
| "Minimize the maximum…" / "smallest capacity/speed such that…" | Binary search **on the answer** | [Sorting and Searching](06-sorting-and-searching.md) |
| "Count the ways / minimum cost / can it be done" with choices at each step | Dynamic programming | [Dynamic Programming](14-dynamic-programming.md) |
| "Generate **all** combinations / permutations / configurations" | Backtracking | [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| "Dependencies / prerequisites / build order" | Topological sort | [Graphs](12-graphs.md) |
| "Shortest path, unweighted grid/graph" | BFS | [Graphs](12-graphs.md) |
| "Shortest path with weights" | Dijkstra | [Graphs](12-graphs.md) |
| "Next greater/smaller element", "warmer temperature" | Monotonic stack | [Stacks and Queues](08-stacks-and-queues.md) |
| "Max/min of every window of size k" | Monotonic deque | [Stacks and Queues](08-stacks-and-queues.md) |
| "Connectivity / merging groups / accounts belong together" | Union-Find | [Graphs](12-graphs.md), recap in [16](16-tries-and-advanced-structures.md) |
| "Prefix matching / autocomplete / dictionary of words" | Trie | [Tries and Advanced Structures](16-tries-and-advanced-structures.md) |
| "Stream / online data / running median" | Heaps (often two of them) | [Heaps](11-heaps-and-priority-queues.md) |
| "Parentheses / nesting / undo / most recent" | Stack | [Stacks and Queues](08-stacks-and-queues.md) |
| "Intervals: overlap, merge, rooms, schedule" | Sort by start/end + greedy or sweep line | [Greedy and Intervals](13-greedy-and-intervals.md), [Arrays and Strings](02-arrays-and-strings.md) |
| "Kth node from end / cycle / middle" of a linked list | Fast–slow pointers | [Linked Lists](07-linked-lists.md) |
| "Subarray **sum** equals/exceeds k" (with negatives) | Prefix sums + hash map | [Arrays and Strings](02-arrays-and-strings.md), [Hashing](03-hashing.md) |
| "Appears once while everything else appears twice" | XOR | [Bit Manipulation and Math](15-bit-manipulation-and-math.md) |
| "In-place with O(1) extra space" on an array | Two pointers / cyclic swaps / bit tricks | [Two Pointers](04-two-pointers.md), [15](15-bit-manipulation-and-math.md) |
| "Range query **plus updates**" | Fenwick / segment tree | [Tries and Advanced Structures](16-tries-and-advanced-structures.md) |
| "Grid / matrix": traverse, rotate, flood-fill, shortest path | Index arithmetic with boundary pointers; BFS/DFS with a `directions` array | [Arrays and Strings](02-arrays-and-strings.md), [Graphs](12-graphs.md) |
| "Smallest window containing…" / "at most K distinct" | Variable sliding window + frequency map | [Sliding Window](05-sliding-window.md) |
| "Place items so none conflict" (N-Queens, Sudoku) | Backtracking with constraint sets | [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| "Choose a subset hitting a target sum / partition" | 0/1 knapsack DP | [Dynamic Programming](14-dynamic-programming.md) |
| "Min edits / transform one string into another" | 2D DP (edit distance) | [Dynamic Programming](14-dynamic-programming.md) |

Two caveats: signals **stack** (a "longest substring" over a "stream" is still sliding window, maybe with a tweak), and interviewers sometimes disguise them — "contiguous" might appear as "consecutive days". Translate to the canonical phrase before matching.

---

## Constraints → Complexity Table

The constraints block is the interviewer telling you the intended complexity. A common rule of thumb is roughly 10⁸ simple operations per second in a modern JS engine (an order-of-magnitude budget, not a guarantee) — budget from there. Full derivations in [Complexity Analysis](01-complexity-analysis.md).

| Constraint on n | Target complexity | Typical patterns |
|---|---|---|
| n ≤ 20 | O(2ⁿ) or O(n!) | Backtracking, bitmask enumeration |
| n ≤ ~500 | O(n³) | DP over pairs, Floyd–Warshall |
| n ≤ ~5,000 | O(n²) | 2D DP, all-pairs comparison |
| n ≤ ~10⁵–10⁶ | O(n log n) or O(n) | Sorting, heaps, sliding window, hashing |
| n ≤ ~10⁸ or "stream" | O(n) single pass or O(log n)/op | Running aggregates, binary search, math formula |

Use it in both directions: constraints → "I need O(n log n), so brute force won't pass"; and your-solution → "my O(n²) is fine here since n ≤ 3,000, should I still optimize?" — asking that question is itself a senior signal.

---

## The Brute-Force-to-Optimal Ladder

**Always state the brute force first.** It proves you understand the problem, gives a correctness baseline, and — critically — exposes the **bottleneck**, which names the optimization:

| Bottleneck in the brute force | Replace it with | Chapter |
|---|---|---|
| Repeated linear **search** for a value/complement | Hash map lookup | [Hashing](03-hashing.md) |
| Recomputing an **overlapping window** from scratch | Slide the window; update incrementally | [Sliding Window](05-sliding-window.md) |
| Recomputing the same **subproblem** in recursion | Memoize / tabulate | [Dynamic Programming](14-dynamic-programming.md) |
| Repeated **min/max retrieval** from a changing set | Heap | [Heaps](11-heaps-and-priority-queues.md) |
| Repeated **scan of sorted data** | Binary search | [Sorting and Searching](06-sorting-and-searching.md) |
| Re-answering "what's greater to the right" per element | Monotonic stack | [Stacks and Queues](08-stacks-and-queues.md) |
| Re-running reachability after each merge | Union-Find | [Graphs](12-graphs.md) |

**Worked example — narrating Two Sum from O(n²) to O(n), aloud:**

> "Brute force: for every pair (i, j), check if nums[i] + nums[j] equals the target — two nested loops, O(n²) time, O(1) space. The bottleneck is the inner loop: for each element I'm *searching* the rest of the array for its complement, `target − nums[i]`. A search for a known value is exactly what a hash map does in O(1). So: one pass, and for each element I first ask the map 'have I already seen my complement?' — if yes, done; if no, store this value with its index and move on. That's O(n) time, and the trade-off is O(n) space for the map. One edge case to confirm: duplicates are handled because I check for the complement *before* inserting the current element."

That paragraph — brute force, named bottleneck, replacement structure, new complexity, trade-off, edge case — is the template. It works verbatim for most ladder rows; only the nouns change.

---

## Choosing the Right Data Structure

JavaScript's standard library is thinner than Java's or C++'s — part of the test is knowing the workarounds:

| Need | Structure in JS | Notes |
|---|---|---|
| O(1) average lookup / membership / counting | `Map` / `Set` | Keys by identity; no coercion surprises like object keys |
| Ordered iteration + O(log n) insert/delete | **No built-in sorted map/set.** | Options: keep a sorted array + binary search (O(log n) find, O(n) insert); hand-roll a heap or BST; or re-think — many "need a TreeMap" problems fall to a heap or sorted-once array |
| FIFO queue | Array + **index pointer** (`head++`), or a linked list | `Array.prototype.shift()` is O(n) — the classic JS trap |
| LIFO stack | Array `push`/`pop` | Both O(1) amortized |
| Priority queue | Hand-rolled binary heap | No built-in; implementation in [Heaps](11-heaps-and-priority-queues.md) |
| Double-ended queue | Array is fine if one end is index-pointer based | Needed for monotonic-deque problems in [08](08-stacks-and-queues.md) |
| O(1) insert/delete at a known position | Doubly linked list | E.g. LRU cache = `Map` + linked list; see [Linked Lists](07-linked-lists.md) |
| Prefix queries over strings | Trie | [16](16-tries-and-advanced-structures.md) |
| Range aggregate + updates | Fenwick / segment tree | [16](16-tries-and-advanced-structures.md) |

When an interviewer asks for something JS lacks, **say so explicitly**: "Java's TreeMap would give me O(log n) floor/ceiling; JS has no equivalent, so I'll keep a sorted array and binary-search, accepting O(n) inserts — acceptable here because inserts are rare." Naming the gap and the trade-off is worth more than silently working around it.

---

## The 7-Step In-Interview Execution Framework

1. **Clarify constraints and examples.** Input size, value ranges, duplicates, negatives, empty input, expected output format. Restate the problem in one sentence and confirm. Work one example by hand *before* designing anything.
2. **State the brute force aloud** with its complexity — even if you'll never code it. It's your correctness anchor and your optimization launchpad.
3. **Name the pattern.** Use the [signals table](#signals--pattern-master-table): "this is a sliding-window problem because we want the longest contiguous run satisfying a predicate." Naming it out loud lets the interviewer course-correct early — cheap insurance.
4. **Code cleanly.** Descriptive names, small helper functions, handle the happy path first. Talk while you type, but don't narrate every semicolon — explain *decisions*.
5. **Trace one example by hand.** Pick a small, non-trivial input and walk every variable through your actual code — not through your intention. This is where off-by-ones die.
6. **State final complexity** — time *and* space, with a one-line justification each.
7. **Volunteer edge cases.** Empty input, single element, all-duplicates, extremes of the value range. Fix anything the trace exposes; say what you'd add tests for.

**What interviewers actually grade at senior level:** the algorithm is table stakes. The differentiators are **communication** (can they follow your reasoning without prompting?), **trade-off fluency** (time vs space, code simplicity vs constant factors, "good enough for these constraints" vs gold-plating), and **testing instinct** (you hunt for your own bugs before being told). A candidate who solves the problem silently scores lower than one who narrates a near-miss and catches it in the trace.

---

## Famous Problems and Where They Live in This Handbook

| Problem | Chapter |
|---|---|
| Two Sum | [Hashing](03-hashing.md) |
| 3Sum | [Two Pointers](04-two-pointers.md) |
| Maximum Subarray (Kadane's) | [Arrays and Strings](02-arrays-and-strings.md) |
| Longest Substring Without Repeating Characters | [Sliding Window](05-sliding-window.md) |
| Best Time to Buy and Sell Stock | [Arrays and Strings](02-arrays-and-strings.md) |
| Merge Intervals | [Arrays and Strings](02-arrays-and-strings.md) |
| Search in Rotated Sorted Array | [Sorting and Searching](06-sorting-and-searching.md) |
| Reverse Linked List | [Linked Lists](07-linked-lists.md) |
| Linked List Cycle | [Linked Lists](07-linked-lists.md) |
| Valid Parentheses | [Stacks and Queues](08-stacks-and-queues.md) |
| Next Greater Element | [Stacks and Queues](08-stacks-and-queues.md) |
| Binary Tree Level Order Traversal | [Trees and BSTs](10-trees-and-binary-search-trees.md) |
| Validate Binary Search Tree | [Trees and BSTs](10-trees-and-binary-search-trees.md) |
| Lowest Common Ancestor | [Trees and BSTs](10-trees-and-binary-search-trees.md) |
| Number of Islands | [Graphs](12-graphs.md) |
| Course Schedule | [Graphs](12-graphs.md) |
| Top K Frequent Elements | [Heaps](11-heaps-and-priority-queues.md) |
| Kth Largest Element | [Sorting and Searching](06-sorting-and-searching.md) / [Heaps](11-heaps-and-priority-queues.md) |
| Combination Sum | [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| Word Search | [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| Climbing Stairs | [Dynamic Programming](14-dynamic-programming.md) |
| Coin Change | [Dynamic Programming](14-dynamic-programming.md) |
| Longest Increasing Subsequence | [Dynamic Programming](14-dynamic-programming.md) |
| Longest Common Subsequence | [Dynamic Programming](14-dynamic-programming.md) |
| Word Break | [Dynamic Programming](14-dynamic-programming.md) |
| Meeting Rooms II | [Greedy and Intervals](13-greedy-and-intervals.md) |
| Jump Game | [Greedy and Intervals](13-greedy-and-intervals.md) |
| Single Number | [Bit Manipulation and Math](15-bit-manipulation-and-math.md) |
| Implement Trie | [Tries and Advanced Structures](16-tries-and-advanced-structures.md) |
| Group Anagrams, Longest Consecutive Sequence | [Hashing](03-hashing.md) |
| Subarray Sum Equals K, Valid Anagram | [Arrays and Strings](02-arrays-and-strings.md) |
| Spiral Matrix, Rotate Image, Set Matrix Zeroes | [Arrays and Strings](02-arrays-and-strings.md) |
| Sort Colors, Trapping Rain Water | [Two Pointers](04-two-pointers.md) |
| Minimum Window Substring, At Most K Distinct | [Sliding Window](05-sliding-window.md) |
| Find Peak Element, Sqrt(x), Koko Eating Bananas | [Sorting and Searching](06-sorting-and-searching.md) |
| Remove Nth Node From End, Linked List Cycle II, Merge Two Sorted Lists | [Linked Lists](07-linked-lists.md) |
| Sliding Window Maximum, Largest Rectangle in Histogram, Min Stack | [Stacks and Queues](08-stacks-and-queues.md) |
| Subsets, Permutations, N-Queens, Palindrome Partitioning | [Recursion and Backtracking](09-recursion-and-backtracking.md) |
| Construct Tree from Preorder + Inorder, Kth Smallest in BST, Max Path Sum, Serialize/Deserialize | [Trees and BSTs](10-trees-and-binary-search-trees.md) |
| Merge K Sorted Lists, Find Median from Data Stream, Reorganize String | [Heaps](11-heaps-and-priority-queues.md) |
| Clone Graph, Pacific Atlantic Water Flow, Word Ladder, Network Delay Time, Rotting Oranges | [Graphs](12-graphs.md) |
| Non-overlapping Intervals, Insert Interval, Jump Game II, Gas Station | [Greedy and Intervals](13-greedy-and-intervals.md) |
| House Robber, Unique Paths, Partition Equal Subset Sum, Edit Distance | [Dynamic Programming](14-dynamic-programming.md) |
| Counting Bits, Pow(x, n), Count Primes | [Bit Manipulation and Math](15-bit-manipulation-and-math.md) |
| Design Add and Search Words, Word Search II, Range Sum Query — Mutable | [Tries and Advanced Structures](16-tries-and-advanced-structures.md) |

---

## Common Mistakes and Pitfalls

1. **Coding before clarifying.** Thirty seconds of questions ("can values be negative? duplicates? empty input?") routinely saves ten minutes of rewriting.
2. **Skipping the brute force.** Jumping straight to a half-remembered optimal solution and stalling reads far worse than a clean O(n²) upgraded live.
3. **Pattern-matching on surface features instead of structure.** "It has an array" is not a signal; "longest contiguous subarray such that…" is. Match the *query shape*, not the container.
4. **Ignoring the constraints block.** If n ≤ 20, the intended solution is probably exponential — spending twenty minutes hunting an O(n) answer is self-sabotage.
5. **Using `Array.prototype.shift()` as a queue** — O(n) per dequeue silently turns an O(n) BFS into O(n²). Use an index pointer.
6. **Tracing your intention instead of your code.** Dry-run the characters you actually typed; that's the only place bugs live.
7. **Going silent while stuck.** Narrate the dead end: "sliding window fails here because the predicate isn't monotonic — so let me try prefix sums + hash map." Debugging aloud is a graded skill.
8. **Forgetting space complexity.** Stating time but not space — or missing that recursion depth *is* space — is one of the most common senior-round dings.

---

## Rapid-Fire Interview Q&A

**Q: "Longest substring such that…" — what's your first instinct?**
A: [Sliding window](05-sliding-window.md) — "longest/shortest contiguous region satisfying a predicate" is its exact signature; verify the predicate behaves monotonically as the window grows/shrinks.

**Q: n ≤ 20 in the constraints. What does that tell you?**
A: Exponential is intended — O(2ⁿ) subsets or backtracking ([09](09-recursion-and-backtracking.md), [15](15-bit-manipulation-and-math.md)). Don't hunt for a polynomial solution.

**Q: The input is sorted. Which two tools should come to mind?**
A: [Binary search](06-sorting-and-searching.md) for locating values or answers, and [two pointers](04-two-pointers.md) for pair/sum/dedup scans.

**Q: "Find the kth largest" — sort, heap, or quickselect?**
A: Sort is O(n log n) and simplest; a size-k heap is O(n log k) and handles streams; quickselect is O(n) average for a one-shot query. State all three and let the constraints pick ([06](06-sorting-and-searching.md), [11](11-heaps-and-priority-queues.md)).

**Q: "Minimize the maximum load" phrasing — what pattern?**
A: Binary search on the answer: the feasibility check is monotonic in the candidate value ([06](06-sorting-and-searching.md)).

**Q: How do you decide between DP and greedy?**
A: If a locally best choice is provably safe (exchange argument), greedy ([13](13-greedy-and-intervals.md)); if choices interact and you'd need to compare whole futures, DP ([14](14-dynamic-programming.md)). When unsure, DP is the safe default — greedy needs the proof.

**Q: JS has no TreeMap/TreeSet. What do you say when a problem seems to need one?**
A: Name the gap, then offer: sorted array + binary search (cheap reads, O(n) writes), a heap if only min/max is needed, or a hand-rolled BST if truly required — and justify by the operation mix.

**Q: What's the single highest-leverage habit in the final five minutes?**
A: Trace one real example through the code as written, then volunteer edge cases — it converts "probably correct" into demonstrated testing instinct.

---

## Senior-Level Interview Scenarios

### S1. "You've been solving this for ten minutes and nothing fits. What do you do?"
Stop coding and re-read the constraints and the output shape — most dead ends come from matching on the container ("it's an array") instead of the query ("longest contiguous run such that…"). Say the dead end out loud ("sliding window fails because the predicate isn't monotonic with negatives"), then fall back to the brute force you *can* state and ask what it recomputes. A candidate who narrates a pivot looks more senior than one who silently thrashes, and an interviewer will usually offer a nudge once they can see your reasoning.

### S2. "The interviewer says your O(n log n) solution is fine — should you still optimize?"
Ask what the constraints and the real workload are before spending time. If n ≤ ~10⁵ and the call happens once, O(n log n) is the right engineering answer; a more complicated O(n) version may buy readability debt for nothing. Mention the available improvement (for example, counting sort or bucket sort when the key range is small), state the trade-off, and offer to implement it if the interviewer wants it. Knowing *when not to* optimize is a senior signal; refusing to discuss the optimization is not.

### S3. "This problem has no off-the-shelf structure in JavaScript — how do you proceed?"
Name the gap first (no built-in heap, sorted map, or deque), then choose the cheapest workaround that meets the operation mix: a sorted array plus binary search when writes are rare, a hand-rolled heap when only the min or max is needed, an index-pointer queue instead of `shift()`. Say what you'd use in a language that has the structure (a TreeMap, say), so the interviewer sees you understand the abstraction rather than a particular library.

### S4. "How do you convince yourself a solution is correct without running it?"
Prove the invariant, then hand-trace a small example. For a sliding window: what is true about the window after each step? For greedy: what is the exchange argument? For DP: what does `dp[i]` mean, and which earlier cells does it depend on? Then pick adversarial inputs — empty, single element, all duplicates, negatives, the maximum size — and run them through the code you actually typed. If a brute force is easy to write, say you would compare against it on random small inputs; that is how these chapters' implementations were checked.

### S5. "A teammate's solution passes the examples but you suspect it's wrong. How do you review it?"
Look for the failure classes this handbook keeps hitting: unstated assumptions about sortedness or uniqueness, off-by-one at loop bounds, mutation of a shared input, state that isn't restored after backtracking, recursion with no depth guard, and numeric limits (2⁵³ for integers, signed 32-bit for bitwise operators). Then find a counter-example by construction, or write a quick differential test against a brute force — a concrete failing input ends the debate faster than an opinion.

---

## Key Terms Glossary

- **Signal** — a phrase in the problem statement that reliably indicates a pattern ("contiguous", "top K", "prerequisites").
- **Pattern** — a reusable solution template (sliding window, monotonic stack, binary search on the answer) instantiated per problem.
- **Constraints→complexity mapping** — inferring the intended complexity budget from the stated input bounds.
- **Brute force** — the simplest correct solution; the baseline whose bottleneck names the optimization.
- **Bottleneck** — the dominant repeated work in the brute force (search, recomputation, min-retrieval) that a structure can replace.
- **Binary search on the answer** — binary-searching candidate answers using a monotonic feasibility check, rather than searching the input.
- **Monotonic stack/deque** — a stack or deque kept sorted to answer next-greater/window-extremum queries in amortized O(1).
- **Trade-off fluency** — the ability to articulate time-vs-space and simplicity-vs-speed choices, graded heavily at senior level.
- **Dry run / trace** — executing your written code by hand on a small input to verify every variable.

---

## Related Topics

- [Complexity Analysis](01-complexity-analysis.md) — the full derivation behind the constraints → complexity table.
- [Arrays and Strings](02-arrays-and-strings.md), [Hashing](03-hashing.md), [Two Pointers](04-two-pointers.md), [Sliding Window](05-sliding-window.md) — the first pattern families to recognize.
- [Dynamic Programming](14-dynamic-programming.md) and [Greedy and Intervals](13-greedy-and-intervals.md) — the optimization families where choosing the wrong paradigm costs the most time.
- [DSA Recall Map](19-dsa-recall-map.md) — the one-page revision version of this chapter's tables.
- [Frontend Coding Utilities](18-frontend-coding-utilities.md) — the frontend-specific coding round that these patterns do not cover.

---

## Further Reading

- [Wikipedia — Time complexity](https://en.wikipedia.org/wiki/Time_complexity)
- [Wikipedia — Dynamic programming](https://en.wikipedia.org/wiki/Dynamic_programming)
- [Wikipedia — Greedy algorithm](https://en.wikipedia.org/wiki/Greedy_algorithm)
- [Wikipedia — Binary search](https://en.wikipedia.org/wiki/Binary_search)
- [MDN — Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN — Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN — Array.prototype.shift()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)
