# Recursion and Backtracking

> Recursion is the technique of solving a problem by trusting a smaller version of itself; backtracking is recursion with an undo button — systematically exploring every candidate solution and retreating the moment one becomes invalid. Interviewers love this topic because it tests whether you can manage state across a branching search, not just write loops. It underpins everything in [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md) and [Graphs](12-graphs.md), and optimizing recursive solutions with memoization is the gateway to [Dynamic Programming](14-dynamic-programming.md).

## Table of Contents

1. [Quick Summary — Recursion and Backtracking](#quick-summary--recursion-and-backtracking)
2. [Recursion Fundamentals](#recursion-fundamentals)
3. [The Backtracking Template](#the-backtracking-template)
4. [Complexity of Backtracking](#complexity-of-backtracking)
5. [Problem 1: Subsets (Power Set)](#problem-1-subsets-power-set)
6. [Problem 2: Permutations](#problem-2-permutations)
7. [Problem 3: Combination Sum](#problem-3-combination-sum)
8. [Problem 4: Letter Combinations of a Phone Number](#problem-4-letter-combinations-of-a-phone-number)
9. [Problem 5: Word Search](#problem-5-word-search)
10. [Problem 6: N-Queens](#problem-6-n-queens)
11. [Problem 7: Palindrome Partitioning](#problem-7-palindrome-partitioning)
12. [The General Approach: How To Solve Any Backtracking Problem](#the-general-approach-how-to-solve-any-backtracking-problem)
13. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
14. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
15. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
16. [Key Terms Glossary](#key-terms-glossary)
17. [Related Topics](#related-topics)
18. [Further Reading](#further-reading)

---

## Quick Summary — Recursion and Backtracking

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "All subsets / all combinations" | Backtracking with a start index | O(n · 2ⁿ) |
| "All permutations / orderings" | Backtracking with a used set | O(n · n!) |
| "All ways to reach a target sum" | Backtracking with remaining-target pruning | exponential, pruned |
| "All strings formed by choices per position" | Cartesian-product backtracking | O(k^n · n) |
| "Does a path exist in a grid spelling X" | Grid DFS with visited mark/unmark | O(m·n · 3^L) |
| "Place items so none conflict" (queens, constraint puzzles) | Row-by-row placement with column/diagonal sets | O(n!) upper bound |
| "Split a string into valid pieces, list all splits" | Backtracking on the start index + prune on invalid piece | O(n · 2ⁿ) |
| "Count ways / best value" (not *list* them) | Recursion + memoization → [DP](14-dynamic-programming.md) | usually polynomial |

The one-sentence version: **backtracking is a depth-first walk over the tree of all partial solutions — choose, explore, un-choose — with pruning to skip branches that can never succeed.**

---

## Recursion Fundamentals

Every correct recursive function has exactly two parts:

- **Base case** — the smallest input answered directly, with no further calls. Missing or unreachable base cases are the #1 recursion bug.
- **Recursive case** — the function calls itself on **strictly smaller** input and combines the result. "Smaller" must be measurable — fewer elements, shorter range, lower index — or termination is not guaranteed.

**The call stack is real memory.** Each active call holds a stack frame (arguments, locals, return address), so a recursion that goes d levels deep costs **O(d) space** even if it allocates nothing — see [Complexity Analysis](01-complexity-analysis.md). JavaScript engines cap stack depth at roughly **~10,000 frames** (the exact limit is unspecified and varies by engine and frame size — a trivial zero-argument recursion reaches ~10,400 in Node 24, a 4-argument frame ~6,200), beyond which you get `RangeError: Maximum call stack size exceeded`. And although ES2015 specifies proper tail calls, **no mainstream engine except JavaScriptCore ships them — assume no TCO in practice**. Deeply linear recursions (e.g. walking a 10⁶-node linked list) must be rewritten as loops.

**Recursion vs iteration trade-offs:**

| | Recursion | Iteration |
|---|---|---|
| Readability on branching structures | Excellent — mirrors the structure | Needs an explicit stack |
| Space | O(depth) call stack | Often O(1) |
| Stack-overflow risk | Yes, on deep inputs | No |
| Best for | Trees, combinatorial search, divide & conquer | Linear scans, deep/unbounded depth |

**The "leap of faith"** is how experienced engineers reason about recursion: *assume* the recursive call correctly solves the smaller subproblem, and only verify (1) the base case is right and (2) you correctly combine subresults into the full answer. Never mentally unroll three levels of calls — that's induction done by hand, and it doesn't scale. Write `reverse(list) = append(reverse(rest), first)` trusting that `reverse(rest)` works.

---

## The Backtracking Template

Backtracking enumerates candidates by growing a **partial solution** one choice at a time and undoing each choice after exploring it:

```js
function backtrackTemplate(input) {
  const results = [];
  const path = []; // the current partial solution — shared, mutated in place

  function backtrack(state) {
    if (isComplete(state)) {
      results.push([...path]); // copy! path keeps mutating afterwards
      return;
    }
    for (const choice of choicesAvailable(state)) {
      if (!isValid(choice, state)) continue; // prune
      path.push(choice);              // 1. choose
      backtrack(nextState(state, choice)); // 2. explore
      path.pop();                     // 3. un-choose
    }
  }

  backtrack(initialState(input));
  return results;

  // Placeholder hooks so the template parses standalone:
  function isComplete() { return true; }
  function choicesAvailable() { return []; }
  function isValid() { return true; }
  function nextState(s) { return s; }
  function initialState(i) { return i; }
}
```

Three design decisions recur in every problem:

1. **Choose → explore → un-choose** must be perfectly symmetric — every mutation before the recursive call is reversed after it. An asymmetric pair corrupts all sibling branches.
2. **State by reference vs by copy.** Mutating one shared `path` (plus push/pop) is O(1) per step; copying the path into each call (`[...path, choice]`) is O(n) per step but needs no undo. Shared-and-undo is the performant default — just remember that **anything stored in `results` must be a snapshot copy**, or every recorded answer later mutates into the same empty array.
3. **Pruning** — abandon a branch the moment it provably cannot lead to a valid solution (remaining sum negative, prefix not in the dictionary, constraint violated). Pruning doesn't change worst-case complexity, but it is the difference between milliseconds and minutes in practice.

**N-Queens** is the canonical constraint-based search: place one queen per row, prune any column/diagonal already attacked, backtrack on dead ends. It's the same template with `isValid` doing the heavy lifting — see [Problem 6](#problem-6-n-queens) for the full implementation.

---

## Complexity of Backtracking

Count **(number of leaves/solutions) × (cost to build or copy each one)**:

- **Subsets:** 2ⁿ subsets, each copied in up to O(n) → **O(n · 2ⁿ)** time; O(n) auxiliary space (path + recursion depth).
- **Permutations:** n! permutations, O(n) copy each → **O(n · n!)** time; O(n) auxiliary space.
- **Phone letters:** up to 4 choices per digit → **O(4ⁿ · n)** for n digits.
- **Word Search:** from each of m·n cells, up to 3 directions per subsequent step (can't go back) for a word of length L → **O(m · n · 3^L)**.
- **N-Queens:** at most n! partial placements (row r has ≤ n − r safe columns), plus O(n²) to render each solution board → **O(n!)** upper bound, much less in practice.
- **Palindrome Partitioning:** up to 2ⁿ⁻¹ partitions, O(n) to copy and check each → **O(n · 2ⁿ)**.

These are the *intended* complexities — which is why constraints like n ≤ 20 are a flashing sign that backtracking is expected (see [Reading the Constraints](01-complexity-analysis.md#reading-the-constraints)). If the problem asks only to **count** or **optimize** rather than enumerate, overlapping subproblems usually exist and [Dynamic Programming](14-dynamic-programming.md) collapses the exponential tree.

---

## Problem 1: Subsets (Power Set)

**Problem statement:** Given an array of distinct integers, return all possible subsets, in any order.

```text
Input:  nums = [1, 2, 3]
Output: [[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]]
```

**Brute force:** iterate counters 0 … 2ⁿ−1 and use each number's bits as include/exclude flags — same O(n · 2ⁿ) complexity, a nice alternative to mention (see [Bit Manipulation](15-bit-manipulation-and-math.md)), but it doesn't generalize to pruning-based problems the way backtracking does.

**Approach:** every node of the recursion tree *is* a valid subset — record the current path on entry, then extend it with each element at index ≥ `start`. The **start index** guarantees each subset is generated exactly once, in ascending index order, by forbidding "going back" to earlier elements.

```js
function subsets(nums) {
  const results = [];
  const path = [];

  function backtrack(start) {
    results.push([...path]); // every partial solution is itself a subset
    for (let i = start; i < nums.length; i++) {
      path.push(nums[i]);   // choose
      backtrack(i + 1);     // explore — only elements after i
      path.pop();           // un-choose
    }
  }

  backtrack(0);
  return results;
}
```

**Trace:** `nums = [1, 2, 3]` — record on entry, depth-first:
- enter(start=0): record `[]`; choose 1 → enter(1): record `[1]`; choose 2 → enter(2): record `[1,2]`; choose 3 → enter(3): record `[1,2,3]`, loop empty, pop 3; pop 2; choose 3 → enter(3): record `[1,3]`, pop 3; pop 1
- choose 2 → enter(2): record `[2]`; choose 3 → record `[2,3]`, pop 3; pop 2
- choose 3 → enter(3): record `[3]`, pop 3
- Output order: `[], [1], [1,2], [1,2,3], [1,3], [2], [2,3], [3]` — 8 = 2³ subsets ✓

**Complexity:** O(n · 2ⁿ) time — 2ⁿ subsets, O(n) copy each; O(n) auxiliary space for the path and recursion stack (output excluded by convention).

**Edge cases:**
- Empty input → `[[]]` — the empty set's power set contains the empty set.
- Single element → `[[], [x]]`.
- If duplicates were allowed (Subsets II), sort first and skip `nums[i] === nums[i-1]` when `i > start` — mention the follow-up.

---

## Problem 2: Permutations

**Problem statement:** Given an array of distinct integers, return all possible orderings (permutations).

```text
Input:  nums = [1, 2, 3]
Output: [[1,2,3], [1,3,2], [2,1,3], [2,3,1], [3,1,2], [3,2,1]]
```

**Brute force:** generate all n-length tuples over the elements (nⁿ of them) and filter the ones using each element exactly once — grotesquely wasteful; the used-tracking below *only* generates valid ones.

**Approach:** at each level, choose any element **not yet used** — unlike subsets, order matters, so there is no start index; instead a `used` boolean array (or Set) tracks what the current path already contains. A complete path has length n.

```js
function permute(nums) {
  const results = [];
  const path = [];
  const used = new Array(nums.length).fill(false);

  function backtrack() {
    if (path.length === nums.length) {
      results.push([...path]);
      return;
    }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue; // prune: already in the path
      used[i] = true;
      path.push(nums[i]);    // choose
      backtrack();           // explore
      path.pop();            // un-choose
      used[i] = false;
    }
  }

  backtrack();
  return results;
}
```

**Trace:** `nums = [1, 2, 3]` — first branch in full, then by symmetry:
- choose 1 → choose 2 → choose 3 → path `[1,2,3]` complete, record; pop 3, pop 2 → choose 3 → choose 2 → `[1,3,2]` record; unwind to root
- choose 2 first → `[2,1,3]`, `[2,3,1]`; choose 3 first → `[3,1,2]`, `[3,2,1]`
- Total 6 = 3! permutations ✓

**Complexity:** O(n · n!) time — n! complete paths, O(n) to copy each (the internal nodes sum to the same order); O(n) auxiliary space for path, used array, and recursion depth.

**Edge cases:**
- Empty input → `[[]]` by this code (path length 0 === n immediately) — confirm desired behavior with the interviewer.
- Single element → `[[x]]`.
- With duplicates (Permutations II): sort, then skip `nums[i] === nums[i-1] && !used[i-1]` to avoid duplicate outputs.

---

## Problem 3: Combination Sum

**Problem statement:** Given distinct positive integers `candidates` and a `target`, return all unique combinations summing to target. The **same candidate may be reused** unlimited times; combinations differing only in order count once.

```text
Input:  candidates = [2, 3, 6, 7], target = 7
Output: [[2, 2, 3], [7]]
```

**Brute force:** enumerate every multiset of candidates up to length target/min(candidates) and test each sum — exponential with massive duplication of both work and output.

**Approach:** backtrack with a **remaining target** and a **start index**. Passing `i` (not `i + 1`) into the recursive call allows reusing the current candidate; starting the loop at `start` means combinations are only ever built in non-decreasing index order — that single convention **dedupes by construction** (you can build [2,2,3] but never [3,2,2]). Prune any branch where remaining goes negative; with sorted candidates you can `break` instead of `continue`, killing all later (larger) siblings too.

```js
function combinationSum(candidates, target) {
  const results = [];
  const path = [];
  candidates.sort((a, b) => a - b); // enables break-pruning

  function backtrack(start, remaining) {
    if (remaining === 0) {
      results.push([...path]);
      return;
    }
    for (let i = start; i < candidates.length; i++) {
      if (candidates[i] > remaining) break; // all later candidates are larger
      path.push(candidates[i]);  // choose
      backtrack(i, remaining - candidates[i]); // i, not i + 1 → reuse allowed
      path.pop();                // un-choose
    }
  }

  backtrack(0, target);
  return results;
}
```

**Trace:** sorted `candidates = [2, 3, 6, 7]`, target 7:
- [2] rem 5 → [2,2] rem 3 → [2,2,2] rem 1 → 2 > 1 break; back at rem 3: [2,2,3] rem 0 → **record [2,2,3]**; 6 > 3 break
- back at rem 5: [2,3] rem 2 → 3 > 2 break; 6 > 5 break
- [3] rem 4 → [3,3] rem 1 → 3 > 1 break; 6 > 4 break
- [6] rem 1 → 6 > 1 break; [7] rem 0 → **record [7]**
- Output `[[2,2,3], [7]]` ✓

**Complexity:** O(k · N^(target/min)) loose upper bound — the recursion is at most `target/min` levels deep and branches into at most N candidates per level, with k the average combination length for copying (N = number of candidates, `min` = smallest candidate). (A commonly quoted `2^(target/min)` is **not** a valid bound: for candidates `{min…target}` the call count measurably exceeds it, by up to ~12× in the range tested.) Sorting + `break` pruning shrinks this a lot in practice. O(target/min) auxiliary space for the deepest path.

**Edge cases:**
- Target smaller than every candidate → `[]`.
- A candidate equal to target → single-element combination `[t]`.
- `target = 0` → `[[]]` (the empty combination sums to 0).
- `candidates.sort(...)` sorts the **caller's array in place** — copy it first (`[...candidates]`) if the caller's order matters.
- Candidates must be **positive** — a zero or negative candidate makes the reuse recursion infinite; state the assumption.
- Follow-up (Combination Sum II): each candidate usable once and duplicates present → pass `i + 1` and skip equal neighbors at the same depth.

---

## Problem 4: Letter Combinations of a Phone Number

**Problem statement:** Given a string of digits 2–9, return all letter strings the number could represent on a phone keypad (2 = "abc", 3 = "def", …, 7 = "pqrs", 9 = "wxyz").

```text
Input:  digits = "23"
Output: ["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]
```

**Brute force:** nested loops — one per digit — but the nesting depth depends on input length, which is exactly what recursion expresses cleanly. (For a fixed small length you *could* also fold with reduce; recursion is the interview-standard form.)

**Approach:** a pure **Cartesian product** walk: position `index` in the digit string is the recursion depth, and the choices at each level are that digit's letters. The path is built as a string (copied implicitly by concatenation — strings are immutable, so there's nothing to un-choose).

```js
const KEYPAD = {
  2: 'abc', 3: 'def', 4: 'ghi', 5: 'jkl',
  6: 'mno', 7: 'pqrs', 8: 'tuv', 9: 'wxyz',
};

function letterCombinations(digits) {
  if (digits.length === 0) return [];
  const results = [];

  function backtrack(index, current) {
    if (index === digits.length) {
      results.push(current);
      return;
    }
    for (const letter of KEYPAD[digits[index]]) {
      backtrack(index + 1, current + letter); // string copy = implicit undo
    }
  }

  backtrack(0, '');
  return results;
}
```

**Trace:** `digits = "23"` — level 0 picks from "abc", level 1 from "def":
- 'a' → 'ad', 'ae', 'af' recorded; 'b' → 'bd', 'be', 'bf'; 'c' → 'cd', 'ce', 'cf'
- 9 = 3 × 3 combinations, in order `["ad","ae","af","bd","be","bf","cd","ce","cf"]` ✓

**Complexity:** O(4ⁿ · n) time — at most 4 letters per digit, n-char copy per result; O(n) recursion depth (output excluded).

**Edge cases:**
- Empty string → `[]` (not `[""]`) — per the classic problem spec; handle it before recursing.
- Single digit → just its letters.
- Digits 7 and 9 have **four** letters — the 4ⁿ bound, and a bug magnet if you hardcode 3.
- Note the contrast with Subsets/Permutations: immutable-string state needs no explicit pop — passing copies *is* the undo.

---

## Problem 5: Word Search

**Problem statement:** Given an m×n grid of characters and a word, return true if the word can be traced through **horizontally or vertically adjacent** cells, using each cell at most once.

```text
Input:  board = [["A","B","C","E"],
                 ["S","F","C","S"],
                 ["A","D","E","E"]], word = "ABCCED"
Output: true   (A(0,0) → B(0,1) → C(0,2) → C(1,2) → E(2,2) → D(2,1))
```

**Brute force:** enumerate all simple paths of length |word| from every cell and compare each against the word — that *is* the search space; the only viable play is DFS that extends a path **only while it still matches a prefix** of the word, which prunes almost everything.

**Approach:** the grid is an implicit **graph** — cells are vertices, 4-directional adjacency gives edges (the same modeling as islands/flood fill in [Graphs](12-graphs.md)). From every cell matching `word[0]`, DFS: if the current cell matches `word[index]`, mark it visited (overwrite with a sentinel — O(1) space vs a separate visited set), try all 4 neighbors for `index + 1`, then **restore the character** on the way out so other paths may reuse the cell. The mark/unmark pair is exactly choose/un-choose on grid state.

```js
function exist(board, word) {
  const rows = board.length;
  const cols = board[0].length;

  function dfs(r, c, index) {
    if (index === word.length) return true; // matched every character
    if (r < 0 || r >= rows || c < 0 || c >= cols) return false;
    if (board[r][c] !== word[index]) return false;

    const saved = board[r][c];
    board[r][c] = '#'; // mark visited — never matches a real letter
    const found =
      dfs(r + 1, c, index + 1) ||
      dfs(r - 1, c, index + 1) ||
      dfs(r, c + 1, index + 1) ||
      dfs(r, c - 1, index + 1);
    board[r][c] = saved; // un-mark — critical for sibling paths

    return found;
  }

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (dfs(r, c, 0)) return true;
    }
  }
  return false;
}
```

**Trace:** word "ABCCED", start (0,0)='A' matches word[0]:
- (0,0) A ✓ mark → (0,1) B = word[1] ✓ mark → (0,2) C = word[2] ✓ mark → try (1,2) C = word[3] ✓ mark → (2,2) E = word[4] ✓ mark → try (2,3)? word[5]='D', board='E' ✗; (1,2) marked '#' ✗; (2,1) D = word[5] ✓ mark → index 6 === word.length → **true** propagates all the way up ✓
- (Dead ends along the way — e.g. (1,1)='F' ≠ word[2]='C' when tried from (0,1) — return false without ever marking a cell; and any path that does mark cells and then fails restores them before the next direction is tried. Neighbours are tried down, up, right, left, and `||` short-circuits, so once the (1,2) branch succeeds the other directions are never visited.)

**Complexity:** O(m · n · 3^L) time — m·n starting cells; after the first step each cell has ≤ 3 un-visited neighbors (can't return whence it came), for word length L. O(L) space — recursion depth; marking in-place costs nothing extra.

**Edge cases:**
- Word longer than m·n → can never fit (optionally early-return false).
- Single-cell grid and single-char word — the base case fires after one match.
- Word with repeated letters (like the two C's here) — visited marking prevents reusing one cell for both.
- Empty board (`[]`) → `board[0].length` throws a `TypeError`; guard `rows === 0` if that input is possible. An empty word returns `true` immediately.
- The `'#'` sentinel assumes `'#'` never appears in the board or word: `exist([["#","A"]], "#A#")` wrongly returns `true` (the marked start cell matches the final `'#'`). Use a `Set` of visited keys, or a sentinel outside the alphabet, if arbitrary characters are allowed.
- Board mutated during the search — restored by unmarking, but note it's not safe for concurrent reads; mention a `Set` of `r*cols+c` keys as the non-mutating alternative.

---

## Problem 6: N-Queens

**Problem statement:** Place `n` queens on an `n × n` chessboard so that no two queens attack each other (no two share a row, column, or diagonal). Return every distinct solution as a board of strings, `'Q'` for a queen and `'.'` for an empty square.

```text
Input:  n = 4
Output: [[".Q..", "...Q", "Q...", "..Q."],
         ["..Q.", "Q...", "...Q", ".Q.."]]
```

**Brute force:** choose any `n` of the `n²` squares and test each placement — C(n², n) candidates (C(64, 8) ≈ 4.4 billion for the 8×8 board). Even restricting to one queen per row still leaves nⁿ placements to filter.

**Approach:** place exactly one queen per **row**, so row conflicts are impossible by construction. For each row, try every column and skip any square attacked by an earlier queen. Attacks are detected in O(1) with three sets: occupied **columns**, and the two diagonal directions, which are constants of the square — `row − col` is the same along every `\` diagonal and `row + col` is the same along every `/` diagonal. Choose = add to all three sets and record the column; un-choose = remove from all three.

```js
function solveNQueens(n) {
  const results = [];
  const queens = []; // queens[row] = column of that row's queen
  const cols = new Set();
  const diag1 = new Set(); // row - col, constant along "\" diagonals
  const diag2 = new Set(); // row + col, constant along "/" diagonals

  function backtrack(row) {
    if (row === n) {
      results.push(queens.map((c) => '.'.repeat(c) + 'Q' + '.'.repeat(n - c - 1)));
      return;
    }
    for (let c = 0; c < n; c++) {
      if (cols.has(c) || diag1.has(row - c) || diag2.has(row + c)) continue; // attacked
      cols.add(c); diag1.add(row - c); diag2.add(row + c); queens.push(c); // choose
      backtrack(row + 1);                                                   // explore
      queens.pop(); cols.delete(c); diag1.delete(row - c); diag2.delete(row + c); // un-choose
    }
  }

  backtrack(0);
  return results;
}
```

**Trace:** `n = 4` — queens are recorded as the column chosen in each row.
- Row 0 column 0: row 1 can only use column 2 or 3 (column 0 shares the column, column 1 the `\` diagonal). Column 2 leaves row 2 with no free square; column 3 leaves row 2 only column 1, which leaves row 3 with no free square → dead end, backtrack. Column 0 yields **no** solution.
- Row 0 column 1: row 1 can only use column 3 → row 2 can only use column 0 → row 3 can only use column 2 → `queens = [1,3,0,2]` → board `[".Q..", "...Q", "Q...", "..Q."]` — **record**.
- Row 0 column 2: by mirror symmetry → `queens = [2,0,3,1]` → `["..Q.", "Q...", "...Q", ".Q.."]` — **record**.
- Row 0 column 3: mirror of column 0 → no solution.
- Total 2 solutions ✓ (the code was run and the per-first-column solution counts are `[0, 1, 1, 0]`).

**Complexity:** O(n!) time as an upper bound on placements explored (row `r` has at most `n − r` safe columns), far fewer in practice because diagonals prune too, plus O(n²) per solution to build the board strings. O(n) auxiliary space (`queens`, three sets, recursion depth), output excluded. Solution counts for n = 1…8 are 1, 0, 0, 2, 10, 4, 40, 92.

**Edge cases:**
- `n = 1` → `[["Q"]]`.
- `n = 2` and `n = 3` → `[]` — no valid placement exists.
- `n = 0` → `[[]]` (one empty board) by this code — confirm the desired behaviour with the interviewer.
- If only the **count** is asked, drop the board building and just increment a counter at `row === n` (or use bitmasks) — see [Bit Manipulation](15-bit-manipulation-and-math.md).

---

## Problem 7: Palindrome Partitioning

**Problem statement:** Given a string `s`, partition it so that every substring in the partition is a palindrome. Return all possible partitions, in any order.

```text
Input:  s = "aab"
Output: [["a","a","b"], ["aa","b"]]
```

**Brute force:** consider all 2ⁿ⁻¹ ways to cut between characters and keep only the cuts whose pieces are all palindromes. Backtracking does the same enumeration but **stops extending a cut the moment its latest piece isn't a palindrome**, so invalid partitions are never completed.

**Approach:** the recursion position `start` is the index where the next piece begins. At each node, try every end index `end ≥ start`; if `s[start..end]` is a palindrome, choose it (push the substring), recurse from `end + 1`, then un-choose. Reaching `start === s.length` means the whole string has been covered by palindromic pieces — record a copy of the path.

```js
function partition(s) {
  const results = [];
  const path = [];

  function isPalindrome(lo, hi) {
    while (lo < hi) {
      if (s[lo++] !== s[hi--]) return false;
    }
    return true;
  }

  function backtrack(start) {
    if (start === s.length) {
      results.push([...path]);
      return;
    }
    for (let end = start; end < s.length; end++) {
      if (!isPalindrome(start, end)) continue; // prune: this piece can't be part of any answer
      path.push(s.slice(start, end + 1));      // choose
      backtrack(end + 1);                      // explore
      path.pop();                              // un-choose
    }
  }

  backtrack(0);
  return results;
}
```

**Trace:** `s = "aab"`:
- `start=0`: `"a"` (0..0) is a palindrome → path `["a"]` → `start=1`: `"a"` (1..1) ✓ → path `["a","a"]` → `start=2`: `"b"` ✓ → path `["a","a","b"]` → `start=3 === length` → **record `[a,a,b]`**; pop `b`; pop `a`. Back at `start=1`: `"ab"` (1..2) is not a palindrome → skip. Pop `a`.
- `start=0`: `"aa"` (0..1) ✓ → path `["aa"]` → `start=2`: `"b"` ✓ → **record `[aa,b]`**; pop `b`; pop `aa`.
- `start=0`: `"aab"` (0..2) is not a palindrome → skip.
- Output `[["a","a","b"], ["aa","b"]]` ✓ (confirmed by running the code)

**Complexity:** O(n · 2ⁿ) time worst case — a string of one repeated letter (`"aaaa"`) has 2ⁿ⁻¹ partitions, and each costs O(n) to copy plus palindrome checks of up to O(n) at each node. O(n) auxiliary space (path + recursion depth), output excluded. Precomputing a palindrome table `isPal[i][j]` with DP makes each check O(1) at the cost of O(n²) extra space — a common follow-up.

**Edge cases:**
- Empty string → `[[]]` by this code (`start === s.length` immediately) — confirm the desired behaviour.
- Single character → `[["x"]]`.
- All distinct characters (`"abc"`) → only the all-singletons partition `[["a","b","c"]]`; every character alone is a palindrome, so a valid answer always exists for non-empty input.
- All identical characters → the worst case, 2ⁿ⁻¹ partitions.

---

## The General Approach: How To Solve Any Backtracking Problem

1. **Confirm enumeration is really required** — "return all…" means backtracking; "count the ways" or "find the best" usually means [DP](14-dynamic-programming.md) instead. Check constraints: n ≤ ~20 confirms exponential is intended.
2. **Define the decision tree** — what is one *choice* (take element i? place letter? step to neighbor?), and what does one tree level represent?
3. **Define the state** — current path, plus bookkeeping (start index, used set, remaining target, visited marks). Decide reference-with-undo vs copy-per-call.
4. **Write the base case first** — when is a partial solution complete (target length, remaining === 0, index === word.length)? Record a **copy**.
5. **Write the choose → explore → un-choose loop** — verify every mutation has a mirrored undo on all exit paths.
6. **Add pruning** — invalid-choice checks before recursing (negative remaining, used cell, constraint conflict), and ordering tricks (sort + break) where possible.
7. **Kill duplicates by construction** — start index for combinations, used-array for permutations, skip-equal-neighbors for duplicate inputs — never dedupe output with a Set of serialized arrays unless asked.

## Common Mistakes and Pitfalls

1. **Pushing `path` instead of `[...path]` into results** — every recorded answer is the *same* array, which ends up empty after unwinding. The classic backtracking bug.
2. **Asymmetric choose/un-choose** — a mutation before the recursive call without a matching undo after it (or an early `return` that skips the undo) corrupts sibling branches.
3. **Missing or wrong base case** — e.g. checking `remaining <= 0` and recording at `< 0`, silently emitting over-target combinations.
4. **Using `i + 1` vs `i` incorrectly in Combination Sum** — `i` allows reuse, `i + 1` forbids it; mixing them changes the problem.
5. **Deduping with output filtering instead of construction** — serializing results into a Set works but is O(output²)-ish and signals you didn't see the start-index/skip-equal pattern.
6. **Forgetting to unmark visited cells in grid search** — later starting positions mysteriously fail; the board must be restored on *every* return path.
7. **Recursing on unbounded state** — zero/negative candidates in Combination Sum, or no strictly-shrinking measure, cause infinite recursion and a stack overflow.
8. **Quoting the wrong complexity** — subsets are O(n · 2ⁿ) not O(2ⁿ): the copy cost per solution counts.

## Rapid-Fire Interview Q&A

**Q: What distinguishes backtracking from plain DFS?**
Backtracking is DFS over the tree of *partial solutions* with explicit state undo and pruning; DFS on a graph visits existing vertices, backtracking constructs and abandons candidates.

**Q: Why copy the path when recording a result?**
The path array is shared and mutated by subsequent push/pop — without a snapshot, every stored result aliases the same (eventually empty) array.

**Q: How does a start index prevent duplicate combinations?**
It forces combinations to be built in non-decreasing index order, so each multiset of elements is constructible exactly one way.

**Q: Subsets vs permutations — why 2ⁿ vs n!?**
Subsets make a binary include/exclude decision per element (2ⁿ leaves); permutations choose an ordering of all n elements (n! leaves). Both pay O(n) more to copy each answer.

**Q: Can JavaScript rely on tail-call optimization for deep recursion?**
No — ES2015 specifies it, but mainstream engines (V8, SpiderMonkey) don't implement it. Convert deep linear recursion to iteration.

**Q: When does a backtracking problem become a DP problem?**
When you need to count or optimize rather than enumerate, and subproblems overlap — memoize on the state (e.g. Word Break, Climbing Stairs) and the exponential tree collapses. See [Dynamic Programming](14-dynamic-programming.md).

**Q: What's the "leap of faith" in recursion?**
Assume the recursive call is correct for smaller input and verify only the base case and the combining step — reasoning by induction instead of mentally unrolling calls.

**Q: In Word Search, why mark the cell in the board instead of a visited set?**
O(1) extra space and speed — overwriting with a sentinel and restoring on exit is the standard trick; a `Set` of coordinates is the non-mutating alternative.

## Senior-Level Interview Scenarios

### S1. "A backtracking solver runs on user-supplied constraints and occasionally freezes the page or pins a server core. How do you contain it?"
Exponential search means worst-case time is set by the input, so treat every call as potentially unbounded. Add an explicit budget — a node counter or deadline checked at each recursive step — and return a clear "gave up" result, ideally with the best partial answer found so far. In a browser, a synchronous search blocks the main thread, so either move it to a Web Worker you can terminate, or write it as a generator that yields periodically so the caller can resume, cancel, or stream results. On a server, cap per-request work and run the search off the request path. Beyond cancellation, cheap pruning and sensible choice ordering usually matter more. Test with adversarial inputs designed to blow up the search and assert it stops within budget.

### S2. "The recursive version overflowed the stack in production on a deeply nested input. What do you change?"
First decide whether the depth is bounded by the problem or by the *input*. Backtracking depth is usually bounded by the problem (n rows, word length), so recursion is fine; a deep, attacker-controlled nesting is the dangerous case. Options: reject inputs above a depth limit with a deliberate error, or rewrite with an explicit stack whose size is limited by heap memory. The rewrite has traps: child order reverses unless you push children backwards, and post-order work needs a "visited" marker on the stack entry. Don't rely on catching `RangeError` — the engine's limit varies, and for backtracking an overflow can abort a call before its un-choose step, leaving shared state corrupted unless undo sits in a `finally`. Verify with an input deeper than any limit you've measured.

### S3. "Enumeration is too slow at the sizes we care about. How do you decide where to optimize?"
Start by asking whether you need *all* solutions. If you need one, stop at the first and order choices so the most constrained decision comes first (fail early). If you need a count or an optimum, look for overlapping states and memoize — that's the move to [Dynamic Programming](14-dynamic-programming.md). If you truly need every solution, avoid building a giant results array and yield each one as it's found so memory stays bounded by depth. Then shrink the tree itself: tighter feasibility checks, symmetry breaking, and compact state (for N-Queens, tracking occupied columns and diagonals in bitmasks instead of scanning the board). Measure with a node counter, not wall-clock time, so pruning improvements are visible and deterministic.

### S4. "A backtracking function returns duplicates, misses answers, or behaves differently on the second call. How do you find the bug?"
Build an oracle: a brute-force generator for tiny inputs, then compare against it on many random small cases. Use counts that are known by construction as cheap checks — 2ⁿ subsets, n! permutations of n distinct items, 4 solutions for 6-queens and 92 for 8-queens. In tests (not production) detect duplicates by serializing each result into a `Set`. The "second call differs" symptom means choose/un-choose isn't symmetric, so assert that shared state is restored after each call: the path is empty, a `used` array is all false, and a mutated Word Search board deep-equals a copy taken beforehand. Also check that the caller's input array wasn't mutated, and watch the node count so a pruning regression shows up as a number.

## Key Terms Glossary

- **Base case** — input small enough to answer without recursing; guarantees termination.
- **Call stack** — runtime stack of active function frames; recursion depth = space cost, with an engine-imposed limit.
- **Backtracking** — DFS over partial solutions with choose → explore → un-choose and pruning.
- **Partial solution / path** — the candidate under construction, extended one choice per recursion level.
- **Pruning** — abandoning a branch proven unable to reach a valid solution.
- **Start index** — loop lower bound passed down to enforce canonical (non-decreasing) construction order, deduping combinations.
- **Power set** — the set of all 2ⁿ subsets of an n-element set.
- **Tail-call optimization (TCO)** — reusing the current stack frame for a call in tail position; specified in ES2015 but absent from mainstream JS engines.
- **Memoization** — caching recursive results by state; the bridge from backtracking to dynamic programming.

## Related Topics

- [Memoization vs Tabulation](14-dynamic-programming.md#the-two-ingredients-and-memoization-vs-tabulation) — caching recursive states turns an exponential search into a polynomial one.
- [The Four Traversals](10-trees-and-binary-search-trees.md#the-four-traversals) — tree DFS is recursion in its most natural form.
- [BFS and DFS Templates](12-graphs.md#bfs-and-dfs-templates) — graph DFS adds a visited set because graphs, unlike backtracking trees, can revisit nodes.
- [Problem 4: Word Search II](16-tries-and-advanced-structures.md#problem-4-word-search-ii) — adds trie-based pruning to this chapter's grid backtracking.
- [The Core Idea: Last-In-First-Out](08-stacks-and-queues.md#the-core-idea-last-in-first-out) — an explicit stack is the standard way to remove recursion.
- [Analyzing Loops and Recursion](01-complexity-analysis.md#analyzing-loops-and-recursion) — how to derive the recursion costs quoted here.

## Further Reading

- [Backtracking — Wikipedia](https://en.wikipedia.org/wiki/Backtracking)
- [Recursion (computer science) — Wikipedia](https://en.wikipedia.org/wiki/Recursion_(computer_science))
- [Power set — Wikipedia](https://en.wikipedia.org/wiki/Power_set)
- [Eight queens puzzle — Wikipedia](https://en.wikipedia.org/wiki/Eight_queens_puzzle)
- [Tail call — Wikipedia](https://en.wikipedia.org/wiki/Tail_call)
- [Functions — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Functions)
- [RangeError: Maximum call stack size exceeded — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors/Too_much_recursion)
