# Generate Parentheses

**Pattern:** Backtracking with pruning (two counters)

> [!TIP]
> Don't generate every possible combination and then reject invalid ones. Prevent invalid choices from being made in the first place. That's called pruning.

---

## The Question

Given `n` pairs of parentheses, generate all combinations of well-formed (valid) parentheses.

## Example

```text
Input:  n = 3
Output: ["((()))","(()())","(())()","()(())","()()()"]

Input:  n = 1
Output: ["()"]
```

---

<details>
<summary><b>How to think about it</b></summary>

**1. What information do we need?**

We need to know:

- `open`: how many `(` have we placed?
- `close`: how many `)` have we placed?
- `current`: the string we're building.

Why counters? Because they tell us which choices are still valid.

**2. The two decisions**

At every position, we have two possible decisions:

- **Decision A: Add an opening bracket**
  - We can add `(` as long as `open < n`.
- **Decision B: Add a closing bracket**
  - We can add `)` only if there is an unmatched opening bracket: `close < open`.

These conditions guarantee that we never create an invalid prefix.

**3. Backtracking with `n = 2`**

- First, we must add `(`.
- From `((`, we can only add `)`.
- From `()`, we can add another `(`.
- We eventually reach `(())` and `()()`.

The complete valid strings are `(())` and `()()`. The tree shows the main branches. Each branch stops when both counts reach 2.

![recursion tree for n = 2](images/generate_parentheses_tree.png)

**4. Why do we remove the last character?**

This is the backtracking step:

```java
current.deleteCharAt(current.length() - 1);
```

Imagine we're exploring the choice of adding `(`. We:

1. Add `(`.
2. Explore every possible valid continuation from there.
3. Return to the previous state by removing `(`.
4. Explore the other choice, if allowed.

We reuse the same `StringBuilder` instead of creating a new string at every recursive call.

**The pattern to remember**

This problem teaches an important backtracking technique: don't generate every possible combination and then reject invalid ones. Prevent invalid choices from being made in the first place. That's called pruning. For Generate Parentheses, the counters let us prune invalid branches immediately.

</details>

<details>
<summary><b>StringBuilder: quick notes</b></summary>

**What is it?**

`StringBuilder` is a mutable sequence of characters. Unlike `String`, it can be modified without creating a new object every time.

**Common methods**

| Method | Purpose | Example |
|---|---|---|
| `append()` | Add character/text at the end | `sb.append('(')` |
| `deleteCharAt()` | Remove character at an index | `sb.deleteCharAt(sb.length() - 1)` |
| `length()` | Get current number of characters | `sb.length()` |
| `charAt()` | Get character at an index | `sb.charAt(0)` |
| `toString()` | Convert to a regular `String` | `sb.toString()` |

</details>

---

## Approach

**Main function `generateParenthesis`**

1. Create the answer list `ans`.
2. Call `backtrack` with an empty `StringBuilder` and `open = 0`, `close = 0`.
3. Return `ans`.

**Helper `backtrack(current, open, close, n, ans)`**

1. If `current.length() == 2 * n`, all `n` pairs are placed. Add `current.toString()` to `ans` and return.
2. Choice 1: if `open < n`:
   - Add `(`.
   - Call `backtrack` with `open + 1`.
   - Remove the last character.
3. Choice 2: if `close < open`:
   - Add `)`.
   - Call `backtrack` with `close + 1`.
   - Remove the last character.

---

## Code

