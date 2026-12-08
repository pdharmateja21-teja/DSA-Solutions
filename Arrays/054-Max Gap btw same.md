# Max Gap Between Two Same

## Problem Statement

Given a string `s` consisting of lowercase English letters, find the maximum number of characters between any two identical characters.

If no character repeats, return `-1`.

**Example 1:**

```text
Input:  s = "socks"
Output: 3
```

Explanation:

The character `'s'` appears at index `0` and index `4`.

The characters between these two occurrences are `'o'`, `'c'`, and `'k'`.

Therefore, the maximum gap is `3`.

**Example 2:**

```text
Input:  s = "for"
Output: -1
```

Explanation:

No character repeats in the given string, so the output is `-1`.

---

# Approach

This solution uses a **Frequency Index Array + Single Traversal** approach.

Since the input contains only lowercase English letters, we can use an integer array of size `26` to store the first occurrence index of each character.

The approach consists of the following steps:

1. Create an integer array of size `26` to store the first occurrence of each character.
2. Initialize every position with `-1`, indicating that the character has not appeared yet.
3. Initialize `max = -1` to handle strings without repeating characters.
4. Traverse the string from left to right.
5. Convert each character into an array index using `s.charAt(i) - 'a'`.
6. If the character has appeared before, calculate the gap between its current position and its first occurrence.
7. Update the maximum gap using `Math.max()`.
8. If it is the first occurrence, store its index.
9. Return the maximum gap.

The important observation is that **we only need to store the first occurrence of each character**. Every later occurrence is compared with that first position to calculate the gap.

---

# Code

```java
class Solution {
    public int maxCharGap(String s) {
        int[] first = new int[26];
        int max = -1;
        Arrays.fill(first, -1);

        for (int i = 0; i < s.length(); i++) {
            int index = s.charAt(i) - 'a';

            if (first[index] != -1) {
                int gap = i - first[index] - 1;
                max = Math.max(gap, max);
            }
            else {
                first[index] = i;
            }
        }

        return max;
    }
}
```

---

# Understanding the Code

## 1. Create the First Occurrence Array

```java
int[] first = new int[26];
```

We create an integer array of size `26` because there are 26 lowercase English letters.

Each array position represents one character:

| Array Index | Character |
|---:|:---:|
| 0 | a |
| 1 | b |
| 2 | c |
| 3 | d |
| ... | ... |
| 25 | z |

This array stores the index where each character appears for the first time.

## 2. Initialize the Maximum Gap

```java
int max = -1;
```

We initialize `max` with `-1`.

This handles the situation where no character repeats.

If no repeated character is found, the value of `max` remains `-1`, which is exactly the required output.

## 3. Initialize All Positions with -1

```java
Arrays.fill(first, -1);
```

Initially, every position in the array contains `0`.

But valid string indexes start from `0`, so we need a different value to identify characters that have not appeared.

Therefore, we fill the entire array with `-1`.

```text
first = [-1, -1, -1, -1, ... , -1]
```

Here, `-1` means that the corresponding character has not appeared yet.

## 4. Traverse the String

```java
for (int i = 0; i < s.length(); i++)
```

We traverse the string from left to right using the index `i`.

At every iteration, we process one character.

## 5. Convert Character into an Array Index

```java
int index = s.charAt(i) - 'a';
```

This converts the current lowercase character into an index between `0` and `25`.

For example:

```text
'a' - 'a' = 0
'b' - 'a' = 1
'c' - 'a' = 2
's' - 'a' = 18
```

This allows us to access the corresponding position in the `first` array.

## 6. Check Whether the Character Has Appeared Before

```java
if (first[index] != -1)
```

If the value is not `-1`, it means the character has already appeared.

We can now calculate the number of characters between its first occurrence and the current occurrence.

```java
int gap = i - first[index] - 1;
```

The formula is:

**Gap = Current Index - First Occurrence Index - 1**

We subtract `1` because the question asks for the number of characters between the two identical characters, excluding the matching characters themselves.

For example:

```text
String: "socks"

s o c k s
0 1 2 3 4
```

The character `'s'` appears at indexes `0` and `4`.

```text
gap = 4 - 0 - 1
    = 3
```

## 7. Update the Maximum Gap

```java
max = Math.max(gap, max);
```

`Math.max()` compares the newly calculated gap with the maximum gap found so far.

It returns the larger value.

For example:

```text
Current max = 2
New gap = 4

max = Math.max(4, 2)

max = 4
```

This ensures that we always maintain the largest gap.

## 8. Store the First Occurrence

```java
else {
    first[index] = i;
}
```

If the character has not appeared before, its corresponding array position contains `-1`.

We store the current index as its first occurrence.

**Important:** We do not update this position when the character appears again.

We always preserve the earliest occurrence because it gives the largest possible gap with later occurrences.

## 9. Return the Maximum Gap

```java
return max;
```

After traversing the complete string, we return the maximum gap.

If no character repeats, `max` remains `-1`.

