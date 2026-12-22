

# Isomorphic Strings

## Problem Statement

Given two strings `s` and `t`, determine whether they are isomorphic.

Two strings are isomorphic if every character in the first string can be replaced with a corresponding character in the second string while maintaining the same character order.

Each character must always map to the same character, and two different characters cannot map to the same character.

**Example 1:**

**Input:** `s = "egg", t = "add"`

**Output:** `true`

**Explanation:**  
`e` maps to `a`, and `g` maps to `d`. The character mapping remains consistent.

**Example 2:**

**Input:** `s = "foo", t = "bar"`

**Output:** `false`

**Explanation:**  
The character `o` would need to map to both `a` and `r`, which is not allowed.

---

## Problem Screenshot

<img width="1877" height="788" alt="image" src="https://github.com/user-attachments/assets/0c02bc42-1b5b-4d6b-b8d3-2388330521e3" />


---

## Approach

Use two HashMaps to maintain character mappings in both directions.

- `map1` stores the mapping from characters in `s` to characters in `t`.
- `map2` stores the reverse mapping from characters in `t` to characters in `s`.

First, check whether both strings have equal lengths. Then, compare corresponding characters and verify that their mappings remain consistent.

If any mapping is inconsistent, return `false`. Otherwise, return `true`.

---

## Code

```java
class Solution {
    public boolean isIsomorphic(String s, String t) {
        HashMap<Character,Character> map1 = new HashMap<>();
        HashMap<Character,Character> map2 = new HashMap<>();

        if(s.length() != t.length()){
            return false;
        }

        for(int i=0;i<s.length();i++){
            char a = s.charAt(i);
            char b = t.charAt(i);

            if(map1.containsKey(a)){
                if(map1.get(a) != b){
                    return false;
                }
            }
            else{
                map1.put(a,b);
            }

            if(map2.containsKey(b)){
                if(map2.get(b) != a){
                    return false;
                }
            }
            else{
                map2.put(b,a);
            }
        }

        return true;
    }
}
```

---

## Understanding the Code

- **`map1`**: Maintains the mapping from the first string to the second string.
- **`map2`**: Maintains the reverse mapping to prevent multiple characters from mapping to the same character.
- **Length check**: Strings with different lengths cannot be isomorphic.
- **`a` and `b`**: Store characters at the same index in both strings.
- **`containsKey()`**: Checks whether a character already has a mapping.
- **`get()`**: Retrieves the previously stored mapping.
- **`put()`**: Stores a new character mapping.
- **`return false`**: Stops execution when an inconsistent mapping is found.
- **`return true`**: Confirms that all character mappings are valid.

---

## Code Flow (Step-by-Step Execution)

Consider:

**Input:** `s = "egg", t = "add"`

Initially, both HashMaps are empty.

| Index | Character `a` | Character `b` | Operation |
|---|---|---|---|
| 0 | e | a | Store `e → a` and `a → e` |
| 1 | g | d | Store `g → d` and `d → g` |
| 2 | g | d | Existing mappings match |

At index 2, both mappings are already present and consistent.

Therefore, the loop completes and returns `true`.

**Final Output:** `true`

---

## Why Two HashMaps Are Required

Consider:

`s = "bad"`  
`t = "caa"`

At index 0, `b → c` is stored.

At index 1, `a → a` is stored.

At index 2, `d → a` is attempted.

The first map allows this mapping, but the second map detects that `a` is already mapped to `a`, not `d`.

Therefore, the function returns `false`.

Using two HashMaps ensures a one-to-one character mapping.

---

## Why This Solution Works

The solution checks both mapping directions for every pair of corresponding characters.

This guarantees that:
- A character always maps to the same character.
- Two different characters cannot map to the same character.
- The order of characters is preserved.

Hence, the solution correctly identifies whether two strings are isomorphic.

---

## Time Complexity

- Creating the HashMaps takes `O(1)` initialization time.
- The loop processes each character once.
- HashMap lookup and insertion take `O(1)` average time.

**Time Complexity: O(n)**

## Space Complexity

In the worst case, both HashMaps store up to `n` character mappings.

**Space Complexity: O(n)**

---

## Key Takeaways

- HashMaps are useful for maintaining character relationships.
- Two-way mapping prevents duplicate character assignments.
- Always check whether an existing mapping is consistent before inserting a new one.
- The solution processes both strings in a single traversal.

---

## Approach Evaluation

**Correct and efficient solution.**

The use of two HashMaps ensures consistent one-to-one mapping. Each character is processed only once, making the solution optimal in terms of time complexity for this approach.

---

## 🔗 Problem Source

**Platform:** LeetCode

**Problem:** [Isomorphic Strings](https://leetcode.com/problems/isomorphic-strings/)

