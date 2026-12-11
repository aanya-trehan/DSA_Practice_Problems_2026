# Sudoku Solver

**Pattern:** Backtracking (place, recurse, undo), return `true` when one answer is found

> [!TIP]
> Go cell by cell and try digits 1 to 9. Three boolean arrays (row, column, box) turn "is this digit already used?" into one O(1) lookup. Return `true` as soon as the board is full.

---

## The Question

Fill the empty cells (`'.'`) of a partially filled `9 × 9` Sudoku board, in place.

- Every row must have the digits `1` to `9` once.
- Every column must have the digits `1` to `9` once.
- Every `3 × 3` box must have the digits `1` to `9` once.
- The input has exactly one solution.

## Example

```text
Input board:            Output (board after solveSudoku):

5 3 . | . 7 . | . . .   5 3 4 | 6 7 8 | 9 1 2
6 . . | 1 9 5 | . . .   6 7 2 | 1 9 5 | 3 4 8
. 9 8 | . . . | . 6 .   1 9 8 | 3 4 2 | 5 6 7
------+-------+------   ------+-------+------
8 . . | . 6 . | . . 3   8 5 9 | 7 6 1 | 4 2 3
4 . . | 8 . 3 | . . 1   4 2 6 | 8 5 3 | 7 9 1
7 . . | . 2 . | . . 6   7 1 3 | 9 2 4 | 8 5 6
------+-------+------   ------+-------+------
. 6 . | . . . | 2 8 .   9 6 1 | 5 3 7 | 2 8 4
. . . | 4 1 9 | . . 5   2 8 7 | 4 1 9 | 6 3 5
. . . | . 8 . | . 7 9   3 4 5 | 2 8 6 | 1 7 9
```

---

<details>
<summary><b>How to think about it</b></summary>

1. **Go cell by cell**
   - There are 81 cells, so use one index from `0` to `80`.
   - `row = index / 9` and `col = index % 9`.
   - Moving on is just `solve(index + 1)`.

2. **If the cell is already filled, skip it**
   - Do not touch it, call `solve(index + 1)`.

3. **If the cell is empty, try digits 1 to 9**
   - A digit is allowed only if it is not already in the row, the column or the 3 × 3 box.

4. **Brute check is slow**
   - Scan 9 cells of the row, 9 of the column and 9 of the box for every digit.
   - We keep asking "is 5 in row 4?" again and again.

5. **Remember the answer instead**
   - `rowUsed[row][digit]`
   - `colUsed[col][digit]`
   - `boxUsed[box][digit]`
   - Size is `[9][10]`: 9 rows (or columns, or boxes) and digits 1 to 9, so index 0 is unused.

6. **Box number from row and col**
   - `box = (row / 3) * 3 + (col / 3)`
   - `row / 3` says which band of boxes, times 3 skips the boxes above, `col / 3` says which box in the band.
   - Example: cell `(4, 7)` is `1 * 3 + 2 = 5`.

7. **Fill the arrays from the starting board first**
   - The given digits count as used.
   - `num = board[row][col] - '0'` turns the character `'5'` into the number `5`.

8. **Place, recurse, undo**
   - Place the digit on the board and mark the three arrays.
   - Call `solve(index + 1)`.
   - If it returns `false`, undo the board and the three arrays, then try the next digit.

9. **Return a boolean, not a list**
   - We need only one answer, so `true` means "solved" and it travels up the calls.
   - If all 9 digits fail, return `false` so the previous cell tries its next digit.
   - Base case: `index == 81` means every cell is filled, so return `true`.

10. **Walk through one cell**
    - See the dry run image below.

![box index](images/sudoku_box_index.png)

![dry run on one cell](images/sudoku_dry_run.png)

</details>

---

## Approach 1: Brute (scan the row, column and box every time)

**Main function `solveSudoku`**

1. Call `solve(board, 0)`.

**Helper `solve(board, index)`**

1. If `index == 81`, return `true`.
2. Get `row = index / 9` and `col = index % 9`.
3. If the cell is already filled, return `solve(board, index + 1)`.
4. Loop `digit` from `'1'` to `'9'`.
   - If `isValid(board, row, col, digit)`:
     - Place the digit.
     - If `solve(board, index + 1)` returns `true`, return `true`.
     - Undo the board.
