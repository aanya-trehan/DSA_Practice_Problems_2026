# Subset Sum Problem

**Link:** [Subset Sum Problem](https://www.geeksforgeeks.org/dsa/subset-sum-problem-dp-25/)

**Pattern:** Pick / Not-Pick Recursion

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Pick_/_Not--Pick_Recursion-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_%C3%97_sum)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(n_%C3%97_sum)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** At every index decide **pick** or **not pick**, and carry the sum still needed. If it reaches `0`, a subset exists. This is the same pick / not pick recursion as [Subset Sums (Print All Sums)](subset_sums_print_all.md), but here we stop as soon as one subset works. The same recursion can then be written as a DP table, which is what interviewers expect at the end.

## The Question

Given an array of positive integers `arr[]` and a value `sum`, find if there is a subset of `arr[]` with sum equal to the given `sum`.

> Example: `arr = [3, 34, 4, 12, 5, 2], sum = 9` gives `true` (`4 + 5`, or `3 + 4 + 2`)
> Example: `arr = [3, 34, 4, 12, 5, 2], sum = 30` gives `false`

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `arr = [3, 4, 5]` and `sum = 9`.

1. **Brute force first.** Make every subset, add it up, and compare with `sum`. There are `2^n` subsets, and adding each one takes up to `n`.
2. **Think how a subset is built.** We look at each number and decide **pick** or **not pick**. Every choice of picks gives one subset.
3. **Carry what is still needed.** We start needing `9`. Picking `3` means we still need `6`. Not picking `3` means we still need `9`.
4. **When to stop.** If the need becomes `0`, the picked numbers add up to `sum`, so a subset exists. If the numbers are over and the need is not `0`, this path failed.
5. **We only need one subset.** So the answer is `true` if **either** choice leads to a subset: `pick || notPick`.
6. **Only pick when it fits.** If a number is bigger than what is still needed, we cannot pick it.
7. **Walk the path that works.** Not pick 3 (still need 9), pick 4 (need 5), pick 5 (need 0). That is `true`, from `4 + 5`.

</details>

## Ways to Solve It

| Approach | Idea | Time | Space |
| --- | --- | --- | --- |
| Brute force | Make every subset (power set with bits), add it up, compare with `sum`. | O(2^n x n) | O(1) |
| Pick / not pick recursion | At each index pick or not pick; stop with `true` when the needed sum becomes `0`. | O(2^n) | O(n) |
| Pick / not pick + memo (top-down DP) | Same recursion, but remember the answer of every `(index, remaining)` we already solved. | O(n x sum) | O(n x sum) |
| Bottom-up DP (table) | Fill a table from the first number to the last, with the same pick / not pick choice. | O(n x sum) | O(n x sum) |
| **Space-optimized DP (best)** | **Same table, but each row only needs the row before it, so keep one row.** | **O(n x sum)** | **O(sum)** |

## Best Idea: Pick or Not pick, carrying what is still needed

At every index there are two choices:

- **Pick** `arr[index]`: now we still need `remaining - arr[index]`, and we move to the next index. Only possible if `arr[index] <= remaining`.
- **Not pick** `arr[index]`: we still need `remaining`, and we move to the next index.

If either choice leads to a subset, the answer is `true`, so we combine them with `||`.

**Base cases**
1. `remaining == 0`: the numbers we picked add up exactly to `sum`. Return `true`.
2. `index == arr.length`: every number is decided and `remaining` is not `0`. Return `false`.

## Version 1: Pick / not pick recursion

This is the plain recursion. It tries every pick / not pick path and returns `true` as soon as one path reaches `remaining == 0`.

