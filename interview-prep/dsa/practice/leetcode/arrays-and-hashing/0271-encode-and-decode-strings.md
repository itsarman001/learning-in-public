# 271. Encode and Decode Strings

- **Platform:** [LeetCode](https://leetcode.com/problems/encode-and-decode-strings/)
    
- **Difficulty:** Medium
    
- **Topic:** Arrays, Strings
    
- **Pattern:** String Encoding and Decoding
    
- **Status:** Solved
    
- **Language:** JavaScript
    

---

## Problem

Design an algorithm to encode a list of strings into a single string and decode that string back into the original list of strings.

Implement two functions:

- `encode(strs)`: Converts an array of strings into a single string.
    
- `decode(str)`: Reconstructs the original array of strings from the encoded string.
    

The encoded string must be reversible, meaning decoding it should return the original array without losing any information.

## Examples

**Example 1:**

```css
Input: ["Hello", "World"]
Output: ["Hello", "World"]
```

**Example 2:**

```css
Input: [""]
Output: [""]
```

**Example 3:**

```css
Input: ["", "hello", ""]
Output: ["", "hello", ""]
```

## Approach: Delimiter-Based Encoding

Use a special delimiter to separate individual strings when encoding and split the encoded string using the same delimiter when decoding.

The delimiter is generated using `String.fromCharCode(257)`.

### Encoding

1. Initialize an empty string to store the encoded result.
    
2. Generate a delimiter using `String.fromCharCode(257)`.
    
3. Iterate through the input array.
    
4. Append the delimiter followed by each string to the encoded result.
    
5. Return the encoded string.
    

### Decoding

1. Generate the same delimiter used during encoding.
    
2. Split the encoded string using that delimiter.
    
3. Remove the first empty element created by the leading delimiter.
    
4. Return the remaining elements as the original string array.
    

## Solution

```js
/**
 * @param {string[]} strs
 * @returns {string}
 */
var encode = function(strs) {
    let encodedStr = "";
    const splitor = String.fromCharCode(257);

    for (let str of strs) {
        encodedStr += `${splitor}${str}`;
    }

    return encodedStr;
};

/**
 * @param {string} str
 * @returns {string[]}
 */
var decode = function(str) {
    const splitor = String.fromCharCode(257);

    return str.split(splitor).slice(1);
};
```

## Complexity Analysis

Let:

- `n` be the number of strings.
    
- `L` be the total number of characters across all input strings.
    
- **Time Complexity:** `O(L + n)` for encoding and decoding, assuming efficient string construction and splitting. String concatenation can have additional implementation-dependent costs.
    
- **Space Complexity:** `O(L + n)` for the encoded string and the decoded array of strings.
    

## Key Takeaways

- Encoding and decoding must be reversible.
    
- A consistent delimiter can separate strings without needing to store their individual lengths.
    
- `String.fromCharCode()` generates a character from a UTF-16 code unit.
    
- `String.prototype.split()` separates a string using a specified delimiter.
    
- `slice(1)` removes the initial empty element created by the leading delimiter.
    
- Edge cases such as empty strings and empty arrays should be considered.
    

## Learning Notes

The main idea is to use a special delimiter to distinguish individual strings in the encoded result.

By adding the delimiter before every string, decoding becomes straightforward: split using the same delimiter and remove the first empty element.

This approach relies on the delimiter not appearing in the original strings.

## References

- [LeetCode - 271. Encode and Decode Strings](https://leetcode.com/problems/encode-and-decode-strings/)
    
- [MDN - String.fromCharCode()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode)
    
- [MDN - String.prototype.split()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split)