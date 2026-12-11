# N-Queens

**Pattern:** Backtracking (place, recurse, undo), one queen per row

> [!TIP]
> One queen per row, so recurse row by row and try every column. Three boolean arrays (column and two diagonals) make every safety check O(1).

---

## The Question

Place `n` queens on an `n × n` chessboard so that no two queens attack each other. Return **all** valid boards.

- Each board is a list of `n` strings.
- `'Q'` is a queen and `'.'` is an empty cell.
- A queen attacks along its row, column and both diagonals.

## Example

```text
Input:  n = 4

Output: [
  [".Q..",
   "...Q",
   "Q...",
   "..Q."],

  ["..Q.",
   "Q...",
   "...Q",
   ".Q.."]
]
```

Two boards are valid for `n = 4`.

---

<details>
<summary><b>How to think about it</b></summary>

1. **One queen per row**
   - `n` queens, `n` rows, and a row cannot hold two queens.
   - So every row has exactly one queen.
   - Place them top to bottom, one row at a time.
   - We never need to track rows.

2. **In each row, try every column**
   - Loop `col` from `0` to `n - 1`.
   - If the spot is safe: place the queen, go to the next row, then undo.

3. **What does "safe" mean?**
   - Column is free.
   - Both diagonals are free.
   - (Row is already fine.)

4. **Checking every earlier queen is slow**
   - Two queens share a diagonal when `abs(r1 - r2) == abs(c1 - c2)`.
   - That means a loop for every spot, so give each diagonal a number instead.

5. **Down-left diagonal: `row + col` stays the same**
   - One step down-left means row `+1` and col `-1`, so the sum does not change.
   - Example: `(0,3) (1,2) (2,1) (3,0)` all have sum `3`.

6. **Down-right diagonal: `row - col` stays the same**
   - One step down-right means row `+1` and col `+1`, so the difference does not change.
   - Example: `(0,1) (1,2) (2,3)` all have difference `-1`.
   - The difference can be negative, so add `n - 1` to make it a valid index.

7. **Three arrays remember what is taken**
   - `columnUsed[col]`
   - `sumDiagonalUsed[row + col]`
   - `diffDiagonalUsed[row - col + n - 1]`
   - The diagonal arrays have size `2n - 1`.

8. **Place, recurse, undo**
   - Place `'Q'` and mark all three arrays.
   - Call `solve(row + 1)`.
   - Undo: put `'.'` back and unmark all three arrays.

9. **Base case: `row == n`**
   - All `n` queens are placed, so this board is valid.
   - Copy each row with `new String(board[i])` and save it.
   - Do not stop at the first board, we need all of them.

10. **Walk through `n = 4`**
    - See the dry run image below.

![diagonal numbers](images/n_queens_diagonals.png)

![dry run n = 4](images/n_queens_dry_run.png)

<details>
<summary><b>Full reasoning: where the diagonal formulas come from</b></summary>

**Why does `row + col` work for down-left?**

| Cell | Row | Col | Row + Col |
|---|---:|---:|---:|
| A | 0 | 3 | 3 |
| B | 1 | 2 | 3 |
| C | 2 | 1 | 3 |
| D | 3 | 0 | 3 |

- Row goes up by 1 and col goes down by 1, so they cancel.
- To keep the sum fixed, a row increase must be matched by an equal col decrease.
- That is exactly how movement along this diagonal works, so equal sum means same diagonal.

**Why does `row - col` work for down-right?**

| Cell | Row | Col | Row - Col |
|---|---:|---:|---:|
| A | 0 | 1 | -1 |
| B | 1 | 2 | -1 |
| C | 2 | 3 | -1 |

- Row and col both go up by 1, so the difference stays the same.

**Array size is `2n - 1`**

- Smallest `row + col` is `0 + 0 = 0`.
- Largest is `(n - 1) + (n - 1) = 2n - 2`.
- Values `0` to `2n - 2` need `2n - 1` slots.

**Why `+ n - 1` for the difference**

- Smallest `row - col` is `0 - (n - 1) = -(n - 1)`.
- Java has no negative indices.
- Add `n - 1` and the smallest value becomes index `0`.
- Largest `row - col` is `n - 1`, which becomes `2n - 2`. Same `2n - 1` slots.

