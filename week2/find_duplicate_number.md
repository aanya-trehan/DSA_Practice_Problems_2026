# Find the Duplicate Number

**Question Link:** [LeetCode 287 - Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

**Pattern:** Arrays + hashing, slow and fast pointers (cycle method)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Slow_Fast_Pointers-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given an array of `n + 1` numbers. Every number is between `1` and `n`. Only **one number is repeated**. Find it.

```
Input:  [1, 3, 4, 2, 2]       Output: 2
Input:  [3, 1, 3, 4, 2]       Output: 3
```

On LeetCode there are two extra rules:

- Do **not change** the array.
- Use only **O(1)** extra space.

---

## Quick Revision

| Approach | Idea | Time | Space | Changes array? |
|----------|------|------|-------|----------------|
| Naive | Sort, then check `arr[i] == arr[i + 1]` | `O(n log n)` | `O(1)` | Yes |
| Better | Frequency array, stop at the first number seen twice | `O(n)` | `O(n)` | No |
| Optimal | Slow and fast pointers (cycle method) | `O(n)` | `O(1)` | No |

**Cycle method in four lines**

1. Treat `nums[i]` as "go to index `nums[i]`". The array becomes a linked list with a cycle.
2. Slow moves 1 step, fast moves 2 steps, until they meet.
3. Put fast back at the start. Slow stays where it is.
4. Move both **1 step** at a time. Where they meet is the duplicate.

**Memory cue:** Meet in the loop. Fast goes home. Both walk 1 step. They meet at the duplicate.

**For an interview:** only the cycle method follows both LeetCode rules. Sort changes the array and the frequency array uses extra space.

---

## How to Think About It

The numbers are in the range `1` to `n`, and there are `n + 1` of them. So by counting alone one number must repeat.

| Idea | Verdict |
|------|---------|
| Sort and look at neighbours | Works, but changes the array |
| Count with a frequency array | Works, but uses `O(n)` space |
| Use the array as a linked list | `O(n)` time and `O(1)` space, array not changed |

---

## Approach 1: Naive (Sort)

**Idea:** After sorting, equal numbers sit next to each other. Walk through the array and find an index where `nums[i] == nums[i + 1]`. That number is the duplicate.

**Code**

```java
class Solution {
    public int findDuplicate(int[] nums) {
        // equal numbers come next to each other after sorting
        Arrays.sort(nums);

        for (int i = 0; i < nums.length - 1; i++) {
            // same as the next one: duplicate found
            if (nums[i] == nums[i + 1]) {
                return nums[i];
            }
        }
        return 0; // not reached, a duplicate always exists
    }
}
```

- **Time:** `O(n log n)` for sorting plus `O(n)` for the check.
- **Space:** `O(1)`.
- **Catch:** it **changes the array**. This breaks the LeetCode rule.

---

## Approach 2: Better (Frequency Array)

**Idea:** All numbers are from `1` to `n`, so a plain array works as the hash. The array has `n + 1` numbers, so make the frequency array the same size.

- Start everything at `0`.
- For each number, look at its box in the frequency array.
- If the box is already `1`, this number was seen before. It is the duplicate.
- Otherwise make the box `1`.

**Code**

```java
class Solution {
    public int findDuplicateBetter(int[] nums) {
        // size n + 1, so every number from 1 to n has its own box
        int[] freq = new int[nums.length];

        for (int num : nums) {
            // box already 1: seen before, so this is the duplicate
            if (freq[num] == 1) {
                return num;
            }
            // first time: mark it as seen
            freq[num]++;
        }
        return 0; // not reached, a duplicate always exists
    }
}
```

- **Time:** `O(n)`.
- **Space:** `O(n)` for the frequency array. The interviewer will ask to remove this.

---

## Approach 3: Optimal (Cycle Method)

![Array as a linked list](../images/week2/find_duplicate_cycle.png)

**Idea:** Pretend the array is a linked list. The value at index `i` tells where to go next: `nums[i]` is the next index.

For `[2, 5, 9, 6, 9, 3, 8, 9, 7, 1]`, start at `2`:

```
2 -> nums[2] = 9 -> nums[9] = 1 -> nums[1] = 5 -> nums[5] = 3
  -> nums[3] = 6 -> nums[6] = 8 -> nums[8] = 7 -> nums[7] = 9 (back to 9)
```

It comes back to `9`, so there is a **cycle**. The loop starts at `9`, and `9` is the duplicate.

**Why is there always a cycle?**

- There are `n + 1` slots but only `n` different values, so two slots hold the same value.
- Two slots with the same value are two arrows going into the same place. A place with two arrows entering must be the start of a loop.
- No value is `0`, so nothing points back to index 0. Starting at index 0 we can only move forward and finally end up in the loop.

**Steps**

1. **Phase 1:** slow moves 1 step (`slow = nums[slow]`), fast moves 2 steps (`fast = nums[nums[fast]]`). Keep going until they meet. They are bound to meet inside the loop.
2. **Phase 2:** keep slow where it is. Put fast back at the start (`nums[0]`). Now move **both 1 step** at a time.
3. The place where they meet again is the **start of the loop**, which is the duplicate.

**Code**

```java
class Solution {
    public int findDuplicate(int[] nums) {
        int slow = nums[0];
        int fast = nums[0];

        // phase 1: keep moving until slow and fast land on the same index inside the loop
        while (true) {
            // slow jumps once
            slow = nums[slow];
            // fast jumps twice
            fast = nums[nums[fast]];
            // they met, stop phase 1
            if (slow == fast) break;
        }

        // phase 2: fast goes back to the start, slow stays where they met
        fast = nums[0];

        // both jump once each time, they meet at the start of the loop
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }

        // the start of the loop is the duplicate
        return slow;
    }
}
```

- **Time:** `O(n)`.
- **Space:** `O(1)`. The loop is never built. The given array is used to move the pointers, and it is not changed.

### Why the second meeting is the duplicate

![Proof of the cycle method](../images/week2/find_duplicate_proof.png)

- Let `x` be the distance from the start to the duplicate `d` (where the loop begins).
- Let `a` be the distance from the start to the first meeting point `c`. Slow walked `a`. Fast walked `2a`.
- Fast walked `a` more than slow. They meet inside the loop, so that extra `a` must be a **whole number of laps** of the loop. So `a` is a multiple of the cycle length.
- The distance from `d` to `c` is `a - x`.
- **Phase 2:** fast starts at the start and walks `x`, so it reaches `d`.
- Slow starts at `c` and also walks `x`. It is now `(a - x) + x = a` steps past `d`. Since `a` is whole laps, slow is back at `d`.
- Both reach `d` together, so they meet at the duplicate.

<details>
<summary>Why not stop at the first meeting?</summary>

The first meeting point is just somewhere inside the loop (it was `7` in the example). It is not the duplicate in general. Phase 2 is needed to walk back to the start of the loop.

</details>

> [!NOTE]
> **Complexity (optimal):** Time `O(n)`: both phases walk at most a few times through the array. Space `O(1)`: only two pointers.

---

## Complexity

> [!NOTE]
> | Approach | Time | Space |
> |----------|------|-------|
> | Naive (sort) | `O(n log n)` | `O(1)`, changes the array |
> | Better (frequency array) | `O(n)` | `O(n)` |
> | Optimal (cycle method) | `O(n)` | `O(1)` |

## Key Points

> [!TIP]
> - `n + 1` numbers in the range `1` to `n`: a duplicate must exist.
> - Treat `nums[i]` as the next index. A duplicate means two arrows into one place, so there is a cycle.
> - Phase 1: slow 1 step, fast 2 steps, until they meet. Phase 2: fast back to the start, both 1 step, they meet at the duplicate.
> - The start of the loop is the duplicate, not the first meeting point.
> - Only the cycle method keeps the array unchanged and uses `O(1)` space.
