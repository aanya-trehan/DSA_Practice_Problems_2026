# Merge Sorted Array (In-Place)

**Question Link:** [LeetCode 88 - Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)

**Pattern:** Two pointers (backward merge)

![Easy](https://img.shields.io/badge/Level-Easy-brightgreen) ![Pattern](https://img.shields.io/badge/Pattern-Backward_Three_Pointer-blue) ![Time](https://img.shields.io/badge/Time-O(m%2Bn)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`. Merge `nums2` into `nums1` as one sorted array **in-place**.

- **Constraint:** `nums1` has a total length of `m + n`, where the first `m` elements represent the actual data and the last `n` elements are placeholders (zeros).

```
nums1 = [1, 2, 3, 0, 0, 0]    m = 3
nums2 = [2, 5, 6]             n = 3
Output: nums1 = [1, 2, 2, 3, 5, 6]
```

---

## The Strategy: Backward Three-Pointer

### 1. The Problem with Forward Merging

If we start comparing from the beginning (`index 0`), we run into a major issue: if an element from `nums2` is smaller than an element in `nums1`, we have to "overwrite" or "shift" the elements in `nums1`. Shifting elements in an array takes `O(n)` time, leading to a slow `O(n²)` total complexity.

### 2. The Solution: Start from the Back

Since both arrays are sorted, the **largest** elements are at the ends (`m - 1` and `n - 1`). By filling the empty space at the back of `nums1` (the "placeholder" zeros), we can place elements without ever worrying about overwriting data that we haven't processed yet.

![Merge sorted array from the back](../images/week2/merge_sorted_array_backward.png)

---

## Implementation (Java)

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int r1 = m - 1;      // Pointer for the end of valid data in nums1
        int r2 = n - 1;      // Pointer for the end of nums2
        int i = m + n - 1;   // Pointer for the "write" position at the back of nums1

        // Compare elements from the back and move the larger "winner"
        while (r1 >= 0 && r2 >= 0) {
            if (nums1[r1] > nums2[r2]) {
                nums1[i] = nums1[r1--];
            } else {
                nums1[i] = nums2[r2--];
            }
            i--;
        }

        // Cleanup: If nums2 still has elements, copy them over.
        while (r2 >= 0) {
            nums1[i--] = nums2[r2--];
        }

        // Note: If r1 has remaining elements, they are already in their
        // correct sorted positions, so no further action is needed.
    }
}
```

---

## Complexity Analysis

> [!NOTE]
> | Metric | Complexity | Why? |
> |--------|------------|------|
> | **Time** | `O(m + n)` | We iterate through both arrays exactly once from back to front. |
> | **Space** | `O(1)` | We use no extra data structures; we modify `nums1` strictly in-place. |

---

## Deep Dive & Interview Pro-Tips

### 1. The "r1" Optimization (Crucial Logic)

You might notice there isn't a cleanup loop for `r1`.

- **The Reason:** If `r2` finishes first (all elements from `nums2` are placed), the remaining elements in `nums1` (pointed to by `r1`) are **already in their correct spots**.
- Moving `nums1[r1]` to `nums1[i]` in that case would be redundant work. We only care about ensuring all of `nums2` makes it into `nums1`.

### 2. Interviewer Question: "Can we use a separate array?"

- **Your Answer:** "Yes, we could create an `O(m + n)` array and merge forward, but that violates the 'in-place' constraint. The backward pointer approach is the optimal way to achieve `O(1)` space complexity."

### 3. Edge Cases to Mention

- **n = 0:** `nums2` is empty. The algorithm handles this naturally as the `while` loops won't trigger.
- **m = 0:** `nums1` is empty (all zeros). The final `while (r2 >= 0)` loop will simply copy all of `nums2` into `nums1`.
