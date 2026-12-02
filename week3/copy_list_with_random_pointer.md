# Copy List with Random Pointer

**Question Link:** [LeetCode 138 - Copy List with Random Pointer](https://leetcode.com/problems/copy-list-with-random-pointer/)

**Pattern:** Copies in Between (interleave, link random, unzip)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Copies%20in%20Between-blue) ![Time](https://img.shields.io/badge/Time-O(3n)-green) ![Space](https://img.shields.io/badge/Space-O(1)%20extra-green)

---

## The Question

Each node has a value, a `next` pointer, and a `random` pointer that can point to **any** node in the list, or to null. Make a **deep copy**: brand new nodes with the same values, where the copies' `next` and `random` point to the matching **copies**, never to the original nodes. Return the copy's head.

```
original: 7 -> 13 -> 11 -> 10 -> 1
random:   7→null, 13→7, 11→1, 10→11, 1→7

copy:     7' -> 13' -> 11' -> 10' -> 1'
random:   7'→null, 13'→7', 11'→1', 10'→11', 1'→7'
```

**Why it's tricky:** when we create 13', its random should point to 7'. But for a random pointing ahead (11 → 1), the node 1' doesn't exist yet. So we can't set random while creating nodes one by one.

---

## Quick Revision

| | |
|---|---|
| **Brute force** | First create every copy and store original → copy in a HashMap. Then set each copy's `next` and `random` using the map. |
| **Optimal** | Put each copy right after its original (`7 → 7' → 13 → 13' ...`). Now the copy of any node is just `node.next`, so no map is needed. Set random, then unzip the two lists. |
| **Key line** | `copy.random = temp.random.next` (the copy of temp's random). Check `temp.random != null` first. |

**Memory cue:** Insert copies in between, link random, then unzip.

---

## Approach 1: Brute Force (HashMap)

<details>
<summary>Show brute force</summary>

Steps:

1. Walk the list and create a copy of every node (value only)
2. Store `original → copy` in a HashMap
3. Walk again, and for each original:
   * The copy's next is the copy of `temp.next`
   * The copy's random is the copy of `temp.random`
4. Return the copy of head

**Why does this fix the "not created yet" problem?**

* Step 1 creates every copy first. By step 3, every node we point to already exists.
* The map tells us which copy belongs to which original.

```java
static Node copyHash(Node head) {
    // remember original -> copy
    Map<Node, Node> map = new HashMap<>();

    // create every copy first (value only)
    Node temp = head;
    while (temp != null) {
        map.put(temp, new Node(temp.data));
        temp = temp.next;
    }

    // set next and random of each copy using the map
    temp = head;
    while (temp != null) {
        Node copy = map.get(temp);
        copy.next = map.get(temp.next);      // map.get(null) is null, so the end works
        copy.random = map.get(temp.random);  // same for a null random
        temp = temp.next;
    }

    // the copy of head is the new head
    return map.get(head);
}
```

Time: `O(2n)` · Two passes (HashMap get/put is `O(1)`).

Space: `O(n)` for the map, plus `O(n)` for the copy list (the question needs that, so it can't be avoided).

</details>

---

## Approach 2: Copies in Between (Optimal)

**The idea:** the map was only there to answer "where is the copy of this node?". If each copy sits right after its original, the answer is always `node.next`, so no map is needed.

Steps:

1. **Insert copies in between:** for each node, create its copy and put it right after it (`7 → 7' → 13 → 13' → ...`)
2. **Connect random:** the copy's random is the copy of the original's random, which is `temp.random.next`. If `temp.random` is null, the copy's random is null
3. **Unzip:** link the copies into a new list with a dummy node, and put the originals back to how they were
4. Return `dummy.next`

![copies in between](../images/week3/copy_list_with_random_pointer_between.png)

Example: 13's random is 7. So 13' (which is `13.next`) needs its random to be 7', and 7' is `7.next`. So `13'.random = 13.random.next` ✅

<details>
<summary>Why</summary>

**Why does `temp.random.next` give the copy?**

* After step 1, every copy sits right after its original.
* `temp.random` is some original node, so its `.next` is that node's copy.

**Why check `temp.random != null`?**

* If random is null, `temp.random.next` would crash.
* A null random just means the copy's random is null too.

**Why move `temp` by two (`temp.next.next`) in steps 1 and 2?**

* After a copy is inserted, `temp.next` is the copy. We skip it to reach the next original.

**Why unzip, and why put the originals back?**

* After step 2 the copies are mixed into the original list. We need them as their own list.
* The original list must stay unchanged, so `temp.next = temp.next.next` reconnects each original to the next original.

**Can we do better than this?**

* No. Every node has to be visited, and the copy list itself is required by the question.

</details>

```java
static Node copyRandomList(Node head) {
    // step 1: insert each copy right after its original
    Node temp = head;
    while (temp != null) {
        Node copy = new Node(temp.data);
        // copy points to what temp pointed to
        copy.next = temp.next;
        // temp points to its copy
        temp.next = copy;
        // jump over the copy to the next original
        temp = temp.next.next;
    }

    // step 2: connect the random pointers
    temp = head;
    while (temp != null) {
        // the copy is always right after temp
        Node copy = temp.next;
        // the copy of temp's random is temp.random.next
        if (temp.random != null) copy.random = temp.random.next;
        else copy.random = null;
        // jump over the copy to the next original
        temp = temp.next.next;
    }

    // step 3: unzip, copies into a new list, originals put back
    Node dummy = new Node(-1);
    Node res = dummy;
    temp = head;
    while (temp != null) {
        // take the copy into the new list
        res.next = temp.next;
        // put the original back: skip over its copy
        temp.next = temp.next.next;
        // move both forward
        res = res.next;
        temp = temp.next;
    }

    // step 4
    return dummy.next;
}
```

Time: `O(3n)` · Three passes over the list.

Space: `O(1)` extra · No map. The `O(n)` copy list is what the question asks for.

---

## Interview One-Liner

> "I insert each node's copy right after it, so the copy of any node is node.next. Then I set each copy's random to the original's random.next, and finally I unzip the copies into their own list while restoring the original. O(n) time, O(1) extra space besides the copy itself."
