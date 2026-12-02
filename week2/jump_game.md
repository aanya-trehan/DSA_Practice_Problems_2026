# Jump Game

**Question Link:** [LeetCode 55 - Jump Game](https://leetcode.com/problems/jump-game/)

**Pattern:** Greedy (track the farthest index)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Greedy-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You stand at the **first** index of an array. Each number tells you the **maximum** jump you can take from that index. Can you reach the **last** index?

- `2` means you can jump to the next place or the one after it. Not further.
- You do not have to jump the maximum. You can jump less.

```
Input:  2 1 4 1 1 0 2 3     Output: true
Input:  2 1 3 1 1 0 0 1     Output: false
```

**Why is the second one false?** You can never cross the two zeros. The farthest you can get is the first `0` (index 5), and that has no jump left.

---

## Quick Revision

| Item | Value |
|------|-------|
| Idea | Keep the farthest index we can reach so far (`maxIndex`) |
| Stuck check | `i > maxIndex` means nobody reached index `i`, return `false` |
| Update | `maxIndex = max(maxIndex, i + nums[i])` |
| Early stop | `maxIndex >= n - 1`, return `true` |
| Time | `O(n)` |
| Space | `O(1)` |

**Memory cue:** At every index ask, "did someone reach me?" If not, we are stuck.

---

## How to Think About It

- If the array has **no zeros**, you can always reach the end. Every number is at least 1, so you keep moving forward.
- So the only thing that can stop you is a **zero** (or a jump too small to cross it).
- Instead of trying every way, ask a simple question at every index: **did anyone reach me?**

Example: `2 1 4 1 1 0 2 3`. The `4` at index 2 reaches up to index 6. So indexes 3, 4, 5 and 6 are all touched by someone. If that number were `3`, nobody would reach index 6, and we would be stuck.

---

## Optimal Approach (Greedy)

![Jump Game max index walkthrough](../images/week2/jump_game_max_index.png)

**Idea**

1. `maxIndex` is the farthest index we can reach so far. It starts at `0`.
2. Go through the array from left to right. At index `i`:
   - If `i > maxIndex`, nobody reached this index. Return `false`.
   - Otherwise update `maxIndex = max(maxIndex, i + nums[i])`.
   - If `maxIndex` is already at the last index or more, return `true` (you can stop early).
3. If the loop ends without getting stuck, return `true`.

**Code**

```java
class Solution {
    public boolean canJump(int[] nums) {
        // farthest index we can reach so far
        int maxIndex = 0;

        for (int i = 0; i < nums.length; i++) {
            // nobody could reach this index: we are stuck
            if (i > maxIndex) return false;

            // from index i we can reach i + nums[i]
            maxIndex = Math.max(maxIndex, i + nums[i]);

            // we can already reach the last index: stop early
            if (maxIndex >= nums.length - 1) return true;
        }
        // never got stuck
        return true;
    }
}
```

<details>
<summary>Dry run on 2 1 3 1 1 0 0 1 (false)</summary>

| i | i + nums[i] | maxIndex | What happens |
|---|-------------|----------|--------------|
| 0 | 2 | 2 | update |
| 1 | 2 | 2 | no change |
| 2 | 5 | 5 | update |
| 3 | 4 | 5 | no change |
| 4 | 5 | 5 | no change |
| 5 | 5 | 5 | zero, no change |
| 6 | | 5 | `6 > 5`, nobody reached index 6. Return `false` |

</details>

> [!NOTE]
> **Complexity:** Time `O(n)`, one pass. Space `O(1)`, only `maxIndex`.

---

## Key Points

> [!TIP]
> - This is greedy: always remember the **farthest** place we can reach.
> - `i > maxIndex` is the only way to fail. That means a zero (or a small jump) blocked the way.
> - No zeros in the array means the answer is always `true`.
> - Tell the interviewer these edge cases. It shows you understand why the code works.