5. No digit worked, return `false`.

**Helper `isValid`**

1. Scan the 9 cells of the row.
2. Scan the 9 cells of the column.
3. Scan the 3 × 3 box, starting at `startRow = (row / 3) * 3` and `startCol = (col / 3) * 3`.
4. If the digit shows up anywhere, return `false`, else `true`.

### Code (brute)

```java
class Solution {

    public void solveSudoku(char[][] board) {
        solve(board, 0);
    }

    private boolean solve(char[][] board, int index) {

        // all 81 cells are filled, so the board is solved
        if (index == 81) {
            return true;
        }

        // turn the single index into row and column
        int row = index / 9;
        int col = index % 9;

        // already filled, move to the next cell
        if (board[row][col] != '.') {
            return solve(board, index + 1);
        }

        // try every digit from '1' to '9'
        for (char digit = '1'; digit <= '9'; digit++) {

            if (isValid(board, row, col, digit)) {

                // place the digit
                board[row][col] = digit;

                // if the rest of the board can be filled, we are done
                if (solve(board, index + 1)) {
                    return true;
                }

                // dead end, undo
                board[row][col] = '.';
            }
        }

        // no digit works here, go back to the previous cell
        return false;
    }

    private boolean isValid(char[][] board, int row, int col, char digit) {

        // same digit in this row?
        for (int c = 0; c < 9; c++) {
            if (board[row][c] == digit) {
                return false;
            }
        }

        // same digit in this column?
        for (int r = 0; r < 9; r++) {
            if (board[r][col] == digit) {
                return false;
            }
        }

        // top-left corner of the 3 x 3 box
        int startRow = (row / 3) * 3;
        int startCol = (col / 3) * 3;

        // same digit in this box?
        for (int r = startRow; r < startRow + 3; r++) {
            for (int c = startCol; c < startCol + 3; c++) {
                if (board[r][c] == digit) {
                    return false;
                }
            }
        }

        return true;
    }
}
```

### Time and Space (brute)

Let `N = 9` be the side of the board, so there are `N²` cells.

- **Time: `O(9^(N²) × N)` worst case**
  - Each empty cell tries up to 9 digits, and there are at most `N²` cells.
  - Each `isValid` reads about `3 × N` cells.
- **Auxiliary Space: `O(N²)`**
  - Only the recursion stack, at most 81 calls deep.
- **Output Space: `O(1)`**
  - The board is changed in place.

**What is slow here:** the same questions ("is 5 in row 4?") are asked again and again. We can store the answers once.

---

## Approach 2: Optimal (three boolean arrays)

**What changes from the brute version**

- `isValid` is gone. Three arrays `rowUsed`, `colUsed`, `boxUsed` answer "is this digit used?" in `O(1)`.
- We fill the arrays from the starting board before recursing.
- Placing marks the three arrays, and undoing unmarks them.

**Main function `solveSudoku`**

1. Create `rowUsed`, `colUsed`, `boxUsed`, each `boolean[9][10]`.
2. Go through the board. For every filled cell:
   - `num = board[row][col] - '0'`
   - `boxIndex = (row / 3) * 3 + (col / 3)`
   - Mark the three arrays as `true`.
3. Call `solve(board, 0)`.

**Helper `solve(board, index)`**

1. If `index == 81`, return `true`.
2. Get `row = index / 9` and `col = index % 9`.
3. If the cell is already filled, return `solve(board, index + 1)`.
4. Get `boxIndex`.
5. Loop `num` from `1` to `9`.
   - If the digit is free in the row, column and box:
     - Place it and mark the three arrays.
     - If `solve(board, index + 1)` returns `true`, return `true`.
     - Undo the board and the three arrays.
6. No digit worked, return `false`.

### Code (optimal)

