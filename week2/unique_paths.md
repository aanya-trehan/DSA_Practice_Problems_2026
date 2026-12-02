# Unique Paths

**Question Link:** [LeetCode 62 - Unique Paths](https://leetcode.com/problems/unique-paths/)

**Pattern:** DP on Grids (count paths). The method is explained in [DP on Grids: The Method](dp_on_grids_intro.md)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-DP_on_Grids-blue) ![Time](https://img.shields.io/badge/Time-O(m*n)-green) ![Space](https://img.shields.io/badge/Space-O(n)-green)

---

## The Question

You are at the **top-left** cell `(0, 0)` of an `m x n` grid. The destination is the **bottom-right** cell `(m - 1, n - 1)`. You can only move **right** or **down**. Return the number of unique paths.

```
Input:  m = 2, n = 2     Output: 2
Input:  m = 3, n = 3     Output: 6
```

For a `2 x 2` grid the two paths are: right then down, and down then right.

---

## Quick Revision

| Approach | Idea | Time | Space |
|----------|------|------|-------|
| 1. Recursion | `f(i, j) = f(i - 1, j) + f(i, j - 1)` | Exponential | `O(m + n)` stack |
| 2. Memoization | Store each `(i, j)` | `O(m * n)` | `O(m * n)` + stack |
| 3. Tabulation | Fill a table from `(0, 0)` | `O(m * n)` | `O(m * n)` |
| 4. Space optimized | Keep only the previous row | `O(m * n)` | `O(n)` |
| 5. Combinatorics | `C(m + n - 2, m - 1)` | `O(min(m, n))` | `O(1)` |

**Recurrence:** `f(i, j) = f(i - 1, j) + f(i, j - 1)` (up + left)

**Base cases:** `f(0, 0) = 1`. If `i < 0` or `j < 0`, return `0`.

**Answer:** `f(m - 1, n - 1)`

**Memory cue:** Count ways means sum. A cell is reached either from above or from the left, so add those two.

---

## Approach 1: Recursion

**Idea**

1. `f(i, j)` is the number of ways to reach `(i, j)` from `(0, 0)`.
2. Start at `f(m - 1, n - 1)` (the cell we want).
3. The moves in the question are right and down. Going backwards, they become **up** and **left**.
4. Base cases: reached `(0, 0)` returns `1`. Out of the grid returns `0`.
5. Count all the ways: return `up + left`.

**Code**

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // start from the destination and walk back
        return f(m - 1, n - 1);
    }

    private int f(int i, int j) {
        // reached the start: this path counts
        if (i == 0 && j == 0) return 1;
        // went out of the grid: this path does not count
        if (i < 0 || j < 0) return 0;

        // ways if the last move was down (we came from above)
        int up = f(i - 1, j);
        // ways if the last move was right (we came from the left)
        int left = f(i, j - 1);

        // add all the ways
        return up + left;
    }
}
```

<details>
<summary>How the recursion is built (the 3 steps)</summary>

1. **Indexes:** `i` is the row and `j` is the column. Write the base cases.
2. **Explore:** from `(i, j)` there are two ways to have arrived: from above (`i - 1`) or from the left (`j - 1`).
3. **Combine:** the question asks for the total number of ways, so add them.

The base case `i == 0 && j == 0` is checked before the out of bounds case. `(0, 0)` is inside the grid, so it must return `1`.

</details>

<details>
<summary>Walkthrough on a 3 x 3 grid</summary>

![Unique Paths recursion tree](../images/week2/unique_paths_recursion_tree.png)

- `f(2, 2)` calls `f(1, 2)` (up) and `f(2, 1)` (left).
- `f(1, 2)` calls `f(0, 2)` and `f(1, 1)`. `f(2, 1)` calls `f(1, 1)` and `f(2, 0)`.
- `f(0, 2)` calls `f(-1, 2)` (returns `0`) and `f(0, 1)`, which calls `f(0, 0)` (returns `1`). So `f(0, 1) = 0 + 1 = 1` and `f(0, 2) = 0 + 1 = 1`.
- `f(1, 1) = f(0, 1) + f(1, 0) = 1 + 1 = 2`.
- `f(1, 2) = 1 + 2 = 3`. `f(2, 1) = 2 + 1 = 3`.
- `f(2, 2) = 3 + 3 = 6`.

Notice that `f(1, 1)` was calculated **two times**. That is the overlapping sub problem.

</details>

<details>
<summary>Why the time is exponential and the stack is O(m + n)</summary>

**Time:** there are `m * n` cells, and each one makes two calls. The calls double again and again, so the time is exponential.

**Stack space:** it is the **path length**. To go from `(3, 3)` to `(0, 0)` you go up 3 times and left 3 times, that is 6 calls deep. In general, the path length is `(m - 1) + (n - 1)`.

</details>

> [!NOTE]
> **Complexity (recursion):** Time exponential. Space `O((m - 1) + (n - 1))` for the recursion stack.

---

## Approach 2: Memoization

**Idea**

The same `(i, j)` is solved again and again. So store the answer the first time and reuse it.

1. The changing parameters are `i` (max `m - 1`) and `j` (max `n - 1`). So declare `dp[m][n]`, filled with `-1` (means "not solved yet").
2. Before returning, store the answer: `dp[i][j] = up + left`.
3. At the start of every call, if `dp[i][j]` is not `-1`, return it.

**Code**

```java
import java.util.*;

