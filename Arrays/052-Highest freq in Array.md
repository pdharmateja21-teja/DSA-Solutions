# Most Frequent in Array

## Problem Statement

Given an integer array `arr[]`, return the element that occurs the maximum number of times.

If multiple elements have the same maximum frequency, return the **largest element** among them.

**Example 1:**

```text
Input:  arr[] = [1, 2, 2, 2, 4, 1]
Output: 2
```

Explanation:

- `1` occurs 2 times.
- `2` occurs 3 times.
- `4` occurs 1 time.

Since `2` has the highest frequency, the answer is `2`.

**Example 2:**

```text
Input:  arr[] = [1, -5, 8, 1]
Output: 1
```

Explanation:

`1` occurs 2 times, which is the maximum frequency.

**Example 3:**

```text
Input:  arr[] = [3, 0, 0, 3, 8]
Output: 3
```

Explanation:

- `0` occurs 2 times.
- `3` occurs 2 times.
- `8` occurs 1 time.

Both `0` and `3` have the same maximum frequency. Since `3` is larger, the answer is `3`.

---

# Approach

This solution uses a **HashMap** to count the frequency of every element in the array.

The approach consists of two main steps:

1. **Frequency Counting:** Traverse the array and store each element along with its occurrence count in a HashMap.
2. **Finding the Most Frequent Element:** Traverse the HashMap and identify the element with the maximum frequency. If two elements have the same frequency, select the larger element.

The HashMap stores data in the following format:

```text
Element → Frequency
```

For example:

```text
arr[] = [1, 2, 2, 2, 4, 1]

HashMap:

1 → 2
2 → 3
4 → 1
```

After building the frequency map, we find the element with the highest frequency while handling the tie-breaking condition.

---

# Code

```java
class Solution {
    public int mostFreqEle(int[] arr) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int num : arr) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }

        int maxfreq = 0;
        int ans = Integer.MAX_VALUE;

        for (int key : map.keySet()) {
            int freq = map.get(key);

            if (freq > maxfreq) {
                maxfreq = freq;
                ans = key;
            }
            else if (freq == maxfreq && key > ans) {
                ans = key;
            }
        }

        return ans;
    }
}
```

---

# Understanding the Code

## 1. Create a HashMap

```java
HashMap<Integer, Integer> map = new HashMap<>();
```

The HashMap stores each distinct array element as a key and its frequency as a value.

Here:

- `Integer` represents the array element.
- `Integer` represents the number of times that element occurs.

For example:

```text
Key   → Value
1     → 2
2     → 3
4     → 1
```

This means:
- Element `1` occurs 2 times.
- Element `2` occurs 3 times.
- Element `4` occurs 1 time.

## 2. Count the Frequency of Each Element

```java
for (int num : arr) {
    map.put(num, map.getOrDefault(num, 0) + 1);
}
```

This enhanced for loop traverses every element in the array.

The important method here is:

```java
map.getOrDefault(num, 0)
```

It works as follows:

- If `num` already exists in the HashMap, return its current frequency.
- If `num` does not exist, return `0`.

Then `+1` increases its frequency.

For example:

```text
arr[] = [1, 2, 2, 2, 4, 1]
```

| Element | Previous Frequency | Updated Frequency |
|---:|---:|---:|
| 1 | 0 | 1 |
| 2 | 0 | 1 |
| 2 | 1 | 2 |
| 2 | 2 | 3 |
| 4 | 0 | 1 |
| 1 | 1 | 2 |

Final HashMap:

```text
1 → 2
2 → 3
4 → 1
```

## 3. Initialize the Variables

```java
int maxfreq = 0;
int ans = Integer.MAX_VALUE;
```

**`maxfreq`**

Stores the highest frequency found so far.

Initially, it is `0` because no elements have been processed yet.

**`ans`**

Stores the element that currently satisfies the maximum-frequency condition.

It is initialized to `Integer.MAX_VALUE`. The first valid frequency will be greater than `maxfreq`, so the first element processed will replace this initial value.

## 4. Traverse the HashMap

```java
for (int key : map.keySet()) {
    int freq = map.get(key);
```

`map.keySet()` returns all distinct keys present in the HashMap.

For every key:

- `key` represents the array element.
- `freq` represents its occurrence count.

For example:

```text
key = 1, freq = 2
key = 2, freq = 3
key = 4, freq = 1
```

The algorithm now compares each frequency with `maxfreq`.

## 5. Handle a Higher Frequency

```java
if (freq > maxfreq) {
    maxfreq = freq;
    ans = key;
}
```

If the current element has a frequency greater than the maximum frequency found so far:

- Update `maxfreq` with the current frequency.
- Update `ans` with the current element.

For example:

```text
Current key = 2
Current freq = 3
maxfreq = 2
```

Since:

```text
3 > 2
```

Update:

```text
maxfreq = 3
ans = 2
```

## 6. Handle Equal Frequencies

```java
else if (freq == maxfreq && key > ans) {
    ans = key;
}
```

This condition handles the tie-breaking requirement.

If two elements have the same maximum frequency, the larger element must be returned.

For example:

```text
Element 0 → Frequency 2
Element 3 → Frequency 2
```

Both have the same frequency.

Since:

```text
3 > 0
```

Update:

```text
ans = 3
```

Notice that `maxfreq` is not updated here because the frequency has not increased.

## 7. Return the Answer

```java
return ans;
```

After checking all distinct elements, return the element with the highest frequency.

If multiple elements share that frequency, `ans` contains the largest one.

---

# Detailed Code Flow

Consider the input:

```text
arr[] = [3, 0, 0, 3, 8]
```

### Step 1: Build the Frequency Map

Initially:

```text
map = {}
```

Process each element:

| Iteration | Element | Frequency Before | Frequency After |
|---:|---:|---:|---:|
| 1 | 3 | 0 | 1 |
| 2 | 0 | 0 | 1 |
| 3 | 0 | 1 | 2 |
| 4 | 3 | 1 | 2 |
| 5 | 8 | 0 | 1 |

Final HashMap:

```text
3 → 2
0 → 2
8 → 1
```

### Step 2: Find the Maximum Frequency

Initialize:

```text
maxfreq = 0
ans = Integer.MAX_VALUE
```

Now traverse the HashMap.

**First, consider element 3:**

```text
key = 3
freq = 2
```

Check:

```text
freq > maxfreq

2 > 0 → true
```

Update:

```text
maxfreq = 2
ans = 3
```

**Next, consider element 0:**

```text
key = 0
freq = 2
```

Check the first condition:

```text
freq > maxfreq

2 > 2 → false
```

Check the second condition:

```text
freq == maxfreq && key > ans

2 == 2 && 0 > 3
```

Result:

```text
true && false → false
```

Therefore, `ans` remains `3`.

**Finally, consider element 8:**

```text
key = 8
freq = 1
```

Check:

```text
freq > maxfreq

1 > 2 → false
```

The tie condition is also false because the frequencies are different.

Therefore, `ans` remains `3`.

Final result:

```text
Output: 3
```

The answer is `3` because both `0` and `3` occur twice, but `3` is larger.

---

# Dry Run

For:

```text
arr[] = [3, 0, 0, 3, 8]
```

**Frequency Map:**

| Element | Frequency |
|---:|---:|
| 3 | 2 |
| 0 | 2 |
| 8 | 1 |

**Maximum Frequency Evaluation:**

| Current Key | Frequency | maxfreq Before | Condition | ans After |
|---:|---:|---:|---|---:|
| 3 | 2 | 0 | `2 > 0` | 3 |
| 0 | 2 | 2 | Equal frequency, but `0 > 3` is false | 3 |
| 8 | 1 | 2 | `1 < 2` | 3 |

Final values:

```text
maxfreq = 2
ans = 3
```

**Final Output: `3`**

---

# Understanding the Tie-Breaking Condition

The most important part of this problem is:

```java
else if (freq == maxfreq && key > ans) {
    ans = key;
}
```

The problem does not simply ask for the element with the highest frequency.

It also specifies that when multiple elements have the same maximum frequency, we must return the largest element.

Consider:

```text
arr[] = [1, 2, 3, 1, 2, 3]
```

Frequency map:

```text
1 → 2
2 → 2
3 → 2
```

All three elements have the same frequency.

The answer must be:

```text
3
```

The condition `key > ans` ensures that the largest element is selected regardless of the order in which HashMap keys are traversed.

---

# Why This Solution Works

The algorithm first calculates the exact frequency of every distinct element using a HashMap.

It then checks every distinct element and maintains two important values:

- `maxfreq` stores the highest frequency encountered.
- `ans` stores the element corresponding to that frequency.

Whenever a higher frequency is found, both values are updated.

Whenever an equal frequency is found, the algorithm updates `ans` only if the current element is larger.

Therefore, after traversing all keys, `ans` contains the element with the maximum frequency, following the required largest-element tie-breaking rule.

---

# Approach Evaluation

**Approach Type:** Hashing + Frequency Counting

Your solution is correct and efficient.

- Uses a HashMap to count occurrences.
- Avoids nested loops for frequency calculation.
- Uses `getOrDefault()` to handle new and existing elements.
- Traverses distinct keys instead of traversing the entire array again.
- Handles negative numbers and duplicate elements.
- Correctly handles equal-frequency cases by selecting the larger element.
- Does not depend on HashMap iteration order for the final answer.

---

# Time Complexity

Let `N` be the total number of elements in the array and `K` be the number of distinct elements.

**First traversal:**

The array is traversed once to build the frequency map.

Average time complexity: `O(N)`.

**Second traversal:**

The HashMap is traversed once to find the maximum frequency and apply the tie-breaking condition.

Average time complexity: `O(K)`.

Since `K ≤ N`:

**Time Complexity: O(N) average case**

# Space Complexity

The HashMap stores the frequency of every distinct element.

In the worst case, all array elements are different, so the HashMap stores `N` entries.

**Space Complexity: O(N)**

---

# Key Takeaways

- HashMap stores elements along with their frequencies.
- `getOrDefault()` helps count occurrences efficiently.
- `maxfreq` tracks the highest frequency.
- `ans` stores the element that satisfies the maximum-frequency condition.
- `freq > maxfreq` handles a new maximum frequency.
- `freq == maxfreq && key > ans` handles the tie-breaking condition.
- HashMap iteration order does not affect the final answer because the tie-breaking condition explicitly selects the larger key.
- Time Complexity: **O(N) average case**
- Space Complexity: **O(N)**

---

# Problem Screenshot

The following is the **exact original GeeksforGeeks screenshot** showing the problem statement, examples, and your Java implementation using HashMap.

<img width="1585" height="738" alt="image" src="https://github.com/user-attachments/assets/4a5025c3-994d-4f56-8d14-73396f4345fd" />


---

## 🔗 Problem Source

**Platform:** GeeksforGeeks

**Problem:** [Most Frequent in Array](https://www.geeksforgeeks.org/problems/most-frequent-element-in-an-array/1)