```java
class Solution {

    // rowUsed[r][d] is true if digit d is already in row r (same for columns and boxes)
    boolean[][] rowUsed = new boolean[9][10];
    boolean[][] colUsed = new boolean[9][10];
    boolean[][] boxUsed = new boolean[9][10];

    public void solveSudoku(char[][] board) {

        // the starting digits are already used, so mark them first
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {
                if (board[row][col] != '.') {
                    int num = board[row][col] - '0';
                    int boxIndex = (row / 3) * 3 + (col / 3);

                    rowUsed[row][num] = true;
                    colUsed[col][num] = true;
                    boxUsed[boxIndex][num] = true;
                }
            }
        }

        // start from the first cell
        solve(board, 0);
    }

    private boolean solve(char[][] board, int index) {

        // all 81 cells are filled, so the board is solved
        if (index == 81) {
            return true;
        }

        // turn the single index into row and column
        int row = index / 9;
        int col = index % 9;

        // already filled, move to the next cell
        if (board[row][col] != '.') {
            return solve(board, index + 1);
        }

        // which of the 9 boxes this cell is in
        int boxIndex = (row / 3) * 3 + (col / 3);

        // try every digit from 1 to 9
        for (int num = 1; num <= 9; num++) {

            // allowed only if not used in the row, column or box
            if (!rowUsed[row][num]
                    && !colUsed[col][num]
                    && !boxUsed[boxIndex][num]) {

                // place the digit and mark it as used
                board[row][col] = (char) (num + '0');
                rowUsed[row][num] = true;
                colUsed[col][num] = true;
                boxUsed[boxIndex][num] = true;

                // if the rest of the board can be filled, we are done
                if (solve(board, index + 1)) {
                    return true;
                }

                // dead end, undo so the next digit starts clean
                board[row][col] = '.';
                rowUsed[row][num] = false;
                colUsed[col][num] = false;
                boxUsed[boxIndex][num] = false;
            }
        }

        // no digit works here, go back to the previous cell
        return false;
    }
}
```

### Time and Space (optimal)

Let `N = 9` be the side of the board, so there are `N²` cells.

- **Time: `O(9^(N²))` worst case (loose upper bound)**
  - Each empty cell tries up to 9 digits, and there are at most `N²` cells.
  - This bound is very loose, because most digits are rejected early.
  - Each safety check is `O(1)` with the arrays (the brute version scans `O(N)` cells).
  - Filling the arrays from the starting board costs `O(N²)`.
- **Auxiliary Space: `O(N²)`**
  - The three arrays are `3 × N × (N + 1)`, so `O(N²)`.
  - The recursion goes at most `N²` cells deep (81 here).
- **Output Space: `O(1)`**
  - The board is changed in place.

| Approach | Safety check | Time | Auxiliary Space |
|---|---|---|---|
| Brute: scan row, column and box | `O(N)` per digit | `O(9^(N²) × N)` | `O(N²)` stack only |
| **Three boolean arrays (main)** | `O(1)` | `O(9^(N²))` | `O(N²)` |
| Smarter: pick the empty cell with the fewest options first | still backtracking | far fewer tries in practice | `O(N²)` |

---

<details>
<summary><b>Extra questions and confusing things</b></summary>

**Why does `solve` return a boolean here but N-Queens did not?**
- N-Queens wanted all boards, so we kept exploring after saving one.
- Sudoku wants one board, so the first `true` stops everything.

**Why `[9][10]` and not `[9][9]`?**
- Digits are `1` to `9`, and we use the digit as the index.
- Index `0` is never used, which keeps the code simple.

**Why subtract `'0'`?**
- The board holds characters, and `'5' - '0'` gives the number `5`.
- `(char) (num + '0')` goes back the other way.

**Why mark the starting digits first?**
- Without it, the arrays say nothing is used and we could place a 5 in a row that already has a 5.

**Why undo the arrays and not just the board?**
- Otherwise the arrays would still remember the digit we removed, and we could never try it again in another cell of that row, column or box.

**Is `(row / 3) * 3` the starting row or a box count?**
- It is the same number with two meanings.
- For rows it is the starting row of the box (`startRow`).
- In the box formula it counts the boxes in the bands above (3 boxes per band).

</details>

<details>
<summary><b>Detailed explanation</b></summary>

## Sudoku Solver — LeetCode 37

### 1. Problem Understanding

We are given a partially filled 9 × 9 Sudoku board. Empty cells are represented by `'.'`.

