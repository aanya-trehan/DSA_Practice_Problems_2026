# Palindrome Partitioning

**Pattern:** Backtracking (try every cut, keep only palindromes)

> [!TIP]
> At each `start`, try every `end`. If `s[start..end]` is a palindrome, take it, recurse from `end + 1`, then undo. When `start` reaches the end of the string, save the list.

---

## The Question

Given a string `s`, split it into pieces so that **every piece is a palindrome**. Return all possible splits.

## Example

```text
Input:  s = "aab"
Output: [["a","a","b"], ["aa","b"]]

Input:  s = "a"
Output: [["a"]]
```

---

<details>
<summary><b>How to think about it</b></summary>

1. **Cut the string from left to right**
   - `start` is where the next piece begins.
   - Pieces are taken one after another, so the order is already fixed.

2. **Try every end for the piece**
   - Loop `end` from `start` to the last index.
   - The piece is `s.substring(start, end + 1)`.

3. **Keep the piece only if it is a palindrome**
   - If it is not, no answer can use it, so skip it.

4. **Take it, go on, undo**
   - Add the piece to `current`.
   - Call `helper(end + 1)` for the rest of the string.
   - Remove the piece, so the next `end` starts clean.

5. **Base case: `start == s.length()`**
   - The whole string is used and every piece is a palindrome.
   - Save a copy: `new ArrayList<>(current)`.

6. **Palindrome check with two pointers**
   - One pointer at the front, one at the back.
   - If the letters differ, return `false`, else move both inward.

7. **How many answers at most?**
   - Between every 2 letters there is a gap, and each gap is either cut or not cut.
   - `n` letters have `n - 1` gaps, so at most `2^(n - 1)` splits.
   - The worst case is a string like `"aaaa"`, where every piece is a palindrome.

8. **Walk through `"aab"`**
   - See the tree image below.

![recursion tree for aab](images/palindrome_partitioning_tree.png)

</details>

---

## Approach

**Main function `partition`**

1. Create the answer list `ans`.
2. Call `helper(0, s, new ArrayList<>(), ans)`.
3. Return `ans`.

**Helper `helper(start, s, current, ans)`**

1. If `start == s.length()`, add a copy of `current` to `ans` and return.
2. Loop `end` from `start` to `s.length() - 1`.
3. Take `part = s.substring(start, end + 1)`.
4. If `part` is a palindrome:
   - Add it to `current`.
   - Call `helper(end + 1, ...)`.
   - Remove the last piece from `current` (undo).

**Helper `palindrome(s)`**

1. Put one pointer at each end.
2. If the letters differ, return `false`.
3. Move both inward. If they cross, return `true`.

---

## Code

```java
class Solution {

    public List<List<String>> partition(String s) {
        // all valid splits go here
        List<List<String>> ans = new ArrayList<>();

        // start cutting from index 0
        helper(0, s, new ArrayList<>(), ans);

        return ans;
    }

    private void helper(int start, String s, List<String> current, List<List<String>> ans) {

        // the whole string is used, save a copy of this split
        if (start == s.length()) {
            ans.add(new ArrayList<>(current));
            return;
        }

        // try every possible end for the next piece
        for (int end = start; end < s.length(); end++) {

            String part = s.substring(start, end + 1);

            // keep the piece only if it is a palindrome
            if (palindrome(part)) {

                // take the piece
                current.add(part);

                // split the rest of the string
                helper(end + 1, s, current, ans);

                // undo, so the next end starts clean
                current.remove(current.size() - 1);
            }
        }
    }

    private boolean palindrome(String s) {

        // one pointer at each end
        int start = 0;
        int end = s.length() - 1;

        while (start < end) {

            // letters differ, so it is not a palindrome
            if (s.charAt(start) != s.charAt(end)) {
                return false;
            }

            start++;
            end--;
        }

        return true;
    }
}
```

---

## Time and Space Complexity

Let `n` be the length of `s`.

- **Time: `O(n × 2^n)`**
  - There are `n - 1` gaps, and each gap is cut or not cut, so at most `2^(n - 1)` splits.
  - Every palindrome check scans a piece, which is `O(n)`.
  - Every saved split is copied, which is `O(n)`.
