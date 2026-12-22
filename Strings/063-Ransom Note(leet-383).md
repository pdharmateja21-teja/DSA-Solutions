

# Ransom Note

## Problem Statement

Given two strings, `ransomNote` and `magazine`, determine whether `ransomNote` can be constructed using characters from `magazine`.

Each character in `magazine` can be used only once. Return `true` if the ransom note can be constructed; otherwise, return `false`.

**Example 1:**

**Input:** `ransomNote = "a", magazine = "b"`

**Output:** `false`

**Explanation:** The magazine does not contain the character `a`.

**Example 2:**

**Input:** `ransomNote = "aa", magazine = "ab"`

**Output:** `false`

**Explanation:** The magazine contains only one `a`, but the ransom note requires two.

**Example 3:**

**Input:** `ransomNote = "aa", magazine = "aab"`

**Output:** `true`

**Explanation:** Both required `a` characters are available in the magazine.

---

## Problem Screenshot

<img width="1885" height="786" alt="image" src="https://github.com/user-attachments/assets/d434717f-cb94-418d-a37d-cd09419463c5" />


---

## Approach

Use a **frequency array** of size 26 to count the occurrences of lowercase English letters.

1. Traverse the `magazine` string and increase the count of each character.
2. Traverse the `ransomNote` string and decrease the count of each required character.
3. If any character count becomes negative, the magazine does not contain enough occurrences. Return `false`.
4. If all characters are available, return `true`.

---

## Code

```java
class Solution {
    public boolean canConstruct(String ransomNote, String magazine) {
        int[] count = new int[26];

        for(int i=0;i<magazine.length();i++){
            char ch = magazine.charAt(i);
            count[ch - 'a']++;
        }

        for(int i=0;i<ransomNote.length();i++){
            char ch = ransomNote.charAt(i);
            count[ch - 'a']--;

            if(count[ch - 'a'] < 0){
                return false;
            }
        }

        return true;
    }
}
```

---

## Understanding the Code

- **`count[26]`**: Stores the frequency of each lowercase English letter.
- **`ch - 'a'`**: Converts a character into an array index. For example, `a = 0`, `b = 1`, and `c = 2`.
- **First loop**: Counts how many times each character appears in `magazine`.
- **Second loop**: Decreases the frequency whenever a character is required by `ransomNote`.
- **Negative count**: Indicates that a required character is unavailable or has been used more times than it appears.
- **`return true`**: Confirms that all required characters are available.

---

## Code Flow (Step-by-Step Execution)

Consider:

**Input:** `ransomNote = "aa", magazine = "aab"`

**Step 1: Count characters in magazine**

The magazine contains two `a` characters and one `b` character.

| Character | Frequency |
|---|---:|
| a | 2 |
| b | 1 |

**Step 2: Process ransomNote**

| Iteration | Required Character | Count Before | Count After |
|---|---|---:|---:|
| 1 | a | 2 | 1 |
| 2 | a | 1 | 0 |

No frequency becomes negative.

Therefore, the function returns `true`.

**Final Output:** `true`

---

## Why This Solution Works

The frequency array tracks the available number of occurrences of every character.

Whenever a character is needed, its frequency is reduced. If the frequency becomes negative, the required character is unavailable in sufficient quantity.

This ensures that no character from the magazine is used more times than it appears.

---

## Time Complexity

- The first loop traverses the magazine string: `O(m)`.
- The second loop traverses the ransom note string: `O(n)`.

**Time Complexity: O(m + n)**

Here, `m` is the length of `magazine` and `n` is the length of `ransomNote`.

## Space Complexity

The frequency array always contains 26 integer positions, regardless of input size.

**Space Complexity: O(1)**

---

## Key Takeaways

- Frequency arrays efficiently track character occurrences.
- Character arithmetic converts letters into array indices.
- Decreasing frequencies helps verify character availability.
- A negative frequency indicates insufficient characters.

---

## Approach Evaluation

**Optimal solution.**

Using a fixed-size frequency array avoids the overhead of a HashMap. Both strings are traversed only once, achieving linear time complexity and constant auxiliary space.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Ransom Note](https://leetcode.com/problems/ransom-note/)