We need to fill the empty cells such that:

1. Every row contains digits 1–9 without repetition.
2. Every column contains digits 1–9 without repetition.
3. Every 3 × 3 box contains digits 1–9 without repetition.

We modify the given board directly.

This is a **Backtracking** problem.

---

### 2. First Understand the Backtracking Approach

We traverse the board row by row, from left to right.

For every cell:

- If it already contains a number, skip it.
- If it is empty, try digits 1–9.
- Check whether the digit is valid in its row, column and 3 × 3 box.
- If valid, place it and move to the next cell.
- If a later cell cannot be filled, undo the previous placement and try another digit.

The general backtracking structure is:

**Choose → Explore → Undo if unsuccessful.**

### 3. Optimisation: Why Do We Need Tracking Arrays?

#### The straightforward approach

Whenever we try placing a digit, we could:

- Scan all 9 cells in the current row.
- Scan all 9 cells in the current column.
- Scan all 9 cells in the current 3 × 3 box.

This works, but notice what we're doing.

Every time we try a new digit, we repeatedly scan the same rows, columns and boxes.

For example, we might repeatedly ask:

"Does row 4 already contain digit 5?"

Instead of scanning row 4 every time, we can **store which digits are already present in each row, column and box**.

This avoids repeatedly searching the board.

#### The optimised approach

We maintain three boolean tracking arrays:

```java
boolean[][] rowUsed = new boolean[9][10];
boolean[][] colUsed = new boolean[9][10];
boolean[][] boxUsed = new boolean[9][10];
```

Each array stores whether a particular digit is already used in a particular row, column or box.

#### Why `[9][10]`?

Consider:

```java
rowUsed[4][5]
```

- First index `4` identifies row 4.
- Second index `5` identifies digit 5.

So `rowUsed[4][5] = true` means digit 5 is already present in row 4.

Similarly:

```java
colUsed[2][5] = true;
```

Means digit 5 is already present in column 2.

And:

```java
boxUsed[3][5] = true;
```

Means digit 5 is already present in box 3.

We use 9 for the first dimension because there are 9 rows, columns and boxes.

We use 10 for the second dimension because digits range from 1 to 9. Index 0 is unused.

#### Checking whether a digit can be placed

Instead of scanning 9 cells repeatedly, we can directly check:

```java
if (!rowUsed[row][num] &&
    !colUsed[col][num] &&
    !boxUsed[boxIndex][num]) {
    // Safe to place
}
```

Each lookup takes O(1) time.

**Important optimisation principle:**

When a problem repeatedly asks whether some information already exists, consider storing that information in a lookup structure rather than searching for it repeatedly.

---

### 4. Deriving the 3 × 3 Box Coordinates

This is an important derivation. Understand the reasoning so you can recreate it instead of memorising the formula.

#### A. How are the rows grouped?

The 9 rows are divided into groups of 3:

| Group | Rows | Starting row |
|---|---|---|
| 0 | 0, 1, 2 | 0 |
| 1 | 3, 4, 5 | 3 |
| 2 | 6, 7, 8 | 6 |

Suppose our current cell is at row 4.

It belongs to the group containing rows 3, 4 and 5.

Therefore, the starting row of its group is 3.

#### B. How do we calculate this using Java?

We use:

```java
row / 3
```

This is integer division.

Integer division discards the decimal part.

For example:

- 0 / 3 = 0
- 1 / 3 = 0
- 2 / 3 = 0
- 3 / 3 = 1
- 4 / 3 = 1
- 5 / 3 = 1
- 6 / 3 = 2
- 7 / 3 = 2
- 8 / 3 = 2

**What does `row / 3` tell us?**

It tells us which group of 3 rows the current row belongs to.

It gives the group number, NOT the starting row.

#### C. How do we get the starting row?

Each group contains 3 rows.

- Group 0 starts at row 0.
- Group 1 starts at row 3.
- Group 2 starts at row 6.

Therefore:

Starting row = Group number × Group size

Since `row / 3` gives us the group number:

```java
int startRow = (row / 3) * 3;
```

Example: current row = 4.

```java
(4 / 3) * 3
= 1 * 3
= 3
```

So the starting row is 3.

