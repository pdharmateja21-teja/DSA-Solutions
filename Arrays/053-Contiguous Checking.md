# Check for All Contiguous

## Problem Statement

Given an array `arr[]`, determine whether all its unique elements are contiguous integers.

Duplicates are allowed. The distinct elements must contain every integer between the minimum and maximum values.

**Example 1:**

```text
Input:  arr[] = [5, 2, 3, 6, 4, 4, 6, 6]
Output: Yes
```

Explanation:

The unique elements are `[2, 3, 4, 5, 6]`. All integers between the minimum and maximum are present.

**Example 2:**

```text
Input:  arr[] = [10, 14, 10, 12, 12, 13, 15]
Output: No
```

Explanation:

The unique elements are `[10, 12, 13, 14, 15]`. The integer `11` is missing, so the elements are not contiguous.

---

# Approach

This solution uses a **TreeSet** to store the unique elements of the array in sorted order.

A TreeSet automatically:
- Removes duplicate elements.
- Maintains elements in ascending order.
- Provides access to the smallest and largest elements.

The approach consists of three steps:

1. Insert every array element into a TreeSet.
2. Find the minimum and maximum elements using `first()` and `last()`.
3. Compare the number of integers in the minimum-to-maximum range with the number of unique elements.

The main condition is:

```java
(max - min + 1) == set.size()
```

If both values are equal, all integers in the range are present.

---

# Code

```java
class Solution {
    boolean areElementsContiguous(int arr[]) {
        TreeSet<Integer> set = new TreeSet<>();

        for (int num : arr) {
            set.add(num);
        }

        int min = set.first();
        int max = set.last();

        return (max - min + 1) == set.size();
    }
}
```

---

# Understanding the Code

## 1. Create a TreeSet

```java
TreeSet<Integer> set = new TreeSet<>();
```

A TreeSet stores unique elements in sorted ascending order.

For example:

```text
Input: [5, 2, 3, 6, 4, 4, 6, 6]

TreeSet: [2, 3, 4, 5, 6]
```

Duplicate elements are automatically removed.

## 2. Insert Array Elements

```java
for (int num : arr) {
    set.add(num);
}
```

The enhanced for loop traverses the complete array and inserts each element into the TreeSet.

If an element already exists, it is not inserted again.

| Element | TreeSet After Insertion |
|---:|---|
| 5 | `[5]` |
| 2 | `[2, 5]` |
| 3 | `[2, 3, 5]` |
| 6 | `[2, 3, 5, 6]` |
| 4 | `[2, 3, 4, 5, 6]` |
| 4 | `[2, 3, 4, 5, 6]` |
| 6 | `[2, 3, 4, 5, 6]` |
| 6 | `[2, 3, 4, 5, 6]` |

Final TreeSet:

```text
[2, 3, 4, 5, 6]
```

## 3. Find the Minimum Element

```java
int min = set.first();
```

The `first()` method returns the smallest element.

```text
set = [2, 3, 4, 5, 6]

min = 2
```

## 4. Find the Maximum Element

```java
int max = set.last();
```

The `last()` method returns the largest element.

```text
set = [2, 3, 4, 5, 6]

max = 6
```

## 5. Check Contiguous Integers

```java
return (max - min + 1) == set.size();
```

This is the main condition of the solution.

The expression:

```java
max - min + 1
```

calculates the total number of integers between the minimum and maximum values, including both endpoints.

For example:

```text
min = 2
max = 6

Expected number of integers = 6 - 2 + 1
                            = 5
```

Now calculate the number of unique elements:

```text
set = [2, 3, 4, 5, 6]

set.size() = 5
```

Compare:

```text
5 == 5

true
```

Since both values are equal, every integer in the range is present.

---

# Detailed Code Flow

Consider the input:

```text
arr[] = [5, 2, 3, 6, 4, 4, 6, 6]
```

### Step 1: Build the TreeSet

Initially:

```text
set = []
```

Insert each array element:

