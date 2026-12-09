# Reverse a String II

## Problem Statement

Given a string represented as a list of characters `s`, reverse the entire list in place.

The reversal must be performed using **O(1) extra memory**. Modify the given list directly without returning anything.

### Example 1

**Input:** `s = ['h', 'e', 'l', 'l', 'o']`

**Output:** `['o', 'l', 'l', 'e', 'h']`

**Explanation:** The original string `"hello"` becomes `"olleh"` after reversing.

### Example 2

**Input:** `s = ['b', 'y', 'e']`

**Output:** `['e', 'y', 'b']`

**Explanation:** The original string `"bye"` becomes `"eyb"` after reversing.

---

## Problem Screenshot

<img width="1881" height="706" alt="image" src="https://github.com/user-attachments/assets/495b946d-d4a9-4636-9eeb-b6aa2d1dbfbb" />


---

# Approach: Two Pointers

We use two pointers to reverse the character list without creating another list.

- `left` starts at the first index (`0`).
- `right` starts at the last index (`s.size() - 1`).
- Swap the characters at both positions.
- Move `left` one step forward and `right` one step backward.
- Continue until both pointers meet or cross.

This reverses the list from both ends towards the center.

---

# Code

```java
class Solution {
    public void reverseString(List<Character> s) {
        int left = 0;
        int right = s.size() - 1;

        while (left < right) {
            char temp = s.get(left);
            s.set(left, s.get(right));
            s.set(right, temp);

            left++;
            right--;
        }
    }
}
```

---

# Understanding the Code

### 1. Initialize Two Pointers

```java
int left = 0;
int right = s.size() - 1;
```

- `left` points to the first character.
- `right` points to the last character.

For `['h', 'e', 'l', 'l', 'o']`:

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| Character | h | e | l | l | o |
| Pointer | left | | | | right |

### 2. Check the Loop Condition

```java
while (left < right)
```

The loop continues while the left pointer is before the right pointer.

When both pointers meet or cross, every required swap is complete.

### 3. Swap the Characters

```java
char temp = s.get(left);
s.set(left, s.get(right));
s.set(right, temp);
```

- Store the left character in `temp`.
- Place the right character at the left position.
- Place the stored character at the right position.

### 4. Move Both Pointers

```java
left++;
right--;
```

Move both pointers towards the center to process the next pair.

---

# Code Flow: Step-by-Step Execution

Consider:

**Input:** `s = ['h', 'e', 'l', 'l', 'o']`

Initial values:

- `left = 0`
- `right = 4`

**Iteration 1**

- `left = 0`, `right = 4`
- `s.get(0) = 'h'`
- `s.get(4) = 'o'`
- Swap `'h'` and `'o'`.

Array becomes:

`['o', 'e', 'l', 'l', 'h']`

Move pointers:

- `left = 1`
- `right = 3`

**Iteration 2**

- `left = 1`, `right = 3`
- `s.get(1) = 'e'`
- `s.get(3) = 'l'`
- Swap `'e'` and `'l'`.

Array becomes:

`['o', 'l', 'l', 'e', 'h']`

Move pointers:

- `left = 2`
- `right = 2`

**Termination**

The condition `left < right` becomes `2 < 2`, which is false.

The loop stops.

**Final Output:** `['o', 'l', 'l', 'e', 'h']`

---

# Dry Run

| Iteration | Left | Right | Swapped Characters | Array |
|---|---:|---:|---|---|
| Initial | 0 | 4 | — | `[h, e, l, l, o]` |
| 1 | 0 | 4 | h ↔ o | `[o, e, l, l, h]` |
| 2 | 1 | 3 | e ↔ l | `[o, l, l, e, h]` |
| Stop | 2 | 2 | No swap | `[o, l, l, e, h]` |

---

# Why This Solution Works

Every iteration swaps the characters at opposite ends of the remaining unreversed portion of the list.

After each swap, both pointers move towards the center. Therefore, the outer characters are placed in their correct reversed positions one pair at a time.

When the pointers meet or cross, all character positions have been reversed.

---

# Complexity Analysis

### Time Complexity: O(n)

The two pointers move towards each other. At most `n / 2` swaps are performed.

Therefore, the time complexity is **O(n)**.

### Space Complexity: O(1)

Only two pointers and one temporary character variable are used. No additional array or list is created.

Therefore, the auxiliary space complexity is **O(1)**.

---

# Key Takeaways

- Two pointers can reverse a list efficiently.
- Swapping elements avoids creating another list.
- Moving pointers towards the center ensures every pair is processed once.
- The original list is modified directly.
- This is an in-place reversal technique.

---

## 🔗 Problem Source

**Platform:** TakeUForward

**Problem:** [Reverse a String II](https://takeuforward.org/practice/dsa/reverse-a-string-ii?tab=problem)
