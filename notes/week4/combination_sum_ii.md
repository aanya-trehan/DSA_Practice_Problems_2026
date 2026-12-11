# Combination Sum II

**Link:** [Combination Sum II (LeetCode 40)](https://leetcode.com/problems/combination-sum-ii/)

**Pattern:** Take / Not-Take Recursion (Backtracking)

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Take_/_Not--Take_Backtracking-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(2%5En_%C3%97_k)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(k_%C3%97_x)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** It is [Combination Sum](combination_sum.md) with **two changes**: each number is used **only once**, and the array can have **duplicates**. Take goes to `index + 1`, and **not take skips every copy of that number**.

## The Question

Given an array `candidates` (it can have duplicates) and a `target`, find all **unique combinations** whose sum equals the target. Each number can be used **only once**.

> Example: `candidates = [10, 1, 2, 7, 6, 1, 5], target = 8` gives `[[1, 1, 6], [1, 2, 5], [1, 7], [2, 6]]`

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `candidates = [1, 1, 2]` and `target = 3`.

1. **Start from Combination Sum.** Same take / not take, same base cases, same undo and copy.
2. **Each number is used once.** After we take `candidates[index]`, the next call goes to `index + 1`, not `index`.
3. **The new problem is duplicates.** The two `1`s are different positions. If we take the first `1` we build `[1, 2]`. If we not take the first `1` and take the second `1`, we build `[1, 2]` again. The answer must have it only once.
4. **Sort first.** Equal numbers now sit next to each other.
5. **Fix: when we not take a number, we not take all its copies.** Not take jumps to the first index with a **different** number. Now only the first `1` can start a combination with `1`, and the second `1` can only be taken after the first one is taken.
6. **Walk it.** Take the first `1` (need 2), take the second `1` (need 1), then `2 > 1`, dead end. Back: not take the second `1`, jump to `2`, take it, `remaining == 0`, save `[1, 2]`. Back at the start: not take the first `1`, and jump over **both** `1`s to `2`. Take it (need 1): dead end. The answer is `[[1, 2]]`.

</details>

## What Changes from Combination Sum

| | Combination Sum | Combination Sum II |
| --- | --- | --- |
| Candidates | distinct | can have duplicates |
| Use of a number | any number of times | once |
| Take goes to | `index` | `index + 1` |
| Not take goes to | `index + 1` | the next index with a different number |
| Extra step | none | sort first |

## Ways to Solve It

| Approach | Idea | Time | Space |
| --- | --- | --- | --- |
| **Take / not take recursion** | **Take goes to `index + 1`; not take skips every copy of the number.** | **O(2^n x k)** | **O(k x x)** |
| For loop with sorting | Same recursion as a loop, skip a duplicate at the same level, stop early when a number is too big. | O(2^n x k), fewer calls | O(k x x) |

`k` is the average length of a combination and `x` is the number of combinations.

## Version 1: Take / not take

```java
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();

        // sorted, so equal numbers sit next to each other
        Arrays.sort(candidates);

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

        // take: only if it fits, and go to index + 1 because each number is used once
        if (candidates[index] <= remaining) {
            current.add(candidates[index]);
            takeOrNotTake(index + 1, remaining - candidates[index], candidates, current, result);

            // undo the take
            current.remove(current.size() - 1);
        }

        // not take: skip every copy of this number, so the same combination is not built twice
        int next = index + 1;
        while (next < candidates.length && candidates[next] == candidates[index]) {
            next++;
        }
        takeOrNotTake(next, remaining, candidates, current, result);
    }
}
```

### Time and space of Version 1

**Time**
- Each number has two options, **take** or **not take**, so every call makes **2 branches**.
- There are `n` numbers with 2 options each, so `2 x 2 x ... (n times) = 2^n` at most. Each saved combination is copied, which takes about `k` (its length). So the time is roughly **O(2^n x k)**.

**Space**
- The recursion goes at most `n` calls deep, and `current` holds at most `n` numbers, so **O(n)**. If we count the answer, it is **O(k x x)**, where `x` is the number of combinations.

<details>
<summary><b>Version 2: For loop with sorting</b></summary>
<br>

The same recursion as a loop, like in Combination Sum. Two changes from that loop: pass `i + 1` for the take call, and skip a duplicate at the same level.

```java
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();

        // sorted, so equal numbers sit next to each other and big numbers come last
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

        for (int i = start; i < candidates.length; i++) {
            // too big, and so is everything after it
            if (candidates[i] > remaining) {
                break;
            }

            // same number as the one before it at this level: its combinations are already made
            if (i > start && candidates[i] == candidates[i - 1]) {
                continue;
            }

            current.add(candidates[i]);

            // i + 1, because each number can be used only once
            collect(i + 1, remaining - candidates[i], candidates, current, result);

            // undo the take
            current.remove(current.size() - 1);
        }
    }
}
```

<details>
<summary><b>Why <code>i > start</code> and not <code>i > 0</code>?</b></summary>
<br>

The skip is only for a duplicate **at the same level**, that is, a number that would **start** a combination in the same loop. The same number deeper in the path is fine, because it is a different position inside one combination.

```text
candidates = [1, 1, 2], target = 4

i > start : at the first level the second 1 is skipped, but [1, 1, 2] is still found (take the first 1, then the second 1 one level down, then 2)
i > 0     : would also skip the second 1 one level down, and we would lose [1, 1, 2]
```

**Remember:** `i > start` means "the same number was already used to start this level".

</details>

</details>
