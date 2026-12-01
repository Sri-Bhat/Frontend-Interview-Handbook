# Linked Lists

> Linked lists trade the array's O(1) indexing for O(1) insertion/removal at a known node — and interview questions about them are really tests of **pointer discipline**: can you re-wire `next` references without losing the rest of the list? Four problems cover most of what gets asked — reversing a list, detecting a cycle, merging two sorted lists, and finding the middle — plus two follow-ups that reuse the same pointer tricks (removing the Nth node from the end and finding where a cycle starts). Two of the core problems introduce the **fast/slow pointer** technique that is this structure's signature move (the linked-list cousin of [Two Pointers](04-two-pointers.md)). The same node-and-reference thinking feeds directly into [Trees](10-trees-and-binary-search-trees.md) and [Graphs](12-graphs.md), where nodes simply grow more than one outgoing pointer.

## Table of Contents

1. [Quick Summary — Linked Lists](#quick-summary--linked-lists)
2. [Representing a Linked List in JavaScript](#representing-a-linked-list-in-javascript)
3. [Problem 1: Reverse Linked List](#problem-1-reverse-linked-list)
4. [Problem 2: Detect Cycle](#problem-2-detect-cycle)
5. [Problem 3: Merge Two Sorted Lists](#problem-3-merge-two-sorted-lists)
6. [Problem 4: Middle of the Linked List](#problem-4-middle-of-the-linked-list)
7. [Problem 5: Remove Nth Node From End of List](#problem-5-remove-nth-node-from-end-of-list)
8. [Problem 6: Linked List Cycle II (Find the Cycle's Start)](#problem-6-linked-list-cycle-ii-find-the-cycles-start)
9. [Doubly Linked Lists and Sentinel Nodes](#doubly-linked-lists-and-sentinel-nodes)
10. [Recognizing Linked List Problems](#recognizing-linked-list-problems)
11. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
12. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
13. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
14. [Key Terms Glossary](#key-terms-glossary)
15. [Related Topics](#related-topics)
16. [Further Reading](#further-reading)

---

## Quick Summary — Linked Lists

| Signal | Technique | Complexity |
|---|---|---|
| "reverse the list" | Three pointers (`prev`, `curr`, `next`), re-pointing one link at a time | O(n) time, O(1) space |
| "does this list loop back on itself?" | Two pointers at different speeds — slow moves 1 step, fast moves 2 | O(n) time, O(1) space |
| "merge/zip two sorted lists" | Dummy head + tail pointer, splicing the smaller node each step | O(n + m) time, O(1) space |
| "middle node" | Fast/slow pointers — `fast` moves 2 steps per `slow` step | O(n) time, O(1) space |
| "remove / find the Nth node from the end" | Two pointers with a fixed gap of `n` + dummy head (Problem 5) | O(n) time, O(1) space |
| "where does the cycle start?" | Floyd's meeting point, then a second pointer from the head, both 1 step at a time (Problem 6) | O(n) time, O(1) space |

| Operation | Array | Singly linked list |
|---|---|---|
| Index access | O(1) | O(n) |
| Insert/remove at front | O(n) (shift everything) | O(1) |
| Insert/remove after a known node | O(n) | O(1) |
| Search by value | O(n) | O(n) |

The one-sentence version: **a linked list buys O(1) structural edits at a known position by giving up O(1) random access — and nearly every linked-list interview question is an exercise in re-wiring `next` pointers without stranding part of the list.**

---

## Representing a Linked List in JavaScript

There's no built-in linked list type — a node is just a small class holding a value and a reference to the next node:

```js
class ListNode {
  constructor(val, next = null) {
    this.val = val;
    this.next = next;
  }
}
```

A list is a chain of these starting from a `head` reference; the last node's `next` is `null`.

---

## Problem 1: Reverse Linked List

**Problem statement:** Given the head of a singly linked list, reverse it and return the new head.

```text
Input:  1 → 2 → 3 → 4
Output: 4 → 3 → 2 → 1
```

**Approach:** walk the list once with three pointers: `prev` (starts `null`), `curr` (starts at `head`), and a temporary `nextNode`. At each step, save `curr.next` *before* overwriting it, point `curr.next` back to `prev`, then advance both `prev` and `curr`. Saving `curr.next` first is essential — overwriting the link before saving it would strand the rest of the list with no way to reach it.

```js
function reverseList(head) {
  let prev = null;
  let curr = head;

  while (curr !== null) {
    const nextNode = curr.next;
    curr.next = prev;
    prev = curr;
    curr = nextNode;
  }

  return prev;
}
```

**Trace:** `1→2→3→4→null`. `prev=null, curr=1`: save `nextNode=2`, `1.next=null`, `prev=1`, `curr=2`. `prev=1, curr=2`: save `nextNode=3`, `2.next=1`, `prev=2`, `curr=3`. `prev=2, curr=3`: save `nextNode=4`, `3.next=2`, `prev=3`, `curr=4`. `prev=3, curr=4`: save `nextNode=null`, `4.next=3`, `prev=4`, `curr=null` → loop ends. Return `prev=4`. Walking from `4`: `4→3→2→1→null`. ✓ Matches exactly.

**Complexity:** O(n) time, O(1) space.

**Edge cases:**
- **Empty list** (`head = null`) → loop never runs, returns `null` — correctly "reverses" an empty list into an empty list.
- **Single node** → loop runs once, `next` stays `null`, returns the same node unchanged — correct, since reversing one element is a no-op.

---

## Problem 2: Detect Cycle

**Problem statement:** Given the head of a linked list, determine whether it contains a cycle — some node's `next` eventually points back to a node already visited, instead of ending at `null`.

**Approach (Floyd's Cycle Detection — "tortoise and hare"):** two pointers, `slow` moving 1 step at a time and `fast` moving 2. If there's a cycle, `fast` eventually laps `slow` and they land on the same node. If there's no cycle, `fast` (or `fast.next`) hits `null` first.

```js
function hasCycle(head) {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;

    if (slow === fast) {
      return true;
    }
  }

  return false;
}
```

**Trace (cyclic):** nodes `A→B→C→D→B` (D loops back to B). `slow=A,fast=A`. Step 1: `slow=B`, `fast=C` (not equal). Step 2: `slow=C`, `fast=B` (not equal). Step 3: `slow=D`, `fast=D` → equal → returns `true`. ✓

**Trace (no cycle):** `A→B→C→null`. Step 1: `slow=B`, `fast=C` (not equal). Loop check: `fast.next` is `null` → loop exits → returns `false`. ✓ (The `fast.next !== null` check prevents ever reading `.next` off of `null`.)

**Complexity:** O(n) time, O(1) space — versus a `Set`-based "have I seen this node?" approach (see [Hashing](03-hashing.md)), which is also O(n) time but O(n) *space*.

**Edge cases:**
- **Empty list** (`head = null`) → loop condition fails immediately, returns `false`.
- **Single node, no self-loop** → `fast.next` is `null`, loop never executes, returns `false`.
- **Single node pointing to itself** → loop runs once, `slow` and `fast` both land back on the same node, correctly returns `true`.

---

## Problem 3: Merge Two Sorted Lists

**Problem statement:** Given the heads of two sorted singly linked lists, merge them into one sorted list by **re-wiring the existing nodes** (no new nodes for the data), and return the merged head.

```text
Input:  list1 = 1 → 2 → 4,  list2 = 1 → 3 → 4
Output: 1 → 1 → 2 → 3 → 4 → 4
```

**Brute force:** copy all values into an array, sort, and rebuild a list — O((n+m) log (n+m)) time and O(n+m) space, and it throws away the fact that both inputs are *already sorted*.

**Approach (dummy head + tail splice):** keep a `tail` pointer to the end of the merged list built so far. At each step, compare the two front nodes, attach the smaller one to `tail`, and advance that list. When one list runs out, attach the entire remainder of the other — it's already sorted. A **dummy (sentinel) head** removes the "is this the first node?" special case entirely; the answer is `dummy.next`. This is the two-list zip at the heart of merge sort ([Sorting and Searching](06-sorting-and-searching.md)) and generalizes to k lists with a heap ([Heaps and Priority Queues](11-heaps-and-priority-queues.md)).

```js
function mergeTwoLists(list1, list2) {
  const dummy = new ListNode(0); // sentinel: avoids special-casing the first node
  let tail = dummy;

  while (list1 !== null && list2 !== null) {
    if (list1.val <= list2.val) {
      tail.next = list1;
      list1 = list1.next;
    } else {
      tail.next = list2;
      list2 = list2.next;
    }
    tail = tail.next;
  }

  tail.next = list1 !== null ? list1 : list2; // splice in whatever's left
  return dummy.next;
}
```

**Trace:** `1→2→4` and `1→3→4`. Compare `1 <= 1` → take list1's `1`. Compare `2 <= 1`? no → take list2's `1`. Compare `2 <= 3` → take `2`. Compare `4 <= 3`? no → take `3`. Compare `4 <= 4` → take list1's `4`. `list1` is now empty → splice list2's remaining `4`. Result: `1→1→2→3→4→4`. ✓

**Complexity:** O(n + m) time (each node is visited exactly once), O(1) extra space (only pointers; nodes are reused).

**Edge cases:**
- **Either list empty** → the `while` never runs; the splice line returns the other list unchanged.
- **Both empty** → returns `null` (`dummy.next` was never assigned past `null`).
- **Ties** — using `<=` takes from `list1` on equal values, which keeps the merge **stable** (original relative order preserved); the same detail matters in merge sort.

---

## Problem 4: Middle of the Linked List

**Problem statement:** Given the head of a singly linked list, return its middle node. If the list has an even number of nodes, return the **second** of the two middle nodes.

```text
Input:  1 → 2 → 3 → 4 → 5
Output: the node with value 3

Input:  1 → 2 → 3 → 4 → 5 → 6
Output: the node with value 4
```

**Brute force:** two passes — count the nodes (`n`), then walk `Math.floor(n / 2)` steps from the head. O(n) time, O(1) space, perfectly correct — the fast/slow version just does it in one pass.

**Approach (fast/slow pointers):** the same tortoise-and-hare setup as cycle detection, used for *positioning* instead of *meeting*: `fast` moves two steps for every one of `slow`'s, so when `fast` reaches the end, `slow` is at the midpoint.

```js
function middleNode(head) {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
  }

  return slow;
}
```

**Trace (odd):** `1→2→3→4→5` → step 1: `slow=2`, `fast=3`; step 2: `slow=3`, `fast=5`; `fast.next` is `null` → stop → returns node `3`. ✓
**Trace (even):** `1→2→3→4→5→6` → `slow=2/fast=3`, `slow=3/fast=5`, `slow=4/fast=null` → stop → returns node `4` (the second middle). ✓

**Complexity:** O(n) time, O(1) space.

**Edge cases:**
- **Single node** → loop never runs, returns the head — the middle of a 1-element list is itself.
- **Need the *first* middle on even lengths?** Change the loop condition to stop one step earlier (`fast.next !== null && fast.next.next !== null`) — confirm which convention the interviewer wants.
- **The same gap idea answers "Nth node from the end":** advance one pointer `n` steps first, then move both until the lead pointer hits the end — worked out in Problem 5 below.

---

## Problem 5: Remove Nth Node From End of List

**Problem statement:** Given the head of a singly linked list and an integer `n` (`1 ≤ n ≤ length`), remove the `n`th node from the **end** and return the head.

```text
Input:  head = 1 → 2 → 3 → 4 → 5, n = 2
Output: 1 → 2 → 3 → 5
```

**Brute force:** two passes — count the length `len`, then walk to the node at index `len − n − 1` and re-wire it. O(n) time and O(1) space, correct, but it needs a special case when the head itself is removed (`len === n`).

**Approach (two pointers with a fixed gap + dummy head):** a singly linked list can't walk backwards, but the *distance* from the end can be measured by a second pointer. Put a **dummy head** in front of the list, then send `lead` forward `n` steps. Now `lead` and `trail` (still on the dummy) are exactly `n` nodes apart. Advance both until `lead.next` is `null` — `lead` is then on the last node, so `trail` is on the node just **before** the one to delete. Skip it with `trail.next = trail.next.next`. The dummy makes removing the real head (`n === length`) the same code path as any other removal; the answer is `dummy.next`.

```js
function removeNthFromEnd(head, n) {
  const dummy = new ListNode(0, head);
  let lead = dummy;
  let trail = dummy;

  for (let i = 0; i < n; i++) {
    lead = lead.next; // open a gap of n nodes
  }
  while (lead.next !== null) {
    lead = lead.next;
    trail = trail.next;
  }

  trail.next = trail.next.next; // unlink the target
  return dummy.next;
}
```

**Trace:** `1→2→3→4→5`, `n = 2`; `dummy→1→2→3→4→5`. Gap-opening loop: `lead` goes `dummy → 1 → 2`, so `lead=2`, `trail=dummy`. Then: `lead.next` is `3` → `lead=3, trail=1`; `lead.next` is `4` → `lead=4, trail=2`; `lead.next` is `5` → `lead=5, trail=3`; `lead.next` is `null` → stop. `trail` is `3`, so `trail.next = 3.next.next` re-points `3` to `5`, dropping `4`. Result: `1→2→3→5`. ✓ (Removing the head: `n = 5` leaves `trail` on the dummy, so `dummy.next = 2` and the answer is `2→3→4→5`.)

**Complexity:** O(n) time in a single pass (the pointers together walk about `n + (length − n)` steps), O(1) space.

**Edge cases:**
- **`n === length`** (remove the head) → `trail` never leaves the dummy; `dummy.next` becomes the old second node. Returning `head` here would be wrong — return `dummy.next`.
- **Single node, `n = 1`** → the result is `null`.
- **`n > length`** is outside the contract — `lead` runs off the end and the gap loop throws a `TypeError` on `null.next`; validate first if the input is untrusted.
- **`n = 1`** (remove the tail) → `lead` stops one node ahead of `trail`'s target; works with no special case.

---

## Problem 6: Linked List Cycle II (Find the Cycle's Start)

**Problem statement:** Given the head of a linked list, return the **node where the cycle begins**, or `null` if there is no cycle. Don't modify the list.

```text
Input:  3 → 2 → 0 → −4 → (back to 2)
Output: the node with value 2
```

**Brute force:** walk the list storing every visited node in a `Set`; the first node you see twice is the cycle start. O(n) time, **O(n) space**.

**Approach (Floyd's, phase two):** run the tortoise-and-hare from [Problem 2](#problem-2-detect-cycle) until `slow` and `fast` meet inside the cycle. Then put a **new pointer `entry` at the head** and advance `entry` and `slow` **one step at a time**; the node where they collide is the cycle start.

**Why it works.** Let `a` be the number of steps from the head to the cycle start, `L` the cycle length, and `b` the number of steps from the cycle start forward to the meeting point (`0 ≤ b < L`; in the special case `a = 0` the pointers begin together and first meet after one full lap, so take `b = L`).
- When they meet, `slow` has walked `a + b` steps — it can't have completed a lap first (for `a > 0`): once `slow` enters the cycle the gap to `fast` is under `L` and closes by 1 per iteration, so they meet in fewer than `L` more steps.
- `fast` walked twice as far, `2(a + b)`, and it is at the same node, so the extra distance is a whole number of laps: `2(a + b) − (a + b) = k·L` for some integer `k ≥ 1`. Hence **`a + b = k·L`**, i.e. `b = k·L − a`.
- The meeting point is `F = L − b` steps *short of* the cycle start (going forward around the cycle), so `F = L − (k·L − a) = a − (k − 1)·L`, i.e. **`a = F + (k − 1)·L`**.
- So walking `a` steps from the meeting point means going `F` steps to the cycle start and then `k − 1` full laps — you end up exactly at the start. Meanwhile `entry` walks `a` steps from the head and *also* lands on the start. Both move one step per iteration, so they first coincide exactly there.

```js
function detectCycle(head) {
  let slow = head;
  let fast = head;

  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;

    if (slow === fast) {
      let entry = head;
      while (entry !== slow) {
        entry = entry.next;
        slow = slow.next;
      }
      return entry;
    }
  }

  return null;
}
```

**Trace:** `3→2→0→−4→2…` (so `a = 1`, `L = 3`). Phase one: `slow=fast=3`; step 1: `slow=2`, `fast=0`; step 2: `slow=0`, `fast=2`; step 3: `slow=−4`, `fast=−4` → meet at `−4`. Here `b = 2` (from `2` forward: `2→0→−4`), `a + b = 3 = 1·L`, so `k = 1` ✓. Phase two: `entry=3`, `slow=−4`; one step each → `entry=2`, `slow=2` (since `−4.next` is `2`) → equal → return the node with value `2`. ✓

**Complexity:** O(n) time — phase one is at most `a + L` steps for `slow`, phase two is `a` steps; O(1) space.

**Edge cases:**
- **No cycle / empty list** → `fast` reaches `null`, returns `null`.
- **Cycle starts at the head** (`a = 0`) → `entry` equals `slow` immediately, returns the head.
- **Self-loop** (`node.next === node`) → returns that node.
- **Do not compare `val`s** — duplicates are common; compare node identity (`===`).

---

## Doubly Linked Lists and Sentinel Nodes

A **doubly linked list** adds a `prev` pointer to every node. The cost is one extra pointer per node and double the re-wiring per edit; the payoff is **O(1) removal of a node you already hold** (no need to walk from the head to find its predecessor) and backwards traversal. That single property is why the classic **LRU cache** pairs a hash map with a doubly linked list — the map jumps straight to a node, the list moves it to the front in O(1) (a full LRU implementation lives in [javascript/09](../javascript/09-coding-challenges-polyfills-and-output-prediction.md)).

Two implementation habits remove most linked-list bugs:

- **Sentinel (dummy) nodes** — a permanent fake `head` (and `tail`, for doubly linked lists) means "empty list", "first node", and "last node" stop being special cases; every real node always has a neighbor on both sides.
- **Draw the pointers before coding.** Every operation is a fixed sequence of reads and writes; the order matters (save before you overwrite — the same lesson as Problem 1's `nextNode`).

```js
class DoublyLinkedNode {
  constructor(val) {
    this.val = val;
    this.prev = null;
    this.next = null;
  }
}

// O(1) unlink of a node you already hold — the whole point of `prev`
function unlink(node) {
  node.prev.next = node.next;
  node.next.prev = node.prev;
  node.prev = null;
  node.next = null;
}
```

---

## Recognizing Linked List Problems

1. **Changing the direction of links** (reverse all or part of a list) → walk once with `prev`/`curr`/`next`, saving the forward link before overwriting it.
2. **Detecting a cycle, a midpoint, or "the Nth node from the end"** → two pointers at different speeds (or at a fixed gap) — the linked-list-specific cousin of [Two Pointers](04-two-pointers.md). Where the cycle *starts* is Floyd's second phase (Problem 6).
3. **Combining or splitting sorted lists** → a dummy head plus a tail pointer, splicing existing nodes instead of allocating new ones.
4. **"O(1) removal / move-to-front" requirements** (LRU-style designs) → a doubly linked list, usually paired with a hash map for O(1) node lookup.
5. **A `Set` of visited nodes** solves most of these too, trading O(n) space for simpler code — know both, but lead with the O(1)-space pointer trick.

---

## Common Mistakes and Pitfalls

1. **Overwriting `next` before saving it** — `curr.next = prev` first strands the rest of the list; save `const nextNode = curr.next` before any re-wiring.
2. **Dereferencing `null` in fast/slow loops** — the guard must be `fast !== null && fast.next !== null`, in that order (`&&` short-circuits); `fast.next.next` is only safe once both checks pass.
3. **Special-casing the head instead of using a dummy node** — removing or inserting at the front is the #1 source of bugs; use a dummy and return `dummy.next` (not the original `head`, which may have been removed).
4. **Off-by-one in the gap for "Nth from the end"** — with a dummy, advance `lead` exactly `n` steps and stop when `lead.next === null`, so `trail` ends on the node *before* the target; stopping on `lead === null` lands `trail` on the target itself, which a singly linked list can't unlink (there's no `prev`).
5. **Comparing values instead of nodes** — cycle checks and "same node" checks must use identity (`===` on nodes); duplicate `val`s make `slow.val === fast.val` report cycles that don't exist.
6. **Leaving a stale `next` behind** — when you reverse, split, or splice part of a list, the old tail's `next` still points into the list unless you set it to `null`, which silently creates a cycle or a duplicated tail.
7. **Forgetting that merge reuses the input nodes** — `mergeTwoLists` re-wires the originals, so `list1` and `list2` are no longer valid lists afterward; copy first if the caller still needs them.

---

## Rapid-Fire Interview Q&A

**Q: Why save `curr.next` into a temporary variable before reversing the link?**
Once `curr.next` is overwritten to point backward, the original forward link is gone — without saving it first, there'd be no way to reach the rest of the list to keep reversing it.

**Q: Why does the fast pointer move 2 steps instead of 3 or more?**
Moving 2 steps keeps the gap between `fast` and `slow` shrinking by exactly 1 node per iteration once both are inside the cycle, guaranteeing they meet. Any fixed step size larger than `slow`'s would eventually work too, but 2 is the simplest choice.

**Q: What's the trade-off between the two-pointer cycle check and a `Set`-based one?**
`Set`-based: O(n) space, store every visited node, check membership each step. Two-pointer (Floyd's): O(1) space, same O(n) time — the preferred solution whenever it's available.

**Q: Why start Merge Two Sorted Lists with a dummy node?**
Without it, attaching the very first node is a special case ("is the merged list still empty?") that doubles the branching. The dummy guarantees `tail` always points at a real node, and the answer is just `dummy.next`.

**Q: When is a doubly linked list worth the extra pointer per node?**
When you need O(1) removal or repositioning of a node you already have a reference to — the signature requirement of an LRU cache — or backwards traversal. If you only ever walk forward from the head, the `prev` pointers are dead weight.

---

## Senior-Level Interview Scenarios

### S1. "A teammate proposes a hand-written linked list for a hot-path collection of a million items because 'inserts are O(1)'. Do you approve it?"
Usually not. Big-O hides constants: array elements sit contiguously, so traversal is prefetch- and cache-friendly, while every list node is a separate heap object that must be reached by pointer chasing and adds per-node memory and garbage-collector work. O(1) insertion only counts if you *already hold* the node; finding it is still O(n). A list earns its place when you keep node references and splice or unlink in the middle often (LRU-style designs), or need stable references while neighbours change. If it's just a FIFO, use an array with a head index. I'd decide with a benchmark on realistic sizes and access patterns, not on asymptotics alone.

### S2. "Design an LRU cache. What would you actually ship, and how do you prove it correct?"
The textbook answer is a hash map plus a doubly linked list with sentinels. In JavaScript, a `Map` iterates in insertion order, so "delete then re-`set` on every hit; evict `map.keys().next().value` when over capacity" gives the same behaviour with far less code and fewer pointer bugs — I'd ship that unless I need per-node metadata or a custom eviction policy. Production questions come next: is capacity counted in entries or bytes, do concurrent async misses for one key need de-duplicating, and does a stale entry need a TTL? To verify, run a randomized differential test against a naive array-based model, and for the hand-rolled version assert that the map size equals the list length and every `prev`/`next` pair agrees.

### S3. "You must process a linked structure that arrives from an untrusted or possibly corrupted source. What can go wrong?"
Assume it may contain a cycle or be enormous. A plain `while (node)` loop then never terminates and takes the process with it. Options: run Floyd's check first (O(1) space, an extra pass), keep a visited `Set` (simpler, but O(n) memory), or enforce a hard step budget and reject the input when it's exceeded — often the right production answer because it also bounds work on legitimately huge input. Avoid recursive helpers on such lists: depth equals length, so a long chain overflows the call stack (see [Recursion Fundamentals](09-recursion-and-backtracking.md#recursion-fundamentals)). Tests should cover the empty list, one node, a self-loop, a cycle back to the head, and a cycle in the last node.

### S4. "Your reverse/merge helpers re-wire the caller's nodes in place. Is that acceptable in a shared library, and how do you test it?"
In-place splicing is the efficient choice but a sharp edge: the inputs stop being valid lists, and any other holder of those nodes sees them change. Document the ownership transfer, or offer a copying variant (or an immutable list with structural sharing) when callers share data. For testing, write `fromArray`/`toArray` helpers — with a step cap in `toArray`, so a bug that creates a cycle fails the test instead of hanging it — then compare results against the same operation on plain arrays across random inputs, including empty lists, duplicate values, and uneven lengths. Also assert that the last node's `next` is `null`, which catches the stale-pointer bug.

---

## Key Terms Glossary

- **Node** — one element of a linked list, holding a value and a reference to the next node.
- **Head** — the first node of a linked list; the entry point for traversal.
- **Cycle** — a list where a node's `next` eventually points back to an earlier node instead of ending in `null`.
- **Floyd's Cycle Detection (tortoise and hare)** — the fast/slow two-pointer technique for detecting a cycle in O(1) space.
- **Dummy (sentinel) node** — a permanent placeholder node that guarantees every real node has a neighbor, eliminating empty-list and first/last-node special cases.
- **Doubly linked list** — a list whose nodes carry both `next` and `prev` pointers, buying O(1) removal of a held node at the cost of extra memory and re-wiring.

---

## Related Topics

- [Two Pointers](04-two-pointers.md) — fast/slow and fixed-gap pointers are the linked-list form of the same idea.
- [Queues and Deques in JavaScript](08-stacks-and-queues.md#queues-and-deques-in-javascript) — when you only need FIFO, an array with a head index beats a hand-rolled list.
- [Recursion Fundamentals](09-recursion-and-backtracking.md#recursion-fundamentals) — recursive list algorithms use call-stack space proportional to length.
- [Tree Terminology and the TreeNode Class](10-trees-and-binary-search-trees.md#tree-terminology-and-the-treenode-class) — a tree node is a list node with more than one outgoing pointer.
- [Problem 3: Merge K Sorted Lists](11-heaps-and-priority-queues.md#problem-3-merge-k-sorted-lists) — extends this chapter's merge using a heap.
- [Cycle Detection and Topological Sorting](12-graphs.md#cycle-detection-and-topological-sorting) — cycle detection generalizes from a single `next` pointer to arbitrary graphs.
- [Data Structures and Patterns: EventEmitter, LRU, Store, Observable](../javascript/09-coding-challenges-polyfills-and-output-prediction.md#8-data-structures-and-patterns-eventemitter-lru-store-observable) — the full LRU cache implementation.

---

## Further Reading

- [MDN: Default parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters)