```java
class Solution {
    public boolean isSubsetSum(int[] arr, int sum) {
        return pickOrNotPick(0, sum, arr);
    }

    private boolean pickOrNotPick(int index, int remaining, int[] arr) {
        // base case: the picked numbers add up exactly to the target
        if (remaining == 0) {
            return true;
        }

        // base case: no numbers left to decide, and the target is not reached
        if (index == arr.length) {
            return false;
        }

        // not pick: leave arr[index] out
        boolean notPick = pickOrNotPick(index + 1, remaining, arr);

        // pick: only possible when arr[index] still fits in the remaining target
        boolean pick = false;
        if (arr[index] <= remaining) {
            pick = pickOrNotPick(index + 1, remaining - arr[index], arr);
        }

        return pick || notPick;
    }
}
```

### Time and space of Version 1

- Every number has two options, **pick** or **not pick**, so every call makes **2 branches**.
- There are `n` numbers with 2 options each, so `2 x 2 x ... (n times) = 2^n` calls. Time is **O(2^n)**, and space is **O(n)** for the waiting calls.

<details>
<summary><b>Why plain recursion is not enough here</b></summary>
<br>

On this question `n` can be up to about 200. `2^200` calls will never finish, so the plain recursion gets Time Limit Exceeded. Many calls repeat the same `(index, remaining)`, which is why the memo makes it `n x sum`. Writing the same idea as a table is the DP version, which comes later in the DP playlist.

</details>

<details>
<summary><b>Version 2: Add a memo (top-down DP)</b></summary>
<br>

The pick / not pick logic stays the same. We only stop the recursion from solving the same question again and again. The same `(index, remaining)` can be reached through different pick / not pick paths, and its answer never changes. So we solve it once and keep the answer.

For that we add a `memo` table with one cell for every `(index, remaining)`, because those two are the only things that change from call to call. `index` goes from `0` to `n - 1` and `remaining` goes from `0` to `sum`, so the table is `n` rows by `sum + 1` columns: `new Boolean[n][sum + 1]`. It is `Boolean` and not `boolean` so that an empty cell (`null`) can mean "not solved yet".

The function then gets two small additions. Before doing any work, if the cell already has an answer, return it. After working out `pick || notPick`, save it in the cell. Now every cell is solved only once, so the time drops from `2^n` to `n x sum`.

```java
class Solution {
    public boolean isSubsetSum(int[] arr, int sum) {
        int n = arr.length;

        // memo[index][remaining] remembers the answer of a state we already solved
        Boolean[][] memo = new Boolean[n][sum + 1];

        return pickOrNotPick(0, sum, arr, memo);
    }

    private boolean pickOrNotPick(int index, int remaining, int[] arr, Boolean[][] memo) {
        // base case: the picked numbers add up exactly to the target
        if (remaining == 0) {
            return true;
        }

        // base case: no numbers left to decide, and the target is not reached
        if (index == arr.length) {
            return false;
        }

        // we already solved this exact state
        if (memo[index][remaining] != null) {
            return memo[index][remaining];
        }

        // not pick: leave arr[index] out
        boolean notPick = pickOrNotPick(index + 1, remaining, arr, memo);

        // pick: only possible when arr[index] still fits in the remaining target
        boolean pick = false;
        if (arr[index] <= remaining) {
            pick = pickOrNotPick(index + 1, remaining - arr[index], arr, memo);
        }

        memo[index][remaining] = pick || notPick;
        return memo[index][remaining];
    }
}
```

**Time and space:** a state is `(index, remaining)`, where `index` has `n` values and `remaining` has `sum + 1` values. Each state is solved only once, so time is **O(n x sum)**. The `memo` table takes **O(n x sum)** space, plus **O(n)** for the waiting calls.

</details>

<details>
<summary><b>Version 3: Bottom-up DP (table)</b></summary>
<br>

Now we remove the recursion. The memo version fills the same cells, but through calls that wait on each other. The table fills them with loops, smallest first, so nothing waits and there is no stack space.

Every part of the recursion has a place in the table:

