# LRU Cache

**Question Link:** [LeetCode 146 - LRU Cache](https://leetcode.com/problems/lru-cache/)

**Pattern:** Design (Doubly Linked List + HashMap)

![Medium](https://img.shields.io/badge/Level-Medium-orange) ![Pattern](https://img.shields.io/badge/Pattern-Doubly%20Linked%20List%20%2B%20HashMap-blue) ![Time](https://img.shields.io/badge/Time-O(1)%20per%20op-green) ![Space](https://img.shields.io/badge/Space-O(capacity)-green)

---

## The Question

Design a cache with a fixed `capacity`:

* `get(key)`: return the key's value, or `-1` if it isn't there.
* `put(key, value)`: if the key exists, update its value. If not, add it. If the cache is full, first remove the **least recently used** key.

Both `get` and `put` must run in `O(1)` average time. Using a key (get or put) makes it the most recently used.

```
capacity = 4
put(2,6) put(4,7) put(8,11) put(7,10)   order: 7, 8, 4, 2   (most recent first)
get(2) -> 6                              order: 2, 7, 8, 4
get(8) -> 11                             order: 8, 2, 7, 4
put(5,6)  full, remove 4 (least recent)  order: 5, 8, 2, 7
get(7) -> 10                             order: 7, 5, 8, 2
put(5,7)  5 exists, update it            order: 5, 7, 8, 2
```

---

## Quick Revision

| | |
|---|---|
| **Optimal** | A doubly linked list keeps the order: most recent right after a dummy `head`, least recent right before a dummy `tail`. A HashMap stores `key → node` so we can find any node in `O(1)`. |
| **Used a key?** | Delete its node from where it is and insert it right after head. |
| **Full?** | Remove `tail.prev` (the least recent) from the list and its key from the map. |
| **Key point** | Reuse the same node when moving it. Never create a new node for an existing key, so the map never needs updating. |

**Memory cue:** Map to find it, list to order it. Used → move to front. Full → drop from the back.

---

## Approach: Doubly Linked List + HashMap (Optimal)

**The idea:**
* The **list** remembers the order of use. Moving a node to the front or dropping the last one is just a few link changes.
* The **map** jumps straight to any key's node, so we never walk the list.
* Each node stores the **key** too, so when we drop `tail.prev`, we know which key to remove from the map.

Steps:

**Setup**
1. Create a dummy `head` and a dummy `tail`, linked to each other
2. Create an empty map `key → node`, and save the capacity

**get(key)**
1. If the key isn't in the map, return `-1`
2. Get the node from the map
3. Delete the node, and insert it after head (it was just used)
4. Return its value

**put(key, value)**
1. If the key is in the map:
   * Get the node, update its value
   * Delete the node, and insert it after head
2. If it isn't:
   * If the map is full, take `tail.prev`, remove its key from the map, and delete it
   * Create a new node, put it in the map, and insert it after head

**Helpers**
* **Delete a node:** link its previous node and its next node to each other
* **Insert after head:** put the node between `head` and the old first node

![lru cache list and map](../images/week3/lru_cache_dll_map.png)

<details>
<summary>Why</summary>

**Why a doubly linked list, not a normal one?**

* To delete a node from the middle, we need the node before it.
* A doubly linked list has `prev`, so deleting is `O(1)` without walking.

**Why dummy head and tail?**

* Every insert and delete then has real nodes on both sides, so there are no null checks or special cases for an empty list.
* The least recent is always `tail.prev`, and the front is always `head.next`.

**Why store the key inside the node?**

* When we drop `tail.prev`, we also need to remove it from the map, and the map needs the key.

**Why reuse the node instead of making a new one?**

* The map stores the node's address. If we reuse it, the map stays correct with no update.

**Why is everything `O(1)`?**

* The map finds a node in `O(1)`, and delete and insert are just 4 link changes each. No loops anywhere.

</details>

```java
class LRUCache {
    // each node stores key and value, plus prev and next
    class Node {
        int key, value;
        Node prev, next;
        Node(int key, int value) { this.key = key; this.value = value; }
    }

    Map<Integer, Node> map = new HashMap<>();
    int capacity;
    Node head = new Node(-1, -1);            // dummy head
    Node tail = new Node(-1, -1);            // dummy tail

    public LRUCache(int capacity) {
        // save the capacity
        this.capacity = capacity;
        // start with head <-> tail
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        // not in the cache
        if (!map.containsKey(key)) return -1;

        // find the node
        Node node = map.get(key);

        // it was just used, so move it to the front
        deleteNode(node);
        insertAfterHead(node);

        return node.value;
    }

    public void put(int key, int value) {
        // key exists: update the value, move it to the front
        if (map.containsKey(key)) {
            Node node = map.get(key);
            node.value = value;
            deleteNode(node);
            insertAfterHead(node);
            return;
        }

        // full: drop the least recently used (tail.prev)
        if (map.size() == capacity) {
            Node lru = tail.prev;
            map.remove(lru.key);
            deleteNode(lru);
        }

        // new key: create a node, remember it, put it at the front
        Node node = new Node(key, value);
        map.put(key, node);
        insertAfterHead(node);
    }

    // delete a node: link its neighbours to each other
    private void deleteNode(Node node) {
        Node prevNode = node.prev;
        Node afterNode = node.next;
        prevNode.next = afterNode;
        afterNode.prev = prevNode;
    }

    // insert right after head
    private void insertAfterHead(Node node) {
        Node currAfterHead = head.next;
        head.next = node;
        node.next = currAfterHead;
        node.prev = head;
        currAfterHead.prev = node;
    }
}
```

Time: `O(1)` per `get` and `put` · A map lookup plus a few link changes. For n operations in total, that's `O(n)`.

Space: `O(capacity)` · The map and the list hold at most `capacity` keys.

---

## Interview One-Liner

> "I use a doubly linked list with dummy head and tail to keep the order of use, and a HashMap from key to node to find nodes in O(1). On get or put of an existing key, I move its node right after head. When the cache is full, I remove tail.prev from both the list and the map. Every operation is O(1)."
