# Assign Cookies

**Question Link:** [LeetCode 455 - Assign Cookies](https://leetcode.com/problems/assign-cookies/)

**Pattern:** Greedy by Sorting

![Easy](https://img.shields.io/badge/Level-Easy-22c55e?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Greedy_by_Sorting-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_log_n_%2B_m_log_m)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(1)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** Give every child the smallest cookie that makes them happy. Sort both lists so the smallest cookie always goes to the least greedy child first.

## The Question

Each child `i` has a greed number `g[i]`. This is the smallest cookie size that makes the child happy. Each cookie `j` has a size `s[j]`. Give each child at most one cookie, and use each cookie at most once. Make as many children happy as possible.

> Example: `g = [1, 2, 3]`, `s = [1, 1]` gives `1`. Both cookies have size 1, so only the child with greed 1 can be happy.

<details>
<summary><b>How to think about it</b></summary>
<br>

We use `g = [2, 1, 5, 3]` and `s = [1, 1, 3, 6]` all the way through.

1. **Picture it.** Four children wait in a line with greed 2, 1, 5, 3. We have four cookies of size 1, 1, 3, 6. We want the most happy children.
2. **Zoom in on one child.** Take the child with greed 2. Cookies of size 3 and 6 both work. Which one do we give? The 3. The 6 is better saved for a greedier child, like the one with greed 5. So the rule is: give each child the **smallest cookie that works**.
3. **Turn that into a plan (Version 1).** For each child, look at every cookie and pick the smallest unused one that is big enough. Greed 2 gets 3. Greed 1 gets 1. Greed 5 gets 6. Greed 3 finds only a cookie of size 1 left, so no luck. Answer: 3 happy children.
4. **Notice the waste.** For every child we scan all the cookies again, including cookies that are used or too small. That is `n` children times `m` cookies.
5. **Sort both lists.** Greed becomes `1, 2, 3, 5`. Cookies become `1, 1, 3, 6`. Now the least greedy child and the smallest cookie are both at the front.
6. **The algorithm falls out (Version 2).** Look at the first child and the first cookie. If the cookie is big enough, the child is happy, so move to the next child and the next cookie. If it is too small, it is also too small for every later child, because they are greedier. So throw that cookie away and try the next one. We never go back.
7. **When to stop.** Stop when the cookies run out, or when every child has been looked at. The number of happy children is the answer.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
|----------|------|------|------|-------|
| Version 1: Smallest cookie that fits | For each child, scan all cookies and take the smallest unused one that fits | Simple, but slow | `O(n * m)` | `O(m)` |
| **Version 2: Sort + two pointers (best)** | Sort both lists, walk one pointer through the cookies | One pass after sorting | `O(n log n + m log m)` | `O(1)` |

## Version 1: Smallest cookie that fits (simple)

For each child, give the smallest unused cookie that is big enough.

1. Make a `used` array to remember which cookies are gone
2. For each child, look at every cookie
3. Keep the smallest unused cookie that is big enough (`s[j] >= g[i]`)
4. If we found one, mark it used and add 1 to `count`
5. Return `count`

```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        // used[j] is true when cookie j is already given away
        boolean[] used = new boolean[s.length];
        int count = 0;

        // go through every child
        for (int i = 0; i < g.length; i++) {
            // find the smallest unused cookie that is big enough
            int best = -1;
            for (int j = 0; j < s.length; j++) {
                if (!used[j] && s[j] >= g[i]) {
                    if (best == -1 || s[j] < s[best]) best = j;
                }
            }

            // give that cookie to the child
            if (best != -1) {
                used[best] = true;
                count++;
            }
        }
        return count;
    }
}
```

## Best Idea: Sort + two pointers (Version 2)

Sort both lists. Then walk through the cookies from smallest to largest, and match each cookie to the least greedy child who is still waiting. One pointer for the children and one for the cookies, and neither goes back.

> [!TIP]
> **Why is it safe?**
> - A cookie that is too small for the least greedy waiting child is too small for everyone after, so throwing it away loses nothing.
> - A cookie that fits is given right away. A bigger cookie would help no extra child here, and the bigger ones stay for greedier children.
> - Each child and each cookie is looked at once, so after sorting it is one pass.

<details>
<summary><b>Why not give the biggest cookie first?</b></summary>
<br>

Take `g = [1, 5]` and `s = [1, 6]`. If the first child (greed 1) gets the biggest cookie 6, the child with greed 5 is left with a cookie of size 1, which is too small. Only 1 happy child. The right answer is 2: give 1 to the child with greed 1, and 6 to the child with greed 5.

</details>

## The Logic

1. Sort `g` and `s`
2. `child` is the least greedy child still waiting. It is also the number of happy children so far
3. Go through the cookies from smallest to largest (`cookie`)
4. If the cookie is big enough (`s[cookie] >= g[child]`), that child is happy, so move to the next child (`child++`)
5. If the cookie is too small, throw it away and try the next cookie
6. Stop when the cookies or the children run out, and return `child`

Example: `g = [1, 2, 3, 5]`, `s = [1, 1, 3, 6]`. Cookie 1 makes the child with greed 1 happy (`child = 1`). The next cookie 1 is too small for greed 2, so skip it. Cookie 3 makes greed 2 happy (`child = 2`). Cookie 6 makes greed 3 happy (`child = 3`). The cookies are over, so return `3`.

## Code (Java)

```java
class Solution {
    public int findContentChildren(int[] g, int[] s) {
        // sort children by greed and cookies by size
        Arrays.sort(g);
        Arrays.sort(s);

        // child = the least greedy child still waiting (also the number of happy children)
        int child = 0;

        // try the cookies from smallest to largest
        for (int cookie = 0; cookie < s.length && child < g.length; cookie++) {
            // cookie is big enough: that child is happy, move to the next child
            // (if it is too small, the loop just tries the next cookie)
            if (s[cookie] >= g[child]) child++;
        }

        // every child before `child` got a cookie
        return child;
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input: `g = [2, 1, 5, 3]`, `s = [1, 1, 3, 6]`. After sorting: `g = [1, 2, 3, 5]`, `s = [1, 1, 3, 6]`.

| Cookie `s[cookie]` | Waiting child `g[child]` | Fits? | `child` after |
|--------------------|--------------------------|-------|---------------|
| 1 | 1 | yes | 1 |
| 1 | 2 | no, skip | 1 |
| 3 | 2 | yes | 2 |
| 6 | 3 | yes | 3 |

The cookies are over, so the loop ends and we return `child`.

Answer: `3`

</details>

## Complexity

| Approach | Time | Extra space |
|----------|------|-------------|
| Version 1 | `O(n * m)`: for each child we scan all cookies | `O(m)`: the `used` array |
| Version 2 | `O(n log n + m log m)`: the two sorts; the walk after is only `O(n + m)` | `O(1)`: only a few variables (not counting the sort) |
