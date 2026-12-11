# Word Break — LeetCode #139

**Pattern:** Recursion + Backtracking + Dynamic Programming

> [!TIP]
> Whenever we reach index `i`, the remaining suffix is always the same, so we don't need to solve it repeatedly. Store its answer.

---

## 1. Problem

Given a string `s` and a dictionary `wordDict`, determine whether the string can be segmented into one or more dictionary words.

Return `true` if at least one valid segmentation exists; otherwise return `false`.

The same dictionary word can be used more than once.

**Example 1**

```text
s = "catsanddog"
wordDict = ["cat", "cats", "and", "sand", "dog"]

Output: true
```

Valid segmentation: `cat + sand + dog` or `cats + and + dog`.

**Example 2**

```text
s = "applepenapple"
wordDict = ["apple", "pen"]

Output: true
```

Valid segmentation: `apple + pen + apple` (the word `apple` is used twice).

**Example 3**

```text
s = "catsandog"
wordDict = ["cats", "dog", "sand", "and", "cat"]

Output: false
```

Every split gets stuck: `cats + and` leaves `og`, and `cat + sand` leaves `og`. Nothing in the dictionary matches `og`.

---

## 2. Core intuition

We start at index `0` and try every possible substring starting there.

- If the substring exists in the dictionary, choose it.
- Recursively check whether the remaining string can also be segmented.
- If the remaining string works, return `true`.
- If it doesn't work, try another possible substring.

We only need **one successful segmentation**.

Use a `HashSet` for efficient dictionary lookups.

---

## 3. Approach 1: Recursion / Backtracking

### Function

```java
private boolean solve(int start, String s, Set<String> set)
```

**Purpose:** Check whether the suffix starting at `start` can be segmented.

### Pseudocode

1. If `start == s.length()`, return `true`.
   - We've successfully consumed the entire string.
2. Run a loop with `end` from `start` to `s.length() - 1`.
3. Extract `s.substring(start, end + 1)`.
4. If the word exists in the dictionary:
   - Recursively check from `end + 1`.
   - If recursion returns `true`, return `true`.
5. If no choice succeeds, return `false`.

### Java code

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {

        // HashSet for fast dictionary lookups
        Set<String> set = new HashSet<>(wordDict);

        // Start from index 0
        return solve(0, s, set);
    }

    private boolean solve(int start, String s, Set<String> set) {

        // Consumed the entire string
        if (start == s.length()) {
            return true;
        }

        // Try every possible word starting at 'start'
        for (int end = start; end < s.length(); end++) {
            String word = s.substring(start, end + 1);

            // Choose the word, then solve the remaining suffix
            if (set.contains(word)) {
                if (solve(end + 1, s, set)) {
                    return true;
                }
            }
        }

        // No choice worked
        return false;
    }
}
```

### Complexity

- **Time:** Exponential in the worst case because multiple combinations can be explored, with repeated suffix calculations.
- **Space:** O(n) recursion stack, excluding the dictionary.

**What to say in the interview**

> "At each index I try every end position, and I only recurse when that substring is in the set. In the worst case, every gap between two letters can be a cut or not a cut. That is `2^(n-1)` ways to split the string, so the time is exponential. The recursion goes at most `n` deep, so the space is `O(n)`, not counting the dictionary."

---

## 4. Approach 2: Top-down DP (Memoization)

### Why do we need it?

Different combinations of valid words can lead us to the same starting index.

For example:

```text
s = "aaab"
dictionary = ["a", "aa", "aaa"]
```

Different combinations of `a`, `aa`, and `aaa` can lead to the same index. Here, `a + a` and `aa` both reach index `2`.

![recursion tree with repeated calls](images/word_break_recursion_tree.png)

Whenever we reach index `i`, the remaining suffix is always the same:

```text
s.substring(i)
```

So we don't need to solve that suffix repeatedly.

We store its answer.

### Meaning of DP

Here:

`dp[i]` = Can the suffix starting at index `i` be segmented successfully?

We use `Boolean[]` because we need three states:

| Value | Meaning |
|---|---|
| `null` | Not calculated yet |
| `true` | Suffix can be segmented |
| `false` | Suffix cannot be segmented |

### Function

```java
private boolean solve(int start, String s, Set<String> set, Boolean[] dp)
```

**Purpose:** Check whether the suffix starting at `start` can be segmented, reusing previously calculated answers.

### Pseudocode

1. If `start == s.length()`, return `true`.
2. If `dp[start] != null`, return the stored answer.
3. Try every possible substring starting at `start`.
4. If the substring is in the dictionary:
   - Recursively check the remaining suffix.
   - If successful, store `dp[start] = true` and return `true`.
5. If every choice fails, store `dp[start] = false` and return `false`.

### Java code

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {

        // HashSet for fast dictionary lookups
        Set<String> set = new HashSet<>(wordDict);

        // null = not calculated, true / false = stored answer
        Boolean[] dp = new Boolean[s.length()];

        return solve(0, s, set, dp);
    }

    private boolean solve(int start, String s,
                          Set<String> set, Boolean[] dp) {

        // Consumed the entire string
        if (start == s.length()) {
            return true;
        }

        // This suffix was already solved, reuse the answer
        if (dp[start] != null) {
            return dp[start];
        }

        // Try every possible word starting at 'start'
        for (int end = start; end < s.length(); end++) {
            String word = s.substring(start, end + 1);

            // Choose the word, then solve the remaining suffix
            if (set.contains(word)) {
                if (solve(end + 1, s, set, dp)) {
                    return dp[start] = true;
                }
            }
        }

        // Every choice failed, store that too
        return dp[start] = false;
    }
}
```

