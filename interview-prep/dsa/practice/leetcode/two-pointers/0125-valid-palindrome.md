# 125. Valid Palindrome

- **Platform:** LeetCode
    
- **Difficulty:** Easy
    
- **Topic:** Strings, Two Pointers
    
- **Status:** Solved
    
- **Language:** JavaScript
    

[LeetCode Problem](https://leetcode.com/problems/valid-palindrome/)

## 1. Problem Understanding

Given a string `s`, determine whether it is a palindrome after:

- Converting all uppercase letters into lowercase.
    
- Removing all non-alphanumeric characters (spaces, punctuation, and symbols).
    

A palindrome reads the same forward and backward.

### Examples

**Example 1**

```
Input: s = "A man, a plan, a canal: Panama"
Output: true
```

After cleaning:

```
amanaplanacanalpanama
```

The cleaned string reads the same in both directions.

**Example 2**

```
Input: s = "race a car"
Output: false
```

After cleaning:

```
raceacar
```

**Example 3**

```
Input: s = " "
Output: true
```

An empty string is considered a palindrome.

### Important Observations

- Uppercase and lowercase characters should be treated equally.
    
- Only letters (`a-z`) and digits (`0-9`) matter.
    
- The comparison should ignore spaces and punctuation.
    
- A string with zero or one valid character is always a palindrome.
    

## 2. Approach

I explored three implementations to understand the difference between using built-in string methods and the Two Pointers pattern.

### Method 1: String Methods

The simplest approach is to normalize the string and compare it with its reversed version.

**Steps:**

1. Convert the string to lowercase.
    
2. Remove all non-alphanumeric characters using a regular expression.
    
3. Reverse the cleaned string.
    
4. Compare the original cleaned string with its reversed version.
    

```js
class Solution {
    /**
     * @param {string} s
     * @return {boolean}
     */
    isPalindrome(s) {
        const cleaned = s.toLowerCase().replace(/[^a-z0-9]/g, '');
        const reversed = cleaned.split('').reverse().join('');

        return cleaned === reversed;
    }
}
```

**Complexity:**

- Time: `O(n)` because cleaning, reversing, and comparing each take linear time.
    
- Space: `O(n)` because new strings and an array are created.
    

**Observation:**

This approach is straightforward and readable, but it creates additional data structures and copies of the string.

### Method 2: Two Pointers + ASCII Character Check

Instead of creating a cleaned and reversed string, we can compare characters directly from both ends.

We maintain two pointers:

- `left` starts at index `0`.
    
- `right` starts at the last index.
    

**Steps:**

1. Move `left` forward until it points to an alphanumeric character.
    
2. Move `right` backward until it points to an alphanumeric character.
    
3. Convert both characters to lowercase and compare them.
    
4. If they differ, return `false`.
    
5. Otherwise, move both pointers toward the center.
    
6. If the pointers meet or cross without finding a mismatch, return `true`.
    

#### Original Implementation

```js
class Solution {
    /**
     * @param {string} s
     * @return {boolean}
     */
    isPalindrome(s) {
        let left = 0;
        let right = s.length - 1;

        while (left < right) {
            while (left < right & !this.isAlphanumeric(s[left])) {
                left++;
            }

            while (left < right & !this.isAlphanumeric(s[right])) {
                right--;
            }

            if (s[left].toLowerCase() !== s[right].toLowerCase()) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }

    // Used Google to understand this helper function.
    isAlphanumeric(char) {
        const code = char.charCodeAt(0);

        return (
            (code >= 48 && code <= 57) ||  // 0-9
            (code >= 65 && code <= 90) ||  // A-Z
            (code >= 97 && code <= 122)    // a-z
        );
    }
}
```

#### Understanding the ASCII Check

Every character has a numeric representation in JavaScript that can be retrieved using `charCodeAt()`.

The helper function checks whether the character belongs to one of these ASCII ranges:

|Character range|ASCII values|
|---|---|
|`0-9`|48-57|
|`A-Z`|65-90|
|`a-z`|97-122|

For example:

```
'A'.charCodeAt(0); // 65
'a'.charCodeAt(0); // 97
'5'.charCodeAt(0); // 53
'@'.charCodeAt(0); // 64
```

This lets us identify valid characters without using a regular expression.

#### Important Correction: `&` vs `&&`

The original implementation uses:

```
while (left < right & !this.isAlphanumeric(s[left]))
```

The correct operator is:

```
while (left < right && !this.isAlphanumeric(s[left]))
```

Both operands in this particular condition are booleans, so bitwise AND (`&`) can produce the expected truth value after numeric coercion.

However:

- `&&` is the logical AND operator.
    
- `&` is the bitwise AND operator.
    
- `&&` short-circuits when the first condition is false.
    
- `&` evaluates both operands.
    

Use `&&` for logical conditions. This is especially important when the second condition involves accessing an array element or calling a function.

**Complexity:**

- Time: `O(n)` because both pointers move toward the center.
    
- Auxiliary space: `O(1)` because we only use a fixed number of variables.
    

### Method 3: Two Pointers + Regular Expression

This approach keeps the same Two Pointers algorithm but replaces the ASCII helper function with a regular expression.

Instead of checking character codes manually, we use:

```
const isAlphanumeric = /^[a-zA-Z0-9]$/;
```

The regular expression matches exactly one alphanumeric ASCII character.

#### Original Implementation

```js
class Solution {
    /**
     * @param {string} s
     * @return {boolean}
     */
    isPalindrome(s) {
        let left = 0;
        let right = s.length - 1;

        const isAlphanumeric = /^[a-zA-Z0-9]$/;

        while (left < right) {
            while (left < right && !isAlphanumeric.test(s[left])) {
                left++;
            }

            while (left < right && !isAlphanumeric.test(s[right])) {
                right--;
            }

            if (s[left].toLowerCase() !== s[right].toLowerCase()) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }
}
```

**Complexity:**

- Time: `O(n)` because each pointer traverses the string at most once.
    
- Auxiliary space: `O(1)` because no additional string or array is created.
    

The regex is reused and does not use the global (`g`) or sticky (`y`) flags, so repeated `.test()` calls do not have the `lastIndex` state issue associated with those flags.

## 3. Implementation Comparison

|Aspect|Method 1|Method 2|Method 3|
|---|---|---|---|
|Technique|Built-in methods|Two Pointers + ASCII|Two Pointers + Regex|
|Time|`O(n)`|`O(n)`|`O(n)`|
|Auxiliary space|`O(n)`|`O(1)`|`O(1)`|
|Creates cleaned string|Yes|No|No|
|Character validation|Regex replacement|ASCII ranges|Regex test|

Methods 2 and 3 use the same underlying algorithm. The difference is only how they identify valid characters.

## 4. Complexity Analysis

Let `n` represent the length of the input string.

### Method 1

- **Time:** `O(n)`
    
- **Space:** `O(n)`
    

The implementation creates a cleaned string, an array through `split()`, and a reversed string.

### Methods 2 and 3

- **Time:** `O(n)`
    
- **Auxiliary Space:** `O(1)`
    

Both pointers move inward. Characters that are skipped are never visited again, so the total traversal remains linear.

The implementations only maintain two pointers and a fixed number of variables.

## 5. Key Takeaways

### Concepts Practiced

- String normalization using `toLowerCase()`.
    
- Removing unwanted characters using regular expressions.
    
- Character validation using ASCII values.
    
- Using regular expressions with `.test()`.
    
- Two Pointers traversal from opposite ends.
    
- Understanding the difference between `&` and `&&`.
    

### What I Learned

1. A problem can have multiple valid implementations with different space requirements.
    
2. Two Pointers can eliminate the need to create a cleaned or reversed copy of a string.
    
3. Both pointers do not necessarily move on every iteration. They can independently skip invalid characters.
    
4. ASCII ranges provide another way to validate characters without regular expressions.
    
5. `&&` should be used for logical conditions rather than `&`.
    

### Important Pattern: Opposite-Direction Two Pointers

The general structure of this approach is:

```js
let left = 0;
let right = arr.length - 1;

while (left < right) {
    // Move pointers based on the problem's conditions.

    // Compare or process the elements.

    left++;
    right--;
}
```

This pattern is useful when a problem involves comparing or processing elements from opposite ends of an array or string.

**Next step:** Practice applying the same pattern to problems involving pairs, reversing, and comparisons without creating additional arrays or strings.