![index shift](images/n_queens_index_shift.png)

**Interview lesson:** When you keep checking whether two positions share a property, look for a formula that gives that property a number. Then a lookup replaces the loop.

</details>

</details>

---

## Approach

**Main function `solveNQueens`**

1. Create the answer list `List<List<String>> ans`.
2. Create the board and fill every cell with `'.'`.
3. Create the three tracking arrays:
   - `columnUsed`
   - `sumDiagonalUsed` for `row + col` (down-left)
   - `diffDiagonalUsed` for `row - col + n - 1` (down-right)
4. Call `solve` starting at row `0`.
5. Return `ans`.

**Helper `solve(row, ...)`**

1. If `row == n`, copy the board into a list of strings, add it to `ans`, return.
2. Loop `col` from `0` to `n - 1`.
3. If the column and both diagonals are free:
   - Place `'Q'` and mark the three arrays.
   - Call `solve(row + 1, ...)`.
   - Undo: put `'.'` back and unmark the three arrays.

---

## Code

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        // all valid boards go here
        List<List<String>> ans = new ArrayList<>();

        // empty board, every cell is '.'
        char[][] board = new char[n][n];
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        // remember which columns and diagonals already have a queen
        boolean[] columnUsed = new boolean[n];
        boolean[] sumDiagonalUsed = new boolean[2 * n - 1];
        boolean[] diffDiagonalUsed = new boolean[2 * n - 1];

        // start placing queens from row 0
        solve(0, n, board, columnUsed, sumDiagonalUsed, diffDiagonalUsed, ans);

        return ans;
    }

    private void solve(int row, int n, char[][] board, boolean[] columnUsed,
                       boolean[] sumDiagonalUsed, boolean[] diffDiagonalUsed,
                       List<List<String>> ans) {

        // all n queens are placed, save a copy of this board
        if (row == n) {
            List<String> currAns = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                currAns.add(new String(board[i]));
            }
            ans.add(currAns);
            return;
        }

        // try every column in this row
        for (int col = 0; col < n; col++) {

            // safe only if column and both diagonals are free
            if (!columnUsed[col]
                    && !sumDiagonalUsed[row + col]
                    && !diffDiagonalUsed[row - col + n - 1]) {

                // place the queen and mark column and diagonals
                board[row][col] = 'Q';
                columnUsed[col] = true;
                sumDiagonalUsed[row + col] = true;
                diffDiagonalUsed[row - col + n - 1] = true;

                // go to the next row
                solve(row + 1, n, board, columnUsed, sumDiagonalUsed, diffDiagonalUsed, ans);

                // undo, so the next column in this row starts clean
                board[row][col] = '.';
                columnUsed[col] = false;
                sumDiagonalUsed[row + col] = false;
                diffDiagonalUsed[row - col + n - 1] = false;
            }
        }
    }
}
```

---

## Time and Space Complexity

Let `n` be the board size and `S` be the number of valid boards.

- **Time: `O(n!)` for the search + `O(S × n²)` to copy boards**
  - Row 0 has at most `n` columns to try.
  - Row 1 has at most `n - 1`, because one column is already taken.
  - Row 2 has at most `n - 2`, and so on.
  - So there are at most `n × (n - 1) × ... × 1 = n!` paths. Diagonals cut many of them early.
  - Each safety check is `O(1)` because of the boolean arrays.
  - Each saved board copies `n` rows of `n` characters, so `O(n²)`.
- **Auxiliary Space: `O(n²)`**
  - The board takes `O(n²)`.
  - The three arrays take `O(n)`.
  - The recursion stack is `n` deep, so `O(n)`.
- **Output Space: `O(S × n²)`**
  - Each board is `n` strings of length `n`.

| Approach | Safety check | Time | Auxiliary Space |
|---|---|---|---|
| Check every earlier queen | `O(n²)` scan per spot | `O(n! × n²)` | `O(n²)` |
| **Three boolean arrays (main)** | `O(1)` | `O(n!)` | `O(n²)` |
| Bitmasks (3 integers), only when counting boards | `O(1)` bit operations | `O(n!)` | `O(n)` |

---

<details>
<summary><b>Extra questions and confusing things</b></summary>

**Why no `rowUsed` array?**
- We place exactly one queen per row and move down with `row + 1`.
- A row can never be reused, so there is nothing to remember.

**Why is there no `for` loop over rows?**
- `solve(row + 1)` moves to the next row.
- When a call returns, its own `row` has not changed, so we can undo and try the next column in the same row.

**Why `new String(board[i])`?**
- The same `board` keeps changing while we backtrack.
- A string is a fixed copy, so saved answers do not change later.
- We also make a new list for every saved board.

**What if no column is safe in a row?**
- The loop ends without any recursive call.
- That path is a dead end, the previous call gets control back, undoes its queen and tries its next column.

**Why not return after the first board?**
- The question asks for all boards, so we keep exploring after saving one.

</details>

<details>
<summary><b>Other approach: check every earlier queen (no boolean arrays)</b></summary>

Same recursion, only the safety check changes.

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        // all valid boards go here
        List<List<String>> ans = new ArrayList<>();

        // empty board, every cell is '.'
        char[][] board = new char[n][n];
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        solve(0, n, board, ans);
        return ans;
    }

    private void solve(int row, int n, char[][] board, List<List<String>> ans) {

        // all n queens are placed, save a copy of this board
        if (row == n) {
            List<String> currAns = new ArrayList<>();
            for (int i = 0; i < n; i++) {
                currAns.add(new String(board[i]));
            }
            ans.add(currAns);
            return;
        }

        // try every column in this row
        for (int col = 0; col < n; col++) {
            if (isSafe(row, col, n, board)) {
                board[row][col] = 'Q';
                solve(row + 1, n, board, ans);
                board[row][col] = '.';
            }
        }
    }

    // look at every queen placed in earlier rows
    private boolean isSafe(int row, int col, int n, char[][] board) {
        for (int r = 0; r < row; r++) {
            for (int c = 0; c < n; c++) {
                if (board[r][c] == 'Q') {
                    boolean sameColumn = (c == col);
                    boolean sameDiagonal = Math.abs(r - row) == Math.abs(c - col);
                    if (sameColumn || sameDiagonal) {
                        return false;
                    }
                }
            }
        }
        return true;
    }
}
```

