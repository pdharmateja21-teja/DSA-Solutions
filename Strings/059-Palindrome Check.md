# Palindrome Check

## Problem Statement

Given a string `s`, return `true` if the string is a palindrome; otherwise, return `false`.

A palindrome is a string that reads the same forward and backward.

### Example 1

**Input:** `s = "hannah"`

**Output:** `true`

**Explanation:** The string reads `"hannah"` in both forward and backward directions.

### Example 2

**Input:** `s = "aabbaa"`

**Output:** `false`

**Explanation:** The string does not read the same forward and backward.

---

## Problem Screenshot

<img width="1873" height="770" alt="image" src="https://github.com/user-attachments/assets/9c263cf8-d43f-4ed8-96ef-8df0b6b1f4be" />


---

# Approach: Two Pointers

We use two pointers to compare characters from opposite ends of the string.

- `left` starts at the first index (`0`).
- `right` starts at the last index (`s.length() - 1`).
- Compare the characters at both positions.
- If they are different, immediately return `false`.
- If they match, move both pointers towards the center.
- If all corresponding characters match, return `true`.

This approach checks the palindrome condition without reversing or creating another string.

---

# Code

```java
class Solution {
    public boolean palindromeCheck(String s) {
        int left = 0;
        int right = s.length() - 1;

        while (left < right) {
            if (s.charAt(left) != s.charAt(right)) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }
}
```

---

# Understanding the Code

### 1. Initialize Two Pointers

```java
int left = 0;
int right = s.length() - 1;
```

- `left` represents the first character's index.
- `right` represents the last character's index.

For `"hannah"`:

| Index | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Character | h | a | n | n | a | h |

Initially, `left = 0` and `right = 5`.

### 2. Compare Characters

```java
if (s.charAt(left) != s.charAt(right)) {
    return false;
}
```

Compare the characters at the left and right positions.

- If they are different, the string cannot be a palindrome.
- If they match, continue checking the remaining characters.

### 3. Move Both Pointers

```java
left++;
right--;
```

After a successful comparison:

- Move `left` one position forward.
- Move `right` one position backward.

This allows us to compare the next pair of characters towards the center.

### 4. Return True

```java
return true;
```

If the loop finishes without finding any mismatch, the string is a palindrome.

---

# Code Flow: Step-by-Step Execution

Consider:

**Input:** `s = "hannah"`

Initial values:

- `left = 0`
- `right = 5`

**Iteration 1**

- `s.charAt(0) = 'h'`
- `s.charAt(5) = 'h'`
- Both characters match.
- Move `left` to `1` and `right` to `4`.

**Iteration 2**

- `s.charAt(1) = 'a'`
- `s.charAt(4) = 'a'`
- Both characters match.
- Move `left` to `2` and `right` to `3`.

**Iteration 3**

- `s.charAt(2) = 'n'`
- `s.charAt(3) = 'n'`
- Both characters match.
- Move `left` to `3` and `right` to `2`.

**Termination**

The condition `left < right` becomes `3 < 2`, which is false.

No mismatches were found, so the method returns `true`.

**Output:** `true`

---

# Dry Run

**Input:** `s = "hannah"`

| Iteration | Left Index | Right Index | Characters | Comparison |
|---|---:|---:|---|---|
| 1 | 0 | 5 | h and h | Match |
| 2 | 1 | 4 | a and a | Match |
| 3 | 2 | 3 | n and n | Match |
| Stop | 3 | 2 | — | Loop ends |

**Final Result:** `true`

### Example of an Early Mismatch

**Input:** `s = "aabbaa"`

- First comparison: `a == a`
- Second comparison: `a == a`
- Third comparison: `b != b`? No — they match.

All three pairs match, so `"aabbaa"` is actually a palindrome and returns `true`.

For a non-palindrome such as `"aabbaaX"`, the first comparison is `a != X`, so the method immediately returns `false`.

---

# Why This Solution Works

A palindrome must have matching characters at equal distances from the beginning and end.

The two-pointer technique checks these pairs one by one, moving towards the center.

If even one pair differs, the string cannot be a palindrome. If every pair matches, the string satisfies the palindrome condition.

The method also correctly handles:
- Empty strings: returns `true`.
- Single-character strings: returns `true`.
- Even-length strings: compares all pairs.
- Odd-length strings: the middle character does not need to be checked against another character.

---

# Complexity Analysis

### Time Complexity: O(n)

In the worst case, the algorithm checks approximately `n / 2` character pairs.

Each comparison takes O(1) time.

Therefore, the time complexity is **O(n)**.

### Space Complexity: O(1)

Only two integer pointers are used. No additional string, array, or data structure is created.

Therefore, the auxiliary space complexity is **O(1)**.

---

# Key Takeaways

- Two pointers can efficiently check whether a string is a palindrome.
- Compare characters from opposite ends.
- Return `false` immediately when a mismatch is found.
- Move both pointers towards the center after a successful comparison.
- No additional string or array is required.
- The solution achieves O(n) time and O(1) auxiliary space.

---

## 🔗 Problem Source

**Platform:** TakeUForward

**Problem:** [Palindrome Check](https://takeuforward.org/practice/dsa/palindrome-check)