| Iteration | Current Element | TreeSet |
|---:|---:|---|
| 1 | 5 | `[5]` |
| 2 | 2 | `[2, 5]` |
| 3 | 3 | `[2, 3, 5]` |
| 4 | 6 | `[2, 3, 5, 6]` |
| 5 | 4 | `[2, 3, 4, 5, 6]` |
| 6 | 4 | `[2, 3, 4, 5, 6]` |
| 7 | 6 | `[2, 3, 4, 5, 6]` |
| 8 | 6 | `[2, 3, 4, 5, 6]` |

Final TreeSet:

```text
[2, 3, 4, 5, 6]
```

### Step 2: Find Minimum and Maximum

```java
int min = set.first();
int max = set.last();
```

Values:

```text
min = 2
max = 6
```

### Step 3: Calculate the Expected Range Size

```text
max - min + 1

6 - 2 + 1 = 5
```

### Step 4: Calculate the Number of Unique Elements

```text
set.size() = 5
```

### Step 5: Compare Both Values

```text
5 == 5
```

Result:

```text
true
```

**Final Output: Yes**

---

# Understanding the Main Logic

The important condition is:

```java
(max - min + 1) == set.size()
```

Suppose:

```text
min = 2
max = 6
```

The complete contiguous sequence should be:

```text
2, 3, 4, 5, 6
```

The expected number of integers is:

```text
6 - 2 + 1 = 5
```

If the TreeSet contains exactly five unique elements, no integer is missing from that range.

Consider another example:

```text
TreeSet = [2, 3, 4, 6]

min = 2
max = 6

Expected range size = 6 - 2 + 1 = 5
Actual set size = 4

5 == 4 → false
```

The integer `5` is missing, so the elements are not contiguous.

---

# Why This Solution Works

The TreeSet removes duplicates and maintains all unique elements in sorted order.

The minimum and maximum values define the complete integer range that must be present.

The expression `max - min + 1` calculates the number of integers required to fill that range.

Since the TreeSet contains only unique elements:

- If its size equals the expected range size, no integer is missing.
- If its size is smaller, at least one integer is missing.

Therefore, the condition correctly determines whether all unique array elements are contiguous.

---

# Approach Evaluation

**Approach Type:** TreeSet + Sorting + Range Validation

Your solution is correct for non-empty arrays.

- TreeSet automatically removes duplicates.
- Elements remain sorted without manually sorting the array.
- `first()` retrieves the minimum element.
- `last()` retrieves the maximum element.
- The range-size comparison checks whether any integer is missing.
- Duplicate elements do not affect the result.

**Note:** This implementation assumes a non-empty array because `first()` and `last()` throw an exception when the TreeSet is empty.

---

# Time Complexity

Let `N` be the number of array elements and `K` be the number of distinct elements.

**TreeSet insertion:**

Each insertion takes `O(log K)` time. For all `N` elements:

`O(N log K)`

**Finding minimum and maximum:**

`first()` and `last()` take `O(log K)` in the general TreeSet operation analysis.

**Checking the condition:**

The size comparison takes `O(1)`.

Since `K ≤ N`:

**Time Complexity: O(N log N)**

# Space Complexity

The TreeSet stores only distinct elements.

In the worst case, all array elements are different, so it stores `N` elements.

**Space Complexity: O(N)**

---

# Key Takeaways

- TreeSet stores unique elements in sorted order.
- Duplicate elements are automatically removed.
- `first()` returns the smallest element.
- `last()` returns the largest element.
- `max - min + 1` calculates the expected number of integers in the range.
- Comparing the expected range size with `set.size()` identifies missing integers.
- The approach handles negative numbers and duplicates.
- Time Complexity: **O(N log N)**
- Space Complexity: **O(N)**

---

# Problem Screenshot

The exact GeeksforGeeks screenshot showing the **Check for All Contiguous** problem, its examples, and your Java implementation using `TreeSet`:

<img width="1661" height="627" alt="image" src="https://github.com/user-attachments/assets/4585b9ce-4cff-41df-a0dc-6e2689169fd1" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Check if Array Contains Contiguous Integers with Duplicates Allowed](https://www.geeksforgeeks.org/problems/check-if-array-contains-contiguous-integers-with-duplicates-allowed2046/1)
