# Thread-Safe LRU Cache

**Pattern:** HashMap + Doubly Linked List (Interview Simulation)

> [!TIP]
> **Key Insight:** We need two things in O(1): **find a key**, and **move it to the front or remove the oldest one**.
>
> - **HashMap:** finds the node for a key in O(1).
> - **Doubly linked list:** moves or removes a node in O(1) once we have it.
> - **One lock** (`synchronized`) makes `get` and `put` thread-safe.

## The Question

Write a Java program to implement a thread-safe LRU (Least Recently Used) cache **without using `LinkedHashMap`**.

- Implement `get(key)` and `put(key, value)`.
- Both operations must be **O(1)**.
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

---

## How to Think in the Interview (and What to Say)

### Step 1: Ask clarifying questions

Ask these before you write any code.

- Is the capacity fixed and positive?
- What are the key and value types? (Assume `int`, say you can make it generic later.)
- What does `get` return when the key is missing? (Assume `-1`.)
- Does `put` on an existing key count as a use? (Yes, it becomes most recently used.)
- Many threads will call it at the same time. Is exact LRU order required? (Assume yes.)

> **Say:** "Before I start, a few quick questions. Is capacity fixed and positive? Are keys and values ints? What should get return on a miss? And does updating an existing key count as a use? I'll assume ints, minus one on a miss, and that an update counts as a use. I'll also make it safe for many threads."

### Step 2: Say the simple version and why it fails

- Keep a list of entries in usage order.
- Finding a key is **O(n)**. Moving it to the front is **O(n)**.

> **Say:** "The simple way is a list in usage order. But finding a key and moving it both take O(n). We need O(1), so we need something better."

### Step 3: Find the key idea

We need two O(1) things:

1. **Find** an entry by key: **HashMap**.
2. **Move** an entry to the front, and **remove** the oldest: **doubly linked list**, because if we hold the node, we can cut it out without searching.

The map stores `key -> node`, so the map finds the node and the list moves it.

![HashMap and doubly linked list](images/lru_structure.png)

> **Say:** "A HashMap finds a node in O(1). A doubly linked list can move or remove a node in O(1) if I already have the node. So I'll keep a map from key to node, and the list keeps the usage order."

### Step 4: Say the design out loud

- **Front** of the list = most recently used. **Back** = least recently used.
- Use **dummy `head` and `tail` nodes**, so we never check for null at the ends.
- Each node stores its **key** too, so when we evict a node we can remove its key from the map.
- Four small helpers: `addAfterHead`, `removeNode`, `moveToHead`, `removeTail`.

> **Say:** "The most recent entry sits right after head, the oldest sits right before tail. I'll use dummy head and tail nodes so I never handle null. Each node stores its key, so on eviction I can also delete it from the map."

### Step 5: Say how you make it thread-safe

- `get` also **changes** the list (it moves the node), so even a read is a write.
- Map and list must change together, so **one lock** protects both.
- `synchronized` on `get` and `put` is the simplest correct choice.

> **Say:** "Both methods touch the map and the list, and even get changes the order. So I'll use one lock and mark get and put as synchronized. It is simple and correct. If we need more throughput I can talk about alternatives."

### Step 6: Walk the example before you code

<details>
<summary><b>Dry run: capacity 2</b></summary>
<br>

![Dry run with capacity 2](images/lru_dry_run.png)

</details>

> **Say:** "Let me walk through capacity 2. After put 1 and put 2 the list is 2, 1. get 1 moves 1 to the front. put 3 makes the size 3, so I remove the node before tail, which is 2. Then get 2 returns minus one."

---

## What to Code, and in What Order

1. **Node class:** `key`, `value`, `prev`, `next`.
2. **Fields:** `capacity`, `map`, dummy `head` and `tail`.
3. **Constructor:** reject capacity `<= 0`, then link `head.next = tail` and `tail.prev = head`.
4. **Helpers:** `addAfterHead`, `removeNode`, `moveToHead`, `removeTail`.
5. **`get`:** missing -> `-1`. Found -> `moveToHead`, return the value.
6. **`put`:**
   - Key exists: update the value, `moveToHead`.
   - New key: create the node, `map.put`, `addAfterHead`.
   - Size over capacity: `removeTail`, then `map.remove(lru.key)`.
7. **Add `synchronized`** to `get` and `put`.

**Coding tips**
- Write the helpers first. Then `get` and `put` are only a few lines.
- In `addAfterHead`, set the new node's own pointers first, then fix `head.next.prev` and `head.next`. The other order loses the old first node.