| In the recursion | In the table |
| --- | --- |
| `remaining == 0` returns `true` | `dp[i][0] = true` for every `i` |
| `index == n` with `remaining != 0` returns `false` | row `0` (no numbers) is `false` for every `target` above `0`, which is the default |
| not pick: `pickOrNotPick(index + 1, remaining)` | `dp[i - 1][target]` |
| pick: `pickOrNotPick(index + 1, remaining - arr[index])` | `dp[i - 1][target - number]` |

The table has `n + 1` rows, because row `i` means "using the first `i` numbers" and we also need row `0` for "no numbers". It has `sum + 1` columns for the targets `0` to `sum`. So it is `new boolean[n + 1][sum + 1]`. We fill it row by row, because row `i` needs row `i - 1` to be ready. The recursion moved forward with `index + 1` and the table looks back at the previous row, but the pick / not pick choice is the same.

**Meaning of a cell:** `dp[i][target]` is `true` if some subset of the **first `i` numbers** adds up to `target`.

**Base case:** `dp[i][0] = true` for every `i`, because picking nothing gives `0`.

**Filling a cell** is the same pick / not pick choice:
- **Not pick** the `i`-th number: the answer is the same as with one number less, `dp[i - 1][target]`.
- **Pick** the `i`-th number (only if it fits in `target`): we still need `target - number` from the first `i - 1` numbers, `dp[i - 1][target - number]`.
- `dp[i][target] = pick || notPick`. The answer is `dp[n][sum]`.

```java
class Solution {
    public boolean isSubsetSum(int[] arr, int sum) {
        int n = arr.length;

        // dp[i][target] is true if some subset of the first i numbers adds up to target
        boolean[][] dp = new boolean[n + 1][sum + 1];

        // with any numbers, a target of 0 is always possible by picking nothing
        for (int i = 0; i <= n; i++) {
            dp[i][0] = true;
        }

        for (int i = 1; i <= n; i++) {
            int number = arr[i - 1];

            for (int target = 1; target <= sum; target++) {
                // not pick: the answer is the same as without this number
                boolean notPick = dp[i - 1][target];

                // pick: only possible when the number fits in the target
                boolean pick = false;
                if (number <= target) {
                    pick = dp[i - 1][target - number];
                }

                dp[i][target] = pick || notPick;
            }
        }

        return dp[n][sum];
    }
}
```

**Time and space:** the table has `n + 1` rows and `sum + 1` columns, and each cell takes O(1), so time is **O(n x sum)** and space is **O(n x sum)**. There are no waiting calls.

</details>

<details>
<summary><b>Version 4: Space-optimized DP (best)</b></summary>
<br>

Look at the table again: row `i` only uses row `i - 1`. Older rows are never used again, so we do not need to keep all `n` rows. One row is enough. We reuse it for every number: a cell first holds the answer without this number (not pick), and then we update it to `pick || notPick`. So the `n + 1` by `sum + 1` table becomes one array of `sum + 1`, and the space drops to O(sum).

The loop stops at `target >= number`, because for a smaller target the number does not fit and only not pick is possible, so the cell stays as it is. That replaces the `if (number <= target)` check.

**One catch:** go over `target` from **big to small**. A cell reads `dp[target - number]`, a smaller target. If we went small to big, that smaller cell would already be updated for this same number, and we would pick the same number twice. Going big to small keeps it holding the value from the previous number.

```java
class Solution {
    public boolean isSubsetSum(int[] arr, int sum) {
        // dp[target] is true if some subset of the numbers seen so far adds up to target
        boolean[] dp = new boolean[sum + 1];

        // picking nothing always gives 0
        dp[0] = true;

        for (int number : arr) {
            // go from big targets to small, so dp[target - number] still belongs to the previous number
            for (int target = sum; target >= number; target--) {
                boolean notPick = dp[target];
                boolean pick = dp[target - number];
                dp[target] = pick || notPick;
            }
        }

        return dp[sum];
    }
}
```

**Time and space:** the same `n x sum` cells are computed, so time is **O(n x sum)**. We keep one row, so space is **O(sum)**.

</details>
