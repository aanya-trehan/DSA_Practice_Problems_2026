# Intersection of Two Linked Lists

**Question Link:** [LeetCode 160 - Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/)

**Pattern:** Two Pointers (switch heads)

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-Two%20Pointers%20(switch%20heads)-blue) ![Time](https://img.shields.io/badge/Time-O(n1%2Bn2)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given the heads of two linked lists. They may join at some node and share the same tail after it, like a **Y**. Return the first common node. If they never join, return `null`.

```
list1:        3 -> 1 \
                      4 -> 6 -> 2
list2: 1 -> 2 -> 4 -> 5 /

answer: the node 4 where they join
```

Compare **nodes**, not values. `list2` also has a 4 earlier, but it is a different node.

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Store every node of list1 in a HashSet. Walk list2, and the first node already in the set is the answer. |
| **Better** | Find both lengths. Move the longer list's pointer ahead by the difference, then move both together until they meet. |
| **Optimal** | Move both pointers together. When one runs off its list, send it to the other list's head. They meet at the join, or both reach null. |
| **Why it works** | Both pointers walk list1 + list2, the same number of steps, so they reach the join together. |

**Memory cue:** Walk my list, then yours. You walk yours, then mine. We meet at the join.

---

## Approach 1: Brute Force (Hashing)

<details>
<summary>Show brute force</summary>

Steps:

1. Walk list1 and put every node in a HashSet
2. Walk list2
3. If a node is already in the set, it is the first common node, so return it
4. If list2 ends, they never joined, so return `null`

**Why store the node and not the value?**

* Two different nodes can have the same value (both lists have a 4).
* We want the same node, so we store the node itself.

```java
static Node intersectHash(Node head1, Node head2) {
    Set<Node> seen = new HashSet<>();
    Node temp = head1;
    while (temp != null) {                   // step 1: remember every node of list1
        seen.add(temp);
        temp = temp.next;
    }

    temp = head2;
    while (temp != null) {                   // step 2: walk list2
        if (seen.contains(temp)) return temp; // step 3: first common node
        temp = temp.next;
    }
    return null;                             // step 4: they never joined
}
```

Time: `O(n1 + n2)` · One pass on each list (HashSet lookups are `O(1)`).

Space: `O(n1)` · The set holds every node of list1.

</details>

---

## Approach 2: Better (Length Difference)

<details>
<summary>Show better approach</summary>

**The idea:** we can't compare the two pointers if one list is longer. So first move the longer list's pointer ahead, until both are at the same distance from the end.

Steps:

1. Find the length of both lists, `n1` and `n2`
2. Move the pointer of the longer list ahead by the difference `d`
3. Now both are at the same level, so move both together
4. The first node where they are the same is the answer (if they never join, both become null together)

```java
static Node intersectLength(Node head1, Node head2) {
    int n1 = 0, n2 = 0;
    Node t1 = head1, t2 = head2;
    while (t1 != null) { n1++; t1 = t1.next; }   // step 1: lengths
    while (t2 != null) { n2++; t2 = t2.next; }

    if (n1 < n2) return collisionPoint(head1, head2, n2 - n1);
    else return collisionPoint(head2, head1, n1 - n2);
}

static Node collisionPoint(Node small, Node large, int d) {
    while (d > 0) {                          // step 2: longer list moves d steps
        large = large.next;
        d--;
    }
    while (small != large) {                 // step 3: move both together
        small = small.next;
        large = large.next;
    }
    return small;                            // step 4: the join, or null
}
```

Time: `O(n1 + 2·n2)` · Two passes to count, then the longer one walks again.

Space: `O(1)` · Only pointers.

</details>

---

## Approach 3: Switch Heads (Optimal)

**The idea:** let each pointer walk its own list and then the other list. Both then walk the same total distance, so they line up without counting lengths.

Steps:

1. If either list is empty, return `null`
2. Put `t1` at head1 and `t2` at head2
3. Move both one step
4. If they are the same node, return it
5. If `t1` runs off its list, send it to head2. If `t2` runs off, send it to head1
6. Repeat until they meet (at the join, or both at null)

![intersection switch heads](../images/week3/intersection_of_two_linked_lists_switch.png)

Example: t1 walks `3 1 4 6 2`, then jumps to list2 and walks `1 2 4 5`, then reaches the join 4. t2 walks `1 2 4 5 4 6 2`, then jumps to list1 and walks `3 1`, then reaches the join 4. Both took 9 steps, so they arrive together ✅

<details>
<summary>Why</summary>

**Why do they line up after the jump?**

* t1 walks list1 then list2. t2 walks list2 then list1.
* Both walk the same total, `n1 + n2`, so the longer list's extra steps cancel out.
* Another way to see it: t2 starts `d` steps behind. When t1 jumps to head2, t2 is still `d` behind, and those `d` steps are exactly what t2 needs to reach its end and jump to head1. Now they are level.

**What if the lists never join?**

* After the jump, both are level, so both reach the last node together.
* The next step puts both on null at the same time. `null == null`, so we return `null`.

**What if both lists have the same length?**

* They are level from the start, so they meet at the join before anyone jumps.

**Why `while (t1 != t2)` at the top?**

* If head1 and head2 are the same node, the answer is the head itself.
* The loop doesn't run, and we return `t1` straight away.

</details>

```java
static Node getIntersectionNode(Node head1, Node head2) {
    if (head1 == null || head2 == null) return null; // step 1: an empty list can't join

    Node t1 = head1;                         // step 2
    Node t2 = head2;

    while (t1 != t2) {
        t1 = t1.next;                        // step 3: move both one step
        t2 = t2.next;

        if (t1 == t2) return t1;             // step 4: same node, the join (or both null)

        if (t1 == null) t1 = head2;          // step 5: ran off, switch to the other head
        if (t2 == null) t2 = head1;
    }
    return t1;                               // head1 and head2 were the same node
}
```

Time: `O(n1 + n2)` · Each pointer walks both lists at most once.

Space: `O(1)` · Only two pointers.

---

## Interview One-Liner

> "I move two pointers together. When one runs off its list, I send it to the other list's head. Both then walk n1 + n2 steps, so they meet at the join, or both reach null if there is no join. O(n1 + n2) time, O(1) space."
