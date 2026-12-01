# Graphs

> Graphs are the final boss of interview data structures — not because any single algorithm is hard, but because you must first *recognize* that a problem is a graph problem (grids, prerequisites, networks, and state machines all qualify), then pick the right representation and traversal. This chapter covers adjacency lists, BFS/DFS templates, cycle detection, topological sorting, Union-Find, Dijkstra, and MSTs — reusing the queue/stack machinery from [Stacks and Queues](08-stacks-and-queues.md), the level-order BFS from [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md) (a tree is just a connected acyclic graph), and the `MinHeap` from [Heaps and Priority Queues](11-heaps-and-priority-queues.md) as Dijkstra's engine.

## Table of Contents

1. [Quick Summary — Graphs](#quick-summary--graphs)
2. [Graph Flavors and Representations](#graph-flavors-and-representations)
3. [BFS and DFS Templates](#bfs-and-dfs-templates)
4. [Grids Are Implicit Graphs](#grids-are-implicit-graphs)
5. [Cycle Detection and Topological Sorting](#cycle-detection-and-topological-sorting)
6. [Union-Find (Disjoint Set Union)](#union-find-disjoint-set-union)
7. [Shortest Paths: BFS, Dijkstra, Bellman-Ford](#shortest-paths-bfs-dijkstra-bellman-ford)
8. [Minimum Spanning Trees and Strongly Connected Components](#minimum-spanning-trees-and-strongly-connected-components)
9. [Problem 1: Number of Islands](#problem-1-number-of-islands)
10. [Problem 2: Course Schedule](#problem-2-course-schedule)
11. [Problem 3: Number of Connected Components](#problem-3-number-of-connected-components)
12. [Problem 4: Network Delay Time (Dijkstra)](#problem-4-network-delay-time-dijkstra)
13. [Problem 5: Rotting Oranges (Multi-Source BFS)](#problem-5-rotting-oranges-multi-source-bfs)
14. [Problem 6: Clone Graph](#problem-6-clone-graph)
15. [Problem 7: Pacific Atlantic Water Flow](#problem-7-pacific-atlantic-water-flow)
16. [Problem 8: Word Ladder](#problem-8-word-ladder)
17. [Matrix and Grid Traversal Patterns](#matrix-and-grid-traversal-patterns)
18. [The General Approach: How To Solve Any Graph Problem](#the-general-approach-how-to-solve-any-graph-problem)
19. [Common Mistakes and Pitfalls](#common-mistakes-and-pitfalls)
20. [Rapid-Fire Interview Q&A](#rapid-fire-interview-qa)
21. [Senior-Level Interview Scenarios](#senior-level-interview-scenarios)
22. [Key Terms Glossary](#key-terms-glossary)
23. [Related Topics](#related-topics)
24. [Further Reading](#further-reading)

---

## Quick Summary — Graphs

| Signal in the problem statement | Technique | Complexity |
|---|---|---|
| "Shortest path", unweighted edges | BFS with queue + visited set | O(V + E) |
| "Shortest path", non-negative weights | Dijkstra with a min-heap | O((V + E) log V) |
| "Reachable?", "connected regions", flood fill | DFS or BFS from each unvisited node | O(V + E) |
| "Prerequisites", "ordering", "can finish?" | Topological sort (Kahn's) — doubles as cycle detection | O(V + E) |
| "Merge groups", "same network?", dynamic connectivity | Union-Find (DSU) | ~O(α(n)) per op |
| "Grid of cells", "islands", "spread/infection" | Grid = implicit graph; BFS/DFS with directions array | O(rows · cols) |
| "Minimum cost to connect everything" | MST — Kruskal (DSU) or Prim (heap) | O(E log E) |
| "Does a cycle exist?" (directed) | Three-color DFS or Kahn's leftover check | O(V + E) |
| "Copy a graph", "deep clone" | BFS/DFS with an original → clone `Map` (doubles as visited) | O(V + E) |
| "Which cells reach the border/ocean" | Reverse the flow: multi-source BFS from the border, intersect the results | O(rows · cols) |
| "Fewest word/state transformations" | BFS over an implicit graph; wildcard buckets generate neighbors | O(N · L²) |

The one-sentence version: **model the problem as nodes and edges, build an adjacency list, then pick BFS (shortest/level-wise), DFS (exhaustive/structural), topological sort (ordering/cycles), DSU (connectivity under merging), or Dijkstra (weighted shortest path).**

---

## Graph Flavors and Representations

**Flavors** — four orthogonal axes, each changing which algorithms apply:

- **Directed vs. undirected** — edges are one-way arrows or two-way links. Undirected edge (u, v) is stored as two directed edges.
- **Weighted vs. unweighted** — edges carry costs or not. Unweighted shortest path = BFS; weighted needs Dijkstra or Bellman-Ford.
- **Cyclic vs. acyclic** — a **DAG** (directed acyclic graph) is the special case that admits topological ordering; dependency systems (builds, course prerequisites, spreadsheets) are DAGs *if* they're well-formed.
- **Connected vs. disconnected** — never assume one component; most traversals need an outer loop over all nodes.

**Representations** — interviews default to the adjacency list:

| Representation | Space | Check edge (u, v) | Iterate neighbors of u | Best for |
|---|---|---|---|---|
| **Adjacency list** | O(V + E) | O(degree(u)) | O(degree(u)) | Sparse graphs — the interview default |
| **Adjacency matrix** | O(V²) | O(1) | O(V) | Dense graphs, repeated edge queries |
| **Edge list** | O(E) | O(E) | O(E) | Kruskal (sort all edges), DSU problems |

Problems hand you an **edge list**; your first move is almost always converting it to an adjacency list — a `Map` from node to neighbor array. Memorize this builder:

```js
function buildAdjList(n, edges, directed = false) {
  const graph = new Map();
  for (let v = 0; v < n; v++) graph.set(v, []); // include isolated vertices
  for (const [u, v] of edges) {
    graph.get(u).push(v);
    if (!directed) graph.get(v).push(u);
  }
  return graph;
}
```

Pre-seeding every vertex matters — isolated nodes exist in connectivity problems, and `graph.get(u)` returning `undefined` mid-traversal is a classic crash. For weighted graphs, store `[neighbor, weight]` pairs instead of bare neighbors.

---

## BFS and DFS Templates

Both visit every node and edge once — **O(V + E) time** — and differ only in exploration order: BFS expands in rings of increasing distance (queue), DFS dives deep before backtracking (stack or recursion). One non-negotiable difference from trees: graphs have cycles, so a **visited set is mandatory** or you loop forever.

**BFS** — the tool for shortest paths in **unweighted** graphs, because the first time BFS reaches a node is provably via a minimum-edge path:

```js
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];
  const dist = new Map([[start, 0]]);
  let head = 0; // index pointer beats O(n) shift()
  while (head < queue.length) {
    const node = queue[head++];
    for (const next of graph.get(node)) {
      if (visited.has(next)) continue;
      visited.add(next);              // mark when ENQUEUING, not when dequeuing
      dist.set(next, dist.get(node) + 1);
      queue.push(next);
    }
  }
  return dist;
}
```

Mark nodes visited **when enqueuing** — marking on dequeue lets the same node enter the queue multiple times, inflating O(V + E) toward O(V · E) on dense graphs.

**DFS, recursive** — natural for structural questions (components, cycle detection, topological order):

```js
function dfs(graph, start, visited = new Set()) {
  visited.add(start);
  for (const next of graph.get(start)) {
    if (!visited.has(next)) dfs(graph, next, visited);
  }
  return visited;
}
```

**DFS, iterative** — same traversal with an explicit stack (see [Stacks and Queues](08-stacks-and-queues.md)); mandatory knowledge because recursion overflows on long paths (~10⁴ frames in most JS engines):

```js
function dfsIterative(graph, start) {
  const visited = new Set();
  const stack = [start];
  while (stack.length > 0) {
    const node = stack.pop();
    if (visited.has(node)) continue; // may be stacked twice before first visit
    visited.add(node);
    for (const next of graph.get(node)) {
      if (!visited.has(next)) stack.push(next);
    }
  }
  return visited;
}
```

Both: **O(V + E) time, O(V) space** (visited set plus queue/stack/recursion depth).

---

## Grids Are Implicit Graphs

A 2-D grid is a graph you never build: each cell is a node, and its up/down/left/right neighbors are its edges, generated on the fly with the **directions array idiom**:

```js
const directions = [[1, 0], [-1, 0], [0, 1], [0, -1]];

function gridNeighbors(grid, r, c) {
  const result = [];
  for (const [dr, dc] of directions) {
    const nr = r + dr;
    const nc = c + dc;
    if (nr >= 0 && nr < grid.length && nc >= 0 && nc < grid[0].length) {
      result.push([nr, nc]);
    }
  }
  return result;
}
```

Everything from the previous section applies verbatim — BFS for shortest paths through a maze, DFS for region/flood-fill questions — with V = rows · cols and E ≤ 4V, so traversals are **O(rows · cols)**. For visited tracking, either mutate the grid in place (sink `'1'` to `'0'` — cheap but destructive) or keep a `Set` of `` `${r},${c}` `` keys. Add `[[1,1],[1,-1],[-1,1],[-1,-1]]` for 8-directional problems.

---

## Cycle Detection and Topological Sorting

**Undirected graphs:** a cycle exists iff DFS meets a visited node that is *not* the immediate parent it came from — hence **parent tracking**. Alternatively, feed edges into DSU: a `union` whose endpoints already share a root has closed a cycle. Both O(V + E).

**Directed graphs:** parent tracking fails (a → b and b → a are legitimately different edges). Two standard tools:

- **Three-color DFS** — white (unvisited), gray (in the current recursion stack), black (fully processed). Reaching a **gray** node means a back edge: cycle. Reaching a black node is fine (it's a shared, already-explored branch).
- **Kahn's algorithm** — compute each node's **indegree** (incoming-edge count), enqueue all indegree-0 nodes, and repeatedly dequeue one, "removing" it by decrementing its neighbors' indegrees and enqueueing any that hit zero. The dequeue order is a **topological order** — every node appears after all its prerequisites. If processing ends with fewer than V nodes dequeued, the leftovers are trapped in a cycle — so Kahn's is a topological sorter *and* a cycle detector in one, which is exactly how Problem 2 uses it. O(V + E) time, O(V) space.

Topological sorting only exists for DAGs; it's the answer whenever the problem says "order the tasks so dependencies come first."

---

## Union-Find (Disjoint Set Union)

DSU answers one question — "are these two elements in the same group?" — while supporting cheap merging. It's the tool for dynamic connectivity, component counting, Kruskal's MST, and undirected cycle detection. This chapter owns the full implementation; [Tries and Advanced Structures](16-tries-and-advanced-structures.md) recaps it.

Each element points toward a parent; chains of parents end at a **root** that names the group. Two optimizations make it effectively constant time:

- **Path compression** — while finding the root, repoint traversed nodes closer to it, flattening the chain for all future queries. The code below uses the one-pass variant, **path halving** (each visited node is repointed to its grandparent), which has the same amortized bound.
- **Union by rank** — attach the shorter tree under the taller one so chains never grow needlessly.

```js
class UnionFind {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.rank = new Array(n).fill(0);
    this.count = n; // number of disjoint groups
  }

  find(x) {
    while (this.parent[x] !== x) {
      this.parent[x] = this.parent[this.parent[x]]; // path halving
      x = this.parent[x];
    }
    return x;
  }

  union(a, b) {
    const rootA = this.find(a);
    const rootB = this.find(b);
    if (rootA === rootB) return false; // already connected — a cycle if (a,b) is a new edge
    if (this.rank[rootA] < this.rank[rootB]) {
      this.parent[rootA] = rootB;
    } else if (this.rank[rootA] > this.rank[rootB]) {
      this.parent[rootB] = rootA;
    } else {
      this.parent[rootB] = rootA;
      this.rank[rootA]++;
    }
    this.count--;
    return true;
  }

  connected(a, b) {
    return this.find(a) === this.find(b);
  }
}
```

**Complexity:** with both optimizations, `find`/`union` run in **O(α(n)) amortized** — the inverse Ackermann function, ≤ 4 for any realistic n, so effectively O(1). Space O(n). In interviews, say "near-constant amortized, inverse Ackermann" and move on.

---

## Shortest Paths: BFS, Dijkstra, Bellman-Ford

**Unweighted:** BFS, full stop — the first arrival at each node is the shortest path (see the template above). O(V + E).

**Non-negative weights: Dijkstra.** BFS's queue won't do — a path with more edges can be cheaper. Dijkstra swaps the queue for a **min-heap keyed by tentative distance** (the `MinHeap` from [Heaps and Priority Queues](11-heaps-and-priority-queues.md)): greedily settle the closest unsettled node, then **relax** its edges — if `dist[u] + w < dist[v]`, a better route to v was found; record it and push. The greedy choice is safe only because weights are non-negative — no later detour can undercut an already-settled node. (Settle-once versions give wrong answers on negative edges; the lazy-deletion code below re-relaxes improved nodes, so it happens to recover on negative edges without cycles — but it then re-expands nodes, loses its time bound, and **never terminates** if a negative cycle is reachable. Treat non-negative weights as a hard precondition.)

```js
class MinHeap {
  // compact version — full walkthrough in chapter 11
  constructor(compare = (a, b) => a - b) {
    this.data = [];
    this.compare = compare;
  }
  size() { return this.data.length; }
  push(value) {
    const d = this.data;
    d.push(value);
    let i = d.length - 1;
    while (i > 0) {
      const p = (i - 1) >> 1;
      if (this.compare(d[i], d[p]) >= 0) break;
      [d[i], d[p]] = [d[p], d[i]];
      i = p;
    }
  }
  pop() {
    const d = this.data;
    const top = d[0];
    const last = d.pop();
    if (d.length > 0) {
      d[0] = last;
      let i = 0;
      while (true) {
        let m = i;
        const l = 2 * i + 1;
        const r = 2 * i + 2;
        if (l < d.length && this.compare(d[l], d[m]) < 0) m = l;
        if (r < d.length && this.compare(d[r], d[m]) < 0) m = r;
        if (m === i) break;
        [d[i], d[m]] = [d[m], d[i]];
        i = m;
      }
    }
    return top;
  }
}

function dijkstra(graph, source) {
  // graph: Map<node, Array<[neighbor, weight]>>
  const dist = new Map();
  for (const node of graph.keys()) dist.set(node, Infinity);
  dist.set(source, 0);

  const heap = new MinHeap((a, b) => a[0] - b[0]); // entries: [distance, node]
  heap.push([0, source]);

  while (heap.size() > 0) {
    const [d, node] = heap.pop();
    if (d > dist.get(node)) continue; // stale entry — node already settled cheaper
    for (const [next, weight] of graph.get(node)) {
      const candidate = d + weight;
      if (candidate < dist.get(next)) {
        dist.set(next, candidate);
        heap.push([candidate, next]); // lazy deletion: old entries go stale
      }
    }
  }
  return dist;
}
```

**Complexity:** **O((V + E) log V) time** — each edge can push one heap entry, each push/pop is O(log heap size) ≤ O(log E) = O(log V²) = O(2 log V); **O(V + E) space**. The `d > dist.get(node)` stale-entry skip is the standard "lazy deletion" trick that replaces an unavailable decrease-key operation.

**Negative weights: Bellman-Ford, one paragraph.** Dijkstra's greedy settlement breaks the moment an edge weight is negative. Bellman-Ford instead relaxes *every* edge V − 1 times — each pass guarantees shortest paths using one more edge are finalized, and since a simple path has at most V − 1 edges, V − 1 passes suffice. A V-th pass that still relaxes something proves a **negative cycle reachable from the source** exists (no shortest path is defined through it; a negative cycle the source cannot reach never relaxes anything). Cost: **O(V · E) time, O(V) space** — slower than Dijkstra, but it handles negatives and detects negative cycles, which is why it survives.

---

## Minimum Spanning Trees and Strongly Connected Components

A **minimum spanning tree** of a connected, weighted, undirected graph is the cheapest subset of edges that keeps all V vertices connected — necessarily a tree with V − 1 edges. Think "lay the least cable so every building is networked."

**Kruskal's algorithm** — greedy by edge weight, powered by DSU: sort all edges ascending, take each edge whose endpoints are not yet connected (DSU `union` returning `false` means it would close a cycle — skip), stop after V − 1 acceptances.

```js
function kruskalMST(n, edges) {
  // edges: Array<[u, v, weight]> — relies on the UnionFind class above
  const sorted = [...edges].sort((a, b) => a[2] - b[2]);
  const dsu = new UnionFind(n);
  let totalWeight = 0;
  const chosen = [];
  for (const [u, v, w] of sorted) {
    if (dsu.union(u, v)) {        // false would mean u,v already connected — cycle
      totalWeight += w;
      chosen.push([u, v, w]);
      if (chosen.length === n - 1) break;
    }
  }
  return { totalWeight, chosen };
}
```

**Complexity:** O(E log E) time — the sort dominates; DSU operations are near-constant. O(V + E) space. On a *disconnected* graph the loop simply ends with fewer than V − 1 chosen edges — the result is a minimum spanning **forest**, so check `chosen.length === n - 1` if connectivity is not guaranteed.

**Prim's algorithm, one paragraph:** grow the tree from an arbitrary start vertex, repeatedly adding the cheapest edge that connects a tree vertex to a non-tree vertex — structurally it's Dijkstra with the heap keyed by *edge weight* instead of *path distance*, costing O(E log V) with a binary heap. Kruskal is usually easier to write in interviews (sort + DSU); Prim is the natural fit when the graph is already an adjacency list, and on dense graphs an array-based O(V²) Prim beats sorting E ≈ V² edges.

**Strongly connected components — concept only.** In a *directed* graph, an SCC is a maximal set of vertices where every vertex can reach every other (mutual reachability). Contracting each SCC to a single node yields a DAG — the "condensation" — which is why SCCs appear as a preprocessing step (e.g., 2-SAT, dependency analysis). **Kosaraju's outline:** (1) run DFS on the graph, recording vertices by *finish time*; (2) reverse every edge; (3) run DFS on the reversed graph in decreasing finish-time order — each DFS tree in pass 3 is exactly one SCC. Two linear passes: O(V + E). You will rarely implement this live; knowing the outline and the condensation idea is the senior-level expectation.

---

## Problem 1: Number of Islands

**Problem statement:** Given an m × n grid of `'1'` (land) and `'0'` (water), count the islands — groups of land cells connected horizontally or vertically (not diagonally).

```text
Input:  grid = [
  ["1", "1", "0", "0"],
  ["1", "0", "0", "1"],
  ["0", "0", "1", "1"]
]
Output: 2
```

**Brute force:** for every pair of land cells, test connectivity with a fresh traversal to group them — O((m · n)³) in the worst case, almost all of it redundant. The insight is that one traversal can *consume* an entire island at once.

**Approach:** **flood fill**. Scan every cell; each time you hit an unvisited `'1'`, that's a brand-new island — increment the count, then DFS from it, sinking every reachable land cell to `'0'` so no future scan recounts it. Each cell is touched a constant number of times. BFS works identically; DFS is shorter to write.

```js
function numIslands(grid) {
  const rows = grid.length;
  const cols = grid[0]?.length ?? 0; // tolerate an empty grid
  let islands = 0;

  function sink(r, c) {
    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] !== '1') return;
    grid[r][c] = '0'; // mark visited by sinking
    sink(r + 1, c);
    sink(r - 1, c);
    sink(r, c + 1);
    sink(r, c - 1);
  }

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === '1') {
        islands++;
        sink(r, c);
      }
    }
  }
  return islands;
}
```

**Stack-safe variant** — same flood fill with an explicit stack; each cell is sunk when it is *pushed*, so it enters the stack at most once:

```js
function numIslandsIterative(grid) {
  const rows = grid.length;
  const cols = grid[0]?.length ?? 0;
  let islands = 0;
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] !== '1') continue;
      islands++;
      grid[r][c] = '0';
      const stack = [[r, c]];
      while (stack.length > 0) {
        const [cr, cc] = stack.pop();
        for (const [dr, dc] of directions) { // `directions` from the grid section above
          const nr = cr + dr;
          const nc = cc + dc;
          if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] === '1') {
            grid[nr][nc] = '0';
            stack.push([nr, nc]);
          }
        }
      }
    }
  }
  return islands;
}
```

**Trace:** scan row-major —

```text
(0,0) = '1' → islands = 1, sink flood-fills (0,0) → (1,0) → (0,1): grid now
  0 0 0 0
  0 0 0 1
  0 0 1 1
(0,1)…(1,2) all '0' → skip
(1,3) = '1' → islands = 2, sink flood-fills (1,3) → (2,3) → (2,2): grid all '0'
remaining cells '0' → final answer 2 ✓
```

**Complexity:** O(m · n) time — each cell is visited by the scan once and sunk at most once; O(m · n) worst-case space for the recursion stack (one giant snake-shaped island) — the iterative variant has the same asymptotic bound but no call-stack limit.

**Edge cases:**
- All water → 0; all land → 1.
- Single row or single column grids — the bounds checks handle them.
- Mutating the input may be forbidden — `numIslands` as written **destroys the grid** (every `'1'` ends as `'0'`). Use a visited `Set` of `` `${r},${c}` `` keys (or a boolean matrix) instead, or copy the grid first; say this trade-off out loud.
- **Recursion depth is the real limit here.** A DFS can go as deep as the island is large — in Node an all-land 90 × 90 grid survived in a fresh process while 100 × 100 (10⁴ cells) always overflowed the call stack (the exact limit shifts with JIT warm-up, roughly 8,000–10,000 cells), and LeetCode-sized 300 × 300 grids are far beyond it. Use the explicit-stack version below whenever islands can be large.

---

## Problem 2: Course Schedule

**Problem statement:** There are `numCourses` courses labeled 0…numCourses − 1 and a list of prerequisite pairs where `[a, b]` means *b must be taken before a*. Return `true` if all courses can be finished — i.e., the prerequisite graph has **no cycle**.

```text
Input:  numCourses = 4, prerequisites = [[1,0], [2,0], [3,1], [3,2]]
Output: true     (valid order: 0, 1, 2, 3)

Input:  numCourses = 2, prerequisites = [[1,0], [0,1]]
Output: false    (0 needs 1, 1 needs 0 — deadlock)
```

**Brute force:** for each course, DFS its prerequisite chain looking for a path back to itself — O(V · (V + E)) because each check re-walks the graph.

**Approach:** **Kahn's topological sort as a cycle detector**. Build the directed graph (edge b → a for each `[a, b]`) and an **indegree** array. Enqueue all courses with indegree 0 — they have no prerequisites and can run now. Repeatedly dequeue a course, "complete" it by decrementing each dependent's indegree, and enqueue dependents that hit 0. If every course gets dequeued, a valid order exists; **any course never reaching indegree 0 is trapped in a cycle**, so just compare the processed count to numCourses.

```js
function canFinish(numCourses, prerequisites) {
  const graph = new Map();
  const indegree = new Array(numCourses).fill(0);
  for (let c = 0; c < numCourses; c++) graph.set(c, []);
  for (const [course, prereq] of prerequisites) {
    graph.get(prereq).push(course); // prereq → course
    indegree[course]++;
  }

  const queue = [];
  for (let c = 0; c < numCourses; c++) {
    if (indegree[c] === 0) queue.push(c);
  }

  let processed = 0;
  let head = 0;
  while (head < queue.length) {
    const course = queue[head++];
    processed++;
    for (const next of graph.get(course)) {
      if (--indegree[next] === 0) queue.push(next);
    }
  }
  return processed === numCourses;
}
```

**Trace:** first example — edges 0→1, 0→2, 1→3, 2→3; indegree = [0, 1, 1, 2].

```text
queue = [0]
process 0: indegree[1] → 0 (enqueue 1), indegree[2] → 0 (enqueue 2)   processed = 1
process 1: indegree[3] → 1                                            processed = 2
process 2: indegree[3] → 0 (enqueue 3)                                processed = 3
process 3: no dependents                                              processed = 4
processed 4 === numCourses 4 → true ✓

Second example: indegree = [1, 1], queue starts empty → processed 0 ≠ 2 → false ✓
```

**Complexity:** O(V + E) time — each course dequeued once, each edge decremented once; O(V + E) space for graph, indegree, and queue.

**Edge cases:**
- No prerequisites → every indegree is 0 → trivially true.
- Duplicate prerequisite pairs → indegree inflates but symmetrically decrements — still correct.
- Self-loop `[a, a]` → a never reaches indegree 0 → false, handled for free.
- Follow-up "Course Schedule II" asks for the actual order — the dequeue sequence *is* it; one extra array.

The alternative is three-color DFS (gray-hit = cycle) — equally valid; Kahn's is preferred here because it produces the ordering as a by-product and avoids recursion-depth issues.

---

## Problem 3: Number of Connected Components

**Problem statement:** Given `n` nodes labeled 0…n − 1 and a list of undirected edges, return the number of connected components.

```text
Input:  n = 5, edges = [[0,1], [1,2], [3,4]]
Output: 2     (components: {0,1,2} and {3,4})
```

**Brute force:** after each hypothetical grouping, re-scan all edges to see which nodes transitively touch — repeated O(E) scans per node, O(V · E) overall. DFS from each unvisited node is already optimal at O(V + E), but DSU shines when edges arrive **incrementally** or the problem is phrased as merging.

**Approach:** **Union-Find.** Start with n singleton components and a counter at n. For each edge, `union` the endpoints — every union that actually merges two distinct roots decrements the counter; unions within an existing component are no-ops. The counter at the end is the answer. This reuses the `UnionFind` class from [the DSU section](#union-find-disjoint-set-union) verbatim.

```js
function countComponents(n, edges) {
  const dsu = new UnionFind(n);
  for (const [u, v] of edges) {
    dsu.union(u, v);
  }
  return dsu.count;
}
```

**Trace:** n = 5 → parent = [0, 1, 2, 3, 4], count = 5.

```text
union(0,1): roots 0, 1 differ → parent[1] = 0, rank[0] = 1   count = 4
union(1,2): find(1) = 0, find(2) = 2 → rank 1 > 0 → parent[2] = 0   count = 3
union(3,4): roots 3, 4 differ → parent[4] = 3, rank[3] = 1   count = 2
answer: 2 ✓   (components {0,1,2} rooted at 0, {3,4} rooted at 3)
```

**Complexity:** O(V + E · α(V)) time — effectively linear; O(V) space for parent and rank arrays.

**Edge cases:**
- No edges → n components.
- Duplicate or self-loop edges → `union` returns false, count untouched — correct for free.
- Fully connected graph → count collapses to 1 regardless of edge order.
- If nodes are strings rather than 0…n−1, map them to indices first (or use a `Map`-based DSU).

DFS/BFS from each unvisited node gives the same answer in O(V + E) — but can't efficiently answer "how many components *now*?" between streaming edge insertions, which is DSU's home turf.

---

## Problem 4: Network Delay Time (Dijkstra)

**Problem statement:** A network has `n` nodes labeled 1…n. `times[i] = [u, v, w]` means a signal takes w time units to travel from u to v (directed). A signal is sent from node `k`; return the time for **all** nodes to receive it, or −1 if some node is unreachable. This is "run Dijkstra from k, answer = max distance."

```text
Input:  times = [[2,1,1], [2,3,1], [3,4,1]], n = 4, k = 2
Output: 2     (node 1 at t=1, node 3 at t=1, node 4 at t=2)
```

**Brute force:** enumerate all simple paths from k to every node and take each minimum — exponential. Bellman-Ford's O(V · E) edge-relaxation sweep also works and is simpler, but Dijkstra is the expected answer for non-negative weights.

**Approach:** **Dijkstra from k**, exactly the [implementation above](#shortest-paths-bfs-dijkstra-bellman-ford) — min-heap of `[distance, node]`, lazy deletion of stale entries, relax outgoing edges of each settled node. The final answer is the maximum settled distance, with `Infinity` surviving in `dist` signalling an unreachable node → −1. The compact `MinHeap` is inlined in that section; [Heaps and Priority Queues](11-heaps-and-priority-queues.md) walks through the full class.

```js
function networkDelayTime(times, n, k) {
  const graph = new Map();
  for (let node = 1; node <= n; node++) graph.set(node, []);
  for (const [u, v, w] of times) graph.get(u).push([v, w]);

  const dist = new Map();
  for (let node = 1; node <= n; node++) dist.set(node, Infinity);
  dist.set(k, 0);

  const heap = new MinHeap((a, b) => a[0] - b[0]); // [distance, node]
  heap.push([0, k]);

  while (heap.size() > 0) {
    const [d, node] = heap.pop();
    if (d > dist.get(node)) continue; // stale heap entry
    for (const [next, weight] of graph.get(node)) {
      const candidate = d + weight;
      if (candidate < dist.get(next)) {
        dist.set(next, candidate);
        heap.push([candidate, next]);
      }
    }
  }

  let answer = 0;
  for (const d of dist.values()) answer = Math.max(answer, d);
  return answer === Infinity ? -1 : answer;
}
```

**Trace:** graph: 2 → 1 (w=1), 2 → 3 (w=1), 3 → 4 (w=1); dist = {1: ∞, 2: 0, 3: ∞, 4: ∞}.

```text
heap [[0,2]]
pop [0,2]: relax 2→1: 0+1 < ∞ → dist[1] = 1, push [1,1]
           relax 2→3: 0+1 < ∞ → dist[3] = 1, push [1,3]
pop [1,1]: node 1 has no outgoing edges
pop [1,3]: relax 3→4: 1+1 < ∞ → dist[4] = 2, push [2,4]
pop [2,4]: no outgoing edges — heap empty
dist = {1: 1, 2: 0, 3: 1, 4: 2} → max = 2, no Infinity → answer 2 ✓
```

**Complexity:** O((V + E) log V) time — at most E heap pushes at O(log E) each, plus the O(V + E) graph build; O(V + E) space.

**Edge cases:**
- Unreachable node → `Infinity` survives → −1; test with an edge list that never mentions some node.
- n = 1 → answer 0 with no traversal needed.
- Parallel edges u → v with different weights — relaxation naturally keeps the cheaper one.
- Negative weights violate Dijkstra's precondition — answers can be wrong (settle-once versions) or the time bound lost (lazy deletion), and a reachable negative cycle makes it loop forever; switch to Bellman-Ford.

---

## Problem 5: Rotting Oranges (Multi-Source BFS)

**Problem statement:** In a grid, `0` is empty, `1` is a fresh orange, `2` is rotten. Every minute, fresh oranges 4-directionally adjacent to a rotten one become rotten. Return the minutes until no fresh orange remains, or −1 if that's impossible.

```text
Input:  grid = [
  [2, 1, 1],
  [1, 1, 0],
  [0, 1, 1]
]
Output: 4
```

**Brute force:** simulate minute by minute with full-grid rescans — each minute is O(m · n), and up to m · n minutes can pass, giving O((m · n)²). The rescans are the waste: only the *frontier* of newly rotten oranges matters.

**Approach:** **multi-source BFS** — seed the queue with **every** rotten orange simultaneously (all distance-0 sources), then expand in level-order waves where each wave is one minute. This uses the level-size snapshot from [level-order traversal](10-trees-and-binary-search-trees.md): drain exactly the current level before incrementing the clock. Track the fresh count; if it isn't zero when BFS exhausts, some orange is unreachable → −1.

```js
function orangesRotting(grid) {
  const rows = grid.length;
  const cols = grid[0].length;
  const directions = [[1, 0], [-1, 0], [0, 1], [0, -1]];
  const queue = [];
  let fresh = 0;

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === 2) queue.push([r, c]); // all sources start together
      else if (grid[r][c] === 1) fresh++;
    }
  }

  let minutes = 0;
  let head = 0;
  while (head < queue.length && fresh > 0) {
    const levelSize = queue.length - head;
    for (let i = 0; i < levelSize; i++) {   // one wave = one minute
      const [r, c] = queue[head++];
      for (const [dr, dc] of directions) {
        const nr = r + dr;
        const nc = c + dc;
        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols && grid[nr][nc] === 1) {
          grid[nr][nc] = 2; // rot it — doubles as the visited mark
          fresh--;
          queue.push([nr, nc]);
        }
      }
    }
    minutes++;
  }
  return fresh === 0 ? minutes : -1;
}
```

**Trace:** start — queue = [(0,0)], fresh = 6.

```text
minute 1: wave {(0,0)}      → rots (0,1), (1,0)          fresh = 4
minute 2: wave {(0,1),(1,0)} → (0,1) rots (0,2), (1,1);
                               (1,0)'s fresh neighbors already taken   fresh = 2
minute 3: wave {(0,2),(1,1)} → (0,2): (1,2) is 0 — nothing;
                               (1,1) rots (2,1)           fresh = 1
minute 4: wave {(2,1)}       → rots (2,2)                 fresh = 0
loop exits (fresh = 0) → minutes = 4 ✓
```

**Complexity:** O(m · n) time — every cell enqueued at most once and each examines 4 neighbors; O(m · n) space for the queue.

**Edge cases:**
- No fresh oranges at all → 0 minutes, even with zero rotten ones — the `fresh > 0` loop guard handles it.
- Fresh orange walled off by empty cells → BFS exhausts with fresh > 0 → −1.
- All rotten → 0.
- The `fresh > 0` condition also prevents counting a final minute in which nothing new rots.
- The function **mutates the grid** (`1` → `2` doubles as the visited mark); copy it first if the caller still needs the original.

Multi-source BFS is a pattern, not a one-off — "distance to nearest X for every cell" (01-Matrix, Walls and Gates) is the same seed-everything-at-once trick.

---

## Problem 6: Clone Graph

**Problem statement:** Given a reference to one node of a connected, undirected graph, return a **deep copy** of the whole graph. Each node has a value and a list of neighbors.

```text
Input:  adjacency list [[2, 4], [1, 3], [2, 4], [1, 3]]   (node i has value i)

  1 — 2
  |   |
  4 — 3

Output: a brand-new graph with the same values and the same neighbor lists —
        no node object shared with the original.
```

**Brute force:** recursively copy a node and, for each neighbor, recursively copy *that* neighbor — with no memory of what was already copied this never terminates on a cycle (and on a DAG-like shape it silently duplicates shared nodes). The fix is the whole problem: **remember original → clone**.

**Approach:** a `Map` from each original node to its clone does double duty as the **visited set** and as the lookup for wiring up edges. BFS from the given node: the first time you meet a neighbor, create its clone and enqueue it; either way, append the neighbor's clone to the current clone's neighbor list. Because the clone is created *before* its edges are wired, cycles and self-loops need no special handling.

```js
class GraphNode {
  constructor(val, neighbors = []) {
    this.val = val;
    this.neighbors = neighbors;
  }
}

function cloneGraph(node) {
  if (node === null) return null;
  const copies = new Map([[node, new GraphNode(node.val)]]); // original → clone, also the visited set
  const queue = [node];
  let head = 0;
  while (head < queue.length) {
    const current = queue[head++];
    for (const neighbor of current.neighbors) {
      if (!copies.has(neighbor)) {
        copies.set(neighbor, new GraphNode(neighbor.val));
        queue.push(neighbor);
      }
      copies.get(current).neighbors.push(copies.get(neighbor));
    }
  }
  return copies.get(node);
}
```

**Trace:** start at node 1 on the 4-cycle (1–2, 2–3, 3–4, 4–1):

```text
copies = {1'}, queue = [1]
process 1: neighbor 2 new → create 2', enqueue;  1'.neighbors = [2']
           neighbor 4 new → create 4', enqueue;  1'.neighbors = [2', 4']
process 2: neighbor 1 seen;                      2'.neighbors = [1']
           neighbor 3 new → create 3', enqueue;  2'.neighbors = [1', 3']
process 4: neighbors 1, 3 both seen;             4'.neighbors = [1', 3']
process 3: neighbors 2, 4 both seen;             3'.neighbors = [2', 4']
queue exhausted → [[2,4],[1,3],[2,4],[1,3]] rebuilt from clones ✓
```

**Complexity:** O(V + E) time — every node is cloned once and every edge copied once; O(V) space for the map and queue (plus the output, which is the answer itself).

**Edge cases:**
- `null` input (empty graph) → `null`; a single node with no neighbors → a single fresh node.
- Self-loops and parallel edges — copied faithfully, because each neighbor-list entry is processed independently.
- Only the component **reachable from the given node** is copied — that is all a reference can reach.
- BFS (not recursion) keeps a 10⁵-node graph from touching the call-stack limit; a recursive DFS clone is equally correct but overflows on long paths.

---

## Problem 7: Pacific Atlantic Water Flow

**Problem statement:** An m × n grid of heights is bordered by the Pacific Ocean on the top and left edges and the Atlantic on the bottom and right. Water flows from a cell to a 4-directionally adjacent cell with **height ≤ its own**. Return every cell from which water can reach **both** oceans.

```text
Input:  heights = [
  [1, 2, 2, 3, 5],
  [3, 2, 3, 4, 4],
  [2, 4, 5, 3, 1],
  [6, 7, 1, 4, 5],
  [5, 1, 1, 2, 4]
]
Output: [[0,4], [1,3], [1,4], [2,2], [3,0], [3,1], [4,0]]    ([row, col] pairs)
```

**Brute force:** from every cell, DFS downhill and check whether it touches a Pacific border cell and an Atlantic border cell — O((m · n)²) because every cell re-explores the same terrain.

**Approach:** **reverse the question.** Instead of asking "where does this cell's water go?" for each cell, ask "which cells can an ocean *reach* if water ran backwards — uphill?" Start a **multi-source BFS** from all of an ocean's border cells at once, stepping to a neighbor only if it is **at least as high** (`>=`). Every cell visited is a cell whose water can flow down to that ocean. Do this once for the Pacific and once for the Atlantic; the answer is the **intersection**. Each cell is visited at most twice, regardless of how many cells drain where.

```js
function pacificAtlantic(heights) {
  const rows = heights.length;
  const cols = heights[0]?.length ?? 0;
  const directions = [[1, 0], [-1, 0], [0, 1], [0, -1]];

  // Marks every cell whose water can reach the ocean the seeds border: walk UPHILL from the coast.
  function reachable(seeds) {
    const seen = Array.from({ length: rows }, () => new Array(cols).fill(false));
    const queue = [];
    for (const [r, c] of seeds) {
      seen[r][c] = true;
      queue.push([r, c]);
    }
    let head = 0;
    while (head < queue.length) {
      const [r, c] = queue[head++];
      for (const [dr, dc] of directions) {
        const nr = r + dr;
        const nc = c + dc;
        if (nr >= 0 && nr < rows && nc >= 0 && nc < cols &&
            !seen[nr][nc] && heights[nr][nc] >= heights[r][c]) {
          seen[nr][nc] = true;
          queue.push([nr, nc]);
        }
      }
    }
    return seen;
  }

  const pacificSeeds = [];
  const atlanticSeeds = [];
  for (let r = 0; r < rows; r++) {
    pacificSeeds.push([r, 0]);
    atlanticSeeds.push([r, cols - 1]);
  }
  for (let c = 0; c < cols; c++) {
    pacificSeeds.push([0, c]);
    atlanticSeeds.push([rows - 1, c]);
  }

  const pacific = reachable(pacificSeeds);
  const atlantic = reachable(atlanticSeeds);
  const result = [];
  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (pacific[r][c] && atlantic[r][c]) result.push([r, c]);
    }
  }
  return result;
}
```

**Trace:** on the example — `P` marks cells that reach the Pacific, `A` the Atlantic:

```text
Pacific (seeds: top row + left column)    Atlantic (seeds: bottom row + right column)
P P P P P                                 . . . . A
P P P P P                                 . . . A A
P P P . .                                 . . A A A
P P . . .                                 A A A A A
P . . . .                                 A A A A A

Cells marked in both: (0,4) (1,3) (1,4) (2,2) (3,0) (3,1) (4,0)   ✓ matches the expected output
```

**Complexity:** O(m · n) time — two BFS passes touch each cell at most once each, plus the final scan; O(m · n) space for the two `seen` matrices and the queue.

**Edge cases:**
- 1 × 1 grid → `[[0, 0]]` (the cell borders both oceans); a single row or column → every cell (each touches both oceans' borders).
- Flat plateaus — the `>=` (not `>`) comparison lets water cross equal heights in both directions.
- Corner cells `(0, n-1)` and `(m-1, 0)` always qualify — each borders both oceans.
- The result order is row-major, so it is deterministic; most judges accept any order.

---

## Problem 8: Word Ladder

**Problem statement:** Given `beginWord`, `endWord`, and a `wordList` of equal-length words, return the **number of words** in the shortest transformation sequence from `beginWord` to `endWord` — each step changes exactly one letter and every intermediate word must be in `wordList` (`beginWord` itself need not be). Return `0` if no sequence exists.

```text
Input:  beginWord = "hit", endWord = "cog",
        wordList = ["hot", "dot", "dog", "lot", "log", "cog"]
Output: 5    ("hit" → "hot" → "dot" → "dog" → "cog")
```

**Brute force:** build the graph explicitly by comparing every pair of words for a one-letter difference — O(N² · L) for N words of length L — then BFS. Correct, but the pairwise scan is the bottleneck, and unreachable words still pay for it.

**Approach:** this is a **shortest path in an implicit, unweighted graph** — words are nodes, one-letter differences are edges — so **BFS** gives the minimum. The only question is generating neighbors fast. Bucket words by **wildcard pattern**: `hot` falls into `*ot`, `h*t`, `ho*`, and two words are neighbors exactly when they share a bucket. BFS then finds a word's neighbors by looking up its L patterns instead of scanning the dictionary. Count levels with the level-size snapshot (as in Rotting Oranges); the sequence length counts `beginWord` itself, so start at 1.

```js
function ladderLength(beginWord, endWord, wordList) {
  const words = new Set(wordList);
  if (!words.has(endWord)) return 0;

  // pattern → words matching it, e.g. "h*t" → ["hit", "hot"]
  const buckets = new Map();
  for (const word of new Set([beginWord, ...wordList])) {
    for (let i = 0; i < word.length; i++) {
      const pattern = word.slice(0, i) + '*' + word.slice(i + 1);
      if (!buckets.has(pattern)) buckets.set(pattern, []);
      buckets.get(pattern).push(word);
    }
  }

  const visited = new Set([beginWord]);
  const queue = [beginWord];
  let head = 0;
  let steps = 1; // the sequence includes beginWord
  while (head < queue.length) {
    const levelSize = queue.length - head;
    for (let i = 0; i < levelSize; i++) {
      const word = queue[head++];
      if (word === endWord) return steps;
      for (let j = 0; j < word.length; j++) {
        const pattern = word.slice(0, j) + '*' + word.slice(j + 1);
        for (const next of buckets.get(pattern)) {
          if (!visited.has(next)) {
            visited.add(next);          // mark on enqueue
            queue.push(next);
          }
        }
      }
    }
    steps++;
  }
  return 0;
}
```

**Trace:** buckets include `h*t → [hit, hot]`, `*ot → [hot, dot, lot]`, `do* → [dot, dog]`, `*og → [dog, log, cog]`, `lo* → [lot, log]`, `co* → [cog]`, …

```text
level 1 (steps = 1): queue [hit]       → via h*t discover hot
level 2 (steps = 2): queue [hot]       → via *ot discover dot, lot
level 3 (steps = 3): queue [dot, lot]  → dot: do* → dog;  lot: lo* → log
level 4 (steps = 4): queue [dog, log]  → dog: *og → cog;  log: *og → cog already visited
level 5 (steps = 5): queue [cog]       → dequeued word === endWord → return 5 ✓
```

**Complexity:** O(N · L²) time — each of N words generates L patterns, and building each pattern string costs O(L); BFS touches each word once and each bucket entry once. O(N · L²) space for the buckets (N · L keys, each L characters long). Brute force pairwise comparison is O(N² · L), so the buckets win whenever N ≫ L, which is the usual case.

**Edge cases:**
- `endWord` not in `wordList` → `0` immediately (cheap early exit).
- `beginWord` already in the list → the `Set` de-duplicates it; `beginWord === endWord` (when that word is in the list) returns 1.
- Words of length 1 → every pair of distinct words is a neighbor (all share the `*` bucket).
- No connecting chain → BFS exhausts the queue → `0`.
- **Follow-up:** *bidirectional BFS* — search from both ends and stop when the frontiers meet, expanding the smaller frontier each round. The same worst case, but far fewer words touched when the branching factor is high.

---

## Matrix and Grid Traversal Patterns

Half of all graph interview questions are grids in disguise. The problems above reuse a small kit — recognize which tool the statement is asking for:

| Pattern | When the statement says… | Tool | Seen in |
|---|---|---|---|
| **Flood fill / region counting** | "connected region", "islands", "enclosed area" | DFS or BFS from each unvisited cell; mark visited as you go | Number of Islands |
| **Single-source shortest path** | "minimum steps/moves" through open cells | BFS with a level counter (or distance matrix) | Rotting Oranges, Word Ladder |
| **Multi-source BFS** | "nearest X to every cell", "spreads every minute" | Seed the queue with **all** sources at distance 0 | Rotting Oranges |
| **Reverse the flow / border-seeded search** | "which cells can reach the border/ocean" | Start from the *targets* and walk backwards; intersect or subtract the results | Pacific Atlantic |
| **State-augmented BFS** | "with at most k obstacle removals", "keys and doors" | Visited key becomes `(r, c, extraState)` | follow-up pattern |
| **Memoized grid DFS** | "longest increasing path" | DFS + cache per cell — see [Dynamic Programming](14-dynamic-programming.md) | follow-up pattern |

Mechanics worth keeping in muscle memory:

- **Directions array** — `[[1,0],[-1,0],[0,1],[0,-1]]` (add the four diagonals for 8-connectivity) and one bounds check; never write four copy-pasted branches.
- **Visited representation** — mutate the grid (cheapest, destructive), a boolean matrix (`Array.from` rows; clear and fast), a `Set` of `` `${r},${c}` `` strings (convenient, slowest), or a flat index `r * cols + c` in a `Uint8Array` (fastest for 10⁶ cells).
- **Mark on push, not on pop** — exactly as for graphs; otherwise a cell enters the queue once per neighbor.
- **Prefer an explicit stack/queue over recursion for large grids** — we measured the recursive `numIslands` overflowing at an all-land 100 × 100 grid, while the iterative/BFS versions (`numIslandsIterative`, `orangesRotting`, `pacificAtlantic`) handled 1000 × 1000 grids in roughly 50–200 ms.
- **Walking order is its own topic** — spiral, diagonal, and rotation traversals are index-arithmetic problems rather than graph searches; see [Arrays and Strings](02-arrays-and-strings.md).

---

## The General Approach: How To Solve Any Graph Problem

1. **Recognize the graph** — explicit edge lists are obvious; grids, prerequisite pairs, word-transformation steps, and states-with-moves are graphs in disguise. Name the nodes and edges out loud before coding.
2. **Classify it** — directed? weighted? possibly cyclic? possibly disconnected? Each answer prunes the algorithm menu.
3. **Pick the representation** — adjacency list via the `Map` builder, unless the problem is pure edge connectivity (DSU on the raw edge list) or a grid (implicit, use the directions array).
4. **Match the question to the tool** — shortest unweighted → BFS; shortest weighted → Dijkstra; ordering/cycle in a DAG → Kahn's; regions/reachability → DFS/BFS flood fill; merging groups → DSU; cheapest full connection → MST.
5. **Handle disconnection** — wrap the traversal in a loop over all vertices, or rely on DSU's component counter; forgetting this is the top cause of wrong answers on connectivity problems.
6. **Manage visited state deliberately** — a `Set`, a color array, or in-place mutation; mark on *enqueue* for BFS. Decide before writing the loop.
7. **State complexity in V and E** — traversals O(V + E), Dijkstra O((V + E) log V), Kruskal O(E log E), DSU ops O(α(n)); for grids substitute V = m · n, E ≤ 4V.

## Common Mistakes and Pitfalls

1. **No visited set** — trees forgive this, graphs never do: cycles mean infinite loops. It's the first line to write, not the last.
2. **Marking visited on dequeue instead of enqueue (BFS)** — nodes enter the queue multiple times, bloating both runtime and, in shortest-path code, correctness of distances.
3. **Forgetting the reverse edge for undirected graphs** — storing only u → v silently halves your graph; the adjacency builder's `directed` flag exists for a reason.
4. **Assuming connectivity** — running one DFS from node 0 and declaring victory misses every other component; loop over all vertices.
5. **Using recursion for deep graphs** — a 10⁵-node path blows the JS call stack; know the iterative DFS and prefer BFS/Kahn's when depth is unbounded.
6. **Running Dijkstra on negative weights** — the settle-once version returns confidently wrong answers; the lazy-deletion code above may re-expand nodes (losing its O((V + E) log V) bound) and loops forever on a reachable negative cycle. Negatives demand Bellman-Ford.
7. **Parent-tracking cycle detection on a *directed* graph** — mutual edges u→v, v→u are legal without being a traversal artifact; use three-color DFS or Kahn's leftover count.
8. **`Array.prototype.shift()` as the BFS queue** — O(n) per dequeue in most engines turns O(V + E) into O(V²); use a head-index pointer.

## Rapid-Fire Interview Q&A

**Q: Adjacency list vs. matrix — when does each win?**
List: O(V + E) space and fast neighbor iteration — the default for the sparse graphs interviews use. Matrix: O(V²) space but O(1) edge lookup — worth it only for dense graphs or heavy "is (u,v) an edge?" workloads.

**Q: Why does BFS find shortest paths in unweighted graphs?**
BFS explores in strictly non-decreasing distance rings — a node is first reached at the minimum possible edge count, and the visited set freezes that first (optimal) arrival.

**Q: Why does Dijkstra require non-negative weights?**
Its correctness rests on "the closest unsettled node can never be improved later" — a negative edge discovered afterward could undercut an already-settled distance, breaking the greedy invariant.

**Q: How does Kahn's algorithm detect a cycle?**
Nodes in a cycle can never reach indegree 0 — each waits on another member — so they're never dequeued. Processed count < V ⟺ a cycle exists.

**Q: What do path compression and union by rank actually buy?**
Each alone gives O(log n) amortized per operation; together they give O(α(n)) — inverse Ackermann, ≤ 4 for any input that fits in the universe — i.e., effectively constant.

**Q: DSU vs. DFS for connected components?**
Same O(V + E) for a static graph — pick whichever you write faster. DSU wins decisively when edges arrive over time ("dynamic connectivity") since it answers between insertions without re-traversal.

**Q: Kruskal vs. Prim in one sentence each?**
Kruskal: globally sort edges, greedily accept any edge that doesn't close a cycle (DSU) — O(E log E). Prim: grow one tree from a seed, always attaching the cheapest boundary edge via a heap — O(E log V), Dijkstra's twin.

**Q: What is a strongly connected component and why contract them?**
A maximal set of mutually reachable vertices in a directed graph; contracting each SCC to one node leaves a DAG, unlocking topological-order reasoning on cyclic inputs (Kosaraju: DFS, reverse edges, DFS by finish time).

## Senior-Level Interview Scenarios

### S1. "Design dependency resolution for a build system. What should happen when there's a cycle?"
Topological order gives the build order; **Kahn's layers** also give which tasks can run in parallel. But returning `false` for a cycle is useless to the user — report **the cycle itself**. Use DFS with three states (unvisited, on the current path, done); reaching a node that's on the current path means a back edge, and the path from that node onward is the cycle. Kahn's leftover nodes are not enough: they include nodes merely *downstream* of a cycle. Also decide on missing dependencies (an edge to an undeclared node should be an error, not silent) and deterministic ordering for reproducible builds. Use an explicit stack so deep chains can't overflow.

```js
function findCycle(graph) {
  const state = new Map(); // 1 = on current path, 2 = done
  for (const start of graph.keys()) {
    if (state.has(start)) continue;
    const path = [start];
    const iters = [(graph.get(start) ?? [])[Symbol.iterator]()];
    state.set(start, 1);
    while (path.length) {
      const next = iters[iters.length - 1].next();
      if (next.done) { state.set(path.pop(), 2); iters.pop(); continue; }
      const v = next.value;
      if (state.get(v) === 1) return [...path.slice(path.indexOf(v)), v];
      if (!state.has(v)) {
        state.set(v, 1);
        path.push(v);
        iters.push((graph.get(v) ?? [])[Symbol.iterator]());
      }
    }
  }
  return null;
}
```

Test: diamond (shared dependency, *not* a cycle), self-loop, two-node cycle, disconnected components, and a 10⁵-node chain.

### S2. "Shortest path on a road-network-sized graph. Plain Dijkstra is too slow — what are your options?"
Dijkstra expands in every direction around the source, so on very large graphs it settles far more nodes than the route needs. Options, qualitatively: **bidirectional search** (search from both ends, stop when frontiers meet) — same worst case, usually much less explored; **A\*** — steer with a heuristic that never overestimates the remaining cost (admissible; consistency makes it simpler to implement correctly), e.g. straight-line distance on maps; **precomputation** for static graphs with many queries (landmarks, hierarchical shortcuts), trading preprocessing time and memory for fast queries. Dynamic edge weights such as live traffic invalidate precomputed data, which is the main trade-off. Whatever you add, verify by comparing against plain Dijkstra on random source/target pairs.

### S3. "The graph has ten million nodes and a few times that many edges. How do you represent it and track visited state?"
An adjacency matrix is V² space — impossible here, and wasteful for any sparse graph; use an adjacency list. In JavaScript, millions of small per-node arrays or Map entries carry significant per-object overhead, so for a **static** graph a flat CSR-style layout (typed arrays: one for each node's offset, one for neighbour ids) is far more compact and cache-friendly. If node ids are dense integers, a typed-array bitmap/byte array beats a `Set` for visited. For **implicit** graphs (puzzle states, word ladders) the visited set can dominate memory since it grows with explored states: use compact state keys, bidirectional search to shrink the explored region, or depth limits. Measure memory on a realistic input rather than guessing.

### S4. "Your traversal runs on a large graph that other code may be modifying. What can go wrong?"
Three failure modes. **Depth:** recursive DFS overflows the call stack on long paths — use an explicit stack or BFS. **Event-loop blocking:** a multi-million-node traversal on the main thread freezes the UI; chunk the work and yield between batches, or move it to a worker. **Mutation:** JavaScript is single-threaded, but if the traversal `await`s (fetching neighbours, yielding), other code can add or remove edges in between, giving inconsistent results such as missed nodes or stale edges. Fix by traversing an immutable snapshot or versioned structure, or detecting a version change and restarting. Test with a deep chain, cycles, disconnected components, and randomized graphs compared against a simple reference implementation.

## Key Terms Glossary

- **Vertex / edge** — node and connection; |V| and |E| parameterize all graph complexities.
- **DAG** — directed acyclic graph; the only graphs with a topological order.
- **Adjacency list** — map from vertex to neighbor array; O(V + E) space, the interview default.
- **Indegree** — count of incoming edges; Kahn's algorithm dequeues indegree-0 vertices.
- **Topological sort** — linear order of a DAG where every edge points forward.
- **Flood fill** — DFS/BFS that consumes an entire connected region from one seed.
- **Multi-source BFS** — BFS seeded with all sources at distance 0 simultaneously; computes nearest-source distances in one pass.
- **Relaxation** — testing whether `dist[u] + w(u,v)` improves `dist[v]`, the atomic step of Dijkstra and Bellman-Ford.
- **Lazy deletion** — leaving stale entries in the heap and skipping them on pop; the standard substitute for decrease-key.
- **Union-Find / DSU** — forest of parent pointers answering connectivity with near-constant merges via path compression and union by rank.
- **Inverse Ackermann α(n)** — the absurdly slow-growing function bounding DSU's amortized cost; ≤ 4 in practice.
- **Minimum spanning tree** — cheapest edge subset connecting all vertices of a weighted undirected graph; V − 1 edges.
- **Strongly connected component** — maximal mutually-reachable vertex set in a directed graph.

## Related Topics

- [Trees and Binary Search Trees](10-trees-and-binary-search-trees.md#the-four-traversals) — tree traversals are graph traversals on an acyclic graph, without the need for a visited set.
- [Heaps and Priority Queues](11-heaps-and-priority-queues.md#the-minheap-class--hand-rolled-interview-ready) — the `MinHeap` powers Dijkstra and Prim.
- [Stacks and Queues](08-stacks-and-queues.md#queues-and-deques-in-javascript) — the queue behind BFS and the stack behind iterative DFS.
- [Recursion and Backtracking](09-recursion-and-backtracking.md#problem-5-word-search) — grid DFS with backtracking, the recursive cousin of the grid traversals here.
- [Tries and Advanced Structures](16-tries-and-advanced-structures.md#disjoint-set-union--recap) — recap of the DSU used for connectivity.
- [Dynamic Programming](14-dynamic-programming.md#the-two-ingredients-and-memoization-vs-tabulation) — DP over a DAG is memoized DFS in topological order.
- [System Design](../system-design/README.md) — dependency graphs and routing show up in real systems.

## Further Reading

- [Breadth-first search — Wikipedia](https://en.wikipedia.org/wiki/Breadth-first_search)
- [Depth-first search — Wikipedia](https://en.wikipedia.org/wiki/Depth-first_search)
- [Topological sorting — Wikipedia](https://en.wikipedia.org/wiki/Topological_sorting)
- [Disjoint-set data structure — Wikipedia](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)
- [Dijkstra's algorithm — Wikipedia](https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm)
- [Bellman–Ford algorithm — Wikipedia](https://en.wikipedia.org/wiki/Bellman%E2%80%93Ford_algorithm)
- [Kruskal's algorithm — Wikipedia](https://en.wikipedia.org/wiki/Kruskal%27s_algorithm)
- [Prim's algorithm — Wikipedia](https://en.wikipedia.org/wiki/Prim%27s_algorithm)
- [Kosaraju's algorithm — Wikipedia](https://en.wikipedia.org/wiki/Kosaraju%27s_algorithm)
- [Map — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
- [Set — MDN](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