- Easy to explain, so a fine first answer in an interview.
- Slower, because every check scans earlier rows.
- The boolean array version replaces that scan with 3 lookups.

</details>


---

<details>
<summary><b>Detailed explanation (full derivation, step by step)</b></summary>

## N-Queens (LeetCode 51) — Deriving the Approach

### 1. Understanding the problem

We are given an `n × n` chessboard and need to place `n` queens such that no two queens attack each other.

A queen can attack another queen if they share:

- The same row
- The same column
- The same diagonal (in any of the four diagonal directions)

We need to return **all valid board configurations**, not just the number of ways.

#### First observation: one queen per row

Since we need to place `n` queens on `n` rows, and no two queens can share a row, every row must contain exactly one queen.

This gives us a useful simplification:

**We can place queens one row at a time, moving from top to bottom.**

For example:
- First, decide where to place the queen in row `0`.
- Then decide where to place the queen in row `1`.
- Continue until all rows have a queen.

This means we don't need to track occupied rows. The current row is already known from our recursion.

---

### 2. How do we check whether a position is safe?

Suppose we are considering placing a queen at `(row, col)`.

We need to check whether it conflicts with any previously placed queen.

There are three possible conflicts:

1. Same column
2. Same diagonal in one direction
3. Same diagonal in the other direction

We don't need to check the same row because we place only one queen per row.

#### 2.1 Checking columns

We can maintain a boolean array:

`columnUsed[]`

- `columnUsed[col] = true` means a queen already occupies that column.
- `columnUsed[col] = false` means the column is available.

When placing a queen, mark its column as used.

When removing that queen during backtracking, mark the column as unused again.

This handles column conflicts.

But it does not handle diagonal conflicts.

---

### 3. Understanding diagonal conflicts

Initially, we can check every previously placed queen.

Suppose the existing queen is at `(r1, c1)` and the candidate queen is at `(r2, c2)`.

