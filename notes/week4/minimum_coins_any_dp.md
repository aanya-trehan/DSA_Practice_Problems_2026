# Minimum Coins to Make Sum: Any Coins (DP)

**Question Link:** [LeetCode 322 - Coin Change](https://leetcode.com/problems/coin-change/)

**Pattern:** Dynamic Programming

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Dynamic_Programming-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(amount_x_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(amount)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** The best way to make an amount `a` ends with one coin, and the rest is a smaller amount whose best answer we already know. Fill in the answers from 0 up to the target.

## The Question

You are given an array `coins` of coin values (any values) and an `amount`. You have an unlimited supply of each coin. Return the **fewest coins** that make exactly `amount`, or `-1` if it cannot be made.

> Example: `coins = [1, 3, 4]`, `amount = 6` gives `2` (3 + 3)

For fixed coins like 1, 2, 5, 10, where biggest first works, see [Minimum Coins: Fixed Coins (Greedy)](minimum_coins_fixed_greedy.md).

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `coins = [1, 3, 4]` and `amount = 6`.

1. **Picture it.** Make 6 using the values 1, 3 and 4, as many as we like, with the fewest coins.
2. **Biggest first?** 4 + 1 + 1 is 3 coins. But 3 + 3 is only 2 coins. So greedy breaks when the coins can be anything.
3. **Try everything.** The last coin to make 6 could be 1, 3 or 4, leaving 5, 3 or 2 to make. Each of those splits the same way again. The same small amounts (1, 2 and 3) come up again and again, so we do a lot of repeated work.
4. **Remember the small answers.** The best for 0 is 0 coins. Then for 1: 1 coin. For 2: 2 coins (1 + 1). For 3: 1 coin. For 4: 1 coin. For 5: one coin plus the best of what is left: `1 + best(4) = 2`, `1 + best(2) = 3`, `1 + best(1) = 2`, so 2 coins. For 6: `1 + best(5) = 3`, `1 + best(3) = 2`, `1 + best(2) = 3`, so 2 coins.
5. **The algorithm falls out.** Make a list `dp` where `dp[a]` is the fewest coins for amount `a`. Fill it from 1 up to `amount`: for each coin that fits, try `dp[a - coin] + 1` and keep the smallest.
6. **Not possible.** If no coin ever leads to a made amount, `dp[a]` keeps a huge starting value. At the end, a huge value means `-1`. Example: `coins = [2]`, `amount = 3` gives `-1`.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Greedy | Take the biggest coin that fits. | Wrong: `[1, 3, 4]` and 6 gives 3 coins, not 2. | O(n log n) | O(1) |
| Recursion | Try every coin as the last coin, for every amount. | Correct, but repeats the same work. | Exponential | O(amount) |
| **DP, bottom-up (best)** | **Fill `dp[0..amount]`, each from the smaller answers.** | **Every amount is solved once.** | **O(amount * n)** | **O(amount)** |

Here `n` is the number of coins.

## Best Idea: DP, bottom-up

`dp[a]` is the fewest coins to make `a`. We know `dp[0] = 0`. For every `a` from 1 up to `amount`, try each coin that fits: using it costs one coin plus `dp[a - coin]`. Keep the smallest.

> [!TIP]
> **Why does it work?**
> - Whatever the best way to make `a` is, it has a last coin. Take that coin away and what is left is a smaller amount, made in the best way too.
> - Because we go from small amounts to big ones, `dp[a - coin]` is already filled when we need it.

## The Logic

1. Make `dp` with `amount + 1` entries, all set to `amount + 1` (meaning "not possible yet")
2. Set `dp[0] = 0`
3. For each amount `a` from 1 to `amount`: for each `coin` with `coin <= a`, set `dp[a] = min(dp[a], dp[a - coin] + 1)`
4. If `dp[amount]` is still `amount + 1`, return `-1`. Otherwise return `dp[amount]`

Example: `coins = [1, 3, 4]`. `dp[3]` tries the coin 1 (`dp[2] + 1 = 3`) and the coin 3 (`dp[0] + 1 = 1`), so `dp[3] = 1`.

## Code (Java)

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        // dp[a] = fewest coins to make amount a, amount + 1 means "not possible"
        int[] dp = new int[amount + 1];
        Arrays.fill(dp, amount + 1);

        // zero coins are needed to make 0
        dp[0] = 0;

        // build the answers for 1, 2, 3, ... up to amount
        for (int a = 1; a <= amount; a++) {
            // try each coin as the last coin
            for (int coin : coins) {
                // the coin fits: one coin plus the best answer for what is left
                if (coin <= a) {
                    dp[a] = Math.min(dp[a], dp[a - coin] + 1);
                }
            }
        }

        // still amount + 1 means no combination works
        return dp[amount] > amount ? -1 : dp[amount];
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input: `coins = [1, 3, 4]`, `amount = 6`

| `a` | Tries: coin gives `dp[a - coin] + 1` | `dp[a]` |
| --- | --- | --- |
| 0 | start value | 0 |
| 1 | 1: `dp[0] + 1 = 1` | 1 |
| 2 | 1: `dp[1] + 1 = 2` | 2 |
| 3 | 1: `dp[2] + 1 = 3`, 3: `dp[0] + 1 = 1` | 1 |
| 4 | 1: `dp[3] + 1 = 2`, 3: `dp[1] + 1 = 2`, 4: `dp[0] + 1 = 1` | 1 |
| 5 | 1: `dp[4] + 1 = 2`, 3: `dp[2] + 1 = 3`, 4: `dp[1] + 1 = 2` | 2 |
| 6 | 1: `dp[5] + 1 = 3`, 3: `dp[3] + 1 = 2`, 4: `dp[2] + 1 = 3` | 2 |

Answer: `2`

</details>

<details>
<summary><b>Why amount + 1, and why dp[0] = 0?</b></summary>
<br>

- The most coins we could ever need is `amount`, using only 1-coins. So `amount + 1` can never be a real answer, and it is a safe way to say "not possible". It also stays larger than any real answer when we take the smallest.
- `dp[0] = 0` because making 0 needs no coins. Without it, a coin that matches an amount exactly, like the coin 3 for amount 3, would have nothing to build on.
- Example of `-1`: `coins = [2]`, `amount = 3`. `dp[1]` stays `amount + 1 = 4` (no coin fits), and `dp[3]` tries the coin 2 and gets `dp[1] + 1 = 5`, which is not smaller than 4. So `dp[3] = 4`, which is bigger than 3, and the answer is `-1`.

</details>

## Complexity

| Time | Extra space |
| --- | --- |
| O(amount * n): each amount tries every coin | O(amount): the `dp` array |