class Solution {
    public int uniquePaths(int m, int n) {
        // dp[i][j] = ways to reach (i, j), -1 means not solved yet
        int[][] dp = new int[m][n];
        for (int[] row : dp) {
            Arrays.fill(row, -1);
        }
        return f(m - 1, n - 1, dp);
    }

    private int f(int i, int j, int[][] dp) {
        // reached the start
        if (i == 0 && j == 0) return 1;
        // went out of the grid
        if (i < 0 || j < 0) return 0;

        // already solved this cell, reuse the answer
        if (dp[i][j] != -1) return dp[i][j];

        int up = f(i - 1, j, dp);
        int left = f(i, j - 1, dp);

        // store the answer before returning
        return dp[i][j] = up + left;
    }
}
```

<details>
<summary>Why the time becomes O(m * n)</summary>

The calls can only be for `(0, 0)`, `(0, 1)`, `(0, 2)` and so on up to `(m - 1, n - 1)`. That is at most `m * n` different calls. Each one is now solved **once**, because later calls just read the table. So the time is the number of states, `O(m * n)`.

The space is `O(m * n)` for the table, plus the recursion stack of `(m - 1) + (n - 1)`.

</details>

<details>
<summary>Is this enough for an interview?</summary>

It is an accepted answer. But the recursion stack is still there and can be slow or overflow on big grids. Going to tabulation removes the stack.

</details>

> [!NOTE]
> **Complexity (memoization):** Time `O(m * n)`. Space `O(m * n)` for the table, plus `O((m - 1) + (n - 1))` for the stack.

---

## Approach 3: Tabulation (bottom-up)

![Unique Paths tabulation](../images/week2/unique_paths_tabulation.png)

**Idea**

Remove the recursion. Start from the base case and fill the table.

1. **Base case:** `dp[0][0] = 1`.
2. **States:** two nested loops, `i` from `0` to `m - 1` and `j` from `0` to `n - 1`.
3. **Copy the recurrence:** `dp[i][j] = up + left`, where `up = dp[i - 1][j]` and `left = dp[i][j - 1]`.

The answer is stored at `dp[m - 1][n - 1]`.

**Code**

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // dp[i][j] = ways to reach (i, j)
        int[][] dp = new int[m][n];

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                // base case: one way to be at the start
                if (i == 0 && j == 0) {
                    dp[i][j] = 1;
                    continue;
                }

                // no row above or no column on the left means 0 ways from there
                int up = 0;
                int left = 0;
                // there is a row above
                if (i > 0) up = dp[i - 1][j];
                // there is a column on the left
                if (j > 0) left = dp[i][j - 1];

                // add both ways
                dp[i][j] = up + left;
            }
        }
        // the answer is in the bottom-right cell
        return dp[m - 1][n - 1];
    }
}
```

<details>
<summary>Dry run on a 3 x 3 grid</summary>

| | j = 0 | j = 1 | j = 2 |
|---|-------|-------|-------|
| **i = 0** | 1 | 1 | 1 |
| **i = 1** | 1 | 2 | 3 |
| **i = 2** | 1 | 3 | 6 |

- `(0, 0)` is the base case: `1`.
- First row: only a left neighbour (up is `0`), so each cell copies the one on its left: `1 1 1`.
- First column: only an up neighbour, so each cell copies the one above: `1 1`.
- `(1, 1) = up (1) + left (1) = 2`.
- `(1, 2) = up (1) + left (2) = 3`. `(2, 1) = up (2) + left (1) = 3`.
- `(2, 2) = up (3) + left (3) = 6`.

</details>

<details>
<summary>Why the checks `i > 0` and `j > 0`</summary>

When `i == 0` there is no row above, and `dp[i - 1][j]` would be index `-1`. The same for `j == 0` and the column on the left. The recursion handled this with the `i < 0 || j < 0` base case. A table cannot do that, so we keep `up = 0` and `left = 0` by default and only read the table when the neighbour exists.

