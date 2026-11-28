# 49. Group Anagrams

- **Platform:** [LeetCode](https://leetcode.com/problems/group-anagrams/)
    
- **Difficulty:** Medium
    
- **Topic:** Arrays, Strings, Hash Map, Sorting
    
- **Pattern:** Grouping by Canonical Key
    
- **Status:** Solved
    
- **Language:** JavaScript
    

---

## Problem

Given an array of strings `strs`, group the anagrams together.

You can return the answer in any order.

An anagram is a word formed by rearranging the letters of another word, using all the original letters exactly once.

## Examples

**Example 1:**

```css
Input: strs = ["eat", "tea", "tan", "ate", "nat", "bat"]

Output: [["bat"], ["nat", "tan"], ["ate", "eat", "tea"]]
```

**Example 2:**

```css
Input: strs = [""]

Output: [[""]]
```

**Example 3:**

```css
Input: strs = ["a"]

Output: [["a"]]
```

## Approach: Hash Map + Sorting

Use a `Map` to group strings that contain the same characters.

The key insight is that anagrams produce the same string when their characters are sorted.

For example:

```css
"eat" -> "aet"
"tea" -> "aet"
"ate" -> "aet"
```

Since all three strings produce the same sorted key, they belong to the same group.

### Steps

1. Initialize an empty `Map` to store anagram groups.
    
2. Iterate through each string in `strs`.
    
3. Split the string into individual characters, sort them, and join them back together to create a key.
    
4. Check whether the key already exists in the map.
    
    - If it doesn't exist, initialize an empty array for that key.
        
5. Add the original string to the corresponding group.
    
6. Return all grouped values from the map.
    

## Solution

```js
/**
 * @param {string[]} strs
 * @return {string[][]}
 */
var groupAnagrams = function(strs) {
    const anagrams = new Map();

    for (let str of strs) {
        const key = str.split("").sort().join("");

        if (!anagrams.has(key)) {
            anagrams.set(key, []);
        }

        anagrams.get(key).push(str);
    }

    return Array.from(anagrams.values());
};
```

## Complexity Analysis

Let:

- `n` be the number of strings.
    
- `k` be the maximum length of a string.
    
- **Time Complexity:** `O(n * k log k)`. Each string is sorted to generate its key, taking `O(k log k)`, and this is repeated for all `n` strings.
    
- **Space Complexity:** `O(n * k)` for storing the grouped strings and their keys.
    

## Key Takeaways

- Anagrams contain exactly the same characters with identical frequencies.
    
- Sorting characters provides a canonical representation of a string.
    
- A Hash Map can group elements efficiently using a common key.
    
- The original strings are preserved as map values, while the sorted strings are only used as keys.
    
- `Map.values()` returns an iterator over the grouped arrays, which can be converted into an array using `Array.from()`.
    

## Learning Notes

The important observation in this problem is that anagrams share the same sorted character sequence.

Instead of comparing every string against every other string, I generate a common key for each string and use that key to group anagrams.

This avoids nested comparisons and makes grouping more efficient.

## References

- [LeetCode - 49. Group Anagrams](https://leetcode.com/problems/group-anagrams/)
    
- [MDN - Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
    
- [MDN - Array.prototype.sort()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)