### Complexity

Let `n` be the length of the string.

- **Time:** O(n³) with substring creation and hashing in the usual worst-case analysis.
  - O(n) starting positions.
  - O(n) possible ending positions per start.
  - Up to O(n) work for substring creation and hashing.
- **Space:** O(n) for the memoization array and recursion stack, excluding the dictionary.

**What to say in the interview**

> "There are only `n` different start indices, and each one is solved once, because after that it is just a lookup in `dp`. For each start I try up to `n` end positions, and each substring plus hash check costs up to `O(n)`. So `n × n × n` = `O(n³)`."
>
> "For space, the `dp` array is `O(n)` and the recursion is at most `n` deep, so `O(n)` in total, not counting the dictionary."

---

## 5. Approach 3: Bottom-up DP (Tabulation)

Now we convert the same idea into an iterative solution.

### Bridge: Top-down → Bottom-up

In top-down, we ask:

> Can the suffix starting at index `start` be segmented?

In bottom-up, we ask:

> Can the prefix ending just before index `i` be segmented?

The DP meaning changes, but the underlying idea is the same: break the string at a position where the earlier part works and the next word belongs to the dictionary.

### Meaning of DP

`dp[i]` = Can the prefix `s.substring(0, i)` be segmented?

We create:

```java
boolean[] dp = new boolean[s.length() + 1];
```

<details>
<summary><b>Why <code>dp[0] = true</code>?</b></summary>

`dp[0]` represents the empty prefix.

We treat the empty prefix as successfully segmented because it gives us a valid starting point for building longer prefixes.

</details>

### Pseudocode

1. Initialize `dp[0] = true`.
2. Loop `i` from `1` to `s.length()`.
3. For each `i`, try every possible previous position `j` from `0` to `i - 1`.
4. Check two conditions:
   - `dp[j] == true`: the prefix before `j` can already be segmented.
   - `s.substring(j, i)` exists in the dictionary.
5. If both are true, set `dp[i] = true` and stop checking further `j` values for this `i`.
6. Return `dp[s.length()]`.

### Java code

```java
import java.util.*;

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {

        // HashSet for fast dictionary lookups
        Set<String> set = new HashSet<>(wordDict);

        int n = s.length();

        // dp[i] = can the prefix of length i be segmented?
        boolean[] dp = new boolean[n + 1];

        // Empty prefix is the starting point
        dp[0] = true;

        // Build answers for longer and longer prefixes
        for (int i = 1; i <= n; i++) {

            // j is where the last word starts
            for (int j = 0; j < i; j++) {

                // Prefix before j works and s[j..i) is a word
                if (dp[j] && set.contains(s.substring(j, i))) {
                    dp[i] = true;

                    // One valid split is enough for this i
                    break;
                }
            }
        }

        return dp[n];
    }
}
```

<details>
<summary><b>Dry run: <code>catsanddog</code></b></summary>

![bottom-up dp table for catsanddog](images/word_break_dp_table.png)

</details>

### Complexity

- **Time:** O(n³) in the usual worst-case analysis due to the nested loops and substring creation/hashing.
- **Space:** O(n) for the DP array, excluding the dictionary.

**What to say in the interview**

> "I have two loops, `i` and `j`, so about `n²` pairs. Each pair makes a substring and hashes it, which is up to `O(n)`, so the time is `O(n³)`, the same as memoization."
>
> "The only extra space is the `dp` array of size `n + 1`, so `O(n)`, not counting the dictionary. There is no recursion, so there is no stack depth to worry about."

---

## 6. Quick comparison

| Feature | Recursion | Top-down DP | Bottom-up DP |
|---|---|---|---|
| Direction | Recursive | Recursive | Iterative |
| DP array | No | Yes | Yes |
| DP meaning | — | Suffix | Prefix |
| Repeated work | Yes | Avoided | Avoided |
| Initial state | — | None | `dp[0] = true` |

### Remember the bridge

**Recursion:** Try a word and solve the remaining suffix.

**Memoization:** Remember whether each suffix can be segmented so we don't solve it repeatedly.

**Tabulation:** Instead of starting from the full string and recursively solving suffixes, build answers for prefixes from left to right.

The underlying decision is unchanged: find a valid dictionary word and check whether the part before or after it can also be segmented.
