# Partition Labels

## The Question

You are given a string `s`. We want to partition the string into as many parts as possible so that each letter appears in at most one part. Return a list of integers representing the size of these parts.

---

## The Strategy: Greedy Moving Goalpost

### 1. The "Last Occurrence" Rule

To ensure a letter doesn't appear in two different parts, a partition containing a character must extend at least to that character's **very last appearance** in the string.

### 2. The Algorithm

1. **Pre-processing:** Scan the string once to record the **last index** of every character (e.g., `last['a'] = 15`).
2. **The Chase:** Walk through the string with a pointer `i`.
3. **Update the Goalpost:** For every character we see, check its last occurrence. If it's further than our current `end`, update `end`.
4. **The Cut:** When our current index `i` finally reaches `end`, it means we've safely included every occurrence of all characters seen so far. We "cut" the partition here and start a new one.

---

## Implementation (Java)

```java
import java.util.*;

class Solution {
    public List<Integer> partitionLabels(String s) {
        // 1. Store the last index of each character
        int[] last = new int[26];
        for (int i = 0; i < s.length(); i++) {
            last[s.charAt(i) - 'a'] = i;
        }

        List<Integer> result = new ArrayList<>();
        int start = 0; // Beginning of current partition
        int end = 0;   // The "moving goalpost"

        // 2. Traverse the string to find partition points
        for (int i = 0; i < s.length(); i++) {
            // How far does this current partition HAVE to go?
            end = Math.max(end, last[s.charAt(i) - 'a']);

            // If we've reached the furthest necessary point
            if (i == end) {
                result.add(i - start + 1);
                start = i + 1; // Prepare for the next partition
            }
        }
        return result;
    }
}
```

---

## Complexity Analysis

| Metric    | Complexity | Why?                                                                        |
| --------- | ---------- | --------------------------------------------------------------------------- |
| **Time**  | `O(n)`     | We pass through the string twice (once for last indices, once to cut).      |
| **Space** | `O(1)`     | The `last` array is size 26, which is constant regardless of string length. |

---

## Deep Dive & Interview Pro-Tips

- **Greedy Choice:** We are being "greedy" by closing the partition as soon as it is legally possible (`i == end`). This ensures we get the **maximum** number of partitions.
- **The Math:** The size of a partition is `(end - start + 1)`.
- **Space Optimization:** Using `int[26]` is better than a `HashMap` here because we know the character set is limited to lowercase English letters.
