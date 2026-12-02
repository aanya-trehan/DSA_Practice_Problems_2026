# Reverse Pairs

**Question Link:** [LeetCode 493 - Reverse Pairs](https://leetcode.com/problems/reverse-pairs/)

**Pattern:** Merge Sort (count before merging). Builds on [Count Inversions](count_inversions.md)

![Hard](https://img.shields.io/badge/Level-Hard-red) ![Pattern](https://img.shields.io/badge/Pattern-Merge_Sort-blue) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-green) ![Space](https://img.shields.io/badge/Space-O(n)-green)

---

## The Question

You are given an array. Count the pairs `(i, j)` where `i < j` and the left number is **more than twice** the right number: `a[i] > 2 * a[j]`.

```
Input:  40 25 19 12 9 6 2
Output: 15
```

Check a few pairs:

- `(6, 2)` is a pair, because `6 > 2 * 2`.
- `(9, 2)`, `(12, 2)`, `(19, 2)`, `(25, 2)`, `(40, 2)` are pairs too.
- `(9, 6)` is **not** a pair, because `9` is not more than `12`.
- `(12, 6)` is **not** a pair, because `12` is not more than `12` (it must be strictly more).

Pairs for each left number: `40` has 5, `25` has 4, `19` has 3, `12` has 1, `9` has 1, `6` has 1. The total is `5 + 4 + 3 + 1 + 1 + 1 = 15`. We need only the **count**, not the pairs.

---

## Quick Revision

| Item | Value |
|------|-------|
| Brute force | Two loops, count when `a[i] > 2 * a[j]` |
| Optimal | Merge sort. **Count before the merge step**, then merge as normal |
| Why before | The halves must be sorted for the counting to work, and the merge changes the order |
| Counting | For each `i` in the left half, move `right` forward while `a[i] > 2 * a[right]`. Add `right - (mid + 1)` |
| `right` pointer | Never goes back. It only moves forward across all `i` |
| Overflow | Use `long`: `(long) a[i] > 2L * a[right]` |
| Time | `O(n log n)` |
| Space | `O(n)` temp array |

**Memory cue:** Same as Count Inversions, but the "bigger than" test is checked in a **separate loop before the merge**, because the merge order (smaller first) does not match the "twice" rule.

---

## Approach 1: Brute Force

**Idea**

1. Stand at every `i`.
2. Look at every number on its right.
3. If `a[i] > 2 * a[j]`, add 1.

**Code**

```java
class Solution {
    public int reversePairs(int[] a) {
        int n = a.length;
        // number of pairs found
        int count = 0;

        // stand at every number
        for (int i = 0; i < n; i++) {
            // look at every number on the right
            for (int j = i + 1; j < n; j++) {
                // long, so 2 * a[j] does not overflow
                if ((long) a[i] > 2L * a[j]) {
                    count++;
                }
            }
        }
        return count;
    }
}
```

> [!NOTE]
> **Complexity (brute):** Time about `O(n²)`. Space `O(1)`.

---

## Approach 2: Optimal (Merge Sort)

![Reverse Pairs count before every merge](../images/week2/reverse_pairs_merge_count.png)

### Step 1: Two sorted arrays first

Forget the original array. Say you have two arrays and both are sorted:

```
left  = 6 13 21 25
right = 1 2 3 4 5 9
```

How many pairs can you make where the left number is more than twice the right number?

### Why the Count Inversions trick does not work directly

In Count Inversions the rule was `left > right`. If `6 > 3`, then **every number after 6** is also bigger than 3, so all of them form a pair. We added them all at once.

Here the rule is `left > 2 * right`. Take `6` and `3`: `6 > 3`, but `6` is **not** more than `2 * 3`. So `6` does not pair with `3`. But `13`, `21` and `25` **do** pair with `3`. If we stopped at `6`, we would miss those. So we cannot say "if this one fails, the rest fail".

### What works: stand on each left number and ask who forms a pair

- `6`: `1` works (`6 > 2`), `2` works (`6 > 4`), `3` does not (`6 > 6` is false). So `6` pairs with `1, 2`: **2 pairs**.
- `13`: `1, 2, 3, 4, 5` work, `9` does not (`13 > 18` is false). **5 pairs**.
- `21`: `1, 2, 3, 4, 5, 9` all work? `21 > 18` yes. **6 pairs**.
- `25`: all 6 work. **6 pairs**.

### The speed up: reuse the same answers

If `1` and `2` pair with `6`, they also pair with `13`, `21` and `25`, because those are bigger than `6` and the left array is sorted. So the numbers that worked before **keep working**.

That means for the next left number, **do not start again from the first number**. Start from where the last one stopped.

- `6` stopped at `3` (the first one that failed).
- `13` starts checking from `3`. It passes `3, 4, 5` and stops at `9`.
- `21` starts from `9` and passes it.
- `25` starts at the end.

The `right` pointer only moves **forward**, never back. So this takes one pass over both arrays, which is linear.

### Step 2: Use merge sort to get sorted halves

The original array is not sorted. But merge sort keeps splitting it, and at every merge the left half and right half are sorted. That is exactly the case from Step 1.

**Important:** at every merge, first do the counting step, and **then** do the normal merge. They are two different steps. Do not mix them.

**Code**

```java
import java.util.*;

class Solution {
    public int reversePairs(int[] nums) {
        // sort the array and return the number of pairs found on the way
        return mergeSort(nums, 0, nums.length - 1);
    }

    private int mergeSort(int[] a, int low, int high) {
        // pairs found in this part
        int count = 0;

        // one number (or none): no pairs
        if (low >= high) return count;

        int mid = (low + high) / 2;

        // pairs inside the left half
        count += mergeSort(a, low, mid);
        // pairs inside the right half
        count += mergeSort(a, mid + 1, high);

        // pairs between the two halves (halves are sorted now)
        count += countPairs(a, low, mid, high);

        // normal merge step, after counting
        merge(a, low, mid, high);

        return count;
    }

    private int countPairs(int[] a, int low, int mid, int high) {
        // start of the right half
        int right = mid + 1;
        // pairs found in this step
        int count = 0;

        // stand on every number of the left half
        for (int i = low; i <= mid; i++) {
            // move right forward while the rule holds (long avoids overflow)
            while (right <= high && (long) a[i] > 2L * a[right]) {
                right++;
            }
            // right numbers from mid + 1 up to right - 1 form a pair with a[i]
            count += right - (mid + 1);
        }
        return count;
    }

    private void merge(int[] a, int low, int mid, int high) {
        // sorted numbers go here first
        List<Integer> temp = new ArrayList<>();
        // start of the left half
        int left = low;
        // start of the right half
        int right = mid + 1;

        while (left <= mid && right <= high) {
            if (a[left] <= a[right]) {
                // take the smaller one
                temp.add(a[left]);
                left++;
            } else {
                temp.add(a[right]);
                right++;
            }
        }

        // numbers left in the left half
        while (left <= mid) {
            temp.add(a[left]);
            left++;
        }
        // numbers left in the right half
        while (right <= high) {
            temp.add(a[right]);
            right++;
        }

        // copy the sorted numbers back into the array
        for (int i = low; i <= high; i++) {
            a[i] = temp.get(i - low);
        }
    }
}
```

<details>
<summary>Dry run on 40 25 19 12 9 6 2</summary>

| Halves | What happens | Add |
|--------|--------------|-----|
| `40` and `25` | `40 > 50`? No | 0 |
| `19` and `12` | `19 > 24`? No | 0 |
| `25 40` and `12 19` | `25 > 24` yes, then `25 > 38` no, so +1. `40 > 24` yes, `40 > 38` yes, so +2 | 3 |
| `9` and `6` | `9 > 12`? No | 0 |
| `6 9` and `2` | `6 > 4` yes, +1. `9 > 4` yes, +1 | 2 |
| `12 19 25 40` and `2 6 9` | `12`: `2` yes, `6` no, so +1. `19`: `6` yes, `9` yes (`19 > 18`), so +3. `25`: +3. `40`: +3 | 10 |

Total: `0 + 0 + 3 + 0 + 2 + 10 = 15`.

After each count, the halves are merged as normal: `25 40`, `12 19`, then `12 19 25 40`, and on the right `6 9`, then `2 6 9`.

</details>

<details>
<summary>Why `count += right - (mid + 1)`</summary>

`right` starts at `mid + 1`. Every time the rule holds, `right` moves one step. So when it stops, the numbers from `mid + 1` up to `right - 1` all passed the rule. How many of them? `right - (mid + 1)`.

Example: `mid + 1 = 4`, `right` stops at `6`. The numbers at index `4` and `5` passed. That is `6 - 4 = 2` numbers.

Because `right` is never reset between left numbers, a later left number (which is bigger) automatically starts with the earlier answers already counted.

</details>

<details>
<summary>Why count before the merge, as a separate step</summary>

- The counting needs both halves **sorted**, so it must happen after the two recursive calls.
- The counting needs the halves **still separate**. After the merge they are mixed into one array and you cannot tell which numbers came from the left.
- The merge compares `a[left] <= a[right]` (not the "twice" rule). The counting uses `a[i] > 2 * a[right]`. These are two different conditions, so they cannot share one loop.

So the order is always: sort the left, sort the right, **count**, merge.

</details>

<details>
<summary>Why the loops are still O(n), not O(n²)</summary>

On a quick look, `for` with a `while` inside looks like `n²`. But `right` only moves forward and never resets. Across the whole `for` loop, `right` moves at most from `mid + 1` to `high`, and `i` moves at most from `low` to `mid`. Every element is touched about once, so the counting step is `O(n)`.

</details>

<details>
<summary>Why `long`</summary>

LeetCode allows numbers up to `2^31 - 1`. For `a[right]` that large, `2 * a[right]` overflows an `int`, and the comparison gives a wrong answer (even negative values). Writing `(long) a[i] > 2L * a[right]` does the math in `long`, which is big enough.

</details>

<details>
<summary>Why not a global count variable</summary>

A global variable would work, but it is discouraged in interviews. Instead, each function **returns** its count. Every level adds the counts from the left call, the right call and its own counting step, then returns the total.

</details>

> [!NOTE]
> **Complexity (optimal):** Time `O(n log n)`. Merge sort is `O(n log n)`, and the counting step is `O(n)` per level, so it adds the same order again (about `2 * n log n`, which is still `O(n log n)`). Space `O(n)` for the temp array.

---

## Key Points

> [!TIP]
> - The rule is `a[i] > 2 * a[j]`, strictly more. `12` and `6` is **not** a pair.
> - Count Inversions adds "everything after" in one go. That trick fails here, so instead stand on each left number and move `right` forward.
> - `right` never goes back. That makes the counting `O(n)`.
> - Order inside `mergeSort`: left call, right call, **count**, **merge**.
> - Use `long` for the `2 * a[right]` check.
> - This changes (sorts) the input array. Tell the interviewer, and offer to work on a copy if they want the array unchanged.
> - This is a very hard problem. Nobody is expected to invent it in the interview, so learn it beforehand.
