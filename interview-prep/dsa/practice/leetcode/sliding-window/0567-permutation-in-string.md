# 567. Permutation in String

- **Platform:** LeetCode
- **Difficulty:** Medium
- **Topic:** Sliding Window
- **Pattern:** Fixed-Size Sliding Window
- **Data Structure:** Frequency Object
- **Status:** Solved
- **Language:** JavaScript

[LeetCode Problem](https://leetcode.com/problems/permutation-in-string/)

## 1. Problem Understanding

Given two strings `s1` and `s2`, return `true` if `s2` contains a permutation of `s1`. Otherwise, return `false`.

A permutation contains exactly the same characters with the same frequencies, but the characters can appear in a different order.

We need to determine whether any substring of `s2` is a permutation of `s1`.

### Examples

**Example 1**

```js
Input: s1 = "ab", s2 = "eidbaooo"
Output: true
Explanation: The substring "ba" is a permutation of "ab".
```

**Example 2**

```js
Input: s1 = "ab", s2 = "eidboaoo"
Output: false
Explanation: No substring of s2 is a permutation of s1.
```

### Important Observations

- A permutation must contain exactly the same characters and frequencies as `s1`.
- The order of characters does not matter.
- The substring length must always equal `s1.length`.
- If `s1` is longer than `s2`, a permutation is impossible.
- We can use character frequencies instead of generating permutations or sorting every substring.

## 2. Approach

### Fixed-Size Sliding Window + Frequency Counting

We use a fixed-size sliding window to examine substrings of `s2` whose length equals `s1.length`.

First, we build a frequency object containing the required character counts from `s1`.

Then, as we traverse `s2`, we maintain the current window and update the frequency counts.

We also use two variables:

- `matched`: Number of distinct required characters whose remaining frequency has reached zero.
- `reqChar`: Total number of distinct characters required by `s1`.

When `matched === reqChar`, every distinct character has reached its required frequency within the current window. Because the window never exceeds the length of `s1`, this means the window contains a valid permutation.

### How It Works

1. If `s1` is longer than `s2`, immediately return `false`.
2. Build a frequency object (`need`) containing the character counts from `s1`.
3. Initialize `left` and `matched` to zero.
4. Calculate `reqChar` using the number of distinct characters in `need`.
5. Expand the window by moving the `right` pointer.
6. If the current character exists in `need`, decrement its remaining frequency.
7. When its remaining frequency reaches zero, increment `matched`.
8. If all required distinct characters are matched, return `true`.
9. When the window reaches `s1.length`, remove the leftmost character and update its frequency.
10. If removing that character makes a previously matched requirement incomplete, decrement `matched`.
11. Continue until the entire string has been traversed.

### Example Walkthrough

Consider:

```js
s1 = "ab";
s2 = "eidbaooo";
```

Required frequencies:

```js
need = {
  a: 1,
  b: 1,
};
```

There are two distinct required characters:

```js
reqChar = 2;
```

The window size is always 2.

| Window | Action                         | Matched | Result        |
| ------ | ------------------------------ | ------: | ------------- |
| `ei`   | Neither character is required  |       0 | Continue      |
| `id`   | No required characters matched |       0 | Continue      |
| `db`   | `b` is matched                 |       1 | Continue      |
| `ba`   | Both `b` and `a` are matched   |       2 | Return `true` |

The substring `"ba"` contains the same character frequencies as `"ab"`, so it is a valid permutation.

### Understanding `matched` and `reqChar`

These variables help avoid comparing entire frequency objects for every window.

- `reqChar` represents the number of distinct characters required.
- `matched` represents how many of those characters currently have their required frequency satisfied.

For example:

```js
s1 = "aabc";
```

The frequency object is:

```js
need = {
  a: 2,
  b: 1,
  c: 1,
};
```

Therefore:

```js
reqChar = 3;
```

We need all three distinct character requirements to be satisfied, not just three individual characters.

A character is considered matched only when its remaining frequency becomes exactly zero.

## 3. Implementation

```js
/**
 * @param {string} s1
 * @param {string} s2
 * @return {boolean}
 */
var checkInclusion = function (s1, s2) {
  if (s1.length > s2.length) return false;

  const need = {};

  for (let char of s1) {
    need[char] = (need[char] || 0) + 1;
  }

  let left = 0;
  let matched = 0;
  const reqChar = Object.keys(need).length;

  for (let right = 0; right < s2.length; right++) {
    const rightChar = s2[right];

    if (rightChar in need) {
      need[rightChar]--;

      if (need[rightChar] === 0) matched++;
    }

    if (matched === reqChar) return true;

    if (s1.length === right - left + 1) {
      const leftChar = s2[left];

      if (leftChar in need) {
        if (need[leftChar] === 0) matched--;
        need[leftChar]++;
      }

      left++;
    }
  }

  return false;
};
```

## 4. Complexity Analysis

Let:

- `n` = length of `s1`
- `m` = length of `s2`
- `k` = number of distinct characters in `s1`

### Time Complexity: O(n + m)

- Building the frequency object takes O(n).
- `Object.keys(need)` takes O(k).
- Traversing `s2` takes O(m).
- Each character is processed with constant-time frequency updates and checks.

Since `k` cannot exceed `n`, the overall time complexity is:

$$
O(n + m)
$$

### Space Complexity: O(k)

The frequency object stores only the distinct characters from `s1`.

Therefore:

$$
O(k)
$$

## 5. Key Takeaways

- Practiced the fixed-size sliding window pattern.
- Used frequency counting to compare character distributions without sorting substrings.
- Learned how to track matched character requirements using `matched` and `reqChar`.
- Understood how to add a new character to the window and remove the leftmost character when the window reaches its required size.
- Used the frequency object to avoid repeatedly comparing entire character distributions.
- Achieved linear time complexity.

### Important Pattern

For permutation and anagram substring problems:

1. Build the required character frequencies.
2. Maintain a window of the required length.
3. Update frequencies when characters enter and leave the window.
4. Track how many character requirements are satisfied.
5. Return when all requirements are satisfied.

This pattern is useful for problems involving permutations, anagrams, and fixed-length substring matching.
