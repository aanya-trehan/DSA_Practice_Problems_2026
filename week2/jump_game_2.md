# Jump Game II

**Question Link:** [LeetCode 45 - Jump Game II](https://leetcode.com/problems/jump-game-ii/)

**Pattern:** Greedy (carry a range instead of recursion)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Greedy-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You stand at the **first** index of an array. Each number is the **maximum** jump you can take from that index. Return the **minimum number of jumps** to reach the last index. It is guaranteed that you can reach the end.

In Jump Game I the question was "can you reach the end?". Here it is "how few jumps?".

```
Input:  2 3 1 1 1 4
Output: 3
```

One best path: index 0 to 1 (jump 1), index 1 to 4 (jump 2), index 4 to 5 (jump 3). Three jumps is the minimum.

---

## Quick Revision

| Item | Value |
|------|-------|
| Brute force | Recursion, try every jump size, take the minimum. Exponential |
| Better | Memoization on `(index, jumps)`. `O(n²)` |
| Optimal | Carry a range `l` to `r` (everything reachable in the current number of jumps) |
| Each step | `farthest` = best `i + nums[i]` for `i` from `l` to `r`. Then `l = r + 1`, `r = farthest`, `jumps++` |
| Stop | When `r >= n - 1`. `jumps` is the answer |
| Time | `O(n)` |
| Space | `O(1)` |

**Memory cue:** Do not try every path. Each jump just widens the range. Count how many times you widen it before the range covers the last index.

---

## Approach 1: Recursion (try everything)

**Idea**

1. Start at index 0 with 0 jumps.
2. From an index you can take a jump of size `1` up to `nums[index]`. Try every one.
3. Each try moves to `index + i` and adds 1 jump.
4. If the index reaches the last index (or goes past it), return the jumps taken so far.
5. Take the **minimum** of all the tries.

Start the jump size from `1`, not `0`. A jump of 0 stays at the same index and goes nowhere.

**Code**

```java
class Solution {
    public int jump(int[] nums) {
        // start at index 0 with 0 jumps
        return f(0, 0, nums);
    }

    private int f(int index, int jumps, int[] nums) {
        // reached (or crossed) the last index: return the jumps taken
        if (index >= nums.length - 1) return jumps;

        // best answer found so far
        int min = Integer.MAX_VALUE;

        // try every jump size from 1 to nums[index]
        for (int i = 1; i <= nums[index]; i++) {
            // jump i places, that is one more jump
            min = Math.min(min, f(index + i, jumps + 1, nums));
        }
        return min;
    }
}
```

> [!NOTE]
> **Complexity (recursion):** Time is exponential (about `n^n` in the worst case). Space `O(n)` for the recursion stack.

---

## Approach 2: Memoization (DP)

Two things change in the recursion: `index` and `jumps`. So we can store the answer for each pair and never solve the same pair twice. Fill the table with `-1` first, which means "not solved yet".

(This is only for people who know DP. Striver says skip it if you have not seen the DP playlist.)

**Code**

```java
import java.util.*;

class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        // dp[index][jumps] = answer for this pair, -1 means not solved yet
        int[][] dp = new int[n + 1][n + 1];
        for (int[] row : dp) {
            Arrays.fill(row, -1);
        }
        return f(0, 0, nums, dp);
    }

    private int f(int index, int jumps, int[] nums, int[][] dp) {
        // reached (or crossed) the last index
        if (index >= nums.length - 1) return jumps;

        // already solved this pair, reuse it
        if (dp[index][jumps] != -1) return dp[index][jumps];

        int min = Integer.MAX_VALUE;
        for (int i = 1; i <= nums[index]; i++) {
            min = Math.min(min, f(index + i, jumps + 1, nums, dp));
        }
        // save before returning
        return dp[index][jumps] = min;
    }
}
```

> [!NOTE]
> **Complexity (memoization):** Time `O(n²)`. Space `O(n²)` for the table, plus the stack.

The interviewer will want better than `n²`. This is not really a DP problem, so we go for a greedy `O(n)`.

---

## Approach 3: Optimal (Greedy ranges)

![Jump Game II ranges walkthrough](../images/week2/jump_game_2_ranges.png)

**Idea**

The recursion tries every path. But we only want the **minimum** jumps, so we do not need every path. We only need to know **which indexes can be reached in 1 jump, in 2 jumps, in 3 jumps** and so on.

- With 0 jumps, you are at index 0. The range is `l = 0` to `r = 0`.
- From anyone inside the range, find the **farthest** place you can reach. That is the next range: `l = r + 1` to `r = farthest`. That is one more jump.
- If an index was already reachable in fewer jumps, there is no point reaching it again with more jumps. That is why the new range starts at `r + 1`.
- The moment `r` reaches the last index (or beyond), `jumps` is the answer.

Why greedy: at each step we always try to reach the **farthest** place.

**Code**

```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        // jumps taken so far
        int jumps = 0;
        // current range of indexes reachable with these many jumps
        int l = 0;
        int r = 0;

        // keep going until the range reaches the last index
        while (r < n - 1) {
            // farthest index we can reach from anyone in the range
            int farthest = 0;
            for (int i = l; i <= r; i++) {
                farthest = Math.max(farthest, i + nums[i]);
            }

            // next range starts right after the old one
            l = r + 1;
            // and ends at the farthest we could reach
            r = farthest;
            // moving to the next range costs one jump
            jumps++;
        }
        return jumps;
    }
}
```

<details>
<summary>Dry run on 2 3 1 1 1 4</summary>

| Range `l` to `r` | Farthest | New range | Jumps |
|------------------|----------|-----------|-------|
| `0` to `0` | `0 + 2 = 2` | `1` to `2` | 1 |
| `1` to `2` | `max(1+3, 2+1) = 4` | `3` to `4` | 2 |
| `3` to `4` | `max(3+1, 4+1) = 5` | `5` to `5` | 3 |

`r = 5` is the last index. Stop. Answer: `3`.

</details>

<details>
<summary>It looks like O(n²). Why is it O(n)?</summary>

There is a `while` loop with a `for` loop inside, so it looks like `n²`. But the `for` loop only goes over the **current range**, and the next range starts right after it. The ranges never overlap. So every index is visited **once** in total. The work is `O(n)`.

</details>

> [!NOTE]
> **Complexity (optimal):** Time `O(n)`. Space `O(1)`.

---

## Key Points

> [!TIP]
> - Jump Game I asks "can we reach?". Jump Game II asks "minimum jumps". It is guaranteed that we can reach.
> - Recursion tries all paths (exponential). Memoization fixes that to `O(n²)`. Greedy ranges give `O(n)`.
> - Each range means "all indexes reachable in this many jumps".
> - New range: `l = r + 1`, `r = farthest`. Then `jumps++`.
> - In the recursion, start the jump size from `1`, never `0`.
> - Greedy because we always go for the farthest place we can reach.
