# 875. Koko Eating Bananas

- **Platform:** LeetCode

- **Difficulty:** Medium

- **Topic:** Binary Search

- **Pattern:** Binary Search on the Answer

- **Data Structure:** Array

- **Status:** Solved

- **Language:** JavaScript

[LeetCode Problem](https://leetcode.com/problems/koko-eating-bananas/)

## 1. Problem Understanding

Koko likes eating bananas. There are `n` piles of bananas, where `piles[i]` represents the number of bananas in the ith pile.

Koko can choose an integer eating speed `k` (bananas per hour).

Each hour, she chooses one pile and eats up to `k` bananas from it. If the pile contains fewer than `k` bananas, she finishes the pile but cannot use the remaining time to eat from another pile.

Given the array `piles` and the number of available hours `h`, find the minimum integer eating speed that allows Koko to finish all the bananas within `h` hours.

### Examples

**Example 1**

```
Input: piles = [3, 6, 7, 11], h = 8
Output: 4
Explanation:
At a speed of 4 bananas per hour:
- Pile 3 takes 1 hour.
- Pile 6 takes 2 hours.
- Pile 7 takes 2 hours.
- Pile 11 takes 3 hours.

Total = 8 hours.
```

**Example 2**

```
Input: piles = [30, 11, 23, 4, 20], h = 5
Output: 30
Explanation: Koko needs at least 30 bananas per hour to finish within 5 hours.
```

**Example 3**

```
Input: piles = [30, 11, 23, 4, 20], h = 6
Output: 23
Explanation: At a speed of 23 bananas per hour, Koko finishes in 6 hours.
```

### Important Observations

- The minimum possible eating speed is `1`.

- The maximum useful eating speed is the largest pile size.

- Each pile requires a separate whole hour for its final partial portion.

- Increasing the eating speed never increases the total hours required.

- We need the minimum speed that satisfies the available time limit.

## 2. Approach

### Binary Search on the Answer

Instead of searching for an element in a sorted array, we search for the minimum feasible eating speed.

The possible speeds form a search space:

```
left = 1
right = maximum pile size
```

For each candidate speed, we calculate the total hours required to finish all piles.

If the required hours are within the available time, the speed is feasible. Otherwise, it is too slow.

### How It Works

1. Initialize `left` to `1`, the minimum possible eating speed.

2. Initialize `right` to the maximum pile size.

3. Calculate the middle speed using binary search.

4. Calculate the total hours required at that speed.

5. If the total hours are less than or equal to `h`, the speed is feasible. Search for a smaller speed by moving `right` to `mid`.

6. Otherwise, the speed is too slow. Move `left` to `mid + 1`.

7. Continue until `left` and `right` converge.

8. Return `left`, which represents the minimum feasible speed.

### Calculating Required Hours

For each pile, the number of hours required is:

$$
\text{Hours} = \left\lceil \frac{\text{pile}}{\text{speed}} \right\rceil
$$

We use ceiling division because Koko cannot carry over unused time from one pile to another.

For example, if a pile contains 10 bananas and the eating speed is 4:

$$
\left\lceil \frac{10}{4} \right\rceil = 3
$$

It takes 3 hours to finish that pile.

In JavaScript, we can calculate ceiling division for positive integers without using `Math.ceil()`:

```
Math.floor((pile + mid - 1) / mid)
```

### Understanding the Monotonic Relationship

The total hours required decrease or remain the same as the eating speed increases.

For example, consider:

```
piles = [3, 6, 7, 11]
h = 8
```

| Speed | Total Hours | Feasible? |
| ----- | ----------- | --------- |
| 1     | 27          | No        |
| 2     | 15          | No        |
| 3     | 10          | No        |
| 4     | 8           | Yes       |
| 5     | 8           | Yes       |
| 6     | 7           | Yes       |

Once a speed becomes feasible, every higher speed is also feasible.

This creates a monotonic search space:

```
Too slow:   1  2  3
Feasible:            4  5  6  7  8  ...
```

We need to find the first feasible speed, which is why binary search works.

## 3. Implementation

```
/**
 * @param {number[]} piles
 * @param {number} h
 * @return {number}
 */
var minEatingSpeed = function (piles, h) {
    let left = 1;
    let right = Math.max(...piles);

    while (left < right) {
        const mid = left + Math.floor((right - left) / 2);
        let hours = 0;

        for (const pile of piles) {
            hours += Math.floor((pile + mid - 1) / mid);
        }

        if (hours <= h) right = mid;
        else left = mid + 1;
    }

    return left;
};
```

## 4. Complexity Analysis

Let:

- `n` = number of piles.

- `m` = maximum number of bananas in any pile.

### Time Complexity: O(n log m)

Binary search operates over the possible eating speeds from `1` to `m`.

The search space is reduced by half in every iteration, requiring:

$$
O(\log m)
$$

For each candidate speed, we traverse all `n` piles to calculate the required hours:

$$
O(n)
$$

Therefore, the total time complexity is:

$$
O(n \log m)
$$

### Space Complexity: O(1)

We only use a fixed number of variables for the binary search and hour calculation.

No additional data structure grows with the input size.

Therefore:

$$
O(1)
$$

## 5. Key Takeaways

- Practiced Binary Search on the Answer.

- Learned how to search for a minimum feasible value instead of a specific array element.

- Identified a monotonic relationship between eating speed and required hours.

- Used ceiling division to calculate the hours required for each pile.

- Understood why a feasible midpoint allows us to search for a smaller answer.

- Achieved O(n log m) time complexity and O(1) auxiliary space.

### Important Pattern

When a problem asks for the minimum or maximum value satisfying a condition, consider Binary Search on the Answer if:

1. A range of possible answers can be established.

2. You can efficiently check whether a candidate answer is feasible.

3. Feasibility changes monotonically across the search space.

This pattern is useful for scheduling, resource allocation, capacity planning, and minimum-speed or minimum-capacity problems.
