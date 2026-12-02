# Palindrome Linked List

**Question Link:** [LeetCode 234 - Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)

**Pattern:** Fast and Slow Pointers + In-place Reversal

![Easy](https://img.shields.io/badge/Level-Easy-green) ![Pattern](https://img.shields.io/badge/Pattern-Fast%20%26%20Slow%20%2B%20Reversal-blue) ![Time](https://img.shields.io/badge/Time-O(2n)-green) ![Space](https://img.shields.io/badge/Space-O(1)-green)

---

## The Question

Given the head of a linked list, return `true` if it reads the same forwards and backwards.

```
1 -> 2 -> 3 -> 3 -> 2 -> 1    true   (even length)
1 -> 2 -> 3 -> 2 -> 1         true   (odd length)
1 -> 2 -> 3 -> 2 -> 3         false
```

---

## Quick Revision

| | |
|---|---|
| **Brute force** | Push all values into a stack. Walk the list again and compare each node with the top of the stack. |
| **Optimal** | Find the middle, reverse the second half, compare both halves, then reverse it back. |
| **Key point** | Stop `slow` at M1, not M2. So the loop is `fast.next != null && fast.next.next != null`. |

**Memory cue:** Fold the list in half and check if both halves match.

---

## Approach 1: Brute Force (Stack)

<details>
<summary>Show brute force</summary>

Steps:

1. Push every value into a stack
2. Walk the list again from `head`:
   * `temp.data != stack.pop()` → return `false`
3. All matched → return `true`

**Why a stack?**

* A stack gives values back in reverse order: last in, first out.
* So comparing the list with the stack is comparing it with its own reverse.

**What is the problem with this approach?**

* It uses `O(n)` extra space. The interviewer will ask you to remove it.

```java
static boolean isPalindromeStack(Node head) {
    Deque<Integer> stack = new ArrayDeque<>();
    Node temp = head;
    while (temp != null) {                   // pass 1: push every value
        stack.push(temp.data);
        temp = temp.next;
    }
    temp = head;
    while (temp != null) {                   // pass 2: compare with the reverse
        if (temp.data != stack.pop()) return false;
        temp = temp.next;
    }
    return true;
}
```

Time: `O(2n)` · We walk the list twice.

Space: `O(n)` · The stack stores every value.

</details>

---

## Approach 2: Middle + Reverse (Optimal)

**The idea:** compare the first half with the second half. But a singly linked list cannot walk backwards. So we reverse the second half, and then both halves can be walked forwards.

**Step 1** → get the middle (M1)

**Step 2** → reverse the second half

**Step 3** → check if palindrome

**Step 4** → reverse the second half back

**Step 5** → return true or false

Steps:

1. Edge case:
   * `head == null` or `head.next == null` → return `true`
2. Get the middle:
   * `slow = head`, `fast = head`
   * While `fast.next != null && fast.next.next != null`: move `slow` by 1, `fast` by 2
   * `slow` is on M1
3. Reverse the second half:
   * `newHead = reverse(slow.next)`
4. Check if palindrome:
   * `first = head`, `second = newHead`
   * While `second != null`:
     * `first.data != second.data` → result is `false`, stop
     * Move `first` and `second` by 1
5. Reverse back:
   * `slow.next = reverse(newHead)`
6. Return the result

<details>
<summary>Why</summary>

**Why do we need M1 and not M2?**

* `slow.next` must be the start of the second half.
* Even length `1 2 3 3 2 1`: the second half is `3 2 1`. That starts after M1 (the first 3).
* If `slow` stopped at M2, `slow.next` would be `2 1`, and we would miss a node.
* In Middle of the Linked List we wanted M2. Here we want M1.

**How did we get the loop condition?**

* Even length (6 nodes): `fast` goes 1 → 3 → 5. At node 5, `fast.next.next` is null. Stop. `slow` is on M1.
* Odd length (5 nodes): `fast` goes 1 → 3 → 5. At node 5, `fast.next` is null. Stop. `slow` is on the middle.
* So we stop when `fast` is on the last node or the second last node: `fast.next != null && fast.next.next != null`.
* In Middle of the Linked List the loop was `fast != null && fast.next != null`. That lets `fast` go one move further, so `slow` ends on M2.

**What about the middle node in odd length?**

* In `1 2 3 2 1`, the middle 3 stays in the first half.
* The second half `2 1` is shorter, so the loop runs while `second != null`. The middle node is never compared, and it does not need to be.

**Why reverse it back?**

* Interviewers do not want you to change the input.
* So put the list back to how it was before returning.

</details>

![Stop slow at M1: odd and even examples](../images/week3/palindrome_linked_list_m1.png)

```java
static boolean isPalindrome(Node head) {
    if (head == null || head.next == null) return true; // 0 or 1 node is always a palindrome

    // Step 1: get the middle (M1)
    Node slow = head;
    Node fast = head;
    while (fast.next != null && fast.next.next != null) { // stop at the last or second last node
        slow = slow.next;
        fast = fast.next.next;
    }

    // Step 2: reverse the second half
    Node newHead = reverse(slow.next);

    // Step 3: check if palindrome
    Node first = head;
    Node second = newHead;
    boolean result = true;
    while (second != null) {                  // the second half is the shorter one
        if (first.data != second.data) {
            result = false;
            break;
        }
        first = first.next;
        second = second.next;
    }

    // Step 4: reverse the second half back
    slow.next = reverse(newHead);

    // Step 5: return true or false
    return result;
}

static Node reverse(Node head) {              // same as Reverse Linked List
   if (head == null || head.next == null) return head; 

    Node prev = null;
    Node next = null;
    Node curr = head;

    while (curr != null) {
        next = curr.next;                     // save the next node
        curr.next = prev;                     // flip the link
        prev = curr;
        curr = next;
    }
    return prev;
}
```

Time: `O(2n)` · Middle is n/2, reverse is n/2, compare is n/2, reverse back is n/2.

Space: `O(1)` · Only pointers. We use the iterative reverse, so there is no recursion stack.

---

## Interview One-Liner

> "I find the first middle with slow and fast pointers, reverse the second half, and compare it with the first half. Then I reverse the second half back so the input is unchanged."

**Same pattern:** Middle of the Linked List, Reverse Linked List, Reorder List
