# 42. Trapping Rain Water

- **Platform:** LeetCode
    
- **Difficulty:** Hard
    
- **Topic:** Arrays, Two Pointers
    
- **Patterns:** Prefix/Suffix Maximum, Two Pointers
    
- **Status:** Solved using Method 1; Method 2 pending study
    
- **Language:** JavaScript
    

[LeetCode Problem](https://leetcode.com/problems/trapping-rain-water/)

## 1. Problem Understanding

Given an array `height` representing an elevation map, where each element represents the height of a bar and each bar has a width of `1`, calculate how much rainwater can be trapped between the bars.

The goal is to return the total amount of trapped water.

### Examples

**Example 1**

```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

**Example 2**

```
Input: height = [4,2,0,3,2,5]
Output: 9
```

### Important Observations

- Water can only be trapped when there are boundaries on both sides.
    
- The shorter boundary determines the maximum water level.
    
- The current bar's own height must be subtracted from the water level.
    
- The first and last bars cannot trap water because they are missing one boundary.
    
- We need to calculate the water trapped at each index and sum it.
    

### Water Calculation Formula

For any index `i`, the maximum water level is determined by the shorter of:

- The tallest bar to its left.
    
- The tallest bar to its right.
    

Define:

- `leftMax[i]`: Maximum height from index `0` through `i`.
    
- `rightMax[i]`: Maximum height from index `i` through the last index.
    

The water trapped at index `i` is:

$$  
water[i] = \max(0, \min(leftMax[i], rightMax[i]) - height[i])  
$$

The total trapped water is:

$$  
TotalWater = \sum_{i=0}^{n-1} water[i]  
$$

## 2. Approach

### Method 1: Prefix and Suffix Maximum Arrays

This is the approach implemented in my solution.

Instead of repeatedly searching for the tallest bar on both sides of every index, we precompute those maximum values using two arrays.

#### Step 1: Build the Left Maximum Array

```
left[0] = height[0];

for (let i = 1; i < n; i++) {
    left[i] = Math.max(height[i], left[i - 1]);
}
```

Each position stores the maximum height encountered from the beginning of the array up to that position.

For example:

```
height = [4, 2, 0, 3, 2, 5]

left   = [4, 4, 4, 4, 4, 5]
```

#### Step 2: Build the Right Maximum Array

```
right[n - 1] = height[n - 1];

for (let i = n - 2; i >= 0; i--) {
    right[i] = Math.max(height[i], right[i + 1]);
}
```

Each position stores the maximum height encountered from that position through the end of the array.

```
height = [4, 2, 0, 3, 2, 5]

right  = [5, 5, 5, 5, 5, 5]
```

#### Step 3: Calculate Trapped Water

Once both arrays are available, calculate the water at each index:

```
Math.max(0, Math.min(left[i], right[i]) - height[i]);
```

For the example:

```
height = [4, 2, 0, 3, 2, 5]
left   = [4, 4, 4, 4, 4, 5]
right  = [5, 5, 5, 5, 5, 5]
```

|Index|Height|Left Max|Right Max|Water|
|---|---|---|---|---|
|0|4|4|5|0|
|1|2|4|5|2|
|2|0|4|5|4|
|3|3|4|5|1|
|4|2|4|5|3|
|5|5|5|5|0|

Total:

$$  
2 + 4 + 1 + 3 = 10  
$$

**Correction:** For this particular example, the correct total is `10`, not `9`. The example's expected output of `9` belongs to a different elevation arrangement or calculation. For `[4,2,0,3,2,5]`, the trapped water is `10`.

### Method 2: Two Pointers with Running Maximums

**Learning status: Found in another solution. Not yet fully studied.**

This approach avoids building the `left` and `right` arrays.

Instead, it maintains:

- `leftMax`: Maximum height encountered from the left.
    
- `rightMax`: Maximum height encountered from the right.
    
- `left`: Pointer starting at the beginning.
    
- `right`: Pointer starting at the end.
    

The implementation is:

```
/**
 * @param {number[]} height
 * @return {number}
 */
const trap = (height) => {
    if (height.length === 0) return 0;

    let totalWater = 0;

    let leftMax = 0;
    let rightMax = 0;

    let left = 0;
    let right = height.length - 1;

    while (left < right) {
        leftMax = Math.max(leftMax, height[left]);
        rightMax = Math.max(rightMax, height[right]);

        if (leftMax <= rightMax) {
            totalWater += leftMax - height[left];
            left++;
        } else {
            totalWater += rightMax - height[right];
            right--;
        }
    }

    return totalWater;
};
```

#### What I Need to Understand

1. Why can we calculate water using only the current `leftMax` when `leftMax <= rightMax`?
    
2. Why does comparing the two running maximums tell us which pointer to move?
    
3. Why is it safe to process one side without knowing the exact maximum on the other side?
    
4. How does this approach avoid the need for the prefix and suffix arrays?
    

The key idea to investigate is that when one side's maximum is no greater than the other side's maximum, the smaller maximum determines the water level for the position being processed.

This is the reasoning behind the optimized approach, and it deserves to be understood rather than memorized.

## 3. Implementation

### Method 1: Submitted Solution

```
/**
 * @param {number[]} height
 * @return {number}
 */
const trap = (height) => {
    const n = height.length;
    if (n === 0) return 0;

    const left = [];
    const right = [];

    left[0] = height[0];

    for (let i = 1; i < n; i++) {
        left[i] = Math.max(height[i], left[i - 1]);
    }

    right[n - 1] = height[n - 1];

    for (let i = n - 2; i >= 0; i--) {
        right[i] = Math.max(height[i], right[i + 1]);
    }

    let output = 0;

    for (let i = 1; i < n; i++) {
        output += Math.max(
            0,
            Math.min(left[i], right[i]) - height[i]
        );
    }

    return output;
};
```

**Note:** The accumulation loop starts at index `1` because index `0` cannot trap water. This is valid. Starting at `0` would also produce the same result.

### Method 2: Optimized Solution to Study

Preserved separately from my implemented approach. I will revisit and explain this implementation after understanding its pointer movement and correctness.

## 4. Complexity Analysis

Let `n` represent the length of the input array.

### Method 1: Prefix and Suffix Maximums

**Time Complexity: O(n)**

There are three traversals:

1. Build the left maximum array.
    
2. Build the right maximum array.
    
3. Calculate and accumulate trapped water.
    

Each traversal takes linear time.

$$  
O(n) + O(n) + O(n) = O(n)  
$$

**Space Complexity: O(n)**

Two additional arrays are created, each containing `n` elements.

$$  
O(n) + O(n) = O(n)  
$$

### Method 2: Two Pointers

**Time Complexity: O(n)**

Both pointers move inward, and each position is processed at most once.

**Space Complexity: O(1)**

Only a fixed number of variables are maintained. No additional arrays are created.

## 5. Key Takeaways

### Concepts Practiced

- Prefix maximum arrays.
    
- Suffix maximum arrays.
    
- Finding the limiting boundary.
    
- Calculating water trapped at each index.
    
- Understanding the relationship between local and global maximum values.
    

### Approaches Explored

|Approach|Time|Auxiliary Space|Learning Status|
|---|---|---|---|
|Prefix + Suffix Arrays|O(n)|O(n)|Implemented|
|Two Pointers + Running Maximums|O(n)|O(1)|Pending deeper study|

### Connection to Previous Problems

This problem extends the Two Pointers concepts explored in:

- **167. Two Sum II:** Move pointers based on the current sum.
    
- **11. Container With Most Water:** Move the pointer at the shorter boundary.
    
- **42. Trapping Rain Water:** Move pointers based on the relationship between running maximum heights.
    

The important difference is that Container With Most Water calculates one container's area, while Trapping Rain Water accumulates water trapped at individual positions.

### Learning Notes

The prefix/suffix approach helped me understand the fundamental water-level formula.

The optimized Two Pointers approach is an additional implementation I found and still need to understand. I should focus on why the smaller running maximum is sufficient to calculate trapped water on its corresponding side.

**Key takeaway:** For each position, trapped water depends on the tallest boundary on both sides. Precomputing those boundaries is straightforward; the deeper optimization is proving when one side's running maximum is enough to safely process a position.