---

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
  * Linked list add, remove and move are O(1), because we already hold the node.
  * Nothing loops over the cache.
* **Space Complexity: O(n)**
  * The map holds at most `n` entries.
  * The list holds at most `n` nodes, plus the 2 dummy nodes.
* **Lock cost**
  * Operations run one at a time, so they wait for each other. Each one is O(1), so the wait is short.

---

## Follow-Up Questions (and What to Say)

<details>
<summary><b>1. Why a doubly linked list, not a singly linked list?</b></summary>
<br>

To remove a node in O(1) we need its **previous** node. A singly linked list has no `prev`, so we would walk from the head to find it, which is O(n).

> **Say:** "Removing a node needs its previous node. With a doubly linked list I have it directly, so removal is O(1). With a singly linked list I would have to search for it."

</details>

<details>
<summary><b>2. Why does the Node store the key?</b></summary>
<br>

On eviction we get a node from the list (`tail.prev`). To remove it from the map we need its **key**. Without the key in the node, we would have to search the map for the value, which is O(n).

> **Say:** "When I evict the node before tail, I must also delete it from the map. The node knows its key, so that is one O(1) remove."

</details>

<details>
<summary><b>3. Why dummy head and tail nodes?</b></summary>
<br>

- With dummy nodes, every real node always has a `prev` and a `next`.
- `addAfterHead`, `removeNode` and `removeTail` need **no null checks**, and no special case for an empty list or one element.

> **Say:** "Dummy nodes remove the edge cases. Every real node has neighbours, so the same three pointer lines work for the first, last and only element."

</details>

<details>
<summary><b>4. Why does <code>get</code> also need the lock? Can we use a ReadWriteLock?</b></summary>
<br>

- `get` **changes the list** (it moves the node to the front). So `get` is a write, not a read.
- A read lock lets many threads in at once. Two `get` calls moving nodes at the same time would corrupt the list.
- So a read-write lock does not help here.

> **Say:** "In an LRU cache even a read changes the order, so get is really a write. A read lock would let two threads change the list at once. That is why get and put share one exclusive lock."

</details>

<details>
<summary><b>5. What goes wrong without <code>synchronized</code>?</b></summary>
<br>

- Two threads call `put` at the same time. Both read `head.next`, and both link their node in. One node is lost from the list, or `prev` and `next` point to the wrong nodes.
- The map and the list no longer match, so the size can go over `capacity`, and eviction can remove the wrong entry.
- `HashMap` itself is also not thread-safe.

> **Say:** "Without the lock, two puts can both read the same head.next and overwrite each other's links, so the list breaks and the map and list stop matching."

</details>

<details>
<summary><b>6. <code>synchronized</code> or <code>ReentrantLock</code>?</b></summary>
<br>

- Both give the same safety here.
- `synchronized` is shorter and cannot forget to unlock.
- `ReentrantLock` adds: `tryLock` (do not wait forever), a **fair** option, interruptible waiting. Always unlock in `finally`.

> **Say:** "synchronized is enough and simplest. I would pick ReentrantLock if I need tryLock with a timeout, fairness, or interruptible waiting. I would always unlock in a finally block."

The generic `ReentrantLock` version is in "Other Approaches" below.

</details>

<details>
<summary><b>7. One lock is a bottleneck. How would you scale it?</b></summary>
<br>

- **Segments:** make several small LRU caches (for example 16). Choose one by `hash(key) % 16`. Each has its own lock, so threads on different segments do not wait.
  * **Trade-off:** LRU is only **per segment**, not exact across the whole cache.
- **Buffered reads:** record reads in a buffer and update the order in batches. This is what production caches like Caffeine do.
- **Do not** just use `ConcurrentHashMap` + `ConcurrentLinkedDeque`: removing a key from the middle of the deque is O(n), and the map and deque can disagree.

> **Say:** "I would split the cache into segments, each with its own lock, chosen by the key's hash. The cost is that LRU order is only exact inside a segment. In real systems I would use a library like Caffeine."

</details>

<details>
<summary><b>8. Make it generic. What should <code>get</code> return on a miss?</b></summary>
<br>

- Use `LRUCache<K, V>` and `Node<K, V>`.
- Return `null` on a miss. With `int`, `-1` is confusing if someone stores `-1`.
- `Optional<V>` is also fine. Keys need correct `equals` and `hashCode`.

> **Say:** "With generics, get returns null on a miss, or an Optional. With ints, minus one is ambiguous if someone stores minus one."

