# Sum of Array

## Problem Statement

Given an integer array `arr[]`, return the sum of all elements present in the array.

**Example 1:**

```text
Input: arr[] = [1, 2, 3, 4]
Output: 10
```

Explanation:

```text
1 + 2 + 3 + 4 = 10
```

**Example 2:**

```text
Input: arr[] = [1, 3, 3]
Output: 7
```

Explanation:

```text
1 + 3 + 3 = 7
```

---

# Approach

This solution uses **array traversal**.

The main idea is to iterate through every element of the array and maintain a running sum.

Initially, `sum` is set to `0`. During each iteration, the current array element is added to `sum`.

After processing all elements, return the final sum.

---

# Code

```java
class Solution {
    public int arraySum(int arr[]) {
        int sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum = sum + arr[i];
        }

        return sum;
    }
}
```

---

# Understanding the Code

## 1. Initialize the Sum

```java
int sum = 0;
```

This variable stores the total sum of the array elements.

Initially, it is `0` because no elements have been added.

## 2. Traverse the Array

```java
for (int i = 0; i < arr.length; i++)
```

The loop starts from index `0` and continues until the last index of the array.

- `i = 0` represents the first element.
- `i++` moves to the next index.
- `i < arr.length` ensures every valid index is visited.

## 3. Add Each Element

```java
sum = sum + arr[i];
```

At every iteration, the current array element is added to the existing sum.

For example:

```text
sum = 0
arr[i] = 1

sum = 0 + 1
sum = 1
```

This process continues until all elements have been processed.

## 4. Return the Final Sum

```java
return sum;
```

Once the loop finishes, the variable `sum` contains the total of all array elements.

---

# Detailed Code Flow

Consider:

```text
arr[] = [1, 2, 3, 4]
```

Initially:

```text
sum = 0
```

### Iteration 1

```text
i = 0
arr[0] = 1

sum = 0 + 1
sum = 1
```

### Iteration 2

```text
i = 1
arr[1] = 2

sum = 1 + 2
sum = 3
```

### Iteration 3

```text
i = 2
arr[2] = 3

sum = 3 + 3
sum = 6
```

### Iteration 4

```text
i = 3
arr[3] = 4

sum = 6 + 4
sum = 10
```

The loop terminates because the next index is `4`, which is equal to `arr.length`.

Final result:

```text
10
```

---

# Dry Run

For:

```text
arr[] = [1, 2, 3, 4]
```

| Iteration | `i` | `arr[i]` | Previous Sum | Updated Sum |
|---:|---:|---:|---:|---:|
| Initial | — | — | — | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 2 | 1 | 2 | 1 | 3 |
| 3 | 2 | 3 | 3 | 6 |
| 4 | 3 | 4 | 6 | 10 |

**Final Output: `10`**

---

# Why This Solution Works

The loop visits every element of the array exactly once.

Each element is added to the running sum, so no element is skipped or processed more than once.

After the loop completes, `sum` contains the total of all array elements.

Therefore, the solution correctly returns the sum of the given array.

---

# Approach Evaluation

**Approach Type:** Array Traversal

Your solution is correct and straightforward.

- Visits every array element exactly once.
- Uses a single variable to maintain the running sum.
- Does not require an additional array or data structure.
- Handles empty arrays by returning `0`.

---

# Time Complexity

The loop traverses all `N` elements of the array.

**Time Complexity: O(N)**

# Space Complexity

Only one additional variable, `sum`, is used.

**Space Complexity: O(1)**

---

# Key Takeaways

- Array traversal allows us to process every element sequentially.
- Initialize the running sum to `0`.
- Use `arr[i]` to access the current element.
- Add each element to the running sum.
- Return the sum after completing the traversal.
- Time Complexity: **O(N)**
- Space Complexity: **O(1)**

---

# Problem Screenshot

The following is the **original GeeksforGeeks screenshot** showing the problem statement, examples, constraints, and your Java implementation.

<img width="1917" height="808" alt="image" src="https://github.com/user-attachments/assets/07f23770-ae70-4bef-9d42-8e589cdcc2c6" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Sum of Array](https://www.geeksforgeeks.org/problems/sum-all-array-elements/)
