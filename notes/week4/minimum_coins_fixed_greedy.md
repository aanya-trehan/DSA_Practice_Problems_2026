# Minimum Coins to Make Sum: Fixed Coins (Greedy)

**Question Link:** [GeeksforGeeks - Greedy Algorithm to find Minimum number of Coins](https://www.geeksforgeeks.org/dsa/greedy-algorithm-to-find-minimum-number-of-coins/) | [takeUforward - Minimum Number of Coins](https://takeuforward.org/blogs/data-structure-and-algorithm/greedy/minimum-number-of-coins)

**Pattern:** Greedy by Sorting

![Easy](https://img.shields.io/badge/Level-Easy-22c55e?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Greedy_by_Sorting-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(1)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** Sort the coins and take the **biggest coin that fits**, as many times as it fits, then the next smaller coin. For coin sets like 1, 2, 5, 10 that gives the fewest coins.

## The Question

You have an unlimited supply of coins of standard values, like 1, 2, 5 and 10. Given the coins and an amount `V`, return the **minimum number of coins** that make exactly `V`, or `-1` if it cannot be made.

> Example: `coins = [1, 2, 5, 10]`, `V = 39` gives `6` (three 10s, one 5 and two 2s)
>
> Example: `coins = [2, 6]`, `V = 7` gives `-1`

For coins that can be anything, see [Minimum Coins: Any Coins (DP)](minimum_coins_any_dp.md).

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `coins = [1, 2, 5, 10]` and `V = 39`.

1. **Picture it.** Coins 1, 2, 5 and 10, as many of each as we want. We need 39 with the fewest coins.
2. **Start simple.** Try every coin at every step: the first coin could be 1, 2, 5 or 10, leaving 38, 37, 34 or 29, and each of those splits again. The same amounts come up again and again, so this is far too slow.
3. **Notice the waste.** A big coin does the work of many small ones. One 10 replaces ten 1s. So we want big coins as much as possible.
4. **Biggest coin first.** 39 holds three 10s (30), and 9 is left. 9 holds one 5, and 4 is left. 4 holds two 2s, and nothing is left. That is 3 + 1 + 2 = 6 coins. This is why we sort and start with the biggest: going smallest first, the coin 1 would take all 39 as 39 coins.
5. **Division and remainder.** For a coin, `V / coin` is how many fit and `V % coin` is what is left. For the coin 10: `39 / 10 = 3`, `39 % 10 = 9`.
6. **When it cannot be made.** After the last coin, if something is still left, the coins cannot make `V`. Example: `coins = [2, 6]`, `V = 7`. The coin 6 fits once and leaves 1. The coin 2 does not fit. 1 is left, so the answer is `-1`. With the coin 1 in the list, nothing is ever left.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Recursion | Try every coin that fits, solve what is left, keep the smallest. | Correct, but repeats the same amounts. | Exponential | O(V) |
| **Sort, biggest coin first (best)** | **Take as many of the biggest coin as fit, then the next one.** | **One sort and one pass.** | **O(n log n)** | **O(1)** |

Here `n` is the number of coins.

## Best Idea: Sort, biggest coin first

Sort the coins and go from the biggest to the smallest. For each coin, take `V / coin` of them and keep `V % coin` as what is left. If anything is left at the end, return `-1`.

> [!TIP]
> **Why is it safe?** With the coins 1, 2, 5, 10, small coins can always be swapped for a bigger one that uses fewer coins:
> - two 1s can be swapped for one 2
> - two 2s and a 1 can be swapped for one 5
> - two 5s can be swapped for one 10
>
> So a best answer uses only a few small coins, and the big coins carry the rest.

<details>
<summary><b>Does biggest first always work?</b></summary>
<br>

No, only for standard coins like these. Two ways it breaks:
- **A wrong count.** Coins `[1, 3, 4]` and `V = 6`. Biggest first gives 4 + 1 + 1, which is 3 coins. But 3 + 3 is only 2 coins.
- **A wrong `-1`.** Coins `[3, 5]` and `V = 6`. Biggest first takes the 5 and is left with 1, so it says `-1`. But 3 + 3 makes 6.

When the coins can be anything, we need DP: see [Minimum Coins: Any Coins (DP)](minimum_coins_any_dp.md).

</details>

## The Logic

1. Sort the coins, smallest first, so the biggest is at the end
2. Set `count = 0`
3. Go through the coins from the biggest to the smallest: add `V / coin` to `count`, then set `V = V % coin`
4. If `V` is `0`, return `count`. Otherwise return `-1`

Example: `coins = [1, 2, 5, 10]`, `V = 39`. The coin 10 fits 3 times and leaves 9. The coin 5 fits once and leaves 4. The coin 2 fits twice and leaves 0. `count = 3 + 1 + 2 = 6`.

## Code (Java)

```java
class Solution {
    public int minCoins(int[] coins, int V) {
        // sort the coins, smallest first, so the biggest is at the end
        Arrays.sort(coins);

        // count = number of coins used so far
        int count = 0;

        // go through the coins from the biggest to the smallest
        for (int i = coins.length - 1; i >= 0; i--) {
            // use as many of this coin as fit, then keep what is left
            count += V / coins[i];
            V = V % coins[i];
        }

        // something is left: these coins cannot make V exactly
        return V == 0 ? count : -1;
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input: `coins = [1, 2, 5, 10]`, `V = 39`

| Coin | `V` before | Coins used (`V / coin`) | `V` after (`V % coin`) | `count` |
| --- | --- | --- | --- | --- |
| 10 | 39 | 3 | 9 | 3 |
| 5 | 9 | 1 | 4 | 4 |
| 2 | 4 | 2 | 0 | 6 |
| 1 | 0 | 0 | 0 | 6 |

Answer: `6`. Another example: `V = 121`. The coin 10 fits 12 times and leaves 1. The coins 5 and 2 fit 0 times. The coin 1 fits once. The answer is 12 + 1 = `13`.

The `-1` example: `coins = [2, 6]`, `V = 7`.

| Coin | `V` before | Coins used | `V` after | `count` |
| --- | --- | --- | --- | --- |
| 6 | 7 | 1 | 1 | 1 |
| 2 | 1 | 0 | 1 | 1 |

`V` is 1 at the end, not 0, so the answer is `-1`.

</details>

<details>
<summary><b>Other ways to write it when the coins are always 1, 2, 5, 10</b></summary>
<br>

The coins never change, so the sort and the `-1` are not needed. A loop over the four coins is enough:

```java
static int findMin(int n) {
    // the coins, biggest first
    int[] coins = {10, 5, 2, 1};

    // count = number of coins used so far
    int count = 0;

    // go through the coins, biggest first
    for (int coin : coins) {
        // use as many of this coin as fit, then keep what is left
        count += n / coin;
        n = n % coin;
    }

    return count;
}
```

The same idea as recursion: take as many of the biggest coin as fit, then solve the rest with the next smaller coin. The coins are in an array from smallest to biggest, and `i` is the coin we are looking at.

```java
static int getMin(int n, int[] coins, int i) {
    // nothing left to make, or no coins left
    if (n == 0 || i < 0) return 0;

    // coins of this value that fit, then the rest with the next smaller coin
    return n / coins[i] + getMin(n % coins[i], coins, i - 1);
}
```

Start it with `getMin(39, new int[]{1, 2, 5, 10}, 3)`. It goes `3 + getMin(9, ..., 2)`, then `1 + getMin(4, ..., 1)`, then `2 + getMin(0, ..., 0)`, which is `0`. Total: `3 + 1 + 2 = 6`. With four fixed coins both ways take O(1) time and space.

</details>

## Complexity

| Time | Extra space |
| --- | --- |
| O(n log n): sorting the `n` coins, then one pass over them. With the four fixed coins this is O(1). | O(1): only `count` and `V` |
