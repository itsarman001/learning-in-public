# 3. Longest Substring Without Repeating Characters

- **Platform:** LeetCode
- **Difficulty:** Medium
- **Topic:** Sliding Window
- **Pattern:** Variable-Size Sliding Window
- **Data Structure:** Set
- **Status:** Solved
- **Language:** JavaScript

[LeetCode Problem](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

## 1. Problem Understanding

Given a string `s`, find the length of the longest substring that contains no repeating characters.

A substring must contain consecutive characters from the original string.

We need to return the maximum length, not the substring itself.

### Examples

**Example 1**

```js
Input: s = "abcabcbb"
Output: 3
Explanation: "abc" is the longest substring without repeating characters.
```

**Example 2**

```js
Input: s = "bbbbb"
Output: 1
Explanation: "b" is the longest valid substring.
```

**Example 3**

```js
Input: s = "pwwkew"
Output: 3
Explanation: "wke" is the longest valid substring.
```

### Important Observations

- Characters inside the current substring must be unique.
- The substring must be continuous.
- When a duplicate character appears, we need to shrink the current window until it becomes valid again.
- We need to track the maximum valid window length throughout the traversal.

## 2. Approach

### Sliding Window + Set

We can solve this using a variable-size sliding window with two pointers and a Set.

The Set keeps track of the characters currently present in the window. Since a Set stores unique values, it allows us to efficiently check whether a character already exists.

We maintain two pointers:

- `l`: Left boundary of the window.
- `r`: Right boundary of the window.

We also maintain:

- `chars`: Set containing characters in the current window.
- `output`: Maximum valid window length found so far.

### How It Works

1. Initialize an empty Set and both window boundaries.
2. Move the right pointer through the string.
3. Check whether the current character already exists in the Set.
4. If it exists, shrink the window from the left by deleting characters and moving `l` forward until the duplicate is removed.
5. Add the current character to the Set.
6. Calculate the current window length using `r - l + 1`.
7. Update the maximum length.
8. Continue until the entire string has been traversed.

### Example Walkthrough

Consider:

```js
s = "abcabcbb";
```

| Right Character | Action                      | Current Window | Maximum Length |
| --------------- | --------------------------- | -------------- | -------------- |
| `a`             | Add `a`                     | `a`            | 1              |
| `b`             | Add `b`                     | `ab`           | 2              |
| `c`             | Add `c`                     | `abc`          | 3              |
| `a`             | Remove old `a`, add new `a` | `bca`          | 3              |
| `b`             | Remove old `b`, add new `b` | `cab`          | 3              |
| `c`             | Remove old `c`, add new `c` | `abc`          | 3              |
| `b`             | Shrink and add `b`          | `cb`           | 3              |
| `b`             | Remove old `b`, add new `b` | `b`            | 3              |

**Result:** `3`

## 3. Implementation

```js
/**
 * @param {string} s
 * @return {number}
 */
const lengthOfLongestSubstring = (s) => {
  const chars = new Set();

  let l = 0;
  let output = 0;

  for (let r = 0; r < s.length; r++) {
    while (chars.has(s[r])) {
      chars.delete(s[l]);
      l++;
    }

    chars.add(s[r]);
    output = Math.max(output, r - l + 1);
  }

  return output;
};
```

## 4. Complexity Analysis

Let `n` be the length of the input string.

### Time Complexity: O(n)

Although there is a nested `while` loop, the overall time complexity is linear.

- The right pointer visits each character once.
- The left pointer only moves forward.
- Each character is added to and removed from the Set at most once.

Therefore, the total number of pointer movements and Set operations is proportional to `n`.

### Space Complexity: O(min(n, k))

The Set stores only the characters currently present in the window.

- At most `n` characters can be stored.
- If the input uses a limited character set of size `k`, the Set cannot contain more than `k` distinct characters.

## 5. Key Takeaways

- Practiced the variable-size sliding window pattern.
- Used a Set to maintain unique characters inside the current window.
- Understood when to expand and shrink a sliding window.
- Learned why a nested `while` loop does not necessarily result in O(n²) complexity.
- Both pointers move only forward, keeping the overall algorithm linear.

### Important Pattern

The general variable-size sliding window workflow:

1. Expand the window using the right pointer.
2. Check whether the current window violates the required condition.
3. Shrink the window from the left until it becomes valid.
4. Update the result using the current valid window.

This pattern is useful for substring and subarray problems where the window must satisfy a particular constraint.