Two cells share a diagonal when:

`Math.abs(r1 - r2) == Math.abs(c1 - c2)`

Why?

Because diagonal movement changes the row and column by the same amount.

For example:
- Move down 2 rows.
- You must also move 2 columns left or right.

This comparison correctly identifies diagonal conflicts.

However, repeatedly comparing against every previously placed queen means checking multiple queens for every candidate position.

Can we identify a diagonal directly instead?

That leads to the key observation.

---

### 4. Deriving diagonal identifiers

Instead of checking every previous queen, let's find a value that uniquely identifies the diagonal a cell belongs to.

There are two diagonal directions to consider.

#### 4.1 Down-left diagonal (↙): `row + column`

Consider these cells on a 4 × 4 board:

| Position | Row | Column | Row + Column |
|---|---:|---:|---:|
| A | 0 | 3 | 3 |
| B | 1 | 2 | 3 |
| C | 2 | 1 | 3 |
| D | 3 | 0 | 3 |

All these cells have the same sum: `3`.

Why does this happen?

As we move one step down-left:
- Row increases by 1.
- Column decreases by 1.

The increase and decrease cancel each other out.

Therefore, `row + column` remains constant.

**Conclusion:** If two cells have the same `row + column`, they lie on the same down-left diagonal.

##### Why doesn't this accidentally identify unrelated cells?

For a fixed sum, if the row increases by 1, the column must decrease by 1 to keep the sum unchanged.

If the row increases by 2, the column must decrease by 2.

That is exactly how movement along this diagonal works.

So every cell with the same sum belongs to that same diagonal.

#### 4.2 Down-right diagonal (↘): `row - column`

Now consider these cells:

| Position | Row | Column | Row − Column |
|---|---:|---:|---:|
| A | 0 | 1 | -1 |
| B | 1 | 2 | -1 |
| C | 2 | 3 | -1 |

All these cells have the same difference: `-1`.

Why?

As we move one step down-right:
- Row increases by 1.
- Column also increases by 1.

Since both increase equally, their difference stays constant.

**Conclusion:** If two cells have the same `row - column`, they lie on the same down-right diagonal.

Again, this is not an accidental match. To keep the difference unchanged, any increase in the row must be matched by an equal increase in the column.

#### Important distinction

| Diagonal direction | Identifier |
|---|---|
| Down-left (↙) | `row + column` |
| Down-right (↘) | `row - column` |

We place queens row-wise, but we still need to check both diagonal directions. A newly placed queen can share either diagonal with a queen in an earlier row.

---

### 5. Turning diagonal identifiers into array indices

Now that we can identify a diagonal using a number, we can track whether that diagonal is occupied.

We can use two boolean arrays:

- `sumDiagonalUsed[]`
- `diffDiagonalUsed[]`

But first, we need to figure out their sizes and valid indices.

#### 5.1 Array for `row + column`

For an `n × n` board, row and column indices range from `0` to `n - 1`.

Smallest possible sum:

`0 + 0 = 0`

Largest possible sum:

`(n - 1) + (n - 1) = 2n - 2`

So the possible values are:

`0, 1, 2, ..., 2n - 2`

If the largest index is `6`, how many array slots do we need?

Seven, because array indices start at `0`.

Therefore:

**Array size = `2n - 1`**

```java
boolean[] sumDiagonalUsed = new boolean[2 * n - 1];
```

We can directly use:

```java
sumDiagonalUsed[row + col]
```

#### 5.2 Array for `row - column`

This one is slightly different because the result can be negative.

For a 4 × 4 board:

Smallest possible difference:

`0 - 3 = -3`

Largest possible difference:

`3 - 0 = 3`

So the possible values are:

`-3, -2, -1, 0, 1, 2, 3`

There are seven values, again giving us an array size of `2n - 1`.

But Java arrays cannot use negative indices.

For example:

```java
diagonalUsed[-3] // Invalid!
```

We need to shift the values so that the smallest value maps to index `0`.

For `n = 4`, the smallest value is `-3`.

What must we add to `-3` to make it `0`?

We add `3`.

And `3` is `n - 1`.

Therefore, our general transformation is:

`index = row - column + n - 1`

