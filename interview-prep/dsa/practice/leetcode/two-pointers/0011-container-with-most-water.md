# 11. Container With Most Water

- **Platform:** LeetCode
    
- **Difficulty:** Medium
    
- **Topic:** Arrays, Two Pointers
    
- **Pattern:** Opposite-Direction Two Pointers, Greedy
    
- **Status:** Solved
    
- **Language:** JavaScript
    

[LeetCode Problem](https://leetcode.com/problems/container-with-most-water/)

## 1. Problem Understanding

Given an integer array `height`, where each element represents the height of a vertical line, find two lines that together with the x-axis form a container capable of holding the maximum amount of water.

The width of the container is the distance between the two selected indices.

The container's height is determined by the shorter of the two lines.

The goal is to return the maximum possible area.

### Examples

**Example 1**

```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
```

Explanation:

The lines at indices `1` and `8` have heights `8` and `7`.

```
Width  = 8 - 1 = 7
Height = min(8, 7) = 7
Area   = 7 * 7 = 49
```

**Example 2**

```
Input: height = [1,1]
Output: 1
```

Explanation:

```
Width  = 1
Height = min(1, 1) = 1
Area   = 1
```

### Important Observations

- We need two different indices.
    
- The width is the difference between the indices.
    
- The shorter line limits the amount of water the container can hold.
    
- The width decreases whenever either pointer moves inward.
    
- We need to maximize the product of width and limiting height.
    

## 2. Approach

### Opposite-Direction Two Pointers + Greedy

A brute-force solution would check every possible pair of lines and calculate the area.

That requires:

$$  
O(n^2)  
$$

We can improve this using two pointers.

Initialize:

- `left` at the first index.
    
- `right` at the last index.
    

At each iteration:

1. Calculate the width between the pointers.
    
2. Find the shorter height.
    
3. Calculate the current area.
    
4. Update the maximum area if necessary.
    
5. Move the pointer pointing to the shorter line.
    

### Understanding the Area Formula

The area of a container is:

$$  
Area = Width \times Height  
$$

Since water cannot rise above the shorter line:

$$  
Area = (right - left) \times \min(height[left], height[right])  
$$

For example:

```
height = [1, 8, 6, 2, 5, 4, 8, 3, 7];
```

Initially:

```
left = 0
right = 8

width  = 8 - 0 = 8
height = min(1, 7) = 1
area   = 8 * 1 = 8
```

The shorter line is on the left, so we move `left` forward.

### Why Do We Move the Shorter Pointer?

This is the most important part of the algorithm.

Suppose the current container has:

```
Left height  = 3
Right height = 8
Width        = 6
```

The current area is:

$$  
6 \times \min(3,8) = 18  
$$

The left line is the limiting height.

If we move the right pointer inward:

- The width decreases.
    
- The limiting height cannot become greater than `3`, because the left line is still at height `3`.
    

Therefore, the area cannot improve.

But if we move the left pointer inward, we might find a taller line. Even though the width decreases, a greater height could produce a larger area.

This is why we always move the pointer at the shorter line.

**The greedy decision:** Discard the shorter boundary because keeping it cannot produce a better area with any narrower container.

### Visual Walkthrough

Consider:

```
height = [1, 8, 6, 2, 5, 4, 8, 3, 7];
```

Initial state:

```
[1, 8, 6, 2, 5, 4, 8, 3, 7]
 ↑                             ↑
left                          right

Area = min(1, 7) * 8 = 8
```

Move the left pointer because its height is smaller.

```
[1, 8, 6, 2, 5, 4, 8, 3, 7]
    ↑                          ↑
   left                       right

Area = min(8, 7) * 7 = 49
```

Continue evaluating possible containers and updating the maximum area.

The algorithm eventually returns `49`.

## 3. Implementation

### Submitted Solution

```
/**
 * @param {number[]} height
 * @return {number}
 */
var maxArea = function(height) {
    let l = 0;
    let r = height.length - 1;
    let maxArea = 0;

    while (l < r) {
        const w = r - l;
        const h = Math.min(height[l], height[r]);
        const area = h * w;

        if (area > maxArea) maxArea = area;

        if (height[l] > height[r]) r--;
        else l++;
    }

    return maxArea;
};
```

### Implementation Breakdown

**1. Initialize pointers and maximum area**

```
let l = 0;
let r = height.length - 1;
let maxArea = 0;
```

The pointers start at opposite ends of the array.

**2. Calculate width and limiting height**

```
const w = r - l;
const h = Math.min(height[l], height[r]);
```

The width is the distance between the indices.

The shorter line determines the usable height.

**3. Calculate and update the area**

```
const area = h * w;

if (area > maxArea) maxArea = area;
```

Every valid container is evaluated, and we retain the largest area found so far.

**4. Move the shorter pointer**

```
if (height[l] > height[r]) r--;
else l++;
```

If the right line is shorter, move `right`.

Otherwise, move `left`.

When both heights are equal, moving either pointer is valid. Your implementation moves `left`.

**5. Return the maximum area**

```
return maxArea;
```

## 4. Complexity Analysis

Let `n` represent the length of the input array.

### Time Complexity: O(n)

Each iteration moves exactly one pointer inward.

Both pointers traverse the array at most once.

Therefore:

$$  
O(n)  
$$

### Space Complexity: O(1)

Only a fixed number of variables are used:

- `l`
    
- `r`
    
- `maxArea`
    
- `w`
    
- `h`
    
- `area`
    

No additional arrays or data structures are created.

Therefore:

$$  
O(1)  
$$

## 5. Key Takeaways

### Concepts Practiced

- Opposite-direction Two Pointers.
    
- Greedy pointer movement.
    
- Calculating area using width and limiting height.
    
- Understanding why the shorter boundary should be moved.
    
- Reducing a brute-force O(n²) solution to O(n).
    

### Connection to Previous Two Pointers Problems

|Problem|Pointer Movement|
|---|---|
|125. Valid Palindrome|Move both pointers after comparing characters|
|167. Two Sum II|Move based on whether the sum is too small or too large|
|15. 3Sum|Fix one element, then move pointers based on the sum|
|11. Container With Most Water|Move the pointer at the shorter boundary|

The common pattern is starting from opposite ends, but the reason for moving a pointer changes depending on the problem.

### Pattern Recognition

Consider this approach when:

- You need to evaluate pairs of elements from opposite ends.
    
- The distance between indices contributes to the result.
    
- One of the two values limits the result.
    
- You can prove that moving one pointer eliminates possibilities that cannot improve the answer.
    

**Key takeaway:** The shorter line limits the container's area. Moving the taller line only reduces the width without improving that limiting height, so moving the shorter line is the only potentially useful choice.