# Thread-Safe LRU Cache

**Pattern:** HashMap + Doubly Linked List

> [!TIP]
> **Key Insight:** We need two O(1) things: **find a key**, and **move it to the front or remove the oldest**.
>
> * **HashMap:** finds the node for a key.
> * **Doubly linked list:** moves or removes a node once we hold it.
> * **One lock** (`synchronized`) makes `get` and `put` thread-safe.

## The Question

Write a Java program to implement a thread-safe LRU (Least Recently Used) cache **without using `LinkedHashMap`**.

- Implement `get(key)` and `put(key, value)`, both **O(1)**.
- Remove the **least recently used** entry when capacity is exceeded.
- Support **concurrent access** from multiple threads.

**Example (capacity = 2):**

```text
put(1, 1), put(2, 2)
get(1)        -> 1
put(3, 3)     // full, evicts key 2
get(2)        -> -1
put(1, 10)    // key exists, update it
put(4, 4)     // full, evicts key 3
get(1)        -> 10
get(3)        -> -1
get(4)        -> 4
```

<details>
<summary><b>How to think about it</b></summary>
<br>

1. **Brute force:** a list in usage order. Finding a key and moving it are both **O(n)**. Too slow.
2. **We need O(1) for:** finding an entry by key, and moving an entry to the front or removing the oldest.
3. **HashMap + doubly linked list:**
   * The **HashMap** stores `key -> node` and finds the node in O(1).
   * The **doubly linked list** moves or removes a node in O(1). It must be doubly linked: to cut a node out we need its `prev`.

   ![HashMap and doubly linked list](images/lru_structure.png)

4. **Front = most recently used, back = least recently used.** Dummy `head` and `tail` nodes mean no null checks.
5. **The node stores its key**, so when we evict `tail.prev` we can also remove it from the map.
6. **Thread safety:** `get` also changes the list, so even a read is a write. One lock protects the map and the list together.
7. **Dry run, capacity 2:**

   ![Dry run with capacity 2](images/lru_dry_run.png)

</details>

## Approach

1. **Node:** `key`, `value`, `prev`, `next`.
2. **Fields and constructor:** `capacity`, `map`, dummy `head` and `tail` linked together. Reject capacity `<= 0`.
3. **Helpers:** `addAfterHead`, `removeNode`, `moveToHead`, `removeTail`.
4. **`get`:** missing: `-1`. Found: `moveToHead`, return the value.
5. **`put`:**
   * Key exists: update the value, `moveToHead`.
   * New key: `map.put`, `addAfterHead`. If the size is over capacity: `removeTail` and `map.remove(lru.key)`.
6. Mark `get` and `put` as **`synchronized`**.

## Code

```java
import java.util.HashMap;
import java.util.Map;

class LRUCache {
    private static class Node {
        int key;
        int value;
        Node prev;
        Node next;

        Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<Integer, Node> map = new HashMap<>();

    // dummy nodes: head.next is the most recently used, tail.prev is the least recently used
    private final Node head = new Node(0, 0);
    private final Node tail = new Node(0, 0);

    public LRUCache(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Capacity must be positive");
        }

        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    // put the node right after head (most recently used)
    private void addAfterHead(Node node) {
        node.next = head.next;
        node.prev = head;

        head.next.prev = node;
        head.next = node;
    }

    // cut the node out of the list
    private void removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void moveToHead(Node node) {
        removeNode(node);
        addAfterHead(node);
    }

    // remove and return the least recently used node (the one before tail)
    private Node removeTail() {
        Node lru = tail.prev;
        removeNode(lru);
        return lru;
    }

    public synchronized int get(int key) {
        Node node = map.get(key);

        // key is not in the cache
        if (node == null) {
            return -1;
        }

        // it was just used, so it becomes the most recently used
        moveToHead(node);
        return node.value;
    }

    public synchronized void put(int key, int value) {
        Node node = map.get(key);

        // key already exists: update the value and mark it as just used
        if (node != null) {
            node.value = value;
            moveToHead(node);
            return;
        }

        // new key: add it at the front
        node = new Node(key, value);
        map.put(key, node);
        addAfterHead(node);

        // over capacity: remove the least recently used entry
        if (map.size() > capacity) {
            Node lru = removeTail();
            map.remove(lru.key);
        }
    }
}
```

