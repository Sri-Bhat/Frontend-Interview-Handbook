# Stacks and Queues

> Stack is a different kind of pattern than [Sliding Window](05-sliding-window.md) and [Two Pointers](04-two-pointers.md): those were "two indices moving through an array" tricks that avoided a second data structure. Stack is the opposite move — it deliberately brings back a simple data structure, because the problem itself is structured around "the most recently seen unresolved thing" (an unmatched bracket, an unprocessed operand, a value waiting to be beaten by something bigger). JavaScript has no built-in `Stack` class, but arrays' `push()`/`pop()` give you one for free, exactly like `Map`/`Set` gave [Hashing](03-hashing.md) its HashMap. This chapter covers bracket matching, the "monotonic stack" trick for next-greater-element queries, an O(1)-everything Min Stack design, and postfix expression evaluation — then flips the access order to cover **queues and deques**: how to get an O(1) FIFO queue in JavaScript (arrays' `shift()` is the trap), and the monotonic deque behind Sliding Window Maximum.

## Table of Contents

1. [Quick Summary — Stacks and Queues](#quick-summary--stacks-and-queues)
2. [Why Stacks and Queues Matter](#why-stacks-and-queues-matter)
3. [The Core Idea: Last-In-First-Out](#the-core-idea-last-in-first-out)
4. [Stack in JavaScript: What You Actually Need](#stack-in-javascript-what-you-actually-need)
5. [Problem 1: Valid Parentheses](#problem-1-valid-parentheses)
6. [Problem 2: Next Greater Element](#problem-2-next-greater-element)
7. [Problem 3: Min Stack](#problem-3-min-stack)
8. [Problem 4: Evaluate Postfix Expression](#problem-4-evaluate-postfix-expression)
9. [Queues and Deques in JavaScript](#queues-and-deques-in-javascript)
10. [Problem 5: Sliding Window Maximum](#problem-5-sliding-window-maximum)
11. [Problem 6: Largest Rectangle in Histogram](#problem-6-largest-rectangle-in-histogram)
12. [The General Approach: How To Solve Any Stack Problem](#the-general-approach-how-to-solve-any-stack-problem)
13. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
14. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
15. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
16. [Key Terms Glossary](#key-terms-glossary)
17. [Related Topics](#related-topics)
18. [Further Reading](#further-reading)

---

## Quick Summary — Stacks and Queues

| Signal in the problem statement | What it tells you | Core technique |
|---|---|---|
| "matching pairs" / "balanced" / "valid parentheses" | Each closer must resolve the most recently seen, still-unmatched opener | Push openers; pop-and-compare on closers |
| "next greater/smaller element relative to position" | Need the answer in one linear pass, not nested comparisons | Monotonic stack of indices |
| "design a structure with getMin()/getMax() in O(1)" | Need historical info available instantly, not recomputed on demand | A second stack running in lockstep with the first |
| "evaluate postfix / RPN expression" | Operands must wait until their operator shows up, in the right order | Numbers pushed; operators pop two and push the result |
| "process in arrival order" / level-by-level traversal | First-In-First-Out access — a queue | Index-pointer queue (never `shift()` in a loop) |
| "max/min of every window of size k" | Need the window's extreme in O(1) as it slides | Monotonic deque of indices (head pointer, not `shift()`) |
| "largest rectangle / widest span where each element is the minimum" | Each bar needs its nearest smaller neighbour on both sides | Increasing monotonic stack of indices + a sentinel `0` bar |

The one-sentence version: **whenever a problem needs to remember "the most recent unresolved thing" and resolve it in last-in-first-out order, a Stack replaces what would otherwise be recursion or a nested loop, in O(n) time.**

---

## Why Stacks and Queues Matter

- It introduces a genuinely new data structure, rather than another pointer/index trick layered onto an array — a contrast with Sliding Window and Two Pointers, which were both "two indices, different movement rules" over the same array.
- Like the earlier pattern chapters, JavaScript needs no special syntax for it — arrays' `push()`/`pop()` *are* the stack, the same "no new tools, just a disciplined way of using what you already know" lesson as `Map`/`Set` were for HashMap.
- It shows up anywhere "matching", "undoing", or "resolving something in reverse-chronological order" appears: parsing/matching brackets, undo history, expression evaluation, and — in its "monotonic stack" variant — any "next element that satisfies some condition" query that would otherwise need nested loops.

---

## The Core Idea: Last-In-First-Out

A Stack only allows two operations at one end (the "top"): add an element (`push`), or remove the most recently added element (`pop`). That's **Last-In-First-Out (LIFO)** — the opposite of a Queue's First-In-First-Out (FIFO). Both operations are O(1), because nothing before the top ever needs to move.

A **monotonic stack** is the same structure used with one extra rule: before pushing a new value, pop off anything already on the stack that would break a chosen order (strictly increasing, or strictly decreasing). This turns an apparent nested loop (for each element, scan for its "next greater" partner) into a single pass, because every element is pushed exactly once and popped at most once:

```text
Brute force "next greater":   for each element, scan every element to its right     →  O(n²)
Monotonic stack:               each element is pushed once, popped at most once      →  O(n)
```

---

## Stack in JavaScript: What You Actually Need

| Operation | Array method | Complexity |
|---|---|---|
| Push (add to top) | `arr.push(value)` | O(1) |
| Pop (remove from top) | `arr.pop()` | O(1) |
| Peek (look at top without removing) | `arr.at(-1)` | O(1) |
| Is empty | `arr.length === 0` | O(1) |

Both `arr.pop()` and `arr.at(-1)` return `undefined` on an empty array rather than throwing — convenient, but it means a bug (one pop too many) fails silently instead of crashing. Add an explicit empty check if that distinction matters for correctness.

---

## Problem 1: Valid Parentheses

**Problem statement:** Given a string containing only the characters `(`, `)`, `{`, `}`, `[`, `]`, determine if the brackets are balanced — every opening bracket is closed by the same type of bracket, in the correct order.

```text
Input:  s = "({[]})"
Output: true
```

**Brute force:** repeatedly find and remove an innermost matched pair (e.g. `"()"`, `"{}"`, `"[]"`) from the string until no more can be removed, then check if the string is empty — O(n²) due to repeated scanning and string rebuilding.

**Stack approach:** push every opening bracket onto a stack. On a closing bracket, pop the stack and check that it matches the expected opener for that closer. A counter alone can't do this — it would only tell you *how many* of each bracket are unmatched, not in what *order* they must close, so something like `"([)]"` (one of each bracket, but incorrectly nested) would slip past a counter-based check. A stack enforces order because popping always returns the *most recently opened* bracket, which is exactly the one that must close next.

```js
function isValidParentheses(s) {
  const stack = [];
  const pairs = { ')': '(', ']': '[', '}': '{' };

  for (const char of s) {
    if (char === '(' || char === '[' || char === '{') {
      stack.push(char);
    } else {
      if (stack.pop() !== pairs[char]) {
        return false;
      }
    }
  }

  return stack.length === 0;
}
```

**Trace:** `"({[]})"` → `(` push → `[(]`. `{` push → `[(,{]`. `[` push → `[(,{,[]`. `]` closes: pop `[`, matches `pairs[']']` → ok, stack `[(,{]`. `}` closes: pop `{`, matches `pairs['}']` → ok, stack `[(]`. `)` closes: pop `(`, matches `pairs[')']` → ok, stack `[]`. End of string, `stack.length === 0` → `true`. ✓

**Complexity:** O(n) time (one pass), O(n) space (worst case, an all-opener string like `"((((("`).

**Edge cases:**
- **Empty string** → loop never runs, stack stays empty → returns `true` (vacuously balanced).
- **Closing bracket with nothing open**, e.g. `")"` → `stack.pop()` on an empty array returns `undefined`; `undefined !== pairs[')']` (`'('`) → correctly returns `false`, no crash.
- **Unmatched opener left over**, e.g. `"("` → stack ends with length `1`, not `0` → correctly returns `false`.
- This solution assumes the string contains **only** bracket characters (the classic framing of this problem, matching the example given). If other characters can appear, skip them explicitly rather than letting them fall through unhandled — as written, any other character takes the "closer" branch, so `"(a)"` returns `false` but `"a"` and `"()a"` return `true`.

---

## Problem 2: Next Greater Element

**Problem statement:** Given an array of integers, for each element find the next element to its right that is strictly greater. If none exists, use `-1`.

```text
Input:  nums = [2, 1, 2, 4, 3]
Output: [4, 2, 4, -1, -1]
```

**Brute force:** for each element, scan every element to its right looking for the first greater one — O(n²).

**Stack approach (monotonic, decreasing):** keep a stack of *indices* whose "next greater" hasn't been found yet; the values at those indices stay in decreasing order from bottom to top. For each new element, pop off any index whose value is smaller than the current element (the current element *is* its next greater), recording the answer for each popped index. Then push the current index.

```js
function nextGreaterElement(nums) {
  const result = new Array(nums.length).fill(-1);
  const stack = []; // indices; values stay in decreasing order, bottom to top

  for (let i = 0; i < nums.length; i++) {
    while (stack.length > 0 && nums[i] > nums[stack.at(-1)]) {
      const idx = stack.pop();
      result[idx] = nums[i];
    }
    stack.push(i);
  }

  return result;
}
```

**Trace:** `[2,1,2,4,3]` → `i=0`(2): stack empty, push → `[0]`. `i=1`(1): `1 > nums[0]=2`? no → push → `[0,1]`. `i=2`(2): `2 > nums[1]=1`? yes → pop `1`, `result[1]=2`, stack `[0]`; `2 > nums[0]=2`? no (not *strictly* greater) → push → `[0,2]`. `i=3`(4): `4 > nums[2]=2`? yes → pop `2`, `result[2]=4`, stack `[0]`; `4 > nums[0]=2`? yes → pop `0`, `result[0]=4`, stack `[]` → push → `[3]`. `i=4`(3): `3 > nums[3]=4`? no → push → `[3,4]`. End: indices `3` and `4` stay `-1` (already initialized). Final: `[4, 2, 4, -1, -1]`. ✓

**Complexity:** O(n) time — each index is pushed once and popped at most once, so the `while` loop runs at most `n` times total across the whole run, not per outer iteration. O(n) space for the stack and result.

**Edge cases:**
- **Empty array** → loop never runs, returns `[]`.
- **Strictly decreasing input** (e.g. `[5,4,3,2,1]`) → nothing is ever popped, every result stays `-1` — correct, since nothing to the right is ever greater.
- **Strictly increasing input** (e.g. `[1,2,3,4]`) → every element pops the one before it immediately; only the last index is left unresolved (`-1`).
- **Duplicate values** → the comparison is strict (`>`, not `>=`), so an equal value never resolves another equal value — only a genuinely larger one does.

---

## Problem 3: Min Stack

**Problem statement:** Design a stack that supports `push(val)`, `pop()`, `top()` (peek), and `getMin()` — all in O(1) time.

```text
push(-2); push(0); push(-3);
getMin(); // -3
pop();
top();    // 0
getMin(); // -2
```

**Brute force:** scan the entire stack to find the minimum every time `getMin()` is called — O(n) per call instead of O(1).

**Stack approach:** keep a second stack (`minStack`) in lockstep with the main one. Every `push` also pushes the *minimum so far* onto `minStack` — not just when a new minimum is found, but on **every single push** — so that popping the main stack and popping `minStack` together always leaves the correct previous minimum on top. (A single "current minimum" variable can't do this: once the minimum value is popped off, a plain variable has already forgotten what the previous minimum was.)

```js
class MinStack {
  #stack = [];
  #minStack = [];

  push(val) {
    this.#stack.push(val);
    const currentMin = this.#minStack.length === 0
      ? val
      : Math.min(val, this.#minStack.at(-1));
    this.#minStack.push(currentMin);
  }

  pop() {
    this.#minStack.pop();
    return this.#stack.pop();
  }

  top() {
    return this.#stack.at(-1);
  }

  getMin() {
    return this.#minStack.at(-1);
  }
}
```

**Trace:** `push(-2)`: `stack=[-2]`; `minStack` empty so `currentMin=-2` → `minStack=[-2]`. `push(0)`: `stack=[-2,0]`; `min(0,-2)=-2` → `minStack=[-2,-2]`. `push(-3)`: `stack=[-2,0,-3]`; `min(-3,-2)=-3` → `minStack=[-2,-2,-3]`. `getMin()` → `-3`. ✓ `pop()`: removes `-3` from both → `stack=[-2,0]`, `minStack=[-2,-2]`. `top()` → `0`. ✓ `getMin()` → `-2`. ✓ (All four expected results match.)

**Complexity:** O(1) time for every operation. O(n) space — two parallel stacks instead of one, still O(n) overall.

**Edge cases:**
- **Duplicate minimums** — e.g. pushing `-3` twice: `minStack` gets a `-3` entry for *each* push, so popping one `-3` still leaves the other `-3` on top of `minStack`, and `getMin()` keeps returning `-3` correctly until both copies are popped. This is precisely why `minStack` is updated on every push rather than conditionally.
- **Operations on an empty stack** — `pop()`, `top()`, and `getMin()` all return `undefined` rather than throwing (per `Array.prototype.pop()`/`at()` behavior); decide if that's acceptable or if it should throw a descriptive error instead.
- Uses private class fields (`#stack`, `#minStack`) so the two internal arrays can't be mutated from outside the class — writing `s.#stack` outside the class body is a `SyntaxError` at parse time (a `TypeError` only arises inside the class, when `#stack` is read from an object that doesn't have it).

---

## Problem 4: Evaluate Postfix Expression

**Problem statement:** Given a postfix (Reverse Polish Notation) expression as an array of tokens — numbers and the operators `+ - * /` — evaluate it. In postfix, every operator comes *after* its operands, so no parentheses or precedence rules are needed.

```text
Input:  tokens = ["4", "13", "5", "/", "+"]
Output: 6                       // 4 + (13 / 5) = 4 + 2 = 6 (integer division, truncated)
```

**Brute force:** convert back to infix (inserting parentheses) and use a general expression parser — unnecessarily complex for something a stack solves directly in one pass.

**Stack approach:** push numbers onto the stack as they're seen. On an operator, pop the two most recent operands, apply the operator, and push the result back. Order matters for non-commutative operators (`-`, `/`): the **first** value popped is the right-hand operand (it appeared *second*, closer to the operator); the **second** value popped is the left-hand operand.

```js
function evaluatePostfix(tokens) {
  const stack = [];
  const operators = new Set(['+', '-', '*', '/']);

  for (const token of tokens) {
    if (operators.has(token)) {
      const b = stack.pop(); // right-hand operand (appeared second)
      const a = stack.pop(); // left-hand operand (appeared first)
      switch (token) {
        case '+': stack.push(a + b); break;
        case '-': stack.push(a - b); break;
        case '*': stack.push(a * b); break;
        case '/': stack.push(Math.trunc(a / b)); break;
      }
    } else {
      stack.push(Number(token));
    }
  }

  return stack.pop();
}
```

`operators.has(token)` checks for an *exact* match against the Set `{'+', '-', '*', '/'}` — so a negative-number token like `"-3"` is never mistaken for the `"-"` operator, because `"-3" !== "-"`. A substring check like `token.includes('-')` would get this wrong.

**Trace:** `["4","13","5","/","+"]` → push `4` → `[4]`. push `13` → `[4,13]`. push `5` → `[4,13,5]`. `/`: `b=pop()=5`, `a=pop()=13` → `push(Math.trunc(13/5)=Math.trunc(2.6)=2)` → `[4,2]`. `+`: `b=pop()=2`, `a=pop()=4` → `push(4+2=6)` → `[6]`. Return `stack.pop()` = `6`. ✓

A second trace confirming operand order matters: `["5","2","-"]` → push `5`, push `2` → `[5,2]`. `-`: `b=pop()=2`, `a=pop()=5` → `push(5-2=3)` → `[3]`. Returns `3` (correctly `5 - 2`, not `2 - 5`).

**Complexity:** O(n) time (single pass, each stack operation O(1)). O(n) space (the stack can hold up to roughly half the tokens in the worst case — still O(n)).

**Edge cases:**
- **Single-token expression** (e.g. `["5"]`) → pushes `5`, no operator seen, returns `5` directly.
- **Division by zero** (e.g. `"13 0 /"`) → no exception: `13 0 /` gives `Infinity`, `-13 0 /` gives `-Infinity`, and `0 0 /` gives `NaN` (`Math.trunc` leaves all three unchanged) — worth guarding explicitly in production code. Likewise a malformed expression (e.g. `["1", "+"]`) silently yields `NaN` because the missing operand pops as `undefined`.
- **`Math.trunc()` truncates toward zero**, not toward negative infinity like `Math.floor()` — this matters for negative results: `Math.trunc(-2.6)` is `-2`, while `Math.floor(-2.6)` would be `-3`. Postfix/RPN evaluators conventionally truncate toward zero, so `Math.trunc()` is the correct choice here, not `Math.floor()`.

---

## Queues and Deques in JavaScript

A **queue** is the stack's mirror image: **First-In-First-Out**. Elements enter at the back and leave from the front — arrival order is processing order. Queues drive level-by-level BFS in [Trees](10-trees-and-binary-search-trees.md) and [Graphs](12-graphs.md), task scheduling, and rate-limiting designs.

The JavaScript trap: the obvious `arr.shift()` **removes from the front in O(n)** — every remaining element is re-indexed. One `shift()` is harmless; `shift()` inside a loop silently turns an O(n) algorithm into O(n²) (measured on Node 24: draining a 10⁵-element array with `shift()` took ~0.6 s, and a 10⁶-element array ~60 s). Two O(1) alternatives:

```js
// 1. Index-pointer queue — the standard interview idiom (e.g. inside BFS)
const queue = [startValue];
let head = 0;
while (head < queue.length) {
  const current = queue[head];
  head++;               // "dequeue" without moving memory
  // ... process current, queue.push(neighbors) ...
}
```

```js
// 2. Reusable O(1) queue over a Map (constant memory per entry, true removal)
class Queue {
  #items = new Map();
  #head = 0;
  #tail = 0;

  enqueue(value) {
    this.#items.set(this.#tail++, value);
  }

  dequeue() {
    if (this.size === 0) return undefined; // otherwise head overtakes tail and size goes negative
    const value = this.#items.get(this.#head);
    this.#items.delete(this.#head++);
    return value;
  }

  get size() {
    return this.#tail - this.#head;
  }
}
```

The index-pointer version trades memory (processed items linger in the array) for simplicity — the right call inside a single algorithm. The class version actually frees memory — the right call for a long-lived queue.

A **deque** (double-ended queue) allows O(1) insertion and removal at *both* ends. JavaScript has no native deque; a plain array works in interviews with the same head-pointer trick: `push`/`pop` are O(1) at the back, and "removing from the front" is just `head++`. Do **not** assume `shift()` is fine because each element leaves at most once — each `shift()` can still cost O(current length), so a deque that stays large (e.g. a decreasing input in the next problem) makes the whole run O(n·k). Measured on Node 24 with a 10⁶-element decreasing input, a `shift()`-based sliding-window maximum took ~6 s at k = 50,000 and ~30 s at k = 500,000, versus ~10 ms for the head-pointer version. The deque's killer app is the **monotonic deque**: the sliding-window cousin of Problem 2's monotonic stack.

---

## Problem 5: Sliding Window Maximum

**Problem statement:** Given an array `nums` and a window size `k`, return an array of the maximum of each contiguous window of size `k` as it slides left to right.

```text
Input:  nums = [1, 3, -1, -3, 5, 3, 6, 7], k = 3
Output: [3, 3, 5, 5, 6, 7]
```

**Brute force:** scan all `k` elements of each of the `n - k + 1` windows — O(n·k). A max-heap gets O(n log n) but needs lazy deletion of expired entries ([Heaps and Priority Queues](11-heaps-and-priority-queues.md)).

**Approach (monotonic deque):** keep a deque of **indices** whose values are strictly **decreasing** front to back — the front is always the current window's maximum. For each new element: drop the front if it slid out of the window, pop everything smaller than the new element from the back (those values can never be a future maximum — the new element is both bigger *and* newer), then push the new index. It's [Sliding Window](05-sliding-window.md)'s movement rule plus the monotonic-stack pruning from Problem 2, applied at both ends — which is exactly why it needs a deque.

```js
function maxSlidingWindow(nums, k) {
  const result = [];
  const deque = []; // indices; their values stay decreasing front → back
  let head = 0;     // deque[head] is the front; head++ is an O(1) "shift"

  for (let i = 0; i < nums.length; i++) {
    if (head < deque.length && deque[head] <= i - k) {
      head++; // front index slid out of the window
    }
    while (deque.length > head && nums[deque.at(-1)] < nums[i]) {
      deque.pop(); // dominated: smaller AND older than nums[i]
    }
    deque.push(i);
    if (i >= k - 1) {
      result.push(nums[deque[head]]);
    }
  }

  return result;
}
```

**Trace:** `[1,3,-1,-3,5,3,6,7]`, `k=3`. `i=0`(1): push → `[0]`. `i=1`(3): `nums[0]=1 < 3` → pop → push → `[1]`. `i=2`(−1): push → `[1,2]`; window complete → max `nums[1]=3`. `i=3`(−3): push → `[1,2,3]` → max `3`. `i=4`(5): front `1 <= 4-3=1` → expire it (`head++`) → live deque `[2,3]`; pop `−3`, pop `−1` (both `< 5`) → push → `[4]` → max `5`. `i=5`(3): push → `[4,5]` → max `5`. `i=6`(6): pop `3`, pop `5` → push → `[6]` → max `6`. `i=7`(7): pop `6` → push → `[7]` → max `7`. Result: `[3,3,5,5,6,7]`. ✓

**Complexity:** O(n) time — every index is pushed once and removed (from either end) at most once across the whole run, and both removals are O(1) because the front is expired by advancing `head`, not `shift()` (a `shift()`-based version is O(n·k) on inputs that keep the deque full, e.g. decreasing arrays — see the measurements above). Space: the live deque holds at most k indices, but the head-pointer array keeps expired slots, so the backing array can grow to O(n) on a decreasing input; plus the O(n − k + 1) output.

**Edge cases:**
- **`k = 1`** → every element is its own maximum; the deque never holds more than one index.
- **`k === nums.length`** → one window; the deque's front after the full pass is the global maximum.
- **Strictly decreasing input** → nothing is ever popped from the back; the front expires by index, one per step.
- **Duplicates** — the comparison is strict (`<`), so an equal value stays in the deque; popping equals (`<=`) would also be correct here, but keeping them is required in variants that track *counts* of maxima.

---

## Problem 6: Largest Rectangle in Histogram

**Problem statement:** Given an array `heights` of non-negative integers, where each element is the height of a bar of width 1 in a histogram, return the area of the largest rectangle that fits entirely inside the histogram.

```text
Input:  heights = [2, 1, 5, 6, 2, 3]
Output: 10        // the bars of height 5 and 6 (indices 2–3) form a 5 × 2 rectangle
```

**Brute force:** for every pair of bars `(i, j)`, the tallest rectangle spanning them has height `min(heights[i..j])` and width `j - i + 1` — track the running minimum while extending `j` and take the best area. O(n²) time, O(1) space; too slow for n = 10⁵ and above.

**Approach (monotonic stack with a sentinel):** the best rectangle has some bar as its limiting (shortest) bar, so for each bar we need how far it can stretch left and right before hitting a *lower* bar. Keep a stack of indices whose heights are strictly **increasing** bottom to top. When a bar `h` arrives that is **not taller** than the top, the top bar can't stretch any further right (the right boundary is the current index `i`); its left boundary is the new top of the stack after popping (the nearest lower bar to its left, or `-1` if the stack is empty), so its width is `i - left - 1`. Popping with `>=` (not `>`) also pops equal heights — the last of an equal run is later popped with the full width, so no area is lost. A **sentinel** bar of height `0` placed after the last bar forces every remaining index off the stack, so no separate cleanup loop is needed.

```js
function largestRectangleArea(heights) {
  const stack = []; // indices; heights strictly increasing, bottom to top
  let best = 0;

  for (let i = 0; i <= heights.length; i++) {
    const h = i === heights.length ? 0 : heights[i]; // sentinel bar flushes the stack
    while (stack.length > 0 && heights[stack.at(-1)] >= h) {
      const height = heights[stack.pop()];
      const left = stack.length === 0 ? -1 : stack.at(-1); // nearest lower bar on the left
      best = Math.max(best, height * (i - left - 1));
    }
    stack.push(i);
  }

  return best;
}
```

**Trace:** `[2,1,5,6,2,3]` (each pop shows `height × width`, where `width = i − left − 1`):

| `i` | `h` | pops | `best` | stack after push |
|---|---|---|---|---|
| 0 | 2 | — | 0 | `[0]` |
| 1 | 1 | idx 0 (h=2, left=−1): 2 × 1 = 2 | 2 | `[1]` |
| 2 | 5 | — | 2 | `[1,2]` |
| 3 | 6 | — | 2 | `[1,2,3]` |
| 4 | 2 | idx 3 (h=6, left=2): 6 × 1 = 6; idx 2 (h=5, left=1): 5 × 2 = 10 | 10 | `[1,4]` |
| 5 | 3 | — | 10 | `[1,4,5]` |
| 6 (sentinel) | 0 | idx 5 (h=3, left=4): 3 × 1 = 3; idx 4 (h=2, left=1): 2 × 4 = 8; idx 1 (h=1, left=−1): 1 × 6 = 6 | 10 | `[6]` |

Result: `10`. ✓ (Verified by running the code above with the pop events logged.)

**Complexity:** O(n) time — each index is pushed once and popped at most once. O(n) space for the stack (a strictly increasing input keeps every index on it).

**Edge cases:**
- **Empty array** → the loop runs once with the sentinel, nothing to pop → `0`.
- **Single bar** → popped by the sentinel with width `1 − (−1) − 1 = 1` → its own height.
- **All bars equal** (e.g. `[4,4,4,4]` → `16`) → each `>=` pops the previous equal bar, but the final one is popped by the sentinel with `left = -1` and covers the full width.
- **Strictly increasing** (`[1,2,3,4,5]` → `9`) → nothing pops until the sentinel; each bar then gets the width from its lower left neighbour to the end.
- **Strictly decreasing** (`[5,4,3,2,1]` → `9`) → every new bar pops the previous one, each with a width found from the stack below.
- **Zeros** → a `0` bar pops everything taller, and `0 × width = 0` never beats `best`; it effectively splits the histogram.

---

## The General Approach: How To Solve Any Stack Problem

1. **Identify which of the three Stack "modes" the problem needs:** a literal matching/undo stack (push openers, pop-and-check on closers), a monotonic stack (maintain increasing/decreasing order for "next greater/smaller" queries), or a design problem needing O(1) access to historical info (keep a second stack in lockstep).
2. **For matching/undo problems:** decide what goes on the stack (the opener itself? an index? a partial result?) and what triggers a pop (seeing the corresponding closer, or seeing something that "resolves" what's on top).
3. **For monotonic-stack problems:** decide the order — increasing for "next **smaller**", decreasing for "next **greater**" — and push *indices*, not values, whenever the answer needs to be written back at the original position.
4. **For "O(1) historical query" design problems:** keep a second stack that updates in lockstep with every push/pop of the first, rather than scanning the whole stack on each query.
5. **For expression evaluation:** classify each token with *exact* matching (e.g. `Set` membership), never a substring check — otherwise negative-number tokens or multi-character operators get misclassified.
6. **If processing must happen in arrival order (or level by level), it's a queue, not a stack** — and in JavaScript that means an index-pointer or Map-based queue, never `shift()` inside a loop. For "extreme of every window," combine both ends: a monotonic deque.
7. **State the complexity.** A correct Stack solution is almost always O(n) time with O(n) worst-case space (the stack can hold up to the entire input) — compare that against whatever brute-force nested loop or re-scan it replaces.
8. **Check the shared edge cases:** empty input, popping/peeking an empty stack (JavaScript returns `undefined` instead of throwing — decide if that's acceptable or needs an explicit guard), and input that's never fully resolved by the end (leftover openers, leftover monotonic entries with no "next" found).

Where [Two Pointers](04-two-pointers.md) and [Sliding Window](05-sliding-window.md) used index math specifically to *avoid* an extra data structure, Stack deliberately brings one back — because the problem's own structure (nesting, chronology, monotonic order) maps directly onto last-in-first-out access.

---

## Common Mistakes and Pitfalls

1. **Pushing values when you need positions.** In monotonic-stack problems the answer is written back at an index (Next Greater Element) or needs a width (Histogram: `i − left − 1`). A stack of values can't give you either — push indices and look the value up with `nums[stack.at(-1)]`.
2. **Wrong strictness (`>` vs `>=`).** Next Greater Element uses a strict `>` so equal values don't resolve each other; the histogram pops with `>=` so equal bars merge into one wide rectangle. Decide per problem what "equal" should do, then test with duplicates.
3. **Forgetting the leftovers after the loop.** Valid Parentheses must check `stack.length === 0` at the end (`"(("` never fails inside the loop), and the histogram needs its sentinel `0` bar — otherwise bars still on the stack are never measured.
4. **Trusting `pop()`/`at(-1)` on an empty array.** They return `undefined` instead of throwing, so a malformed postfix expression such as `["1", "+"]` quietly evaluates to `NaN`. Guard it when the input isn't guaranteed to be well formed.
5. **Updating Min Stack's `minStack` only when a new minimum appears.** With duplicate minimums, popping one copy then removes the only record of the minimum. Push the running minimum on *every* push.
6. **Using `shift()` as the dequeue operation.** Each call is O(n) in the array's length, so BFS loops and sliding-window deques silently go quadratic (measured: ~60 s to drain 10⁶ elements). Use a head index or a counter-based queue.
7. **Postfix evaluator slips.** Reversed operand order (`b` pops first), `Math.floor` instead of `Math.trunc` for negative division (`-7 / 2` must be `-3`, not `-4`), classifying tokens with `includes('-')` (misreads `"-3"` as the operator), and unguarded division by zero (`Infinity`/`NaN`, no exception).

---

## Rapid-Fire Interview Q&A

**Q: Why does Valid Parentheses need a stack instead of separate counters for each bracket type?**
Counters only tell you *how many* of each bracket are unmatched, not in what *order* they must close. `"([)]"` has exactly one of each bracket but is invalid — only a stack catches that, because popping always returns the most *recently* opened bracket, which is the one that must close next.

**Q: What makes a stack "monotonic", and why does that make Next Greater Element O(n) instead of O(n²)?**
It's kept in strictly increasing or decreasing order by popping off anything that would violate that order before pushing a new element. Because each element is pushed exactly once and popped at most once across the entire run, the total work is bounded by roughly `2n`, even though there's a `while` loop nested inside the `for` loop.

**Q: Why does Min Stack need a second stack instead of tracking one "current minimum" variable?**
A single variable can't recover after its value is popped — it has already overwritten whatever the previous minimum was. A parallel stack keeps the minimum-at-each-point-in-time, so popping both stacks together always leaves the correct previous minimum on top.

**Q: In Evaluate Postfix Expression, why does the order of popped operands matter?**
LIFO order means the first value popped is the operand that appeared *second* (closer to the operator), and the second value popped appeared *first*. Commutative operators (`+`, `*`) don't care, but `"5 2 -"` must compute `5 - 2`, not `2 - 5` — getting the pop order backwards silently flips the sign/result.

**Q: Does `arr.pop()` throw on an empty array?**
No — it returns `undefined`. Convenient (no try/catch needed), but it means popping one too many times fails silently instead of crashing, so add an explicit `.length === 0` check if that distinction matters.

**Q: Why is `arr.shift()` inside a loop a performance bug, and what's the fix?**
`shift()` re-indexes every remaining element — O(n) per call — so a BFS or queue-drain loop built on it degrades to O(n²). Keep a `head` index into the array (increment instead of removing), or use a Map-based queue with head/tail counters, for true O(1) dequeues.

**Q: How does the monotonic deque in Sliding Window Maximum differ from the monotonic stack in Next Greater Element?**
Same pruning rule (evict dominated values before pushing), but the deque also expires elements from the *front* when they slide out of the window — it needs both ends, which is precisely what makes it a deque. Both are amortized O(n) because each index enters and leaves at most once.

---

## Senior-Level Interview Scenarios

### S1. "A job queue in a long-running service grows and shrinks unpredictably. What queue do you build, and what are the failure modes?"
The head-index array is fine inside one algorithm but wrong here: consumed slots stay in the array, so memory only grows until you compact it. A `Map`-based queue (as above) frees entries as they leave; a fixed-capacity ring buffer (head index plus size, wrapping with modulo) gives O(1) operations and no allocation after start-up. The senior question is what happens when producers outrun consumers: an unbounded queue just moves the outage to out-of-memory. Pick an explicit policy — reject new work, drop the oldest, or apply backpressure to producers — and expose queue length as a metric. I'd verify with a soak test that watches heap size while the queue drains, plus unit tests for wrap-around and the empty and full boundaries.

### S2. "Product wants users to type formulas like `(a + b) * 2` into a field. How does that differ from the RPN evaluator in the interview?"
Users type infix, so you first need to convert it, classically with Dijkstra's shunting-yard algorithm: an operator stack handles precedence and parentheses, and the output is postfix, which the evaluator from Problem 4 then consumes. In production the harder parts are around the algorithm: tokenize explicitly, report malformed input with a position instead of letting `undefined` become `NaN`, cap input length and nesting depth, and define behaviour for division by zero and floating-point results. Never route user text through `eval` or `new Function` — that is code injection. Test with a table of valid and invalid expressions, and compare results against a trusted reference on random expressions.

### S3. "Design undo/redo for an editor without letting memory grow forever."
Two stacks: performing an action pushes onto `undo` and clears `redo` (a new edit invalidates the redo branch); undo moves the top item to `redo`, and redo moves it back. The memory decision is what you store. Full document snapshots are simple but expensive; storing commands or deltas (each with an inverse) is compact but needs every command to be exactly reversible. Cap history length (dropping the oldest entry means the undo stack needs deque-style removal from its bottom) and coalesce bursts such as keystrokes into one step. Test with property-style checks: for any random action sequence, N undos followed by N redos must reproduce the original state, and undoing everything must reach the initial state.

### S4. "A dashboard needs a rolling maximum over a live metric stream. What changes from the interview version?"
The monotonic deque still applies, but the window is usually defined by time, not by count, so each deque entry stores a timestamp and you expire from the front until the oldest remaining one is inside the window. Things the clean problem hides: events can arrive out of order (the deque assumes monotonic arrival — buffer or reject late data), you hold one deque per series so total memory scales with the series count, and a single step can pop many entries even though the amortized cost is O(1), which matters for latency-sensitive code. Verify against a brute-force oracle on random streams that include duplicates and strictly decreasing runs, the case that keeps the deque largest.

---

## Key Terms Glossary

- **Stack** — a Last-In-First-Out (LIFO) data structure: the most recently added element is always the first one removed.
- **LIFO (Last-In-First-Out)** — the access order a Stack guarantees, as opposed to a Queue's FIFO (First-In-First-Out).
- **Queue (FIFO)** — a First-In-First-Out structure: elements leave in arrival order; the engine behind BFS and fair scheduling.
- **Deque (double-ended queue)** — a queue allowing insertion and removal at both ends; required when elements can be evicted from either side, as in Sliding Window Maximum.
- **Monotonic deque** — a deque kept in sorted order by evicting dominated values from the back and expired indices from the front; yields the window max/min in O(1) per step.
- **Monotonic stack** — a stack deliberately kept in increasing or decreasing order by popping off any element that would violate that order before pushing a new one.
- **Amortized O(1)** — an operation that isn't O(1) on every single call, but averages out to O(1) per call across the whole run (e.g. each element in a monotonic stack is pushed once and popped at most once).
- **Reverse Polish Notation (RPN) / postfix expression** — writing expressions so every operator follows its operands (`"2 1 +"` instead of `"2 + 1"`), removing the need for parentheses or precedence rules.
- **Private class field** — a class property declared with a `#` prefix (e.g. `#stack`), accessible only from inside the class body; referencing it from outside is a `SyntaxError`.

---

## Related Topics

- [Amortized Analysis](01-complexity-analysis.md#amortized-analysis) — the argument for why each monotonic-stack/deque element is pushed and popped once.
- [Problem 8: Trapping Rain Water](04-two-pointers.md#problem-8-trapping-rain-water) — can be solved with two pointers or with a monotonic stack.
- [Sliding Window](05-sliding-window.md) — Sliding Window Maximum is the deque-backed extension of the fixed-window pattern.
- [Doubly Linked Lists and Sentinel Nodes](07-linked-lists.md#doubly-linked-lists-and-sentinel-nodes) — an alternative deque implementation with O(1) removal at both ends.
- [Recursion Fundamentals](09-recursion-and-backtracking.md#recursion-fundamentals) — an explicit stack replaces the call stack when recursion depth is a risk.
- [Problem 2: Binary Tree Level Order Traversal](10-trees-and-binary-search-trees.md#problem-2-binary-tree-level-order-traversal) — the queue-driven BFS use case.
- [BFS and DFS Templates](12-graphs.md#bfs-and-dfs-templates) — a queue gives BFS and a stack gives iterative DFS.

---

## Further Reading

- [MDN: Array.prototype.push()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)
- [MDN: Array.prototype.pop()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/pop)
- [MDN: Array.prototype.at()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/at)
- [MDN: Math.trunc()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/trunc)
- [MDN: Private elements (class fields)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_properties)
