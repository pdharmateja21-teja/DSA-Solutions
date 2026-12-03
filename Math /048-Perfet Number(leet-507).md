# Perfect Number

## Problem Statement

A perfect number is a positive integer that is equal to the sum of its positive divisors, excluding the number itself.

Given an integer `num`, return `true` if it is a perfect number; otherwise, return `false`.

**Example 1:**

```text
Input: num = 28
Output: true
```

Explanation:

The positive divisors of `28`, excluding itself, are:

```text
1, 2, 4, 7, 14
```

Their sum is:

```text
1 + 2 + 4 + 7 + 14 = 28
```

Therefore, `28` is a perfect number.

**Example 2:**

```text
Input: num = 7
Output: false
```

Explanation:

```text
1 != 7
```

Therefore, `7` is not a perfect number.

---

# Approach

This solution uses **mathematical divisor pairing**.

The main idea is to find all positive divisors of a number and calculate their sum, excluding the number itself.

A straightforward approach would check every number from `1` to `num - 1`. However, your solution improves this by checking divisors only up to the square root of `num`.

Why?

Divisors occur in pairs.

For example, for:

```text
num = 28
```

The divisor pairs are:

```text
1 × 28
2 × 14
4 × 7
```

If `i` divides `num`, its corresponding divisor is:

```text
num / i
```

Therefore, we only need to iterate while:

```java
i * i <= num
```

For every divisor found, both members of its pair are added to `sum`, except when both are the same number (a perfect square).

---

# Code

```java
class Solution {
    public boolean checkPerfectNumber(int num) {
        if (num <= 1) {
            return false;
        }

        int sum = 1;

        for (int i = 2; i * i <= num; i++) {
            if (num % i == 0) {
                if (i * i == num) {
                    sum = sum + i;
                } else {
                    sum = sum + i + (num / i);
                }
            }
        }

        return num == sum;
    }
}
```

---

# Understanding the Code

## 1. Handle Numbers Less Than or Equal to 1

```java
if (num <= 1) {
    return false;
}
```

A perfect number must be a positive integer equal to the sum of its proper divisors.

For `1`, there are no positive divisors excluding itself.

Therefore, numbers less than or equal to `1` cannot be perfect numbers.

## 2. Initialize the Sum

```java
int sum = 1;
```

We initialize `sum` with `1` because `1` is a proper divisor of every integer greater than `1`.

For example:

```text
num = 28
sum = 1
```

We start checking the remaining divisors from `2`.

## 3. Iterate Up to the Square Root

```java
for (int i = 2; i * i <= num; i++)
```

Instead of checking every number up to `num - 1`, we check only until the square root of `num`.

For:

```text
num = 28
```

The loop checks:

```text
i = 2, 3, 4, 5
```

The condition is based on:

```text
i * i <= 28
```

This reduces unnecessary iterations.

## 4. Check Whether the Number Is Divisible

```java
if (num % i == 0)
```

The modulo operator checks whether `i` is a divisor of `num`.

For example:

```text
28 % 2 == 0
28 % 3 != 0
28 % 4 == 0
```

Therefore, `2` and `4` are divisors of `28`.

## 5. Handle Perfect-Square Divisors

```java
if (i * i == num) {
    sum = sum + i;
}
```

This condition handles the case where a divisor pair contains the same number twice.

For example:

```text
num = 36
```

One divisor pair is:

```text
6 × 6 = 36
```

Here:

```text
i = 6
num / i = 6
```

We must add `6` only once.

Otherwise, the same divisor would be counted twice.

## 6. Add Both Divisors

```java
else {
    sum = sum + i + (num / i);
}
```

If `i * i` is not equal to `num`, we have two different divisors:

```text
i
num / i
```

Both are added to the sum.

For example:

```text
num = 28
i = 2

num / i = 14
```

So:

```text
sum = sum + 2 + 14
```

This is the main divisor-pairing operation.

## 7. Compare the Sum With the Original Number

```java
return num == sum;
```

After checking all divisor pairs, compare the sum with the original number.

If both are equal, return `true`.

Otherwise, return `false`.

---

# Detailed Code Flow

Consider:

```text
num = 28
```

Initially:

```text
sum = 1
```

The loop starts with `i = 2`.

### Iteration 1 — i = 2

Check:

```text
28 % 2 == 0
```

This is true.

Now check:

```text
2 * 2 == 28
```

This is false.

So execute:

```text
sum = sum + 2 + (28 / 2)
sum = 1 + 2 + 14
sum = 17
```

