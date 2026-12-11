# Word Break II — LeetCode #140

**Pattern:** Backtracking (choose, explore, undo) on a string

> [!TIP]
> It is Word Break again, but now we want **every** sentence. Don't stop at the first success: save each full path and keep going.

---

## The Question

Given a string `s` and a dictionary `wordDict`, add spaces in `s` to build a sentence where every word is in the dictionary.

Return all such sentences, in any order.

The same dictionary word can be used more than once.

## Example

```text
s = "catsanddog"
wordDict = ["cat", "cats", "and", "sand", "dog"]

Output: ["cats and dog", "cat sand dog"]
```

```text
s = "pineapplepenapple"
wordDict = ["apple", "pen", "applepen", "pine", "pineapple"]

Output: ["pine apple pen apple", "pineapple pen apple", "pine applepen apple"]
```

```text
s = "catsandog"
wordDict = ["cats", "dog", "sand", "and", "cat"]

Output: []
```

---

<details>
<summary><b>How to think about it</b></summary>

1. **Same idea as Word Break, but we want every sentence.**
   - In [word_break.md](word_break.md) we returned `true` at the first success.
   - Here we keep going and save each sentence, so the function returns `void` and fills `ans`.
2. **`start` is where the next word begins.**
   - Start at index `0`.
3. **Try every `end`.**
   - Loop `end` from `start` to the last index.
   - `word = s.substring(start, end + 1)`.
   - If `word` is not in the dictionary, skip it.
4. **Choose, explore, undo.**
   - Choose: `path.add(word)`.
   - Explore: `solve(end + 1, ...)`.
   - Undo: `path.remove(path.size() - 1)`, so the next `end` starts with a clean path.
5. **Base case.**
   - `start == s.length()` means every letter is used.
   - `String.join(" ", path)` makes the sentence. Copy it now, because `path` keeps changing.
6. **Important:** there is no `return true` after a success. If we returned, we would miss the other sentences.
7. **Walk through `catsanddog`.**

![recursion tree for catsanddog](images/word_break_ii_tree.png)

</details>

---

## Approach

1. Put the dictionary in a `HashSet`.
2. Call `solve(0, ...)` with an empty `path`.
3. At each `start`, try every `end` and take `word = s.substring(start, end + 1)`.
4. If `word` is in the set: add it to `path`, solve from `end + 1`, then remove it.
5. When `start == s.length()`, join `path` with spaces and save it in `ans`.

---

## Code

```java
import java.util.*;

class Solution {
    public List<String> wordBreak(String s, List<String> wordDict) {

        // HashSet for fast dictionary lookups
        Set<String> set = new HashSet<>(wordDict);

        // All sentences
        List<String> ans = new ArrayList<>();

        // Words chosen so far
        List<String> path = new ArrayList<>();

        solve(0, s, set, path, ans);

        return ans;
    }

    private void solve(int start, String s, Set<String> set,
                       List<String> path, List<String> ans) {

        // Every letter is used: save the sentence
        if (start == s.length()) {
            ans.add(String.join(" ", path));
            return;
        }

        // Try every possible word starting at 'start'
        for (int end = start; end < s.length(); end++) {
            String word = s.substring(start, end + 1);

            if (set.contains(word)) {

                // Choose: add the word
                path.add(word);

                // Explore: solve the rest of the string
                solve(end + 1, s, set, path, ans);

                // Undo: remove the word
                path.remove(path.size() - 1);
            }
        }
    }
}
```

---

## Time and Space Complexity

Let `n` be the length of `s`.

**Time Complexity: `O(n × 2^n)`**

- There are `n - 1` gaps between the letters. Each gap is either a cut or not a cut.
- So there are at most `2^(n-1)` ways to split the string.
- In the worst case every split is valid. For `s = "aaaa..."` with the dictionary `a, aa, aaa, ...` there are exactly `2^(n-1)` sentences.
- Each sentence is built with `String.join`, which costs `O(n)`.
- Counting the `substring` and hash work in every call as well gives a stricter bound of `O(n² × 2^n)`. The sentences we must build already cost `O(n × 2^n)`.

**Auxiliary Space: `O(n)`**

- Recursion stack: at most `n` calls deep.
- `path`: at most `n` words.

**Output Space: `O(n × 2^n)`**

- Up to `2^(n-1)` sentences, each up to `2n - 1` characters.

**What to say in the interview**

> "Each gap between two letters is either a cut or not a cut, so there are at most `2^(n-1)` ways to split the string. In the worst case, like `aaaa...` with the dictionary `a, aa, aaa, ...`, every split is valid, so there really are `2^(n-1)` sentences. Each sentence takes `O(n)` to join, so the time is `O(n × 2^n)`. That is the size of the answer, so no approach can beat it in that worst case. It is also why LeetCode keeps `n` at 20 or less."
>
> "For space, the recursion goes at most `n` deep and `path` holds at most `n` words, so the auxiliary space is `O(n)`. The output itself is `O(n × 2^n)`."

<details>
<summary><b>Why no memo or DP here?</b></summary>

- Memo can save repeated work. In the tree, `solve(7)` is reached twice with the same suffix `"dog"`.
- But every sentence still has to be built and saved, so the worst case stays the size of the answer.
- Same story as the other "return all" questions, like [combination_sum.md](combination_sum.md): the answer is a list, so the list size sets the cost.
- In [word_break.md](word_break.md) the answer was one `true` or `false`, which is why memo helped a lot there.

</details>

---

## Other / better approaches (to learn later)

We used backtracking here because it is this week's pattern. These are the other approaches to learn when there is time.

| Approach | Idea | Why it is better |
|---|---|---|
| Memoization (`Map<Integer, List<String>>`) | For each `start`, store all the sentences that `s.substring(start)` can make, and reuse them. | The same suffix is solved once, like `solve(7)` in the tree. The worst case is still the size of the answer. |
| Check with Word Break I first | Build a `boolean[] canBreak` for suffixes (the Word Break DP). Only go into `end + 1` if `canBreak[end + 1]` is true. | Never enters a dead end, so every call leads to at least one sentence. `s = "aaaaab"` with `a, aa, aaa` returns `[]` at once instead of trying many splits. |
| Limit by the longest word | Find `maxLen`, the longest dictionary word. Loop `end` only up to `start + maxLen - 1`. | Fewer substrings and hash lookups per call. |
| Trie | Store the dictionary in a trie and walk it letter by letter from `start`. | No `substring` copies, and the loop stops as soon as no word starts with the letters so far. |
| Bottom-up DP of sentences | `dp[i]` = all sentences for the prefix of length `i`, built from earlier `dp[j]`. | Same idea as memoization without recursion. It stores a lot of strings, so it uses more memory. |

---

## Pattern to Remember

**Choose → Explore → Undo**, with `start` and `end` over a string.

```text
path.add(word);                    // choose
solve(end + 1, ...);               // explore
path.remove(path.size() - 1);      // undo
```

Same shape as [palindrome_partitioning.md](palindrome_partitioning.md): there we kept a piece if it was a palindrome, here we keep it if it is in the dictionary.
