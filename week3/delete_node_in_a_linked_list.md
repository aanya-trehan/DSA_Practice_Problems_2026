# Delete Node in a Linked List

**Question Link:** [LeetCode 237 - Delete Node in a Linked List](https://leetcode.com/problems/delete-node-in-a-linked-list/)

**Pattern:** Copy Next and Skip

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Copy%20Next%20and%20Skip-blue) ![Time](https://img.shields.io/badge/Time-O(1)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given **only the node to delete**, not the head. The node is never the last node. Delete it from the list.

```
list: 4 -> 5 -> 1 -> 9,  node = 5
after: 4 -> 1 -> 9
```

---

## Quick Revision

| | |
|---|---|
| **Problem** | We don't have the head, so we can't reach the node before it. |
| **Trick** | Copy the next node's value into this node, then skip the next node. |
| **Key point** | We don't really delete this node. We make it look like the next node, and delete the next one instead. |

**Memory cue:** Become your next node, then skip it.

---

## Approach: Copy Next and Skip

Steps:

1. Copy the next node's value into this node
2. Skip the next node: `node.next = node.next.next`

Example: `4→5→1→9`, delete 5.
- Copy 1 into the 5 node: `4→1→1→9`
- Skip the second 1: `4→1→9` ✅

<details>
<summary>Why</summary>

**Why not delete it the normal way?**

* The normal way needs the node before it, so we can change its link.
* We only have the node itself, and we can't walk backwards.

**Why does the question say the node is never the last one?**

* The trick needs a next node to copy from.
* If it were the last node, there would be nothing to copy, and no way to fix the node before it.

</details>

```java
static void deleteNode(Node node) {
    node.data = node.next.data;              // step 1: become the next node
    node.next = node.next.next;              // step 2: skip the next node
}
```

Time: `O(1)` · Two lines, no loop.

Space: `O(1)` · Nothing extra.

---

## Interview One-Liner

> "I don't have the previous node, so I copy the next node's value into this node and skip the next node. O(1) time and space. It works because the node is never the tail."
