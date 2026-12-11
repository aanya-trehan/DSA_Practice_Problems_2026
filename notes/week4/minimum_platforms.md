# Minimum Number of Platforms Required for a Railway Station

**Question Link:** [takeUforward - Minimum Number of Platforms Required for a Railway](https://takeuforward.org/practice/dsa/minimum-number-of-platforms-required-for-a-railway?tab=problem)

**Pattern:** Greedy by Sorting

![Medium](https://img.shields.io/badge/Level-Medium-f59e0b?style=flat-square) ![Pattern](https://img.shields.io/badge/Pattern-Greedy_by_Sorting-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n_log_n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(1)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** The answer is the most trains in the station at the same moment. Sort the arrivals and the departures **separately**, then walk through the events in time order: an arrival adds 1 to a counter, a departure subtracts 1. The biggest the counter ever gets is the answer.

## The Question

Given the arrival and departure times of `n` trains, return the **minimum number of platforms** needed so that no train has to wait.

> Example: `Arrival = [900, 945, 955, 1100, 1500, 1800]`, `Departure = [920, 1200, 1130, 1150, 1900, 2000]` gives `3`

<details>
<summary><b>How to think about it</b></summary>
<br>

1. **Picture it.** Think of a hotel receptionist asking "how many rooms are occupied right now?" A guest checks in: +1. A guest checks out: -1. The hotel needs as many rooms as the highest number ever occupied at once. Trains are guests, platforms are rooms. So stand outside the station and watch the clock: each event is either a train arriving (one more platform in use) or a train leaving (one platform free).
2. **Count the busiest moment.** The most platforms in use at one time is the answer. In the example, at 11:00 the trains from 9:45, 9:55 and 11:00 are all in the station: 3.
3. **Brute force.** For every train, count how many other trains overlap with it. That is two loops and a four-case overlap check, so O(n²). Too slow, so we want to watch the clock instead.
4. **Sort the events.** If we list every arrival and departure in time order, we just keep a counter. But we do not even need to join them into one list.
5. **Two sorted arrays are enough.** We only need to know what happens next, not which train it belongs to. A departure frees a platform no matter which train it is. So sort `Arrival` on its own, sort `Departure` on its own, and keep a pointer in each. The smaller of the two pointed values is the next event.

</details>

## Ways to Solve It

| Approach | Idea | Note | Time | Space |
| --- | --- | --- | --- | --- |
| Brute force | For each train, count the trains that overlap it. | Needs a four-case overlap check. | O(n²) | O(1) |
| **Sort both arrays, two pointers (best)** | **Walk the arrivals and departures in time order with a counter.** | **Two sorts and one pass.** | **O(n log n)** | **O(1)** |

## Best Idea: Two pointers on two sorted arrays

Sort both arrays. Use `i` for the next arrival and `j` for the next departure. If the arrival comes first (or at the same time), `count++` and move `i`. Otherwise `count--` and move `j`. After each step, keep the biggest `count` seen.

> [!TIP]
> **Same time counts as an arrival.** If one train arrives at the minute another leaves, the arriving train needs its own platform, so the check is `<=`. If a question says the platform is free at that minute, change it to `<`.

## The Logic

1. Sort `Arrival` and `Departure`
2. Set `i = 0`, `j = 0`, `count = 0`, `maxCount = 0`
3. While `i < n` (arrivals are left):
   - If `Arrival[i] <= Departure[j]`: a train arrives, so `count++` and `i++`
   - Else: a train leaves, so `count--` and `j++`
   - Update `maxCount = max(maxCount, count)`
4. Return `maxCount`

The loop stops when `i` reaches `n`. Once every train has arrived, the counter can only go down, so it can never beat `maxCount`.

## Code (Java)

```java
class Solution {
    public int findPlatform(int[] Arrival, int[] Departure) {
        int n = Arrival.length;

        // sort both on their own, we only need the order of events
        Arrays.sort(Arrival);
        Arrays.sort(Departure);

        // i = next arrival, j = next departure
        int i = 0, j = 0;

        // count = trains in the station now, maxCount = the busiest moment
        int count = 0, maxCount = 0;

        // once every train has arrived, the count can only go down
        while (i < n) {
            // next event is an arrival (a tie counts as arrival), so a platform is used
            if (Arrival[i] <= Departure[j]) {
                count++;
                i++;
            }
            // next event is a departure, so a platform is free
            else {
                count--;
                j++;
            }

            // remember the busiest moment
            maxCount = Math.max(maxCount, count);
        }

        return maxCount;
    }
}
```

<details>
<summary><b>Dry run</b></summary>
<br>

Input: `Arrival = [900, 945, 955, 1100, 1500, 1800]`, `Departure = [920, 1200, 1130, 1150, 1900, 2000]`

After sorting, `Departure = [920, 1130, 1150, 1200, 1900, 2000]`.

| `Arrival[i]` | `Departure[j]` | Event | `count` | `maxCount` |
| --- | --- | --- | --- | --- |
| 900 | 920 | arrival | 1 | 1 |
| 945 | 920 | departure | 0 | 1 |
| 945 | 1130 | arrival | 1 | 1 |
| 955 | 1130 | arrival | 2 | 2 |
| 1100 | 1130 | arrival | 3 | 3 |
| 1500 | 1130 | departure | 2 | 3 |
| 1500 | 1150 | departure | 1 | 3 |
| 1500 | 1200 | departure | 0 | 3 |
| 1500 | 1900 | arrival | 1 | 3 |
| 1800 | 1900 | arrival | 2 | 3 |

`i` is now 6, which is `n`, so the loop stops. Answer: `3`.

</details>

<details>
<summary><b>Why is it fine to sort the two arrays separately?</b></summary>
<br>

Sorting separately breaks the pairs: after sorting, `Arrival[0]` may not belong to the train that departs at `Departure[0]`. That does not matter, because the counter only needs to know **when** each event happens, not **which train** it is. A departure at 11:30 frees a platform whichever train it was.

It also never leaves `j` ahead of `i`. A train must arrive before it departs, so at any time at least as many arrivals as departures have happened, and `Departure[j]` is always a real departure of a train that has already arrived.

If an interviewer says not to change the input, copy both arrays first, or use the one-list way below.

</details>

<details>
<summary><b>One list of events (does not change the input)</b></summary>
<br>

Join all events into one list. Each event is `{time, type}`, where type is `+1` for an arrival and `-1` for a departure. Sort by time, then add up the types as you go. The same sweep-line idea solves Meeting Rooms II (LeetCode 253).

```java
class Solution {
    public int findPlatform(int[] Arrival, int[] Departure) {
        int n = Arrival.length;

        // one list of 2n events, each event = {time, +1 or -1}
        int[][] events = new int[2 * n][2];

        for (int k = 0; k < n; k++) {
            // arrival event: one more platform in use
            events[k] = new int[]{Arrival[k], 1};
            // departure event: one platform freed
            events[n + k] = new int[]{Departure[k], -1};
        }

        // sort the events in time order
        Arrays.sort(events, (a, b) -> {
            // different times: the earlier time goes first
            if (a[0] != b[0]) {
                return a[0] - b[0];
            }
            // same time: arrival (+1) goes before departure (-1)
            return b[1] - a[1];
        });

        // count = trains in the station now, maxCount = the busiest moment
        int count = 0, maxCount = 0;

        for (int[] event : events) {
            // add +1 or -1 depending on the event type
            count += event[1];

            // remember the busiest moment
            maxCount = Math.max(maxCount, count);
        }

        return maxCount;
    }
}
```

The tie rule matters: without "arrival before departure" at the same time, a departure at 920 could be counted before an arrival at 920 and the answer would be too small.

Dry run (same example, events in sorted order):

| Time | Type | `count` | `maxCount` |
| --- | --- | --- | --- |
| 900 | +1 | 1 | 1 |
| 920 | -1 | 0 | 1 |
| 945 | +1 | 1 | 1 |
| 955 | +1 | 2 | 2 |
| 1100 | +1 | 3 | 3 |
| 1130 | -1 | 2 | 3 |
| 1150 | -1 | 1 | 3 |
| 1200 | -1 | 0 | 3 |
| 1500 | +1 | 1 | 3 |
| 1800 | +1 | 2 | 3 |
| 1900 | -1 | 1 | 3 |
| 2000 | -1 | 0 | 3 |

Time is O(n log n). Extra space is O(n) for the events list.

</details>

## Complexity

| Time | Extra space |
| --- | --- |
| O(n log n): two sorts, then one O(n) pass | O(1): only the pointers and counters (the sort is in place) |
