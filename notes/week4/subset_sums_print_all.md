# Subset Sums (Print All Sums)

**Pattern:** Pick / Not-Pick Recursion

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Pick_/_Not--Pick_Recursion-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(2%5En_%C3%97_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(2%5En)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** At every index decide **pick** or **not pick**, and carry the sum so far. When every index is decided, the sum you carry is the sum of one subset. Save it, then sort all the sums at the end.

## The Question

Given a list of `n` integers, print the **sum of every subset**, in **increasing order**.

> Example: `arr = [3, 1, 2]` gives `[0, 1, 2, 3, 3, 4, 5, 6]`

The empty subset counts, and its sum is `0`. A sum can repeat (here `3` comes from `[3]` and from `[1, 2]`), and every repeat is listed.

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `arr = [3, 1, 2]`, so `n = 3`.

1. **Write out every subset and its sum.** Pick nothing: sum `0`. Only 3: `3`. Only 1: `1`. Only 2: `2`. 3 and 1: `4`. 3 and 2: `5`. 1 and 2: `3`. All three: `6`.
2. **Sort them.** `0, 1, 2, 3, 3, 4, 5, 6`. That is the answer.
3. **Count the subsets.** There are 8, and for any `n` there are `2^n` subsets (`2^3 = 8`). So there are `2^n` sums to list, and the answer itself has `2^n` numbers.
4. **Brute force first.** Generate every subset, add up each one, sort. Generating all subsets is the power set, which uses bits (below). It costs `2^n x n`. This is the answer to give the interviewer first.
5. **Why that is not enough.** The interviewer wants the extra `n` gone. So think about how you built a subset: you looked at each index and decided to pick it or not. If you can make that decision for every index, you get a subset.
6. **Turn that into a function.** Stand at an index with a sum so far. Two calls: **pick** (sum grows by `arr[index]`, move to the next index) or **not pick** (sum stays, move to the next index).
7. **When to stop.** When the index goes beyond the last element, a decision is made for every element. The sum you hold is one subset sum. Save it.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Power set with bits | Loop `mask` from `0` to `2^n - 1`; bit `i` says whether index `i` is picked. | Builds each sum from scratch, the extra `n`. | O(2^n x n) | O(2^n) |
| **Pick / not pick recursion (best)** | **Carry the sum; at each index, pick (add it) or not pick.** | **Each sum comes out of the recursion, with no inner loop.** | **O(2^n)** to generate, plus sorting | **O(2^n)** |

### Version 1: Power set with bits (simple)

Every number from `0` to `2^n - 1` is a subset: if bit `i` of the number is `1`, index `i` is picked.

1. For each `mask` from `0` to `2^n - 1`, set `sum = 0`
2. For each index `i`, if bit `i` of `mask` is set, add `arr[i]` to `sum`
3. Save `sum`, and sort at the end

```java
class Solution {
    public ArrayList<Integer> subsetSums(ArrayList<Integer> arr, int n) {
        ArrayList<Integer> sums = new ArrayList<>();

        // there are 2^n subsets, one for every mask from 0 to 2^n - 1
        int total = 1 << n;

        for (int mask = 0; mask < total; mask++) {
            int sum = 0;

            for (int i = 0; i < n; i++) {
                // bit i of the mask says whether index i is picked
                boolean picked = (mask & (1 << i)) != 0;
                if (picked) {
                    sum += arr.get(i);
                }
            }

            sums.add(sum);
        }

        // the answer must be in increasing order
        Collections.sort(sums);
        return sums;
    }
}
```

## Best Idea: Pick or Not pick, carrying the sum

Instead of building each subset from scratch, walk through the indexes once and let the recursion carry the sum. Both choices are tried, so every subset is reached exactly once.

> [!TIP]
> **Why it is safe:**
> - Every subset is one path of pick / not pick decisions, and every path is tried.
> - The sum is a number passed into the next call, so each call has its own copy and nothing needs to be undone.
> - The index going beyond `n - 1` (so `index == n`) means every element has been decided.

## The Logic

1. Start at `index = 0` with `sum = 0`
2. If `index == n`: save `sum` and return
3. **Pick:** call for `index + 1` with `sum + arr[index]`
4. **Not pick:** call for `index + 1` with `sum` unchanged
5. After all calls finish, sort the saved sums and return them

Example: `arr = [3, 1, 2]`. Pick 3 (sum 3), pick 1 (sum 4), pick 2 (sum 6): the index is past the end, so save `6`. Back one step: not pick 2 (sum stays 4), save `4`. The other branches give `5, 3, 3, 1, 2, 0`. Sorted: `0, 1, 2, 3, 3, 4, 5, 6`.

## Code (Java)

```java
class Solution {
    public ArrayList<Integer> subsetSums(ArrayList<Integer> arr, int n) {
        // sums collects the sum of every subset
        ArrayList<Integer> sums = new ArrayList<>();

        // start at index 0 with sum 0 (nothing decided yet)
        pickOrNotPick(0, 0, arr, n, sums);

        // the answer must be in increasing order
        Collections.sort(sums);
        return sums;
    }

    private void pickOrNotPick(int index, int sum, ArrayList<Integer> arr, int n, ArrayList<Integer> sums) {
        // base case: decided for every index, so sum is the sum of one subset
        if (index == n) {
            sums.add(sum);
            return;
        }

        // pick arr[index]: the sum grows, move to the next index
        pickOrNotPick(index + 1, sum + arr.get(index), arr, n, sums);

        // not pick arr[index]: the sum stays the same, move to the next index
        pickOrNotPick(index + 1, sum, arr, n, sums);
    }
}
```

<details>
<summary><b>Recursion tree walkthrough</b></summary>
<br>

![Recursion tree for subset sums of [3, 1, 2]](images/subset_sum_recursion_tree.png)

Each box shows the sum carried so far. The left branch (pick) always runs first. When a call is finished, we go back and run the not-pick branch that was waiting.

Walkthrough for `arr = [3, 1, 2]`:

| Step | What happens | Sum | Saved |
| --- | --- | --- | --- |
| Start | at index 0, nothing decided | 0 | |
| Pick 3 | go to index 1 | 3 | |
| Pick 1 | go to index 2 | 4 | |
| Pick 2 | index is past the end (pick, pick, pick) | 6 | `6` |
| Back: not pick 2 | index is past the end (pick, pick, not pick) | 4 | `4` |
| Back to index 1: not pick 1 | go to index 2 | 3 | |
| Pick 2 | past the end (pick, not pick, pick) | 5 | `5` |
| Back: not pick 2 | past the end (pick, not pick, not pick) | 3 | `3` |
| Back to index 0: not pick 3 | go to index 1 | 0 | |
| Pick 1, pick 2 | past the end (not pick, pick, pick) | 3 | `3` |
| Pick 1, not pick 2 | past the end (not pick, pick, not pick) | 1 | `1` |
| Not pick 1, pick 2 | past the end (not pick, not pick, pick) | 2 | `2` |
| Not pick 1, not pick 2 | past the end (not pick, not pick, not pick) | 0 | `0` |

Saved in this order: `6, 4, 5, 3, 3, 1, 2, 0`. After sorting: `0, 1, 2, 3, 3, 4, 5, 6`.

</details>

<details>
<summary><b>Why does the problem's expected space of O(n) not work?</b></summary>
<br>

For any `n` there are `2^n` subsets, so there are `2^n` subset sums, and all of them must be returned. The answer alone takes `2^n` space, so O(n) space is not possible. The space is O(2^n).

</details>

<details>
<summary><b>Why is there no undo step here?</b></summary>
<br>

In the subsequences problem a shared **list** was built up, so each take had to be removed again. Here the carried value is a plain number (`sum`) passed into the next call. Each call gets its own copy, so the not-pick call still sees the old sum and there is nothing to remove.

</details>

## Complexity

**Time: how many calls?**

- Every number has two options: **pick** it or **not pick** it. So every call makes **2 branches**.
- There are `n` numbers, and each one has 2 options, so the recursion tree goes `n` levels deep and doubles at every level:

  `2 x 2 x 2 ... (n times) = 2^n`

- So there are `2^n` calls at the bottom (one per subset), and the time to build the sums is **O(2^n)**.
- Then we sort the `2^n` sums: **O(2^n x log 2^n)**, which is **O(2^n x n)**.

**Space:** the sums we save are `2^n` numbers, so **O(2^n)**. On top of that, the recursion waits `n` calls deep, which is **O(n)** of stack space.

| Approach | Time | Extra space |
| --- | --- | --- |
| Power set with bits | O(2^n x n) to build the sums, plus sorting | O(2^n) for the saved sums |
| Pick / not pick recursion | O(2^n) to build the sums, plus O(2^n x n) to sort them | O(2^n) for the saved sums, plus O(n) for the waiting calls |