## Time and Space Complexity

Let `n` be the capacity.

* **Time Complexity: O(1)** for `get` and `put`
  * `HashMap` lookup, insert and remove are O(1) on average.
  * List add, remove and move are O(1), because we already hold the node.
* **Space Complexity: O(n)**
  * The map and the list hold at most `n` entries, plus 2 dummy nodes.

<details>
<summary><b>Why does <code>get</code> need the lock too?</b></summary>
<br>

- `get` **moves the node**, so it changes the list. It is a write.
- A read-write lock does not help: two `get` calls would move nodes at the same time and break the list.
- Without `synchronized`, two `put` calls can overwrite each other's links, so the list breaks and the map and list stop matching. `HashMap` itself is also not thread-safe.

</details>

<details>
<summary><b><code>synchronized</code> or <code>ReentrantLock</code>?</b></summary>
<br>

- Both are correct here. `synchronized` is shorter and cannot forget to unlock.
- `ReentrantLock` adds `tryLock` with a timeout, a fair option, and interruptible waiting. Always unlock in `finally`.

</details>

<details>
<summary><b>One lock is a bottleneck. How do you scale it?</b></summary>
<br>

- **Segments:** several small LRU caches, chosen by `hash(key) % 16`, each with its own lock. LRU is only exact **per segment**.
- **Buffered reads:** record reads and update the order in batches, like Caffeine.
- Avoid `ConcurrentHashMap` + `ConcurrentLinkedDeque`: removing from the middle is O(n).

</details>

<details>
<summary><b>Make it generic. What does <code>get</code> return on a miss?</b></summary>
<br>

- Use `LRUCache<K, V>` and `Node<K, V>`.
- Return `null` (or `Optional<V>`) on a miss. With `int`, `-1` is confusing if someone stores `-1`.
- Keys need correct `equals` and `hashCode`.

</details>

<details>
<summary><b>Add an expiry time (TTL)</b></summary>
<br>

1. Store `expiresAt` in each node.
2. In `get`, if the node is expired, remove it from the list and the map, and return a miss.
3. Optional: a background thread removes expired entries nobody reads.

</details>

<details>
<summary><b>What about LFU (Least Frequently Used)?</b></summary>
<br>

- Keep a **count** per key and one linked list **per count**, and track the minimum count.
- A use moves the node from the list of count `c` to count `c + 1`. Evict from the minimum count list.
- Still O(1).

</details>

<details>
<summary><b>How would you test it?</b></summary>
<br>

- **Order:** the dry run above, check what is evicted.
- **Edge cases:** capacity `1`, `put` on an existing key, `get` on a missing key, capacity `0` throws.
- **Concurrency:** many threads doing random `get` and `put`. Values must match, size must stay `<= capacity`, and the list must be consistent both ways.

</details>

<details>
<summary><b>Other approaches</b></summary>
<br>

| Approach | Idea | Time | Why not the main answer |
| --- | --- | --- | --- |
| `LinkedHashMap` (access order) | Built in, `removeEldestEntry` evicts | O(1) | Not allowed here |
| List / `ArrayDeque` + map | Usage order in a list | O(n) | Finding or removing in the middle is O(n) |
| `ConcurrentHashMap` + `ConcurrentLinkedDeque` | No global lock | O(n) | Removing from the middle is O(n), map and deque can disagree |
| Segmented locks | Several small caches, chosen by key hash | O(1) | LRU is only exact per segment |
| Buffered reads (Caffeine style) | Record reads, update the order in batches | O(1) | Much more complex |

</details>
