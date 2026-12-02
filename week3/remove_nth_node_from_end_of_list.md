# Remove Nth Node From End of List

**Question Link:** [LeetCode 19 - Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

**Pattern:** Two Pointers (Fast and Slow with a gap)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Two%20Pointers%20(gap%20of%20n)-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given the head of a linked list and a number `n`. Remove the nth node from the end and return the head.

```
input:  1 -> 2 -> 3 -> 4 -> 5,  n = 2
output: 1 -> 2 -> 3 -> 5        (4 was 2nd from the end)

input:  1 -> 2 -> 3 -> 4 -> 5,  n = 5
output: 2 -> 3 -> 4 -> 5        (the head itself was removed)
```

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Count the length. Walk `count - n` nodes to reach the node before the target, then skip the target. |
| **Optimal** | Move fast `n` steps ahead. Then move slow and fast together until fast is on the last node. Slow is now just before the target. |
| **Key point** | To delete a node, we must stand on the node **before** it. That is why fast stops on the last node, not on null. |
| **Edge case** | If fast becomes null after moving `n` steps, the head is the one to remove. Return `head.next`. |

**Memory cue:** Keep a gap of n between the two pointers. When fast hits the end, slow is right before the node to delete.

---

## Approach 1: Brute Force (Count the Length)

<details>
<summary>Show brute force</summary>

Steps:

1. Count the length of the list
2. If count equals n, the head is the target, so return `head.next`
3. Walk `count - n` nodes to reach the node before the target
4. Skip the target: `temp.next = temp.next.next`
5. Return head

**Why `count - n`?**

* In `1→2→3→4→5` with n = 2, the target is node 4.
* We need to stand on node 3, the one before it. 5 - 2 = 3, so the 3rd node.

```java
static Node removeBrute(Node head, int n) {
    int count = 0;
    Node temp = head;
    while (temp != null) {                   // step 1: count the length
        count++;
        temp = temp.next;
    }

    if (count == n) return head.next;        // step 2: the head is the target

    int res = count - n;                     // step 3: reach the node before the target
    temp = head;
    while (temp != null) {
        res--;
        if (res == 0) break;
        temp = temp.next;
    }

    temp.next = temp.next.next;              // step 4: skip the target
    return head;
}
```

Time: `O(2n)` in the worst case · One pass to count, and up to one more pass to reach the node (when n = 1).

Space: `O(1)` · Only a few pointers.

</details>

---

## Approach 2: Fast and Slow Pointers (Optimal)

**The idea:** in the brute force we walked `count - n` steps. We can get the same walk without knowing the count: put fast `n` steps ahead, then move both together.

Steps:

1. Move fast n steps ahead
2. If fast is null, the head itself is the one to remove, so return `head.next`
3. Move both until `fast.next == null` (fast stops on the last node, not null)
4. Now slow is just before the target, so do `slow.next = slow.next.next`
5. Return head

![remove nth node gap](../images/week3/remove_nth_node_from_end_gap.png)

Example: `1→2→3→4→5` with n = 2. Fast moves 2 steps to node 3. Then both move until fast is on node 5. Slow is on node 3, so it skips node 4 and you get `1→2→3→5` ✅

<details>
<summary>Why</summary>

**Why does slow end just before the target?**

* Fast starts `n` nodes ahead, and the gap never changes.
* When fast is on the last node, slow is `n` nodes behind it, which is the node just before the nth from the end.

**Why stop at `fast.next == null` and not `fast == null`?**

* If we went until fast is null, slow would land **on** the target.
* We can't delete a node while standing on it. We need the node before it to change its link.

**Why does fast being null mean "remove the head"?**

* Fast moved `n` steps and fell off the list, so the list has exactly `n` nodes.
* The nth node from the end is then the first node, the head.

**Why is this better than the brute force?**

* Both are `O(n)`, but this is one pass instead of up to two.
* Fast walks the whole list exactly once in total.

</details>

```java
static Node removeNthFromEnd(Node head, int n) {
    Node fast = head;
    for (int i = 0; i < n; i++) {            // step 1: move fast n steps ahead
        fast = fast.next;
    }

    if (fast == null) return head.next;      // step 2: the head is the target

    Node slow = head;
    while (fast.next != null) {              // step 3: fast stops on the last node
        slow = slow.next;
        fast = fast.next;
    }

    slow.next = slow.next.next;              // step 4: skip the target
    return head;
}
```

Time: `O(n)` · Fast walks the list once in total.

Space: `O(1)` · Only two pointers.

---

## Interview One-Liner

> "I move fast n steps ahead, then move slow and fast together until fast is on the last node. Slow is then just before the node to remove, so I skip it. If fast falls off after n steps, the head is the target, so I return head.next. One pass, O(1) space."
