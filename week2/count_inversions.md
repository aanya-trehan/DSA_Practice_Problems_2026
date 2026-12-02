# Count Inversions

**Question Link:** [Count Inversions - Coding Ninjas](https://www.naukri.com/code360/problems/number-of-inversions_6840276)

**Pattern:** Merge Sort (count while merging)

![Hard](https://img.shields.io/badge/Level-Hard-red) ![Pattern](https://img.shields.io/badge/Pattern-Merge_Sort-blue) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-green) ![Space](https://img.shields.io/badge/Space-O(n)-green)

---

## The Question

You are given an array of numbers. Count the pairs where the **left** number is **greater** than the **right** number.

```
Input:  5 3 2 4 1
Output: 8
```

The 8 pairs are: `(5,3) (5,2) (5,4) (5,1) (3,2) (3,1) (2,1) (4,1)`.

- `(1,5)` is not a pair, because the left number is smaller.
- `(4,2)` is not a pair, because 4 is on the right of 2 in the array. The left number must come first in the array.
- We need only the **count**, not the pairs.

---

## Quick Revision

| Item | Value |
|------|-------|
| Brute force | Two loops, count when `a[i] > a[j]` |
| Better idea | Merge sort. Count while merging two sorted halves |
| When to count | When the **right** number is smaller than the left number |
| How much to add | `mid - left + 1` |
| Time | `O(n log n)` |
| Space | `O(n)` for the temp array |

**Memory cue:** In the merge, if the right number is smaller, **every number left in the left half** is also bigger than it (both halves are sorted). Add them all at once.

---

## Approach 1: Brute Force

**Idea**

1. Stand at every `i`.
2. Look at every number on its right (`j` from `i + 1`).
3. If `a[i] > a[j]`, that is one pair. Add 1 to the count.

**Code**

```java
class Solution {
    public int countInversions(int[] a) {
        int n = a.length;
        // number of pairs found
        int count = 0;

        // stand at every number
        for (int i = 0; i < n; i++) {
            // look at every number on the right
            for (int j = i + 1; j < n; j++) {
                // left is bigger than right: one pair
                if (a[i] > a[j]) {
                    count++;
                }
            }
        }
        return count;
    }
}
```

> [!NOTE]
> **Complexity (brute):** Time about `O(n²)` (not exactly, but close). Space `O(1)`.

The interviewer will not be happy with `n²`. We have to bring it down to `O(n log n)` or better.

---

## Approach 2: Optimal (Merge Sort)

### Step 1: Think of two sorted arrays first

Forget the question for a moment. Say you have two arrays and **both are sorted**:

```
left  = 2 3 5 6
right = 2 4 ...
```

How many pairs can you make where the left number comes from the left array and the right number from the right array, and left is greater?

Keep two pointers, one on each array. Compare them:

- **Left is not greater:** nothing to count. Move the left pointer.
- **Left is greater:** the left array is sorted, so **every number after it is also greater**. Add all of them in one go, then move the right pointer.

That is why we do not add just `1`. If `3 > 2`, then `5 > 2` and `6 > 2` as well. We add `3`, not `1`.

This takes one pass over both arrays, so it is **linear time**.

### Step 2: Make the array sorted using merge sort

Our array is not sorted. But merge sort keeps splitting the array and merges sorted halves back. At every merge, the left half is sorted and the right half is sorted. That is exactly the case from Step 1.

So: do a normal merge sort, and **count inside the merge step**.

> [!TIP]
> Watch the merge sort video first. This code is the same merge sort with one extra line.

![Count inversions merge by merge](../images/week2/count_inversions_merge.png)

### Why does every pair get counted, and only once?

- A pair is two numbers at two places in the array. Somewhere in the splitting, one is in the left half and the other is in the right half. That is the merge where it is counted.
- Pairs **inside** one half were already counted in the smaller merges below.
- Sorting a half does not change how many pairs there are **between** the two halves. So we can sort first and still count correctly.

### How many to add: `mid - left + 1`

The left half goes from `low` to `mid`. The pointer `left` is at the current number. The numbers from `left` to `mid` are all still waiting.

Count = `mid - left + 1`. Example: indexes `0 1 2`, `left = 0`, `mid = 2` gives `2 - 0 + 1 = 3` numbers.

**Code**

```java
import java.util.*;

class Solution {
    public int countInversions(int[] a) {
        // sort the array and return the number of pairs found on the way
        return mergeSort(a, 0, a.length - 1);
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
        // pairs between the left half and the right half
        count += merge(a, low, mid, high);

        return count;
    }

    private int merge(int[] a, int low, int mid, int high) {
        // sorted numbers go here first
        List<Integer> temp = new ArrayList<>();
        // start of the left half
        int left = low;
        // start of the right half
        int right = mid + 1;
        // pairs found in this merge
        int count = 0;

        while (left <= mid && right <= high) {
            if (a[left] <= a[right]) {
                // left is not bigger: no pair, take left
                temp.add(a[left]);
                left++;
            } else {
                // right is smaller: take right
                temp.add(a[right]);
                // all numbers from left to mid are bigger than it
                count += mid - left + 1;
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
        // tell the caller how many pairs this merge found
        return count;
    }
}
```

<details>
<summary>Dry run on 5 3 2 4 1</summary>

| Merge | What happens | Add | Sorted |
|-------|--------------|-----|--------|
| `5` and `3` | 3 is smaller, 5 makes a pair | 1 | `3 5` |
| `3 5` and `2` | 2 is smaller, `3 5` make pairs | 2 | `2 3 5` |
| `4` and `1` | 1 is smaller, 4 makes a pair | 1 | `1 4` |
| `2 3 5` and `1 4` | 1 is smaller, `2 3 5` make pairs | 3 | |
| | 2 and 3 are not bigger than 4, move on | 0 | |
| | 4 is smaller than 5, 5 makes a pair | 1 | `1 2 3 4 5` |

Total: `1 + 2 + 1 + 3 + 1 = 8`.

</details>

<details>
<summary>Why not keep a global count?</summary>

A global variable also works (add to it inside the merge). But in an interview, global variables are discouraged. Instead, `merge` returns how many pairs it found, and every level adds up the numbers coming from below. The result is the same and the code is cleaner.

</details>

> [!NOTE]
> **Complexity (optimal):** Time `O(n log n)`, the same as merge sort. We only added one line inside merge. Space `O(n)` for the temp array.

---

## Key Points

> [!TIP]
> - Pair means **left number bigger than right number**, with the left number coming first in the array.
> - Both halves are sorted at merge time, so one comparison counts many pairs at once.
> - Add `mid - left + 1` only when the **right** number is smaller. Use `<=` for the left, so equal numbers are not counted.
> - Let `merge` **return** its count. Do not use a global variable.
> - **Tell the interviewer:** this code sorts (changes) the input array. If they do not want the array changed, make a copy first and run on the copy. Saying this shows you thought about the edge case.
