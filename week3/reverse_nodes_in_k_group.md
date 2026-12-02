# Reverse Nodes in k-Group

**Question Link:** [LeetCode 25 - Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

**Pattern:** In-place Reversal (cut, reverse, re-attach)

![Hard](https://img.shields.io/badge/Level-Hard-red) ![Pattern](https://img.shields.io/badge/Pattern-In--place%20Reversal-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Reverse the nodes of the list `k` at a time. If fewer than `k` nodes are left at the end, leave them as they are.

```
input:  1 -> 2 -> 3 -> 4 -> 5,  k = 2
output: 2 -> 1 -> 4 -> 3 -> 5     (5 is alone, so it stays)

input:  1 -> 2 -> 3 -> 4 -> 5,  k = 3
output: 3 -> 2 -> 1 -> 4 -> 5     (4, 5 are fewer than 3, so they stay)
```

---

## Quick Revision

| | |
|---|---|
| **Optimal** | Take one group of k, cut it off, reverse it, and attach it back. Save the node before the group and the node after it, so we can re-attach. |
| **Key point** | After reversing, the group's old first node becomes its last node. It connects to the rest, and it is the "node before" for the next group. |
| **Edge case** | If fewer than k nodes are left, stop and leave them. |

**Memory cue:** Cut, reverse, attach back, move on.

---

## Approach: Cut, Reverse, Attach Back (Optimal)

Steps:

1. Put a dummy node before head, and set `prev = dummy`
2. Save `start = prev.next` (the group's first node)
3. Walk k steps from `prev` to reach `end`. If you hit null, fewer than k are left, so stop
4. Save `endNext = end.next`, then cut: `end.next = null`
5. `newHead = reverse(start)`
6. `prev.next.next = endNext` (the old start, now last, connects to the rest)
7. `prev.next = newHead` (the node before connects to the new front)
8. `prev = start` (the old start is the node before the next group), then repeat
9. Return `dummy.next`

Example: `dummy→1→2→3→4`, k = 2
- First group: `prev = dummy`, `start = 1`, `end = 2`, `endNext = 3`
- After reversing and re-linking: `dummy→2→1→3→4`
- `prev = 1` (the old start)
- Second group: `start = 3`, `end = 4`, `endNext = null`
- After: `dummy→2→1→4→3` ✅

<details>
<summary>Why</summary>

**Why save the node before and the node after?**

* We cut the group off to reverse it alone.
* To put it back, we need both ends: the node before it and the node after it.

**Why does the order of steps 6 and 7 matter?**

* Before step 7, `prev.next` is still the old start, so `prev.next.next` means "the old start's next".
* After step 7, `prev.next` is the new head, so `prev.next.next` would point somewhere else.

**Why `prev = start`?**

* After reversing, the old start is the last node of this group.
* So it is the node right before the next group.

**Why a dummy node?**

* The first group has no node before it. The dummy gives it one, so every group is handled the same way.

**Why save `start` and not just use `prev.next`?**

* After step 7, `prev.next` is the new head, so we lose the old start.
* Saving it costs one variable, and saves walking k steps again to find it.

</details>

```java
static Node reverseKGroup(Node head, int k) {
    Node dummy = new Node(-1);               // step 1: the first group gets a "node before"
    dummy.next = head;
    Node prev = dummy;

    while (true) {                           // one loop round = one group
        // save the group's first node (start)
        Node start = prev.next;

        // walk k steps from prev to find end
        Node end = prev;
        for (int i = 0; i < k && end != null; i++) {
            end = end.next;
        }
        // if end becomes null -> fewer than k left -> break
        if (end == null) break;

        // save endNext, then cut: end.next = null
        Node endNext = end.next;
        end.next = null;

        // reverse the group, get newHead
        Node newHead = reverse(start);

        // attach the back: prev.next.next = endNext
        prev.next.next = endNext;
        // attach the front: prev.next = newHead
        prev.next = newHead;

        // move prev to start for the next group
        prev = start;                        // start becomes the end after reversing
    }

    return dummy.next;                       // step 9
}

static Node reverse(Node head) {
    if (head == null || head.next == null) return head; // 0 or 1 node, nothing to reverse
    Node prev = null;
    Node next = null;
    Node curr = head;
    while (curr != null) {
        next = curr.next;
        curr.next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}
```

Time: `O(n)` · Each node is visited a constant number of times (once to find the group, once to reverse it).

Space: `O(1)` · Only pointers.

---

## Interview One-Liner

> "I use a dummy node and a prev pointer before each group. I find the group's end k steps away, save the node after it, cut, reverse the group, and attach it back on both sides. The old start becomes the group's tail and the new prev. If fewer than k nodes are left, I stop. O(n) time, O(1) space."
