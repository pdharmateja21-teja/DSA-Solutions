# Difference Between Highest and Lowest Occurrence

## Problem Statement

Given an array, find the difference between the highest frequency and the lowest frequency among all distinct elements.

If the array contains only one distinct element, return `0`.

### Example 1

**Input:** `arr = [1, 2, 2]`

**Output:** `1`

**Explanation:**
- `1` occurs once.
- `2` occurs twice.
- Highest frequency = 2.
- Lowest frequency = 1.
- Difference = `2 - 1 = 1`.

### Example 2

**Input:** `arr = [4, 4, 4]`

**Output:** `0`

**Explanation:** Only one distinct element exists, so its highest and lowest frequencies are equal.

---

## Submission Screenshot

![Accepted submission screenshot](./images/difference-highest-lowest-occurrence.webp)

---

## Approach

Use a **HashMap** to count the frequency of every distinct element.

1. Traverse the array and update each element's frequency in the HashMap.
2. Traverse the HashMap's frequency values once.
3. During that traversal, update both the maximum and minimum frequencies.
4. Return the difference between them.

This avoids two separate traversals of the frequency values.

---

## Code

```java
class Solution {
    public int findDiff(int[] arr) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int num : arr) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }

        int maxfreq = 0;
        int minfreq = Integer.MAX_VALUE;

        for (int freq : map.values()) {
            maxfreq = Math.max(maxfreq, freq);
            minfreq = Math.min(minfreq, freq);
        }

        return maxfreq - minfreq;
    }
}
```

---

## Understanding the Code

### 1. Create the HashMap

```java
HashMap<Integer, Integer> map = new HashMap<>();
```

- **Key:** A distinct array element.
- **Value:** The number of times that element occurs.

### 2. Count Each Element

```java
for (int num : arr) {
    map.put(num, map.getOrDefault(num, 0) + 1);
}
```

`getOrDefault(num, 0)` returns the current frequency of `num`. If the element is not present, it returns `0`. Adding `1` updates its frequency.

For `arr = [1, 2, 2, 3, 3, 3]`, the resulting frequencies are:

| Element | Frequency |
|---|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |

### 3. Find Both Frequency Extremes

```java
int maxfreq = 0;
int minfreq = Integer.MAX_VALUE;

for (int freq : map.values()) {
    maxfreq = Math.max(maxfreq, freq);
    minfreq = Math.min(minfreq, freq);
}
```

Both values are updated during the same traversal:

- `maxfreq` stores the largest frequency found so far.
- `minfreq` stores the smallest frequency found so far.

### 4. Return the Difference

```java
return maxfreq - minfreq;
```

Since `maxfreq` is always greater than or equal to `minfreq`, `Math.abs()` is unnecessary.

---

## Code Flow (Step-by-Step Execution)

Consider:

**Input:** `arr = [1, 2, 2, 3, 3, 3]`

### Step 1: Build the Frequency Map

| Current element | Updated frequency map |
|---:|---|
| 1 | `{1=1}` |
| 2 | `{1=1, 2=1}` |
| 2 | `{1=1, 2=2}` |
| 3 | `{1=1, 2=2, 3=1}` |
| 3 | `{1=1, 2=2, 3=2}` |
| 3 | `{1=1, 2=2, 3=3}` |

### Step 2: Find Maximum and Minimum Together

Initial values:

- `maxfreq = 0`
- `minfreq = Integer.MAX_VALUE`

| Frequency | Updated maxfreq | Updated minfreq |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 3 | 1 |

Final values:

- `maxfreq = 3`
- `minfreq = 1`

### Step 3: Calculate the Difference

`3 - 1 = 2`

**Output:** `2`

---

## Why This Solution Works

The HashMap records the frequency of every distinct element. The single traversal of `map.values()` examines every recorded frequency and correctly identifies both the maximum and minimum.

Their difference is therefore the required answer. If there is only one distinct element, its frequency is both the maximum and minimum, so the result is `0`.

---

## Time Complexity

- Building the HashMap: **O(n)** expected time.
- Traversing the frequency values: **O(k)** time.

Here, `n` is the array length and `k` is the number of distinct elements.

**Time Complexity: O(n)** expected, because `k ≤ n`.

## Space Complexity

The HashMap stores one entry for each distinct element.

**Space Complexity: O(k)**, where `k` is the number of distinct elements.

---

## Key Takeaways

- Use a HashMap to count frequencies efficiently.
- `getOrDefault()` makes frequency counting concise.
- `Math.max()` and `Math.min()` can track both extremes in one traversal.
- The solution handles a single distinct element without a separate condition.
- The expected time complexity is O(n).

---
# Problem Screenshot

# Difference Between Highest and Lowest Occurrence

## Problem Statement

Given an array, find the difference between the highest frequency and the lowest frequency among all distinct elements.

If the array contains only one distinct element, return `0`.

### Example 1

