# Check Sorted Array

## Problem Statement

Given an array `arr[]`, check whether it is sorted in **non-decreasing order**.

Return `true` if the array is sorted; otherwise, return `false`.

Non-decreasing order means that every element must be less than or equal to the next element.

**Example 1:**

```text
Input: arr[] = [10, 20, 30, 40, 50]
Output: true
```

Explanation:

Every element is smaller than or equal to the next element. Therefore, the array is sorted.

**Example 2:**

```text
Input: arr[] = [90, 80, 100, 70, 40, 30]
Output: false
```

Explanation:

The array is not sorted because `90 > 80`. Therefore, the function returns `false`.

**Example 3:**

```text
Input: arr[] = [1, 2, 2, 3, 4]
Output: true
```

Explanation:

Equal adjacent elements are allowed because the array must be in non-decreasing order.

---

# Approach

This solution uses **array traversal and adjacent element comparison**.

The main idea is to traverse the array and compare every element with the element immediately following it.

For each index:

- If `arr[i] > arr[i+1]`, the current element is greater than the next element, which means the array is not sorted. Return `false` immediately.
- Otherwise, continue checking the remaining elements.

If the loop completes without finding any element that violates the sorted order, return `true`.

---

# Code

```java
class Solution {
    public boolean isSorted(int[] arr) {
        for (int i = 0; i < arr.length - 1; i++) {
            if (arr[i] > arr[i + 1]) {
                return false;
            }
        }
        return true;
    }
}
```

---

# Understanding the Code

## 1. Traverse the Array

```java
for (int i = 0; i < arr.length - 1; i++)
```

The loop starts from index `0` and continues until the second-last index.

Why `arr.length - 1`?

Because we compare:

```java
arr[i] and arr[i + 1]
```

If we iterate to the last index, `arr[i + 1]` would go outside the array boundaries.

For an array of length `5`, the loop checks:

```text
i = 0
i = 1
i = 2
i = 3
```

The last comparison is between indices `3` and `4`.

## 2. Compare Adjacent Elements

```java
if (arr[i] > arr[i + 1])
```

This condition checks whether the current element is greater than the next element.

For example:

```text
arr[] = [10, 20, 15, 40]
```

At index `1`:

```text
arr[1] = 20
arr[2] = 15

20 > 15
```

The condition becomes true because `20` is greater than `15`.

This means the array is not sorted.

**Important:** We use `>` instead of `>=` because equal adjacent elements are allowed in non-decreasing order.

## 3. Return False Immediately

```java
return false;
```

As soon as an adjacent pair violates the sorted order, there is no need to check the remaining elements.

The function immediately returns `false`.

This is called **early termination**.

## 4. Return True

```java
return true;
```

If the loop completes without finding any violation, all adjacent elements are in non-decreasing order.

Therefore, the array is sorted, and the function returns `true`.

---

# Detailed Code Flow

Consider:

```text
arr[] = [10, 20, 30, 40, 50]
```

The loop starts with `i = 0`.

### Iteration 1

```text
i = 0

arr[0] = 10
arr[1] = 20

10 > 20 → false
```

The condition is false, so continue.

### Iteration 2

```text
i = 1

arr[1] = 20
arr[2] = 30

20 > 30 → false
```

Continue to the next iteration.

### Iteration 3

```text
i = 2

arr[2] = 30
arr[3] = 40

30 > 40 → false
```

Continue.

### Iteration 4

```text
i = 3

arr[3] = 40
arr[4] = 50

40 > 50 → false
```

The loop finishes because the next index would be `4`, which does not satisfy `i < arr.length - 1`.

No violation was found.

Final result:

```text
true
```

---

# Dry Run

For:

```text
arr[] = [10, 20, 30, 40, 50]
```

| Iteration | Index `i` | `arr[i]` | `arr[i+1]` | Comparison | Result |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 10 | 20 | 10 > 20 | false |
| 2 | 1 | 20 | 30 | 20 > 30 | false |
| 3 | 2 | 30 | 40 | 30 > 40 | false |
| 4 | 3 | 40 | 50 | 40 > 50 | false |

No adjacent pair violates the sorted order.

**Final Output: `true`**

## Dry Run for an Unsorted Array

Consider:

```text
arr[] = [90, 80, 100, 70, 40, 30]
```

| Iteration | Index `i` | `arr[i]` | `arr[i+1]` | Comparison |
|---:|---:|---:|---:|---|
| 1 | 0 | 90 | 80 | 90 > 80 → true |

As soon as the first comparison becomes true:

```java
return false;
```

The function terminates without checking the remaining elements.

**Final Output: `false`**

---

# Understanding Non-Decreasing Order

Non-decreasing order means:

```text
arr[i] <= arr[i+1]
```

Every element must be smaller than or equal to the next element.

Examples:

| Array | Result | Reason |
|---|---|---|
| `[1, 2, 3, 4]` | true | Strictly increasing |
| `[1, 2, 2, 3]` | true | Equal elements are allowed |
| `[5, 5, 5, 5]` | true | All elements are equal |
| `[1, 3, 2, 4]` | false | 3 is greater than 2 |
| `[9, 7, 5, 3]` | false | Elements are decreasing |

The important condition is:

```java
arr[i] > arr[i + 1]
```

If this condition is true even once, the array is not sorted in non-decreasing order.

---

# Why This Solution Works

For an array to be sorted in non-decreasing order, every element must be less than or equal to its next element.

Your algorithm checks every adjacent pair exactly once.

If any pair violates this condition, the algorithm immediately returns `false`.

If all pairs satisfy the condition, the array is sorted, so it returns `true`.

Therefore, checking all adjacent pairs is sufficient to determine whether the array is sorted.

---

# Approach Evaluation

**Approach Type:** Array Traversal + Adjacent Element Comparison

Your solution is correct and efficient.

- Uses a single traversal of the array.
- Compares only adjacent elements.
- Detects an unsorted pair immediately.
- Uses early termination to avoid unnecessary comparisons.
- Does not modify the original array.
- Handles equal adjacent elements correctly.

An additional observation: An empty array or an array containing only one element also returns `true`, because there are no adjacent pairs that violate the sorted condition.

---

# Time Complexity

In the worst case, the loop checks all `N - 1` adjacent pairs.

If an unsorted pair is found early, the function terminates sooner.

**Time Complexity: O(N)**

# Space Complexity

The algorithm uses only the loop variable `i` and does not require any additional data structure.

**Space Complexity: O(1)**

---

# Key Takeaways

- Compare every element with its next element.
- Use `arr[i] > arr[i+1]` to detect a violation.
- Return `false` immediately when an unsorted pair is found.
- Equal adjacent elements are allowed in non-decreasing order.
- If no violation is found, return `true`.
- Time Complexity: **O(N)**
- Space Complexity: **O(1)**

---

# Problem Screenshot

The following is the **exact original GeeksforGeeks screenshot** showing the problem statement, examples, constraints, and your Java implementation.

<img width="1836" height="768" alt="image" src="https://github.com/user-attachments/assets/781e7f85-afbb-42c0-9eed-f22e3ddb3097" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Check Sorted Array](https://www.geeksforgeeks.org/problems/check-if-an-array-is-sorted0701/1)