Check the mapping for `n = 4`:

| Original value | After adding 3 | Array index |
|---:|---:|---:|
| -3 | 0 | 0 |
| -2 | 1 | 1 |
| -1 | 2 | 2 |
| 0 | 3 | 3 |
| 1 | 4 | 4 |
| 2 | 5 | 5 |
| 3 | 6 | 6 |

Now every possible diagonal has a valid, non-negative array index.

```java
boolean[] diffDiagonalUsed = new boolean[2 * n - 1];
```

We can access it using:

```java
diffDiagonalUsed[row - col + n - 1]
```

---

### 6. The safety check we have derived

For a candidate position `(row, col)`, we now have three checks:

```java
columnUsed[col]
sumDiagonalUsed[row + col]
diffDiagonalUsed[row - col + n - 1]
```

If any of these is `true`, another queen already occupies that column or diagonal.

If all three are `false`, the position is safe.

#### Why three arrays?

| Array | What it remembers |
|---|---|
| `columnUsed[]` | Occupied columns |
| `sumDiagonalUsed[]` | Occupied down-left diagonals |
| `diffDiagonalUsed[]` | Occupied down-right diagonals |

We don't need a row array because we place exactly one queen per row.

---

### 7. What we have understood so far

The important part is not memorizing the three array expressions. It is remembering how we derived them:

1. One queen per row lets us process the board row by row.
2. A boolean array can track occupied columns.
3. Diagonal conflict initially looks like an absolute-difference comparison between two queens.
4. Looking at diagonal movement reveals that one coordinate expression stays constant.
5. Down-left movement keeps `row + column` constant.
6. Down-right movement keeps `row - column` constant.
7. These values identify diagonals, so we can track them with boolean arrays.
8. The difference can be negative, so we shift it by `n - 1`.
9. Both diagonal arrays need `2n - 1` slots.

**Interview lesson:** When a problem requires repeatedly checking whether two positions share a property, look for a mathematical identifier that represents that property. Here, the diagonal expressions let us replace repeated comparisons with direct array lookups.

---

### 8. Deriving the recursion structure

Now that we know how to check whether a position is safe, we need to figure out how to explore all possible board configurations.

#### 8.1 Which function controls the rows?

We have two functions:

- `solveNQueens(int n)` — the main function.
- `helper(...)` — the recursive function that places queens.

Initially, it might seem like the main function should have a loop over all rows and call the helper for each row.

But that isn't necessary.

**The helper itself controls the current row through recursion.**

The main function simply starts the process:

```java
helper(0, n, board, columnUsed, sumDiagonalUsed,
       diffDiagonalUsed, ans);
```

The helper receives `row` as an argument.

Conceptually:

```java
void helper(int row) {
    // Base case

    // Try every column in this row

    // If a position is safe:
        // Place queen
        // Call helper(row + 1)
        // Undo placement
}
```

#### 8.2 How does the row change?

The row changes through this recursive call:

```java
helper(row + 1);
```

For example:

- Start with `helper(0)`.
- Place a queen in row `0`.
- Call `helper(1)`.
- Place a queen in row `1`.
- Call `helper(2)`.
- Continue until `helper(n)`.

There is no need for `row++` or a separate loop over rows.

Each recursive call receives the next row as its argument.

**Important:** When a recursive call finishes, execution returns to the previous call. Its `row` value has not changed. This allows us to undo the previous placement and try another column in that same row.

#### 8.3 The base case

We process rows from `0` to `n - 1`.

What does reaching `row == n` mean?

It means we have successfully moved past the last row.

Since we only move to the next row after placing a safe queen, reaching `row == n` tells us:

**We have successfully placed all `n` queens, one in each row.**

This is a complete valid arrangement.

However, LeetCode 51 asks us to return all boards, not just count them.

Therefore, at the base case, we must:
1. Convert the current board into a list of strings.
2. Add that list to our answer.
3. Return.

```java
if (row == n) {
    List<String> currAns = new ArrayList<>();

    for (int i = 0; i < n; i++) {
        currAns.add(new String(board[i]));
    }

    ans.add(currAns);
    return;
}
```

#### 8.4 Why do we convert the board into strings?

