# M-Coloring Problem

**Pattern:** Backtracking — Choose → Explore → Undo

> [!TIP]
> If a later vertex cannot be colored, undo the assignment and try another color.

---

## The Question

You are given an undirected graph with `V` vertices (numbered `0` to `V-1`) as a list of edges, and an integer `m`.

Determine whether the graph can be colored with **at most `m` colors**, so that no two adjacent vertices have the same color.

Return `true` if it is possible, otherwise `false`.

## Example

```text
Input:
V = 4
edges = [[0,1], [0,2], [0,3], [1,3], [2,3]]
m = 3

Output: true

With m = 2, the output is false.
```

---

<details>
<summary><b>How to think about it</b></summary>

**Core intuition**

- Color vertices one by one, starting from vertex `0`.
- For each vertex, try colors from `1` to `M`.
- Check whether the color is safe (no adjacent vertex has the same color).
- If safe, assign it and move to the next vertex.
- If a later vertex cannot be colored, undo the assignment and try another color.

**Data structures**

**Adjacency List:** Stores the neighbours of each vertex.

```java
List<List<Integer>> adj = new ArrayList<>();
```

For an undirected edge `(u, v)`, add both directions:

```java
adj.get(u).add(v);
adj.get(v).add(u);
```

**Color Array:**

```java
int[] colors = new int[n];
```

- `0` = uncolored.
- `1` to `M` = available colors.

**Dry run**

![dry run for m = 3 and m = 2](images/m_coloring_dry_run.png)

</details>

---

## Approach

1. Build the adjacency list from the given edges.
2. Initialize a color array of size `n` with zeros.
3. Start recursive coloring from vertex `0`.
4. Try every color from `1` to `M`.
5. Use `isSafe()` to check whether the color can be assigned.
6. If safe, assign the color and recursively process the next vertex.
7. If recursion fails, reset the color to `0` and try another color.
8. If all vertices are colored, return `true`; otherwise return `false`.

---

## Code

```java
import java.util.*;

class Solution {

    // Check whether assigning a color to a node is safe
    private boolean isSafe(int node, int col,
                           int[] colors, List<List<Integer>> adj) {

        // Check all neighbours of the current node
        for (int neighbour : adj.get(node)) {

            // Same color as a neighbour means invalid
            if (colors[neighbour] == col) {
                return false;
            }
        }

        return true;
    }

    // Main recursive backtracking function
    private boolean solve(int node, int n, int m,
                          int[] colors, List<List<Integer>> adj) {

        // All vertices have been successfully colored
        if (node == n) return true;

        // Try every available color
        for (int col = 1; col <= m; col++) {

            // Check whether the color is safe
            if (isSafe(node, col, colors, adj)) {

                // Assign the color
                colors[node] = col;

                // Recursively color the next vertex
                if (solve(node + 1, n, m, colors, adj)) {
                    return true;
                }

                // Backtrack: undo the assignment
                colors[node] = 0;
            }
        }

        return false;
    }

    // Build graph and start coloring
    public boolean graphColoring(int[][] edges, int m, int n) {

        // Create adjacency list
        List<List<Integer>> adj = new ArrayList<>();

        // Initialize empty lists for all vertices
        for (int i = 0; i < n; i++) {
            adj.add(new ArrayList<>());
        }

        // Build undirected graph
        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];

            adj.get(u).add(v);
            adj.get(v).add(u);
        }

        // 0 means uncolored
        int[] colors = new int[n];

        // Start coloring from vertex 0
        return solve(0, n, m, colors, adj);
    }
}
```

<details>
<summary><b>Function by function (with pseudocode)</b></summary>

**Function 1: `isSafe()`**

```java
private boolean isSafe(int node, int col,
                       int[] colors, List<List<Integer>> adj)
```

**Purpose:** Check whether assigning color `col` to vertex `node` is valid.

```text
FOR each neighbour of the current node:

    IF neighbour already has color 'col':
        RETURN false

RETURN true
```

**Function 2: `solve()`**

```java
private boolean solve(int node, int n, int m,
                      int[] colors, List<List<Integer>> adj)
```

**Purpose:** Main backtracking function. Tries colors, recursively processes vertices, and undoes choices when needed.

```text
IF node == n:
    RETURN true

FOR col from 1 to m:

    IF isSafe(node, col, colors, adj):

        ASSIGN col to colors[node]

        IF solve(node + 1, n, m, colors, adj) == true:
            RETURN true

        UNDO the assignment:
            colors[node] = 0

RETURN false
```

**Function 3: `graphColoring()`**

```java
public boolean graphColoring(int[][] edges, int m, int n)
```

**Purpose:** Build the graph, initialize the color array, and start recursion.

```text
CREATE adjacency list

INITIALIZE empty list for all n vertices

FOR each edge:
    u = edge[0]
    v = edge[1]

    ADD v to adj[u]
    ADD u to adj[v]

CREATE colors array of size n
INITIALIZE all values to 0

RETURN solve(0, n, m, colors, adj)
```

</details>

---

## Time and Space Complexity

**Time Complexity: `O(M^V × (V+E))`**

- Each of the `V` vertices can have up to `M` color choices.
- This gives up to `M^V` possible assignments.
- Checking whether a color is safe requires examining the current vertex's neighbours, bounded by `O(V+E)` across the graph.
- Hence, this is a safe upper bound.

**Space Complexity: `O(V+E)`**

- Adjacency list: `O(V+E)`.
- Color array: `O(V)`.
- Recursion stack: `O(V)`.

Overall: `O(V+E)`.

**What to say in the interview**

> "I color the vertices one by one, so the recursion is `V` levels deep. Each vertex tries up to `M` colors, so there are at most `M^V` assignments. Before I use a color, I check the neighbours of that vertex, and I use `V + E` as a safe bound for that check. So the time is `O(M^V × (V+E))`. It is a loose upper bound, because the safe check cuts most branches early."
>
> "For space, the adjacency list is `O(V+E)`, the color array is `O(V)`, and the recursion goes `V` deep. So it is `O(V+E)` overall."

---

## Pattern to Remember

**Choose → Explore → Undo**

```text
colors[node] = col;            // choose
solve(node + 1, ...)           // explore
colors[node] = 0;              // undo
```

Same idea as [N-Queens](n_queens.md) and [Sudoku Solver](sudoku_solver.md): check if it is safe, place, recurse, undo.