#### D. The same logic applies to columns

Columns are also grouped into sets of 3:

| Group | Columns | Starting column |
|---|---|---|
| 0 | 0, 1, 2 | 0 |
| 1 | 3, 4, 5 | 3 |
| 2 | 6, 7, 8 | 6 |

Therefore:

```java
int startCol = (col / 3) * 3;
```

For a cell at `(4, 7)`:

```java
startRow = (4 / 3) * 3; // 3
startCol = (7 / 3) * 3; // 6
```

The top-left coordinate of its 3 × 3 box is `(3, 6)`.

#### General formula

For groups of size K:

```java
int groupStart = (index / K) * K;
```

Reasoning:

1. `index / K` gives the group number.
2. Multiplying by K gives the starting index of that group.

---

### 5. Deriving the Unique Box Index

Finding the starting row and column is one thing. But our `boxUsed` array needs a unique box number from 0 to 8.

We need to calculate which of the 9 boxes contains the current cell.

#### A. Number the boxes

The boxes are numbered row by row:

```text
+-------+-------+-------+
|   0   |   1   |   2   |
+-------+-------+-------+
|   3   |   4   |   5   |
+-------+-------+-------+
|   6   |   7   |   8   |
+-------+-------+-------+
```

Notice:

- First horizontal band contains boxes 0, 1, 2.
- Second horizontal band contains boxes 3, 4, 5.
- Third horizontal band contains boxes 6, 7, 8.

#### B. Understand the two positions we need

To find a box number, we need:

1. Which horizontal band of boxes are we in?
2. Which position within that band are we in?

Let's use cell `(4, 7)`.

**First: Find the horizontal band.**

Row 4 belongs to rows 3–5.

```java
row / 3
```

Gives:

```text
4 / 3 = 1
```

So we're in horizontal band 1 (zero-indexed).

Each horizontal band contains 3 boxes.

Before horizontal band 1, there is one complete band containing 3 boxes.

Therefore:

```java
(row / 3) * 3
```

Gives:

```text
1 * 3 = 3
```

This gives us the starting box number for that horizontal band.

Notice the distinction:

- `(row / 3) * 3` gives the starting ROW coordinate when used for row coordinates.
- In the box-number calculation, it gives the number of boxes in all the preceding horizontal bands.

The same arithmetic has two interpretations because both the number of rows and the number of boxes per horizontal band are 3.

**Second: Find the position within that horizontal band.**

Column 7 belongs to columns 6–8.

```java
col / 3
```

Gives:

```text
7 / 3 = 2
```

This means we're in the third box within that horizontal band (zero-indexed position 2).

**Third: Add the two values.**

```text
Boxes before this band = 3
Position within this band = 2

Box index = 3 + 2 = 5
```

So cell `(4, 7)` belongs to box 5.

#### C. Final formula

```java
int boxIndex = (row / 3) * 3 + (col / 3);
```

For `(4, 7)`:

```java
int boxIndex = (4 / 3) * 3 + (7 / 3);

// 1 * 3 + 2
// 3 + 2
// 5
```

#### Another example: cell `(4, 2)`

```java
boxIndex = (4 / 3) * 3 + (2 / 3);

// 1 * 3 + 0
// 3
```

It belongs to box 3.

**Remember the difference:**

| What we want | Formula |
|---|---|
| Starting row of the box | `(row / 3) * 3` |
| Starting column of the box | `(col / 3) * 3` |
| Unique box number | `(row / 3) * 3 + (col / 3)` |

---

### 6. Initialising the Tracking Arrays

The original Sudoku board already contains numbers.

If we start with all tracking values set to false, the algorithm will incorrectly think that none of the digits are already used.

So we must scan the initial board and populate the tracking arrays before backtracking begins.

```java
for (int row = 0; row < 9; row++) {
    for (int col = 0; col < 9; col++) {

        if (board[row][col] != '.') {

            int num = board[row][col] - '0';

            int boxIndex = (row / 3) * 3 + (col / 3);

            rowUsed[row][num] = true;
            colUsed[col][num] = true;
            boxUsed[boxIndex][num] = true;
        }
    }
}
```

#### Why subtract `'0'`?

