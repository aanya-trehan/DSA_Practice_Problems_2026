# Word Search

**Pattern:** DFS + Backtracking

> [!TIP]
> A cell can be reused in a different path, just not within the same path. Mark before recursion, unmark after recursion.

---

## The Question

Given an `m x n` grid of characters `board` and a string `word`, return `true` if `word` exists in the grid.

The word is built from letters of sequentially adjacent cells. Adjacent cells are horizontally or vertically neighbouring. The same cell may not be used more than once in a word.

## Example

```text
board = [
  ["A","B","C","E"],
  ["S","F","C","S"],
  ["A","D","E","E"]
]

word = "ABCCED"  →  true
word = "SEE"     →  true
word = "ABCB"    →  false
```

---

<details>
<summary><b>How to think about it</b></summary>

**Core idea:** Find the word by starting DFS from every cell matching the first character, then recursively search for the remaining characters in four directions.

**Dry run**

![dry run for ABCCED and ABCB](images/word_search_dry_run.png)

</details>

---

## Approach 1: Extra space (`visited[][]`)

1. Iterate through the entire board because the starting position is not fixed.
2. If `board[r][c] == word.charAt(0)`, start DFS with `ind = 0`.
3. In DFS:
   * Return `true` if `ind == word.length()` (entire word matched).
   * Return `false` if out of bounds, already visited, or character doesn't match `word.charAt(ind)`.
   * Mark the current cell as visited.
   * Explore all four directions with `ind + 1`.
   * Unmark the cell before returning.

**Backtracking**

Use a separate `visited[][]` matrix:

```java
vis[r][c] = true;

// Explore neighbours

vis[r][c] = false;
```

**Why unmark?** A cell can be reused in a different path, just not within the same path.

Always restore visited state, even when a path succeeds.

