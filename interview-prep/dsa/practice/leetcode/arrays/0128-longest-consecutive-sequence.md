# 128. Longest Consecutive Sequence

- **Platform:** LeetCode
    
- **Difficulty:** Medium
    
- **Topic:** Arrays & Hashing
    
- **Pattern:** Hash Set
    
- **Language:** JavaScript
    
- **Status:** Solved
    
- **Problem:** [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
    

## 1. Problem Understanding

Given an unsorted array of integers, return the length of the longest sequence of consecutive numbers.

The numbers in the sequence do not need to be adjacent in the original array.

### Examples

**Example 1**

```css
Input:  [100, 4, 200, 1, 3, 2]
Output: 4
```

The longest consecutive sequence is:

```css
1 → 2 → 3 → 4
```

**Example 2**

```css
Input:  [2, 20, 4, 10, 3, 4, 5]
Output: 4
```

The longest consecutive sequence is:

```css
2 → 3 → 4 → 5
```

**Example 3**

```css
Input:  [0, 3, 2, 5, 4, 6, 1, 1]
Output: 7
```

The longest consecutive sequence is:

```css
0 → 1 → 2 → 3 → 4 → 5 → 6
```

### Important Observations

- The input array is unsorted.
    
- Duplicate values should not increase the sequence length.
    
- Consecutive numbers are determined by their values, not their positions.
    
- The expected solution should run in O(n) time.
    

## 2. Approach

### Approach 1: Hash Set with Current Number Tracking

My initial approach was to convert the input array into a `Set` and use it to find consecutive numbers.

The idea:

1. Convert the input array into a Set to remove duplicates and allow efficient membership checks.
    
2. Iterate through the unique numbers.
    
3. Check whether the current number has a predecessor (`num - 1`).
    
4. If the predecessor does not exist, the current number is the beginning of a sequence.
    
5. Start counting consecutive numbers.
    
6. Update the longest sequence length.
    

#### Initial Implementation

```js
const longestConsecutiveSequence = (nums) => {
  const numSet = new Set(nums);
  let longestStreak = 0;

  for (const num of numSet) {
    if (!numSet.has(num - 1)) {
      let currentNum = num;
      let currentStreak = 1;

      while (numSet.has(currentStreak + 1)) {
        currentNum += 1;
        currentStreak += 1;
      }

      longestStreak = Math.max(longestStreak, currentStreak);
    }
  }

  return longestStreak;
};
```

#### Issue Identified

There was a logical mistake in the `while` condition:

```js
while (numSet.has(currentStreak + 1))
```

This checks whether the Set contains the next sequence length rather than the next consecutive number.

For example, when starting at `100`, the condition checks for `2`, then `3`, then `4`, instead of `101`, `102`, and `103`.

The correct condition is:

```js
while (numSet.has(currentNum + 1))
```

I was already tracking the current number using `currentNum`, but accidentally used `currentStreak` in the lookup.

#### Corrected Implementation

```js
const longestConsecutiveSequence = (nums) => {
  const numSet = new Set(nums);
  let longestStreak = 0;

  for (const num of numSet) {
    if (!numSet.has(num - 1)) {
      let currentNum = num;
      let currentStreak = 1;

      while (numSet.has(currentNum + 1)) {
        currentNum += 1;
        currentStreak += 1;
      }

      longestStreak = Math.max(longestStreak, currentStreak);
    }
  }

  return longestStreak;
};
```

This preserves my original approach while fixing the incorrect lookup.

### Approach 2: Hash Set with Starting Number and Length

After submitting, I explored another implementation that uses the same algorithm but is cleaner.

Instead of maintaining both `currentNum` and `currentStreak`, this version keeps the starting number fixed and uses a single `length` variable to determine the next number.

#### Implementation

```js
const longestConsecutive = (nums) => {
  let set = new Set(nums);

  let max = 0;

  for (let i of set) {
    if (!set.has(i - 1)) {
      let length = 1;

      while (set.has(i + length)) {
        length++;
      }

      max = Math.max(max, length);
    }
  }

  return max;
};
```

#### How It Works

The important condition is:

```js
if (!set.has(i - 1))
```

It checks whether the current number has a predecessor.

If the predecessor exists, the current number is already part of a sequence that started earlier, so there is no need to count from it again.

For example, consider:

```js
nums = [100, 4, 200, 1, 3, 2]
```

The sequence `1 → 2 → 3 → 4` is counted only once, starting from `1`.

The numbers `2`, `3`, and `4` are skipped as starting points because their predecessors exist.

#### Understanding the Length Variable

```js
let length = 1;

while (set.has(i + length)) {
  length++;
}
```

Here:

- `i` remains the starting number.
    
- `length` tracks the current sequence length.
    
- `i + length` calculates the next number to look for.
    

For a sequence starting at `1`:

|Lookup|Exists?|Length|
|---|---|---|
|`1 + 1 = 2`|Yes|2|
|`1 + 2 = 3`|Yes|3|
|`1 + 3 = 4`|Yes|4|
|`1 + 4 = 5`|No|4|

The resulting sequence length is `4`.

This avoids maintaining a separate variable for the current number.

### Why Check for a Missing Predecessor?

This is the key optimization in the solution:

```js
if (!set.has(i - 1))
```

Without this condition, the algorithm could repeatedly count the same sequence from different starting points.

For example:

```css
1 → 2 → 3 → 4
```

Without checking for a missing predecessor:

- Starting from `1`: count 4 numbers.
    
- Starting from `2`: count 3 numbers.
    
- Starting from `3`: count 2 numbers.
    
- Starting from `4`: count 1 number.
    

By checking whether `i - 1` exists, we only begin counting from the actual start of each sequence.

This prevents unnecessary repeated traversal and allows the algorithm to achieve O(n) average time complexity.

## 3. Implementation

Both implementations use the same underlying algorithm.

|Implementation|Current Sequence Tracking|
|---|---|
|Initial approach|`currentNum` and `currentStreak`|
|Cleaner approach|Starting number `i` and `length`|

The second implementation is preferred because it achieves the same result with less state to maintain.

## 4. Complexity Analysis

Let `n` represent the number of elements in the input array.

### Time Complexity: O(n) Average

- Creating the Set takes O(n) average time.
    
- Iterating over the unique numbers takes O(n).
    
- Set membership checks take O(1) average time.
    
- Each consecutive sequence is traversed only once because counting begins only at numbers without predecessors.
    

Although there is a `while` loop inside the `for` loop, the algorithm does not perform O(n²) work.

The sequence traversal across all starting points is bounded by the number of unique elements.

### Space Complexity: O(n)

The Set stores the unique elements from the input array.

Therefore:

- **Time Complexity:** O(n) average
    
- **Space Complexity:** O(n)
    

## 5. Key Takeaways

1. **Hash Set:** A Set is useful when frequent membership checks are required.
    
2. **Duplicate Handling:** Converting an array into a Set automatically removes duplicate values.
    
3. **Sequence Starting Point:** A number without a predecessor is the beginning of a consecutive sequence.
    
4. **Avoid Repeated Work:** Only count sequences from their starting numbers instead of every element.
    
5. **Simpler State Management:** A fixed starting number and a length variable can replace separate current-number and current-streak variables.
    
6. **Nested Loops:** A nested loop does not automatically imply O(n²). The total amount of work performed by the inner loop matters.
    

### Learning Notes

- Implemented a Hash Set approach independently.
    
- Identified and corrected a logical error in the consecutive-number lookup.
    
- Explored a cleaner implementation that tracks the starting number and sequence length.
    
- Understood why checking for a missing predecessor is essential for achieving linear average time complexity.
    

> [!tip] Pattern Recognition  
> When working with unsorted data and looking for consecutive values, consider using a Hash Set for efficient membership checks.
> 
> A useful optimization is to identify valid starting points before expanding a sequence.

The main learning from this problem was understanding how to avoid repeatedly processing the same sequence by identifying its starting point.