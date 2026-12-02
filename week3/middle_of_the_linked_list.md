# Middle of the Linked List

**Question Link:** [LeetCode 876 - Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)

**Pattern:** Fast and Slow Pointers

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-Fast%20%26%20Slow%20Pointers-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Given the head of a linked list, return the middle node. If there are two middle nodes, return the second one.

Return the node itself, not its value.

```
Odd  (5 nodes): 1 -> 2 -> 3 -> 4 -> 5         middle = 3
Even (6 nodes): 1 -> 2 -> 3 -> 4 -> 5 -> 6    middle = 4 (the second middle)
```

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Count the nodes to get `n`. The middle is node number `n / 2 + 1`. Walk to it. |
| **Optimal** | Move `slow` by 1 and `fast` by 2. When `fast` reaches the last node or null, `slow` is at the middle. |
| **Why it works** | `fast` moves twice as fast. So when `fast` has covered the whole list, `slow` has covered half. |

**Memory cue:** Two people walk from the same spot, one at double speed. When the fast one reaches the end, the slow one is halfway.

---

## Approach 1: Brute Force (Count, then Walk)

<details>
<summary>Show brute force</summary>

Steps:

1. Count the nodes:
   * `temp = head`, `count = 0`
   * Walk to null, add 1 for each node
2. Find the middle number:
   * `midNode = count / 2 + 1`
3. Walk again from `head`:
   * `temp` starts on node 1
   * Move `temp` forward `midNode - 1` times → it lands on node `midNode`
   * Return `temp`

**Why `n / 2 + 1`?**

* `n = 5`: 5 / 2 = 2, plus 1 = node 3. Correct.
* `n = 6`: 6 / 2 = 3, plus 1 = node 4. That is the second middle. Correct.

**What is the problem with this approach?**

* It walks the list twice: once to count, once to reach the middle.
* The interviewer will ask you to do it in one pass.

```java
static Node middleBrute(Node head) {
    int count = 0;
    Node temp = head;
    while (temp != null) {               // pass 1: count the nodes
        count++;
        temp = temp.next;
    }
    int midNode = count / 2 + 1;         // the middle is node number count/2 + 1
    temp = head;                         // temp is on node 1
    for (int i = 1; i < midNode; i++) {  // pass 2: move until temp is on node midNode
        temp = temp.next;
    }
    return temp;
}
```

Time: `O(n + n/2)` · One full pass to count, then half a pass to reach the middle.

Space: `O(1)` · Only a counter and a pointer.

</details>

---

## Approach 2: Tortoise and Hare (Optimal)

We use two pointers, both starting at `head`:

* `slow` → moves 1 step at a time
* `fast` → moves 2 steps at a time

Steps:

1. Initialize:
   * `slow = head`
   * `fast = head`
2. Traverse while `fast != null && fast.next != null`:
   * Move `slow` by 1
   * Move `fast` by 2
3. Return `slow` (middle node)

<details>
<summary>Why</summary>

**Why does `slow` end at the middle?**

* `fast` moves twice as fast as `slow`.
* When `fast` has covered the whole list, `slow` has covered half of it.

**Where does `fast` stop?**

* Odd length: `fast` stops on the last node, because `fast.next` is null.
* Even length: `fast` stops at null. It can never land on the last node.

**Why does `fast` land on null for even lengths?**

* `fast` starts at node 1 and jumps 2 at a time: 1, 3, 5, ...
* It only lands on odd-numbered nodes. With an even length, the last node is even, so `fast` jumps past it to null.

**Why check both `fast` and `fast.next`?**

* `fast != null` handles the even case.
* `fast.next != null` handles the odd case, and stops `fast.next.next` from crashing.

</details>

![Odd length: fast stops on the last node. Even length: fast stops at null.](../images/week3/middle_of_the_linked_list_odd_even.png)

```java
static Node middle(Node head) {
    Node slow = head;
    Node fast = head;
    while (fast != null && fast.next != null) { // stop at the last node or null
        slow = slow.next;                       // slow moves 1 step
        fast = fast.next.next;                  // fast moves 2 steps
    }
    return slow;                                // slow is at the middle
}
```

Time: `O(n/2)` · `fast` reaches the end in about n/2 steps, in one pass.

Space: `O(1)` · Only two pointers, no extra data structure.

---

## Interview One-Liner

> "I move slow by one step and fast by two. Fast covers double the distance, so when fast reaches the end, slow is at the middle. For an even length, this gives the second middle."

**Same pattern:** Linked List Cycle, Linked List Cycle II, Palindrome Linked List, Reorder List
