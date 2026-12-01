# 167. Two Sum II - Input Array Is Sorted

- **Platform:** LeetCode
    
- **Difficulty:** Medium
    
- **Topic:** Arrays, Two Pointers
    
- **Pattern:** Opposite-Direction Two Pointers
    
- **Status:** Solved
    
- **Language:** JavaScript
    

[LeetCode Problem](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

## 1. Problem Understanding

Given a **1-indexed**, non-decreasing sorted array of integers `numbers` and an integer `target`, find two numbers whose sum equals the target.

Return the indices of those two numbers as an array:

```
[index1, index2]
```

Important conditions:

- The array is sorted in non-decreasing order.
    
- Exactly one valid solution exists.
    
- The same element cannot be used twice.
    
- The returned indices must be 1-indexed, not 0-indexed.
    
- The solution should use constant extra space.
    

### Examples

**Example 1**

```css
Input: numbers = [2, 7, 11, 15], target = 9
Output: [1, 2]

Explanation:
numbers[0] + numbers[1] = 2 + 7 = 9
```

**Example 2**

```css
Input: numbers = [2, 3, 4], target = 6
Output: [1, 3]

Explanation:
numbers[0] + numbers[2] = 2 + 4 = 6
```

**Example 3**

```css
Input: numbers = [-1, 0], target = -1
Output: [1, 2]
```

## 2. Approach

### Two Pointers: Opposite Direction

Since the array is already sorted, we can use two pointers instead of checking every possible pair.

Initialize:

- `left` at the beginning of the array.
    
- `right` at the end of the array.
    

Calculate the sum of the values at both pointers.

There are three possible situations:

1. **Sum equals target:** We found the required pair. Return their indices.
    
2. **Sum is smaller than target:** Move `left` forward to get a larger value.
    
3. **Sum is greater than target:** Move `right` backward to get a smaller value.
    

Continue until the pointers meet.

### Visual Walkthrough

Consider:

```css
numbers = [2, 7, 11, 15];
target = 9;
```

Initially:

```css
[2, 7, 11, 15]
 ↑           ↑
left        right

sum = 2 + 15 = 17
```

The sum is greater than the target, so move `right` backward.

```css
[2, 7, 11, 15]
 ↑      ↑
left   right

sum = 2 + 11 = 13
```

Still greater than the target. Move `right` backward again.

```css
[2, 7, 11, 15]
 ↑  ↑
left right

sum = 2 + 7 = 9
```

The sum equals the target. Return:

```css
[1, 2]
```

Remember that the problem expects 1-based indices, which is why the implementation adds `1` to both pointer positions.

### Why Does Moving the Pointers Work?

The sorted property is what makes this approach possible.

- Moving `left` to the right gives us an equal or larger value.
    
- Moving `right` to the left gives us an equal or smaller value.
    

Therefore:

- If the sum is too small, reducing the right-side value cannot help. We need to increase the left-side value.
    
- If the sum is too large, increasing the left-side value cannot help. We need to decrease the right-side value.
    

This lets us eliminate possibilities without checking every pair.

## 3. Implementation

### Submitted Solution

```js
/**
 * @param {number[]} numbers
 * @param {number} target
 * @return {number[]}
 */
var twoSum = function(numbers, target) {
    let l = 0;
    let r = numbers.length - 1;

    while (l < r) {
        const sum = numbers[l] + numbers[r];

        if (sum === target) return [l + 1, r + 1];

        if (sum < target) l++;
        else r--;
    }
};
```

### Implementation Breakdown

**1. Initialize pointers**

```css
let l = 0;
let r = numbers.length - 1;
```

The pointers start at opposite ends of the sorted array.

**2. Continue while pointers haven't met**

```css
while (l < r)
```

This ensures we never use the same element twice.

**3. Calculate the current sum**

```css
const sum = numbers[l] + numbers[r];
```

**4. Compare the sum with the target**

```css
if (sum === target) return [l + 1, r + 1];

if (sum < target) l++;
else r--;
```

The pointer movement is determined by the sorted order.

**5. Return the required indices**

```css
[l + 1, r + 1]
```

JavaScript arrays use zero-based indexing, but this problem requires one-based indexing.

The problem guarantees exactly one solution, so no additional fallback return is required for valid inputs.

## 4. Complexity Analysis

Let `n` represent the length of the input array.

### Time Complexity: O(n)

Each iteration moves either the left pointer forward or the right pointer backward.

Neither pointer moves backward or revisits an earlier position.

In the worst case, the pointers traverse the array until they meet.

Therefore:

$$  
O(n)  
$$

### Space Complexity: O(1)

Only two pointers and one temporary variable are used.

No additional data structure is created.

Therefore:

$$  
O(1)  
$$

## 5. Key Takeaways

### Concepts Practiced

- Opposite-direction Two Pointers.
    
- Using sorted order to eliminate unnecessary comparisons.
    
- Understanding when to move the left or right pointer.
    
- Working with 1-based versus 0-based indexing.
    
- Optimizing pair searches from nested loops to linear time.
    

### Connection to LeetCode 1: Two Sum

Both problems ask us to find two numbers that add up to a target, but their constraints lead to different approaches.

|Aspect|Two Sum (1)|Two Sum II (167)|
|---|---|---|
|Input|Unsorted array|Sorted array|
|Common approach|Hash Map|Two Pointers|
|Time complexity|O(n)|O(n)|
|Auxiliary space|O(n)|O(1)|
|Pointer movement|Not applicable|Based on current sum|

The important lesson is that input constraints can change the optimal algorithm.

### Pattern Recognition

Consider Two Pointers when:

- The input is sorted.
    
- You need to find a pair satisfying a condition.
    
- You need to compare elements from opposite ends.
    
- You can eliminate possible candidates based on the current values.
    

**Key takeaway:** A sorted array provides useful information. Instead of checking every pair, use that ordering to make informed pointer movements and solve the problem in linear time.