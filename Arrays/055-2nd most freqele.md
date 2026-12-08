# Second Highest Occurring Element

## Problem Statement

Given an array of `N` integers, find the element that occurs the second most frequently.

If multiple elements have the second-highest frequency, return the **smallest element** among them.

If a second most frequent element does not exist, return `-1`.

**Example 1:**

```text
Input:  arr = [1, 2, 2, 3, 3, 3]
Output: 2
```

Explanation:

- `1` appears 1 time.
- `2` appears 2 times.
- `3` appears 3 times.

The highest frequency is 3, and the second-highest frequency is 2.

Therefore, the answer is `2`.

**Example 2:**

```text
Input:  arr = [4, 4, 5, 5, 6, 7]
Output: 6
```

Explanation:

- `4` appears 2 times.
- `5` appears 2 times.
- `6` appears 1 time.
- `7` appears 1 time.

The highest frequency is 2.

Both `6` and `7` have the second-highest frequency of 1. Since `6` is smaller, the answer is `6`.

---

# Approach

This solution uses a **HashMap + Frequency Comparison** approach.

We use a HashMap to store each unique element and its frequency.

The approach consists of three main steps:

1. Count the frequency of every element using a HashMap.
2. Find the maximum frequency among all elements.
3. Traverse the HashMap again to identify the second-highest frequency.

While finding the second-highest frequency:

- Ignore elements whose frequency equals the maximum frequency.
- Select the element with the highest frequency strictly below the maximum.
- If multiple elements have the same second-highest frequency, select the smallest element.
- If no second-highest frequency exists, return `-1`.

---

# Code

```java
class Solution {
    public int secondMostFrequentElement(int[] nums) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int num : nums) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }

        int maxfreq = 0;

        for (int freq : map.values()) {
            maxfreq = Math.max(maxfreq, freq);
        }

        int secmaxele = Integer.MAX_VALUE;
        int secmaxfreq = 0;

        for (int key : map.keySet()) {
            int freq = map.get(key);

            if (freq < maxfreq) {
                if (freq > secmaxfreq) {
                    secmaxfreq = freq;
                    secmaxele = key;
                }
                else if (freq == secmaxfreq && key < secmaxele) {
                    secmaxele = key;
                }
            }
        }

        if (secmaxfreq == 0) {
            return -1;
        }

        return secmaxele;
    }
}
```

---

# Understanding the Code

## 1. Create a HashMap

```java
HashMap<Integer, Integer> map = new HashMap<>();
```

We create a HashMap to store:

- Key: Array element.
- Value: Frequency of that element.

For example:

```text
Input: [1, 2, 2, 3, 3, 3]

HashMap:
1 → 1
2 → 2
3 → 3
```

## 2. Count the Frequency of Each Element

```java
for (int num : nums) {
    map.put(num, map.getOrDefault(num, 0) + 1);
}
```

The enhanced for loop traverses the entire array.

`getOrDefault(num, 0)` checks whether the element already exists in the HashMap.

- If it exists, its current frequency is returned.
- If it does not exist, `0` is returned.

Then we add `1` to update its frequency.

For example:

```text
num = 2

First occurrence:
map.put(2, 0 + 1)

Second occurrence:
map.put(2, 1 + 1)
```

Final frequency:

```text
2 → 2
```

## 3. Initialize the Maximum Frequency

```java
int maxfreq = 0;
```

This variable stores the highest frequency found in the HashMap.

## 4. Find the Maximum Frequency

```java
for (int freq : map.values()) {
    maxfreq = Math.max(maxfreq, freq);
}
```

`map.values()` gives us all the frequencies stored in the HashMap.

For example:

```text
HashMap:
1 → 1
2 → 2
3 → 3

map.values() = [1, 2, 3]
```

The loop compares each frequency with `maxfreq`.

| Frequency | Previous maxfreq | Updated maxfreq |
|---:|---:|---:|
| 1 | 0 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 3 |

Final value:

```text
maxfreq = 3
```

