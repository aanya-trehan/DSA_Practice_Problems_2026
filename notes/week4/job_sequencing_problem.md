# Job Sequencing Problem

**Pattern:** Greedy by Sorting

> [!TIP]
> Take the jobs with the **biggest profit first**, and put each one in the **latest free time box** before its deadline. Late boxes keep the early boxes free for jobs with tight deadlines.

---

## The Question

You are given `n` jobs. Each job is `{id, deadline, profit}`.

- Every job takes 1 unit of time (one day), and only one job runs at a time.
- You earn the profit only if the job is done by its deadline.
- Return the **number of jobs done** and the **maximum profit**.

## Example

```text
Input:  jobs = {{1, 4, 20}, {2, 1, 10}, {3, 1, 40}, {4, 1, 30}}
Output: [2, 60]
```

Job 3 (profit 40) takes day 1 and job 1 (profit 20) takes day 4. Jobs 2 and 4 find no free day.

---

<details>
<summary><b>How to think about it</b></summary>

The jobs as (id, deadline, profit) are (1, 4, 20), (2, 1, 10), (3, 1, 40), (4, 1, 30).

1. **Picture it**
   - Days are a row of boxes: box 0 is day 1, box 1 is day 2, and so on.
   - A job with deadline 4 can use boxes 0 to 3. A job with deadline 1 can only use box 0.
   - Each box holds one job.

2. **Start simple**
   - Try every set of jobs and check if they all fit.
   - With 4 jobs that is 16 sets, and the count doubles with every job. Far too slow.

3. **Notice the fight**
   - Jobs 2, 3 and 4 all have deadline 1, and only one of them fits in box 0.
   - The best one to keep is job 3 (profit 40), so profit decides who wins.

4. **Biggest profit first**
   - Order by profit: job 3 (40), job 4 (30), job 1 (20), job 2 (10).

5. **Where to put each job**
   - Job 3 goes in box 0.
   - Job 4 only has box 0, which is taken, so skip it.
   - Job 1 has deadline 4, so put it in the **latest** box, box 3.
   - Job 2 only has box 0, which is taken, so skip it.
   - Total: 2 jobs, profit 40 + 20 = 60.

6. **Why is it safe?**
   - When two jobs fight for the same box, the one with more profit was looked at first, so it gets the box.
   - A job in a late box blocks nobody who needs an early box. That is why we start at the deadline and not at box 0.

7. **The algorithm falls out**
   - Sort by profit, highest first.
   - For each job, look at its boxes from the deadline backwards.
   - Take the first free box. If there is none, skip the job.

![dry run](images/job_sequencing_dry_run.png)

</details>

---

## Approach

1. Sort the jobs by profit, highest first.
2. Find the biggest deadline, and make a `slot` array with one entry per box. `-1` means the box is free.
3. Start with `count = 0` and `totalProfit = 0`.
4. For each job, look at the boxes from `deadline - 1` down to `0`:
   - First free box: put the job id there, add 1 to `count`, add the profit to `totalProfit`, and stop looking.
   - No free box: skip the job.
5. Return `count` and `totalProfit`.

---

## Code

```java
class Solution {
    public int[] JobScheduling(int[][] jobs) {
        // sort jobs by profit, highest first (a job is {id, deadline, profit})
        Arrays.sort(jobs, (a, b) -> b[2] - a[2]);

        // maxDeadline = the last time box we may need
        int maxDeadline = 0;
        for (int[] job : jobs) {
            maxDeadline = Math.max(maxDeadline, job[1]);
        }

        // slot[t] = id of the job done in box t (day t + 1), -1 means free
        int[] slot = new int[maxDeadline];
        Arrays.fill(slot, -1);

        // count = jobs done, totalProfit = profit earned
        int count = 0;
        int totalProfit = 0;

        // go through the jobs, biggest profit first
        for (int[] job : jobs) {
            // try the latest box before the deadline, then the earlier ones
            for (int t = job[1] - 1; t >= 0; t--) {
                // the box is free: do the job here and stop looking
                if (slot[t] == -1) {
                    slot[t] = job[0];
                    count++;
                    totalProfit += job[2];
                    break;
                }
            }
        }

        // number of jobs done and the maximum profit
        return new int[]{count, totalProfit};
    }
}
```

---

## Time and Space Complexity

Let `n` be the number of jobs and `d` be the biggest deadline.

- **Time: `O(n log n + n × d)`**
  - Sorting the jobs by profit takes `O(n log n)`.
  - Each job may look at up to `d` boxes before it finds a free one, so `O(n × d)`.
  - When `d` is about `n`, that is `O(n²)`.