The full generic code is in "Other Approaches" below.

</details>

<details>
<summary><b>9. Add an expiry time (TTL) to entries</b></summary>
<br>

1. Store an `expiresAt` time in each node.
2. In `get`: if the node is expired, remove it from the list and the map, and return a miss.
3. Optional: a background thread removes expired entries now and then.

All of it is still O(1) per operation. Expiry is checked **lazily** on `get`.

> **Say:** "I would store an expiry time in each node and check it in get. If it is expired I remove it and return a miss. A background cleaner can free expired entries that nobody reads."

</details>

<details>
<summary><b>10. How would you test it?</b></summary>
<br>

- **Order test:** the dry run above. Check what is evicted.
- **Edge cases:** capacity `1`, `put` on an existing key, `get` on a missing key, capacity `0` throws.
- **Concurrency test:** many threads doing random `get` and `put`.
  * Every value read must match what was written for that key.
  * At the end the size must be `<= capacity`.
  * The list must be consistent both ways (`next` and `prev`).

> **Say:** "I would check the eviction order, then the edge cases like capacity one and updating an existing key. Then a stress test with many threads, checking values, size at most capacity, and that the list links are consistent."

</details>

<details>
<summary><b>11. What if they want LFU (Least Frequently Used) instead?</b></summary>
<br>

- Keep a **count** per key.
- Keep one doubly linked list **per count**, and track the **minimum count**.
- `get` and `put` move a node from the list of count `c` to the list of count `c + 1`. Eviction removes from the list of the minimum count (oldest in that list).
- Still O(1) per operation.

> **Say:** "LFU keeps a use count per key, and a list of keys for each count. A use moves the key from count c to c plus one. To evict I take from the lowest count list. It is still O(1)."

</details>

---

## Other Approaches

<details>
<summary><b>Other approaches (table and generic version)</b></summary>
<br>

| Approach | Idea | Time | Why not the main answer |
| --- | --- | --- | --- |
| `LinkedHashMap` (access order) | Built in, `removeEldestEntry` evicts | O(1) | Not allowed in this question |
| List / `ArrayDeque` + map | Usage order in a list | O(n) | Finding or removing in the middle is O(n) |
| `ConcurrentHashMap` + `ConcurrentLinkedDeque` | No global lock | O(n) | Removing from the middle of the deque is O(n), map and deque can disagree |
| Segmented locks | Several small caches, chosen by key hash | O(1) | LRU is only exact per segment |
| Buffered reads (Caffeine style) | Record reads, update order in batches | O(1) | Much more complex |

**Generic version with `ReentrantLock`**

```java
class LRUCache<K, V> {
    private static class Node<K, V> {
        K key;
        V value;
        Node<K, V> prev;
        Node<K, V> next;

        Node(K key, V value) {
            this.key = key;
            this.value = value;
        }
    }

    private final int capacity;
    private final Map<K, Node<K, V>> map = new HashMap<>();
    private final Node<K, V> head = new Node<>(null, null);
    private final Node<K, V> tail = new Node<>(null, null);
    private final ReentrantLock lock = new ReentrantLock();

    public LRUCache(int capacity) {
        if (capacity <= 0) {
            throw new IllegalArgumentException("Capacity must be positive");
        }

        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    private void addAfterHead(Node<K, V> node) {
        node.next = head.next;
        node.prev = head;

        head.next.prev = node;
        head.next = node;
    }

    private void removeNode(Node<K, V> node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    // returns null when the key is not in the cache
    public V get(K key) {
        lock.lock();
        try {
            Node<K, V> node = map.get(key);
            if (node == null) {
                return null;
            }

            removeNode(node);
            addAfterHead(node);
            return node.value;
        } finally {
            // always release the lock, even if something throws
            lock.unlock();
        }
    }

    public void put(K key, V value) {
        lock.lock();
        try {
            Node<K, V> node = map.get(key);

            // key already exists: update the value and mark it as just used
            if (node != null) {
                node.value = value;
                removeNode(node);
                addAfterHead(node);
                return;
            }

            // new key: add it at the front
            node = new Node<>(key, value);
            map.put(key, node);
            addAfterHead(node);

            // over capacity: remove the least recently used entry
            if (map.size() > capacity) {
                Node<K, V> lru = tail.prev;
                removeNode(lru);
                map.remove(lru.key);
            }
        } finally {
            lock.unlock();
        }
    }
}
```

Needs these imports: `java.util.HashMap`, `java.util.Map`, `java.util.concurrent.locks.ReentrantLock`.

</details>