### Code

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int m = board.length;
        int n = board[0].length;

        // vis[r][c] is true if the cell is on the current path
        boolean[][] vis = new boolean[m][n];

        // Try every cell as the starting cell
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (board[r][c] == word.charAt(0)) {
                    if (dfs(board, r, c, word, vis, 0)) {
                        return true;
                    }
                }
            }
        }
        return false;
    }

    private boolean dfs(char[][] board, int r, int c,
                        String word, boolean[][] vis, int ind) {

        // Entire word matched
        if (ind == word.length()) return true;

        // Out of bounds, already on this path, or wrong character
        if (r < 0 || r >= board.length ||
            c < 0 || c >= board[0].length ||
            vis[r][c] ||
            board[r][c] != word.charAt(ind)) {
            return false;
        }

        // Choose: mark the cell as visited
        vis[r][c] = true;

        // Explore: try all four directions for the next character
        boolean found =
            dfs(board, r + 1, c, word, vis, ind + 1) ||
            dfs(board, r, c + 1, word, vis, ind + 1) ||
            dfs(board, r - 1, c, word, vis, ind + 1) ||
            dfs(board, r, c - 1, word, vis, ind + 1);

        // Undo: unmark the cell
        vis[r][c] = false;

        return found;
    }
}
```

### Time and Space Complexity

Let `m × n` be the board dimensions and `L` be the word length.

**Time:** `O(m × n × 4 × 3^(L-1))`

* Try every cell as a starting position: `m × n`.
* First character can lead to at most 4 directions.
* Subsequent moves have at most 3 choices because we cannot revisit the previous cell.
* Hence: `O(m × n × 4 × 3^(L-1))`.

**Auxiliary Space:** `O(m × n + L)`

* Visited matrix: `O(m × n)`.
* Recursion stack: `O(L)`, since each recursive call matches one character.

**What to say in the interview**

> "Any cell can be the start, so I try `m × n` starting cells. From the start I have 4 neighbours to try. After that I can't go back to the cell I came from, because it is marked, so every next step has at most 3 choices. The word has `L` letters, so that is about `3^(L-1)` more steps. Together: `O(m × n × 4 × 3^(L-1))`. It is an upper bound, because wrong letters and used cells cut many branches. In Big-O this simplifies to `O(m × n × 3^L)`."
>
> "For space, the visited matrix is `m × n`. The recursion goes at most `L` deep, because each call matches one letter. So `O(m × n + L)`."

---

## Approach 2: In-place

### Approach

Same DFS and backtracking. Only these things change:

1. Remove `vis[][]`. Mark a cell by replacing its letter with `'#'`.
2. `'#'` never equals a letter of the word, so the `vis[r][c]` check is not needed.
3. Save the letter before marking it and put it back after exploring (unmark).
4. Two quick checks before the DFS: the word must not be longer than `m × n`, and the board must have each letter of the word often enough. If not, return `false` at once.

The board is changed while DFS runs, and every cell is restored before we return.

### Code

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        int m = board.length;
        int n = board[0].length;

        // Word is longer than the number of cells, so it cannot fit
        if (word.length() > m * n) {
            return false;
        }

        // Count every letter on the board
        int[] count = new int[128];
        for (char[] line : board) {
            for (char ch : line) {
                count[ch]++;
            }
        }

        // The board must have each letter of the word often enough
        for (char ch : word.toCharArray()) {
            if (--count[ch] < 0) {
                return false;
            }
        }

        // Try every cell as the starting cell
        for (int r = 0; r < m; r++) {
            for (int c = 0; c < n; c++) {
                if (board[r][c] == word.charAt(0)) {
                    if (dfs(board, r, c, word, 0)) {
                        return true;
                    }
                }
            }
        }
        return false;
    }

    private boolean dfs(char[][] board, int r, int c,
                        String word, int ind) {

        // Entire word matched
        if (ind == word.length()) return true;

        // Out of bounds, wrong character, or '#' (already on this path)
        if (r < 0 || r >= board.length ||
            c < 0 || c >= board[0].length ||
            board[r][c] != word.charAt(ind)) {
            return false;
        }

        // Choose: remember the letter, then mark the cell with '#'
        char saved = board[r][c];
        board[r][c] = '#';

        // Explore: try all four directions for the next character
        boolean found =
            dfs(board, r + 1, c, word, ind + 1) ||
            dfs(board, r, c + 1, word, ind + 1) ||
            dfs(board, r - 1, c, word, ind + 1) ||
            dfs(board, r, c - 1, word, ind + 1);

        // Undo: put the letter back
        board[r][c] = saved;

        return found;
    }
}
```

### Time and Space Complexity

Let `m × n` be the board dimensions and `L` be the word length.

**Time:** `O(m × n × 4 × 3^(L-1))`, same as Approach 1.

* The two quick checks cost `O(m × n + L)`, which is small compared to the DFS.
* They only help by stopping early when the word cannot exist.

**Auxiliary Space:** `O(L)`

* No visited matrix.
* Recursion stack: `O(L)`.
* The letter count array has a fixed size (128), so it is `O(1)`.

**What to say in the interview**

> "It is the same DFS, so the time is the same: `O(m × n × 4 × 3^(L-1))`, which is `O(m × n × 3^L)` in Big-O. The two quick checks are one pass over the board and one over the word, `O(m × n + L)`. That is tiny next to the DFS, so the time doesn't change. They only help by stopping early when the word cannot exist."
>
> "For space, there is no visited matrix. Only the recursion stack is left, `L` deep, so `O(L)`. The trade-off is that I change the board while searching, so I put every letter back before returning."

---

## Pattern to Remember

**Quick Revision**

* Starting position can be anywhere.
* Match `word.charAt(ind)` at every cell.
* Increment `ind` when moving to a neighbour.
* Four directions: up, down, left, right.
* Never reuse a cell in the same path.
* Mark before recursion; unmark after recursion.
* Return `true` as soon as any path matches the entire word.

**Connection to Rat in a Maze:** Same DFS + backtracking pattern (see [rat_in_a_maze.md](rat_in_a_maze.md)). The difference is that Word Search matches a given sequence of characters instead of collecting all valid paths.
