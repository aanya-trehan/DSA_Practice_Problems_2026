# Reverse Linked List

**Question Link:** [LeetCode 206 - Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

**Pattern:** In-place Reversal

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-In--place%20Reversal-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Given the head of a linked list, reverse it and return the new head.

```
Input:  1 -> 3 -> 2 -> 5 -> null
Output: 5 -> 2 -> 3 -> 1 -> null
```

We need to flip the direction of every arrow.

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Push all values into a stack. Walk the list again and pop the values back into the nodes. |
| **Optimal** | Walk the list once and flip each node's `next` to point to the node before it. Return `prev` at the end. |
| **Recursive** | Reverse the rest of the list first, then attach the current node at the end. |
| **Key rule** | Save the next node before you flip the link, or you lose the rest of the list. |

**Memory cue:** Flip each arrow one by one while moving forward.

---

## Approach 1: Brute Force (Stack)

<details>
<summary>Show brute force</summary>

Steps:

1. Initialize:
   * `temp = head`
   * empty stack
2. First pass:
   * Push `temp.data` into the stack, move `temp`
3. Second pass:
   * `temp = head` again
   * Write `stack.pop()` into `temp.data`, move `temp`
4. Return `head`

**Why does a stack work?**

* A stack gives back values in reverse order: last in, first out.
* So the last value goes into the first node.

**Why use `temp` and not move `head`?**

* We need `head` again for the second pass, so we never move it.

**What is the problem with this approach?**

* It only swaps the data. The links stay the same.
* It walks the list twice and uses `O(n)` extra space.
* The interviewer will ask you to remove the extra space.

```java
static Node reverseWithStack(Node head) {
    Deque<Integer> stack = new ArrayDeque<>();
    Node temp = head;                    // temp walks the list, head stays safe
    while (temp != null) {               // pass 1: push every value
        stack.push(temp.data);
        temp = temp.next;
    }
    temp = head;                         // go back to the start
    while (temp != null) {               // pass 2: pop values back, last one comes first
        temp.data = stack.pop();
        temp = temp.next;
    }
    return head;                         // same head node, only the data changed
}
```

Time: `O(2n)` · We walk the list twice.

Space: `O(n)` · The stack stores every value.

</details>

---

## Approach 2: Iterative (Optimal)

We use three pointers:

* `prev` → the node behind `curr`
* `curr` → the current node
* `next` → saves the next node before we flip the link

Steps:

1. Initialize:
   * `prev = null`
   * `curr = head`
2. Traverse while `curr != null`:
   * Store `next = curr.next`
   * Flip the link: `curr.next = prev`
   * Move `prev = curr`
   * Move `curr = next`
3. Return `prev` (new head)

<details>
<summary>Why</summary>

**What actually changes?**

* No node moves and no data changes. Only the `next` link of each node changes, to point backwards.

**Why store `next` first?**

* After `curr.next = prev`, `curr` no longer points to the rest of the list.
* If we did not save it, we would lose every node after `curr`.

**Why does the order matter?**

* Save `next`, flip the link, move `prev`, move `curr`. Always in this order.
* If you move `curr` before saving `next`, you cannot reach the next node.

**Why does `prev` start as null?**

* The first node becomes the last node. The last node must point to null.

**Why return `prev` and not `head`?**

* At the end, `curr` is null and `prev` is on the last node, which is now the first.
* `head` is still the old first node, which is now the last.

</details>

![Iterative dry run on 1 3 2 5](../images/week3/reverse_linked_list_iterative.png)

```java
static Node reverseIterative(Node head) {
    if (head == null || head.next == null) return head; // 0 or 1 node, nothing to reverse

    Node prev = null;                    // node behind curr, first node will point to null
    Node next = null;                    // saves the next node
    Node curr = head;                    // current node

    while (curr != null) {
        next = curr.next;                // 1. save the next node before the link breaks
        curr.next = prev;                // 2. flip the link to point backwards
        prev = curr;                     // 3. prev moves ahead
        curr = next;                     // 4. curr moves ahead
    }
    return prev;                         // curr is null now, prev is the new head
}
```

Time: `O(n)` · We walk the list once.

Space: `O(1)` · Only three pointers, no extra data structure.

---

## Approach 3: Recursive

Steps:

1. Base case: `head` is null or has one node → return `head`
2. `newHead = reverse(head.next)` → reverses everything after `head`
3. Fix the current node:
   * `front = head.next`
   * `front.next = head`
   * `head.next = null`
4. Return `newHead`

<details>
<summary>Why</summary>

**How does recursion solve it?**

* Break the big problem into smaller ones: 4 nodes → 3 → 2 → 1.
* 1 node is already reversed (base case). Using that, we solve 2, then 3, then 4.
* Trust the call to reverse the smaller list after `head`.
* Then only one link is left to fix: the one between `head` and the next node.

**Why is `front = head.next` the right node?**

* After the call, `head` still points to its old next node.
* That node is now the last node of the reversed part, so `head` goes after it.
* `front` is not `newHead`. `newHead` is the first node of the reversed part.

**Why `head.next = null`?**

* `head` is now the last node, so it must point to null.

**Why return `newHead` every time?**

* `newHead` is the last node of the original list. It stays the same on the way back.

</details>

![Recursion on 1 3 2 5](../images/week3/reverse_linked_list_recursion.png)

```java
static Node reverseRecursive(Node head) {
    if (head == null || head.next == null) {
        return head;                     // base case: 0 or 1 node, nothing to reverse
    }
    Node newHead = reverseRecursive(head.next); // reverse everything after head
    Node front = head.next;              // head still points to the last node of the reversed part
    front.next = head;                   // front now points back to head
    head.next = null;                    // head is the last node now
    return newHead;                      // the new head never changes on the way back
}
```

Time: `O(n)` · One call per node.

Space: `O(n)` · The recursion stack holds one call per node.

---

## Interview One-Liner

> "I walk the list once and flip each node's next pointer to the node before it. I save the next node first so I don't lose the rest of the list. At the end, prev is the new head."

**Same pattern:** Reverse Nodes in k-Group, Palindrome Linked List, Reorder List