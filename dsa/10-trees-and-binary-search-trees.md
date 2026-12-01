# Trees and Binary Search Trees

> Trees are the first truly recursive data structure most candidates meet in interviews — and they expose weak recursion skills instantly, which is exactly why interviewers love them. This chapter covers tree terminology, the four traversals (three depth-first orders plus BFS level order), binary search tree operations with their **O(h)** complexity story, and five canonical problems from Maximum Depth to Serialize/Deserialize. The iterative traversals here lean on the explicit stack technique from [Stacks and Queues](08-stacks-and-queues.md), the recursion mechanics come from [Recursion and Backtracking](09-recursion-and-backtracking.md), and BFS on trees is the warm-up for BFS on arbitrary graphs in [Graphs](12-graphs.md).

## Table of Contents

1. [Quick Summary — Trees](#quick-summary--trees)
2. [Tree Terminology and the TreeNode Class](#tree-terminology-and-the-treenode-class)
3. [The Four Traversals](#the-four-traversals)
4. [BST Operations: Search, Insert, Delete](#bst-operations-search-insert-delete)
5. [Balanced Trees: AVL and Red-Black at a Glance](#balanced-trees-avl-and-red-black-at-a-glance)
6. [Problem 1: Maximum Depth of Binary Tree](#problem-1-maximum-depth-of-binary-tree)
7. [Problem 2: Binary Tree Level Order Traversal](#problem-2-binary-tree-level-order-traversal)
8. [Problem 3: Validate Binary Search Tree](#problem-3-validate-binary-search-tree)
9. [Problem 4: Lowest Common Ancestor](#problem-4-lowest-common-ancestor)
10. [Problem 5: Serialize and Deserialize Binary Tree](#problem-5-serialize-and-deserialize-binary-tree)
11. [The General Approach: How To Solve Any Tree Problem](#the-general-approach-how-to-solve-any-tree-problem)
12. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
13. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
14. [Key Terms Glossary](#key-terms-glossary)
15. [Further Reading](#further-reading)

---

## Quick Summary — Trees

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Depth", "height", "diameter", "balanced?" | Postorder recursion — compute children first, combine | O(n) time, O(h) space |
| "Level by level", "zigzag", "right side view" | BFS with a queue, process one level per loop iteration | O(n) time, O(w) space |
| "Sorted order from a BST", "kth smallest" | Inorder traversal — BST inorder is sorted | O(n) time, O(h) space |
| "Is it a valid BST?" | Recursion with min/max bounds (not parent-child checks) | O(n) time, O(h) space |
| "Search/insert/delete in a BST" | Value-guided descent — go left if smaller, right if larger | O(h) time |
| "Common ancestor" | BST: value-guided descent; general tree: postorder recursion | O(h) / O(n) time |
| "Reconstruct/transmit a tree" | Preorder serialization with explicit null markers | O(n) time and space |

The one-sentence version: **almost every tree problem is "pick one of four traversal orders, then decide what to compute at each node" — and for BSTs, exploit the fact that inorder traversal visits values in sorted order.**

---

## Tree Terminology and the TreeNode Class

A **binary tree** is a linked structure where each node has at most two children. The vocabulary comes up constantly, so lock it in:

- **Root** — the single top node with no parent.
- **Leaf** — a node with no children.
- **Depth of a node** — number of edges from the root down to it (root has depth 0).
- **Height of a node** — number of edges on the longest path from it down to a leaf (a leaf has height 0). The **height of the tree** is the height of the root.
- **Balanced** — for every node, the heights of its left and right subtrees differ by at most 1. Balance is what keeps h ≈ log n.
- **Complete** — every level is full except possibly the last, which is filled left to right. Heaps exploit this shape (see [Heaps and Priority Queues](11-heaps-and-priority-queues.md)).
- **Full** — every node has either 0 or 2 children.

The standard interview node class — memorize it, interviewers expect you to write it without thinking:

```js
class TreeNode {
  constructor(val, left = null, right = null) {
    this.val = val;
    this.left = left;
    this.right = right;
  }
}
```

A **binary search tree (BST)** adds an ordering invariant: for every node, *all* values in the left subtree are smaller and *all* values in the right subtree are larger. Note the word *all* — the invariant applies to entire subtrees, not just immediate children. That distinction is the source of the most famous BST bug (see Problem 3).

---

## The Four Traversals

Three are depth-first and differ only in **when you visit the current node** relative to its children; the fourth is breadth-first.

| Traversal | Order | Typical use |
|---|---|---|
| Preorder | node → left → right | Copying/serializing a tree, prefix expressions |
| Inorder | left → node → right | **Sorted output from a BST** — the key BST fact |
| Postorder | left → right → node | Computing subtree properties (height, size), deleting a tree |
| Level order (BFS) | level 0, level 1, … | Anything phrased "level by level", shortest path in a tree |

Recursive versions of the three DFS orders — identical skeleton, the visit line moves:

```js
function preorder(node, result = []) {
  if (node === null) return result;
  result.push(node.val);            // visit before children
  preorder(node.left, result);
  preorder(node.right, result);
  return result;
}

function inorder(node, result = []) {
  if (node === null) return result;
  inorder(node.left, result);
  result.push(node.val);            // visit between children — sorted for a BST
  inorder(node.right, result);
  return result;
}

function postorder(node, result = []) {
  if (node === null) return result;
  postorder(node.left, result);
  postorder(node.right, result);
  result.push(node.val);            // visit after children
  return result;
}
```

All three run in **O(n) time** and **O(h) space** for the call stack — O(log n) on a balanced tree, O(n) on a degenerate one.

Interviewers sometimes ask for an **iterative** version to confirm you understand that recursion is just an implicit stack — the explicit-stack pattern from [Stacks and Queues](08-stacks-and-queues.md). Iterative inorder is the most instructive:

```js
function inorderIterative(root) {
  const result = [];
  const stack = [];
  let current = root;
  while (current !== null || stack.length > 0) {
    while (current !== null) {       // dive left, stacking ancestors
      stack.push(current);
      current = current.left;
    }
    current = stack.pop();           // leftmost unvisited node
    result.push(current.val);
    current = current.right;         // then explore its right subtree
  }
  return result;
}
```

**Level order (BFS)** uses a queue instead of a stack — this is the same template you will reuse on graphs in [Graphs](12-graphs.md):

```js
function levelOrderValues(root) {
  if (root === null) return [];
  const result = [];
  const queue = [root];
  while (queue.length > 0) {
    const node = queue.shift();
    result.push(node.val);
    if (node.left) queue.push(node.left);
    if (node.right) queue.push(node.right);
  }
  return result;
}
```

BFS runs in **O(n) time** and **O(w) space**, where w is the maximum width of the tree — up to n/2 for a complete tree, so worst-case O(n).

---

## BST Operations: Search, Insert, Delete

All three BST operations are **value-guided descents**: compare the target with the current node, go left or right, never both. That single comparison per level is why they cost **O(h)** — O(log n) when the tree is balanced, but **degenerating to O(n)** when it isn't. Insert sorted data into a naive BST and you get a linked list in disguise: every node has only a right child, h = n, and your "fast" tree is no faster than a linear scan.

```js
function bstSearch(root, target) {
  let node = root;
  while (node !== null && node.val !== target) {
    node = target < node.val ? node.left : node.right;
  }
  return node; // null if absent
}

function bstInsert(root, val) {
  if (root === null) return new TreeNode(val);
  if (val < root.val) root.left = bstInsert(root.left, val);
  else if (val > root.val) root.right = bstInsert(root.right, val);
  return root; // duplicates ignored
}

function bstDelete(root, val) {
  if (root === null) return null;
  if (val < root.val) {
    root.left = bstDelete(root.left, val);
  } else if (val > root.val) {
    root.right = bstDelete(root.right, val);
  } else {
    // Case 1 & 2: zero or one child — splice the node out.
    if (root.left === null) return root.right;
    if (root.right === null) return root.left;
    // Case 3: two children — replace with inorder successor
    // (smallest value in the right subtree), then delete that successor.
    let successor = root.right;
    while (successor.left !== null) successor = successor.left;
    root.val = successor.val;
    root.right = bstDelete(root.right, successor.val);
  }
  return root;
}
```

| Operation | Balanced BST | Degenerate BST |
|---|---|---|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

Delete is the one interviewers probe: **the two-children case** is handled by swapping in the inorder successor (or predecessor), which preserves the BST invariant because the successor is by definition the next value in sorted order.

---

## Balanced Trees: AVL and Red-Black at a Glance

You will almost never be asked to implement a self-balancing tree in an interview — but you **will** be asked why they exist. Concept-level answers:

- **The problem:** a plain BST guarantees nothing about h. Adversarial or sorted input drives h to n and every operation to O(n).
- **The fix:** on each insert/delete, perform local restructurings called **rotations** — O(1) pointer surgeries that shift height from one side of a node to the other without breaking the ordering invariant. Rotations are what *buy* you the guarantee h = O(log n), and therefore guaranteed O(log n) search/insert/delete regardless of input order.
- **AVL trees** rebalance aggressively (subtree heights differ by at most 1) — slightly faster lookups, more rotation work on writes.
- **Red-black trees** tolerate looser balance (longest path ≤ 2× shortest) — fewer rotations per write, which is why **standard libraries and databases prefer them**: Java's `TreeMap`, C++'s `std::map`, and the Linux kernel's scheduler all use red-black trees; databases use the related B-tree family for disk-friendly branching.

The interview takeaway: say "I'd use a self-balancing BST — conceptually an AVL or red-black tree — to guarantee O(log n)" and explain rotations in one sentence. Nobody expects the implementation. JavaScript has no built-in sorted map, so in practice you'd sort an array or hand-roll a heap from [Heaps and Priority Queues](11-heaps-and-priority-queues.md) depending on the operations needed.

---

## Problem 1: Maximum Depth of Binary Tree

**Problem statement:** Given the root of a binary tree, return its maximum depth — the number of nodes along the longest path from the root down to the farthest leaf.

```text
Input:  root = [3, 9, 20, null, null, 15, 7]

    3
   / \
  9  20
     / \
    15  7

Output: 3   (path 3 → 20 → 15 or 3 → 20 → 7)
```

**Brute force:** there is no meaningfully worse approach — any solution must touch every node, so the floor is O(n). The "brute force vs. optimal" distinction here is recursive elegance vs. manual bookkeeping, not asymptotics.

**Approach:** classic postorder thinking — **the depth of a tree is 1 plus the depth of its deeper subtree**. Ask each child for its depth, take the max, add 1 for yourself. The base case is the empty tree with depth 0.

```js
function maxDepth(root) {
  if (root === null) return 0;
  return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

**Trace:** on the example tree —

```text
maxDepth(3)
├─ maxDepth(9)  → leaves have null children → 1 + max(0, 0) = 1
└─ maxDepth(20)
   ├─ maxDepth(15) → 1 + max(0, 0) = 1
   └─ maxDepth(7)  → 1 + max(0, 0) = 1
   → 1 + max(1, 1) = 2
→ 1 + max(1, 2) = 3 ✓
```

**Complexity:** O(n) time — every node visited once; O(h) space for the recursion stack (O(log n) balanced, O(n) degenerate).

**Edge cases:**
- Empty tree (`root === null`) → 0.
- Single node → 1.
- Completely skewed tree (every node only has a left child) → depth n, and the recursion stack is equally deep — mention stack-overflow risk for huge inputs and the iterative BFS alternative.

---

## Problem 2: Binary Tree Level Order Traversal

**Problem statement:** Given the root of a binary tree, return the node values grouped level by level — an array of arrays, one inner array per level, left to right.

```text
Input:  root = [3, 9, 20, null, null, 15, 7]

    3
   / \
  9  20
     / \
    15  7

Output: [[3], [9, 20], [15, 7]]
```

**Brute force:** compute the tree's height, then for each level d run a full DFS collecting only nodes at depth d — O(n · h) time because each pass re-walks the whole tree.

**Approach:** BFS with a queue, with one twist over plain BFS — **snapshot the queue length at the start of each outer iteration**. That count is exactly the number of nodes on the current level, so draining exactly that many nodes (while enqueueing their children) produces one complete level per pass. An index pointer avoids the O(n) cost of `Array.prototype.shift` on large inputs.

```js
function levelOrder(root) {
  if (root === null) return [];
  const result = [];
  const queue = [root];
  let head = 0; // read pointer — avoids O(n) shift()
  while (head < queue.length) {
    const levelSize = queue.length - head;
    const level = [];
    for (let i = 0; i < levelSize; i++) {
      const node = queue[head++];
      level.push(node.val);
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
    result.push(level);
  }
  return result;
}
```

**Trace:**

```text
queue = [3], head = 0
Pass 1: levelSize = 1 → visit 3, enqueue 9, 20       → level [3],      result [[3]]
Pass 2: levelSize = 2 → visit 9 (no children),
                        visit 20, enqueue 15, 7      → level [9, 20],  result [[3], [9, 20]]
Pass 3: levelSize = 2 → visit 15, visit 7            → level [15, 7],  result [[3], [9, 20], [15, 7]] ✓
```

**Complexity:** O(n) time — each node enqueued and dequeued once; O(n) space for the queue and output (the queue alone peaks at the widest level, up to n/2 nodes).

**Edge cases:**
- Empty tree → `[]`, not `[[]]`.
- Single node → `[[val]]`.
- Skewed tree → n levels of one node each — the queue never holds more than one node, but the result has n inner arrays.

The level-size snapshot is the same trick behind **multi-source BFS** problems like Rotting Oranges in [Graphs](12-graphs.md).

---

## Problem 3: Validate Binary Search Tree

**Problem statement:** Given the root of a binary tree, determine whether it is a valid BST: every node's left subtree contains only values strictly less than the node, every right subtree only values strictly greater, and both subtrees are themselves BSTs.

```text
Input:  root = [5, 1, 4, null, null, 3, 6]

    5
   / \
  1   4
     / \
    3   6

Output: false   (4 is in the right subtree of 5 but 4 < 5)
```

**Brute force:** for every node, scan its entire left subtree to confirm all values are smaller and its entire right subtree to confirm all are larger — O(n²) in a skewed tree because each node re-scans its descendants.

**The classic bug first:** comparing each node only to its **immediate children** (`node.left.val < node.val < node.right.val`) is wrong. Consider:

```text
    5
   / \
  4   6
     / \
    3   7
```

Every parent-child pair checks out locally — 3 < 6 — yet 3 sits in the right subtree of 5 while being smaller than 5. The invariant is about **entire subtrees**, not children.

**Approach:** pass down the **valid range** each node must fall in. The root may be anything in (−∞, +∞). Going left tightens the upper bound to the parent's value; going right tightens the lower bound. A node is valid if it lies strictly inside its inherited bounds — this encodes "all ancestors' constraints" in two numbers.

```js
function isValidBST(root) {
  function validate(node, min, max) {
    if (node === null) return true;
    if (node.val <= min || node.val >= max) return false;
    return validate(node.left, min, node.val) &&
           validate(node.right, node.val, max);
  }
  return validate(root, -Infinity, Infinity);
}
```

**Trace:** on the example input —

```text
validate(5, -∞, +∞)  → -∞ < 5 < +∞ ✓
├─ validate(1, -∞, 5) → -∞ < 1 < 5 ✓, both children null → true
└─ validate(4,  5, +∞) → 4 >= min? 4 <= 5 → fails "val <= min" check → false
→ overall false ✓
```

And on the buggy-check tree above: `validate(3, 5, 6)` fires `3 <= 5` → false — the bounds catch what parent-child comparison missed. ✓

**The inorder alternative:** since inorder traversal of a BST yields strictly increasing values, traverse inorder and verify each value exceeds the previous one — same O(n)/O(h) complexity, and some find it easier to reason about. The bounds version generalizes better (e.g., to counting valid subtrees), so know both.

**Complexity:** O(n) time — each node checked once against two numbers; O(h) recursion space.

**Edge cases:**
- Duplicate values — the standard definition rejects them (`<=`/`>=` checks); confirm with your interviewer.
- Node values equal to `-Infinity`/`Infinity` sentinels — if values can be unbounded, use `null` bounds with explicit checks instead.
- Single node → always valid.
- The bug tree above — always test your solution against a tree that defeats parent-child-only checks.

---

## Problem 4: Lowest Common Ancestor

**Problem statement:** Given a tree and two nodes p and q that are guaranteed to exist in it, return their **lowest common ancestor** — the deepest node that has both p and q in its subtree. A node counts as an ancestor of itself. Two variants appear in interviews: the **BST version** (exploit ordering) and the **general binary tree version** (recursion).

```text
BST input:  root = [6, 2, 8, 0, 4, 7, 9], p = 2, q = 8

        6
       / \
      2   8
     / \ / \
    0  4 7  9

Output: 6   (p and q lie on opposite sides of 6)
```

**Brute force:** record the root-to-p path and root-to-q path (each O(n) to find), then walk both paths in lockstep and return the last common node — O(n) time but O(n) extra space for the paths, and two full searches.

**Approach (BST):** use the ordering — at each node, if **both** values are smaller, the answer lies left; if both are larger, it lies right; **the first node where they split (or where you land on p or q itself) is the LCA**, because going any deeper would abandon one of them.

```js
function lowestCommonAncestorBST(root, p, q) {
  let node = root;
  while (node !== null) {
    if (p.val < node.val && q.val < node.val) node = node.left;
    else if (p.val > node.val && q.val > node.val) node = node.right;
    else return node; // split point, or node equals p or q
  }
  return null;
}
```

**Trace (BST):** p = 2, q = 8 at node 6 → 2 < 6 but 8 > 6 → split → return 6 ✓. Second check with p = 2, q = 4: at 6, both < 6 → go left to 2; at 2, p.val is not < 2 and not > 2 → return 2 — correct, since 2 is an ancestor of 4 and of itself ✓.

**Approach (general binary tree):** no ordering to guide you, so use **postorder recursion**. Define `lca(node)` to return: p or q if the node is one of them, else whatever its subtrees report. If **both** subtrees report something non-null, the current node is the split point — return it. If only one side reports, bubble that result up.

```js
function lowestCommonAncestor(root, p, q) {
  if (root === null || root === p || root === q) return root;
  const left = lowestCommonAncestor(root.left, p, q);
  const right = lowestCommonAncestor(root.right, p, q);
  if (left !== null && right !== null) return root; // p and q straddle this node
  return left !== null ? left : right;
}
```

**Trace (general):** tree below, p = 5, q = 1 —

```text
        3
       / \
      5   1
     / \ / \
    6  2 0  8

lca(3):
├─ lca(5) → root === p → return 5   (no need to look deeper)
└─ lca(1) → root === q → return 1
both sides non-null → return 3 ✓
```

**Complexity:** BST version O(h) time, O(1) space — pure descent. General version O(n) time (may visit every node), O(h) recursion space.

**Edge cases:**
- One node is the ancestor of the other → the ancestor itself is the LCA (handled by the `root === p || root === q` early return).
- p or q equals the root → root.
- If nodes are **not** guaranteed to exist, the general version silently returns the one it found — you'd need an existence check first; worth saying out loud.

---

## Problem 5: Serialize and Deserialize Binary Tree

**Problem statement:** Design two functions: `serialize(root)` converts a binary tree to a string, and `deserialize(data)` reconstructs the identical tree from that string. Any format works as long as the round trip is exact.

```text
Input tree:

    1
   / \
  2   3
     / \
    4   5

serialize   → "1,2,#,#,3,4,#,#,5,#,#"
deserialize → the same tree
```

**Brute force:** store both inorder and preorder traversals and reconstruct from the pair — works only when values are unique, costs two arrays, and the reconstruction logic is fiddly. There is a cleaner way.

**Approach:** **preorder with explicit null markers**. Plain preorder is ambiguous — you can't tell where a left subtree ends — but writing a `#` for every null child removes all ambiguity: the string becomes a complete recipe. Deserialization consumes tokens left to right with a single advancing index, building node → left subtree → right subtree in the same order they were written. No lookahead, no searching.

```js
function serialize(root) {
  const parts = [];
  function walk(node) {
    if (node === null) {
      parts.push('#');
      return;
    }
    parts.push(String(node.val));
    walk(node.left);
    walk(node.right);
  }
  walk(root);
  return parts.join(',');
}

function deserialize(data) {
  const tokens = data.split(',');
  let index = 0;
  function build() {
    const token = tokens[index++];
    if (token === '#') return null;
    const node = new TreeNode(Number(token));
    node.left = build();   // preorder: left subtree comes next in the stream
    node.right = build();
    return node;
  }
  return build();
}
```

**Trace:** serialize visits 1 → 2 → null → null → 3 → 4 → null → null → 5 → null → null, producing `"1,2,#,#,3,4,#,#,5,#,#"`. Deserialize:

```text
tokens: [1, 2, #, #, 3, 4, #, #, 5, #, #]
build() reads 1 → node 1
  left:  build() reads 2 → node 2
    left:  reads # → null
    right: reads # → null        node 2 complete (leaf)
  right: build() reads 3 → node 3
    left:  reads 4 → node 4; its children read #, # → leaf
    right: reads 5 → node 5; its children read #, # → leaf
→ exact original tree, all 11 tokens consumed ✓
```

**Complexity:** O(n) time for both directions — every node and null slot handled once (2n + 1 tokens total); O(n) space for the output string and recursion stack.

**Edge cases:**
- Empty tree → serializes to `"#"`, deserializes back to `null`.
- Negative or multi-digit values — the comma delimiter handles them; a character-per-node format would not.
- Values that could collide with the sentinel — `#` is safe for numeric values; pick the sentinel carefully for string-valued trees.
- Very deep trees → recursion depth equals tree height; an explicit stack version avoids overflow.

---

## The General Approach: How To Solve Any Tree Problem

1. **Decide the traversal order first.** Need children's answers before the node's? Postorder. Need ancestor context passed down? Preorder with parameters. Need sorted order from a BST? Inorder. Need level grouping or shortest distance? BFS.
2. **Define what each recursive call returns** — a number, a boolean, a node, or a small tuple. Writing the return contract in one sentence ("returns the height of this subtree") prevents most bugs.
3. **Nail the base case** — almost always `node === null`, and its return value falls out of the contract (0 for counts, `true` for vacuous validity, `null` for searches).
4. **Exploit the BST invariant if you have one** — value-guided descent turns O(n) scans into O(h) walks, and inorder gives you sorted order for free.
5. **Pass constraints down, bubble results up** — bounds, running sums, and ancestor info travel as parameters; subtree answers travel as return values. Validate BST and LCA are the archetypes of each direction.
6. **State complexity in terms of h, then split cases** — "O(h), which is O(log n) balanced and O(n) worst case" shows you understand the degenerate-tree risk.
7. **Test on three trees:** empty, single node, and a fully skewed chain — they break more candidate solutions than any 20-node example.

## Common Mistakes and Pitfalls

1. **Validating a BST by comparing parents to immediate children only** — the invariant covers whole subtrees; use min/max bounds or inorder monotonicity.
2. **Confusing depth and height** — depth is measured from the root down, height from leaves up; off-by-one answers follow from mixing them.
3. **Quoting O(log n) for BST operations without qualification** — it's O(h), and h is only logarithmic when the tree is balanced; sorted inserts give you O(n).
4. **Forgetting the null base case** — `node.left` on `null` throws immediately; every recursive tree function starts with the null check.
5. **Using `Array.prototype.shift()` as a queue in BFS on large trees** — it's O(n) per call in most engines; use a head-index pointer or a real deque.
6. **Serializing with plain preorder and no null markers** — the result is ambiguous and cannot be deserialized; the `#` sentinels are what make the format a complete recipe.
7. **Mutating the tree during traversal without a plan** — delete-while-iterating bugs; BST delete in particular must return the (possibly new) subtree root and reattach it.
8. **Ignoring recursion depth on skewed trees** — a 10⁵-node chain overflows the call stack in JavaScript; know the iterative rewrite with an explicit stack.

## Rapid-Fire Interview Q&A

**Q: Why is inorder traversal of a BST sorted?**
By induction: inorder visits the left subtree (all smaller values, sorted by induction), then the node, then the right subtree (all larger, sorted) — concatenating three sorted, correctly ordered ranges yields sorted output.

**Q: What's the difference between a complete and a full binary tree?**
Complete: all levels full except possibly the last, filled left to right — the heap shape. Full: every node has 0 or 2 children. A tree can be either, both, or neither.

**Q: When do BST operations degrade to O(n)?**
When the tree degenerates into a chain — e.g., inserting already-sorted data — so h = n. Self-balancing trees (AVL, red-black) prevent this via rotations.

**Q: What do rotations actually do?**
They're O(1) local pointer rearrangements that reduce the height difference between a node's subtrees while preserving the BST ordering invariant — the mechanism that guarantees h = O(log n).

**Q: How do you do level-order traversal without a nested array mess?**
BFS with a queue, snapshotting `queue.length` at the start of each pass — that count is exactly the current level's size, so one inner loop produces one level.

**Q: BST LCA vs. general-tree LCA — what changes?**
The BST version descends by comparing values and runs in O(h) with O(1) space; the general version needs postorder recursion over potentially the whole tree — O(n) time, O(h) stack.

**Q: Why preorder (not inorder) for serialization?**
Preorder writes the root first, so deserialization can rebuild top-down by consuming tokens in order. Inorder alone can't even distinguish differently shaped trees with the same sorted values.

**Q: How would you check if a tree is height-balanced in one pass?**
Postorder: return the subtree height, but propagate a sentinel (e.g., −1) the moment any node's children differ by more than 1 — O(n) instead of the naive O(n log n).

## Key Terms Glossary

- **Root** — the unique node with no parent; entry point of the tree.
- **Leaf** — a node with no children.
- **Depth** — edge count from the root to a node.
- **Height** — edge count from a node to its deepest descendant leaf; tree height = root's height.
- **Balanced tree** — subtree heights differ by at most 1 at every node, guaranteeing h = O(log n).
- **Complete tree** — all levels full except possibly the last, filled left to right.
- **Full tree** — every node has exactly 0 or 2 children.
- **BST invariant** — for every node, all left-subtree values are smaller and all right-subtree values are larger.
- **Inorder successor** — the next node in sorted order; the smallest value in the right subtree when one exists.
- **Rotation** — an O(1) local restructuring that rebalances a tree without violating the BST invariant.
- **Serialization** — encoding a tree into a flat format (string/array) such that the exact structure can be reconstructed.

## Further Reading

- [Binary search tree — Wikipedia](https://en.wikipedia.org/wiki/Binary_search_tree)
- [Tree traversal — Wikipedia](https://en.wikipedia.org/wiki/Tree_traversal)
- [AVL tree — Wikipedia](https://en.wikipedia.org/wiki/AVL_tree)
- [Red–black tree — Wikipedia](https://en.wikipedia.org/wiki/Red%E2%80%93black_tree)
- [Lowest common ancestor — Wikipedia](https://en.wikipedia.org/wiki/Lowest_common_ancestor)
- [Classes — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes)