The board stores characters, for example `'5'`.

But our tracking arrays need an integer index, `5`.

```java
int num = board[row][col] - '0';
```

This converts the digit character into its integer value.

#### Example

Suppose digit 5 is already present at `(4, 2)`.

We calculate:

```java
int num = 5;
int boxIndex = (4 / 3) * 3 + (2 / 3); // 3
```

Then mark:

```java
rowUsed[4][5] = true;
colUsed[2][5] = true;
boxUsed[3][5] = true;
```

This records that digit 5 is already used in row 4, column 2 and box 3.

---

### 7. Recursion: How Do We Traverse the Board?

We can represent all 81 cells using a single linear index from 0 to 80.

This makes moving to the next cell easy:

```java
solve(board, index + 1);
```

But our board uses two coordinates: row and column.

We can convert the linear index into those coordinates.

```java
int row = index / 9;
int col = index % 9;
```

#### Why does this work?

There are 9 columns per row.

**Finding the row:**

Integer division by 9 tells us how many complete rows have passed.

For example:

```text
index 0  -> row 0
index 8  -> row 0
index 9  -> row 1
index 18 -> row 2
```

**Finding the column:**

The remainder after dividing by 9 tells us the position within that row.

```text
index 0  -> col 0
index 8  -> col 8
index 9  -> col 0
index 10 -> col 1
```

Therefore:

```java
int row = index / 9;
int col = index % 9;
```

#### Base case

There are 81 cells, with indices 0–80.

Once `index == 81`, we have successfully processed every cell.

```java
if (index == 81) {
    return true;
}
```

This means a complete valid Sudoku board has been found.

#### Skip pre-filled cells

If the current cell already contains a number, we don't modify it.

We simply move forward:

```java
if (board[row][col] != '.') {
    return solve(board, index + 1);
}
```

---

### 8. Trying Digits and Checking Validity

If the current cell is empty, we try all digits from 1 to 9.

First calculate its box index:

```java
int boxIndex = (row / 3) * 3 + (col / 3);
```

Then check whether the digit is already used:

```java
for (int num = 1; num <= 9; num++) {

    if (!rowUsed[row][num] &&
        !colUsed[col][num] &&
        !boxUsed[boxIndex][num]) {

        // Safe to place num
    }
}
```

All three conditions must be true for the placement to be valid.

The `!` means the digit must NOT already be present in that row, column or box.

---

### 9. Backtracking: Place, Recurse, Undo

Once a digit is valid, we place it on the board and update all three tracking arrays.

```java
board[row][col] = (char) (num + '0');

rowUsed[row][num] = true;
colUsed[col][num] = true;
boxUsed[boxIndex][num] = true;
```

Then we move to the next cell:

```java
if (solve(board, index + 1)) {
    return true;
}
```

If the recursive call returns true, the entire Sudoku has been solved. We immediately propagate true.

But if it returns false, that means this choice eventually led to a dead end.

We must undo our changes:

```java
board[row][col] = '.';

rowUsed[row][num] = false;
colUsed[col][num] = false;
boxUsed[boxIndex][num] = false;
```

Then the loop tries the next digit.

#### Why is undoing necessary?

Suppose we place 5 in a cell, and a later cell cannot be filled.

We need to remove that 5 and try another candidate.

If we don't undo the tracking arrays, they will incorrectly remember that 5 is still being used by the previous choice.

This is the essence of backtracking:

**Make a choice → Explore → Undo if unsuccessful → Try another choice.**

---

### 10. Why Does Sudoku Return Boolean?

This is different from N-Queens.

In N-Queens, we needed to collect all possible arrangements, so we counted or stored every solution.

In Sudoku Solver, we only need to find one valid completed board.

Therefore, our recursive function returns a boolean:

- `true`: a solution has been found.
- `false`: this path did not work.

When a recursive call returns true, we stop exploring other possibilities.

This is why we write:

```java
if (solve(board, index + 1)) {
    return true;
}
```

If all digits fail, we return false:

```java
return false;
```

---

### 11. Complete Java Solution

