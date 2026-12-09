# Reverse a String

## Problem Statement

Given a string `s`, reverse the string and return the reversed string.

### Example 1

**Input:** `s = "Geeks"`

**Output:** `"skeeG"`

### Example 2

**Input:** `s = "for"`

**Output:** `"rof"`

---

## Problem Screenshot

<img width="1522" height="812" alt="image" src="https://github.com/user-attachments/assets/970af2bc-f8e4-4a88-9c4e-160773b001dc" />


---

# Approach: StringBuilder

We traverse the original string from the last character to the first character.

Instead of using normal string concatenation, we use Java's `StringBuilder` to efficiently append each character.

- Initialize an empty `StringBuilder`.
- Start a loop from `s.length() - 1`.
- Append each character to the `StringBuilder`.
- Continue until index `0`.
- Convert the `StringBuilder` into a string and return it.

---

# Optimized Code

```java
class Solution {
    public static String reverseString(String s) {
        StringBuilder reversed = new StringBuilder();

        for (int i = s.length() - 1; i >= 0; i--) {
            reversed.append(s.charAt(i));
        }

        return reversed.toString();
    }
}
```

---

# Understanding the Code

### 1. Initialize StringBuilder

```java
StringBuilder reversed = new StringBuilder();
```

Creates an empty mutable sequence of characters.

Unlike Java `String`, `StringBuilder` allows characters to be appended without creating a new string object for every append operation.

### 2. Traverse the String Backwards

```java
for (int i = s.length() - 1; i >= 0; i--)
```

- `s.length() - 1` gives the last character's index.
- `i--` moves towards the beginning.
- The loop stops after processing index `0`.

### 3. Append Each Character

```java
reversed.append(s.charAt(i));
```

Retrieves the character at index `i` and appends it to the `StringBuilder`.

### 4. Return the Reversed String

```java
return reversed.toString();
```

Converts the accumulated characters into a Java `String`.

---

# Code Flow: Step-by-Step Execution

Consider:

**Input:** `s = "Geeks"`

Initial state:

- String: `"Geeks"`
- Length: `5`
- Last index: `4`
- Reversed: `""`

| Iteration | Index (i) | Character | Reversed |
|---|---:|---|---|
| 1 | 4 | s | `"s"` |
| 2 | 3 | k | `"sk"` |
| 3 | 2 | e | `"ske"` |
| 4 | 1 | e | `"skee"` |
| 5 | 0 | G | `"skeeG"` |

After the loop finishes:

**Output:** `"skeeG"`

---

# Why This Solution Works

The loop visits every character in reverse index order, starting from the last character and ending at the first.

Each character is appended to the result in that order. Therefore, the resulting string is the reverse of the original string.

---

# Complexity Analysis

### Time Complexity: O(n)

The loop visits each character exactly once.

Appending to `StringBuilder` takes amortized O(1) time per character.

Converting the builder into a string takes O(n) time.

Therefore, the overall time complexity is **O(n)**.

### Space Complexity: O(n)

The `StringBuilder` stores all `n` characters, and the returned string requires O(n) space.

Therefore, the space complexity is **O(n)**.

---

# Original Approach vs Optimized Approach

| Comparison | Original (`String +=`) | Optimized (`StringBuilder`) |
|---|---|---|
| Traversal | Backwards | Backwards |
| Character operation | String concatenation | Append |
| Time Complexity | O(n²) | O(n) |
| Auxiliary Space | O(n) | O(n) |
| Efficiency | Less efficient | More efficient |

The original logic is correct. The optimization is in how the reversed characters are stored.

---

# Key Takeaways

- Java strings are immutable.
- Repeated `+=` operations inside a loop can lead to O(n²) time.
- `StringBuilder` supports efficient mutable string construction.
- Traversing from the last index to the first reverses the character order.
- The optimized solution runs in O(n) time.

---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Reverse a String](https://www.geeksforgeeks.org/problems/reverse-a-string/1)
