# Flattening a Linked List

**Question Link:** [GFG - Flattening a Linked List](https://www.geeksforgeeks.org/problems/flattening-a-linked-list/1)

**Pattern:** Merge Sorted Lists (with `bottom`)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Merge%20Sorted%20Lists-blue) ![Time](https://img.shields.io/badge/Time-O(N%C2%B7k)-yellow) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Every node has two pointers: `next` (the next node in the main list) and `bottom` (the sub-list hanging below it). Each column going down with `bottom` is sorted. Flatten everything into **one sorted list** linked with `bottom` only. Every `next` in the answer must be null.

```
5 -> 10 -> 19 -> 28
|     |     |     |
7     20    22    35
|           |     |
8           50    40
|                 |
30                45

output: 5 → 7 → 8 → 10 → 19 → 20 → 22 → 28 → 30 → 35 → 40 → 45 → 50
```

```java
class Node {
    int data;
    Node next;
    Node bottom;
}
```

---

## Quick Revision

| | |
|---|---|
| **Optimal** | Each column is a sorted list going down with `bottom`. Merge them one by one, exactly like Merge Two Sorted Lists, but with `bottom` instead of `next`. |
| **Key point** | Cut every column head off the main list (`next = null`) before merging. Then all `next` pointers are already null. |
| **Can you do better?** | Merge in pairs (1+2, 3+4, then the results), like merge sort. `O(N log k)` instead of `O(N·k)`. |

| | Time | Extra space |
|---|---|---|
| **One by one** (main code) | `O(N·k)` | `O(1)` |
| **Pairs with a list** | `O(N log k)` | `O(k)` |

**Memory cue:** Each column is a sorted list. Merge them like #21, going down.

---

## Approach 1: Merge Columns One by One (Optimal)

Steps:

1. If the list is empty or has only one column, return root
2. `result` is the first column. Cut it off the main list
3. For every next column:
   * Save the next column
   * Cut this column off the main list
   * Merge `result` and this column, save it back into `result`
   * Move to the saved next column
4. Return `result`

**Merge** is Merge Two Sorted Lists (#21), with `bottom` instead of `next`.

<details>
<summary>Why</summary>

**Why is this just Merge Two Sorted Lists?**

* Each column going down is a sorted linked list on its own.
* Joining sorted lists into one sorted list is exactly what merge does.

**Why cut `next` before merging?**

* Only the top node of each column has a `next`. The nodes below already have `next = null`.
* If we cut each head first, every `next` is null by the time we merge, so the merge doesn't need to touch `next` at all.
* Forget to cut the first column, and `root.next` can still point to column 2 in the answer.

**Why save the next column first?**

* We cut `curr.next`, so we would lose the way to the next column.

</details>

```java
Node flatten(Node root) {
    // if the list is empty or has only one column, return root
    if (root == null || root.next == null) return root;

    // result starts as the first column
    Node result = root;
    // curr = the second column
    Node curr = result.next;
    // cut the first column off the main list too
    result.next = null;

    while (curr != null) {
        // save the next column before merging
        Node next = curr.next;

        // cut this column off the main list
        curr.next = null;

        // merge result and curr, save it back into result
        result = merge(result, curr);

        // move curr to the saved next column
        curr = next;
    }

    return result;
}

// merge two sorted lists that go DOWN with bottom (same as #21)
Node merge(Node list1, Node list2) {
    // create a dummy node and a pointer curr
    Node dummy = new Node(-1);
    Node curr = dummy;

    // while both lists exist: attach the smaller node
    while (list1 != null && list2 != null) {
        if (list1.data < list2.data) {
            curr.bottom = list1;
            list1 = list1.bottom;
        } else {
            curr.bottom = list2;
            list2 = list2.bottom;
        }
        // move curr forward
        curr = curr.bottom;
    }

    // attach the remaining list
    if (list1 != null) curr.bottom = list1;
    else curr.bottom = list2;

    return dummy.bottom;
}
```

Time: `O(N·k)` · N = total nodes, k = columns. The result keeps growing and gets walked again in every merge.

Space: `O(1)` · We reuse the nodes.

---

## Approach 2: Merge in Pairs (faster follow-up)

<details>
<summary>Show pairing approach</summary>

**The idea:** like merge sort. Merge 1+2, 3+4, 5+6..., then merge those results in pairs again, until one list is left. Each round halves the number of lists.

Steps:

1. Cut every column off the main list and put the heads in a list
2. While more than one list is left:
   * Merge them in pairs (1st with 2nd, 3rd with 4th, ...)
   * A list with no partner moves on as it is
3. Return the last list left

![flattening merge in pairs](../images/week3/flattening_a_linked_list_pairs.png)

```java
Node flattenPairs(Node root) {
    // if the list is empty or has only one column, return root
    if (root == null || root.next == null) return root;

    // cut every column off the main list, keep their heads
    List<Node> cols = new ArrayList<>();
    Node curr = root;
    while (curr != null) {
        Node next = curr.next;
        curr.next = null;
        cols.add(curr);
        curr = next;
    }

    // merge in pairs until one list is left
    while (cols.size() > 1) {
        List<Node> merged = new ArrayList<>();
        for (int i = 0; i < cols.size(); i += 2) {
            // pair i with i + 1, or move it on alone if it has no partner
            if (i + 1 < cols.size()) merged.add(merge(cols.get(i), cols.get(i + 1)));
            else merged.add(cols.get(i));
        }
        cols = merged;
    }

    return cols.get(0);
}
```

Time: `O(N log k)` · About log k rounds, and each round touches every node once.

Space: `O(k)` · The list of column heads.

**Can we avoid the ArrayList?**

* Yes. The main list already links the column heads with `next`, so it can act as the list.
* Merge two neighbouring columns, link the result back into the main list with `next`, and repeat in rounds.
* That gives `O(N log k)` time and `O(1)` space, but the pointer juggling is fiddly. In an interview, just say the idea.

<details>
<summary>Show code without the ArrayList</summary>

Steps:

1. Keep doing rounds until only one column is left (`root.next == null`)
2. In each round, walk the main list two columns at a time:
   * Save the column after the pair (`rest`)
   * Cut both columns off the main list
   * Merge them
   * Link the merged list to the end of this round's new main list
3. A column with no partner moves on as it is
4. The new main list becomes `root` for the next round

```java
Node flattenPairsNoList(Node root) {
    // if the list is empty or has only one column, return root
    if (root == null || root.next == null) return root;

    // keep doing rounds until only one column is left
    while (root.next != null) {
        // this round's new main list: its head and its last column
        Node newHead = null;
        Node tail = null;
        Node curr = root;

        // walk the main list two columns at a time
        while (curr != null) {
            Node a = curr;
            Node b = curr.next;
            Node merged;

            if (b == null) {
                // no partner, it moves on as it is
                merged = a;
                curr = null;
            } else {
                // save the column after the pair
                Node rest = b.next;
                // cut both columns off the main list
                a.next = null;
                b.next = null;
                // merge them
                merged = merge(a, b);
                // move to the next pair
                curr = rest;
            }

            // link the merged list to this round's new main list
            if (newHead == null) newHead = merged;
            else tail.next = merged;
            tail = merged;
        }

        // the new main list is used for the next round
        root = newHead;
    }

    return root;
}
```

Time: `O(N log k)` · About log k rounds, and each round touches every node once.

Space: `O(1)` · Only pointers. The main list's `next` links replace the ArrayList.

</details>

</details>

---

## Interview One-Liner

> "Each column is a sorted list going down, so I merge them one by one with the Merge Two Sorted Lists logic, using bottom instead of next, and I cut each column's next before merging. That's O(N·k). To do better, I can merge in pairs like merge sort, which brings it to O(N log k)."