## 5. Initialize Second Maximum Variables

```java
int secmaxele = Integer.MAX_VALUE;
int secmaxfreq = 0;
```

These variables are used to identify the second most frequent element.

**`secmaxele`:**

Stores the element having the second-highest frequency.

It is initialized with `Integer.MAX_VALUE` so that the first valid candidate can replace it, and smaller elements can be selected during a tie.

**`secmaxfreq`:**

Stores the second-highest frequency.

It is initialized with `0` because every existing element has a positive frequency.

## 6. Traverse the HashMap Again

```java
for (int key : map.keySet()) {
    int freq = map.get(key);
```

`map.keySet()` gives all unique elements stored in the HashMap.

For every key, we retrieve its frequency using:

```java
int freq = map.get(key);
```

Now we compare each frequency with the maximum frequency.

## 7. Ignore the Most Frequent Element

```java
if (freq < maxfreq)
```

This condition ensures that we consider only elements whose frequency is strictly smaller than the maximum frequency.

For example:

```text
1 → 1
2 → 2
3 → 3

maxfreq = 3
```

The element `3` is ignored because its frequency equals the maximum frequency.

Only `1` and `2` are considered as possible second-highest elements.

## 8. Find the Second-Highest Frequency

```java
if (freq > secmaxfreq) {
    secmaxfreq = freq;
    secmaxele = key;
}
```

If the current frequency is greater than the previously recorded second-highest frequency, update both variables.

For example:

```text
Current freq = 2
secmaxfreq = 1

2 > 1
```

Update:

```text
secmaxfreq = 2
secmaxele = current key
```

This ensures that we maintain the highest frequency below `maxfreq`.

## 9. Handle Equal Frequencies

```java
else if (freq == secmaxfreq && key < secmaxele) {
    secmaxele = key;
}
```

This condition handles the case where multiple elements have the same second-highest frequency.

The problem requires returning the smallest element in this situation.

For example:

```text
6 → 1
7 → 1

secmaxfreq = 1
```

Both elements have the same frequency.

Since:

```text
6 < 7
```

We select:

```text
secmaxele = 6
```

## 10. Check Whether a Second-Highest Frequency Exists

```java
if (secmaxfreq == 0) {
    return -1;
}
```

If `secmaxfreq` remains `0`, it means no element with a frequency below the maximum frequency was found.

Therefore, a second most frequent element does not exist.

## 11. Return the Answer

```java
return secmaxele;
```

If a valid second-highest frequency exists, return its corresponding element.

---

# Detailed Code Flow

Consider the input:

```text
nums = [1, 2, 2, 3, 3, 3]
```

## Step 1: Build the HashMap

Initially:

```text
map = {}
```

Traverse the array and update frequencies.

| Iteration | Element | Updated Frequency |
|---:|---:|---|
| 1 | 1 | `1 → 1` |
| 2 | 2 | `2 → 1` |
| 3 | 2 | `2 → 2` |
| 4 | 3 | `3 → 1` |
| 5 | 3 | `3 → 2` |
| 6 | 3 | `3 → 3` |

Final HashMap:

```text
1 → 1
2 → 2
3 → 3
```

## Step 2: Find the Maximum Frequency

Initial value:

```text
maxfreq = 0
```

Traverse the frequency values:

| Iteration | Current Frequency | maxfreq |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 2 |
| 3 | 3 | 3 |

Final value:

```text
maxfreq = 3
```

## Step 3: Initialize Second Maximum Variables

```text
secmaxele = Integer.MAX_VALUE
secmaxfreq = 0
```

## Step 4: Find the Second-Highest Frequency

Now traverse the HashMap keys.

| Key | Frequency | Condition | secmaxfreq | secmaxele |
|---:|---:|---|---:|---:|
| 1 | 1 | `1 < 3` and `1 > 0` | 1 | 1 |
| 2 | 2 | `2 < 3` and `2 > 1` | 2 | 2 |
| 3 | 3 | `3 < 3` is false | 2 | 2 |

Final values:

