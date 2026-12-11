# Recursion on Subsequences (Print All Subsequences)

**Pattern:** Pick / Not-Pick Recursion

![Pattern](https://img.shields.io/badge/Pattern-Pick_/_Not--Pick_Recursion-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(2%5En_%C3%97_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(n)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** For every index you have two choices: **take** it or **not take** it. Take it (add), recurse, **undo** the take (remove), then not take it (recurse). This take / not take structure is the template for the problems that follow in this pattern.

## The Question

Given an array, print **all subsequences**.

A **subsequence** is any set of elements picked from the array **in the same order**, next to each other or not. A subarray is a subsequence that is contiguous, so every subarray is a subsequence, but not the other way round. The empty one counts too. An array of `n` elements has `2^n` subsequences.

> Example: `arr = [3, 1, 2]` gives `[3, 1, 2]`, `[3, 1]`, `[3, 2]`, `[3]`, `[1, 2]`, `[1]`, `[2]`, `[]` (8 of them, since `2^3 = 8`)
>
> `[3, 2]` is a subsequence (3 comes before 2 in the array). `[2, 3]` is not (the order is broken).

For how this relates to plain recursion and backtracking, see [Recursion Basics](recursion_basics.md).

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `arr = [3, 1, 2]`.

1. **Picture it.** Go through the array one index at a time. For each element you decide: put it in the subsequence, or leave it out.
2. **One subsequence is a pattern of decisions.** For `[3, 2]`: take 3, not take 1, take 2. For `[1, 2]`: not take 3, take 1, take 2. For `[3, 1, 2]`: take, take, take. For `[]`: not take, not take, not take.
3. **All 8 patterns.** Every combination of take (T) and not take (N) over 3 indexes gives exactly one subsequence:

| 3 | 1 | 2 | Subsequence |
| --- | --- | --- | --- |
| T | T | T | `[3, 1, 2]` |
| T | T | N | `[3, 1]` |
| T | N | T | `[3, 2]` |
| T | N | N | `[3]` |
| N | T | T | `[1, 2]` |
| N | T | N | `[1]` |
| N | N | T | `[2]` |
| N | N | N | `[]` |

4. **Turn that into a function.** The function is given an `index` and a list `current` holding what has been taken so far. At each index it makes both choices, one after the other.
5. **When to stop.** When `index` reaches `n`, a decision has been made for every element, so `current` is one finished subsequence. Save it and return.
6. **Why it is `2^n`.** Two choices at every index: `2 x 2 x 2 = 8` for `n = 3`.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Power set with bits | Loop `mask` from `0` to `2^n - 1`; bit `i` of `mask` says take or not take index `i`. | No recursion, but it does not build the take / not take habit. | O(2^n x n) | O(n) |
| **Pick / not-pick recursion (best)** | **At each index, take it and recurse, undo, then not take it and recurse.** | **The template for the pick / not-pick problems.** | **O(2^n x n)** | **O(n)** |

## Best Idea: Take, Undo, Not take

Keep one shared list `current`. At each index, add the element and recurse, then remove it so the list is back as it was, then recurse again without the element.

> [!TIP]
> **Why the undo?** `current` is one list shared by every call. The not-take branch must start from the list as it was **before** the take. Without the remove, the element stays in the list and the not-take branch prints a wrong subsequence.

## The Logic

1. Start at `index = 0` with an empty list `current`
2. If `index == n`: save a copy of `current` and return
3. **Take:** add `arr[index]` to `current`, then call for `index + 1`
4. **Undo:** remove the last element of `current`
5. **Not take:** call for `index + 1` (without adding anything)

Example: `arr = [3, 1, 2]`. Take 3, take 1, take 2 reaches the end and saves `[3, 1, 2]`. Undo 2, not take 2 reaches the end with `[3, 1]` and saves it. Going back and trying the other choice at each index gives the other 6.

## Code (Java)

```java
class Solution {
    public List<List<Integer>> subsequences(int[] arr) {
        // result collects every subsequence
        List<List<Integer>> result = new ArrayList<>();

        // start at index 0 with an empty subsequence
        takeOrNotTake(0, arr, new ArrayList<>(), result);
        return result;
    }

    private void takeOrNotTake(int index, int[] arr, List<Integer> current, List<List<Integer>> result) {
        // base case: decided for every index, so save a copy of this subsequence
        if (index == arr.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        // take arr[index], then decide for the next index
        current.add(arr[index]);
        takeOrNotTake(index + 1, arr, current, result);

        // undo the take, so current is back to what it was
        current.remove(current.size() - 1);

        // do not take arr[index], then decide for the next index
        takeOrNotTake(index + 1, arr, current, result);
    }
}
```

<details>
<summary><b>Recursion tree and dry run</b></summary>
<br>

![Recursion tree for [3, 1, 2]: take or not take at every index](images/subsequences_recursion_tree.png)

Each leaf is one subsequence. The function goes left (take) first, so the leaves are saved left to right.

Dry run, the first steps for `arr = [3, 1, 2]`:

| Call (`index`, `current`) | What happens |
| --- | --- |
| `(0, [])` | take 3, call `(1, [3])` |
| `(1, [3])` | take 1, call `(2, [3, 1])` |
| `(2, [3, 1])` | take 2, call `(3, [3, 1, 2])` |
| `(3, [3, 1, 2])` | `index == n`, save `[3, 1, 2]`, return |
| back in `(2, [3, 1])` | undo the 2, `current` is `[3, 1]` again, not take 2, call `(3, [3, 1])` |
| `(3, [3, 1])` | `index == n`, save `[3, 1]`, return |
| back in `(1, [3])` | undo the 1, `current` is `[3]` again, not take 1, call `(2, [3])` |
| `(2, [3])` | take 2, save `[3, 2]`, undo, not take 2, save `[3]` |
| back in `(0, [])` | undo the 3, `current` is `[]` again, not take 3, and the same happens for the other 4 |

Answer, in the order saved: `[3, 1, 2]`, `[3, 1]`, `[3, 2]`, `[3]`, `[1, 2]`, `[1]`, `[2]`, `[]`.

</details>

<details>
<summary><b>Why remove after the call?</b></summary>
<br>

Think of a trial room in a shop. You are wearing the first dress. To try the next one, you must **take the first one off** first. If you do not, you are wearing both.

The same happens here. Say the undo line is missing:
1. `(2, [3, 1])` takes 2, so `current` is `[3, 1, 2]`. Index 3 saves `[3, 1, 2]`. Correct.
2. Back in `(2, ...)`, the not-take call starts with `current` still `[3, 1, 2]`. It saves `[3, 1, 2]` again. **Wrong**, it should have saved `[3, 1]`.

With the remove, `current` is `[3, 1]` again before the not-take call, so the not-take branch really does not take the 2.

Because the take is always the **last** element added, the undo is just `current.remove(current.size() - 1)`.

</details>

<details>
<summary><b>Not take first instead of take first</b></summary>
<br>

The two choices can be written in either order. If the not-take call comes first and the take call (with its undo) comes second, the answer is the same set, in a different order: `[]`, `[2]`, `[1]`, `[1, 2]`, `[3]`, `[3, 2]`, `[3, 1]`, `[3, 1, 2]`. The empty subsequence is saved first, because not take, not take, not take is the first leaf reached.

If you print them, the empty one prints as a blank line, so print `{}` or `[]` when `current` is empty if you want it to show.

</details>

## Complexity

**Time: how many calls?**

- Every element has two options: **take** it or **not take** it. So every call makes **2 branches**.
- There are `n` elements, and each one has 2 options, so the recursion tree goes `n` levels deep and doubles at every level:

  `2 x 2 x 2 ... (n times) = 2^n`

- So there are `2^n` subsequences at the bottom. Copying or printing each one takes up to `n`, so the time is **O(2^n x n)**.

**Space:** the recursion goes `n` calls deep, and `current` holds at most `n` elements, so **O(n)** (the saved output is not counted).

| Time | Extra space |
| --- | --- |
| O(2^n x n) | O(n) |