```java
class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();

        backtrack(new StringBuilder(), 0, 0, n, ans);

        return ans;
    }

    private void backtrack(StringBuilder current,
                           int open, int close,
                           int n, List<String> ans) {

        // All n pairs have been placed
        if (current.length() == 2 * n) {
            ans.add(current.toString());
            return;
        }

        // Choice 1: Add opening bracket
        if (open < n) {
            current.append('(');

            backtrack(current, open + 1, close, n, ans);

            current.deleteCharAt(current.length() - 1);
        }

        // Choice 2: Add closing bracket
        if (close < open) {
            current.append(')');

            backtrack(current, open, close + 1, n, ans);

            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

---

## Time and Space Complexity

Let `Cn` = number of valid parentheses combinations (the nth Catalan number).

### 1. Time Complexity: `O(n × Cn)`

**Step 1: How many answers do we generate?**

- We generate every valid combination.
- The number of valid combinations for `n` pairs is `Cn`.
- For example: `n = 3` gives 5 answers.

**Step 2: How much work per answer?**

- Each answer contains exactly `n` opening and `n` closing brackets.
- So each answer has a length of `2n`.
- When we save an answer using `current.toString()`, we create a string of length `2n`, which takes `O(n)` time.

**Step 3: Total work**

We create `Cn` answers, and each takes `O(n)` time to save.

`Cn × O(n) = O(n × Cn)`

Therefore:

**Time Complexity = `O(n × Cn)`**

### 2. Auxiliary Space: `O(n)`

Auxiliary space means the extra working memory, excluding the answers stored in the result list.

- **Recursion stack:** Each recursive call adds one bracket. There are at most `2n` brackets, so recursion depth is `O(n)`.
- **Current string:** `StringBuilder` holds the combination currently being constructed. Its maximum length is `2n`, so it takes `O(n)` space.

Therefore:

**Auxiliary Space = `O(n)`**

### 3. Output Space: `O(n × Cn)`

- There are `Cn` valid answers.
- Each answer has `2n` characters, taking `O(n)` space.
- All answers together take `Cn × O(n)`.

Therefore:

**Output Space = `O(n × Cn)`**

### Catalan number formula

The number of valid combinations is:

`Cn = (1 / (n + 1)) × C(2n, n)`

Examples: `C2 = 2`, `C3 = 5`, `C4 = 14`.

### The revision shortcut

Remember this reasoning:

| Complexity | Ask yourself | Answer |
|---|---|---|
| Time | How many answers? | `Cn` |
| Time | Cost to save each answer? | `O(n)` |
| Auxiliary space | Maximum recursion/path length? | `O(n)` |
| Output space | How much memory for all answers? | `Cn × O(n)` |

**The key pattern to remember for backtracking problems that return all answers:**

`Time = Number of answers × Work per answer`

And always separate **auxiliary space** from **output space**. That distinction is important in interview complexity analysis.

### Approaches compared

| Approach | What it builds | Time | Auxiliary Space |
|---|---|---|---|
| Brute: build all, then check | all `2^(2n)` strings | `O(n × 2^(2n))` | `O(n)` |
| **Two counters, pruning (main)** | only valid strings | `O(n × Cn)` | `O(n)` |
| Pass a `String` (no undo) | only valid strings | `O(n × Cn)` | `O(n²)` |

---

<details>
<summary><b>Brute version: build every string, then check if it is valid</b></summary>

Don't prune. Build all `2^(2n)` strings (2 choices at each of `2n` positions), then reject the invalid ones at the end.

1. At each position, try `(` and `)`.
2. When the length is `2n`, run `isValid`.
3. `isValid` keeps a `balance`: `+1` for `(`, `-1` for `)`.
4. Valid only if `balance` never goes below `0` and ends at `0`.

```java
class Solution {

    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();

        generate(new StringBuilder(), n, ans);

        return ans;
    }

    private void generate(StringBuilder current, int n, List<String> ans) {

        // The string is full, keep it only if it is valid
        if (current.length() == 2 * n) {
            if (isValid(current)) {
                ans.add(current.toString());
            }
            return;
        }

        // Try an opening bracket
        current.append('(');
        generate(current, n, ans);
        current.deleteCharAt(current.length() - 1);

        // Try a closing bracket
        current.append(')');
        generate(current, n, ans);
        current.deleteCharAt(current.length() - 1);
    }

    private boolean isValid(StringBuilder s) {
        int balance = 0;

        for (int i = 0; i < s.length(); i++) {
            if (s.charAt(i) == '(') {
                balance++;
            } else {
                balance--;
            }

            // A closing bracket came before its opening bracket
            if (balance < 0) {
                return false;
            }
        }

        // Every opening bracket must be closed
        return balance == 0;
    }
}
```

- **Time: `O(n × 2^(2n))`**, because there are `2^(2n)` full strings and each check is `O(n)`.
- **Auxiliary Space: `O(n)`**.
- Most of these strings are invalid. That is the work the counters save.

</details>

<details>
<summary><b>Other version: pass a String (no undo needed)</b></summary>

Each call gets its own new string, so there is nothing to remove.

```java
class Solution {

    public List<String> generateParenthesis(int n) {
        List<String> ans = new ArrayList<>();

        backtrack("", 0, 0, n, ans);

        return ans;
    }

    private void backtrack(String current, int open, int close, int n, List<String> ans) {

        // All n pairs have been placed
        if (current.length() == 2 * n) {
            ans.add(current);
            return;
        }

        // Choice 1: Add opening bracket
        if (open < n) {
            backtrack(current + "(", open + 1, close, n, ans);
        }

        // Choice 2: Add closing bracket
        if (close < open) {
            backtrack(current + ")", open, close + 1, n, ans);
        }
    }
}
```

- Shorter, and nothing to undo.
- Every `current + "("` makes a new string, so the stack holds strings of length `1, 2, ... , 2n`. That is `O(n²)` space instead of `O(n)`.
- Time is the same: `O(n × Cn)`.

</details>

<details>
<summary><b>Why no memo or DP here?</b></summary>

We must list every string, so we cannot skip repeated work. Same reason as [Combination Sum](combination_sum.md): memo does not help when the question asks for the lists.

</details>