---

# Detailed Code Flow

Consider the input:

```text
s = "socks"
```

### Step 1: Initial State

```text
first = [-1, -1, -1, ... , -1]
max = -1
```

The string indexes are:

```text
s  o  c  k  s
0  1  2  3  4
```

### Step 2: Iteration-by-Iteration Execution

| Iteration | Character | Index | First Occurrence | Action | Max |
|---:|:---:|---:|---:|---|---:|
| 1 | s | 18 | -1 | Store index 0 | -1 |
| 2 | o | 14 | -1 | Store index 1 | -1 |
| 3 | c | 2 | -1 | Store index 2 | -1 |
| 4 | k | 10 | -1 | Store index 3 | -1 |
| 5 | s | 18 | 0 | Calculate gap = 4 - 0 - 1 = 3 | 3 |

### Step 3: Understand the Final Iteration

At index `4`, the current character is `'s'`.

We calculate:

```java
int index = s.charAt(4) - 'a';
```

Therefore:

```text
index = 18
first[18] = 0
```

Since `first[18] != -1`, the character has appeared before.

Now calculate:

```java
int gap = 4 - 0 - 1;
```

Result:

```text
gap = 3
```

Update the maximum:

```java
max = Math.max(3, -1);
```

Therefore:

```text
max = 3
```

### Final Output

```text
3
```

---

# Another Example: No Repeating Characters

Input:

```text
s = "for"
```

Initial values:

```text
max = -1
```

| Iteration | Character | Action |
|---:|:---:|---|
| 1 | f | Store first occurrence |
| 2 | o | Store first occurrence |
| 3 | r | Store first occurrence |

No character appears again.

Therefore, the `if` condition never becomes true.

The value of `max` remains `-1`.

**Output: -1**

---

# Understanding Why We Store Only the First Occurrence

Consider:

```text
s = "abcaad"
```

The character `'a'` appears at indexes:

```text
0, 3, 4
```

We store only its first occurrence:

```text
first['a'] = 0
```

When `'a'` appears at index `3`:

```text
gap = 3 - 0 - 1
    = 2
```

When `'a'` appears again at index `4`:

```text
gap = 4 - 0 - 1
    = 3
```

The maximum gap becomes `3`.

If we updated the first occurrence to index `3`, we would lose the larger gap between indexes `0` and `4`.

That is why we preserve the first occurrence throughout the traversal.

---

# Why This Solution Works

The first occurrence of a character is the earliest possible starting position for calculating a gap with any later occurrence of that character.

By keeping this position unchanged, every repeated occurrence is compared against the earliest index.

The algorithm calculates the number of characters between matching positions and updates the maximum whenever it finds a larger gap.

Since all 26 lowercase letters have dedicated positions in the array, checking and updating their first occurrences takes constant time per character.

Therefore, traversing the string once is sufficient to find the maximum gap.

---

# Approach Evaluation

**Approach Type:** Array + Character Indexing + Single Traversal

Your solution is efficient and correctly handles the given problem.

- Uses a fixed-size array of 26 elements.
- Stores only the first occurrence of each character.
- Uses `s.charAt(i) - 'a'` for direct character-to-index conversion.
- Uses `i - first[index] - 1` to calculate the gap accurately.
- Uses `Math.max()` to maintain the maximum gap.
- Returns `-1` when no character repeats.

No nested loops or additional data structures are required.

---

# Time Complexity

Let `N` be the length of the input string.

**1. Initializing the array:**

```java
Arrays.fill(first, -1);
```

The array contains exactly 26 elements, so this takes constant time.

**2. Traversing the string:**

The loop executes `N` times.

Each iteration performs constant-time operations:

- Character access.
- Index calculation.
- Array access.
- Gap calculation and maximum comparison.

Therefore, traversal takes `O(N)` time.

**Time Complexity: O(N)**

# Space Complexity

We use an integer array of size `26`.

Its size remains constant regardless of the input string length.

No additional data structure is used.

**Space Complexity: O(1)**

---

# Key Takeaways

- Use a fixed-size array when working with a limited character set.
- `s.charAt(i) - 'a'` converts lowercase characters into indexes from `0` to `25`.
- Initialize the first occurrence array with `-1`.
- Store only the first occurrence of each character.
- Calculate the gap using `currentIndex - firstIndex - 1`.
- Use `Math.max()` to maintain the maximum gap.
- A single traversal is sufficient.

**Final Complexity:**
- Time: `O(N)`
- Space: `O(1)`

---

# Problem Screenshot

The exact GeeksforGeeks screenshot showing the **Max Gap Between Two Same** problem, its examples, constraints, and your Java implementation:

<img width="1537" height="667" alt="image" src="https://github.com/user-attachments/assets/1e49c19a-3e32-4246-879b-ae9a4648a1f6" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Maximum Number of Characters Between Any Two Same Character](https://www.geeksforgeeks.org/problems/maximum-number-of-characters-between-any-two-same-character4552/1)
