# Merge Sort

**Pattern:** Divide and conquer. Base sheet for [Count Inversions](https://claude.ai/chat/count_inversions.md) and [Reverse Pairs](https://claude.ai/chat/reverse_pairs.md)

[Pattern](https://img.shields.io/badge/Pattern-Divide_and_Conquer-blue) [Time](<https://img.shields.io/badge/Time-O(n_log_n)-green>) [Space](<https://img.shields.io/badge/Space-O(n)-green>)

---

## Quick Revision

| Item          | Value                                                                      |
| ------------- | -------------------------------------------------------------------------- |
| Idea          | Split the array in half again and again. Then merge the sorted halves back |
| Base case     | `low >= high` (one number is already sorted)                               |
| Mid           | `mid = (low + high) / 2`                                                   |
| Merge         | Compare the front of both halves, take the smaller, repeat                 |
| Equal numbers | Use `<=` for the left, so the order stays stable                           |
| Time          | `O(n log n)`: `log n` levels, each level merges `n` numbers                |
| Space         | `O(n)` for the temp list                                                   |

**Memory cue:** Sort left, sort right, merge. In the merge, the left half is `low` to `mid` and the right half is `mid + 1` to `high`.

---

## Dry Run on 5 3 2 4 1

[Merge sort dry run](../images/week2/merge_sort_dry_run.png)

---

## Code

```java
import java.util.*;

class Solution {
    public void mergeSort(int[] a, int low, int high) {
        // one number (or none) is already sorted
        if (low >= high) return;

        int mid = (low + high) / 2;

        // sort the left half
        mergeSort(a, low, mid);
        // sort the right half
        mergeSort(a, mid + 1, high);
        // join the two sorted halves
        merge(a, low, mid, high);
    }

    private void merge(int[] a, int low, int mid, int high) {
        // sorted numbers go here first
        List<Integer> temp = new ArrayList<>();
        // start of the left half
        int left = low;
        // start of the right half
        int right = mid + 1;

        // compare the front of both halves
        while (left <= mid && right <= high) {
            if (a[left] <= a[right]) {
                // left is smaller (or equal): take it
                temp.add(a[left]);
                left++;
            } else {
                // right is smaller: take it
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

Call it as `mergeSort(a, 0, a.length - 1)`.

---

## Details

<details>
<summary>Why it is O(n log n) — Time Complexity</summary>

There are two things happening in Merge Sort:

1. **Dividing:** The array is repeatedly divided into halves.
2. **Merging:** The divided arrays are merged back in sorted order.

### 1. Number of levels = O(log n)

Every time we divide, the size becomes half:

`n → n/2 → n/4 → n/8 → ... → 1`

For example, with 8 elements:

| Level | Number of subarrays | Elements per subarray |
| ----- | ------------------: | --------------------: |
| 0     |                   1 |                     8 |
| 1     |                   2 |                     4 |
| 2     |                   4 |                     2 |
| 3     |                   8 |                     1 |

We need 3 splitting steps to reach individual elements.

`log₂ 8 = 3`

In general, the number of splitting levels is `log₂ n`.

### 2. Work at each merging level = O(n)

At every level, all `n` elements are processed during merging.

For an array of 8 elements:

| Merge level | Number of merges | Elements per merge | Total elements processed |
| ----------- | ---------------: | -----------------: | -----------------------: |
| 1           |                4 |                  2 |                        8 |
| 2           |                2 |                  4 |                        8 |
| 3           |                1 |                  8 |                        8 |

Notice that the number of merges decreases, but the size of each merge increases.

The total work at every level remains `n`.

Therefore, each level takes `O(n)` time.

### 3. Combine both

- Number of levels = `O(log n)`
- Work at each level = `O(n)`

So:

`O(n) × O(log n) = O(n log n)`

**Final Time Complexity: O(n log n)**

The splitting overhead is also linear across all recursive calls, so it does not change the final complexity.

</details>

<details>
<summary>Why O(n) extra space — Space Complexity</summary>

There are two sources of extra space:

### 1. Temporary list = O(n)

During merging, we create:

`List<Integer> temp = new ArrayList<>();`

This list stores the sorted elements before copying them back into the original array.

At most, a merge may need to store all `n` elements.

Therefore:

**Temporary space = O(n)**

### 2. Recursion stack = O(log n)

Every recursive call divides the array into smaller halves.

The maximum depth of recursive calls is:

`n → n/2 → n/4 → ... → 1`

This gives a recursion depth of `O(log n)`.

Therefore:

**Recursion stack space = O(log n)**

### 3. Combine both

`O(n) + O(log n) = O(n)`

Why? Because `n` grows much faster than `log n`.

**Final Auxiliary Space Complexity: O(n)**

Important distinction: Although many temporary lists are created over the entire execution, the recursive calls are processed sequentially. A completed merge returns before its parent merge begins. We don't keep all those temporary lists alive simultaneously.

So peak temporary storage is `O(n)`, not `O(n log n)`.

</details>

<details>
<summary>How Count Inversions and Reverse Pairs use it</summary>

Both keep this exact code and add one thing.

At every merge, the two halves are sorted, so you can **count pairs between them** with the pointers.

- **Count Inversions:** Counts inside `merge`.
- **Reverse Pairs:** Counts in a separate step before `merge`.

</details>

---

## Key Points

> [!TIP]
>
> - Order is always: sort left, sort right, merge.
> - One number is already sorted, so that is the base case.
> - Left half is `low` to `mid`, right half is `mid + 1` to `high`.
> - Use `<=` when comparing, so equal numbers keep their order.
> - This sorts (changes) the input array.
> - **TC:** `O(n log n)` — `O(n)` work across `O(log n)` levels.
> - **SC:** `O(n)` — temporary list dominates the `O(log n)` recursion stack.
