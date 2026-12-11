# Letter Combinations of a Phone Number

**Pattern:** Backtracking with multiple choices at each index

> [!TIP]
> Each recursive call processes exactly one digit. Append → recurse → undo is the backtracking pattern.

---

## The Question

Given a string of digits from `2` to `9`, return all possible letter combinations represented by those digits on a phone keypad.

Digit-to-letter mapping:

| Digit | Letters |
|---|---|
| 2 | abc |
| 3 | def |
| 4 | ghi |
| 5 | jkl |
| 6 | mno |
| 7 | pqrs |
| 8 | tuv |
| 9 | wxyz |

If the input is empty, return an empty list.

## Example

```text
Input: "23"

Output:
["ad","ae","af",
 "bd","be","bf",
 "cd","ce","cf"]
```

---

<details>
<summary><b>How to think about it</b></summary>

**Core idea**

For every digit, we have multiple possible letters.

We need to:
1. Pick one letter from the current digit.
2. Move to the next digit.
3. Repeat until every digit has been processed.
4. Save the completed combination.
5. Backtrack to try the other letters.

Each recursive call processes exactly one digit.

**Why do we use an index?**

`index` tells us which digit we are currently processing.

For input `"23"`:

- `index = 0` → process digit `'2'`
- `index = 1` → process digit `'3'`
- `index = 2` → all digits processed, so save the combination.

**Base case**

```java
if (index == digits.length()) {
    ans.add(curr.toString());
    return;
}
```

When `index` reaches the length of the input, every digit has been processed.

The current combination is complete, so save it.

**Explore all choices**

```java
String letters = keypad[digits.charAt(index) - '0'];

for (int i = 0; i < letters.length(); i++) {
    curr.append(letters.charAt(i));

    backtrack(index + 1, digits, curr, ans, keypad);

    curr.deleteCharAt(curr.length() - 1);
}
```

For the current digit:
- Get all its possible letters.
- Loop through each letter.
- Append one letter to the current combination.
- Recurse to process the next digit.
- Remove the appended letter to restore the previous state.

The loop ensures we explore every possible letter for the current digit.

**Why use a String Array for the Keypad?**

```java
String[] keypad = {
    "", "", "abc", "def", "ghi", "jkl",
    "mno", "pqrs", "tuv", "wxyz"
};
```

We use an array because digits directly correspond to array indices.

The important expression:

```java
keypad[digits.charAt(index) - '0']
```

Example: current digit is `'3'`.

1. `digits.charAt(index)` gives character `'3'`.
2. `'3' - '0'` converts it to integer `3`.
3. `keypad[3]` gives `"def"`.

**Why subtract `'0'`?**

In Java, characters have numeric character codes. Subtracting the code for `'0'` from a digit character gives its integer value.

For example:

```java
'3' - '0' = 3
'7' - '0' = 7
```

The first two array positions are empty because digits `0` and `1` are not part of this problem's keypad mapping.

**Dry Run: Input = "23"**

Keypad mapping:
- `2` → `abc`
- `3` → `def`

First, choose a letter for digit `2`. The recursion explores one complete branch before returning to try the next choice. Final result contains 9 combinations.

![dry run for 23](images/letter_combinations_tree.png)

</details>

---

## Approach

1. Pick one letter from the current digit.
2. Move to the next digit.
3. Repeat until every digit has been processed.
4. Save the completed combination.
5. Backtrack to try the other letters.

Each recursive call processes exactly one digit.

---

## Code

```java
import java.util.*;

class Solution {
    public List<String> letterCombinations(String digits) {
        List<String> ans = new ArrayList<>();

        if (digits == null || digits.length() == 0) {
            return ans;
        }

        String[] keypad = {
            "", "", "abc", "def", "ghi", "jkl",
            "mno", "pqrs", "tuv", "wxyz"
        };

        backtrack(0, digits, new StringBuilder(), ans, keypad);

        return ans;
    }

    private void backtrack(int index, String digits,
                           StringBuilder curr, List<String> ans,
                           String[] keypad) {

        if (index == digits.length()) {
            ans.add(curr.toString());
            return;
        }

        String letters = keypad[digits.charAt(index) - '0'];

        for (int i = 0; i < letters.length(); i++) {
            curr.append(letters.charAt(i));

            backtrack(index + 1, digits, curr, ans, keypad);

            curr.deleteCharAt(curr.length() - 1);
        }
    }
}
```

---

## Time and Space Complexity

Let `n` = number of digits in the input.

### Time Complexity: `O(4ⁿ × n)`

**Step 1: How many combinations can be generated?**

Each digit has either 3 or 4 possible letters.

The maximum number of choices per digit is 4.

For `n` digits, the maximum number of combinations is:

```text
4 × 4 × 4 × ... × 4 = 4ⁿ
```

**Step 2: How much work per combination?**

Each combination contains exactly `n` characters.

When we save it using:

```java
ans.add(curr.toString());
```

we create a String of length `n`, which takes `O(n)` time.

**Step 3: Total work**

```text
Number of combinations × Cost per combination

4ⁿ × O(n) = O(n × 4ⁿ)
```

Therefore, **Time = `O(n × 4ⁿ)`**.

This is a worst-case upper bound. Inputs containing digits with only 3 letters generate fewer combinations.

### Auxiliary Space: `O(n)`

Auxiliary space excludes the result list.

- Recursion depth: one call per digit, so `O(n)`.
- Current StringBuilder: maximum length is `n`, so `O(n)`.
- Keypad array: fixed size of 10, so `O(1)`.

Therefore, **Auxiliary Space = `O(n)`**.

### Output Space: `O(n × 4ⁿ)`

- At most `4ⁿ` combinations are stored.
- Each combination has `n` characters.
- Total output storage is `O(n × 4ⁿ)`.

Therefore, **Output Space = `O(n × 4ⁿ)`**.

---

## Pattern to Remember

This is **backtracking with multiple choices at each index**.

General structure:

```java
for (each available choice) {
    choose;
    recurse to next index;
    undo choice;
}
```

Remember:
- `index` identifies the current position.
- The loop explores every choice available at that position.
- The base case is reached after processing all positions.
- Append → recurse → undo is the backtracking pattern.

**Key difference from [Generate Parentheses](generate_parentheses.md):**

- Generate Parentheses: choices depend on validity conditions (`open < n`, `close < open`).
- Letter Combinations: choices come from the letters mapped to the current digit.

Both use the same underlying backtracking structure.
