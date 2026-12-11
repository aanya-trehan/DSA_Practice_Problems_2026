# Combination Sum

**Link:** [Combination Sum (LeetCode 39)](https://leetcode.com/problems/combination-sum/)

**Pattern:** Take / Not-Take Recursion (Backtracking)

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Take_/_Not--Take_Backtracking-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(2%5Et_%C3%97_k)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(k_%C3%97_x)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** It is [Take / Not Take on subsequences](recursion_on_subsequences.md) with **one change**: when we **take** a candidate we **stay on the same index**, because the same candidate can be used again. When we **not take**, we move to the next index.

## The Question

Given an array `candidates` and a `target`, find all **unique combinations** whose sum equals the target. Each candidate can be used an **unlimited number of times**.

> Example: `candidates = [2, 3, 6, 7], target = 7` gives `[[2, 2, 3], [7]]`

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `candidates = [2, 3, 6, 7]` and `target = 7`.

1. **Start from what we know.** This is [Take / Not Take on subsequences](recursion_on_subsequences.md): at every index we decide **take** or **not take**.
2. **What is different?** A candidate can be used any number of times. So after we take `2`, we may want to take `2` again.
3. **So where do we stand after a take?** On the **same index**. We only move to `index + 1` when we decide **not take**, because that means "no more of this candidate".
4. **Walk one path.** Take 2 (need 5 more), take 2 again (need 3 more), take 2 again (need 1 more, and now `2 > 1`, so we cannot take it). So not take 2, move to 3: `3 > 1`, cannot take. Dead end, go back.
5. **Go back and try the other choice.** After `[2, 2]` with 3 needed: not take 2, move to 3, take 3 and `remaining` becomes `0`. We found `[2, 2, 3]`.
6. **When to stop.** `remaining == 0` means a valid combination, save it. If the candidates are over (`index == candidates.length`), this path failed.
7. **Why undo and copy.** All calls share one `current` list. After exploring a take we remove it again (backtracking), and when we save an answer we save a copy, because `current` keeps changing.

</details>

## Ways to Solve It

| Approach | Idea | Time | Space |
| --- | --- | --- | --- |
| **Take / not take recursion** | **At each index take (stay on the same index) or not take (move to the next index).** | **O(2^t x k)** | **O(k x x)** |
| For loop with sorting | Same recursion written as a loop, and stop early when a candidate is too big. | O(2^t x k), fewer calls | O(k x x) |

`t` is the target divided by the smallest candidate (the deepest a combination can go), `k` is the average length of a combination, and `x` is the number of combinations.

## Version 1: Take / not take

At every index we have two choices:

- **Take:** put `candidates[index]` in `current`, and call again with the **same `index`** and `remaining - candidates[index]`.
- **Not take:** call again with `index + 1` and the same `remaining`.

| Decision | Next index | Reason |
| --- | --- | --- |
| Take | `index` | The same candidate can be used again |
| Not take | `index + 1` | We are done with this candidate |

### Base cases

1. `remaining == 0`: the taken numbers add up exactly to `target`. Save a copy of `current` and return.
2. `index == candidates.length`: no candidate is left to decide. Return.

We only take when `candidates[index] <= remaining`, so `remaining` never goes below `0`.

### Code

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        takeOrNotTake(0, target, candidates, new ArrayList<>(), result);
        return result;
    }

    private void takeOrNotTake(int index, int remaining, int[] candidates,
                               List<Integer> current, List<List<Integer>> result) {
        // base case: the taken numbers add up exactly to the target
        if (remaining == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        // base case: no candidates left to decide
        if (index == candidates.length) {
            return;
        }

        // take: only if it fits, and stay on the same index so it can be taken again
        if (candidates[index] <= remaining) {
            current.add(candidates[index]);
            takeOrNotTake(index, remaining - candidates[index], candidates, current, result);

            // undo the take
            current.remove(current.size() - 1);
        }

        // not take: move to the next candidate
        takeOrNotTake(index + 1, remaining, candidates, current, result);
    }
}
```

### Time and space of Version 1

**Time**
- At every index there are two choices, **take** or **not take**, so every call makes **2 branches**.
- Taking does not move the index, so one candidate can be taken again and again. In the worst case (a candidate like `2`, or `1`) a combination can have about `t = target / smallest candidate` numbers, so the recursion goes about `t` levels deep and doubles at each level: about `2^t` calls.
- Every saved combination is copied, which takes about `k` (its length). So the time is roughly **O(2^t x k)**. This is an upper bound, and the real count is usually far smaller.

**Space**
- The recursion goes at most `t` calls deep, and `current` holds at most `t` numbers.
- If we count the answer, it holds `x` combinations of average length `k`, so **O(k x x)**.

<details>
<summary><b>Why stay on the same index when we take?</b></summary>
<br>

Take `candidates = [2, 3]` and `target = 4`.

| Step | index | `current` | remaining |
| --- | ---: | --- | ---: |
| Start | 0 | `[]` | 4 |
| Take 2 | 0 | `[2]` | 2 |
| Take 2 again | 0 | `[2, 2]` | 0 |

To take `2` a second time we must still be standing on index `0`.


**Remember:** in Combination Sum II (each candidate used once), take calls with `index + 1`.

</details>

<details>
<summary><b>Why save <code>new ArrayList&lt;&gt;(current)</code>?</b></summary>
<br>

```java
result.add(new ArrayList<>(current));
```

`current` keeps changing while we backtrack. If we save `current` itself, the result holds a reference to the same list object, so later changes change the saved answer too.

```text
result.add(current)                  ->  current = [2]   saved = [2]      (same list, wrong)
result.add(new ArrayList<>(current)) ->  current = [2]   saved = [2, 3]   (separate copy, right)
```

**Remember:** whenever you save the current backtracking list as an answer and keep changing it, save a copy.

</details>

<details>
<summary><b>Backtracking: why remove the last element?</b></summary>
<br>

```java
current.remove(current.size() - 1);
```

`current` is shared by all calls. After the take call has explored everything below it, we undo the take so the not take call starts with the right `current`.

```text
before take:                  []
after take:                   [2]
after the call and the undo:  []
```

This is the take, explore, undo from [Recursion basics](recursion_basics.md).

</details>

<details>
<summary><b>Version 2: For loop with sorting</b></summary>
<br>

This is the same recursion, written as a loop. It is shorter to write in an interview and makes fewer useless calls.

Look at what take / not take does: it may not take 2, then not take 3, and only then take 6. All those not take calls just walk the index forward until the next number we actually take. The loop does that walk in one go: `for (int i = start; i < candidates.length; i++)` means "the next number I take is `candidates[i]`". Inside the loop we do the same thing as before: add it, call again, remove it.

Two details change:

- The take call still passes `i` and not `i + 1`, for the same reason as before: the same candidate can be taken again.
- We **sort** `candidates` first. Then once `candidates[i] > remaining`, every candidate after it is also too big, so we `break` instead of checking each one. This replaces the `if (candidates[index] <= remaining)` check and skips the useless calls.

There is no `index == candidates.length` base case now, because the loop simply does not run when `start` is at the end.

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();

        // sorted, so once a candidate is too big, every later one is too big too
        Arrays.sort(candidates);

        collect(0, target, candidates, new ArrayList<>(), result);
        return result;
    }

    private void collect(int start, int remaining, int[] candidates,
                         List<Integer> current, List<List<Integer>> result) {
        // base case: the taken numbers add up exactly to the target
        if (remaining == 0) {
            result.add(new ArrayList<>(current));
            return;
        }

        // try every candidate from start onwards as the next number to take
        for (int i = start; i < candidates.length; i++) {
            // too big, and so is everything after it
            if (candidates[i] > remaining) {
                break;
            }

            current.add(candidates[i]);

            // pass i, not i + 1, because the same candidate can be taken again
            collect(i, remaining - candidates[i], candidates, current, result);

            // undo the take
            current.remove(current.size() - 1);
        }
    }
}
```

