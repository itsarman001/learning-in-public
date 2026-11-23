- **Platform:** [LeetCode](https://leetcode.com/problems/top-k-frequent-elements/)
- **Difficulty:** Medium
- **Topic:** Arrays, Hash Map, Bucket Sort
- **Status:** Solved
- **Language:** JavaScript

---

## Problem

Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

You may return the answer in any order.

## Examples

**Example 1:**

```javascript
Input: ((nums = [1, 1, 1, 2, 2, 3]), (k = 2));
Output: [1, 2];
```

**Example 2:**

```javascript
Input: ((nums = [1]), (k = 1));
Output: [1];
```

## Submission 0: Hash Map + Sorting

### Approach

Use a `Map` to count the frequency of each number, then sort the entries based on their frequency in descending order.

1. Initialize an empty `Map` to store number frequencies.
2. Iterate through `nums` and count the occurrences of each number.
3. Convert the map entries into an array.
4. Sort the entries by frequency in descending order.
5. Extract the numbers from the sorted entries.
6. Return the first `k` elements.

### Solution

```javascript
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} k
   * @return {number[]}
   */
  topKFrequent(nums, k) {
    const freq = new Map();

    for (let num of nums) {
      freq.set(num, (freq.get(num) || 0) + 1);
    }

    const freqEntries = [...freq];

    freqEntries.sort((a, b) => b[1] - a[1]);

    const sortedArray = freqEntries.map(([value, freq]) => value);

    return sortedArray.slice(0, k);
  }
}
```

### Complexity Analysis

Let:

- `n` be the length of the input array.
- `m` be the number of distinct elements.

- **Time Complexity:** `O(n + m log m)`. Building the frequency map takes `O(n)`, and sorting the distinct elements takes `O(m log m)`.
- **Space Complexity:** `O(m)` auxiliary space for the frequency map and sorted entries.

---

## Submission 1: Hash Map + Bucket Sort

### Approach

Instead of sorting the elements by frequency, use Bucket Sort to group numbers based on their frequencies.

Since an element cannot appear more than `n` times, create an array of `n + 1` buckets, where each index represents a possible frequency.

1. Initialize an empty `Map` to count the frequency of each number.
2. Iterate through `nums` and calculate the frequency of each number.
3. Create a bucket array of length `n + 1`.
4. Iterate through the frequency map and place each number into the bucket corresponding to its frequency.
5. Traverse the buckets from highest frequency to lowest frequency.
6. Add numbers to the result until `k` elements have been collected.
7. Return the result.

### Solution

```javascript
class Solution {
  /**
   * @param {number[]} nums
   * @param {number} k
   * @return {number[]}
   */
  topKFrequent(nums, k) {
    const freq = new Map();

    for (let num of nums) {
      freq.set(num, (freq.get(num) || 0) + 1);
    }

    const buckets = Array.from({ length: nums.length + 1 }, () => []);

    for (let [num, count] of freq) {
      buckets[count].push(num);
    }

    const result = [];

    for (let i = buckets.length - 1; i >= 0; i--) {
      for (let num of buckets[i]) {
        result.push(num);

        if (result.length === k) return result;
      }
    }

    return result;
  }
}
```

### Complexity Analysis

Let `n` be the length of the input array.

- **Time Complexity:** `O(n)`. Building the frequency map, creating the buckets, distributing elements, and traversing the buckets all take linear time.
- **Space Complexity:** `O(n)`. The frequency map and bucket array require additional space proportional to the input size.

---

## Comparison

| Approach               | Time Complexity  | Space Complexity |
| ---------------------- | ---------------- | ---------------- |
| Hash Map + Sorting     | `O(n + m log m)` | `O(m)`           |
| Hash Map + Bucket Sort | `O(n)`           | `O(n)`           |

Here, `m` represents the number of distinct elements and `m ≤ n`.

## Key Takeaways

- A `Map` is useful for counting the frequency of elements.
- Sorting provides a straightforward way to find the most frequent elements.
- Bucket Sort can eliminate the need for comparison-based sorting when the possible frequency range is known.
- The frequency of an element can never exceed the length of the input array.
- Traversing buckets in reverse order allows us to process the highest frequencies first.
- Returning early once `k` elements are collected avoids unnecessary traversal.

## Learning Notes

Initially, I solved the problem using a frequency map followed by sorting.

After reviewing the approach, I explored Bucket Sort as an optimization. Instead of sorting all distinct elements, I grouped them by frequency and traversed the buckets from highest to lowest frequency.

This reduced the time complexity from `O(n + m log m)` to `O(n)`.

## References

- [LeetCode - 347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
- [MDN - Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
