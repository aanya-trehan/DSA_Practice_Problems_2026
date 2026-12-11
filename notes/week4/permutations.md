# Permutations

**Pattern:** Backtracking (try every unused number at each position)

> [!TIP]
> Fill the positions one by one. At each position, try every number that is not used yet: mark it, recurse, then unmark. When `current` has `n` numbers, save a copy.

---

## The Question

Given an array `nums` of **distinct** integers, return all possible permutations. The answer can be in any order.

## Example

```text
Input:  nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]

Input:  nums = [0,1]
Output: [[0,1],[1,0]]

Input:  nums = [1]
Output: [[1]]
```

---

<details>
<summary><b>How to think about it</b></summary>

1. **Fill the positions one by one**
   - Position 0, then 1, then 2, up to `n - 1`.
   - `current` is the list built so far, so its size tells us which position we are on.

2. **At each position, try every unused number**
   - Loop `i` over all indices of `nums`, from `0`.
   - A number can be used only once, so skip the ones already taken.

3. **`marked[i]` remembers the used numbers**
   - Mark `marked[i] = true` when we take `nums[i]`.
   - Set it back to `false` when we undo.

4. **Take it, go on, undo**
   - Add `nums[i]` to `current` and mark it.
   - Call `helper` for the next position.
   - Remove the last number and unmark it.

5. **Base case: `current.size() == nums.length`**
   - All positions are filled, so this is one full permutation.
   - Save a copy: `new ArrayList<>(current)`.

6. **Why does the loop start from `0` every time?**
   - Order matters here, so `[1,2]` and `[2,1]` are different answers.
   - So any unused number can come at any position.
   - (In Subsets, the loop started from `index`, because order did not matter.)

7. **How many permutations?**
   - First position: `n` choices. Second: `n - 1` left. Third: `n - 2` left, and so on.
   - So `n × (n - 1) × ... × 1 = n!` permutations.

8. **Walk through `[1,2,3]`**
   - See the tree image below.

![recursion tree for 1 2 3](images/permutations_tree.png)

</details>

---

## Approach

**Main function `permute`**

1. Create the answer list `ans`.
2. Create `boolean[] marked` of size `n`, all `false`.
3. Call `helper(nums, new ArrayList<>(), ans, marked)`.
4. Return `ans`.

**Helper `helper(nums, current, ans, marked)`**

1. If `current.size() == nums.length`, add a copy of `current` to `ans` and return.
2. Loop `i` from `0` to `n - 1`.
3. If `marked[i]` is `false`:
   - Set `marked[i] = true` and add `nums[i]` to `current`.
   - Call `helper(...)`.
   - Remove the last number from `current` and set `marked[i] = false` (undo).

---

## Code

```java
class Solution {

    public List<List<Integer>> permute(int[] nums) {
        // all permutations go here
        List<List<Integer>> ans = new ArrayList<>();

        // marked[i] is true if nums[i] is already in current
        boolean[] marked = new boolean[nums.length];

        helper(nums, new ArrayList<>(), ans, marked);

        return ans;
    }

    private void helper(int[] nums,
                        List<Integer> current,
                        List<List<Integer>> ans,
                        boolean[] marked) {

        // all positions are filled, save a copy of this permutation
        if (current.size() == nums.length) {
            ans.add(new ArrayList<>(current));
            return;
        }

        // try every number for the next position
        for (int i = 0; i < nums.length; i++) {

            // skip numbers that are already used
            if (!marked[i]) {

                // take the number
                marked[i] = true;
                current.add(nums[i]);

                // fill the next position
                helper(nums, current, ans, marked);

                // undo, so the next number starts clean
                current.remove(current.size() - 1);
                marked[i] = false;
            }
        }
    }
}
```

---

## Time and Space Complexity

Let `n` be the length of `nums`.

- **Time: `O(n × n!)`**
  - First position has `n` choices, then `n - 1`, then `n - 2`, ... so there are `n!` permutations.
  - Every call loops over `n` slots to find the unused numbers.
  - Every saved permutation is copied, which is `O(n)`.
- **Auxiliary Space: `O(n)`**
  - `marked` is `n`, `current` holds at most `n` numbers, and the recursion is `n` deep.
- **Output Space: `O(n × n!)`**
  - `n!` lists, each with `n` numbers.

| Approach | Extra structures | Time | Auxiliary Space |
|---|---|---|---|
| **`marked` array + `current` list (main)** | `marked`, `current` | `O(n × n!)` | `O(n)` |
| Swap in place | none | `O(n × n!)` | `O(n)` (stack only) |

---

<details>
<summary><b>Other version: swap in place (no marked array, no current list)</b></summary>

We can build the permutation inside `nums` itself.

1. `index` is the position we are filling.
2. Numbers before `index` are fixed. Numbers from `index` onward are not used yet.
3. For every `i` from `index` to `n - 1`: swap `nums[index]` with `nums[i]`, so `nums[i]` takes this position.
4. Call `helper(index + 1)`.
5. Swap back (undo).
6. When `index == n`, copy `nums` into a list and save it.

```java
class Solution {

    public List<List<Integer>> permute(int[] nums) {
        // all permutations go here
        List<List<Integer>> ans = new ArrayList<>();

        // start filling from position 0
        helper(0, nums, ans);

        return ans;
    }

    private void helper(int index, int[] nums, List<List<Integer>> ans) {

        // all positions are filled, copy nums into a list and save it
        if (index == nums.length) {
            List<Integer> perm = new ArrayList<>();
            for (int num : nums) {
                perm.add(num);
            }
            ans.add(perm);
            return;
        }

        // choose which unused number goes to this position
        for (int i = index; i < nums.length; i++) {

            // bring nums[i] to position index
            swap(nums, index, i);

            // fill the next position
            helper(index + 1, nums, ans);

            // undo the swap
            swap(nums, index, i);
        }
    }

    private void swap(int[] nums, int a, int b) {
        int temp = nums[a];
        nums[a] = nums[b];
        nums[b] = temp;
    }
}
```

**Time and space**

- **Time: `O(n × n!)`**
  - Same `n!` permutations, each copied in `O(n)`.
- **Auxiliary Space: `O(n)`**
  - Only the recursion stack. No `marked` array and no `current` list.
- The answers come out in a different order (for example `[3,2,1]` before `[3,1,2]`), which is fine because the question allows any order.

</details>

<details>
<summary><b>Why no memo or DP here?</b></summary>

- We must list every permutation, so we cannot skip a subproblem even if we have seen it.
- Same reason as [Combination Sum](combination_sum.md): memo does not help when the question asks for the lists.

</details>

<details>
<summary><b>Extra questions and confusing things</b></summary>

**Why unmark `marked[i]` after the call?**
- The number goes back to being unused, so other branches can use it at another position.
- If we forget, later branches would think it is still taken and miss answers.

**Why `new ArrayList<>(current)`?**
- `current` keeps changing while we backtrack.
- Without a copy, every saved answer would point to the same list and end up empty.

**Why `current.remove(current.size() - 1)`?**
- `size() - 1` is an `int`, so Java removes by position, which is the last number.
- Do not write `current.remove(nums[i])` here. With a `List<Integer>` it would also remove by position, not by value, and give wrong results or an error.

**How is this different from Subsets?**
- Subsets: loop from `index`, because order does not matter.
- Permutations: loop from `0` with `marked`, because order matters and every number must be used once.

</details>
