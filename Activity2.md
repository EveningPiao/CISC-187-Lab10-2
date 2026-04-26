# Activity 2: Why Dijkstra's Algorithm Fails on Negative Weights

Dijkstra's correctness depends on when all weights are positive (or zero), extending a path can only make it longer — so once we have found the shortest path to a vertex, no future exploration can improve it.

However, when negative edges exist, traveling through more vertices may actually *reduce* the total path cost. This means a vertex that Dijkstra has already finalized could later be reached by a shorter path through a negative edge — but Dijkstra never goes back to update it.  

### A Failure Example

Consider this graph:

```
       A ────(2)────► B
       │              │
      (1)          (-3)
       │              │
       ▼              ▼
       C ◄────────────┘
```

### Edges:
- `A → B` with weight `2`
- `A → C` with weight `1`
- `B → C` with weight `-3`

**Initial distances:** `dist(A) = 0`, `dist(B) = ∞`, `dist(C) = ∞`

**Step 1:** Pick `A`. Mark `A` visited.
- Relax `A → B`: `dist(B) = 2`
- Relax `A → C`: `dist(C) = 1`

**Step 2:** Among unvisited vertices, the smallest is `C` (distance 1). **Mark `C` visited and finalize its distance as 1.**
- `C` has no outgoing edges, so no relaxation.

**Step 3:** Pick `B` (distance 2). Mark `B` visited.
- Relax `B → C`: would give `2 + (-3) = -1`, which is less than `1`.
- **But `C` is already finalized! Dijkstra does not update it.**

**Final (incorrect) distances:** `A = 0`, `B = 2`, `C = 1`.

**Actual shortest distance from A to C:** `A → B → C = 2 + (-3) = -1`.

Dijkstra reports `dist(C) = 1`, but the true shortest path has length `-1`. The algorithm has produced the **wrong answer**.

---

Dijkstra's algorithm fails on graphs with negative edge weights because its greedy "finalize and forget" strategy depends on the monotonic property that paths can only grow longer as more edges are added. Negative edges break this property.