# Add Two Numbers

**Question Link:** [LeetCode 2 - Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)

**Pattern:** Dummy Node + Carry

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Dummy%20Node%20%2B%20Carry-blue) ![Time](https://img.shields.io/badge/Time-O(max(n1,n2))-green) ![Space](https://img.shields.io/badge/Space-O(max(n1,n2))-green)

---

## The Question

Two non-negative numbers are stored as linked lists, one digit per node, in **reverse order** (the ones digit comes first). Add them and return the sum as a linked list in the same reverse order.

```
l1:     2 -> 4 -> 3      (342)
l2:     5 -> 6 -> 4      (465)
result: 7 -> 0 -> 8      (807)
```

The reverse order helps us: we start from the ones digit, just like adding on paper.

---

## Quick Revision

| | |
|---|---|
| **Optimal** | Walk both lists together and add digit by digit, like on paper. Keep `sum % 10` as the new node and carry `sum / 10` to the next step. |
| **Key point** | Use `||` in the loop and add 0 for a list that has run out, because the lists can have different lengths. |
| **Don't forget** | If a carry is left at the end, add one more node for it (99 + 1 = 100). |

**Memory cue:** Add like on paper: keep the last digit, carry the rest.

---

## Approach: Add Digit by Digit (Optimal)

Steps:

1. Create a dummy node and a pointer `curr` to build the answer
2. While either list still has digits:
   * Start the sum with the carry
   * Add each list's digit, if that list still has one
   * Attach a new node with `sum % 10`
   * Set the carry to `sum / 10`
   * Move both lists forward
3. If a carry is left, attach one more node with it
4. Return `dummy.next`

Example: `l1 = 9→9` (99), `l2 = 1` (1).
- 9 + 1 = 10, so keep 0 and carry 1
- 9 + 0 + carry 1 = 10, so keep 0 and carry 1
- Both lists are done, but the carry is 1, so attach 1
- Result: `0→0→1`, which is 100 ✅

<details>
<summary>Why</summary>

**Why `sum % 10` and `sum / 10`?**

* A sum of two digits plus a carry is at most 9 + 9 + 1 = 19.
* `% 10` gives the last digit to keep (15 → 5). `/ 10` gives the carry (15 → 1).

**Why `||` and not `&&` in the loop?**

* With `&&`, the loop stops when the shorter list ends, and we lose the longer list's digits.
* With `||`, we keep going and just add 0 for the list that has ended.

**Why the extra node at the end?**

* The loop stops when both lists end, but there can still be a carry.
* 99 + 1 has 2 digits in each list, but the answer 100 has 3.

**Why a dummy node?**

* Same as in Merge Two Sorted Lists: we don't need a special case for the first node.

</details>

```java
static Node addTwoNumbers(Node l1, Node l2) {
    Node dummy = new Node(-1);               // step 1: answer list starts after dummy
    Node curr = dummy;

    Node c1 = l1;
    Node c2 = l2;
    int carry = 0;

    while (c1 != null || c2 != null) {       // step 2: while either list has digits
        int sum = carry;                     // start with the carry
        if (c1 != null) sum += c1.data;      // add only if the list still has digits
        if (c2 != null) sum += c2.data;

        curr.next = new Node(sum % 10);      // digit to keep (15 -> 5)
        carry = sum / 10;                    // digit to carry (15 -> 1)
        curr = curr.next;

        if (c1 != null) c1 = c1.next;        // move both lists forward
        if (c2 != null) c2 = c2.next;
    }

    if (carry != 0) {                        // step 3: leftover carry (99 + 1 = 100)
        curr.next = new Node(carry);
    }

    return dummy.next;                       // step 4
}
```

Time: `O(max(n1, n2))` · We walk the longer list once.

Space: `O(max(n1, n2))` · The answer list (plus one node for a carry). No extra space besides that.

---

## Interview One-Liner

> "The digits are in reverse order, so I add from the ones digit like on paper. I walk both lists together, add the digits and the carry, keep sum % 10 as a new node and carry sum / 10. At the end, if a carry is left, I add one more node. O(max(n1, n2)) time."
