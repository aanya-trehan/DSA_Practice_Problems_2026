# Merge Two Sorted Lists

**Question Link:** [LeetCode 21 - Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

**Pattern:** Dummy Node + Two Pointers

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-Dummy%20Node%20%2B%20Two%20Pointers-blue) ![Time](https://img.shields.io/badge/Time-O(n1%2Bn2)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

You are given the heads of two sorted linked lists `list1` and `list2`. Merge them into one sorted linked list and return its head.

```
list1:  2 -> 4 -> 8 -> 10
list2:  1 -> 3 -> 3 -> 6 -> 11 -> 14
result: 1 -> 2 -> 3 -> 3 -> 4 -> 6 -> 8 -> 10 -> 11 -> 14
```

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Put all values from both lists into an array, sort it, and build a new list from it. |
| **Optimal** | Both lists are sorted, so always pick the smaller node and attach it. Use a dummy node. Attach the leftover list at the end. |
| **Key point** | We do not create new nodes. We only change the links and reuse the same nodes. |
| **Recursive** | Pick the smaller node, and let recursion merge the rest after it. |

**Memory cue:** Two pointers walk through the lists, always picking the smaller node and stitching it on.

---

## Approach 1: Brute Force (Array + Sort)

<details>
<summary>Show brute force</summary>

Steps:

1. Walk `list1` and `list2`, add every value into an array
2. Sort the array
3. Build a new linked list from the array, return its head

**What is the problem with this approach?**

* It ignores that both lists are already sorted, and sorts again.
* It creates brand new nodes, when we could reuse the old ones.

```java
static Node mergeBrute(Node list1, Node list2) {
    List<Integer> arr = new ArrayList<>();
    Node temp1 = list1;
    Node temp2 = list2;
    while (temp1 != null) {                  // all values of list1
        arr.add(temp1.data);
        temp1 = temp1.next;
    }
    while (temp2 != null) {                  // all values of list2
        arr.add(temp2.data);
        temp2 = temp2.next;
    }
    Collections.sort(arr);                   // sort everything
    Node dummy = new Node(-1);               // array -> linked list
    Node curr = dummy;
    for (int val : arr) {
        curr.next = new Node(val);
        curr = curr.next;
    }
    return dummy.next;
}
```

Time: `O(n1 + n2 + N log N + N)` · Walk both lists, sort `N = n1 + n2` values, then build the list.

Space: `O(N) + O(N)` · The array, plus the new list.

</details>

---

## Approach 2: Dummy Node + Two Pointers (Optimal)

**The idea:** both lists are sorted. So the next node of the answer is always the smaller of the two front nodes.

**Why a dummy node?**

* We don't have to handle the first node separately.
* It acts as a starting anchor. The real head is `dummy.next`.

Steps:

1. Create a dummy node
2. Use a pointer `curr` to build the new list
3. While both lists exist:
   * Compare values
   * Attach smaller node
   * Move that list forward
4. Attach remaining nodes
5. Return `dummy.next`

<details>
<summary>Why</summary>

**Why is the smaller front node always next?**

* Both lists are sorted, so each list's smallest value is at its front.
* The smallest value left overall must be one of the two fronts.

**Are we creating new nodes?**

* No. `curr.next = list1` points to the node that already exists.
* We only change the links, so the space is `O(1)`.

**Why attach the leftover list in one step?**

* The loop stops when one list is empty. The other list is still sorted.
* So we connect `curr` to it directly. No need to walk through it.

**Why always move `curr = curr.next`?**

* `curr` must stay on the last node of the merged list.
* If you forget it, the next node overwrites the same link and the list breaks.

</details>

```java
static Node mergeTwoLists(Node list1, Node list2) {
    Node dummy = new Node(-1);               // starting anchor, real head is dummy.next
    Node curr = dummy;                       // last node of the merged list

    while (list1 != null && list2 != null) {
        if (list1.data < list2.data) {       // pick the smaller front node
            curr.next = list1;
            list1 = list1.next;
        } else {
            curr.next = list2;
            list2 = list2.next;
        }
        curr = curr.next;                    // always move curr forward
    }

    if (list1 != null) {                     // attach the remaining list
        curr.next = list1;
    } else {
        curr.next = list2;
    }

    return dummy.next;
}
```

Time: `O(n1 + n2)` · Each node is visited at most once.

Space: `O(1)` · We reuse the existing nodes. Only the dummy node is new.

---

## Approach 3: Recursive

<details>
<summary>Show recursive</summary>

Steps:

1. If one list is empty, return the other one
2. Compare the two front nodes
3. Pick the smaller node
4. Merge the rest, and attach it after the smaller node
5. Return the smaller node

<details>
<summary>Why</summary>

**How does recursion work here?**

* Each call fixes one node: the smaller front node.
* It hands the rest of the work to the next call.

```
merge(1→3, 2→4)
→ pick 1, then merge(3, 2→4)
→ pick 2, then merge(3, 4)
→ pick 3, then merge(null, 4) → returns 4
```

**Iterative or recursive?**

| | Iterative | Recursive |
|---|---|---|
| **Good** | No extra space, safe | Shorter and clean |
| **Bad** | A little more code | Uses stack space, can overflow on long lists |

</details>

```java
static Node mergeRecursive(Node list1, Node list2) {
    if (list1 == null) return list2;         // nothing left in list1
    if (list2 == null) return list1;         // nothing left in list2

    if (list1.data < list2.data) {           // list1 is smaller, it comes first
        list1.next = mergeRecursive(list1.next, list2);
        return list1;
    } else {                                 // list2 is smaller, it comes first
        list2.next = mergeRecursive(list1, list2.next);
        return list2;
    }
}
```

Time: `O(n1 + n2)` · One call per node.

Space: `O(n1 + n2)` · The recursion stack.

</details>

---

## Interview One-Liner

> "Both lists are sorted, so I use a dummy node and always attach the smaller front node, moving that list forward. When one list ends, I attach the rest of the other. I reuse the nodes, so space is O(1)."

**Same pattern:** Merge k Sorted Lists, Sort List, Flattening a Linked List, Merge Sorted Array