**Input:** `arr = [1, 2, 2]`

**Output:** `1`

**Explanation:**
- `1` occurs once.
- `2` occurs twice.
- Highest frequency = 2.
- Lowest frequency = 1.
- Difference = `2 - 1 = 1`.

### Example 2

**Input:** `arr = [4, 4, 4]`

**Output:** `0`

**Explanation:** Only one distinct element exists, so its highest and lowest frequencies are equal.

---

## Submission Screenshot

![Accepted submission screenshot](./images/difference-highest-lowest-occurrence.webp)

---

## Approach

Use a **HashMap** to count the frequency of every distinct element.

1. Traverse the array and update each element's frequency in the HashMap.
2. Traverse the HashMap's frequency values once.
3. During that traversal, update both the maximum and minimum frequencies.
4. Return the difference between them.

This avoids two separate traversals of the frequency values.

---

## Code

```java
class Solution {
    public int findDiff(int[] arr) {
        HashMap<Integer, Integer> map = new HashMap<>();

        for (int num : arr) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }

        int maxfreq = 0;
        int minfreq = Integer.MAX_VALUE;

        for (int freq : map.values()) {
            maxfreq = Math.max(maxfreq, freq);
            minfreq = Math.min(minfreq, freq);
        }

        return maxfreq - minfreq;
    }
}
```

---

## Understanding the Code

### 1. Create the HashMap

```java
HashMap<Integer, Integer> map = new HashMap<>();
```

- **Key:** A distinct array element.
- **Value:** The number of times that element occurs.

### 2. Count Each Element

```java
for (int num : arr) {
    map.put(num, map.getOrDefault(num, 0) + 1);
}
```

`getOrDefault(num, 0)` returns the current frequency of `num`. If the element is not present, it returns `0`. Adding `1` updates its frequency.

For `arr = [1, 2, 2, 3, 3, 3]`, the resulting frequencies are:

| Element | Frequency |
|---|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |

### 3. Find Both Frequency Extremes

```java
int maxfreq = 0;
int minfreq = Integer.MAX_VALUE;

for (int freq : map.values()) {
    maxfreq = Math.max(maxfreq, freq);
    minfreq = Math.min(minfreq, freq);
}
```

Both values are updated during the same traversal:

- `maxfreq` stores the largest frequency found so far.
- `minfreq` stores the smallest frequency found so far.

### 4. Return the Difference

```java
return maxfreq - minfreq;
```

Since `maxfreq` is always greater than or equal to `minfreq`, `Math.abs()` is unnecessary.

---

## Code Flow (Step-by-Step Execution)

Consider:

**Input:** `arr = [1, 2, 2, 3, 3, 3]`

### Step 1: Build the Frequency Map

| Current element | Updated frequency map |
|---:|---|
| 1 | `{1=1}` |
| 2 | `{1=1, 2=1}` |
| 2 | `{1=1, 2=2}` |
| 3 | `{1=1, 2=2, 3=1}` |
| 3 | `{1=1, 2=2, 3=2}` |
| 3 | `{1=1, 2=2, 3=3}` |

### Step 2: Find Maximum and Minimum Together

Initial values:

- `maxfreq = 0`
- `minfreq = Integer.MAX_VALUE`

| Frequency | Updated maxfreq | Updated minfreq |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 1 |
| 3 | 3 | 1 |

Final values:

- `maxfreq = 3`
- `minfreq = 1`

### Step 3: Calculate the Difference

`3 - 1 = 2`

**Output:** `2`

---

## Why This Solution Works

The HashMap records the frequency of every distinct element. The single traversal of `map.values()` examines every recorded frequency and correctly identifies both the maximum and minimum.

Their difference is therefore the required answer. If there is only one distinct element, its frequency is both the maximum and minimum, so the result is `0`.

---

## Time Complexity

- Building the HashMap: **O(n)** expected time.
- Traversing the frequency values: **O(k)** time.

Here, `n` is the array length and `k` is the number of distinct elements.

**Time Complexity: O(n)** expected, because `k ≤ n`.

## Space Complexity

The HashMap stores one entry for each distinct element.

**Space Complexity: O(k)**, where `k` is the number of distinct elements.

---

## Key Takeaways

- Use a HashMap to count frequencies efficiently.
- `getOrDefault()` makes frequency counting concise.
- `Math.max()` and `Math.min()` can track both extremes in one traversal.
- The solution handles a single distinct element without a separate condition.
- The expected time complexity is O(n).

---


## 🔗 Problem Source

<img width="1615" height="816" alt="image" src="https://github.com/user-attachments/assets/82fb0d3a-5fc9-45a1-b8fa-6c487895908f" />


**Platform:** GeeksforGeeks

**Problem:** [Difference Between Highest and Lowest Occurrence](https://www.geeksforgeeks.org/problems/difference-between-highest-and-lowest-occurrence4613/1)
