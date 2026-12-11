# Longest Common Prefix

<img width="1891" height="840" alt="image" src="https://github.com/user-attachments/assets/4c5bbb0c-dd55-4ace-9fbb-d48425988952" />


## Problem Statement

Given an array of strings `strs`, find the longest common prefix string amongst all the strings.

If there is no common prefix, return an empty string `""`.

### Examples

**Example 1**

- Input: `strs = ["flower", "flow", "flight"]`
- Output: `"fl"`

**Example 2**

- Input: `strs = ["dog", "racecar", "car"]`
- Output: `""`

**Example 3**

- Input: `strs = ["interspecies", "interstellar", "interstate"]`
- Output: `"inters"`

---

# Approach – Character-by-Character Comparison

The idea is to compare every character of the first string with the corresponding character of all the remaining strings.

1. Take the first string as the reference.
2. Traverse its characters one by one using index `i`.
3. For every character, compare it with the character at the same index in all other strings.
4. If any string is shorter than the current index or contains a different character, return the substring from index `0` to `i`.
5. If all characters match throughout the first string, return the entire first string.

This ensures that only the characters common to every string are included in the result.

---

# Code

```java
class Solution {
    public String longestCommonPrefix(String[] strs) {
        if(strs == null || strs.length == 0){
            return "";
        }

        for(int i = 0; i < strs[0].length(); i++){
            char ch = strs[0].charAt(i);

            for(int j = 1; j < strs.length; j++){
                if(i >= strs[j].length() || strs[j].charAt(i) != ch){
                    return strs[0].substring(0, i);
                }
            }
        }

        return strs[0];
    }
}
```

---

# Understanding the Code

### 1. Initial Validation

`if(strs == null || strs.length == 0)`

Checks whether the input array is null or empty.

If either condition is true, return an empty string.

### 2. Outer Loop

`for(int i = 0; i < strs[0].length(); i++)`

Traverses each character of the first string.

The first string acts as the reference for comparison.

### 3. Store the Current Character

`char ch = strs[0].charAt(i);`

Stores the character at the current index of the first string.

### 4. Inner Loop

`for(int j = 1; j < strs.length; j++)`

Checks the same character position in every remaining string.

The loop starts at `1` because the first string is already being used as the reference.

### 5. Check for Mismatch

`if(i >= strs[j].length() || strs[j].charAt(i) != ch)`

Checks two conditions:

- Whether the current string has ended before reaching index `i`.
- Whether its character at index `i` differs from the reference character.

If either condition is true, the common prefix ends at the previous index.

### 6. Return the Common Prefix

`return strs[0].substring(0, i);`

Extracts the matching characters from the beginning of the first string up to index `i` (exclusive).

### 7. Return the First String

`return strs[0];`

If every character matches across all strings, the entire first string is the longest common prefix.

---

# Code Flow – Step-by-Step Execution

Consider:

**Input:** `strs = ["flower", "flow", "flight"]`

The first string, `"flower"`, is used as the reference.

| Index `i` | Reference Character | `flow` | `flight` | Result |
|---:|---|---|---|---|
| 0 | `f` | `f` | `f` | Match |
| 1 | `l` | `l` | `l` | Match |
| 2 | `o` | `o` | `i` | Mismatch |

At index `2`, the character in `"flight"` is `i`, whereas the reference character is `o`.

Therefore, the condition becomes true.

The code executes:

`return strs[0].substring(0, 2);`

**Output:** `"fl"`

---

# Dry Run

| Step | `i` | `ch` | `j` | Comparison | Action |
|---|---:|---|---:|---|---|
| 1 | 0 | `f` | 1 | `f == f` | Continue |
| 2 | 0 | `f` | 2 | `f == f` | Continue |
| 3 | 1 | `l` | 1 | `l == l` | Continue |
| 4 | 1 | `l` | 2 | `l == l` | Continue |
| 5 | 2 | `o` | 1 | `o == o` | Continue |
| 6 | 2 | `o` | 2 | `i != o` | Return `"fl"` |

---

# Why This Solution Works

- The first string provides the reference characters.
- Every character is checked against the same position in all other strings.
- A mismatch or shorter string means no longer prefix can be common.
- Returning the prefix before the first mismatch guarantees the longest common prefix.

---

# Complexity Analysis

Let:

- `N` = Number of strings.
- `M` = Length of the shortest string.

### Time Complexity: O(N × M)

In the worst case, every character up to the shortest string's length is compared across all strings.

### Auxiliary Space Complexity: O(1)

Only a few variables (`i`, `j`, and `ch`) are used.

The returned substring requires additional space proportional to its length.

---

# Key Takeaways

- The first string is used as the reference.
- The outer loop selects a character position.
- The inner loop compares that position across all strings.
- The first mismatch determines where the common prefix ends.
- Character-by-character comparison avoids unnecessary data structures.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/)
