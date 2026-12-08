# 121. Best Time to Buy and Sell Stock

- **Platform:** LeetCode
    
- **Difficulty:** Easy
    
- **Topic:** Arrays
    
- **Pattern:** Greedy, One-Pass Traversal
    
- **Status:** Solved
    
- **Language:** JavaScript
    

[LeetCode Problem](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

## 1. Problem Understanding

Given an array `prices`, where `prices[i]` represents the price of a stock on the `i-th` day, find the maximum profit possible by choosing one day to buy and a later day to sell.

The goal is to maximize:

$$  
Profit = SellingPrice - BuyingPrice  
$$

Important conditions:

- You must buy before you sell.
    
- You can complete at most one transaction.
    
- You cannot sell before buying.
    
- If no profitable transaction is possible, return `0`.
    

### Examples

**Example 1**

```
Input: prices = [7,1,5,3,6,4]
Output: 5

Explanation:
Buy at price 1 and sell at price 6.

Profit = 6 - 1 = 5
```

**Example 2**

```
Input: prices = [7,6,4,3,1]
Output: 0

Explanation:
The price keeps decreasing, so no profitable transaction is possible.
```

### Important Observations

- We need the lowest buying price before the selling day.
    
- A higher selling price is not necessarily better if the buying price is also high.
    
- We only need to remember the minimum price encountered so far.
    
- We can calculate the potential profit at every day and retain the maximum.
    

## 2. Approach

### Greedy + One-Pass Traversal

Instead of checking every possible buying and selling day using nested loops, we can solve this in a single traversal.

Maintain two variables:

- `minPrice`: Lowest stock price encountered so far.
    
- `mostProfit`: Maximum profit found so far.
    

For every price:

1. Update the minimum buying price.
    
2. Calculate the potential profit using the current price as the selling price.
    
3. Update the maximum profit if the current profit is greater.
    

### Step 1: Initialize Variables

```
let minPrice = Infinity;
let mostProfit = 0;
```

Why use `Infinity`?

We need the first price to become the initial minimum automatically.

For any valid stock price:

```
Math.min(Infinity, price);
```

returns that price.

We initialize `mostProfit` to `0` because we are not required to make a transaction if no profit is possible.

### Step 2: Traverse the Prices

```
for (const price of prices) {
```

We process each day's price from left to right.

This ensures that any price used as a buying price comes from an earlier or current day.

### Step 3: Track the Minimum Price

```
minPrice = Math.min(minPrice, price);
```

Keep updating the lowest price encountered so far.

For example:

```
prices = [7, 1, 5, 3, 6, 4]

minPrice progression:

7 -> 1 -> 1 -> 1 -> 1 -> 1
```

### Step 4: Calculate and Update Profit

```
mostProfit = Math.max(mostProfit, price - minPrice);
```

Treat the current price as the selling price and calculate the potential profit.

For example:

```
Buying price  = 1
Selling price = 6

Profit = 6 - 1 = 5
```

Keep the maximum profit encountered throughout the traversal.

### Visual Walkthrough

Input:

```
prices = [7, 1, 5, 3, 6, 4];
```

|Day|Price|Minimum Price|Potential Profit|Maximum Profit|
|---|---|---|---|---|
|1|7|7|0|0|
|2|1|1|0|0|
|3|5|1|4|4|
|4|3|1|2|4|
|5|6|1|5|5|
|6|4|1|3|5|

Final result:

```
5
```

The best transaction is buying at `1` and selling at `6`.

## 3. Implementation

### Submitted Solution

```
/**
 * @param {number[]} prices
 * @return {number}
 */
const maxProfit = (prices) => {
    let minPrice = Infinity;
    let mostProfit = 0;

    for (const price of prices) {
        minPrice = Math.min(minPrice, price);
        mostProfit = Math.max(mostProfit, price - minPrice);
    }

    return mostProfit;
};
```

### Implementation Breakdown

**1. Track the minimum price**

```
minPrice = Math.min(minPrice, price);
```

This ensures we always have the lowest possible buying price among the prices encountered so far.

**2. Calculate potential profit**

```
price - minPrice
```

The current price acts as the selling price.

**3. Retain the maximum profit**

```
mostProfit = Math.max(mostProfit, price - minPrice);
```

We only update the result when a better profit is found.

**4. Return the result**

```
return mostProfit;
```

If every possible transaction results in a loss, the result remains `0`.

## 4. Complexity Analysis

Let `n` represent the number of days.

### Time Complexity: O(n)

We traverse the prices array exactly once.

Each iteration performs a constant number of operations.

$$  
O(n)  
$$

### Space Complexity: O(1)

We only maintain two variables:

- `minPrice`
    
- `mostProfit`
    

No additional arrays or data structures are created.

$$  
O(1)  
$$

## 5. Key Takeaways

### Concepts Practiced

- Greedy algorithm.
    
- One-pass array traversal.
    
- Maintaining a running minimum.
    
- Tracking a maximum result.
    
- Making decisions using previously encountered values.
    

### Why This Approach Works

For any selling day, the most profitable buying day must be the day with the lowest price before or on that selling day.

By maintaining `minPrice`, we always have the best possible buying price for the current day.

We then calculate the profit and update the global maximum.

There is no need to revisit previous days.

### Pattern Recognition

Consider this approach when:

- You need to maximize the difference between two values.
    
- One value must occur before the other.
    
- You need to maintain a minimum or maximum while traversing an array.
    
- Previous elements provide the information needed to evaluate the current element.
    

**Key takeaway:** Instead of checking every buying and selling combination, maintain the minimum value seen so far and calculate the best possible result at each position.