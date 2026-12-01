# Hashing — Hash Maps, Sets and Frequency Counting

> Hashing is usually the very first *pattern* taught in coding interview prep, because a huge share of "can you optimize this?" questions boil down to the same trick: trade a bit of memory for a lookup structure so you stop re-scanning the same data again and again. This chapter covers the core idea, how hash tables work internally, how to reach for `Map` / `Set` / `Object` in JavaScript, five classic interview problems solved end-to-end, plus two harder follow-ups (Group Anagrams and Longest Consecutive Sequence), and a repeatable framework for recognizing this pattern on a problem you've never seen before.

## Table of Contents

1. [Quick Summary — The HashMap Pattern](#quick-summary--the-hashmap-pattern)
2. [Why Hashing Is the First Pattern to Learn](#why-hashing-is-the-first-pattern-to-learn)
3. [The Core Idea: Trading Space for Time](#the-core-idea-trading-space-for-time)
4. [HashMap in JavaScript: Object vs Map vs Set](#hashmap-in-javascript-object-vs-map-vs-set)
5. [Problem 1: Two Sum](#problem-1-two-sum)
6. [Problem 2: First Non-Repeating Character](#problem-2-first-non-repeating-character)
7. [Problem 3: Frequency of Elements](#problem-3-frequency-of-elements)
8. [Problem 4: Find Duplicates](#problem-4-find-duplicates)
9. [Problem 5: Intersection of Two Arrays](#problem-5-intersection-of-two-arrays)
10. [Problem 6: Group Anagrams](#problem-6-group-anagrams)
11. [Problem 7: Longest Consecutive Sequence](#problem-7-longest-consecutive-sequence)
12. [The General Approach: How To Solve Any HashMap Problem](#the-general-approach-how-to-solve-any-hashmap-problem)
13. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
14. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
15. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
16. [Key Terms Glossary](#key-terms-glossary)
17. [Related Topics](#related-topics)
18. [Further Reading](#further-reading)

---

## Quick Summary — The HashMap Pattern

| Signal in the problem statement | Structure to reach for | Why it works |
|---|---|---|
| "Does X exist?" / "Have I seen X before?" | `Set` | O(1) average membership check instead of O(n) scanning |
| "How many times does X occur?" | `Map<value, count>` | O(1) average increment/lookup per element, one pass |
| "Find a pair/complement that satisfies a condition" | `Map<value, index>` | O(1) complement lookup turns an O(n²) nested loop into O(n) |
| "First / only element with some property" | `Map` built in pass 1, read in pass 2 | You need information about the *whole* collection before you can answer for any single element |
| "What's common / different between two collections?" | `Set` (plus a second `Set` for the result) | O(1) cross-collection lookup instead of nested-loop comparison |
| "Group items that are equivalent under some rule" | `Map<canonicalKey, items[]>` | Compute a canonical key per item so equivalent items collide on purpose (Group Anagrams) |
| "Longest run of consecutive values, in O(n)" | `Set`, starting only from run starts | Membership checks replace sorting; each run is walked once (Longest Consecutive Sequence) |

The one-sentence version: **whenever your brute-force solution's inner loop is "search for something in the rest of the data," a hash-based structure almost always turns that search into an O(1) lookup.**

---

## Why Hashing Is the First Pattern to Learn

Interview prep is usually organized around *patterns* — reusable strategies that, once recognized, solve a large family of problems rather than one specific problem. HashMap (hash table) is typically pattern #1 because:

- It has the **highest "problems solved per hour studied" ratio** of any pattern — an enormous number of "optimize this" interview questions reduce to the same core trick.
- It's a **direct upgrade path** from the brute-force solution most people find naturally: instead of nesting a second loop to search, you build a lookup structure as you go.
- It **shows up as a building block inside other patterns** (sliding window, two pointers, graph traversal visited-sets, memoization) — so understanding it well pays off even in problems that aren't "HashMap problems" on the surface.

If you can reliably spot *when* to reach for a `Map`/`Set` and *what* to store in it, you've covered a large fraction of "easy" and "medium" interview questions before learning anything else.

---

## The Core Idea: Trading Space for Time

A hash table maps **keys to values** by computing a hash of the key and using it to jump (close to) directly to the right storage bucket — rather than scanning every element to find a match. That gives:

- **Average O(1)** time for insert, lookup, and delete.
- **O(n) extra space** to store the keys/values.
- **Worst-case O(n)** lookup if many keys collide into the same bucket, but this is rare with modern engines' hashing and is treated as O(1) average in interviews unless you're specifically asked about worst-case guarantees.

The transformation you're looking for in almost every one of these problems:

```text
Brute force:            for each element, loop over the rest of the array to compare  →  O(n²) time, O(1) space
HashMap optimization:    for each element, look it up in a map built as you go         →  O(n) time,  O(n) space
```

You are **not** making the algorithm "smarter" — you're pre-paying with memory so that a repeated search becomes a single lookup.

---

## HashMap in JavaScript: Object vs Map vs Set

JavaScript doesn't have a single thing literally named "HashMap" — you build this pattern with `Map`, `Set`, or a plain `Object`:

| | `Object` | `Map` | `Set` |
|---|---|---|---|
| Stores | key → value | key → value | unique values only |
| Key types | String or Symbol only | **Any** value, including objects/NaN | N/A (values can be any type) |
| Existence check | `Object.hasOwn(obj, key)` | `map.has(key)` | `set.has(value)` |
| Count / size | `Object.keys(obj).length` | `map.size` | `set.size` |
| Iteration order | Insertion order, **except** integer-like keys sort first | Guaranteed insertion order | Guaranteed insertion order |
| Name-collision risk | Yes — inherited keys (`"constructor"`, `"toString"` etc.) look "present" on a plain `{}`, and `obj.__proto__ = …` changes the prototype instead of creating a key — mitigate with `Object.create(null)` or `Object.hasOwn()` | No | No |

**Default recommendation for interviews: reach for `Map` (for key→value pattern problems) or `Set` (for existence-only problems) first.** They're explicit about what they are, have no accidental-key-collision foot-guns, and interviewers rarely penalize you for not using a plain object — using `Map`/`Set` correctly is usually read as a positive signal, not a negative one.

---

## Problem 1: Two Sum

**Problem statement:** Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`. You may assume each input has exactly one valid answer, and you cannot use the same array element twice.

```text
Input:  nums = [2, 7, 11, 15], target = 9
Output: [0, 1]            // because nums[0] + nums[1] === 2 + 7 === 9
```

**Brute force:** two nested loops checking every pair — O(n²) time, O(1) space.

**HashMap approach:** walk the array once. For each number, compute its *complement* (`target - nums[i]`). If that complement is already in the map, you've found your pair — return immediately. Otherwise, record the current number's index in the map and keep going.

```js
function twoSum(nums, target) {
  const seenIndexByValue = new Map(); // value -> index
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (seenIndexByValue.has(complement)) {
      return [seenIndexByValue.get(complement), i];
    }
    seenIndexByValue.set(nums[i], i);
  }
  return []; // no valid pair found
}
```

**Trace:** `[2,7,11,15]`, `target=9` → `i=0`: complement `9-2=7` is not in the map → store `{2→0}`. `i=1`: complement `9-7=2` **is** in the map (index `0`) → return `[0, 1]`. ✓

**Complexity:** O(n) time, O(n) space.

**Edge cases:**
- **Duplicate values**, e.g. `nums = [3, 3]`, `target = 6` → checking the complement *before* inserting the current value means a number only pairs with an *earlier occurrence* of itself, never with itself in the same iteration.
- **Negative numbers and zero** work automatically — `Map` keys can be any value, with no special-casing needed.
- **No valid pair** — decide up front whether to return `[]`, `null`, or throw; the problem's "exactly one solution guaranteed" framing means this branch is mostly defensive.

---

## Problem 2: First Non-Repeating Character

**Problem statement:** Given a string `s`, return the index of the first character that appears exactly once. If every character repeats, return `-1`.

```text
Input:  s = "loveleetcode"
Output: 2                 // 'v' is the first character that appears exactly once
```

**Brute force:** for each character, scan the whole string counting its occurrences — O(n²) time.

**HashMap approach:** this one genuinely needs **two passes**, because you can't know whether the *first* character is unique until you've seen the *whole* string.

1. **Pass 1** — build a frequency map of every character.
2. **Pass 2** — walk the string again in order, and return the index of the first character whose count is `1`.

```js
function firstUniqChar(s) {
  const counts = new Map();
  for (const char of s) {
    counts.set(char, (counts.get(char) || 0) + 1);
  }
  let index = 0;
  for (const char of s) {
    if (counts.get(char) === 1) return index;
    index += char.length; // advance by UTF-16 code units, matching s[i] indexing
  }
  return -1;
}
```

Both passes iterate with `for…of` (whole code points) and the second pass advances `index` by `char.length`, so emoji and other astral characters are counted once and the returned index is still a normal UTF-16 position. (Counting with `for…of` but reading `s[i]` in pass 2 mismatches on emoji: `firstUniqChar('💡')` would return `-1`, because `s[0]` is only half of the character.)

**Trace:** `"loveleetcode"` → pass 1 counts `{l:2, o:2, v:1, e:4, t:1, c:1, d:1}`. Pass 2: index `0` `'l'` → count 2, skip; index `1` `'o'` → count 2, skip; index `2` `'v'` → count **1** → return `2`. ✓

**Complexity:** O(n) time (two linear passes is still O(n), not O(n²)). Space is O(k) where k is the number of distinct characters — often treated as O(1) for a fixed alphabet (e.g. lowercase a–z), but O(n) in the general/Unicode case.

**Edge cases:**
- **Empty string** → return `-1` immediately (no characters to check).
- **Every character repeats** (e.g. `"aabb"`) → falls through to `-1`.
- **Case sensitivity** — `'A'` and `'a'` are different map keys by default; clarify with the interviewer if the problem means case-insensitive uniqueness.

---

## Problem 3: Frequency of Elements

**Problem statement:** Given an array of elements, return the frequency (occurrence count) of every distinct element. A common follow-up: also return the most frequent element.

```text
Input:  [1, 2, 2, 3, 3, 3]
Output: Map { 1 → 1, 2 → 2, 3 → 3 }     // most frequent: 3
```

**Brute force:** for each element, scan the whole array counting its occurrences — O(n²) time (or sort and count runs — O(n log n), but you lose the original order of first appearance).

**Approach:** a single pass building `Map<element, count>`. For the "most frequent" follow-up, either track a running max *while building* the map, or — as below — scan the finished map once (O(k), k = distinct elements), which keeps `elementFrequency` reusable on its own.

```js
function elementFrequency(items) {
  const frequency = new Map();
  for (const item of items) {
    frequency.set(item, (frequency.get(item) || 0) + 1);
  }
  return frequency;
}

function mostFrequent(items) {
  const frequency = elementFrequency(items);
  let best = null;
  let bestCount = 0;
  for (const [item, count] of frequency) {
    if (count > bestCount) {
      best = item;
      bestCount = count;
    }
  }
  return best;
}
```

**Trace:** `[1,2,2,3,3,3]` → the map ends as `{1→1, 2→2, 3→3}`. `mostFrequent` scans it in insertion order: `1` (count 1 > 0) → `best=1`; `2` (2 > 1) → `best=2`; `3` (3 > 2) → `best=3`. Returns `3`. ✓

**Complexity:** O(n) time, O(k) space (k = number of distinct elements).

**Edge cases:**
- **Empty array** → empty map; `mostFrequent` returns `null`.
- **Ties** — using strict `>` (not `>=`) means that among tied elements, the one that *appeared first in the input* wins, since `Map` iterates in first-insertion order (`[1,2,2,1]` → `1`, even though `2` reaches a count of 2 earlier). If the problem wants "all elements tied for most frequent," collect every item matching `bestCount` instead of just one.

---

## Problem 4: Find Duplicates

**Problem statement:** Given an array, return every element that appears more than once — each duplicate reported only once, regardless of how many extra times it repeats.

```text
Input:  [1, 2, 3, 2, 4, 3, 5]
Output: [2, 3]
```

**Brute force:** compare every pair of positions `(i, j)` and record a value the first time it matches again — O(n²) time (or sort a copy and compare neighbours — O(n log n), which also works but loses the original order).

**Approach:** keep two `Set`s while making a single pass — one for values already `seen`, one for confirmed `duplicates`. If a value is already in `seen` when you encounter it again, it belongs in `duplicates`.

```js
function findDuplicates(items) {
  const seen = new Set();
  const duplicates = new Set();
  for (const item of items) {
    if (seen.has(item)) {
      duplicates.add(item);
    } else {
      seen.add(item);
    }
  }
  return [...duplicates];
}
```

**Trace:** `[1,2,3,2,4,3,5]` → `1,2,3` are new → `seen={1,2,3}`. Second `2`: already in `seen` → `duplicates={2}`. `4` new → added to `seen`. Second `3`: already in `seen` → `duplicates={2,3}`. `5` new. Returns `[2, 3]`. ✓

**Complexity:** O(n) time, O(n) space worst case (e.g. every element is unique).

**Edge cases:**
- **No duplicates** → returns `[]`.
- **One value repeated many times** → still appears only once in the output, because `duplicates` is a `Set`.
- **Output order** follows the order values were *confirmed as duplicates*, not necessarily their original array order — call this out if the problem requires a specific output order.
- **Bonus/follow-up:** if the array is constrained to values in range `[1, n]` (a common twist), there's an O(1)-extra-space trick using the array itself as a hash table (negating values at visited indexes) — worth mentioning you know it exists, but the `Set`-based version above is the general-purpose answer to lead with.

---

## Problem 5: Intersection of Two Arrays

**Problem statement:** Given two arrays, return their intersection — the unique elements present in **both** arrays. Each element should appear only once in the result, regardless of how many times it's repeated in either input.

```text
Input:  nums1 = [1, 2, 2, 1], nums2 = [2, 2]
Output: [2]
```

**Brute force:** for every element of `nums1`, scan `nums2` with `includes` (and dedupe the result) — O(n·m) time.

**Approach:** convert the first array to a `Set` (this also dedupes it for free). Walk the second array; any element found in the first `Set` gets added to a `result` `Set` (which dedupes the output automatically too).

```js
function intersection(nums1, nums2) {
  const firstSet = new Set(nums1);
  const result = new Set();
  for (const num of nums2) {
    if (firstSet.has(num)) {
      result.add(num);
    }
  }
  return [...result];
}
```

**Trace:** `nums1=[1,2,2,1]`, `nums2=[2,2]` → `firstSet={1,2}`. Walk `nums2`: `2` is in `firstSet` → `result={2}`; the second `2` is also found, but adding it to a `Set` changes nothing. Returns `[2]`. ✓

**Complexity:** O(n + m) time (n, m = lengths of the two arrays), O(n) space for `firstSet`.

**Edge cases:**
- **No overlap** → `[]`.
- **Either array empty** → `[]`.
- **Duplicates inside either input** never produce duplicates in the output — both `firstSet` and `result` are `Set`s.
- **Watch for the "Intersection II" variant**, a different (and very commonly confused) problem: it keeps duplicates up to the *minimum shared frequency* between the two arrays (e.g. `[1,2,2,1]` ∩ `[2,2]` → `[2,2]`), which needs a frequency `Map` instead of a plain `Set`. Always confirm with the interviewer whether duplicates in the result matter.

---

## Problem 6: Group Anagrams

**Problem statement:** Given an array of strings, group the words that are anagrams of each other. The groups may be returned in any order; this implementation returns them in order of first appearance.

```text
Input:  words = ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

**Brute force:** for each word, compare it against the first word of every existing group using the Valid Anagram check from [Arrays and Strings](02-arrays-and-strings.md#problem-7-valid-anagram), and start a new group if none matches — O(n² · L) time for n words of length up to L.

**HashMap approach:** don't compare words to each other at all — give every word a **canonical key** that is identical for all of its anagrams, and let the `Map` do the grouping. Sorting a word's letters is the simplest such key: `"eat"`, `"tea"` and `"ate"` all become `"aet"`. Then `Map<key, words[]>` collects each group in a single pass.

```js
function groupAnagrams(words) {
  const groups = new Map();
  for (const word of words) {
    const key = [...word].sort().join('');
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(word);
  }
  return [...groups.values()];
}
```

If every word is lowercase `a`–`z`, a **letter-count signature** is a cheaper key — it avoids the per-word sort:

```js
function groupAnagramsLowercase(words) {
  const groups = new Map();
  for (const word of words) {
    const letters = new Array(26).fill(0);
    for (let i = 0; i < word.length; i++) letters[word.charCodeAt(i) - 97]++;
    const key = letters.join('#');
    if (!groups.has(key)) groups.set(key, []);
    groups.get(key).push(word);
  }
  return [...groups.values()];
}
```

The `#` separator is required: without it the counts `[1, 11, …]` and `[11, 1, …]` would both stringify to `"111…"` and be wrongly grouped.

**Trace:** keys by sorting → `eat→"aet"`, `tea→"aet"`, `tan→"ant"`, `ate→"aet"`, `nat→"ant"`, `bat→"abt"`. The map fills as `"aet"→[eat]`, `"aet"→[eat, tea]`, `"ant"→[tan]`, `"aet"→[eat, tea, ate]`, `"ant"→[tan, nat]`, `"abt"→[bat]`. Values in insertion order: `[["eat","tea","ate"],["tan","nat"],["bat"]]`. ✓

**Complexity:** O(n · L log L) time for the sorted key (sorting each word of length L), O(n · L) time for the count-signature key; O(n · L) space for the map either way.

**Edge cases:**
- **Empty array** → `[]`; **empty strings** → all `""` words share the key `""` and form one group.
- **Case** — `"Ab"` and `"ba"` are *different* anagram classes unless you lowercase first; clarify with the interviewer.
- **Anagrams must have equal length**, which both keys enforce automatically (different lengths can never produce the same key).
- **Why a `Map`, not a plain object, for the groups** — a key like `"constructor"` is a perfectly valid sorted word and would collide with an inherited property on `{}`. Compare with the Group By pattern in [Frontend Coding Utilities](18-frontend-coding-utilities.md#problem-6-group-by).

---

## Problem 7: Longest Consecutive Sequence

**Problem statement:** Given an **unsorted** array of integers, return the length of the longest run of consecutive values (each one more than the previous). The elements do not have to be adjacent in the array. Solve it in O(n) time.

```text
Input:  nums = [100, 4, 200, 1, 3, 2]
Output: 4                  // the run [1, 2, 3, 4]
```

**Brute force:** for every number, keep checking whether `num + 1`, `num + 2`, … exist. With `includes` on the array that is O(n³) in the worst case; with a `Set` it is O(n²) — every element of a long run re-walks the rest of the run. Sorting first and counting runs is a perfectly good O(n log n) answer, but the problem asks for O(n).

**HashMap approach:** put all numbers in a `Set`. A run can only be counted once, from its **smallest** element, so for each number check whether `num - 1` is in the set — if it is, this number is in the middle of a run that some other number will start; skip it. Otherwise it is a run start: walk upward (`num + 1`, `num + 2`, …) with O(1) `has` checks to measure the run.

```js
function longestConsecutive(nums) {
  const numSet = new Set(nums);
  let longest = 0;
  for (const num of numSet) {
    if (numSet.has(num - 1)) continue; // not the start of a run
    let length = 1;
    while (numSet.has(num + length)) length++;
    longest = Math.max(longest, length);
  }
  return longest;
}
```

**Trace:** `{100, 4, 200, 1, 3, 2}` → `100`: `99` absent → run start; `101` absent → length `1`. `4`: `3` present → skip. `200`: `199` absent → run start, length `1`. `1`: `0` absent → run start; `2`, `3`, `4` present, `5` absent → length **`4`**. `3`: `2` present → skip. `2`: `1` present → skip. `longest = 4`. ✓

**Complexity:** O(n) time — the nested `while` looks quadratic, but a `while` only runs from a run's start, so every element is stepped over by at most one walk (the total of all run lengths is ≤ n); O(n) space for the `Set`. Without the `num - 1` skip it degrades to O(n²) on input like `1…n`.

**Edge cases:**
- **Empty array** → `0`.
- **Duplicates** (`[1, 1, 1]` → `1`) — the `Set` collapses them. Iterating over `numSet` rather than `nums` also avoids re-walking the same run once per duplicate of its start.
- **Negative numbers and zero** work unchanged (`[-1, 0, 1]` → `3`).
- **Integers only** — the `num + length` stepping assumes integer values; for floats or other key types, "consecutive" needs a different definition.

---

## The General Approach: How To Solve Any HashMap Problem

A repeatable framework for a HashMap-shaped problem you haven't seen before:

1. **State the brute force out loud first**, even though you won't write it. Most of these problems have an obvious O(n²) nested-loop or O(n log n) sort-then-scan solution. Naming it shows you *can* solve the problem, and gives you the baseline you're about to improve on.
2. **Find the repeated search.** If your brute force's inner loop is "search for X in the rest of the array/string," that's the tell — a linear search is almost always replaceable by an O(1) hash lookup.
3. **Decide what to store.**
   - Need existence only ("have I seen this?") → `Set`.
   - Need existence **plus** extra info (index, first-seen position) → `Map` with that info as the value.
   - Need a running count → `Map<value, count>`, incrementing with `map.get(x) || 0`.
4. **Decide: one pass or two?**
   - If the answer only depends on elements *before* the current one (Two Sum's complement), a **single pass** works — check, then insert, in the same loop iteration.
   - If the answer needs information about the **entire** collection before you can evaluate any single element (First Non-Repeating Character), you need **two passes**: build the map, then read it.
5. **State the complexity trade explicitly.** Say out loud: "this turns an O(n²) problem into O(n) time at the cost of O(n) space." That trade-off statement is frequently exactly what the interviewer is listening for.
6. **Check the shared edge cases:** empty input, no match found, all-duplicate input — and if your keys are objects rather than primitives, whether you need reference equality (the default, via `Map`/`Set`'s `SameValueZero` comparison) or value equality (requires keying by a derived primitive, e.g. `JSON.stringify(obj)` or a composite string, since two distinct object instances with identical contents are never equal to a `Map`/`Set`).

HashMap is the first of several reusable interview patterns (others include [Two Pointers](04-two-pointers.md), [Sliding Window](05-sliding-window.md), and the fast/slow pointers used in [Linked Lists](07-linked-lists.md)) — the same "spot the signal, pick the structure, state the trade-off" muscle you build here transfers directly to those.

---

## Common Mistakes and Pitfalls

1. **Inserting before checking** — in Two Sum, `set(nums[i], i)` *before* looking up the complement lets an element pair with itself (`[3]`, target `6` would wrongly "match"). Look up first, insert second.
2. **Using a plain object as a counter with arbitrary keys** — `counts['constructor']` is already truthy on `{}`, numeric keys are coerced to strings (`obj[1]` and `obj['1']` are the same slot), and integer-like keys iterate before string keys. Use `Map`, or `Object.create(null)` when you need an object.
3. **Expecting value equality for object/array keys** — `new Set([[1,2],[1,2]]).size` is `2`. Key by a derived primitive (a joined string, a sorted signature) instead.
4. **Using one pass when the answer needs the whole collection** — "first non-repeating" or "most frequent" cannot be decided until every element has been counted. Build the map first, read it second.
5. **Mixing code-point iteration with code-unit indexing** — counting with `for…of` but indexing with `s[i]` returns wrong results (or `-1`) on emoji, because `for…of` walks whole code points while `s[i]` walks UTF-16 halves. Use one view consistently, or advance an index by `char.length`.
6. **Forgetting the key-building cost** — "O(1) lookup" assumes an O(1)-sized key. A string key of length `L` costs O(L) to hash, so Group Anagrams is O(n · L log L), not O(n).
7. **Skipping the "why not sort?" answer** — sort-and-scan is often O(n log n) with O(1) extra space and is a legitimate answer. State it, then explain what the hash structure buys you (O(n) time, original order preserved, or — for Longest Consecutive Sequence — the required bound).

---

## Rapid-Fire Interview Q&A

**Q: Why is HashMap considered the "first" pattern to learn?**
Because an unusually large share of "optimize this" interview problems reduce to the same trick: replace a repeated linear search with an O(1) hash lookup, at the cost of O(n) space.

**Q: How do you decide between `Set` and `Map` for a given problem?**
`Set`: you only need "have I seen this?" `Map`: you need to remember something *about* what you've seen — an index, a count, a first-seen position.

**Q: What's the actual complexity trade a hash table makes?**
Average O(1) lookup/insert/delete, at the cost of O(n) extra space — versus O(n) lookup and O(1) extra space for scanning a plain array.

**Q: Is HashMap lookup *guaranteed* O(1)?**
Only on average. Worst case is O(n) if many keys collide into the same bucket — rare in practice with modern engines, and treated as O(1) average unless the interviewer specifically asks about worst-case guarantees.

**Q: In Two Sum, why check for the complement *before* inserting the current number into the map?**
So a single element can't pair with itself — it can only pair with an *earlier* occurrence of the same value, which is only possible if that value legitimately appears more than once.

**Q: What's the difference between "Find Duplicates" and the classic "Contains Duplicate" problem?**
"Contains Duplicate" only needs one boolean answer, so it can short-circuit and return `true` the instant *any* repeat is found. "Find Duplicates" needs the complete list of every duplicate value, so it can't stop early.

**Q: What's the difference between "Intersection of Two Arrays" and "Intersection of Two Arrays II"?**
Plain intersection returns each shared value once (`Set`-based). The "II" variant keeps duplicates up to the minimum frequency shared between both arrays (frequency-`Map`-based) — always ask which one is wanted.

**Q: Why prefer `Map`/`Set` over a plain `Object` for this pattern in modern JavaScript?**
`Map`/`Set` accept any key type, guarantee insertion-order iteration, have an explicit `.size`, and can't be accidentally broken by a data value that collides with an inherited `Object.prototype` key name (e.g. `"constructor"`, `"toString"`).

**Q: What makes a good `Map` key for Group Anagrams, and why is the count signature faster than the sorted string?**
Any value that is identical for every anagram of a word and different otherwise: the sorted letters, or a 26-slot letter-count array joined with a separator. Sorting costs O(L log L) per word; counting costs O(L), so the total drops from O(n · L log L) to O(n · L) — but the count signature only works for a small, known alphabet.

**Q: Why is Longest Consecutive Sequence O(n) even though there is a `while` loop inside a `for` loop?**
The inner loop only runs from the *start* of a run (a number whose predecessor is absent), and each run is walked once, so across the whole `for` loop the inner steps total at most n. Remove the `num - 1` check and every element walks the remainder of its run, which is O(n²) for `1…n`.

---

## Senior-Level Interview Scenarios

### S1. "User-supplied strings become keys in your counter or cache. What can go wrong?"
Three things. **Correctness:** on a plain object, keys like `constructor` or `__proto__` collide with inherited members, and an attacker-controlled `__proto__` write can lead to prototype pollution; use `Map`, or `Object.create(null)` plus `Object.hasOwn`. **Resource use:** an unbounded map keyed by user input is a memory leak and a denial-of-service vector, so cap the number of keys and the key length, and evict (LRU or TTL) when it is a cache. **Time:** hashing a key costs O(key length), so a few huge keys are not "O(1)". Hash-collision worst cases exist in theory, but don't claim a specific runtime is vulnerable without checking. To verify, test with keys such as `__proto__`, `constructor`, empty strings, and very long strings.

### S2. "Count distinct users or find duplicates across billions of records. The map no longer fits in memory. What now?"
First check how much is really needed. For an **exact** answer, partition by `hash(key) % P` into files so that equal keys land in the same partition, then process each partition with an in-memory map (or sort externally and scan adjacent records). For an **approximate** answer with bounded memory, use a probabilistic structure: a Bloom filter answers membership with possible false positives but no false negatives, a Count-Min sketch estimates frequencies and can only overestimate, and HyperLogLog estimates distinct counts. Say which error you can accept, since the right choice depends on whether a wrong "seen before" costs a retry or an incident. Verify against an exact run on a sample.

### S3. "You build a composite or numeric key, such as `${a},${b}` or a price as a float. What are the pitfalls?"
Keys must be canonical and unambiguous. A joined string collides when parts contain the separator (`['a,b','c']` and `['a','b,c']` both give `a,b,c`), so escape the parts, use a separator that cannot occur, or length-prefix each part. `JSON.stringify` of an object depends on property order, so equal objects can produce different keys unless you sort or fix the order. Object and array keys use reference identity, so equal-looking values never match. Floats are risky: `0.1 + 0.2` is not `0.3`, so derive integer keys (store cents) or round deliberately. `Map` uses SameValueZero, so `NaN` matches itself and `0` matches `-0`, which may or may not be what you want. Test with near-collision inputs.

### S4. "When would you deliberately not use a hash map here?"
When something else gives a stronger guarantee for the actual requirements. If the input is already sorted, [Two Pointers](04-two-pointers.md) solves pair-sum problems in O(1) extra space. If n is small, a linear scan is simpler and often just as fast. If you need ordered iteration or range queries ("the next larger key"), a hash map has no sorted order; sort or use a tree-like or heap structure. If memory is tight, sort-and-scan trades O(n log n) time for little extra space, and for Longest Consecutive Sequence the O(n) bound is exactly why the hash set is the right choice. If worst-case guarantees matter more than the average, prefer a structure with a deterministic bound. State the requirement that drives the choice.

---

## Key Terms Glossary

- **Hash table / HashMap** — a data structure mapping keys to values via a hash function, giving average O(1) insert/lookup/delete.
- **Hash collision** — when two different keys hash to the same bucket; handled internally by the engine, and the reason worst-case lookup is O(n) even though average case is O(1).
- **Time–space trade-off** — spending extra memory (a hash table) to reduce time complexity (avoiding repeated linear scans).
- **Brute force** — the naive, usually O(n²) or worse, first-pass solution to a problem; always worth stating before you optimize.
- **SameValueZero** — the equality algorithm `Map`, `Set`, and `Array.prototype.includes()` use for comparing keys/values; identical to `===` except it treats `NaN` as equal to itself.
- **Frequency map** — a `Map`/`Object` recording how many times each distinct value occurs in a collection; the backbone of Problems 2 and 3 above.
- **Complement** — in a sum-pair problem, the value that, added to the current element, equals the target (`target - nums[i]`).
- **Canonical key** — a value computed from an item so that all items considered "equivalent" (e.g. anagrams) map to the same key; the basis of group-by-hash problems.

---

## Related Topics

- [Subarray Sum Equals K](02-arrays-and-strings.md#problem-6-subarray-sum-equals-k) — a prefix-sum count map, the hashing trick applied to ranges.
- [Find Pair With Target Sum](04-two-pointers.md#problem-1-find-pair-with-target-sum) — the sorted-input alternative to Two Sum that needs no map.
- [Longest Substring Without Repeating Characters](05-sliding-window.md#problem-1-longest-substring-without-repeating-characters) — a hash map or set tracks what is inside the window.
- [Top K Frequent Elements](11-heaps-and-priority-queues.md#problem-2-top-k-frequent-elements) — builds a frequency map, then selects the top entries with a heap.
- [Clone Graph](12-graphs.md#problem-6-clone-graph) — a map from original to copy prevents cloning a node twice.
- [Implement Trie (Prefix Tree)](16-tries-and-advanced-structures.md#problem-1-implement-trie-prefix-tree) — an alternative to a hash set when you need prefix queries.
- [Memoize](18-frontend-coding-utilities.md#problem-3-memoize) — a hash map used as a cache in production-style code.

---

## Further Reading

- [MDN: Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
- [MDN: Object.hasOwn()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/hasOwn)
- [MDN: Array.prototype.includes()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes)
- [MDN: Equality comparisons and sameness (SameValueZero)](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Equality_comparisons_and_sameness)