- **Auxiliary Space: `O(d)`**
  - The `slot` array has one entry per box.
- **Output Space: `O(1)`**
  - Only two numbers are returned: `count` and `totalProfit`.

| Approach | Idea | Time | Auxiliary Space |
|---|---|---|---|
| Brute force | Try every set of jobs, check if it fits, keep the best profit | `O(2^n × n)` | `O(n)` |
| **Profit first, latest free box (main)** | Sort by profit, put each job in the latest free box | `O(n log n + n × d)` | `O(d)` |
| Profit first, sorted set of free days | Find the latest free day in `O(log d)` | `O(n log n + d log d)` | `O(d)` |

---

<details>
<summary><b>Why the latest free box, not the first one?</b></summary>

Take two jobs: A has deadline 2 and profit 50, B has deadline 1 and profit 40. A comes first because 50 > 40.

- A in the **first** free box (box 0): B only has box 0, which is taken, so B is lost. Profit 50.
- A in the **latest** free box (box 1): B takes box 0. Profit 90.

</details>

<details>
<summary><b>How the sort works</b></summary>

A job is an int array `{id, deadline, profit}`, so `a[2]` is the profit of `a`.

- `Arrays.sort` asks which of two jobs goes first.
- `b[2] - a[2]` is positive when `b` has more profit, so `b` goes first.
- That sorts the biggest profit first. (`a[2] - b[2]` would sort the smallest first.)

</details>

<details>
<summary><b>Why <code>deadline - 1</code>? (and the one box too many mistake)</b></summary>

Days start at 1 but array positions start at 0, so day `d` is box `d - 1`.

| Day | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Box (`slot` position) | 0 | 1 | 2 | 3 |

A job with deadline 4 may use days 1 to 4, which are boxes 0 to 3. So the loop starts at `job[1] - 1 = 3`.

- If it started at `job[1] = 4`, it would read `slot[4]`, but `slot` has only 4 entries (positions 0 to 3), so the code would crash.
- If the array were made one bigger to avoid the crash, box 0 would become an extra day that does not exist.

Example of that mistake: jobs `{1, 1, 20}` and `{2, 1, 10}` both have deadline 1, so only one fits. With the extra box both get a box (profit 30, 2 jobs). The right answer is profit 20 and 1 job.

Another way that also works: make `slot` one bigger, use boxes 1 to `maxDeadline` as the days, start the loop at `job[1]` and stop at box 1. Then box 0 is never used.

</details>

<details>
<summary><b>Follow-up: which jobs were done, in time order?</b></summary>

The `slot` array already holds the job ids, so read it from the first box to the last and skip the free boxes.

```java
// collect the ids in time order, skipping free boxes
List<Integer> done = new ArrayList<>();
for (int t = 0; t < maxDeadline; t++) {
    if (slot[t] != -1) {
        done.add(slot[t]);
    }
}
```

For the main example `slot = [3, -1, -1, 1]`, so `done = [3, 1]`.

</details>

<details>
<summary><b>Faster: keep the empty days in a sorted set</b></summary>

The slow part is walking back box by box to find a free one. Instead, keep the empty days in a `TreeSet`.

1. `free` holds the days that are still empty, from day 1 to `maxDeadline`. Here the days are used directly, so there is no `- 1`.
2. `free.floor(x)` gives the biggest empty day that is `<= x`, or `null` if there is none.
3. If there is such a day, do the job on it and remove that day from the set.

```java
public int[] JobSchedulingFree(int[][] jobs) {
    // sort jobs by profit, highest first
    Arrays.sort(jobs, (a, b) -> b[2] - a[2]);

    // maxDeadline = the last day we may need
    int maxDeadline = 0;
    for (int[] job : jobs) {
        maxDeadline = Math.max(maxDeadline, job[1]);
    }

    // free = the days that are still empty, from day 1 to maxDeadline
    TreeSet<Integer> free = new TreeSet<>();
    for (int day = 1; day <= maxDeadline; day++) {
        free.add(day);
    }

    int count = 0;
    int totalProfit = 0;

    for (int[] job : jobs) {
        // the latest empty day on or before the deadline (null if there is none)
        Integer day = free.floor(job[1]);

        // there is one: do the job on that day and remove the day from the set
        if (day != null) {
            free.remove(day);
            count++;
            totalProfit += job[2];
        }
    }
    return new int[]{count, totalProfit};
}
```

- **Time: `O(n log n + d log d)`**
  - Each `floor` and `remove` takes about `O(log d)`.
- **Auxiliary Space: `O(d)`**
  - The set holds up to `d` days.
- A Union-Find over the boxes also makes it about `O(n log n)`. It is usually not needed.

</details>