- **Auxiliary Space: `O(n)`**
  - The recursion is at most `n` deep.
  - `current` holds at most `n` pieces.
- **Output Space: `O(n × 2^n)`**
  - Up to `2^(n - 1)` lists, each holding the `n` letters of `s`.

| Approach | Palindrome check | Time | Auxiliary Space |
|---|---|---|---|
| **Backtracking, two-pointer check (main)** | `O(n)` per piece | `O(n × 2^n)` | `O(n)` |
| Backtracking + precomputed `isPal` table | `O(1)` | `O(n × 2^n)` (the table adds `O(n²)`) | `O(n²)` |

---

<details>
<summary><b>Faster check: precompute which pieces are palindromes</b></summary>

The main code re-checks the same piece many times. We can work out every `s[i..j]` once and look it up.

1. Make `boolean[][] isPal = new boolean[n][n]`.
2. `s[i..j]` is a palindrome when `s[i] == s[j]` and the inside `s[i+1..j-1]` is a palindrome.
3. The inside of a piece with 1 or 2 letters is empty, so those pieces only need `s[i] == s[j]`.
4. Fill `i` from the back (`n - 1` down to `0`), because `isPal[i][j]` needs row `i + 1`.
5. In `helper`, replace `palindrome(part)` with `isPal[start][end]`.

```java
class Solution {

    public List<List<String>> partition(String s) {
        int n = s.length();

        // isPal[i][j] is true if s[i..j] is a palindrome
        boolean[][] isPal = new boolean[n][n];

        // fill from the last row up, because row i needs row i + 1
        for (int i = n - 1; i >= 0; i--) {
            for (int j = i; j < n; j++) {

                // same end letters, and the inside is empty or a palindrome
                if (s.charAt(i) == s.charAt(j) && (j - i < 2 || isPal[i + 1][j - 1])) {
                    isPal[i][j] = true;
                }
            }
        }

        // all valid splits go here
        List<List<String>> ans = new ArrayList<>();
        helper(0, s, isPal, new ArrayList<>(), ans);
        return ans;
    }

    private void helper(int start, String s, boolean[][] isPal, List<String> current, List<List<String>> ans) {

        // the whole string is used, save a copy of this split
        if (start == s.length()) {
            ans.add(new ArrayList<>(current));
            return;
        }

        // try every possible end for the next piece
        for (int end = start; end < s.length(); end++) {

            // one table lookup instead of a scan
            if (isPal[start][end]) {
                current.add(s.substring(start, end + 1));
                helper(end + 1, s, isPal, current, ans);
                current.remove(current.size() - 1);
            }
        }
    }
}
```

**Time and space**

- **Time: `O(n²)` for the table + `O(n × 2^n)` for the search and the copies**
  - Each check is now `O(1)`, but copying every saved split still costs `O(n)`.
- **Auxiliary Space: `O(n²)`**
  - The table is `n × n`.
- Worth saying in an interview, because it is the first step of the harder DP questions below.

</details>

<details>
<summary><b>Why no memo or DP here?</b></summary>

- We must list every split, so we cannot skip a subproblem even if we have seen it.
- Same reason as [Combination Sum](combination_sum.md): memo does not help when the question asks for the lists.
- Memo and DP help when the question asks only for a count or a minimum (see the variations below).

</details>

<details>
<summary><b>Extra questions and confusing things</b></summary>

**Why `helper(end + 1, ...)`?**
- The piece ends at `end`, so the next piece starts at `end + 1`.

**Why `new ArrayList<>(current)`?**
- `current` keeps changing while we backtrack.
- Without a copy, every saved answer would point to the same list and end up empty.

**Why check the palindrome before recursing?**
- It cuts bad branches early.
- A non-palindrome piece can never be part of a valid split.

**Where is the pick / not pick here?**
- Each `end` is one choice. We pick the piece `s[start..end]` and go on, then undo and try a longer piece.

**Why can the loop start at `end = start`?**
- A single letter is always a palindrome, so every `start` has at least one valid piece.

</details>
