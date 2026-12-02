# Rotate List

**Question Link:** [LeetCode 61 - Rotate List](https://leetcode.com/problems/rotate-list/)

**Pattern:** Make a Circle, then Cut

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Make%20a%20Circle%2C%20then%20Cut-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Rotate the linked list to the right by `k` places. Each rotation moves the last node to the front.

```
input:  1 -> 2 -> 3 -> 4 -> 5,  k = 2
step 1: 5 -> 1 -> 2 -> 3 -> 4
step 2: 4 -> 5 -> 1 -> 2 -> 3   (answer)
```

---

## Quick Revision

| | |
|---|---|
| **Optimal** | Count the length and find the tail. Link the tail to the head to make a circle. Walk `n - k` steps from the tail to the new tail, then cut. |
| **Key point** | Rotating by k just moves the last k nodes to the front. |
| **Why `k % n`** | Every n rotations is a full circle back to the start, so only `k % n` rotations matter. |

**Memory cue:** Make a circle, walk n - k, cut.

---

## Approach: Make a Circle, then Cut (Optimal)

Steps:

1. If the list is empty, has one node, or k is 0, return head
2. Walk to the tail and count the length n
3. Link the tail to the head (now it's a circle)
4. `k = k % n` (remove full circles)
5. Walk n - k steps from the tail to reach the new tail
6. The new head is `newTail.next`, then do `newTail.next = null`
7. Return the new head

Example: `1→2→3→4→5` with k = 2
- Link 5 back to 1, making a circle
- Walk n - k = 3 steps from the tail: 5 → 1 → 2 → 3. Node 3 is the new tail
- The new head is `3.next`, which is 4. Save it first, then do `3.next = null`
- Result: `4→5→1→2→3` ✅

<details>
<summary>Why</summary>

**Why `k % n`?**

* `%` gives the remainder: what's left after taking out full groups.
* With 5 nodes, 5 rotations is a full circle, so k = 7 is the same as 7 % 5 = 2.
* Careful: it's `k % n`, not `n % k`.

**Why make a circle?**

* In a circle, the answer is already there. We only have to decide where to cut.

**Why n - k steps?**

* The last k nodes move to the front, so the first n - k nodes stay behind them.
* That makes the (n - k)th node the new tail. From the tail, n - k steps lands exactly on it.

**What if `k % n` is 0?**

* The loop walks n steps, the full circle, back to the old tail.
* We cut there, and the list comes back unchanged. That's correct.

</details>

```java
static Node rotateRight(Node head, int k) {
    if (head == null || head.next == null || k == 0) return head; // step 1

    Node current = head;
    int count = 0;
    while (current.next != null) {           // step 2: walk to the tail and count
        count++;
        current = current.next;
    }
    count++;                                 // count the tail too

    current.next = head;                     // step 3: make a circle
    k = k % count;                           // step 4: remove full circles

    for (int i = 0; i < count - k; i++) {    // step 5: walk n - k steps to the new tail
        current = current.next;
    }

    Node newhead = current.next;             // step 6: save the new head, then cut
    current.next = null;

    return newhead;                          // step 7
}
```

Time: `O(n)` · One pass to count, then at most n more steps.

Space: `O(1)` · Only pointers.

---

## Interview One-Liner

> "I find the length and the tail, link the tail to the head to make a circle, and reduce k with k % n. Then I walk n - k steps from the tail to the new tail, take its next as the new head, and cut. O(n) time, O(1) space."
