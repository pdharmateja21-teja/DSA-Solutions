# Reverse Array

## Problem Statement

Given an array of integers `arr[]`, reverse the array **in place**.

Reversing an array means changing the order of its elements so that the first element becomes the last, the second becomes the second-last, and so on.

**Example 1:**

```text
Input:  arr = [1, 4, 3, 2, 6, 5]
Output: [5, 6, 2, 3, 4, 1]
```

Explanation:

The elements are rearranged in reverse order.

**Example 2:**

```text
Input:  arr = [4, 5, 2]
Output: [2, 5, 4]
```

**Example 3:**

```text
Input:  arr = [1]
Output: [1]
```

Explanation:

An array containing only one element remains unchanged when reversed.

---

# Approach

This solution uses the **Two Pointer Technique**.

The main idea is to use two pointers:

- `left` starts from the first index (`0`).
- `right` starts from the last index (`arr.length - 1`).

The algorithm swaps the elements at these two positions and moves both pointers towards the center.

After every swap:

- Increment `left` to move forward.
- Decrement `right` to move backward.

Continue this process while:

```java
left < right
```

When both pointers meet or cross each other, the entire array has been reversed.

The reversal happens directly inside the original array, without creating another array.

---

# Code

```java
class Solution {
    public void reverseArray(int arr[]) {
        int left = 0;
        int right = arr.length - 1;

        while (left < right) {
            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
            right--;
        }
    }
}
```

---

# Understanding the Code

## 1. Initialize Two Pointers

```java
int left = 0;
int right = arr.length - 1;
```

Two pointers are initialized to represent the beginning and end of the array.

For example:

```text
arr[] = [1, 2, 3, 4, 5]

Index:  0  1  2  3  4
        ↑           ↑
       left        right
```

Initially:

```text
left = 0
right = 4
```

## 2. Check the Loop Condition

```java
while (left < right)
```

The loop continues as long as the left pointer is before the right pointer.

Why?

Because we only need to swap elements until the pointers meet or cross.

Once they meet, the middle element (if there is one) is already in its correct position.

## 3. Store the Left Element

```java
int temp = arr[left];
```

Before swapping, store the left element in a temporary variable.

This prevents its value from being lost when the array positions are updated.

For example:

```text
arr[left] = 1

temp = 1
```

## 4. Swap the Elements

```java
arr[left] = arr[right];
arr[right] = temp;
```

The element at the right position is placed at the left position.

Then the original left element, stored in `temp`, is placed at the right position.

Example:

```text
Before swapping:

[1, 2, 3, 4, 5]

After swapping:

[5, 2, 3, 4, 1]
```

## 5. Move Both Pointers

```java
left++;
right--;
```

After swapping:

- `left++` moves the left pointer one position forward.
- `right--` moves the right pointer one position backward.

This prepares the algorithm to swap the next pair of elements.

## 6. Terminate the Loop

When:

```text
left >= right
```

The loop stops because all required swaps are complete.

The original array is now reversed.

---

# Detailed Code Flow

Consider:

```text
arr[] = [1, 4, 3, 2, 6, 5]
```

Initially:

```text
left = 0
right = 5
```

### Initial Array

```text
Index:  0  1  2  3  4  5
Array:  1  4  3  2  6  5
        ↑              ↑
       left           right
```

### Iteration 1

Current positions:

```text
left = 0
right = 5

arr[left] = 1
arr[right] = 5
```

Swap both elements:

```text
temp = arr[0]
temp = 1

arr[0] = arr[5]
arr[0] = 5

arr[5] = temp
arr[5] = 1
```

Array after swapping:

```text
[5, 4, 3, 2, 6, 1]
```

Move the pointers:

```text
left = 1
right = 4
```

### Iteration 2

Current positions:

```text
left = 1
right = 4

arr[left] = 4
arr[right] = 6
```

Swap both elements:

```text
temp = 4
arr[1] = 6
arr[4] = 4
```

Array after swapping:

```text
[5, 6, 3, 2, 4, 1]
```

Move the pointers:

```text
left = 2
right = 3
```

### Iteration 3

Current positions:

```text
left = 2
right = 3

arr[left] = 3
arr[right] = 2
```

Swap both elements:

```text
temp = 3
arr[2] = 2
arr[3] = 3
```

Array after swapping:

```text
[5, 6, 2, 3, 4, 1]
```

Move the pointers:

```text
left = 3
right = 2
```

### Loop Termination

Check the condition:

```text
left < right

3 < 2 → false
```

The loop terminates.

Final reversed array:

```text
[5, 6, 2, 3, 4, 1]
```

---

# Dry Run

For:

```text
arr[] = [1, 4, 3, 2, 6, 5]
```

| Iteration | Left Index | Right Index | Swapped Elements | Array After Swap |
|---:|---:|---:|---|---|
| Initial | 0 | 5 | — | `[1, 4, 3, 2, 6, 5]` |
| 1 | 0 | 5 | 1 ↔ 5 | `[5, 4, 3, 2, 6, 1]` |
| 2 | 1 | 4 | 4 ↔ 6 | `[5, 6, 3, 2, 4, 1]` |
| 3 | 2 | 3 | 3 ↔ 2 | `[5, 6, 2, 3, 4, 1]` |

After the third iteration:

```text
left = 3
right = 2
```

The loop condition becomes false.

**Final Output: `[5, 6, 2, 3, 4, 1]`**

---

# Understanding the Two Pointer Technique

The two-pointer technique is a common approach in array and string problems.

Instead of using another array, we use two indices to process elements from opposite ends.

For reversing an array:

```text
Initial:

[1, 2, 3, 4, 5]
 ↑           ↑
left        right

After first swap:

[5, 2, 3, 4, 1]
    ↑     ↑
   left  right

After second swap:

[5, 4, 3, 2, 1]
       ↑
    Middle
```

The pointers move towards each other until the entire array is reversed.

This technique is useful in problems involving:

- Reversing an array.
- Reversing a string.
- Checking palindromes.
- Swapping elements from opposite ends.
- Pair-based array operations.

---

# Why This Solution Works

Reversing an array requires placing each element at its corresponding opposite position.

The first element must move to the last position, the second element to the second-last position, and so on.

Your algorithm performs exactly these operations by swapping elements at the `left` and `right` pointers.

After each swap, both pointers move towards the center, ensuring that the next pair is processed.

When the pointers meet or cross, every required pair has been swapped.

Therefore, the original array is correctly reversed in place.

---

# Approach Evaluation

**Approach Type:** Two Pointers + In-Place Swapping

Your solution is correct and efficient.

- Uses two pointers to access opposite ends of the array.
- Swaps elements without creating another array.
- Processes only half of the array.
- Handles both odd-sized and even-sized arrays.
- Uses a temporary variable to perform safe swapping.
- Modifies the original array directly.

---

# Time Complexity

Each iteration performs one swap and moves both pointers towards the center.

For an array containing `N` elements, approximately `N / 2` swaps are required.

**Time Complexity: O(N)**

# Space Complexity

Only three variables are used:

- `left`
- `right`
- `temp`

No additional array or data structure is created.

**Space Complexity: O(1)**

---

# Key Takeaways

- Use two pointers to access the first and last elements.
- Swap the elements using a temporary variable.
- Move `left` forward and `right` backward.
- Continue while `left < right`.
- The array is reversed directly without using an additional array.
- Only half of the array needs to be processed.
- Time Complexity: **O(N)**
- Space Complexity: **O(1)**

---

# Problem Screenshot

The following is the **exact original GeeksforGeeks screenshot** showing the problem statement, examples, and your Java implementation using the two-pointer technique.

<img width="1841" height="830" alt="image" src="https://github.com/user-attachments/assets/59478de2-86ad-40fd-af4c-bd50fc28bb74" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Reverse Array](https://www.geeksforgeeks.org/problems/reverse-an-array/1)