```text
secmaxfreq = 2
secmaxele = 2
```

## Step 5: Return the Result

Since:

```text
secmaxfreq != 0
```

The method returns:

```text
2
```

**Final Output: 2**

---

# Detailed Flow for the Tie-Breaking Condition

Consider the second example:

```text
nums = [4, 4, 5, 5, 6, 7]
```

After building the HashMap:

```text
4 → 2
5 → 2
6 → 1
7 → 1
```

Maximum frequency:

```text
maxfreq = 2
```

Now initialize:

```text
secmaxfreq = 0
secmaxele = Integer.MAX_VALUE
```

The second traversal works as follows:

| Key | Frequency | Action | secmaxfreq | secmaxele |
|---:|---:|---|---:|---:|
| 4 | 2 | Ignore maximum frequency | 0 | MAX_VALUE |
| 5 | 2 | Ignore maximum frequency | 0 | MAX_VALUE |
| 6 | 1 | Update second maximum | 1 | 6 |
| 7 | 1 | Equal frequency; compare keys | 1 | 6 |

For key `7`:

```java
freq == secmaxfreq
```

is true, but:

```java
key < secmaxele
```

is false because `7` is not smaller than `6`.

Therefore, the answer remains `6`.

**Final Output: 6**

---

# Why This Solution Works

The algorithm first calculates the frequency of every distinct element.

It then identifies the highest frequency so that the most frequent element can be excluded from the second-highest search.

During the second traversal, it maintains the largest frequency strictly smaller than the maximum frequency.

When two elements have the same second-highest frequency, it compares their values and retains the smaller element.

Finally, if no valid second-highest frequency exists, it returns `-1`.

Therefore, the solution handles both the frequency comparison and the required tie-breaking condition.

---

# Approach Evaluation

**Approach Type:** HashMap + Frequency Tracking + Tie-Breaking

Your solution correctly handles the problem requirements.

- HashMap stores the frequency of each unique element.
- `getOrDefault()` makes frequency counting straightforward.
- The first traversal through `map.values()` finds the maximum frequency.
- The second traversal finds the highest frequency strictly below the maximum.
- The tie-breaking condition selects the smallest element.
- `secmaxfreq == 0` identifies cases where a second frequency does not exist.

The solution does not require sorting the array or using nested loops.

---

# Time Complexity

Let:

- `N` = Number of elements in the input array.
- `K` = Number of distinct elements.

**1. Building the HashMap:**

The array is traversed once.

Expected time: `O(N)`

**2. Finding the maximum frequency:**

The HashMap values are traversed once.

Time: `O(K)`

**3. Finding the second-highest frequency:**

The HashMap keys are traversed once.

Time: `O(K)`

Since `K ≤ N`:

**Time Complexity: O(N)** (expected, assuming average-case HashMap operations).

# Space Complexity

The HashMap stores the frequency of every distinct element.

In the worst case, all array elements are different, so the HashMap stores `N` entries.

**Space Complexity: O(N)**

---

# Key Takeaways

- HashMap stores elements along with their frequencies.
- `getOrDefault()` helps count occurrences efficiently.
- `map.values()` retrieves all frequencies.
- `map.keySet()` retrieves all unique elements.
- The second-highest frequency must be strictly smaller than the maximum frequency.
- When frequencies are equal, select the smallest element.
- If no second-highest frequency exists, return `-1`.

**Final Complexity:**
- Time: `O(N)` expected
- Space: `O(N)`

---

# Problem Screenshot

The exact uploaded screenshot showing the **Second Highest Occurring Element** problem, its examples, your Java implementation, and the accepted submission status (131/131 test cases passed).

<img width="1882" height="638" alt="image" src="https://github.com/user-attachments/assets/e0b38ea0-4d86-4eb3-bbbd-8e9c04bf4633" />


---

## 🔗 Problem Source

**Platform:** TakeUForward

**Problem:** [Second Highest Occurring Element](https://takeuforward.org/practice/dsa/second-highest-occurring-element)
