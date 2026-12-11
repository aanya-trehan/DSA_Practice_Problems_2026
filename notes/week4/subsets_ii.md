# Subsets II

**Link:** [Subsets II (LeetCode 90)](https://leetcode.com/problems/subsets-ii/)

**Pattern:** Take / Not-Take Recursion (Backtracking)

![Medium](https://img.shields.io/badge/Level-Medium-f0ad00?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Take_/_Not--Take_Backtracking-3b82f6?style=flat-square) ![Time](<https://img.shields.io/badge/Time-O(2%5En_%C3%97_n)-22c55e?style=flat-square>) ![Space](<https://img.shields.io/badge/Space-O(2%5En_%C3%97_n)-22c55e?style=flat-square>)

---

> [!TIP]
> **Key insight:** Take / not take on every index, like [Subsequences](recursion_on_subsequences.md). The array has duplicates, so **not take skips every copy of that number**, the same trick as [Combination Sum II](combination_sum_ii.md).

## The Question

Given an array `nums` that **may contain duplicates**, return all possible **subsets**. The answer must **not contain duplicate subsets**.

> Example: `nums = [1, 2, 2]` gives `[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]`

<details>
<summary><b>How to think about it</b></summary>
<br>

1. **Start with Take / Not-Take:** At every index, we have two choices:
   - **Take:** Add the current element to `current`, recursively move to the next index, then remove the element (backtrack).
   - **Not Take:** Skip the current element and move forward.

   When we reach the end of the array, save a copy of `current` as one subset.

2. **Where do duplicates come from?** Consider `nums = [1, 2, 2]`. The two `2`s are at different indices, but have the same value. We can generate `[1, 2]` in two ways:
   - Take the first `2`, skip the second.
   - Skip the first `2`, take the second.

   Both produce the same subset, so we only want to explore one of these possibilities.

3. **Sort the array first:** Sorting puts equal numbers next to each other, making it easy to identify and skip duplicates.

4. **Handle duplicates in the Not-Take branch:** When we decide not to take a number, we skip all its consecutive duplicates and move to the first different number. This ensures that we don't generate the same subset by skipping one copy and taking another.

   **Important:** We only skip duplicates in the Not-Take branch. In the Take branch, we move to the next index normally, so we can still select multiple copies of the same number.

5. **Walk through `[1, 2, 2]`:**
   - Take `1`, take the first `2`, take the second `2` → save `[1, 2, 2]`.
   - Backtrack and skip the second `2` → save `[1, 2]`.
   - Backtrack and skip the first `2` (and its duplicate) → save `[1]`.
   - Backtrack and skip `1`. Now take the first `2`, then the second `2` → save `[2, 2]`.
   - Backtrack and skip the second `2` → save `[2]`.
   - Skip both `2`s → save `[]`.

</details>

## Approach

1. Sort the array so equal elements are adjacent.
2. At every index, explore two choices: take or not take.
3. **Take:** Add the current element, recurse at `index + 1`, then remove it (backtrack).
4. **Not Take:** Skip all consecutive occurrences of the current value and recurse from the first different value.
5. When `index == nums.length`, save a copy of the current subset.

## Code

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();

        // sorted, so equal numbers sit next to each other
        Arrays.sort(nums);

        takeOrNotTake(0, nums, new ArrayList<>(), result);
        return result;
    }

    private void takeOrNotTake(int index, int[] nums, List<Integer> current,
                               List<List<Integer>> result) {
        // base case: every number is decided, so current is one subset
        if (index == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }

        // take
        current.add(nums[index]);
        takeOrNotTake(index + 1, nums, current, result);

        // undo the take
        current.remove(current.size() - 1);

        // not take: skip every copy of this number, so the same subset is not built twice
        int next = index + 1;
        while (next < nums.length && nums[next] == nums[index]) {
            next++;
        }
        takeOrNotTake(next, nums, current, result);
    }
}
```

## Time and Space Complexity

Let `n` be the number of elements in `nums`.

- **Time Complexity: O(n × 2ⁿ)**
  - Each element has two choices: take or not take.
  - Therefore, in the worst case, we generate `2ⁿ` subsets (when all elements are distinct).
  - Each subset is copied into the result, which takes up to `O(n)` time.
  - Total: `O(n × 2ⁿ)`. Sorting takes `O(n log n)`, which is dominated by this.
- **Auxiliary Space: O(n)**
  - Recursion depth can reach `n`.
  - The `current` list can hold up to `n` elements.
  - Both require `O(n)` space.
- **Output Space: O(n × 2ⁿ)**
  - In the worst case, we store `2ⁿ` subsets, each containing up to `n` elements.

## Other Approaches

| Approach              | Idea                                                                                                                                | Time       | Space      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------- |
| For loop with sorting | Same recursion as a loop: skip `nums[i]` when `i > start` and it equals `nums[i - 1]`. Same loop as in the Combination Sum II note. | O(2^n x n) | O(n)       |
| Iterative build       | Sort; for each group of equal numbers, add the number to only the subsets created in the previous step.                             | O(2^n x n) | O(2^n x n) |
