# Linked List Cycle

**Question Link:** [LeetCode 141 - Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)

**Pattern:** Fast and Slow Pointers

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-Fast%20%26%20Slow%20Pointers-blue) ![Time](<https://img.shields.io/badge/Time-O(n)-green>) ![Space](<https://img.shields.io/badge/Space-O(1)-green>)

---

## The Question

Given the head of a linked list, check if the list has a loop.

A loop means some node's `next` points back to an earlier node, so you can keep going round and round.

```
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> 8 -> 9
          ^                             |
          |_____________________________|
```

Here, node 9 points back to node 3. So the list has a loop, and the answer is `true`.

---

## Quick Revision

- **Brute force:** Traverse the LL and store each node in a HashSet. If a node is already in the HashSet, return true. If you reach the end, return false.
- **Optimal:** Two pointer approach. Slow pointer moves 1 step and fast pointer moves 2 steps. If they meet, return true.
- **Why they always meet:** Every step, `fast` gets one node closer to `slow`. So the gap keeps shrinking until it becomes zero.

**Memory cue:** Two runners on a round track. The faster runner will always catch up with the slower one.

---

## Approach 1: Brute Force (Hashing)

Steps:

1. Initialize:
   - `temp = head`
   - empty `HashSet<Node>`
2. Traverse while `temp != null`:
   - `temp` already in set → return `true`
   - Else add `temp`, move `temp = temp.next`
3. `temp` reaches `null` → return `false`

<details>
<summary>Why</summary>

**Why does a repeated node mean a loop?**

- In a normal list, you visit each node only once.
- If you reach the same node again, you must be going in a circle.

**Why store the node and not its value?**

- Two different nodes can have the same value.
- Storing values could give a wrong "loop found".

**What is the problem with this approach?**

- The set stores every node, so it uses `O(n)` extra space.
- The interviewer will ask you to solve it without extra space.

</details>

```java
static boolean hasCycleHashing(Node head) {
    Set<Node> seen = new HashSet<>();         // stores nodes, not values
    Node temp = head;
    while (temp != null) {
        if (seen.contains(temp)) return true; // we saw this node before, so there is a loop
        seen.add(temp);
        temp = temp.next;
    }
    return false;                             // we reached the end, so there is no loop
}
```

Time: `O(n)` · We visit each node once. Each HashSet check and add is `O(1)`.

Space: `O(n)` · The HashSet stores every node.

---

## Approach 2: Slow and Fast Pointers (Optimal)

We use two pointers. If they meet, there is a loop.

- `slow` → moves 1 step at a time
- `fast` → moves 2 steps at a time

Steps:

1. Initialize:
   - `slow = head`
   - `fast = head`
2. Traverse:
   - Move `slow` by 1
   - Move `fast` by 2
   - If they meet → cycle exists
3. If fast reaches `null` → no cycle

<details>
<summary>Why</summary>

**Why do we check both `fast` and `fast.next`?**

- `fast` jumps two nodes at a time, using `fast.next.next`.
- If either of them is `null`, that jump would crash.
- Also, a list with a loop never ends. So if `fast` finds the end, there is no loop.

**Why will they always meet?**

- Once both are inside the loop, think of the gap from `fast` to `slow`.
- In each step, `fast` moves 2 forward and `slow` moves 1 forward.
- So the gap gets smaller by exactly 1 every step.
- It goes 3, then 2, then 1, then 0. At 0, they are on the same node.

**Why does `fast` move 2 steps and not 3?**

- With 3 steps, the gap would shrink by 2 each time.
- It could jump from 1 straight past 0, so they might never land on the same node.

</details>

```java
static boolean hasCycle(Node head) {
    Node slow = head;
    Node fast = head;
    while (fast != null && fast.next != null) { // stop if fast reaches the end
        slow = slow.next;                       // slow moves 1 step
        fast = fast.next.next;                  // fast moves 2 steps
        if (slow == fast) return true;          // same node, so there is a loop
    }
    return false;                               // fast reached the end, so there is no loop
}
```

Time: `O(n)` · With no loop, `fast` reaches the end in about n/2 steps. With a loop, they meet before `slow` finishes one round of the loop.

Space: `O(1)` · Only two pointers, no extra data structure.

---

## Interview One-Liner

> "I use two pointers. One moves one step and the other moves two steps. If there is a loop, the fast one gets one step closer each time, so they will meet. If the fast one reaches null, there is no loop."

**Same pattern:** Middle of the Linked List, Linked List Cycle II, Length of Loop
