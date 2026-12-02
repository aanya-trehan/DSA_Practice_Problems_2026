# Reorder List

**Question Link:** [LeetCode 143 - Reorder List](https://leetcode.com/problems/reorder-list/)

**Pattern:** Middle + Reverse + Merge (combo)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Middle%20%2B%20Reverse%20%2B%20Merge-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Reorder the list to: first, last, second, second last, third, ... Change the links, not the values.

```
input:  1 -> 2 -> 3 -> 4 -> 5
output: 1 -> 5 -> 2 -> 4 -> 3

input:  1 -> 2 -> 3 -> 4
output: 1 -> 4 -> 2 -> 3
```

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Put all nodes in an array, then link them from both ends: first, last, second, second last... |
| **Optimal** | Find the middle, reverse the second half, then merge the two halves one node from each. |
| **Key point** | Reversing the second half lets us walk "from the end" forward. The three parts are #876, #206 and a merge like #21. |

**Memory cue:** Split, flip the back half, zip them together.

---

## Approach 1: Brute Force (Array)

<details>
<summary>Show brute force</summary>

Steps:

1. Put every node in an array
2. Use two indexes, `i` at the start and `j` at the end
3. Link `i` → `j` → `i + 1` and move both inward, until they meet
4. Set the last node's `next` to null

```java
static void reorderBrute(Node head) {
    if (head == null || head.next == null) return;

    // put every node in an array
    List<Node> nodes = new ArrayList<>();
    Node temp = head;
    while (temp != null) {
        nodes.add(temp);
        temp = temp.next;
    }

    // link from both ends, moving inward
    int i = 0, j = nodes.size() - 1;
    while (i < j) {
        nodes.get(i).next = nodes.get(j);
        i++;
        if (i == j) break;
        nodes.get(j).next = nodes.get(i);
        j--;
    }

    // the last node ends the list
    nodes.get(i).next = null;
}
```

Time: `O(n)` · One pass to fill, one to link.

Space: `O(n)` · The array.

</details>

---

## Approach 2: Middle + Reverse + Merge (Optimal)

Step 1 → get middle, Step 2 → reverse the second half, Step 3 → merge

Steps:

1. **Find the middle** with slow and fast (M1, the same loop as Palindrome #234: `fast.next != null && fast.next.next != null`)
2. **Cut and reverse:** reverse `slow.next` to get the second half, then cut with `slow.next = null`
3. **Merge:** take one node from the first half, then one from the second, and repeat until the second half runs out

![reorder list steps](../images/week3/reorder_list_steps.png)

Example: `1→2→3→4→5`
- Middle is 3, so the halves are `1→2→3` and `4→5`
- Reverse the second half: `5→4`
- Merge: 1, 5, 2, 4, 3 ✅

<details>
<summary>Why</summary>

**Why reverse the second half?**

* We need the nodes from the end in backwards order (5, then 4...), but a singly linked list only walks forward.
* After reversing, the second half starts with the last node, so we can walk it forward.

**Why M1 (first middle) and not M2?**

* With M1, the first half is equal to or one longer than the second half.
* The merge stops when the second half runs out, and the extra middle node is already at the end of the first half.

**Why stop when `second` is null?**

* The second half is never longer than the first, so once it's empty, every node has been placed.

**Why save `firstNext` and `secondNext` first?**

* We change `first.next` and `second.next`, so we'd lose the rest of both halves otherwise.

</details>

```java
static void reorderList(Node head) {
    // 0 or 1 node, nothing to reorder
    if (head == null || head.next == null) return;

    // step 1: find the middle (M1)
    Node slow = head;
    Node fast = head;
    while (fast.next != null && fast.next.next != null) {
        slow = slow.next;
        fast = fast.next.next;
    }

    // step 2: reverse the second half, then cut it off
    Node second = reverse(slow.next);
    slow.next = null;

    // step 3: merge, one node from each half
    Node first = head;
    while (second != null) {
        // save the rest of both halves
        Node firstNext = first.next;
        Node secondNext = second.next;

        // first -> second -> rest of first
        first.next = second;
        second.next = firstNext;

        // move both forward
        first = firstNext;
        second = secondNext;
    }
}

// reverse helper (same as #206)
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

Time: `O(n)` · Half a pass to find the middle, half to reverse, half to merge.

Space: `O(1)` · Only pointers.

---

## Interview One-Liner

> "I find the middle with slow and fast, reverse the second half, then merge the two halves by taking one node from each. That gives first, last, second, second last... in O(n) time and O(1) space."
