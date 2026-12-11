# Add Digits

## Problem Screenshot

<img width="1891" height="840" alt="Screenshot 2026-12-11 173101" src="https://github.com/user-attachments/assets/1998e104-758d-426f-b488-432179ee15b2" />


---

## Problem Statement

Given an integer `num`, repeatedly add all its digits until the result contains only one digit.

Return the final single-digit number.

### Examples

**Example 1**

- Input: `num = 38`
- Output: `2`

Explanation:

```text
38 → 3 + 8 = 11
11 → 1 + 1 = 2
```

Since `2` contains only one digit, return `2`.

**Example 2**

- Input: `num = 0`
- Output: `0`

---

# Approach – Repeated Digit Sum

The idea is to repeatedly calculate the sum of all digits until the number becomes a single-digit number.

1. Use an outer `while` loop to check whether the number has more than one digit.
2. Initialize `sum = 0` to calculate the digit sum.
3. Use an inner `while` loop to extract each digit using `% 10`.
4. Add the extracted digit to `sum`.
5. Remove the last digit using `/ 10`.
6. Once all digits are processed, assign `sum` back to `num`.
7. Repeat until `num` becomes smaller than `10`.

---

# Code

```java
class Solution {
    public int addDigits(int num) {
        while(num >= 10){
            int sum = 0;

            while(num > 0){
                sum = sum + num % 10;
                num = num / 10;
            }

            num = sum;
        }

        return num;
    }
}
```

---

# Understanding the Code

### 1. Outer While Loop

`while(num >= 10)`

Checks whether the number contains more than one digit.

- If `num` is greater than or equal to `10`, calculate its digit sum.
- If `num` is smaller than `10`, stop the process.

### 2. Initialize Sum

`int sum = 0;`

Creates a variable to store the sum of the digits in the current number.

It is initialized again in every outer loop iteration because each round calculates a new digit sum.

### 3. Extract the Last Digit

`num % 10`

Returns the last digit of the number.

For example:

`38 % 10 = 8`

### 4. Add the Digit

`sum = sum + num % 10;`

Adds the extracted digit to the current sum.

### 5. Remove the Last Digit

`num = num / 10;`

Removes the last digit through integer division.

For example:

`38 / 10 = 3`

### 6. Update the Number

`num = sum;`

After all digits have been processed, the calculated sum becomes the new number.

The outer loop then checks whether another digit-summing operation is required.

### 7. Return the Result

`return num;`

Returns the final single-digit number.

---

# Code Flow – Step-by-Step Execution

Consider:

**Input:** `num = 38`

### First Outer Loop Iteration

Initially, `num = 38`.

| Operation | Calculation | Result |
|---|---|---:|
| Extract digit | `38 % 10` | 8 |
| Update sum | `0 + 8` | 8 |
| Remove digit | `38 / 10` | 3 |
| Extract digit | `3 % 10` | 3 |
| Update sum | `8 + 3` | 11 |
| Remove digit | `3 / 10` | 0 |

The inner loop ends because `num` becomes `0`.

Now:

`num = sum = 11`

### Second Outer Loop Iteration

Since `11 >= 10`, another iteration begins.

| Operation | Calculation | Result |
|---|---|---:|
| Extract digit | `11 % 10` | 1 |
| Update sum | `0 + 1` | 1 |
| Remove digit | `11 / 10` | 1 |
| Extract digit | `1 % 10` | 1 |
| Update sum | `1 + 1` | 2 |
| Remove digit | `1 / 10` | 0 |

The inner loop ends.

Now:

`num = sum = 2`

### Final Condition

`while(num >= 10)` becomes false because `2` is smaller than `10`.

Therefore:

**Output: `2`**

---

# Dry Run

**Input:** `num = 38`

| Outer Iteration | Starting Number | Digit Sum | Updated Number |
|---|---:|---|---:|
| 1 | 38 | 3 + 8 = 11 | 11 |
| 2 | 11 | 1 + 1 = 2 | 2 |

Final result: **2**

---

# Why This Solution Works

- Every digit is extracted using the modulo operator.
- Integer division removes the processed digit.
- All digits are added together to calculate the digit sum.
- The process repeats until only one digit remains.
- Therefore, the returned value is the required single-digit sum.

---

# Complexity Analysis

Let `D` be the number of digits in the original number.

### Time Complexity: O(log N)

The number of digits in `N` is proportional to `log N`.

The first iteration processes all digits, and subsequent iterations process progressively smaller numbers. Therefore, the overall time complexity is O(log N).

### Space Complexity: O(1)

Only the variables `num` and `sum` are used. No additional data structures are required.

---

# Key Takeaways

- `% 10` extracts the last digit.
- `/ 10` removes the last digit.
- A nested loop handles repeated digit-sum calculations.
- The outer loop stops when the number becomes a single digit.
- This is an iterative simulation approach.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Add Digits](https://leetcode.com/problems/add-digits/)
