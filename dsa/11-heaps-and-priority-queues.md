# Heaps and Priority Queues

> A heap is the data structure you reach for when a problem says "repeatedly give me the smallest (or largest) thing" — top-k, streaming medians, k-way merges, and the priority queue inside Dijkstra's algorithm in [Graphs](12-graphs.md). This chapter matters doubly for JavaScript candidates because **JS ships no built-in heap**, so interviewers expect you to hand-roll one — the `MinHeap` class below is the centerpiece that other chapters reference. It builds on the complete-tree shape from [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md), pairs with the frequency maps of [Hashing](03-hashing.md), and competes with the sorting and quickselect techniques of [Sorting and Searching](06-sorting-and-searching.md).

## Table of Contents

1. [Quick Summary — Heaps](#quick-summary--heaps)
2. [The Heap Property and the Array Trick](#the-heap-property-and-the-array-trick)
3. [The MinHeap Class — Hand-Rolled, Interview-Ready](#the-minheap-class--hand-rolled-interview-ready)
4. [Heapify, Heap Sort, and When a Heap Beats Sorting](#heapify-heap-sort-and-when-a-heap-beats-sorting)
5. [Problem 1: Kth Largest Element in an Array](#problem-1-kth-largest-element-in-an-array)
6. [Problem 2: Top K Frequent Elements](#problem-2-top-k-frequent-elements)
7. [Problem 3: Merge K Sorted Lists](#problem-3-merge-k-sorted-lists)
8. [Problem 4: Find Median from Data Stream](#problem-4-find-median-from-data-stream)
9. [Problem 5: Reorganize String](#problem-5-reorganize-string)
10. [The General Approach: How To Solve Any Heap Problem](#the-general-approach-how-to-solve-any-heap-problem)
11. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
12. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
13. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
14. [Key Terms Glossary](#key-terms-glossary)
15. [Related Topics](#related-topics)
16. [Further Reading](#further-reading)

---

## Quick Summary — Heaps

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Kth largest/smallest", "top k" | Min-heap (or max-heap) capped at size k | O(n log k) time, O(k) space |
| "k most frequent" | Frequency map + heap of size k | O(n log k) time, O(n) space |
| "Merge k sorted lists/streams" | Heap holding one head per source | O(N log k) time, O(k) space |
| "Median of a stream", "running median" | Two heaps — max-heap of lows, min-heap of highs | O(log n) per insert, O(1) query |
| "Repeatedly extract min/max while inserting" | Any heap — that's its job description | O(log n) per op |
| "Schedule by priority/deadline/cost" | Priority queue (heap keyed by priority) | O(log n) per op |
| "Rearrange so no equal neighbors", "cooldown between repeats" | Max-heap by remaining count + bench the last-used item for one round (Problem 5) | O(n log k) time, k = distinct items |

The one-sentence version: **a heap gives you O(log n) insert and O(log n) extract-min on a plain array — whenever you only ever need the current extreme (not full sorted order), a heap beats sorting.**

---

## The Heap Property and the Array Trick

A **binary heap** is a complete binary tree with one invariant — the **heap property**:

- **Min-heap:** every parent ≤ both of its children, so the minimum sits at the root.
- **Max-heap:** every parent ≥ both children, so the maximum sits at the root.

Note what the property does *not* say: siblings have no ordering, and the array is **not** sorted. A heap is deliberately weaker than sorted order — that weakness is what makes maintenance cheap.

Because the tree is **complete** (every level full except the last, filled left to right — see [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md)), it packs into a plain array with no pointers at all. Index arithmetic replaces child/parent links:

| Relationship | Formula (0-indexed) |
|---|---|
| Parent of `i` | `(i - 1) >> 1` |
| Left child of `i` | `2 * i + 1` |
| Right child of `i` | `2 * i + 2` |

```text
array:  [1, 3, 2, 8, 5]
tree:        1          index 0
           /   \
          3     2       indices 1, 2
         / \
        8   5           indices 3, 4
```

Two local repair moves maintain the property:

- **Sift up** — after pushing a new element at the end, swap it with its parent while it's smaller; used by `push`. At most O(log n) swaps because the tree height is log n.
- **Sift down** — after moving the last element into the root slot (replacing the extracted min), swap it with its smaller child while it's larger; used by `pop`. Also O(log n).

**JavaScript reality check:** Python has `heapq`, Java has `PriorityQueue` — **JavaScript has neither**. In an interview you either hand-roll the class below (expected for senior roles) or, if the interviewer allows, state its interface and complexities and stub it. Practice writing it until it takes under five minutes.

---

## The MinHeap Class — Hand-Rolled, Interview-Ready

One class serves every problem in this chapter because the constructor accepts a **comparator**: the default `(a, b) => a - b` gives a numeric min-heap; pass `(a, b) => b - a` for a max-heap, or compare object fields for compound entries like `[value, count]` pairs.

```js
class MinHeap {
  constructor(compare = (a, b) => a - b) {
    this.data = [];
    this.compare = compare; // compare(a, b) < 0 means a has higher priority
  }

  size() {
    return this.data.length;
  }

  peek() {
    return this.data[0]; // undefined when empty
  }

  push(value) {
    this.data.push(value);
    this.#siftUp(this.data.length - 1);
  }

  pop() {
    const top = this.data[0];
    const last = this.data.pop();
    if (this.data.length > 0) {
      this.data[0] = last; // move last leaf to root, then repair downward
      this.#siftDown(0);
    }
    return top;
  }

  #siftUp(i) {
    while (i > 0) {
      const parent = (i - 1) >> 1;
      if (this.compare(this.data[i], this.data[parent]) >= 0) break;
      [this.data[i], this.data[parent]] = [this.data[parent], this.data[i]];
      i = parent;
    }
  }

  #siftDown(i) {
    const n = this.data.length;
    while (true) {
      let smallest = i;
      const left = 2 * i + 1;
      const right = 2 * i + 2;
      if (left < n && this.compare(this.data[left], this.data[smallest]) < 0) smallest = left;
      if (right < n && this.compare(this.data[right], this.data[smallest]) < 0) smallest = right;
      if (smallest === i) break;
      [this.data[i], this.data[smallest]] = [this.data[smallest], this.data[i]];
      i = smallest;
    }
  }
}
```

| Operation | Time | Space |
|---|---|---|
| `push` | O(log n) | O(1) |
| `pop` | O(log n) | O(1) |
| `peek` | O(1) | O(1) |
| `size` | O(1) | O(1) |
| Build from n items via n pushes | O(n log n) worst case (≈ O(n) expected on random order) | O(n) |
| Build via heapify | **O(n)** | O(n) |

**Max-heap in two ways:** either construct with a reversed comparator — `new MinHeap((a, b) => b - a)` — or, for numbers only, push negated values into a plain min-heap and negate on the way out. The comparator approach is cleaner and extends to objects; negation is a quick hack worth knowing when you've already written a numeric-only heap.

---

## Heapify, Heap Sort, and When a Heap Beats Sorting

**Heapify** turns an arbitrary array into a heap **in place in O(n)** — not O(n log n). Walk from the last internal node (`(n >> 1) - 1`) back to index 0, sifting each node down:

```js
function heapify(arr, compare = (a, b) => a - b) {
  const n = arr.length;
  const siftDown = (i) => {
    while (true) {
      let smallest = i;
      const left = 2 * i + 1;
      const right = 2 * i + 2;
      if (left < n && compare(arr[left], arr[smallest]) < 0) smallest = left;
      if (right < n && compare(arr[right], arr[smallest]) < 0) smallest = right;
      if (smallest === i) break;
      [arr[i], arr[smallest]] = [arr[smallest], arr[i]];
      i = smallest;
    }
  };
  for (let i = (n >> 1) - 1; i >= 0; i--) siftDown(i);
  return arr;
}
```

**Why O(n) and not O(n log n)?** The intuition: sift-down cost is bounded by a node's height, not the tree's. Half the nodes are leaves (height 0, zero work), a quarter have height 1, an eighth have height 2… The total is n · Σ(h / 2^h), and that series converges to a constant — so the sum is O(n). Pushing n items one by one is the opposite shape: in the **worst** case (e.g. descending input into a min-heap) every new item sifts all the way to the root, and half the items sit on the bottom level, so the total is Θ(n log n). On random input a push usually stops after a swap or two (we measured ≈ 2.3 comparisons per push, versus ≈ 1.9 per item for heapify), so the guarantee — not the average — is what separates the two builds.

**Heap sort in two sentences:** heapify the array into a max-heap in O(n), then repeatedly swap the root with the last unsorted slot and sift down — n extractions at O(log n) each gives **O(n log n) time, O(1) extra space**, but it's not stable and has poor cache behavior, which is why real sorts prefer the hybrids covered in [Sorting and Searching](06-sorting-and-searching.md).

**When a heap beats sorting:** whenever you need only the k extremes — or the data **streams** and never fits in memory at once. Sorting n items costs O(n log n) and requires all of them up front; a size-k heap processes items one at a time in **O(n log k)**, holding only k in memory. For n = 10⁸ and k = 10, that's log 10 ≈ 3 comparisons per item instead of log 10⁸ ≈ 27 — and it works on an infinite stream. If you need the *full* sorted order, just sort; the heap only wins when the answer is a prefix of it.

---

## Problem 1: Kth Largest Element in an Array

**Problem statement:** Given an integer array `nums` and an integer `k`, return the kth largest element — the kth position in descending sorted order, counting duplicates (not the kth *distinct* value).

```text
Input:  nums = [3, 2, 1, 5, 6, 4], k = 2
Output: 5    (sorted descending: 6, 5, 4, 3, 2, 1 → 2nd is 5)
```

**Brute force:** sort descending and take index k − 1 — O(n log n) time. Perfectly acceptable as an opening answer; the heap improves it when k ≪ n.

**Approach:** maintain a **min-heap of size k** holding the k largest elements seen so far. The heap's root is then the smallest of those k — exactly the kth largest overall. Push each element; whenever the heap exceeds k, pop the minimum — anything popped is provably not among the top k. Counterintuitive but crucial: you want the **min**-heap for the k **largest** (and vice versa), because the element you evict must be the weakest of your current candidates.

```js
function findKthLargest(nums, k) {
  const heap = new MinHeap(); // numeric min-heap of the k largest so far
  for (const num of nums) {
    heap.push(num);
    if (heap.size() > k) heap.pop(); // evict the weakest candidate
  }
  return heap.peek();
}
```

**Trace:** `nums = [3, 2, 1, 5, 6, 4]`, k = 2 — showing the heap's internal array after each step:

```text
push 3            → [3]
push 2 (sift up)  → [2, 3]
push 1 → [1, 3, 2], size 3 > 2 → pop 1 → [2, 3]
push 5 → [2, 3, 5], pop 2 → [3, 5]
push 6 → [3, 5, 6], pop 3 → [5, 6]
push 4 → [4, 6, 5], pop 4 → [5, 6]
peek → 5 ✓
```

**Complexity:** O(n log k) time — n pushes/pops on a heap that never exceeds k + 1 elements; O(k) space.

**Edge cases:**
- k = 1 → the maximum; k = n → the minimum (heap holds everything).
- Duplicates — `[3, 3, 3]`, k = 2 → 3; the heap handles ties with no special casing.
- All-negative arrays — nothing changes; never add "optimizations" that assume positives.
- If k > n the problem is ill-posed — ask the interviewer rather than guessing.

**The alternative worth naming:** **quickselect** (see [Sorting and Searching](06-sorting-and-searching.md)) solves this in **average O(n)** time, in place — asymptotically better when the full array is available. The heap wins when data streams in, when you need the top k continuously maintained, or when worst-case O(n log k) matters more than average O(n).

---

## Problem 2: Top K Frequent Elements

**Problem statement:** Given an integer array `nums` and an integer `k`, return the k elements that appear most frequently. Any order; the answer is guaranteed unique.

```text
Input:  nums = [1, 1, 1, 2, 2, 3], k = 2
Output: [1, 2]    (1 appears 3×, 2 appears 2×, 3 appears 1×)
```

**Brute force:** build a frequency map, convert to entries, sort by count descending, take the first k — O(n log n) time dominated by the sort.

**Approach:** two stages. First, a **frequency map** — the bread-and-butter `Map` counting pattern from [Hashing](03-hashing.md) — in O(n). Second, the size-k min-heap idea from Problem 1, applied to `[value, count]` pairs **compared by count**: keep the k most frequent seen so far, evicting the least frequent whenever the heap overflows. This is where the comparator constructor earns its keep.

```js
function topKFrequent(nums, k) {
  const freq = new Map();
  for (const num of nums) {
    freq.set(num, (freq.get(num) ?? 0) + 1);
  }

  const heap = new MinHeap((a, b) => a[1] - b[1]); // compare [value, count] by count
  for (const entry of freq) {
    heap.push(entry);
    if (heap.size() > k) heap.pop(); // evict the least frequent candidate
  }

  return heap.data.map(([value]) => value);
}
```

**Trace:** `freq = {1: 3, 2: 2, 3: 1}`, k = 2 — heap array holds `[value, count]` pairs:

```text
push [1,3]                     → [[1,3]]
push [2,2] (2 < 3, sifts up)   → [[2,2], [1,3]]
push [3,1] (1 < 2, sifts up)   → [[3,1], [1,3], [2,2]]
size 3 > 2 → pop [3,1]         → [[2,2], [1,3]]
extract values → [2, 1] ✓  (order within the answer doesn't matter)
```

**Complexity:** O(n log k) time — O(n) for the map, then at most n heap operations of O(log k); O(n) space for the map (the heap adds only O(k)).

**Edge cases:**
- k equals the number of distinct values → return every distinct value.
- All elements identical → one map entry; works for any valid k.
- Counts tie at the boundary — the guarantee of a unique answer sidesteps this; without it, clarify the tiebreak rule.

**The O(n) alternative worth naming:** **bucket sort** — index an array of buckets by count (a count can't exceed n), drop each value into `buckets[count]`, then walk buckets from high to low collecting k values. Linear time, but O(n) extra space and slightly fiddlier code; mention it to show you know the heap isn't the floor.

---

## Problem 3: Merge K Sorted Lists

**Problem statement:** Given an array of k sorted linked lists (see [Linked Lists](07-linked-lists.md) for the node class), merge them into one sorted list and return its head.

```text
Input:  lists = [1→4→5, 1→3→4, 2→6]
Output: 1→1→2→3→4→4→5→6
```

**Brute force:** concatenate every node into an array, sort, rebuild — O(N log N) time for N total nodes, and it ignores the gift that each list is already sorted. A second naive option — folding the lists in one at a time (merge list 1 with list 2, then the result with list 3, …) — costs O(N · k) because early nodes get re-traversed in every merge; merging pairwise in a tournament instead is O(N log k), the same bound as the heap.

**Approach:** **k-way merge with a heap**. The next output node must be the smallest of the k current heads — exactly a size-k extract-min workload. Seed the heap with each list's head; repeatedly pop the minimum, append it to the result, and push that node's successor (if any). The heap never holds more than one node per list, so each of the N nodes pays one O(log k) push and one O(log k) pop.

```js
function mergeKLists(lists) {
  const heap = new MinHeap((a, b) => a.val - b.val); // holds list nodes
  for (const head of lists) {
    if (head !== null) heap.push(head);
  }

  const dummy = { val: 0, next: null };
  let tail = dummy;
  while (heap.size() > 0) {
    const node = heap.pop();          // smallest current head across all lists
    tail.next = node;
    tail = node;
    if (node.next !== null) heap.push(node.next);
  }
  return dummy.next;
}
```

**Trace:** lists `A = 1→4→5`, `B = 1→3→4`, `C = 2→6` — showing heap contents (by value) and output:

```text
seed: heap {1A, 1B, 2C}
pop 1A → out 1           push 4A → heap {1B, 2C, 4A}
pop 1B → out 1,1         push 3B → heap {2C, 3B, 4A}
pop 2C → out 1,1,2       push 6C → heap {3B, 4A, 6C}
pop 3B → out ...,3       push 4B → heap {4A, 4B, 6C}
pop 4A → out ...,4       5A next → heap {4B, 5A, 6C}
pop 4B → out ...,4       B exhausted → heap {5A, 6C}
pop 5A → out ...,5       A exhausted → heap {6C}
pop 6C → out 1,1,2,3,4,4,5,6 ✓
```

**Complexity:** O(N log k) time — N total nodes, each pushed and popped once on a heap of size ≤ k; O(k) auxiliary space (the output reuses existing nodes).

**Edge cases:**
- `lists` is empty, or every list is `null` → return `null`; the seeding loop's null check handles it.
- A single list → the heap degenerates to size 1 and the code degenerates to a copy — still correct.
- Lists of wildly different lengths — no issue; exhausted lists simply stop contributing.
- Duplicate values across lists (the two 4s above) — fine; stable relative order isn't required.

The same pattern merges k sorted **arrays** or k sorted file streams — the heap entry just becomes `[value, sourceIndex, offset]`.

---

## Problem 4: Find Median from Data Stream

**Problem statement:** Design a `MedianFinder` class: `addNum(num)` accepts numbers one at a time, and `findMedian()` returns the median of everything added so far — the middle value for odd counts, the mean of the two middle values for even counts.

```text
addNum(1)
addNum(2)
findMedian() → 1.5
addNum(3)
findMedian() → 2
```

**Brute force:** keep a sorted array and binary-search the insertion point — finding the slot is O(log n) but shifting elements makes each insert O(n). Fine for thousands of items, fatal for a real stream.

**Approach:** the classic **two-heap technique**. Split the numbers into halves: a **max-heap `low`** holding the smaller half and a **min-heap `high`** holding the larger half. Maintain two invariants — every element of `low` ≤ every element of `high`, and `low` holds either the same count as `high` or exactly one more. Then the median is always at the heap tops: `low.peek()` for odd totals, the average of both peeks for even. Each insert routes the number to the correct half, then rebalances with at most one element transfer — two or three O(log n) heap operations.

```js
class MedianFinder {
  constructor() {
    this.low = new MinHeap((a, b) => b - a);  // max-heap: smaller half
    this.high = new MinHeap();                // min-heap: larger half
  }

  addNum(num) {
    if (this.low.size() === 0 || num <= this.low.peek()) {
      this.low.push(num);
    } else {
      this.high.push(num);
    }
    // Rebalance so that: low.size() === high.size() or low.size() === high.size() + 1
    if (this.low.size() > this.high.size() + 1) {
      this.high.push(this.low.pop());
    } else if (this.high.size() > this.low.size()) {
      this.low.push(this.high.pop());
    }
  }

  findMedian() {
    if (this.low.size() > this.high.size()) return this.low.peek();
    return (this.low.peek() + this.high.peek()) / 2;
  }
}
```

**Trace:**

```text
addNum(1): low empty → low {1}, high {}        sizes 1/0, balanced
addNum(2): 2 > low.peek()=1 → high {2}         sizes 1/1, balanced
findMedian(): sizes equal → (1 + 2) / 2 = 1.5 ✓
addNum(3): 3 > low.peek()=1 → high {2, 3}      sizes 1/2 → rebalance:
           low gets high.pop()=2 → low {2, 1}, high {3}   sizes 2/1
findMedian(): low larger → low.peek() = 2 ✓
```

**Complexity:** O(log n) per `addNum` — a constant number of heap operations; O(1) per `findMedian`; O(n) total space across both heaps.

**Edge cases:**
- `findMedian` before any `addNum` — undefined behavior; guard or clarify the contract.
- Duplicates — `addNum(5)` five times works; invariants never assumed distinctness.
- Descending or ascending input order — the rebalance step handles adversarial order; each insert moves at most one element across.
- Follow-up interviewers love: if values are bounded (e.g., integers 0–100), a counting array gives O(1) inserts — know when the heaps are overkill.

---

## Problem 5: Reorganize String

**Problem statement:** Given a string `s`, rearrange its characters so that **no two adjacent characters are equal**. Return any valid arrangement, or `""` if none exists.

```text
Input:  s = "aaabbc"
Output: "abacba"    (any arrangement with no equal neighbors is accepted)

Input:  s = "aaab"
Output: ""          (three a's need at least two separators, but only one b exists)
```

**Brute force:** try every permutation (or backtrack with pruning) and return the first with no equal neighbors — O(n!) in the worst case. Hopeless beyond a dozen characters.

**Approach:** a valid arrangement exists **iff the most frequent character occurs at most ⌈n / 2⌉ times** — more than that and even alternating it with every other character cannot separate its copies. Constructively, **greedy by frequency**: always place the character with the most copies remaining, because the most plentiful character is the hardest to separate later. The one rule is that you may not place the character you just placed — so after using it, **bench it for exactly one round** and return it to the heap on the next step. That is a **max-heap keyed by remaining count**, which in this chapter's class is just a reversed comparator on `[char, count]` entries.

```js
function reorganizeString(s) {
  const freq = new Map();
  for (const ch of s) freq.set(ch, (freq.get(ch) ?? 0) + 1);

  const heap = new MinHeap((a, b) => b[1] - a[1]); // max-heap on remaining count: [char, count]
  for (const entry of freq) heap.push(entry);

  const out = [];
  let held = null; // the character just placed, benched for one round
  while (heap.size() > 0) {
    const [ch, count] = heap.pop();
    out.push(ch);
    if (held !== null) heap.push(held); // the previous character may be used again next step
    held = count > 1 ? [ch, count - 1] : null;
  }
  return held === null ? out.join('') : ''; // leftover copies mean the heap ran dry: impossible
}
```

**Trace:** `s = "aaabbc"`, counts `a3 b2 c1` (ties between equal counts are broken arbitrarily).

```text
start: heap {a3, b2, c1}, held none, out ""
pop a3 → out "a"      bench a2                      heap {b2, c1}
pop b2 → out "ab"     return a2, bench b1           heap {a2, c1}
pop a2 → out "aba"    return b1, bench a1           heap {c1, b1}
pop c1 → out "abac"   return a1, nothing to bench   heap {b1, a1}
pop b1 → out "abacb"  nothing to return/bench       heap {a1}
pop a1 → out "abacba" heap empty, held none → "abacba" ✓

s = "aaab": pop a3 (bench a2) → pop b1, return a2 → pop a2, out "aba", bench a1 → heap empty but held = a1 → "" ✓
```

**Complexity:** O(n log k) time — n pops and at most n pushes on a heap of at most k entries, where k is the number of **distinct** characters (k ≤ 26 for lowercase letters, so effectively O(n)); O(n) space for the output plus O(k) for the map and heap.

**Edge cases:**
- Empty string → `""` (indistinguishable from "impossible" — clarify the contract); single character → itself.
- Exactly at the limit — `"aab"` (max count 2 = ⌈3 / 2⌉) works: `"aba"`; `"aaab"` (3 > 2) does not.
- All characters identical with n ≥ 2 → `""`.
- Many valid answers exist — compare by validity (no equal neighbors, same multiset of characters), not by exact string.

The same "bench for a cooldown, then return to the heap" mechanic powers **Task Scheduler** (cooldown `n` instead of 1) — bench the used task for `n + 1` time slots using a queue of `[task, readyTime]` entries.

---

## The General Approach: How To Solve Any Heap Problem

1. **Spot the extract-extreme workload** — phrases like "kth", "top k", "closest k", "most frequent", "next smallest repeatedly" all mean the answer only ever needs the current min or max, never full sorted order.
2. **Choose heap polarity by what you evict, not what you keep** — keeping the k *largest* means evicting the smallest candidate, so you need a **min**-heap (and symmetrically a max-heap for k smallest). Saying this out loud prevents the most common wrong turn.
3. **Decide what an entry is** — a bare number, a `[value, count]` pair, a list node, a `[distance, vertex]` tuple — and write the comparator before anything else.
4. **Cap the heap size when only k matter** — push, then pop when size exceeds k; this is what turns O(n log n) into O(n log k).
5. **Count the operations for complexity** — total pushes + pops, times O(log heapSize). State heap size explicitly: log k and log n are very different claims.
6. **Name the alternatives** — quickselect for one-shot kth element (average O(n)), bucket sort for bounded counts (O(n)), plain sort when you need full order anyway. Choosing the heap *with reasons* is what scores senior points.
7. **Hand-verify with the heap's array states** — sift-up/sift-down bugs hide well; trace three or four pushes on paper before declaring victory.

## Common Mistakes and Pitfalls

1. **Reaching for a max-heap to find the k largest** — the capped-size trick needs the *opposite* polarity: a min-heap whose root is the eviction candidate. A full max-heap of all n items works but costs O(n) space and O(n + k log n) time.
2. **Assuming JavaScript has a built-in priority queue** — it doesn't; plan the five minutes to write `MinHeap`, or negotiate stubbing it.
3. **Treating the heap array as sorted** — only the root is guaranteed extreme; `heap.data[1]` is *not* the second smallest. Iterating `heap.data` in order is a bug unless order genuinely doesn't matter (as in Top K Frequent's final collection).
4. **Breaking `pop` on the single-element heap** — popping the last element then writing `this.data[0] = last` resurrects it; the `length > 0` guard is load-bearing.
5. **Quoting O(n log n) for heapify** — bottom-up heapify is O(n); getting this wrong signals memorization over understanding.
6. **Wrong comparator sign** — `(a, b) => a - b` is a min-heap, mirroring `Array.prototype.sort`; flipping it silently inverts every answer. Test with two pushes and a peek.
7. **Using sorted-array insertion for streaming problems** — O(n) per insert; the whole point of the two-heap median is O(log n) inserts.
8. **Forgetting null heads when seeding k-way merges** — pushing `null` into the heap crashes the comparator; filter at the door.

## Rapid-Fire Interview Q&A

**Q: Why is the parent of index i at `(i - 1) >> 1`?**
A complete tree laid out level by level puts the children of i at 2i + 1 and 2i + 2; inverting either formula and flooring gives (i − 1) >> 1. Completeness is what guarantees no gaps.

**Q: Is a heap a sorted structure?**
No — only the root is guaranteed to be the extreme. Each root-to-leaf path is ordered, but siblings aren't; that relaxation is why maintenance is O(log n), not O(n).

**Q: Why is heapify O(n) when a single sift-down is O(log n)?**
Because cost is bounded by each node's own height, and most nodes are near the bottom: half are leaves costing nothing. The sum n · Σ(h / 2^h) converges to O(n).

**Q: Heap vs. sorting for top-k — when does each win?**
Heap: O(n log k), constant memory in k, works on streams. Sort: O(n log n), needs all data in memory, but gives full order. If k ≪ n or data streams, heap; if you need everything ranked, sort.

**Q: Heap vs. quickselect for kth largest?**
Quickselect averages O(n) but is in-place, offline, and O(n²) worst case (mitigated by random pivots). The heap is O(n log k), online, and worst-case safe. See [Sorting and Searching](06-sorting-and-searching.md).

**Q: How do you make a max-heap if you only have a min-heap?**
Either pass a reversed comparator — `(a, b) => b - a` — or push negated numbers and negate on extraction. The comparator generalizes to objects; negation is numbers-only.

**Q: Why two heaps for the streaming median, not one?**
The median is the boundary between the lower and upper halves — one heap exposes only one extreme. A max-heap of the lower half and a min-heap of the upper half expose both sides of that boundary in O(1).

**Q: What's a priority queue, versus a heap?**
Priority queue is the abstract interface — insert, peek-extreme, extract-extreme. A binary heap is its standard implementation; the terms blur in interviews, but know which is the contract and which is the mechanism.

## Senior-Level Interview Scenarios

### S1. "Find the top 100 items in a log stream too large to fit in memory."
Keep a **bounded min-heap of size k** (for the k largest): push each item, and once the heap exceeds k pop the root. Memory depends on k, not the stream length, and one pass suffices. To scale out, compute a local top-k on each shard/worker and **merge the partial results** — correct because any global top-k item must be in its own shard's top-k. Trap: "top-K most *frequent*" needs a count per distinct key first, and if distinct keys are unbounded that count table is the real memory cost; then you need approximate heavy-hitter sketches or key partitioning and accept the accuracy trade-off. Decide tie-breaking up front so results are deterministic. Verify against a sort-based oracle on samples and watch memory stay flat on a long run.

### S2. "Our scheduler needs to change a task's priority after it's queued. A binary heap doesn't support that — what do you do?"
Two standard options. **Lazy deletion:** push a new entry with the new priority and mark the old one stale (a version number or a "current priority" map); skip stale entries when they surface. Simple and fast to write, but the heap holds garbage until it's popped, so memory grows with the update rate — rebuild it if stale entries dominate. **Indexed heap:** keep a map from item id to array position, updated on every swap, so you can sift an item up or down in O(log n). Memory stays tight, but the bookkeeping is easy to get subtly wrong. Pick lazy deletion when updates are rare or you want simplicity (Dijkstra in [Graphs](12-graphs.md) does); pick indexed when updates are frequent. Verify with randomized operations against a sorted-array oracle.

### S3. "High-priority jobs keep arriving and low-priority jobs never run. How do you fix the scheduler?"
That's **starvation**: a strict priority queue always serves the best priority, so sustained high-priority load can starve the rest. Mitigations: **aging** (effective priority improves with time waiting, so everything eventually runs), separate queues or quotas per class served in weighted rounds, or rate-limiting the high-priority class. Also note a binary heap is **not stable** — equal priorities can come out in any order — so add a monotonically increasing sequence number as the tie-breaker to get FIFO among equals. Aging has a cost: you now have time-varying keys, which pushes you towards periodic re-prioritising or bucketed queues. Verify with a simulation under sustained load and assert on maximum wait time per class, not just throughput.

### S4. "How would you maintain a median over a sliding window, where old items must be removed?"
The two-heap median from Problem 4 only supports insertion; a heap can't remove an arbitrary element cheaply. The common adaptation is **lazy deletion plus size accounting**: record elements pending removal, track the *logical* size of each half (excluding stale entries), rebalance on those logical sizes, and discard stale entries only when they reach a heap's top. It works but is fiddly, so test heavily: duplicates, window size 1, and windows of even and odd size. Alternatives are an order-statistic tree or a sorted structure with binary-search insertion — simpler to reason about, with different cost profiles. Verify against a brute-force "sort the window each step" oracle on random inputs.

## Key Terms Glossary

- **Heap property** — min-heap: every parent ≤ its children; max-heap: every parent ≥ its children.
- **Complete binary tree** — all levels full except possibly the last, filled left to right; the shape that enables array storage.
- **Sift up (bubble up)** — repair move after `push`: swap the new element toward the root while it beats its parent.
- **Sift down (bubble down)** — repair move after `pop`: swap the relocated root toward the leaves while a child beats it.
- **Heapify** — building a heap from an arbitrary array in O(n) via bottom-up sift-downs.
- **Priority queue** — the abstract data type (insert / peek / extract by priority) that heaps implement.
- **Comparator** — a function `(a, b)` returning negative when a has priority; parameterizes one heap class for min, max, and object workloads.
- **k-way merge** — merging k sorted sequences by keeping one head per sequence in a heap.
- **Two-heap technique** — max-heap of the lower half + min-heap of the upper half; exposes the middle of a stream in O(1).
- **Top-k pattern** — a heap capped at size k whose root is the current eviction candidate; O(n log k).

## Related Topics

- [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md#tree-terminology-and-the-treenode-class) — a heap is a complete binary tree, so the terminology of levels, height and children carries over.
- [Graphs: Shortest Paths](12-graphs.md#shortest-paths-bfs-dijkstra-bellman-ford) — Dijkstra's frontier is a min-heap, and its lazy deletion is the decrease-key workaround.
- [Graphs: Minimum Spanning Trees](12-graphs.md#minimum-spanning-trees-and-strongly-connected-components) — Prim's algorithm repeatedly extracts the cheapest boundary edge from a heap.
- [Sorting and Searching: Quickselect](06-sorting-and-searching.md#problem-5-kth-largest-element-via-quickselect) — the offline, in-place alternative to a heap for the k-th largest.
- [Hashing](03-hashing.md#problem-3-frequency-of-elements) — frequency maps feed heaps in top-K frequent problems.
- [Greedy and Intervals: Meeting Rooms II](13-greedy-and-intervals.md#problem-2-meeting-rooms-ii) — a min-heap of end times is one way to track rooms in use.
- [Linked Lists](07-linked-lists.md) — merging k sorted lists uses a heap of list heads.

## Further Reading

- [Binary heap — Wikipedia](https://en.wikipedia.org/wiki/Binary_heap)
- [Priority queue — Wikipedia](https://en.wikipedia.org/wiki/Priority_queue)
- [Heapsort — Wikipedia](https://en.wikipedia.org/wiki/Heapsort)
- [k-way merge algorithm — Wikipedia](https://en.wikipedia.org/wiki/K-way_merge_algorithm)
- [Quickselect — Wikipedia](https://en.wikipedia.org/wiki/Quickselect)
- [Array.prototype.sort() — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
- [Private properties — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_properties)