Current state:

```text
sum = 17
```

### Iteration 2 — i = 3

Check:

```text
28 % 3 == 0
```

This is false.

Therefore, nothing is added.

```text
sum = 17
```

### Iteration 3 — i = 4

Check:

```text
28 % 4 == 0
```

This is true.

Check:

```text
4 * 4 == 28
```

This is false.

So execute:

```text
sum = sum + 4 + (28 / 4)
sum = 17 + 4 + 7
sum = 28
```

Current state:

```text
sum = 28
```

### Iteration 4 — i = 5

Check:

```text
28 % 5 == 0
```

This is false.

No change to `sum`.

The next value of `i` is `6`, but:

```text
6 * 6 > 28
```

The loop terminates.

Finally:

```java
return num == sum;
```

```text
28 == 28
```

Result:

```text
true
```

---

# Dry Run

For:

```text
num = 28
```

| `i` | `num % i == 0` | Divisor Pair | `sum` |
|---:|---|---|---:|
| Initial | — | `1` | 1 |
| 2 | true | `2, 14` | 17 |
| 3 | false | — | 17 |
| 4 | true | `4, 7` | 28 |
| 5 | false | — | 28 |

Final comparison:

```text
num == sum
28 == 28
```

**Output: `true`**

---

# Understanding Divisor Pairing

This is the most important concept in your solution.

Consider:

```text
num = 36
```

Its divisor pairs are:

| Divisor `i` | Paired Divisor `num / i` |
|---:|---:|
| 1 | 36 |
| 2 | 18 |
| 3 | 12 |
| 4 | 9 |
| 6 | 6 |

Notice that once we reach `6`, the divisor pairs start repeating in reverse order.

For example:

```text
2 × 18 = 36
18 × 2 = 36
```

There is no need to check both `2` and `18`.

That is why checking only up to the square root is sufficient.

Also, for `36`, the pair `(6, 6)` must be counted only once because both divisors are identical.

Your condition:

```java
if (i * i == num)
```

handles this correctly.

---

# Why This Solution Works

Every divisor of a number, apart from its square-root divisor when the number is a perfect square, has a corresponding paired divisor.

By checking divisors only up to the square root, the algorithm finds every divisor pair without checking the same pair twice.

It adds each proper divisor exactly once and finally compares the total with the original number.

Therefore, the solution correctly determines whether the given number is perfect.

---

# Approach Evaluation

**Approach Type:** Mathematics + Divisor Pairing

Your approach is correct and efficient.

Important strengths:

- Avoids checking every number up to `num - 1`.
- Uses divisor pairs to reduce iterations.
- Handles perfect-square numbers without counting the square-root divisor twice.
- Excludes the original number from the divisor sum.
- Uses constant auxiliary space.

The most important optimization is:

```java
i * i <= num
```

Instead of iterating up to `num`, the algorithm checks only up to its square root.

---

# Time Complexity

The loop runs from `2` to approximately `√num`.

Each iteration performs constant-time operations.

**Time Complexity: O(√N)**

# Space Complexity

Only one additional variable, `sum`, is used.

No additional data structures are required.

**Space Complexity: O(1)**

---

# LeetCode Submission Result

<badge color="success">Accepted</badge>

The following is the **original screenshot of your accepted LeetCode submission**, showing the runtime, memory usage, and percentile rankings.

<img width="1917" height="908" alt="Screenshot 2026-12-03 231749" src="https://github.com/user-attachments/assets/c696779a-b906-4098-a9d8-520d69f7fcdf" />


### Submission Performance

| Metric | Result |
|---|---:|
| Submission Status | Accepted |
| Runtime | **2 ms** |
| Runtime Percentile | **Beats 93.98%** |
| Memory Usage | **41.60 MB** |
| Memory Percentile | **Beats 55.28%** |

The screenshot also shows the test case:

```text
Input:  num = 28
Output: true
```

*Note: Runtime and memory percentiles may vary between submissions.*

---

# Key Takeaways

- A perfect number equals the sum of its proper divisors.
- Initialize `sum = 1` for numbers greater than `1`.
- Use `num % i == 0` to identify divisors.
- Every divisor has a paired divisor: `num / i`.
- Check only until `√num` to avoid duplicate divisor pairs.
- Add both divisors when they are different.
- Add the square-root divisor only once for perfect squares.
- Finally, compare `num == sum`.
- Time Complexity: **O(√N)**
- Space Complexity: **O(1)**

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Perfect Number](https://leetcode.com/problems/perfect-number/)