Our working board is a character matrix:

```java
char[][] board;
```

But the required output is a list of strings for each board.

For example, a completed board could look like:

```text
. Q . .
. . . Q
Q . . .
. . Q .
```

We convert each row into a string:

```text
".Q.."
"...Q"
"Q..."
"..Q."
```

One board becomes a `List<String>`.

All valid boards are stored in:

```java
List<List<String>> ans;
```

#### 8.5 Why do we create a copy?

We keep modifying the same `char[][] board` while exploring different possibilities.

If we stored references to the mutable board itself, later backtracking changes could affect previously saved answers.

Instead, we create new strings from each row:

```java
currAns.add(new String(board[i]));
```

Strings are immutable, so these saved rows won't change when we modify the working board.

We also create a new `List<String>` for every completed solution.

---

### 9. The place → recurse → undo pattern

Now we need to decide what happens after finding a safe position.

Suppose we are considering `(row, col)`.

If all three safety checks pass, we can place a queen there.

#### Step 1: Place the queen

```java
board[row][col] = 'Q';
```

#### Step 2: Mark the tracking arrays

```java
columnUsed[col] = true;
sumDiagonalUsed[row + col] = true;
diffDiagonalUsed[row - col + n - 1] = true;
```

We mark all three because this queen now occupies that column and both diagonals.

#### Step 3: Move to the next row

```java
helper(row + 1, n, board, columnUsed,
       sumDiagonalUsed, diffDiagonalUsed, ans);
```

We now explore all possible placements in the next row.

#### Step 4: Undo the placement

Once the recursive call finishes, we return to the current row.

We must undo all the changes made for this queen:

```java
board[row][col] = '.';

columnUsed[col] = false;
sumDiagonalUsed[row + col] = false;
diffDiagonalUsed[row - col + n - 1] = false;
```

Why?

Because we want to try placing the queen in another column of the current row.

If we don't undo the previous placement, it will incorrectly affect the next possibility we explore.

#### The complete pattern

```java
// Place queen
board[row][col] = 'Q';

// Mark
columnUsed[col] = true;
sumDiagonalUsed[row + col] = true;
diffDiagonalUsed[row - col + n - 1] = true;

// Explore next row
helper(row + 1, n, board, columnUsed,
       sumDiagonalUsed, diffDiagonalUsed, ans);

// Undo
board[row][col] = '.';

columnUsed[col] = false;
sumDiagonalUsed[row + col] = false;
diffDiagonalUsed[row - col + n - 1] = false;
```

**Backtracking means making a choice, exploring what follows from that choice, and undoing it so we can explore other choices.**

---

### 10. Why do we try every column?

Inside the helper, we use:

```java
for (int col = 0; col < n; col++)
```

This tries every column in the current row.

For each column:
1. Check whether the position is safe.
2. If safe, place a queen.
3. Explore the next row recursively.
4. Undo the placement.
5. Continue to the next column.

We do not immediately return after finding one valid arrangement.

Why?

Because LeetCode 51 asks for **all valid arrangements**.

Returning after the first valid arrangement would miss other possible solutions.

Also, if no column is safe in a particular row, the loop finishes without making a recursive call. That means this particular path cannot produce a solution.

The previous recursive call then gets control back, undoes its placement, and tries another possibility.

---

### 11. Putting the complete helper structure together

At this point, we have derived the entire recursive structure:

```java
private void helper(int row, ...) {

    // 1. Base case
    if (row == n) {
        // Convert board to strings
        // Save the solution
        return;
    }

    // 2. Try every column in the current row
    for (int col = 0; col < n; col++) {

        // 3. Check all three safety conditions
        if (positionIsSafe) {

            // 4. Place queen
            // 5. Mark column and diagonals

            // 6. Process next row
            helper(row + 1, ...);

            // 7. Undo placement and markings
        }
    }
}
```

Notice that the loop is over columns, not rows.

The recursive call is responsible for moving to the next row.

---

