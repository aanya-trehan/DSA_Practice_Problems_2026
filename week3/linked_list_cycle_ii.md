# Linked List Cycle II

**Question Link:** [LeetCode 142 - Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

**Pattern:** Fast and Slow Pointers

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Fast%20%26%20Slow%20Pointers-blue) ![Time](https://img.shields.io/badge/Time-O(n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Given the head of a linked list, return the node where the loop starts. If there is no loop, return `null`.

Return the node itself, not its value.

```
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8
               ^                   |
               |___________________|
```

Here, node 8 points back to node 4. So the loop starts at node 4, and the answer is node 4.

This builds on [Linked List Cycle](linked_list_cycle.md). Do that one first.

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Traverse the LL and store each node in a HashSet. The first node that is already in the HashSet is the loop start. If you reach the end, return null. |
| **Optimal** | First, find where slow and fast meet, like in Linked List Cycle. Then move slow back to the head and move both by 1 step. The node where they meet again is the loop start. |
| **Why it works** | The head and the meeting point are the same distance from the loop start. |

**Memory cue:** One walker starts from the head, one from the meeting point. They walk at the same speed and meet at the door of the loop.

---

## Approach 1: Brute Force (Hashing)

Steps:

1. Initialize:
   * `temp = head`
   * empty `HashSet<Node>`
2. Traverse while `temp != null`:
   * `temp` already in set → return `temp` (loop start)
   * Else add `temp`, move `temp = temp.next`
3. `temp` reaches `null` → return `null`

<details>
<summary>Why</summary>

**Why is the first repeated node the loop start?**

* We walk the straight part first, then enter the loop.
* The first node we visit twice is the node where we came back into the loop. That is the start.

**Why store the node and not its value?**

* Two different nodes can have the same value.
* Storing values could give the wrong node as the start.

**What is the problem with this approach?**

* The set stores every node, so it uses `O(n)` extra space.
* The interviewer will ask you to solve it without extra space.

</details>

```java
static Node startHashing(Node head) {
    Set<Node> seen = new HashSet<>();         // stores nodes, not values
    Node temp = head;
    while (temp != null) {
        if (seen.contains(temp)) return temp; // first repeated node is the loop start
        seen.add(temp);
        temp = temp.next;
    }
    return null;                              // we reached the end, so there is no loop
}
```

Time: `O(n)` · We visit each node once. Each HashSet check and add is `O(1)`.

Space: `O(n)` · The HashSet stores every node.

---

## Approach 2: Slow and Fast Pointers (Optimal)

**Phase 1: Detect Cycle**

* Use fast & slow pointers
* If they meet → cycle exists

**Phase 2: Find Cycle Start**

* Move `slow` back to head
* Keep `fast` at meeting point
* Move both 1 step at a time
* Where they meet again = start of cycle

Steps:

1. Initialize:
   * `slow = head`
   * `fast = head`
2. Find the meeting point:
   * Move `slow` by 1
   * Move `fast` by 2
   * If they meet → go to step 3
   * If fast reaches `null` → no loop, return `null`
3. Find the start:
   * `slow = head` (fast stays at the meeting point)
   * Move both by 1 until `slow == fast`
   * Return `slow` → loop start

<details>
<summary>Why</summary>

**Why do we need step 1 first?**

* If there is no loop, there is no start to find.
* Step 1 tells us if a loop exists, and gives us the meeting point.

**Is the meeting point the start?**

* Not always. In the example, they meet at node 6, but the loop starts at node 4.

**Why do they meet at the start in Phase 2?**

Name 3 distances:

* `L1` = head → loop start
* `d` = loop start → meeting point
* `rest` = meeting point → loop start (the rest of the loop)

When they meet in Phase 1:

* Slow walked `L1 + d` steps.
* Fast walks double, so it walked `2 × (L1 + d)` steps.
* Fast walked `L1 + d` steps more than slow. Those extra steps are one full round of the loop.
* So the loop length is `L1 + d`.
* The loop is also `d + rest`. So `rest = L1`.

That means the head and the meeting point are both `L1` steps from the loop start. Move both by 1 step, and they land on the loop start together.

Example: `L1 = 3`, `d = 2`. Slow walked 5, fast walked 10. The loop is 5, so `rest = 5 - 2 = 3 = L1`.

![Why phase 2 lands on the loop start](../images/week3/linked_list_cycle_ii_proof.png)

**Can I put `fast` at the head instead of `slow`?**

* Yes. Either pointer can go back to the head. Just move both by 1 step.

</details>

```java
static Node detectCycle(Node head) {
    Node slow = head;
    Node fast = head;
    while (fast != null && fast.next != null) {
        slow = slow.next;                   // slow moves 1 step
        fast = fast.next.next;              // fast moves 2 steps
        if (slow == fast) {                 // step 1 done: there is a loop
            slow = head;                    // step 2: slow goes back to head
            while (slow != fast) {          // both move 1 step until they meet
                slow = slow.next;
                fast = fast.next;
            }
            return slow;                    // they meet at the loop start
        }
    }
    return null;                            // fast reached the end, so there is no loop
}
```

Time: `O(n)` · Step 1 is the same as Linked List Cycle. Step 2 walks at most `L1` more steps.

Space: `O(1)` · Only two pointers, no extra data structure.

---

## Interview One-Liner

> "First I find where slow and fast meet. Then I move slow back to the head and move both one step at a time. The head and the meeting point are the same distance from the loop start, so they meet there."

**Same pattern:** Linked List Cycle, Middle of the Linked List, Length of Loop, Find the Duplicate Number