```java
class Solution {

    boolean[][] rowUsed = new boolean[9][10];
    boolean[][] colUsed = new boolean[9][10];
    boolean[][] boxUsed = new boolean[9][10];

    public void solveSudoku(char[][] board) {

        // Initialise tracking arrays using existing numbers
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {

                if (board[row][col] != '.') {

                    int num = board[row][col] - '0';

                    int boxIndex = (row / 3) * 3 + (col / 3);

                    rowUsed[row][num] = true;
                    colUsed[col][num] = true;
                    boxUsed[boxIndex][num] = true;
                }
            }
        }

        // Start backtracking from the first cell
        solve(board, 0);
    }

    private boolean solve(char[][] board, int index) {

        // All 81 cells have been processed
        if (index == 81) {
            return true;
        }

        // Convert linear index into row and column
        int row = index / 9;
        int col = index % 9;

        // Skip cells that are already filled
        if (board[row][col] != '.') {
            return solve(board, index + 1);
        }

        // Find the box containing this cell
        int boxIndex = (row / 3) * 3 + (col / 3);

        // Try digits 1 to 9
        for (int num = 1; num <= 9; num++) {

            // Check whether the digit is safe
            if (!rowUsed[row][num] &&
                !colUsed[col][num] &&
                !boxUsed[boxIndex][num]) {

                // Place the digit
                board[row][col] = (char) (num + '0');

                // Mark digit as used
                rowUsed[row][num] = true;
                colUsed[col][num] = true;
                boxUsed[boxIndex][num] = true;

                // Explore the next cell
                if (solve(board, index + 1)) {
                    return true;
                }

                // Backtrack: undo placement
                board[row][col] = '.';

                rowUsed[row][num] = false;
                colUsed[col][num] = false;
                boxUsed[boxIndex][num] = false;
            }
        }

        // No digit worked for this cell
        return false;
    }
}
```

---

### 12. Complexity Analysis

Let N = 9 (the board dimension).

| Operation | Complexity |
|---|---|
| Initialising tracking arrays from board | O(N²) |
| Checking whether a digit is valid | O(1) |
| Trying digits for an empty cell | At most 9 candidates |
| Backtracking worst-case search | O(9^(N²)) as a loose upper bound |
| Tracking array space | O(N²) |
| Recursion stack | O(N²) |

The backtracking worst-case bound is extremely loose. The tracking arrays significantly reduce repeated checking, but they do not eliminate the exponential nature of the search.

---

### 13. Interview Thought Process: How to Derive the Optimal Approach

This is the most important section to revise.

When you encounter a similar backtracking problem, think through these steps:

**Step 1: Identify the choices.**

For every empty cell, we can try digits 1–9.

**Step 2: Identify the constraints.**

A digit cannot already exist in the current row, column or box.

**Step 3: Start with the straightforward approach.**

We could scan the row, column and box every time we try a digit.

**Step 4: Identify repeated work.**

We repeatedly search for the same information: whether a particular digit is already used in a particular row, column or box.

**Step 5: Optimise using stored information.**

Maintain boolean tracking arrays to remember which digits are already used.

This changes repeated scanning into O(1) lookups.

**Step 6: Remember to initialise.**

Populate the tracking arrays using the original board before starting recursion.

**Step 7: Backtrack correctly.**

Whenever we place a digit:
- Update the board.
- Mark all three tracking arrays.
- Recurse.
- If unsuccessful, undo all four changes.

**Step 8: Stop when one solution is found.**

Return true and propagate it up the recursive calls.

---

### 14. Key Takeaways

1. Backtracking explores choices and undoes unsuccessful ones.
2. Repeatedly scanning the same information is an opportunity for optimisation.
3. Boolean tracking arrays allow O(1) membership checks.
4. Integer division helps identify which fixed-size group an index belongs to.
5. The box index formula converts a 2D cell coordinate into a unique box identifier.
6. Always initialise tracking structures using the existing input.
7. Every backtracking choice must have a corresponding undo operation.
8. Return true immediately when the required solution is found.

**The most reusable interview lesson:**

When a backtracking problem repeatedly checks constraints, ask yourself:

"Can I maintain the information needed to check these constraints, instead of searching for it again every time?"

That is how we derived the optimisation in Sudoku Solver.

</details>
