# Fractional Knapsack

**Question Link:** [GeeksforGeeks - Fractional Knapsack](https://www.geeksforgeeks.org/fractional-knapsack-problem/)

**Pattern:** Greedy by Sorting

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Greedy_by_Sorting-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(n)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** The bag has limited room, so pick items by **value per weight**, best deal first. Take whole items while they fit, then take just the part of the next item that fills the bag.

## The Question

You are given `n` items. Item `i` has a value `val[i]` and a weight `wt[i]`. The bag holds at most `cap` weight. You can take a whole item or only a **part** of it, and a part gives the same share of the value. Return the **maximum total value**. The answer can be a decimal.

> Example: `val = [100, 60, 100, 200]`, `wt = [20, 10, 50, 50]`, `cap = 90` gives `380`

<details>
<summary><b>How to think about it</b></summary>
<br>

The items as (value, weight) are (100, 20), (60, 10), (100, 50), (200, 50).

1. **Picture it.** Four items and a bag that holds 90. Half of an item gives half of its value. We want the most value in the bag.
2. **Start simple.** Try every order of picking items and keep the best. With 4 items that is 24 orders, and it explodes with more items. Far too slow.
3. **Biggest value first?** Change the last item to (200, 90). Taking it fills the whole bag, so the total is only 200. The other three items weigh 80 together and give 260. A big value can use up too much room.
4. **What really matters.** Room is limited, so we want the most value for **each unit of weight**: value divided by weight. Our items give 5, 6, 2 and 4.
5. **Best deal first.** (60, 10) gives 60 and leaves room 80. Then (100, 20) gives 160 total and leaves 60. Then (200, 50) gives 360 total and leaves 10. The last item weighs 50 but only 10 is left, so we take 10 of its 50. That is 100 / 50 * 10 = 20. Total: 380.
6. **The algorithm falls out.** Sort by value per weight, highest first. Walk through once. If the whole item fits, take it. If not, take the part that fits and stop. Two items with the same value per weight can go in any order.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Brute force | Try every order of the items, keep the best. | Far too slow. | O(n! * n) | O(n) |
| **Sort by value per weight (best)** | **Best deal first. Take whole items, then a part of the last one.** | **One sort and one pass.** | **O(n log n)** | **O(n)** |

## Best Idea: Sort by value per weight

Sort the items so the best value-for-room comes first, then fill the bag from the front. Take every item that fits completely. For the first one that does not fit, take only the part that fills the bag.

> [!TIP]
> **Why is it safe?**
> - Room is what we are short of. Giving room to a worse deal while a better deal is waiting can only lose value.
> - Because parts are allowed, the last item fills the leftover room exactly. No room is wasted.

<details>
<summary><b>Why not pick the biggest value first?</b></summary>
<br>

Take `val = [100, 60, 100, 200]`, `wt = [20, 10, 50, 90]`, `cap = 90`. The biggest value is the item (200, 90). It fills the bag, so the total is 200. But (100, 20), (60, 10) and (100, 50) weigh 80 and give 260. Sorting by value per weight does even better: about 293.33.

</details>

## The Logic

1. For every item, find its deal `val / wt` and keep its position
2. Sort these by deal, highest first
3. Walk through them with `cap` as the room left:
   - the whole item fits: take it (`totalValue += val`, `cap -= wt`)
   - otherwise take a part: its deal times the room left (`deal * cap`), then stop because the bag is full
4. Return `totalValue`

Example: the deals of positions 0, 1, 2, 3 are 5, 6, 2, 4. Best first: positions 1, 0, 3, 2. Take 60, then 100, then 200, and 10 room is left. Position 2 weighs 50 and has deal 2, so we take `2 * 10 = 20`. Total 380.

## Code (Java)

```java
class Solution {
    public double fractionalKnapsack(int[] val, int[] wt, long cap) {
        int n = val.length;

        // each row is {value per weight, position of the item}
        double[][] deals = new double[n][2];
        for (int i = 0; i < n; i++) {
            deals[i][0] = (double) val[i] / wt[i];
            deals[i][1] = i;
        }

        // sort by value per weight, highest first
        Arrays.sort(deals, (a, b) -> Double.compare(b[0], a[0]));

        // totalValue = value in the bag so far
        double totalValue = 0.0;

        // go through the items, best deal first
        for (double[] deal : deals) {
            int i = (int) deal[1];

            // the whole item fits: take all of it
            if (wt[i] <= cap) {
                totalValue += val[i];
                cap -= wt[i];
            }
            // only a part fits: its deal times the room left, then stop
            else {
                totalValue += deal[0] * cap;
                break;
            }
        }

        // keep 6 decimal places
        return Math.round(totalValue * 1e6) / 1e6;
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input: `val = [100, 60, 100, 200]`, `wt = [20, 10, 50, 50]`, `cap = 90`. The deals are 5, 6, 2, 4, so the order is positions 1, 0, 3, 2.

| Position `i` | Check | `totalValue` | `cap` |
| --- | --- | --- | --- |
| 1 | 10 <= 90, take all | 60 | 80 |
| 0 | 20 <= 80, take all | 160 | 60 |
| 3 | 50 <= 60, take all | 360 | 10 |
| 2 | 50 > 10, take a part: `2 * 10 = 20` | 380 | 0 |

Answer: `380.0`

</details>

<details>
<summary><b>How the comparator works</b></summary>
<br>

`Arrays.sort` asks the comparator the same question again and again: for two rows `a` and `b`, which goes first? It answers with a number, and only the sign matters.

| Returns | Meaning |
| --- | --- |
| negative | `a` goes before `b` |
| positive | `b` goes before `a` |
| zero | a tie, any order |

- A row is `{deal, position}`, so `a[0]` is the deal of `a`.
- We want the highest deal first, so `b` comes first inside `Double.compare(b[0], a[0])`. Check: `a` has deal 5, `b` has deal 6. `Double.compare(6, 5)` is positive, so `b` goes first. Correct.
- Why not `b[0] - a[0]`? A comparator must return an `int`, so `0.5` would turn into `0` and look like a tie. `Double.compare` keeps the sign of decimals.
- For whole numbers, `a - b` sorts smallest first and `b - a` sorts biggest first.
- The array is `double[][]` so each row can hold the decimal deal. The position is stored as a double too, which is why we write `(int) deal[1]` to get it back.

</details>

<details>
<summary><b>The math: deal[0] * cap</b></summary>
<br>

This line runs when only a part of the last item fits.

1. `deal[0]` is the value of **one unit of weight** of this item. For (100, 50) that is `100 / 50 = 2`.
2. `cap` is the room left, 10.
3. 10 units of room, each worth 2, give `2 * 10 = 20`.

Another way to see it: with 10 room left and weight 50, we take `10 / 50 = 0.2` of the item, one fifth. One fifth of the value 100 is `0.2 * 100 = 20`. Same answer, so `deal[0] * cap` is the same as `val[i] * (cap / wt[i])`. Another example: item (90, 30) with `cap = 12`. The deal is 3, so `3 * 12 = 36`.

**Why `(double)`.** It is in the deal line, `(double) val[i] / wt[i]`. Dividing two whole numbers in Java drops the decimals. (100, 30) really has deal 3.33 and (39, 10) has 3.9, but with whole numbers both become `3`, look tied, and the sort order is a guess. The `deal[0] * cap` line needs no cast, because `deal[0]` is already a decimal.

**Why `break`.** The part we took fills all the room, so the bag is full.

**The last line.** It keeps 6 decimal places, so `293.33333333333337` becomes `293.333333`. The answer is the same, only tidier.

</details>

<details>
<summary><b>Follow-up: which items and how much of each?</b></summary>
<br>

The interviewer may ask which items you took. Write down the fraction for each position: `1.0` is all of it, `0.0` is none. It comes out in the original order for free, because each row remembers its position.

```java
public double[] takenFraction(int[] val, int[] wt, long cap) {
    int n = val.length;

    // each row is {value per weight, position of the item}
    double[][] deals = new double[n][2];
    for (int i = 0; i < n; i++) {
        deals[i][0] = (double) val[i] / wt[i];
        deals[i][1] = i;
    }

    // sort by value per weight, highest first
    Arrays.sort(deals, (a, b) -> Double.compare(b[0], a[0]));

    // taken[i] = the fraction of item i in the bag
    double[] taken = new double[n];

    for (double[] deal : deals) {
        int i = (int) deal[1];

        // the whole item fits: take all of it
        if (wt[i] <= cap) {
            taken[i] = 1.0;
            cap -= wt[i];
        }
        // only a part fits: take that fraction, then stop
        else {
            taken[i] = (double) cap / wt[i];
            break;
        }
    }
    return taken;
}
```

For the main example this returns `[1.0, 1.0, 0.2, 1.0]`. The third item is taken one fifth, which is 10 of its 50 weight.

</details>

## Complexity

| Approach | Time | Extra space |
| --- | --- | --- |
| Brute force | O(n! * n): every order is tried | O(n) |
| Sort by value per weight | O(n log n): the sort, then one O(n) pass | O(n): the `deals` array |
