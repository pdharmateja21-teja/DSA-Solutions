# Reverse Integer

## Problem Statement

Given a signed 32-bit integer `x`, reverse its digits and return the reversed integer.

If reversing the integer causes the result to go outside the signed 32-bit integer range, return `0`.

```text
Integer.MIN_VALUE = -2147483648
Integer.MAX_VALUE =  2147483647
```

**Examples:**

```text
Input:  x = 123
Output: 321

Input:  x = -123
Output: -321

Input:  x = 120
Output: 21

Input:  x = 1534236469
Output: 0
```

---

# Approach

This solution uses **mathematical digit extraction and reversal**.

The main idea is to extract the last digit of the number and append it to the reversed number.

| Operation | Purpose |
|---|---|
| `x % 10` | Extracts the last digit |
| `reverse * 10 + digit` | Appends the extracted digit |
| `x / 10` | Removes the last digit |

For example:

```text
x = 1234

Extracted digits: 4 → 3 → 2 → 1
Reversed number:  4 → 43 → 432 → 4321
```

The solution also checks for integer overflow before performing multiplication and addition.

---

# Code

```java
class Solution {
    public int reverse(int x) {
        int reverse = 0;

        while (x != 0) {
            int digit = x % 10;

            if (reverse > Integer.MAX_VALUE / 10 ||
                (reverse == Integer.MAX_VALUE / 10 && digit > 7)) {
                return 0;
            }

            if (reverse < Integer.MIN_VALUE / 10 ||
                (reverse == Integer.MIN_VALUE / 10 && digit < -8)) {
                return 0;
            }

            reverse = reverse * 10 + digit;
            x = x / 10;
        }

        return reverse;
    }
}
```

---

# Understanding the Code

## 1. Initialize the Reversed Number

```java
int reverse = 0;
```

Stores the number after reversing its digits.

## 2. Extract the Last Digit

```java
int digit = x % 10;
```

For example:

```text
x = 1234
digit = 1234 % 10
digit = 4
```

For negative numbers, Java preserves the sign:

```text
x = -123
digit = -3
```

## 3. Check Positive Overflow

```java
if (reverse > Integer.MAX_VALUE / 10 ||
    (reverse == Integer.MAX_VALUE / 10 && digit > 7)) {
    return 0;
}
```

The maximum 32-bit integer is `2147483647`.

Before appending another digit, the code checks whether the reversed number would exceed this limit.

If `reverse` is already `214748364`, the next digit cannot be greater than `7`.

## 4. Check Negative Overflow

```java
if (reverse < Integer.MIN_VALUE / 10 ||
    (reverse == Integer.MIN_VALUE / 10 && digit < -8)) {
    return 0;
}
```

The minimum 32-bit integer is `-2147483648`.

If `reverse` is `-214748364`, the next digit cannot be smaller than `-8`.

## 5. Append the Extracted Digit

```java
reverse = reverse * 10 + digit;
```

For example:

```text
reverse = 43
digit = 2

reverse = 43 * 10 + 2
reverse = 432
```

## 6. Remove the Last Digit

```java
x = x / 10;
```

Integer division removes the last digit.

```text
x = 1234
x = 123
```

The loop continues until `x` becomes `0`.

---

# Detailed Code Flow

Consider:

```text
x = 1234
```

Initially:

```text
reverse = 0
x = 1234
```

### Iteration 1

```text
digit = 1234 % 10 = 4
reverse = 0 * 10 + 4 = 4
x = 123
```

### Iteration 2

```text
digit = 123 % 10 = 3
reverse = 4 * 10 + 3 = 43
x = 12
```

### Iteration 3

```text
digit = 12 % 10 = 2
reverse = 43 * 10 + 2 = 432
x = 1
```

### Iteration 4

```text
digit = 1 % 10 = 1
reverse = 432 * 10 + 1 = 4321
x = 0
```

**Final output: `4321`**

---

# Dry Run

For `x = 1234`:

| Iteration | `x` before | `digit` | `reverse` after | `x` after |
|---:|---:|---:|---:|---:|
| 1 | 1234 | 4 | 4 | 123 |
| 2 | 123 | 3 | 43 | 12 |
| 3 | 12 | 2 | 432 | 1 |
| 4 | 1 | 1 | 4321 | 0 |

---

# Understanding Negative Numbers

Consider `x = -123`:

| Iteration | `x` | `digit` | `reverse` |
|---:|---:|---:|---:|
| 1 | -123 | -3 | -3 |
| 2 | -12 | -2 | -32 |
| 3 | -1 | -1 | -321 |

Final output: `-321`

The negative sign is handled automatically by Java's modulo and integer division operations.

---

# Understanding Integer Overflow

Java's `int` data type supports values only within:

```text
Minimum = -2147483648
Maximum =  2147483647
```

Consider:

```text
x = 1534236469
Reversed number = 9646324351
```

This exceeds the maximum integer value.

Therefore, the solution checks the boundaries before performing multiplication and addition.

| Limit | Maximum allowed last digit |
|---|---:|
| Positive: `2147483647` | `7` |
| Negative: `-2147483648` | `-8` |

If the next digit crosses either boundary, the method returns `0`.

---

# Why This Solution Works

The algorithm extracts digits from right to left and appends them to the reversed number.

At every iteration:

1. `% 10` extracts the last digit.
2. Overflow conditions check whether the next operation is safe.
3. `reverse * 10 + digit` appends the extracted digit.
4. `/ 10` removes the processed digit.

Because overflow checks happen before multiplication and addition, the algorithm avoids exceeding the 32-bit integer range.

---

# LeetCode Submission Result

<badge color="success">Accepted</badge>

The following is the **original screenshot of the accepted LeetCode submission**, showing the runtime, memory usage, and percentile rankings.

<img width="1907" height="897" alt="Screenshot 2026-12-02 224338" src="https://github.com/user-attachments/assets/a14aa4a8-51b1-4872-915d-edf0dc76905f" />


### Submission Performance

| Metric | Result |
|---|---:|
| Submission Status | Accepted |
| Runtime | **1 ms** |
| Runtime Percentile | **Beats 100.00%** |
| Memory Usage | **42.36 MB** |
| Memory Percentile | **Beats 34.62%** |

*Note: LeetCode runtime and memory percentiles may vary between submissions.*

---

# Approach Evaluation

**Approach Type:** Mathematical Digit Manipulation

Your solution is correct and efficient.

- Handles positive and negative integers.
- Does not convert the integer into a String.
- Uses constant auxiliary space.
- Checks overflow before performing arithmetic.
- Handles values at the 32-bit integer boundaries correctly.

---

# Time Complexity

Each iteration removes one digit from `x`.

For an integer containing `D` digits, the loop executes `D` times.

**Time Complexity: O(log₁₀ |x|)**

# Space Complexity

Only two integer variables are used: `reverse` and `digit`.

**Space Complexity: O(1)**

---

# Key Takeaways

- `% 10` extracts the last digit.
- `/ 10` removes the last digit.
- `reverse * 10 + digit` constructs the reversed number.
- Negative digits are handled automatically.
- Overflow must be checked before multiplication and addition.
- The positive boundary digit is `7`.
- The negative boundary digit is `-8`.
- If overflow is detected, return `0`.
- Time Complexity: **O(log₁₀ |x|)**
- Space Complexity: **O(1)**

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Reverse Integer](https://leetcode.com/problems/reverse-integer/)