</details>

<details>
<summary><b>Why no memo here?</b></summary>
<br>

In Subset Sum the answer was one `true` or `false`, so remembering a solved `(index, remaining)` saved real work. Here the answer is the **list of combinations itself**. Every combination has to be written out one by one, so there is nothing to save by remembering. The time is decided by how many combinations there are and how long each one is.

If the question only asks **how many** combinations there are, remembering helps a lot. That is the next section.

</details>

<details>
<summary><b>Variation: Count the combinations (Coin Change II)</b></summary>
<br>
**Question:** same input, but return only the **number** of combinations that add up to `target`. ([Coin Change II, LeetCode 518](https://leetcode.com/problems/coin-change-ii/))

> Example: `candidates = [2, 3], target = 5` gives `1` (only `[2, 3]`)

Now we do not need the lists, only a number, so the whole ladder applies: recursion, memo, table, space-optimized.

| Approach | Time | Space |
| --- | --- | --- |
| Take / not take recursion | O(2^t) | O(t) |
| Memo (top-down DP) | O(n x target) | O(n x target) |
| Bottom-up DP (table) | O(n x target) | O(n x target) |
| **Space-optimized DP (best)** | **O(n x target)** | **O(target)** |

### Count Version 1: Recursion

The same take / not take, but each call returns a number: `1` when `remaining == 0` (that is one way), `0` when the candidates are over, and `take + notTake` otherwise (we add the ways, not `||`).

```java
class Solution {
    public int countWays(int[] candidates, int target) {
        return takeOrNotTake(0, target, candidates);
    }

    private int takeOrNotTake(int index, int remaining, int[] candidates) {
        // base case: the taken numbers add up exactly to the target, that is one way
        if (remaining == 0) {
            return 1;
        }

        // base case: no candidates left to decide, and the target is not reached
        if (index == candidates.length) {
            return 0;
        }

        // not take: move to the next candidate
        int notTake = takeOrNotTake(index + 1, remaining, candidates);

        // take: only if it fits, and stay on the same index so it can be taken again
        int take = 0;
        if (candidates[index] <= remaining) {
            take = takeOrNotTake(index, remaining - candidates[index], candidates);
        }

        return take + notTake;
    }
}
```

### Count Version 2: Add a memo

The same `(index, remaining)` is reached again through different take / not take paths, and its answer never changes. So we add a `memo` with one cell for each pair. `index` goes from `0` to `n - 1` and `remaining` from `0` to `target`, so it is `new Integer[n][target + 1]`. It is `Integer` and not `int` so that `null` means "not solved yet". Before working, return the saved cell if there is one, and after working out `take + notTake`, save it.

```java
class Solution {
    public int countWays(int[] candidates, int target) {
        // memo[index][remaining] remembers the answer of a state we already solved
        Integer[][] memo = new Integer[candidates.length][target + 1];
        return takeOrNotTake(0, target, candidates, memo);
    }

    private int takeOrNotTake(int index, int remaining, int[] candidates, Integer[][] memo) {
        if (remaining == 0) {
            return 1;
        }

        if (index == candidates.length) {
            return 0;
        }

        // we already solved this exact state
        if (memo[index][remaining] != null) {
            return memo[index][remaining];
        }

        int notTake = takeOrNotTake(index + 1, remaining, candidates, memo);

        int take = 0;
        if (candidates[index] <= remaining) {
            take = takeOrNotTake(index, remaining - candidates[index], candidates, memo);
        }

        memo[index][remaining] = take + notTake;
        return memo[index][remaining];
    }
}
```

### Count Version 3: Bottom-up DP (table)

Now we remove the recursion and fill the same cells with loops, smallest first. `dp[i][t]` is the number of combinations from the **first `i` candidates** that add up to `t`.

| In the recursion | In the table |
| --- | --- |
| `remaining == 0` returns `1` | `dp[i][0] = 1` for every `i` |
| `index == n` with `remaining != 0` returns `0` | row `0` (no candidates) is `0` for every `t` above `0`, which is the default |
| not take: `index + 1` | `dp[i - 1][t]` (the row above) |
| take: same `index`, `remaining - candidate` | `dp[i][t - candidate]` (**the same row**) |

The table has `n + 1` rows (row `0` means no candidates) and `target + 1` columns. We fill it row by row, left to right.

**Difference from Subset Sum:** there, pick looked at the row above (`dp[i - 1]`) because a number can be used once. Here take looks at the **same row** (`dp[i]`) because a candidate can be taken again.

```java
class Solution {
    public int countWays(int[] candidates, int target) {
        int n = candidates.length;

        // dp[i][t] = number of combinations from the first i candidates that add up to t
        int[][] dp = new int[n + 1][target + 1];

        // one way to make 0 with any candidates: take nothing
        for (int i = 0; i <= n; i++) {
            dp[i][0] = 1;
        }

        for (int i = 1; i <= n; i++) {
            int candidate = candidates[i - 1];

            for (int t = 1; t <= target; t++) {
                // not take: same as without this candidate
                int notTake = dp[i - 1][t];

                // take: stay in the same row i, because this candidate can be taken again
                int take = 0;
                if (candidate <= t) {
                    take = dp[i][t - candidate];
                }

                dp[i][t] = take + notTake;
            }
        }

        return dp[n][target];
    }
}
```

### Count Version 4: Space-optimized DP (best)

Row `i` uses the row above and its own row, so one array is enough. `ways[t]` first holds the answer without this candidate (not take), and then we add `ways[t - candidate]` (take).

The loop goes from **small to big**, the opposite of Subset Sum. `ways[t - candidate]` has to already include this candidate, so that the candidate can be taken again. That is exactly what we want here.

```java
class Solution {
    public int countWays(int[] candidates, int target) {
        // ways[t] = number of combinations that add up to t
        int[] ways = new int[target + 1];

        // one way to make 0: take nothing
        ways[0] = 1;

        for (int candidate : candidates) {
            // go from small to big, so ways[t - candidate] already includes this candidate
            for (int t = candidate; t <= target; t++) {
                int notTake = ways[t];
                int take = ways[t - candidate];
                ways[t] = take + notTake;
            }
        }

        return ways[target];
    }
}
```

</details>
