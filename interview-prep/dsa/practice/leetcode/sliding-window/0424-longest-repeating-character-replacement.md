# 424. Longest Repeating Character Replacement

- **Platform:** LeetCode
- **Difficulty:** Medium
- **Topic:** Sliding Window
- **Pattern:** Variable-Size Sliding Window
- **Data Structure:** Frequency Array
- **Status:** Solved
- **Language:** JavaScript

[LeetCode Problem](https://leetcode.com/problems/longest-repeating-character-replacement/)

## 1. Problem Understanding

Given a string `s` consisting of uppercase English letters and an integer `k`, find the length of the longest substring that can be obtained by replacing at most `k` characters with other uppercase English letters.

We need to return the maximum possible length of a substring containing the same character after at most `k` replacements.

### Examples

**Example 1**

```js
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two A's with B's or the two B's with A's.
```

**Example 2**

```js
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Replace the one B in "AABA" with A to get "AAAA".
```

### Important Observations

- We need to find the longest continuous substring.
- The substring does not initially need to contain identical characters.
- We can replace at most `k` characters to make every character in the window identical.
- The character with the highest frequency determines the minimum number of replacements required.

## 2. Approach

### Sliding Window + Frequency Array

We use a variable-size sliding window with two pointers and a frequency array.

The frequency array stores how many times each uppercase character appears in the current window.

Since the input contains only uppercase English letters (`A-Z`), we can use an array of 26 elements instead of a Map.

### Window Validity Condition

The number of replacements required to make every character in the window identical is:

$$
\text{Replacements Required} =
\text{Window Length} - \text{Maximum Character Frequency}
$$

The window is valid when:

$$
\text{Window Length} - \text{maxCount} \leq k
$$

For example:

```js
s = "AABAB";
k = 1;
```

Character frequencies:

| Character | Frequency |
| --------- | --------: |
| A         |         3 |
| B         |         2 |

Window length = 5

Maximum character frequency = 3

Replacements required:

$$
5 - 3 = 2
$$

Since we can only perform one replacement, this window is invalid.

### How It Works

1. Initialize a frequency array of 26 elements with zero.
2. Expand the window by moving the `right` pointer.
3. Convert the current character into an array index using its character code.
4. Increment its frequency.
5. Update `maxCount` with the highest frequency encountered.
6. Check whether the current window requires more than `k` replacements.
7. If it does, decrease the frequency of the character at the left boundary and move `left` forward by one.
8. Continue traversing the string.
9. Return `s.length - left`, which represents the maximum window size maintained by the algorithm.

### Why Use `if` Instead of `while`?

In previous sliding window problems, such as Longest Substring Without Repeating Characters, we used a `while` loop to repeatedly shrink the window until it became valid.

This problem uses a different strategy:

```js
if (right - left + 1 - maxCount > k) {
  count[s.charCodeAt(left) - 65]--;
  left++;
}
```

We only move the left pointer once when the current window becomes invalid.

The reason is that we are tracking the maximum achievable window length rather than requiring every intermediate window to be valid.

The window size either stays the same or increases as the right pointer advances. It never decreases.

This means shrinking repeatedly is unnecessary for determining the maximum length.

### Why Don't We Decrease `maxCount`?

Notice that we update `maxCount` when expanding the window, but we never recalculate or decrease it when removing characters from the left.

This is intentional.

`maxCount` represents the highest character frequency encountered during the traversal, not necessarily the exact highest frequency in the current window.

Keeping this historical maximum avoids scanning the frequency array repeatedly.

Even if the current window becomes temporarily invalid according to this historical value, the algorithm still correctly tracks the maximum achievable window length.

## 3. Implementation

```js
/**
 * @param {string} s
 * @param {number} k
 * @return {number}
 */
const characterReplacement = (s, k) => {
  const count = new Array(26).fill(0);

  let left = 0;
  let maxCount = 0;

  for (let right = 0; right < s.length; right++) {
    const idx = s.charCodeAt(right) - 65;

    count[idx]++;
    maxCount = Math.max(maxCount, count[idx]);

    if (right - left + 1 - maxCount > k) {
      count[s.charCodeAt(left) - 65]--;
      left++;
    }
  }

  return s.length - left;
};
```

## 4. Complexity Analysis

Let `n` be the length of the input string.

### Time Complexity: O(n)

- The right pointer traverses the string once.
- The left pointer moves forward at most `n` times.
- Frequency updates and maximum calculations take constant time.

Therefore:

$$
O(n)
$$

### Space Complexity: O(1)

The frequency array always contains exactly 26 elements because the input consists of uppercase English letters.

Its size does not depend on the input length.

Therefore:

$$
O(1)
$$

## 5. Key Takeaways

- Practiced the variable-size sliding window pattern.
- Used a fixed-size frequency array to track character occurrences.
- Learned how to calculate the number of replacements required using the maximum character frequency.
- Understood why a single-step `if` can replace a repeated `while` loop in maximum-window problems.
- Learned that `maxCount` can intentionally store a historical maximum instead of the exact frequency maximum of the current window.
- Achieved O(n) time complexity and O(1) auxiliary space.

### Important Pattern

For sliding window problems involving character replacement:

1. Expand the window.
2. Maintain character frequencies.
3. Track the maximum character frequency.
4. Calculate the replacements required.
5. Move the left pointer when the replacement limit is exceeded.
6. Track the maximum window size.

This technique is useful when a problem asks for the longest substring that can satisfy a condition after a limited number of modifications.
