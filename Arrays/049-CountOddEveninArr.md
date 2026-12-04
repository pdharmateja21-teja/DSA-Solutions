# Count Odd and Even

## Problem Statement

Given an array `arr[]` of positive integers, count the number of odd and even elements in the array.

Return an integer array containing two elements:

- First element: Count of odd numbers.
- Second element: Count of even numbers.

**Example 1:**

```text
Input: arr[] = [1, 2, 3, 4, 5]
Output: [3, 2]
```

Explanation:

- Odd elements: `1, 3, 5` → Count = 3
- Even elements: `2, 4` → Count = 2

**Example 2:**

```text
Input: arr[] = [1, 1]
Output: [2, 0]
```

Explanation:

- Odd elements: `1, 1` → Count = 2
- Even elements: None → Count = 0

---

# Approach

This solution uses **array traversal and conditional counting**.

The main idea is to traverse the entire array and maintain two separate counters:

- `odd` stores the count of odd elements.
- `even` stores the count of even elements.

For every element, check whether it is divisible by `2` using the modulo operator `%`.

- If `arr[i] % 2 == 0`, increment `even`.
- Otherwise, increment `odd`.

After traversing the array, store both counts in a result array and return it.

---

# Code

```java
class Solution {
    public int[] countOddEven(int[] arr) {
        int even = 0;
        int odd = 0;

        for (int i = 0; i < arr.length; i++) {
            if (arr[i] % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        int[] res = new int[2];
        res[0] = odd;
        res[1] = even;

        return res;
    }
}
```

---

# Understanding the Code

## 1. Initialize the Counters

```java
int even = 0;
int odd = 0;
```

Two variables are initialized to count even and odd elements separately.

Initially, both counts are zero because no elements have been processed.

## 2. Traverse the Array

```java
for (int i = 0; i < arr.length; i++)
```

The loop visits every element of the array, starting from index `0` and continuing until the last index.

## 3. Check Whether the Element Is Even or Odd

```java
if (arr[i] % 2 == 0) {
    even++;
} else {
    odd++;
}
```

The modulo operator `%` gives the remainder after division.

- If the remainder is `0`, the number is even.
- Otherwise, the number is odd.

For example:

```text
4 % 2 = 0  → Even
5 % 2 = 1  → Odd
```

The corresponding counter is incremented using `++`.

## 4. Create the Result Array

```java
int[] res = new int[2];
```

An integer array of size `2` is created to store both counts.

## 5. Store the Counts

```java
res[0] = odd;
res[1] = even;
```

The order is important:

| Index | Stored Value |
|---|---|
| `res[0]` | Odd count |
| `res[1]` | Even count |

## 6. Return the Result

```java
return res;
```

The result array containing the odd and even counts is returned.

---

# Detailed Code Flow

Consider:

```text
arr[] = [1, 2, 3, 4, 5]
```

Initially:

```text
odd = 0
even = 0
```

### Iteration 1

```text
i = 0
arr[0] = 1

1 % 2 != 0

odd = odd + 1
odd = 1
```

### Iteration 2

```text
i = 1
arr[1] = 2

2 % 2 == 0

even = even + 1
even = 1
```

### Iteration 3

```text
i = 2
arr[2] = 3

3 % 2 != 0

odd = odd + 1
odd = 2
```

### Iteration 4

```text
i = 3
arr[3] = 4

4 % 2 == 0

even = even + 1
even = 2
```

### Iteration 5

```text
i = 4
arr[4] = 5

5 % 2 != 0

odd = odd + 1
odd = 3
```

After completing the loop:

```text
odd = 3
even = 2
```

The result array is created:

```text
res[0] = 3
res[1] = 2
```

**Final Output:**

```text
[3, 2]
```

---

# Dry Run

For:

```text
arr[] = [1, 2, 3, 4, 5]
```

| Iteration | Index `i` | `arr[i]` | Type | Odd Count | Even Count |
|---:|---:|---:|---|---:|---:|
| Initial | — | — | — | 0 | 0 |
| 1 | 0 | 1 | Odd | 1 | 0 |
| 2 | 1 | 2 | Even | 1 | 1 |
| 3 | 2 | 3 | Odd | 2 | 1 |
| 4 | 3 | 4 | Even | 2 | 2 |
| 5 | 4 | 5 | Odd | 3 | 2 |

Final result:

```text
res[0] = 3
res[1] = 2
```

Output:

```text
[3, 2]
```

---

# Why This Solution Works

The algorithm visits every element exactly once.

For each element, the modulo operation determines whether it is even or odd. The corresponding counter is incremented, ensuring that every element is counted in exactly one category.

Finally, both counts are stored in the required order:

- `res[0]` contains the odd count.
- `res[1]` contains the even count.

Therefore, the solution correctly returns the number of odd and even elements.

---

# Approach Evaluation

**Approach Type:** Array Traversal + Conditional Counting

Your solution is correct and efficient.

- Traverses the array only once.
- Uses separate counters for odd and even elements.
- Uses the modulo operator for classification.
- Returns the result in the exact order required by the problem.
- Does not require additional data structures apart from the required result array.

---

# Time Complexity

The loop traverses all `N` elements exactly once.

Each iteration performs a constant-time modulo operation and counter update.

**Time Complexity: O(N)**

# Space Complexity

Two counter variables are used, along with a fixed-size result array of length `2`.

**Space Complexity: O(1)**

---

# Key Takeaways

- Use `% 2 == 0` to identify even numbers.
- Numbers with a non-zero remainder when divided by `2` are odd.
- Maintain separate counters for different categories.
- Use `odd++` and `even++` to update the counts.
- Store the odd count at index `0`.
- Store the even count at index `1`.
- Time Complexity: **O(N)**
- Space Complexity: **O(1)**

---

# Problem Screenshot

The following is the **original GeeksforGeeks screenshot**, showing the problem statement, examples, constraints, and your Java implementation.

![GeeksforGeeks Count Odd and Even problem and Java solution](<img width="1910" height="826" alt="image" src="https://github.com/user-attachments/assets/1d8f6b8f-3adc-4582-8dd6-5c51668aaf98" />
)

---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Count Odd and Even](https://www.geeksforgeeks.org/problems/count-odd-even/1)
