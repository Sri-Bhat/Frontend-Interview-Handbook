# Tries and Advanced Data Structures

> These structures rarely open an interview — they arrive as the **follow-up**: you solve prefix sums, and the interviewer says "now support updates"; you solve a word lookup, and they say "now do it over a stream of prefixes." Tries, segment trees, Fenwick trees, and sparse tables are the standard answers to those escalations, and senior rounds expect you to implement at least the first two from scratch. This chapter gives full implementations of each, plus a recap of Disjoint Set Union (whose full treatment lives in [Graphs](12-graphs.md)) and a decision table for picking among them. Tries pair naturally with the DFS machinery from [Recursion and Backtracking](09-recursion-and-backtracking.md).

## Table of Contents

1. [Quick Summary — Tries and Advanced Structures](#quick-summary--tries-and-advanced-structures)
2. [When These Structures Appear in Interviews](#when-these-structures-appear-in-interviews)
3. [Trie (Prefix Tree)](#trie-prefix-tree)
4. [Segment Tree](#segment-tree)
5. [Fenwick Tree (Binary Indexed Tree)](#fenwick-tree-binary-indexed-tree)
6. [Sparse Table](#sparse-table)
7. [Disjoint Set Union — Recap](#disjoint-set-union--recap)
8. [Problem 1: Implement Trie (Prefix Tree)](#problem-1-implement-trie-prefix-tree)
9. [Problem 2: Design Add and Search Words](#problem-2-design-add-and-search-words)
10. [Problem 3: Range Sum Query — Mutable](#problem-3-range-sum-query--mutable)
11. [Problem 4: Word Search II](#problem-4-word-search-ii)
12. [Decision Table: Which Structure When](#decision-table-which-structure-when)
13. [The General Approach: How To Solve Any Advanced-Structure Problem](#the-general-approach-how-to-solve-any-advanced-structure-problem)
14. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
15. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
16. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
17. [Key Terms Glossary](#key-terms-glossary)
18. [Related Topics](#related-topics)
19. [Further Reading](#further-reading)

---

## Quick Summary — Tries and Advanced Structures

| Signal in the problem | Structure | Complexity |
|---|---|---|
| "Prefix search", "autocomplete", "starts with" | Trie | O(L) per op, L = word length |
| "Range sum/min/max **with updates**" | Segment tree | O(log n) query + update |
| "Prefix sums with point updates" | Fenwick tree | O(log n) query + update, tiny code |
| "Range min on a **static** array, many queries" | Sparse table | O(1) query after O(n log n) build |
| "Are these connected?" under merges | Disjoint Set Union | ~O(1) amortized per op |
| "Dictionary of words + wildcard / grid search" | Trie + backtracking DFS ([Problem 2](#problem-2-design-add-and-search-words), [Problem 4](#problem-4-word-search-ii)) | O(L) walk per branch |

The one-sentence version: **when a hash map can't exploit the structure of your queries — shared prefixes, ranges over indices, connectivity under merges — reach for the specialized tree that can.**

---

## When These Structures Appear in Interviews

Three recurring situations:

- **Senior/staff rounds** where the interviewer wants a from-scratch class design: "Implement a trie" is the canonical design-a-data-structure question.
- **The "now support updates" follow-up.** Prefix sums (see [Arrays and Strings](02-arrays-and-strings.md)) answer range sums in O(1) — until one `update(i, val)` forces an O(n) rebuild. Segment/Fenwick trees are the prepared answer.
- **The "now do it over a stream" follow-up.** Static preprocessing (sorting, sparse tables) stops working when data arrives incrementally; tries, heaps ([Heaps and Priority Queues](11-heaps-and-priority-queues.md)), and Fenwick trees all absorb online updates gracefully.

You don't need to memorize five implementations cold — you need the trie and one of segment/Fenwick fluently, plus enough about the others to name the right tool and sketch it.

---

## Trie (Prefix Tree)

A trie stores strings character-by-character down a tree. Each node holds **a children map and an `isEnd` flag** — that's the entire node shape:

```js
class TrieNode {
  constructor() {
    this.children = new Map(); // char -> TrieNode
    this.isEnd = false;        // a complete word terminates here
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  insert(word) {
    let node = this.root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new TrieNode());
      node = node.children.get(ch);
    }
    node.isEnd = true;
  }

  search(word) {
    const node = this._walk(word);
    return node !== null && node.isEnd;
  }

  startsWith(prefix) {
    return this._walk(prefix) !== null;
  }

  _walk(s) {
    let node = this.root;
    for (const ch of s) {
      node = node.children.get(ch);
      if (node === undefined) return null;
    }
    return node;
  }
}
```

| Operation | Time | Space |
|---|---|---|
| `insert(word)` | O(L) | O(L) new nodes worst case |
| `search(word)` | O(L) | O(1) |
| `startsWith(prefix)` | O(L) | O(1) |

**Memory trade-off vs a hash set:** a hash set answers `search` in O(L) too (hashing reads every character), but it *cannot* answer `startsWith` without scanning every stored word. The trie pays for that power with per-node overhead — one Map per character — so for exact-membership-only workloads, a `Set` is smaller and simpler. Shared prefixes partially offset the cost: "car", "card", "care" share three nodes.

**Use cases:** autocomplete and prefix search, spell-check suggestions, IP routing-style longest-prefix matching, and **Word Search II** ([Problem 4](#problem-4-word-search-ii)) — finding a dictionary of words in a letter grid by walking the trie and the grid DFS *in lockstep*, pruning any grid path the trie doesn't continue. The backtracking half of that combo is covered in [Recursion and Backtracking](09-recursion-and-backtracking.md).

---

## Segment Tree

**What it solves:** range query + point update, both in O(log n). Prefix sums give O(1) range sums but O(n) per update; a plain array gives O(1) updates but O(n) range queries. The segment tree splits the difference when you need **both** operations many times.

Each node covers an index range and stores the merge (here: sum) of its two children. Stored in a flat array: node `i` has children `2i` and `2i + 1` (1-indexed root).

```js
class SegmentTree {
  constructor(values) {
    this.n = values.length;
    this.tree = new Array(2 * this.n * 2).fill(0);
    if (this.n > 0) this._build(values, 1, 0, this.n - 1);
  }

  _build(values, node, lo, hi) {
    if (lo === hi) {
      this.tree[node] = values[lo];
      return;
    }
    const mid = (lo + hi) >> 1;
    this._build(values, 2 * node, lo, mid);
    this._build(values, 2 * node + 1, mid + 1, hi);
    this.tree[node] = this.tree[2 * node] + this.tree[2 * node + 1];
  }

  // Set values[index] = value
  update(index, value) {
    this._update(1, 0, this.n - 1, index, value);
  }

  _update(node, lo, hi, index, value) {
    if (lo === hi) {
      this.tree[node] = value;
      return;
    }
    const mid = (lo + hi) >> 1;
    if (index <= mid) this._update(2 * node, lo, mid, index, value);
    else this._update(2 * node + 1, mid + 1, hi, index, value);
    this.tree[node] = this.tree[2 * node] + this.tree[2 * node + 1];
  }

  // Sum of values[left..right] inclusive
  query(left, right) {
    return this._query(1, 0, this.n - 1, left, right);
  }

  _query(node, lo, hi, left, right) {
    if (right < lo || hi < left) return 0;      // disjoint
    if (left <= lo && hi <= right) return this.tree[node]; // fully covered
    const mid = (lo + hi) >> 1;
    return this._query(2 * node, lo, mid, left, right) +
           this._query(2 * node + 1, mid + 1, hi, left, right);
  }
}
```

| Operation | Time | Space |
|---|---|---|
| build | O(n) | O(n) tree array (~4n slots) |
| `update` | O(log n) | O(log n) recursion |
| `query` | O(log n) | O(log n) recursion |

**Range-min/max is the same skeleton with a different merge:** replace `+` with `Math.min`/`Math.max` and the disjoint-case sentinel `0` with `Infinity`/`-Infinity`. Any associative operation works. More advanced variants (lazy propagation for range *updates*) build on this exact structure.

---

## Fenwick Tree (Binary Indexed Tree)

The lighter alternative when all you need is **prefix aggregates with point updates** — typically prefix sums. Internally, index `i` (1-based) is responsible for a block of `i & -i` elements (the lowest-set-bit trick from [Bit Manipulation and Math](15-bit-manipulation-and-math.md)); both operations walk the tree by adding or stripping that bit.

```js
class FenwickTree {
  constructor(size) {
    this.n = size;
    this.tree = new Array(size + 1).fill(0); // 1-indexed
  }

  // Add delta to position index (0-based external API)
  update(index, delta) {
    for (let i = index + 1; i <= this.n; i += i & -i) {
      this.tree[i] += delta;
    }
  }

  // Sum of elements [0..index] inclusive
  prefixSum(index) {
    let sum = 0;
    for (let i = index + 1; i > 0; i -= i & -i) {
      sum += this.tree[i];
    }
    return sum;
  }

  rangeSum(left, right) {
    return this.prefixSum(right) - (left > 0 ? this.prefixSum(left - 1) : 0);
  }
}
```

| Operation | Time | Space |
|---|---|---|
| `update` | O(log n) | O(1) |
| `prefixSum` / `rangeSum` | O(log n) | O(1) |
| whole structure | — | O(n) |

**When to prefer it over a segment tree:** same asymptotics, but ~15 lines instead of ~50, a single length-(n+1) array, no recursion, and better constants. Choose the Fenwick tree whenever the operation is **invertible** (sum, XOR, count) and you only need prefix-style queries. Choose the segment tree when the merge isn't invertible (min/max — you can't subtract a prefix-min from a prefix-min) or when you need arbitrary-range semantics like range assignment.

---

## Sparse Table

**Concept:** precompute answers for every range whose length is a power of two: `table[k][i]` = answer for the range of length 2ᵏ starting at i. Any query `[l, r]` is then covered by **two overlapping power-of-two ranges**, so the merge must be **idempotent** — applying it to overlapping data must not corrupt the answer. Min, max, and GCD qualify; **sum does not** (the overlap would be double-counted).

**When it wins:** the array is **static** (no updates), queries are many, and you want true O(1) per query after an O(n log n) build. Classic fit: offline range-minimum queries.

```js
function buildSparseTable(values) {
  const n = values.length;
  const LOG = Math.floor(Math.log2(n)) + 1;
  const table = [values.slice()];
  for (let k = 1; k < LOG; k++) {
    const prev = table[k - 1];
    const row = [];
    for (let i = 0; i + (1 << k) <= n; i++) {
      row.push(Math.min(prev[i], prev[i + (1 << (k - 1))]));
    }
    table.push(row);
  }
  return table;
}

// Min of values[l..r] inclusive — O(1)
function queryMin(table, l, r) {
  const k = Math.floor(Math.log2(r - l + 1));
  return Math.min(table[k][l], table[k][r - (1 << k) + 1]);
}
```

**Complexity:** O(n log n) build time and space; O(1) per query. If the array mutates, rebuild costs are prohibitive — fall back to a segment tree.

---

## Disjoint Set Union — Recap

The full implementation (with path compression and union by rank) lives in [Graphs](12-graphs.md) — this is a half-page recap for completeness of the decision table.

**What it does:** maintains a partition of elements into disjoint groups under two operations — `find(x)` (which group is x in?) and `union(x, y)` (merge the two groups). It cannot *split* groups; merges are one-way.

**Complexity:** with path compression + union by rank, each operation is **amortized O(α(n))** — the inverse Ackermann function, which is ≤ 4 for any input that fits in the universe. In practice: near-O(1).

**When to reach for it:** dynamic connectivity ("are a and b connected after these merges?"), cycle detection in undirected graphs, Kruskal's MST, grouping accounts/emails/islands under equivalence, and "number of connected components" when edges arrive incrementally. If you're tempted to run BFS after every edge insertion, DSU is the answer.

---

## Problem 1: Implement Trie (Prefix Tree)

**Problem statement:** Design a `Trie` class supporting `insert(word)`, `search(word)` (exact word present?), and `startsWith(prefix)` (any stored word has this prefix?).

```text
Input:  insert("apple"); search("apple"); search("app"); startsWith("app"); insert("app"); search("app")
Output: —              ; true           ; false        ; true             ; —            ; true
```

**Brute force:** Keep a `Set` of words. `search` is O(L); `startsWith` must scan the entire set and check each word's prefix — O(total characters stored) per call, which is what the trie eliminates.

**Approach:** The implementation from the [Trie section](#trie-prefix-tree) above, verbatim: nodes with a children `Map` and an `isEnd` flag; all three operations walk character-by-character from the root. The only subtlety is that `search` and `startsWith` share the same walk and differ only in whether they check `isEnd` at the end.

```js
class TrieNodeP1 {
  constructor() {
    this.children = new Map();
    this.isEnd = false;
  }
}

class TrieP1 {
  constructor() {
    this.root = new TrieNodeP1();
  }

  insert(word) {
    let node = this.root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new TrieNodeP1());
      node = node.children.get(ch);
    }
    node.isEnd = true;
  }

  search(word) {
    const node = this._walk(word);
    return node !== null && node.isEnd;
  }

  startsWith(prefix) {
    return this._walk(prefix) !== null;
  }

  _walk(s) {
    let node = this.root;
    for (const ch of s) {
      node = node.children.get(ch);
      if (node === undefined) return null;
    }
    return node;
  }
}
```

**Trace:** `insert("app")` creates root → a → p → p, marks last `isEnd = true`. `search("app")`: walk a ✓, p ✓, p ✓, `isEnd` true → **true** ✓. `search("ap")`: walk succeeds but node p has `isEnd = false` → **false** ✓. `startsWith("ap")`: walk succeeds → **true** ✓. `search("apx")`: at the third step `children.get('x')` is undefined → **false** ✓.

**Complexity:** every operation is O(L) time for a word/prefix of length L; space is O(total characters inserted) worst case, less when prefixes are shared.

**Edge cases:**
- Searching before any insert → root has no children, returns false.
- Inserting the same word twice → idempotent, `isEnd` just stays true.
- A word that is a strict prefix of another ("app" vs "apple") — the `isEnd` flag is exactly what distinguishes them.

---

## Problem 2: Design Add and Search Words

**Problem statement:** Design a structure with `addWord(word)` and `search(word)`, where the search pattern may contain `.` matching any single character.

```text
Input:  addWord("bad"); addWord("dad"); search("pad"); search("bad"); search(".ad"); search("b..")
Output: —             ; —             ; false        ; true         ; true         ; true
```

**Brute force:** Store words in an array; `search` scans every stored word and does a character-by-character match with `.` wildcards — O(total stored characters) per query.

**Approach:** A trie handles literal characters in O(1) per step. A `.` means "try **every** child" — so search becomes a **DFS** over the trie: on a literal character, follow one edge; on `.`, branch into all children at this depth. The trie prunes aggressively: branches die the moment no stored word continues them.

```js
class WordNode {
  constructor() {
    this.children = new Map();
    this.isEnd = false;
  }
}

class WordDictionary {
  constructor() {
    this.root = new WordNode();
  }

  addWord(word) {
    let node = this.root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new WordNode());
      node = node.children.get(ch);
    }
    node.isEnd = true;
  }

  search(pattern) {
    return this._dfs(this.root, pattern, 0);
  }

  _dfs(node, pattern, i) {
    if (i === pattern.length) return node.isEnd;
    const ch = pattern[i];
    if (ch === '.') {
      for (const child of node.children.values()) {
        if (this._dfs(child, pattern, i + 1)) return true;
      }
      return false;
    }
    const child = node.children.get(ch);
    return child !== undefined && this._dfs(child, pattern, i + 1);
  }
}
```

**Trace:** after `addWord("bad")` and `addWord("dad")`, the root has children b and d. `search(".ad")`: i = 0 is `.` → branch to b: then 'a' ✓, 'd' ✓, `isEnd` true → **true** ✓ (never even tries the d branch). `search("b..")`: 'b' ✓; i = 1 `.` → only child a; i = 2 `.` → only child d; i = 3 = length, `isEnd` true → **true** ✓. `search("pad")`: root has no child p → **false** ✓.

**Complexity:** `addWord` is O(L). `search` is O(L) with no wildcards; with wildcards it's O(26^d · L) worst case for d dots over a lowercase alphabet — in practice far less because the trie prunes dead branches immediately. Space is O(total characters stored) plus O(L) recursion depth.

**Edge cases:**
- Pattern of all dots ("...") → explores every stored word of that exact length.
- Pattern longer than every stored word → DFS runs out of children, returns false.
- Empty pattern → returns root's `isEnd` (false unless "" was added).

---

## Problem 3: Range Sum Query — Mutable

**Problem statement:** Given an integer array, support `update(index, value)` (set `nums[index] = value`) and `sumRange(left, right)` (sum of the inclusive range), with both called many times.

```text
Input:  nums = [1, 3, 5]; sumRange(0, 2); update(1, 2); sumRange(0, 2)
Output:                 ; 9             ; —            ; 8
```

**Brute force:** Keep the raw array: `update` is O(1) but `sumRange` is O(n). Or keep prefix sums: `sumRange` is O(1) but every `update` rebuilds in O(n). With q mixed operations, either way is O(q · n) — the exact bottleneck these trees remove.

**Approach:** Both the [segment tree](#segment-tree) and the [Fenwick tree](#fenwick-tree-binary-indexed-tree) give O(log n) for both operations. We pick the **Fenwick tree** here — sums are invertible, so it's the lighter tool. One adaptation: Fenwick's natural `update` is "add delta", but the problem says "set value" — so keep a copy of the current array and translate *set* into *add (value − old)*.

```js
class NumArray {
  constructor(nums) {
    this.nums = nums.slice();
    this.n = nums.length;
    this.tree = new Array(this.n + 1).fill(0);
    for (let i = 0; i < this.n; i++) this._add(i, nums[i]);
  }

  _add(index, delta) {
    for (let i = index + 1; i <= this.n; i += i & -i) {
      this.tree[i] += delta;
    }
  }

  _prefixSum(index) {
    let sum = 0;
    for (let i = index + 1; i > 0; i -= i & -i) {
      sum += this.tree[i];
    }
    return sum;
  }

  update(index, value) {
    const delta = value - this.nums[index]; // translate "set" into "add"
    this.nums[index] = value;
    this._add(index, delta);
  }

  sumRange(left, right) {
    return this._prefixSum(right) - (left > 0 ? this._prefixSum(left - 1) : 0);
  }
}
```

**Trace:** nums = [1, 3, 5]. After build, internal tree (1-indexed): tree[1] = 1 (covers [0]), tree[2] = 4 (covers [0..1]), tree[3] = 5 (covers [2]). `sumRange(0, 2)` = prefixSum(2): i = 3 → 5, i = 3 − 1 = 2 → 5 + 4 = 9, i = 0 stop → **9** ✓. `update(1, 2)`: delta = 2 − 3 = −1; add at index 1 → i = 2: tree[2] = 3; i = 4 > n stop. `sumRange(0, 2)` = prefixSum(2): 5 + 3 = **8** ✓ (matches 1 + 2 + 5 ✓).

**Complexity:** build O(n log n) (n adds of O(log n); an O(n) build exists but isn't worth the interview time); `update` and `sumRange` O(log n) each; O(n) space.

**Edge cases:**
- `left === 0` → skip the subtraction (or define prefixSum(−1) = 0 as the code does).
- Single-element array → both ops still correct via the i & −i stepping.
- Negative values and negative deltas → fine; sums are invertible. If the question were range **min** with updates, Fenwick breaks — use the segment-tree version with `Math.min` as the merge.

---

## Problem 4: Word Search II

**Problem statement:** Given an `m × n` board of lowercase letters and a list of words, return every word that can be traced on the board through horizontally or vertically adjacent cells, using each cell at most once per word. Each word is reported once, in any order.

```text
board = [["o","a"],
         ["e","t"]]
words = ["oat", "eat", "tao", "oe"]

Output: ["oe", "oat", "tao"]    ("eat" fails: the only "e" has no adjacent "a")
```

**Brute force:** Run the classic single-word Word Search (DFS from every cell) once per word — O(k · m · n · 3^(L−1)) for k words of length up to L. Every word re-walks the same board paths from scratch, even when many words share a prefix.

**Approach:** Put all words in a trie (each terminal node stores the word itself), then run **one** DFS from every cell, walking the board and the trie in lockstep. A grid step is only taken if the current trie node has a child for that letter, so a path dies the moment no word continues it, and words sharing a prefix share the walk. Two pruning details make it fast: when a word is found, set `node.word = null` (no duplicates), and when a node ends up with no children and no word, delete it from its parent so later paths never re-enter an exhausted branch. The visited mark is a `'#'` written into the board and restored on backtrack, so the board is unchanged on return (this assumes cells are lowercase letters, never `'#'`; words are non-empty).

```js
class WSNode {
  constructor() {
    this.children = new Map();
    this.word = null; // the full word that ends here, or null
  }
}

function findWords(board, words) {
  const root = new WSNode();
  for (const word of words) {
    let node = root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new WSNode());
      node = node.children.get(ch);
    }
    node.word = word;
  }

  const rows = board.length;
  const cols = rows > 0 ? board[0].length : 0;
  const found = [];

  function dfs(r, c, parent) {
    const ch = board[r][c];
    const node = parent.children.get(ch);
    if (node === undefined) return;             // trie has no word continuing this way

    if (node.word !== null) {
      found.push(node.word);
      node.word = null;                          // report each word once
    }

    board[r][c] = '#';                           // mark visited (cells are lowercase letters)
    for (const [dr, dc] of [[1, 0], [-1, 0], [0, 1], [0, -1]]) {
      const nr = r + dr;
      const nc = c + dc;
      if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && board[nr][nc] !== '#') {
        dfs(nr, nc, node);
      }
    }
    board[r][c] = ch;                            // backtrack

    if (node.children.size === 0 && node.word === null) parent.children.delete(ch); // prune dead branch
  }

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) dfs(r, c, root);
  }
  return found;
}
```

**Trace:** the trie holds `o → {a → t (oat), e (oe)}`, `t → a → o (tao)`, `e → a → t (eat)`. Start `(0,0)` `'o'`: trie edge exists, mark visited. Down to `(1,0)` `'e'`: edge exists and it ends the word **oe** → found; `e` has no children, so it is pruned from `o`. Its neighbor `(1,1)` `'t'` has no edge under `e` → dead. Back at `(0,0)`, right to `(0,1)` `'a'` → edge; down to `(1,1)` `'t'` → ends **oat** → found; the `t`, `a` and `o` nodes are now leaves and are pruned in turn. Start `(0,1)` `'a'`: root has no `a` child → nothing. Start `(1,0)` `'e'`: edge `e` exists, but neither neighbor (`'o'`, `'t'`) continues `e → a` → no match, so **eat** is never found. Start `(1,1)` `'t'` → `(0,1)` `'a'` → `(0,0)` `'o'` ends **tao** → found. Result `["oe", "oat", "tao"]` ✓, and the board is back to `[["o","a"],["e","t"]]`.

**Complexity:** building the trie is O(W), W = total characters in all words. The search is O(m · n · 4 · 3^(L−1)) worst case for max word length L (each step has at most 3 unvisited neighbors after the first), but trie pruning cuts most of it in practice and it does **not** multiply by k. Space: O(W) for the trie plus O(L) recursion depth.

**Edge cases:**
- Empty board or empty word list → `[]`.
- Duplicate words in the list → reported once (the second insert just overwrites `node.word`).
- A word that is a prefix of another ("oe" / "oea") → both are found; `node.word = null` does not stop the DFS from continuing deeper.
- A word needing the same cell twice (e.g. "oo" on a board with a single `o`) → rejected by the `'#'` mark.
- Board cells and the board as a whole are restored after the call, even when words are found mid-path.

---

## Decision Table: Which Structure When

| Requirement | Structure |
|---|---|
| Prefix-only aggregates (sum/XOR/count), point updates | **Fenwick tree** |
| Arbitrary associative range ops (min/max/gcd), or range updates | **Segment tree** |
| Static array, idempotent query (min/max/gcd), O(1) per query | **Sparse table** |
| Connectivity under unions (merge-only grouping) | **DSU** — see [Graphs](12-graphs.md) |
| String prefixes — membership, autocomplete, wildcard search | **Trie** |

---

## The General Approach: How To Solve Any Advanced-Structure Problem

1. **Name the query/update mix first.** Static data + many queries → precompute (prefix sums, sparse table). Mixed queries and updates → segment/Fenwick. Merge-only grouping → DSU. Prefix-shaped strings → trie.
2. **Check if the operation is invertible.** Sum/XOR → Fenwick suffices. Min/max → segment tree or sparse table only.
3. **Check if the data is truly static.** One future `update` call invalidates a sparse table; ask the interviewer explicitly — it shows you know the trade-off.
4. **Start with the brute force and quantify it.** "q queries × O(n) each = O(qn); with n, q ~ 10⁵ that's 10¹⁰ — too slow, so I need O(log n) per op" is exactly the narration interviewers want (see [Complexity Analysis](01-complexity-analysis.md)).
5. **Write the smallest structure that works.** A Fenwick tree in 15 lines beats a segment tree in 50 when both apply — less code, fewer bugs, same asymptotics.
6. **Test the boundaries:** index 0, index n − 1, single-element ranges, the full range, and an update followed immediately by a query over it.

---

## Common Mistakes and Pitfalls

1. **Forgetting the `isEnd` flag** in a trie — `search("app")` wrongly returns true after inserting only "apple".
2. **Confusing Fenwick's internal 1-indexing with the external 0-based API** — the `index + 1` translation belongs in exactly one place.
3. **Feeding "set value" into a Fenwick tree built for "add delta"** without tracking the old value — the tree silently drifts from the array.
4. **Using a sparse table for sums** — the two covering ranges overlap, double-counting the middle; sparse tables need idempotent merges.
5. **Under-allocating the segment tree array** — the flat representation needs up to 4n slots, not 2n.
6. **Returning the wrong identity for the disjoint case** in segment-tree queries — `0` for sums, but `Infinity` for min; a wrong sentinel corrupts answers invisibly.
7. **Reaching for a trie when a `Set` suffices** — if there are no prefix queries, the trie is pure overhead.
8. **Rebuilding instead of updating** — if your solution calls "rebuild the prefix sums" inside a loop, that's the signal the interviewer planted; name the tree.

---

## Rapid-Fire Interview Q&A

**Q: Trie vs hash set — when does the trie earn its memory overhead?**
A: The moment you need prefix queries (`startsWith`, autocomplete, wildcard DFS). For exact membership only, a `Set` is strictly simpler and smaller.

**Q: What's the complexity of trie insert/search for a word of length L?**
A: O(L) time for both — independent of how many words are stored.

**Q: Segment tree vs Fenwick tree — how do you choose?**
A: Fenwick when the aggregate is invertible (sum/XOR/count) and queries are prefix-shaped — it's a quarter of the code. Segment tree for min/max/gcd, arbitrary range semantics, or range updates.

**Q: Why can't a Fenwick tree do range minimum?**
A: `rangeSum` works by subtracting prefix sums; min has no inverse — you can't "subtract" a prefix-min to recover an interior range's min.

**Q: Why must sparse-table operations be idempotent?**
A: A query is answered by two *overlapping* power-of-two ranges; `min(x, x) = x` makes the overlap harmless, while sum would double-count it.

**Q: What's the amortized complexity of DSU with path compression and union by rank?**
A: O(α(n)) per operation — inverse Ackermann, ≤ 4 for any practical n, effectively constant. Full implementation in [Graphs](12-graphs.md).

**Q: How does Word Search II combine a trie with backtracking?**
A: Build a trie of the dictionary, then DFS the grid while walking the trie in lockstep — any grid path the trie doesn't continue is pruned immediately, instead of searching each word separately.

**Q: How does the `.` wildcard change trie search complexity?**
A: Each dot branches into all children at that depth — worst case O(26^d · L) for d dots over lowercase letters, though pruning keeps real cases far smaller.

---

## Senior-Level Interview Scenarios

### S1. "Design the data structure behind autocomplete for millions of terms. Would you ship a Map-based trie?"
Probably not as-is. A `Map` per node costs far more memory than the characters it holds, and long single-child chains are pure overhead. Options: a **radix (compressed) trie** merges those chains; a **sorted array + binary search** finds the first term at or after the prefix, then scans while terms still start with it — compact, cache-friendly, and simple, but inserts need batch rebuilds. For ranking, storing top-K suggestions per node makes queries O(prefix length + K) but costs memory and makes score updates touch every ancestor; a DFS under short prefixes like "a" can visit a huge subtree. I'd rebuild the index offline from aggregated scores and swap it atomically, caching by prefix. Verify with memory profiling, p99 on one-character prefixes, and a naive filter-and-sort oracle. See [Autocomplete and Typeahead Search](../system-design/03-autocomplete-and-typeahead-search.md).

### S2. "Range queries on a large array: how do you choose between Fenwick, segment tree, and sparse table?"
Start from the workload, not the structure. **Static data, many min/max/gcd queries** → sparse table: O(1) queries, but O(n log n) memory and any update means a rebuild. **Sums/counts/XOR with frequent point updates** → Fenwick: O(n) memory, tiny code, small constants, but it needs an invertible operation. **Min/max with updates, or range updates** → segment tree (with lazy propagation for range updates): most flexible, more code and memory. If writes are rare and arrive in batches, rebuilding a simpler read-optimized structure may beat a dynamic one. I'd confirm the real read/write ratio first, then validate the choice with a differential test against a plain loop.

### S3. "A dashboard shows totals for arbitrary date ranges. Prefix-sum snapshot or an online structure?"
Prefix sums answer any range in O(1) after an O(n) build, and are trivially correct — ideal when data lands in periodic batches (hourly or daily rollups) and the snapshot is immutable, which also makes it easy to cache and share. If counters change continuously and users need fresh numbers, rebuilding per event is O(n) each time; a Fenwick tree gives O(log n) update and query for sums. Neither helps with measures that aren't subtractable — distinct users or percentiles over a range can't be derived from two prefix values — those need pre-aggregated buckets or sketch structures. Use integer counts, not floats, to avoid drift. Handle late-arriving events explicitly, and test against a naive `slice().reduce()`.

### S4. "How do you gain confidence that your trie or segment tree is correct?"
Write a deliberately naive reference (an array scan, or a `Set` plus `startsWith` filter) and run **randomized differential tests**: generate random operation sequences, apply them to both, and compare after every step. Use a seeded PRNG so any failure replays exactly, keep sizes small so edge cases (empty input, single element, power-of-two boundaries, duplicate words, wildcard-only patterns) occur often, and shrink failing sequences to a minimal repro. Add invariant checks too, such as a tree's root equalling the sum of its elements. Complement this with a few hand-written regression cases for each bug found; the random tests find them, the fixed tests keep them from returning.

---

## Key Terms Glossary

- **Trie (prefix tree)** — a tree keyed by characters; a root-to-node path spells a prefix, `isEnd` marks complete words.
- **`isEnd` flag** — the boolean distinguishing a stored word from a mere prefix of one.
- **Segment tree** — a binary tree over index ranges supporting O(log n) range query and point update for any associative merge.
- **Lazy propagation** — the segment-tree extension that defers pushing range *updates* down to children.
- **Fenwick tree (BIT)** — a compact array structure for prefix aggregates with point updates, navigated via `i & -i`.
- **Lowest set bit (`i & -i`)** — the two's-complement trick that defines each Fenwick index's responsibility span.
- **Sparse table** — precomputed answers for power-of-two ranges on a static array; O(1) idempotent range queries.
- **Idempotent operation** — one where applying it to overlapping inputs doesn't change the result (min, max, gcd).
- **Disjoint Set Union (Union-Find)** — merge-only grouping with near-constant amortized `find`/`union`.
- **Inverse Ackermann α(n)** — the almost-constant function bounding DSU's amortized cost.

---

## Related Topics

- [Autocomplete and Typeahead Search](../system-design/03-autocomplete-and-typeahead-search.md) — the system-level design that these trie and ranking trade-offs feed into.
- [Graphs — Union-Find (Disjoint Set Union)](12-graphs.md#union-find-disjoint-set-union) — the full DSU implementation recapped in this chapter.
- [Bit Manipulation and Math — The Core Trick Kit](15-bit-manipulation-and-math.md#the-core-trick-kit) — the `n & -n` trick that drives Fenwick indexing.
- [Arrays and Strings — Prefix Sums and Difference Arrays](02-arrays-and-strings.md#prefix-sums-and-difference-arrays) — the static baseline that Fenwick and segment trees extend with updates.
- [Heaps — Top K Frequent Elements](11-heaps-and-priority-queues.md#problem-2-top-k-frequent-elements) — top-K selection, as needed for ranked suggestions.
- [Sorting and Searching — Binary Search Master Template](06-sorting-and-searching.md#the-binary-search-master-template) — the lower-bound search behind the sorted-array alternative to a trie.
- [Recursion and Backtracking](09-recursion-and-backtracking.md) — the DFS machinery that Word Search II combines with a trie.

---

## Further Reading

- [Wikipedia — Trie](https://en.wikipedia.org/wiki/Trie)
- [Wikipedia — Segment tree](https://en.wikipedia.org/wiki/Segment_tree)
- [Wikipedia — Fenwick tree](https://en.wikipedia.org/wiki/Fenwick_tree)
- [Wikipedia — Range minimum query](https://en.wikipedia.org/wiki/Range_minimum_query)
- [Wikipedia — Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)
- [MDN — Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN — Classes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