</details>

> [!NOTE]
> **Complexity (tabulation):** Time `O(m * n)` (two nested loops). Space `O(m * n)` for the table. No recursion stack.

---

## Approach 4: Space Optimization

**Idea**

Look at what each cell reads: `dp[i - 1][j]` (previous row) and `dp[i][j - 1]` (current row, previous column). Nothing older than the previous row is needed. So keep just two rows.

- `prev` is the previous row.
- `curr` is the row being filled.
- When a row is finished, `prev = curr`.

**Code**

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // the previous row (starts as all zeros)
        int[] prev = new int[n];

        for (int i = 0; i < m; i++) {
            // the row we are filling now
            int[] curr = new int[n];

            for (int j = 0; j < n; j++) {
                // base case: one way to be at the start
                if (i == 0 && j == 0) {
                    curr[j] = 1;
                    continue;
                }

                int up = 0;
                int left = 0;
                // the cell above sits in the previous row
                if (i > 0) up = prev[j];
                // the cell on the left sits in the current row
                if (j > 0) left = curr[j - 1];

                curr[j] = up + left;
            }
            // the current row becomes the previous row for the next i
            prev = curr;
        }
        // last row, last column
        return prev[n - 1];
    }
}
```

<details>
<summary>Dry run on a 3 x 3 grid</summary>

| i | prev (row above) | curr (after filling) |
|---|------------------|----------------------|
| 0 | `0 0 0` | `1 1 1` |
| 1 | `1 1 1` | `1 2 3` |
| 2 | `1 2 3` | `1 3 6` |

At `i = 1, j = 1`: up is `prev[1] = 1`, left is `curr[0] = 1`, so `curr[1] = 2`. At `i = 2, j = 2`: up is `prev[2] = 3`, left is `curr[1] = 3`, so `curr[2] = 6`. The answer is `prev[n - 1] = 6`.

The older rows are never touched again, so they can be dropped.

</details>

<details>
<summary>Is this needed for interviews?</summary>

No. Most interviewers do not ask for space optimization and will not reject you for it. But it is a good extra if you can do it, because it shows you understand which cells each cell depends on.

</details>

> [!NOTE]
> **Complexity (space optimized):** Time `O(m * n)`. Space `O(n)` for two rows.

---

## Approach 5: Combinatorics (not taught in this video)

**Idea**

Every path has exactly `(m - 1)` moves **down** and `(n - 1)` moves **right**, in some order. So every path has `(m - 1) + (n - 1) = m + n - 2` moves in total. A path is decided by **which** of those moves are the downs. So:

```
answer = C(m + n - 2, m - 1)
```

Check with `3 x 3`: total moves = 4, downs = 2, `C(4, 2) = 6`. Correct.

**Code**

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // total moves: (m - 1) downs and (n - 1) rights
        int total = m + n - 2;
        // choose the smaller side to keep the loop short
        int r = Math.min(m, n) - 1;

        long ans = 1;
        for (int i = 1; i <= r; i++) {
            // multiply, then divide: the result is always a whole number at each step
            ans = ans * (total - r + i) / i;
        }
        return (int) ans;
    }
}
```

<details>
<summary>Why multiply first and divide after, in this order</summary>

`C(total, r)` is `total * (total - 1) * ... * (total - r + 1)` divided by `r!`. Doing the multiplication and division one step at a time, `ans = ans * (total - r + i) / i`, keeps `ans` equal to `C(total - r + i, i)` after step `i`. That is always a whole number, so the integer division loses nothing. It also avoids the huge numbers from computing the full factorials.

Using `long` for `ans` leaves room for the multiplication before the division.

</details>

<details>
<summary>Why this is the best approach</summary>

It needs no table and no recursion. Time is `O(min(m, n))` and space is `O(1)`. The DP versions above are the way to learn the method, but this one is the fastest.

</details>

> [!NOTE]
> **Complexity (combinatorics):** Time `O(min(m, n))`. Space `O(1)`.

---

## Key Points

> [!TIP]
> - A cell can only be reached from **above** or from the **left**, so `ways = up + left`.
> - Base cases: `(0, 0)` returns `1`, out of the grid returns `0`.
> - The recursion repeats `(i, j)` calls. That is why memoization works.
> - In tabulation, the first row and first column are all `1` (only one way to reach them).
> - Space optimization works because only the previous row is read.
> - Combinatorics: `C(m + n - 2, m - 1)` is the shortest and fastest.
> - This problem is mainly used to learn DP on 2D grids: recursion in 2D, memoization in 2D, tabulation in 2D, space optimization in 2D.