### 12. Complete Java implementation

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {

        // Create list to store all valid arrangements
        List<List<String>> ans = new ArrayList<>();

        // Create board
        char[][] board = new char[n][n];

        // Initialize every cell as empty
        for (int i = 0; i < n; i++) {
            Arrays.fill(board[i], '.');
        }

        // Tracking arrays
        boolean[] columnUsed = new boolean[n];
        boolean[] sumDiagonalUsed = new boolean[2 * n - 1];
        boolean[] diffDiagonalUsed = new boolean[2 * n - 1];

        // Start placing queens from row 0
        helper(0, n, board, columnUsed,
               sumDiagonalUsed, diffDiagonalUsed, ans);

        return ans;
    }

    private void helper(
        int row,
        int n,
        char[][] board,
        boolean[] columnUsed,
        boolean[] sumDiagonalUsed,
        boolean[] diffDiagonalUsed,
        List<List<String>> ans
    ) {

        // Base case: all n queens have been placed
        if (row == n) {

            List<String> currAns = new ArrayList<>();

            for (int i = 0; i < n; i++) {
                currAns.add(new String(board[i]));
            }

            ans.add(currAns);
            return;
        }

        // Try every column in the current row
        for (int col = 0; col < n; col++) {

            // Check column and both diagonals
            if (!columnUsed[col]
                && !sumDiagonalUsed[row + col]
                && !diffDiagonalUsed[row - col + n - 1]) {

                // Place queen
                board[row][col] = 'Q';

                // Mark column and diagonals
                columnUsed[col] = true;
                sumDiagonalUsed[row + col] = true;
                diffDiagonalUsed[row - col + n - 1] = true;

                // Move to the next row
                helper(row + 1, n, board, columnUsed,
                       sumDiagonalUsed, diffDiagonalUsed, ans);

                // Undo placement (backtracking)
                board[row][col] = '.';

                columnUsed[col] = false;
                sumDiagonalUsed[row + col] = false;
                diffDiagonalUsed[row - col + n - 1] = false;
            }
        }
    }
}
```

---

### 13. Complexity analysis

Let `n` be the board size and `S` be the number of valid solutions.

#### Time complexity

The search explores different column choices across the rows.

Since each row gets one queen and columns cannot repeat, the number of possible column arrangements is bounded by `n!`.

Each safety check takes `O(1)` because we use boolean arrays.

The search is therefore bounded by approximately:

`O(n!)`

Additionally, whenever we find a valid solution, we copy the board into strings. This takes `O(n²)` per solution.

Including the output construction:

`O(n! + S × n²)` as a useful upper-bound description.

#### Auxiliary space complexity

| Structure | Space |
|---|---:|
| Character board | `O(n²)` |
| Column tracking array | `O(n)` |
| Two diagonal arrays | `O(n)` |
| Recursion stack | `O(n)` |

Total auxiliary space:

`O(n²)`

This excludes the answer list itself.

#### Output space

Each solution contains `n` strings, each of length `n`.

Therefore, for `S` valid solutions:

`O(S × n²)`

---

### 14. Final thought process to remember

When approaching N-Queens, the reasoning flows like this:

1. We need one queen in each row, so process rows one at a time.
2. For each row, try every possible column.
3. We need to check whether the candidate shares a column or diagonal with an existing queen.
4. Track columns using a boolean array.
5. Derive diagonal identifiers:
   - `row + col` for one diagonal.
   - `row - col` for the other.
6. Shift the difference by `n - 1` so it can be used as a Java array index.
7. If all three tracking positions are free, place the queen.
8. Recursively process the next row.
9. Undo the placement and tracking changes when the recursive call returns.
10. When `row == n`, we have a complete valid arrangement. Convert it into strings and save it.
11. Continue exploring so we collect every valid arrangement.

#### Important interview lessons

- **Use the problem's constraints to simplify the algorithm:** One queen per row means no row-tracking array is needed.
- **Look for mathematical identifiers:** `row + col` and `row - col` let us identify diagonals directly.
- **Use recursion to represent progress:** Passing `row + 1` moves us forward without needing a separate row loop.
- **Understand why backtracking is necessary:** Undoing choices allows us to explore alternative arrangements.
- **Understand the required output:** Since the problem asks for all boards, the base case saves a board rather than returning a count.

The goal is not to memorize the code. It is to be able to derive each part from the problem's requirements.

</details>
