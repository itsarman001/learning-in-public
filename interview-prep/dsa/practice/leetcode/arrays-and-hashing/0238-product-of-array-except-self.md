# 238. Product of Array Except Self

- **Platform:** LeetCode
    
- **Difficulty:** Medium
    
- **Topic:** Arrays
    
- **Pattern:** Prefix and Suffix Products
    
- **Language:** JavaScript
    
- **Status:** Solved
    
- **Problem:** [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
    

## 1. Problem Understanding

Given an integer array `nums`, return an array `answer` where each element contains the product of all elements in the original array except the element at the same index.

The product of all elements except the current one can be represented as:

$$  
answer[i] = \prod_{j \ne i} nums[j]  
$$

### Important Constraints

- Division is not allowed.
    
- The optimal solution should run in O(n) time.
    
- The output array does not count as extra space for the usual auxiliary-space requirement.
    

### Example

```css
Input:  [1, 2, 3, 4]
Output: [24, 12, 8, 6]
```

Explanation:

- `answer[0] = 2 * 3 * 4 = 24`
    
- `answer[1] = 1 * 3 * 4 = 12`
    
- `answer[2] = 1 * 2 * 4 = 8`
    
- `answer[3] = 1 * 2 * 3 = 6`
    

## 2. Approach

I explored three approaches while solving this problem.

### Approach 1: Brute Force

The initial approach calculates the product independently for every index.

For each element:

1. Initialize a product variable with `1`.
    
2. Iterate through the entire array.
    
3. Skip the current index.
    
4. Multiply all remaining elements.
    
5. Store the result.
    

#### Implementation

```js
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const productOfArrayExceptSelf = (nums) => {
  const answer = [];

  for (let i = 0; i < nums.length; i++) {
    let product = 1;

    for (let j = 0; j < nums.length; j++) {
      if (i !== j) product *= nums[j];
    }

    answer.push(product);
  }

  return answer;
};
```

#### Complexity Analysis

- **Time Complexity:** O(n²)
    
- **Auxiliary Space:** O(1), excluding the output array.
    

The approach is logically correct, but it repeatedly calculates products that could be reused. This becomes inefficient for larger arrays and eventually results in Time Limit Exceeded.

### Approach 2: Prefix and Suffix Arrays

The key observation is that the product of all elements except the current element can be calculated by multiplying:

- The product of all elements to its left.
    
- The product of all elements to its right.
    

$$  
answer[i] = prefix[i] \times suffix[i]  
$$

Where:

- `prefix[i]` stores the product of elements before index `i`.
    
- `suffix[i]` stores the product of elements after index `i`.
    

#### Example

For the input:

```css
nums = [1, 2, 3, 4]
```

Prefix products:

```css
prefix = [1, 1, 2, 6]
```

Suffix products:

```css
suffix = [24, 12, 4, 1]
```

Multiplying both arrays element by element:

```css
answer = [24, 12, 8, 6]
```

#### Implementation

```js
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const productOfArrayExceptSelf = (nums) => {
  const n = nums.length;

  const prefix = [];
  const suffix = [];

  let product = 1;

  for (let i = 0; i < n; i++) {
    prefix[i] = product;
    product *= nums[i];
  }

  product = 1;

  for (let i = n - 1; i >= 0; i--) {
    suffix[i] = product;
    product *= nums[i];
  }

  const answer = [];

  for (let i = 0; i < n; i++) {
    answer[i] = prefix[i] * suffix[i];
  }

  return answer;
};
```

#### Understanding the Prefix Loop

```js
let product = 1;

for (let i = 0; i < n; i++) {
  prefix[i] = product;
  product *= nums[i];
}
```

The order of operations matters:

1. Store the current product in `prefix[i]`.
    
2. Multiply the current element into the running product.
    

This ensures that `prefix[i]` contains only the elements before the current index.

#### Understanding the Suffix Loop

```js
product = 1;

for (let i = n - 1; i >= 0; i--) {
  suffix[i] = product;
  product *= nums[i];
}
```

This follows the same logic, but traverses the array from right to left.

The running product contains the product of elements to the right of the current index.

#### Complexity Analysis

- **Time Complexity:** O(n)
    
- **Auxiliary Space:** O(n) for the prefix and suffix arrays.
    
- **Output Space:** O(n).
    

This approach achieves optimal time complexity, but it requires two additional arrays.

### Approach 3: Optimized Prefix and Suffix

This implementation was discovered through LeetCode submissions.

It uses the same prefix and suffix concept as the previous approach, but avoids creating separate prefix and suffix arrays.

Instead, it stores prefix products directly inside the output array and calculates suffix products using a single running variable.

The implementation works in two phases.

#### Phase 1: Calculate Prefix Products

```js
const answer = new Array(n).fill(1);

for (let i = 1; i < n; i++) {
  answer[i] = answer[i - 1] * nums[i - 1];
}
```

The first element has no elements to its left, so its prefix product is `1`.

For `[1, 2, 3, 4]`, the output array evolves as follows:

|Iteration|Calculation|Answer|
|---|---|---|
|Initial|Fill with 1|`[1, 1, 1, 1]`|
|i = 1|`answer[0] * nums[0]`|`[1, 1, 1, 1]`|
|i = 2|`answer[1] * nums[1]`|`[1, 1, 2, 1]`|
|i = 3|`answer[2] * nums[2]`|`[1, 1, 2, 6]`|

At this point, `answer` contains all prefix products.

#### Phase 2: Calculate and Multiply Suffix Products

```js
let product = 1;

for (let i = n - 1; i >= 0; i--) {
  answer[i] *= product;
  product *= nums[i];
}
```

The `product` variable maintains the suffix product while traversing backward.

For `[1, 2, 3, 4]`:

|Index|Prefix|Suffix|Updated Answer|
|---|---|---|---|
|3|6|1|6|
|2|2|4|8|
|1|1|12|12|
|0|1|24|24|

The final result is:

```css
[24, 12, 8, 6]
```

**Important:** The order of these two statements matters.

```css
answer[i] *= product;
product *= nums[i];
```

First, multiply the suffix product into the current answer. Then include the current element in the running product for the next iteration.

Reversing this order would incorrectly include the current element in its own suffix product.

#### Implementation

```js
/**
 * @param {number[]} nums
 * @return {number[]}
 */
const productOfArrayExceptSelf = (nums) => {
  const n = nums.length;
  const answer = new Array(n).fill(1);

  for (let i = 1; i < n; i++) {
    answer[i] = answer[i - 1] * nums[i - 1];
  }

  let product = 1;

  for (let i = n - 1; i >= 0; i--) {
    answer[i] *= product;
    product *= nums[i];
  }

  return answer;
};
```

#### Complexity Analysis

- **Time Complexity:** O(n)
    
- **Auxiliary Space:** O(1), excluding the output array.
    
- **Output Space:** O(n).
    

This approach maintains optimal time complexity while reducing auxiliary space by reusing the output array.

## 3. Implementation

All three implementations are preserved to document the evolution of the solution.

|Approach|Time Complexity|Auxiliary Space|
|---|---|---|
|Brute Force|O(n²)|O(1)|
|Prefix + Suffix Arrays|O(n)|O(n)|
|Optimized Prefix + Suffix|O(n)|O(1)|

The third approach is the most space-efficient implementation.

## 4. Complexity Analysis

The progression demonstrates how identifying reusable calculations improves an algorithm.

**Brute Force:**

Each output element requires a complete traversal of the input array.

$$  
O(n \times n) = O(n^2)  
$$

**Prefix + Suffix Arrays:**

The array is traversed a constant number of times.

$$  
O(n) + O(n) + O(n) = O(n)  
$$

**Optimized Prefix + Suffix:**

Two linear traversals are performed, with no additional arrays required.

$$  
O(n) + O(n) = O(n)  
$$

The final implementation uses O(1) auxiliary space because the output array is excluded from the auxiliary-space calculation.

## 5. Key Takeaways

1. **Avoid repeated calculations:** The brute-force approach recalculates products that could be reused.
    
2. **Prefix products:** Represent the product of all elements before the current index.
    
3. **Suffix products:** Represent the product of all elements after the current index.
    
4. **Running variables:** Allow prefix and suffix products to be calculated efficiently.
    
5. **Reuse output arrays:** Intermediate results can sometimes be stored directly in the final output to reduce auxiliary space.
    
6. **Division is unnecessary:** Prefix and suffix products naturally handle zero values without special division logic.
    

### Learning Notes

- Practiced a brute-force solution and identified its performance limitations.
    
- Implemented an O(n) solution using separate prefix and suffix arrays.
    
- Explored an optimized implementation that reuses the output array.
    
- Traced the optimized implementation manually to understand how the backward traversal builds suffix products.
    

> [!tip] Pattern Recognition  
> When a problem asks for a result at every index based on elements on both sides, consider whether prefix and suffix information can eliminate repeated work.

The main learning from this problem was understanding how the same algorithmic idea can be implemented with different space trade-offs.