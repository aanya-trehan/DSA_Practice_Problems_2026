# N Meetings in One Room

**Question Link:** [GeeksforGeeks - N Meetings in One Room](https://practice.geeksforgeeks.org/problems/n-meetings-in-one-room)

**Pattern:** Greedy by Sorting

![Easy](https://img.shields.io/badge/Level-Easy-22c55e?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Greedy_by_Sorting-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(n)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** Always take the meeting that **finishes first**. It gives the room back as early as possible, so it leaves the most time for the meetings after it.

## The Question

You are given the start times `start[]` and the end times `end[]` of `n` meetings. There is only **one room**, and two chosen meetings cannot overlap. A meeting also cannot start at the same time another one ends. Return the **most meetings** that can be held.

> Example: `start = [1, 3, 0, 5, 8, 5]`, `end = [2, 4, 6, 7, 9, 9]` gives `4`

<details>
<summary><b>How to think about it</b></summary>
<br>

We use the example above all the way through. The meetings, as (start, end): A(1,2), B(3,4), C(0,6), D(5,7), E(8,9), F(5,9).

1. **Picture it.** Six meetings on a timeline and one room. We want to fit in as many as we can.
2. **Start simple.** Try every group of meetings and keep the biggest group where nothing overlaps. With 6 meetings that is 2^6 = 64 groups, and it doubles with every extra meeting. Far too slow.
3. **Zoom in on the first pick.** Which meeting should go first? The one that starts earliest looks natural, so we pick C(0,6). But C holds the room until time 6, so A, B, D and F are all blocked. Only E is left, so we get just 2 meetings. A long meeting wastes the room.
4. **Notice what really matters.** What matters is when the room becomes **free again**. So pick the meeting that **ends first**: A, which ends at 2.
5. **Repeat.** Now only meetings that start after 2 are allowed. Pick the one among them that ends first: B, which ends at 4. Then the next one that starts after 4 and ends first: D, which ends at 7. Then E, which ends at 9.
6. **The algorithm falls out.** If we sort all meetings by end time, "the one that ends first" is just the next meeting in the list. We walk down the list once and remember `lastEnd`, the end of the last meeting we took. A meeting is taken only if it starts **after** `lastEnd`.
7. **When to stop.** When we reach the end of the list. The number of meetings we took is the answer.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Brute force | Try every group of meetings and keep the biggest one with no overlap. | Works, but far too slow. | O(2^n * n) | O(n) |
| **Sort by end time (best)** | **Sort by end time, then take every meeting that starts after the last chosen one ended.** | **One sort and one pass.** | **O(n log n)** | **O(n)** |

## Best Idea: Sort by end time

Sort the meetings by their end time. Then go through them in order and take a meeting only if it starts after the last chosen meeting ended. The sort is what makes "finishes first" easy to find.

> [!TIP]
> **Why is it safe?**
> - The meeting that ends first can always be part of a best answer. If a best answer starts with some other meeting, swap it for the one that ends first. It ends no later, so every other chosen meeting still fits.
> - A meeting that starts at or before `lastEnd` overlaps the one we already took, so skipping it is right.
> - Sorting puts the meetings in order of finish time, so one pass is enough. We never go back.

<details>
<summary><b>Why not start earliest or shortest first?</b></summary>
<br>

**Earliest start:** in the example, C(0,6) starts first and blocks almost everything. We get 2 meetings instead of 4.

**Shortest meeting:** take `(1,5)`, `(4,6)`, `(6,10)`. The shortest is `(4,6)`, but it overlaps both of the others, so we get 1 meeting. The best answer is 2: `(1,5)` and `(6,10)`. Sorting by end time gives 2.

</details>

## The Logic

1. Put each meeting's start and end together in one pair (`meetings[i] = {start[i], end[i]}`)
2. Sort the pairs by end time
3. Set `lastEnd = -1` (smaller than any start) and `count = 0`
4. For each meeting: if `start > lastEnd`, take it (`count++`, `lastEnd = end`)
5. Return `count`

Example: sorted by end, the meetings are A(1,2), B(3,4), C(0,6), D(5,7), E(8,9), F(5,9). A starts at 1, which is after -1, so take it (`lastEnd = 2`). B starts at 3, which is after 2, so take it (`lastEnd = 4`). C starts at 0, not after 4, so skip. D starts at 5, after 4, take it (`lastEnd = 7`). E starts at 8, after 7, take it (`lastEnd = 9`). F starts at 5, not after 9, so skip. `count = 4`.

## Code (Java)

```java
class Solution {
    public int maxMeetings(int[] start, int[] end) {
        int n = start.length;

        // put each meeting's start and end together in one pair
        int[][] meetings = new int[n][2];
        for (int i = 0; i < n; i++) {
            meetings[i][0] = start[i];
            meetings[i][1] = end[i];
        }

        // sort the pairs by end time
        Arrays.sort(meetings, (a, b) -> a[1] - b[1]);

        // lastEnd is smaller than any start, so the first meeting is always taken
        int lastEnd = -1;
        int count = 0;

        // go through the meetings in order of end time
        for (int[] meeting : meetings) {
            // this meeting starts after the last chosen one ended: take it
            if (meeting[0] > lastEnd) {
                count++;
                lastEnd = meeting[1];
            }
        }

        return count;
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input `start = [1, 3, 0, 5, 8, 5]`, `end = [2, 4, 6, 7, 9, 9]`. Read it from the top, one meeting at a time.

![N Meetings in One Room: the meetings sorted by end time, taken or skipped](images/n_meetings_in_one_room_timeline.png)
Answer: `4`

</details>

## Follow-up: return the meetings, not just the count

The interviewer may ask: "Which meetings did you pick? Give their positions (indexes), in the original order." Sorting by end time mixes up the original order, so we need to remember where each meeting came from. Only four things change.

1. Keep each meeting's original index in the pair: `{start, end, index}`
2. Sort by end time. If two meetings end at the same time, put the smaller index first, so the answer is always the same
3. When we take a meeting, add its `index` to a list (instead of `count++`)
4. At the end, sort the list, so the indexes come back in the original order

Example: `start = [5, 1, 3]`, `end = [7, 2, 4]`. Sorted by end time, the indexes come in the order `1, 2, 0`, and all three meetings fit. We sort the list and return `[0, 1, 2]`.

```java
class Solution {
    public List<Integer> maxMeetings(int[] start, int[] end) {
        int n = start.length;

        // keep the original index in each pair: {start, end, index}
        int[][] meetings = new int[n][3];
        for (int i = 0; i < n; i++) {
            meetings[i][0] = start[i];
            meetings[i][1] = end[i];
            meetings[i][2] = i;
        }

        // sort by end time, the smaller index first when end times are equal
        Arrays.sort(meetings, (a, b) -> a[1] != b[1] ? a[1] - b[1] : a[2] - b[2]);

        int lastEnd = -1;
        List<Integer> result = new ArrayList<>();

        for (int[] meeting : meetings) {
            // this meeting starts after the last chosen one ended: take it, remember its index
            if (meeting[0] > lastEnd) {
                result.add(meeting[2]);
                lastEnd = meeting[1];
            }
        }

        // sorting by end time mixed up the order, so put the indexes back in the original order
        Collections.sort(result);
        return result;
    }
}
```

For the main example this returns `[0, 1, 3, 4]`, which are meetings A, B, D and E. If the question counts meetings from 1, add 1 when adding to `result`. The time is still `O(n log n)` and the extra space is still `O(n)`.

## Complexity

| Approach | Time | Extra space |
| --- | --- | --- |
| Brute force | O(2^n * n): every group is checked | O(n) |
| Sort by end time | O(n log n): the sort; the walk after it is only O(n) | O(n): the array of pairs |
