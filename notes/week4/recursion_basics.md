# Recursion Basics

**Pattern:** Recursion

![Pattern](https://img.shields.io/badge/Pattern-Recursion-3b82f6?style=flat-square) ![Time](https://img.shields.io/badge/Time-O(n)-22c55e?style=flat-square) ![Space](https://img.shields.io/badge/Space-O(n)-22c55e?style=flat-square)

---

> [!TIP]
> **Key insight:** A recursive function solves one small step, then calls itself for the rest of the problem. It must stop at a **base case**, or the calls pile up until the program crashes.

## The 3 Rules

1. **Base case:** the condition where the function stops and returns. It comes first.
2. **One small step:** do one piece of the work (print one thing, add one number, swap one pair).
3. **Smaller call:** call the same function for the rest, with a smaller problem (`i + 1`, `n - 1`, `l + 1`, `r - 1`).

To write one, first ask: **what is the one task this function does?** Then decide when it stops, and let the function call itself for the rest. A function can have more than one base case (for example `n == 0` and `n == 1`), and each one just returns.

```java
// the shape of almost every recursive function
static void f(int i, int n) {
    // rule 1: base case, stop here
    if (i > n) {
        return;
    }

    // rule 2: do one small step
    System.out.println(i);

    // rule 3: call the same function for the rest
    f(i + 1, n);
}
```

## Two Styles

| Style | How the answer comes out | Example |
| --- | --- | --- |
| **Parameterised** | The answer is carried in a parameter and is ready at the base case. | `sumParam(i - 1, sum + i)` |
| **Functional** | The function returns the answer, built from the smaller call. | `n + sumFunc(n - 1)` |

```java
// parameterised: carry the sum, the answer is ready at the base case
static int sumParam(int i, int sum) {
    // base case: nothing left to add
    if (i < 1) {
        return sum;
    }
    // add i to the carried sum, then solve for i - 1
    return sumParam(i - 1, sum + i);
}

// functional: the answer is built from the smaller answer
static int sumFunc(int n) {
    // base case: the sum of the first 0 numbers is 0
    if (n == 0) {
        return 0;
    }
    // n plus the sum of the first n - 1 numbers
    return n + sumFunc(n - 1);
}
```

Which style to use: if the problem says "return the answer", use **functional**. If you only need to carry values along and print at the end, use **parameterised**. Learn both patterns and most recursion problems become a mix of them.

## Recursion vs Backtracking

**Recursion** is the technique: a function calls itself on a smaller problem. **Backtracking** is one way of using it: **try a choice, go deeper, then undo the choice** and try the next one. Every backtracking solution is recursive, but most recursion (sum, factorial, reverse, Fibonacci) is not backtracking, because nothing is undone.

| | Plain recursion | Backtracking |
| --- | --- | --- |
| Idea | Solve one small step, then the rest | Try a choice, explore, undo, try the next |
| Shared state undone? | No | Yes |
| Typical goal | One answer (sum, factorial, Fibonacci) | All answers, or any valid answer (subsets, N-Queens) |
| Stops early? | At the base case | At the base case, and when a choice breaks a rule (pruning) |

You undo because all the calls share one list or board. After exploring one choice, you must get back to the same starting point to try the next choice.

## Patterns at a Glance

| Problem | What changes | Base case |
| --- | --- | --- |
| Print a name n times | Call `i + 1`, stop when `i > n` | `i > n` |
| Print 1 to n | Same, print `i` | `i > n` |
| Print n to 1 | Call `i - 1` | `i < 1` |
| Print 1 to n, using only `- 1` | Print **after** the call | `i < 1` |
| Sum of first n | Add `n`, ask for `n - 1` | `n == 0` returns `0` |
| Factorial of n | Multiply by `n`, ask for `n - 1` | `n == 0` returns `1` |
| Reverse an array | Swap one pair, move both ends inward | `left >= right` |
| Check palindrome | Compare one pair, move inward | `i >= n / 2` returns `true` |
| Fibonacci | **Two** calls: `n - 1` and `n - 2` | `n <= 1` returns `n` |

## Complexity

| Case | Time | Extra space |
| --- | --- | --- |
| One call per step (print, sum, factorial) | O(n) | O(n), the waiting calls on the stack |
| Reverse array, palindrome | O(n / 2), which is O(n) | O(n / 2), which is O(n) |
| Fibonacci (two calls per step) | about O(2^n) | O(n), the deepest chain of waiting calls |

<details>
<summary><b>What happens in memory (stack, stack overflow, recursion tree)</b></summary>
<br>

**Infinite recursion.** A function that calls itself with no base case never stops:

```java
// no base case: this never stops
static void f() {
    System.out.println(1);
    f();
}
```

It prints `1` again and again. Every call is still waiting for the next one to finish, so the waiting calls pile up in memory until it runs out and the program crashes with a stack overflow.

**Adding a base case.** Take `n = 3` and this function with a base case:

```java
static void f(int count) {
    // base case: stop when count reaches 3
    if (count == 3) {
        return;
    }
    System.out.println(count);
    f(count + 1);
}
```

1. `f(0)` prints `0` and calls `f(1)`. `f(0)` is not finished, so it **waits** in memory.
2. `f(1)` prints `1`, calls `f(2)`, and waits.
3. `f(2)` prints `2`, calls `f(3)`, and waits.
4. `f(3)` hits the base case and returns. Now `f(2)` finishes, then `f(1)`, then `f(0)`.

- **Stack:** the place where calls that are not finished wait. It has a fixed size.
- **Stack overflow:** the crash when the stack runs out of space.
- **Recursion tree:** a short drawing of who called whom, instead of writing the whole function again every time. For this function it is a straight line: `f(0) -> f(1) -> f(2) -> f(3)`, and then every call returns back the same way.

</details>

<details>
<summary><b>Printing patterns (name n times, 1 to n, n to 1)</b></summary>
<br>

These three differ only in the parameter that changes and the base case.

```java
// print a name n times, i counts how many we have printed
static void printName(int i, int n) {
    if (i > n) {
        return;
    }
    System.out.println("Raj");
    printName(i + 1, n);
}

// print 1 to n: start at 1 and go up
static void printUp(int i, int n) {
    if (i > n) {
        return;
    }
    System.out.println(i);
    printUp(i + 1, n);
}

// print n to 1: start at n and go down
static void printDown(int i) {
    if (i < 1) {
        return;
    }
    System.out.println(i);
    printDown(i - 1);
}
```

Call them as `printName(1, n)`, `printUp(1, n)` and `printDown(n)`.

No global variable is needed: the changing value `i` travels in the parameter. That is the idea of **changing the parameter**.

Trace of `printName(1, 3)`:

| Call | `i > n`? | Prints | Next call |
| --- | --- | --- | --- |
| `printName(1, 3)` | no | Raj | `printName(2, 3)` |
| `printName(2, 3)` | no | Raj | `printName(3, 3)` |
| `printName(3, 3)` | no | Raj | `printName(4, 3)` |
| `printName(4, 3)` | yes, returns | | |

It prints 3 times, so a name printed n times takes n calls.

</details>

<details>
<summary><b>Backtracking: try, explore, undo (subsets)</b></summary>
<br>

The function changes shared state (a list), calls itself, then puts the state back.

```java
// all subsets of nums, current is the one list shared by every call
static void subsets(int i, int[] nums, List<Integer> current, List<List<Integer>> result) {
    // base case: decided for every number, so save a copy of this subset
    if (i == nums.length) {
        result.add(new ArrayList<>(current));
        return;
    }

    // choice 1: pick nums[i], then explore deeper
    current.add(nums[i]);
    subsets(i + 1, nums, current, result);

    // undo the pick (this is the "back" in backtracking)
    current.remove(current.size() - 1);

    // choice 2: do not pick nums[i], then explore deeper
    subsets(i + 1, nums, current, result);
}
```

For `nums = [1, 2]`:

| Step | `current` | What happens |
| --- | --- | --- |
| pick 1, pick 2 | `[1, 2]` | end reached, save `[1, 2]` |
| undo 2 | `[1]` | go back one step |
| pick 1, skip 2 | `[1]` | end reached, save `[1]` |
| undo 1 | `[]` | go back again |
| skip 1, pick 2 | `[2]` | end reached, save `[2]` |
| undo 2, skip 2 | `[]` | end reached, save `[]` |

The result is `[1, 2]`, `[1]`, `[2]`, `[]`. Without the undo line, `current` would keep growing and every later subset would be wrong.

**Pruning:** in problems like N-Queens, if a placement already breaks a rule, do not go deeper. Undo it and try the next square. This saves a lot of work.

**Where it shows up:** pick / not-pick problems (subsets, combinations) are this code with a pick and an undo. Placement problems (N-Queens, Sudoku, M-Coloring, Rat in a Maze) are place, check the rule, recurse, undo.

</details>

<details>
<summary><b>Print after the call (work on the way back)</b></summary>
<br>

**Task:** print 1 to n, but you may only use `i - 1`, not `i + 1`.

The print line is placed **after** the recursive call. The function goes all the way down first, and the prints happen on the way back.

```java
// print 1 to n by starting at n and printing after the call
static void printUpBacktrack(int i) {
    // base case: stop below 1
    if (i < 1) {
        return;
    }
    // go down first, nothing is printed yet
    printUpBacktrack(i - 1);
    // on the way back up, print i
    System.out.println(i);
}
```

Call it as `printUpBacktrack(3)`:
1. `f(3)` calls `f(2)`, which calls `f(1)`, which calls `f(0)`.
2. `f(0)` hits the base case and returns.
3. `f(1)` prints `1`, then `f(2)` prints `2`, then `f(3)` prints `3`.

The last call finishes first, so the smallest number is printed first. (This is sometimes also called "backtracking", but it is not the try-and-undo kind from the Recursion vs Backtracking section: nothing is undone here, the work just happens on the way back.)

**The other way round:** print `n` down to `1` using only `i + 1`. Start at `1`, call `i + 1` first, and print after the call.

```java
// print n to 1 by starting at 1 and printing after the call
static void printDownBacktrack(int i, int n) {
    // base case: past n
    if (i > n) {
        return;
    }
    // go up first, nothing is printed yet
    printDownBacktrack(i + 1, n);
    // on the way back, print i
    System.out.println(i);
}
```

Call it as `printDownBacktrack(1, 3)`. The calls go `1, 2, 3, 4`. At `4` it returns, then `3` is printed, then `2`, then `1`. So a print before the call gives one order, and a print after the call gives the reverse.

</details>

<details>
<summary><b>Sum and factorial (the base case trap)</b></summary>
<br>

Sum of the first 3 numbers, **parameterised** style, with `sumParam(3, 0)`. The sum is carried down and is ready at the base case:

| Call | `i < 1`? | Next call |
| --- | --- | --- |
| `sumParam(3, 0)` | no | `sumParam(2, 3)` |
| `sumParam(2, 3)` | no | `sumParam(1, 5)` |
| `sumParam(1, 5)` | no | `sumParam(0, 6)` |
| `sumParam(0, 6)` | yes, returns `6` | |

You can also print `sum` at the base case instead of returning it. The idea is the same: the answer is built on the way down.

Sum of the first 3 numbers, **functional** style:
- `sumFunc(3) = 3 + sumFunc(2)`, which is `3 + (2 + sumFunc(1))`, which is `3 + (2 + (1 + sumFunc(0)))`.
- `sumFunc(0)` returns `0`, so the answers come back as `1`, then `3`, then `6`. The answer is built on the way back.

Factorial is the same with `*` instead of `+`:

```java
// factorial: n * (n - 1) * ... * 1
static int factorial(int n) {
    // base case: the factorial of 0 is 1
    if (n == 0) {
        return 1;
    }
    // multiply n by the factorial of n - 1
    return n * factorial(n - 1);
}
```

`factorial(3)` goes `3 * factorial(2)`, which is `3 * (2 * factorial(1))`, which is `3 * (2 * (1 * factorial(0)))`. With `factorial(0) = 1` it comes back as `1`, `2`, `6`.

For both sum and factorial, the base case can also be `n == 1` returning `1`. That works for `n >= 1`.

**The trap:** the base case must return `1`, not `0`. With `return 0`, the last step becomes `1 * 0 = 0`, and every product above it is `0` too, so `factorial(3)` gives `0`. For a sum the base case is `0` because adding 0 changes nothing. For a product it is `1` because multiplying by 1 changes nothing.

</details>

<details>
<summary><b>Reverse an array (two pointers, then one pointer)</b></summary>
<br>

The array `1 2 3 4 5` reversed is `5 4 3 2 1`. The small step is to **swap the two ends**, then do the same for the inside.

```java
// two pointers: swap the ends, then move both inward
static void reverseTwoPointers(int[] arr, int left, int right) {
    // base case: the pointers met or crossed, nothing left to swap
    if (left >= right) {
        return;
    }

    // swap the two ends
    int temp = arr[left];
    arr[left] = arr[right];
    arr[right] = temp;

    // do the same for the inside
    reverseTwoPointers(arr, left + 1, right - 1);
}
```

Call it as `reverseTwoPointers(arr, 0, arr.length - 1)`:

| Call | Array before | Swap | Array after |
| --- | --- | --- | --- |
| `left = 0, right = 4` | 1 2 3 4 5 | 1 and 5 | 5 2 3 4 1 |
| `left = 1, right = 3` | 5 2 3 4 1 | 2 and 4 | 5 4 3 2 1 |
| `left = 2, right = 2` | 5 4 3 2 1 | none, `left >= right` | 5 4 3 2 1 |

The middle element never needs a swap. The plain loop version of this is a `while (left < right)` loop with the same swap; the recursion just replaces the loop.

**With one pointer.** The partner of index `i` is always `n - i - 1`, so only `i` is needed. Stop once `i` reaches the middle, `n / 2`.

```java
// one pointer: index i pairs with index n - i - 1
static void reverseOnePointer(int[] arr, int i) {
    int n = arr.length;

    // base case: past the middle, every pair is swapped
    if (i >= n / 2) {
        return;
    }

    // swap i with its partner
    int temp = arr[i];
    arr[i] = arr[n - i - 1];
    arr[n - i - 1] = temp;

    // move to the next pair
    reverseOnePointer(arr, i + 1);
}
```

Call it as `reverseOnePointer(arr, 0)`. For `n = 5`, `i` goes `0, 1`, and stops at `2` because `2 >= 5 / 2`. Arrays are passed by reference, so the swaps change the original array.

</details>

<details>
<summary><b>Check a palindrome</b></summary>
<br>

A palindrome reads the same reversed (`madam`). So the left half must match the right half: compare the first with the last, the second with the second last, and so on. It is the reverse code with a **check** instead of a swap, and it returns `true` or `false`.

```java
// compare index i with its partner n - i - 1
static boolean isPalindrome(String s, int i) {
    int n = s.length();

    // base case: every pair matched, so it is a palindrome
    if (i >= n / 2) {
        return true;
    }

    // a pair does not match, so it is not a palindrome
    if (s.charAt(i) != s.charAt(n - i - 1)) {
        return false;
    }

    // this pair matches, so check the next pair and pass its answer up
    return isPalindrome(s, i + 1);
}
```

Call it as `isPalindrome(s, 0)`.
- `madam`: `m = m`, `a = a`, then `i = 2` is `>= 5 / 2`, so it returns `true`.
- `madsm`: `m = m`, then `a != s`, so it returns `false` straight away and the rest is never checked.

</details>

<details>
<summary><b>Fibonacci: two recursive calls</b></summary>
<br>

The Fibonacci numbers are `0, 1, 1, 2, 3, 5, 8, ...`. Each one is the sum of the two before it: `f(n) = f(n - 1) + f(n - 2)`. Call the first one the 0th: `f(0) = 0`, `f(1) = 1`, `f(2) = 1`, `f(3) = 2`, `f(4) = 3`.

**With a loop first.** Fill an array from the start, each cell from the two before it:

```java
// Fibonacci with a loop, O(n)
static int fibLoop(int n) {
    // f(0) = 0 and f(1) = 1
    if (n <= 1) {
        return n;
    }
    int[] f = new int[n + 1];
    f[0] = 0;
    f[1] = 1;

    // each number is the sum of the two before it
    for (int i = 2; i <= n; i++) {
        f[i] = f[i - 1] + f[i - 2];
    }
    return f[n];
}
```

**Turning it into recursion.** The loop line `f[i] = f[i - 1] + f[i - 2]` is already the answer. To get `f(n)` we need `f(n - 1)` and `f(n - 2)`. The first two values (`f(0)` and `f(1)`) become the base case, and the loop line becomes two recursive calls:

```java
// nth Fibonacci number
static int fib(int n) {
    // base cases: f(0) = 0 and f(1) = 1, which is just n
    if (n <= 1) {
        return n;
    }

    // the first call runs completely before the second one starts
    int last = fib(n - 1);
    int secondLast = fib(n - 2);

    // add the two earlier numbers
    return last + secondLast;
}
```

**Two calls do not run at the same time.** `fib(n - 1)` goes all the way down and comes back first. Only then does `fib(n - 2)` start.

Recursion tree for `fib(4)`:

```
              f(4)
            /      \
         f(3)       f(2)
        /    \     /    \
     f(2)   f(1) f(1)  f(0)
    /    \
 f(1)   f(0)
```

Execution goes left first: `f(1) = 1` and `f(0) = 0` give `f(2) = 1`. With `f(1) = 1`, that gives `f(3) = 2`. The right side gives `f(2) = 1`. So `f(4) = 2 + 1 = 3`.

**Why about 2^n:** every call makes two more calls, so the tree roughly doubles at each level. It is not exactly 2^n, because `n - 2` is a shorter branch than `n - 1`: `fib(4)` makes 9 calls, not 16. Dynamic programming removes the repeated work later.

</details>
