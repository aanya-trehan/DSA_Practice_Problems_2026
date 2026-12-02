# DP on Grids: The Method

**Pattern:** Dynamic Programming on a 2D grid (recursion, memoization, tabulation, space optimization)

![Pattern](https://img.shields.io/badge/Pattern-DP_on_Grids-blue) ![Series](https://img.shields.io/badge/Series-6_problems-green)

**First problem using this method:** [Unique Paths](unique_paths.md)

---

## Quick Revision

### Writing the recursion (3 steps)

| Step | What to do |
|------|------------|
| 1 | Express everything in terms of two indexes: `i` = row, `j` = column. Then write the base cases |
| 2 | Explore all paths (do all the stuff the question allows) |
| 3 | Combine: **sum** if counting ways, **min** or **max** if asked for min or max |

### Base cases when counting ways

| Case | Return |
|------|--------|
| Reached the destination | `1` (this path counts) |
| Went out of the grid (`i < 0` or `j < 0`) | `0` (this path does not count) |

### The 4 stages (always in this order)

| Stage | What changes | Time | Space |
|-------|--------------|------|-------|
| 1. Recursion | Try all paths | Exponential | Stack = path length |
| 2. Memoization | Store each `(i, j)` answer | Number of states `m * n` | `m * n` table + stack |
| 3. Tabulation | Loops from the base case up | `m * n` | `m * n` table, no stack |
| 4. Space optimization | Keep only the previous row | `m * n` | One row (`n`) |

### Recursion to memoization (3 steps)

1. Declare `dp` with the size of the **maximum values** of the changing parameters, filled with `-1`.
2. Store the answer before returning: `dp[i][j] = answer`.
3. At the start of every call, if `dp[i][j] != -1`, return it.

### Memoization to tabulation (3 steps)

1. Declare the base case.
2. Express all states as nested `for` loops (one loop per changing parameter).
3. Copy the recurrence and write `f(...)` as `dp[...]`.

### Space optimization rule

If a cell only needs the **previous row** and the **previous column**, keep only two rows (`prev` and `curr`).

**Memory cue:** Index, explore, combine. Then store it, then loop it, then shrink it.

---

## The Details

<details>
<summary>Prerequisite: the "count ways" trick (recursion lecture 7)</summary>

Without this trick, recursion on grids is hard. Whenever you write a recursion that counts ways:

1. Write a base case that returns `1` if the condition is met (a valid way) or `0` if not.
2. Take all the recursive calls you make.
3. Return their **sum** (`left + right`, or `up + left` on a grid).

Every call that reaches the destination returns 1, every bad call returns 0, and adding them up gives the count.

</details>

<details>
<summary>Why recursion for "count paths"?</summary>

The question wants **all possible ways** to go from the start to the end. Whenever you must try all ways, you use recursion. You try one way, then another, and keep counting. DP only comes after that, to avoid doing the same work again.

</details>

<details>
<summary>Why the recursion starts at the bottom-right and moves up and left</summary>

`f(i, j)` is defined as "the number of ways to reach `(i, j)` from `(0, 0)`". So the full answer is the cell we want to reach: `f(m - 1, n - 1)`. That is where the recursion starts. Then the question's moves (right and down) are reversed, so we move **up** (`i - 1`) and **left** (`j - 1`), until we reach `(0, 0)`.

Generic rule: start at the cell where the full answer lives, and walk back towards the start.

</details>

<details>
<summary>Top-down and bottom-up: what they really mean</summary>

Many people say "bottom-up means going from 0 to n". That is not the real meaning.

- **Recursion (top-down):** the first call is for the answer cell. It goes down into smaller problems until the base case. Then the answers come back up. The top gets its answer by going down.
- **Tabulation (bottom-up):** you start from the **base case** and build bigger answers from it, step by step, until you reach the answer cell at the top.

So the direction is about **base case to answer**, not about index numbers.

</details>

<details>
<summary>How to size the dp array</summary>

Find the parameters that change in the recursion (here `i` and `j`). Their maximum values are where the recursion starts (`m - 1` and `n - 1`). To use index `m - 1`, the array needs size `m`. Same for `n`. So the table is `dp[m][n]`.

In Java you can pass a 2D array directly into the recursion. (In C++ you must declare the size, which makes passing it harder.)

</details>

<details>
<summary>How to find the states for the loops (tabulation)</summary>

Ask: what values can `i` take? `0` up to `m - 1`. For each `i`, what can `j` be? `0` up to `n - 1`. So there are two states, row and column, and they become **two nested loops**: the outer loop for `i`, the inner loop for `j`.

The loops fill the table row by row, left to right. Every cell is filled after the cells it depends on (the one above and the one on the left).

</details>

<details>
<summary>The out of bounds problem in tabulation</summary>

In recursion, `i < 0` and `j < 0` return `0`. A table cannot have index `-1`, so that base case cannot be written in the table. Handle it with checks instead:

```java
int up = 0;
int left = 0;
// only read the cell above if there is a row above
if (i > 0) up = dp[i - 1][j];
// only read the cell on the left if there is a column on the left
if (j > 0) left = dp[i][j - 1];
```

Out of bounds then simply adds `0`, exactly like the recursion.

</details>

<details>
<summary>When can you space optimize? (the golden rule)</summary>

Look at what a cell reads. In Unique Paths, `dp[i][j]` reads `dp[i - 1][j]` (previous row) and `dp[i][j - 1]` (same row, previous column).

- Nothing older than the previous row is ever read. So keeping the whole table is a waste.
- Keep `prev` (the previous row) and `curr` (the row you are filling). When the row is done, `prev = curr`.

If a cell needs only the previous row and the previous column, you can space optimize. This is **not needed in interviews** (most interviewers do not expect it), but it is a good extra.

</details>

<details>
<summary>The 6 problems in this series</summary>

1. Count paths (Unique Paths)
2. Count paths with obstacles
3. Minimum path sum
4. Maximum path sum (with conditions, not the standard way)
5. Triangle
6. A problem with two start points (two people), to learn how to extend the idea

These six are all different types. After them, most DP problems on grids or 2D matrices follow one of these patterns.

</details>

<details>
<summary>What to say in an interview</summary>

- Start with the recursion and say the time is exponential.
- Move to memoization. This is already an accepted answer.
- Go to tabulation to remove the recursion stack space.
- Space optimization is a bonus. Doing it well impresses the interviewer, so it is better to offer it before they ask.

</details>

---

## Key Points

> [!TIP]
> - Every grid DP starts the same way: `i` and `j`, base cases, explore, combine.
> - Counting ways means **sum**. Min or max means take the **min** or **max**.
> - Memoization works because of **overlapping sub problems**.
> - Tabulation is "from the base case up", not "from 0 to n".
> - Space optimization works when only the previous row and previous column are read.
