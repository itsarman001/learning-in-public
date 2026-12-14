# 0074. Search a 2D Matrix

- **Platform:** LeetCode
- **Problem:** [74. Search a 2D Matrix](https://leetcode.com/problems/search-a-2d-matrix/)
- **Difficulty:** Medium
- **Topic:** Binary Search
- **Pattern:** Binary Search on a Virtual 1D Array
- **Status:** Solved
- **Language:** JavaScript

## 1. Problem Understanding

We are given an `m x n` matrix with two properties:

1. Each row is sorted in ascending order.
2. The first element of each row is greater than the last element of the previous row.

We need to determine whether a given `target` exists in the matrix.

Instead of searching each row individually, we can treat the entire matrix as one sorted, one-dimensional array.

### Example

**Input:**

```js
matrix = [
  [1, 3, 5, 7],
  [10, 11, 16, 20],
  [23, 30, 34, 60],
];

target = 3;
```

**Output:**

```js
true;
```

## 2. Approach

### Binary Search on a Virtual 1D Array

The matrix is effectively sorted from left to right and top to bottom. This allows us to apply standard binary search without actually flattening the matrix.

For a matrix with `rows` rows and `cols` columns:

- The first virtual index is `0`.
- The last virtual index is `rows * cols - 1`.

We calculate the middle index and convert it into the corresponding matrix coordinates.

### Convert 1D Index to 2D Coordinates

Given a virtual index `mid`:

```js
const row = Math.floor(mid / cols);
const col = mid % cols;
```

For example, with a matrix containing 4 columns:

| Virtual Index | Row | Column |
| ------------: | --: | -----: |
|             0 |   0 |      0 |
|             1 |   0 |      1 |
|             2 |   0 |      2 |
|             3 |   0 |      3 |
|             4 |   1 |      0 |
|             5 |   1 |      1 |
|             6 |   1 |      2 |
|             7 |   1 |      3 |

We can then access the middle value using:

```js
matrix[row][col];
```

### Binary Search Decisions

Compare the middle value with the target:

- If equal, return `true`.
- If the middle value is smaller, search the right half.
- If the middle value is larger, search the left half.

If the search range becomes empty, the target does not exist.

## 3. Implementation

```js
/**
 * @param {number[][]} matrix
 * @param {number} target
 * @return {boolean}
 */
var searchMatrix = function (matrix, target) {
  const rows = matrix.length;
  const cols = matrix[0].length;

  let left = 0;
  let right = rows * cols - 1;

  while (left <= right) {
    const mid = Math.floor((right + left) / 2);

    const row = Math.floor(mid / cols);
    const col = mid % cols;
    const midValue = matrix[row][col];

    if (midValue === target) {
      return true;
    } else if (midValue < target) {
      left = mid + 1;
    } else {
      right = mid - 1;
    }
  }

  return false;
};
```

**Important:** We never create a separate flattened array. The virtual index is converted into matrix coordinates whenever we need to access an element.

## 4. Complexity Analysis

Let:

- `m` = number of rows
- `n` = number of columns

**Time Complexity:**

$$O(\log(m \times n))$$

Binary search operates over `m * n` virtual elements, reducing the search space by half in each iteration.

**Space Complexity:**

$$O(1)$$

We only use a fixed number of variables. The matrix is not copied or flattened.

## 5. Key Takeaways

- A matrix can sometimes be treated as a sorted 1D array without actually flattening it.
- Binary search can work with virtual indices.
- `Math.floor(mid / cols)` calculates the row.
- `mid % cols` calculates the column.
- Understanding how to map between 1D and 2D indices is useful for matrix problems.
- Always check whether the matrix's ordering guarantees allow binary search before choosing a traversal approach.

### Pattern Recognition

When a problem provides a matrix where rows are sorted and each row starts with a value greater than the previous row's last value, consider **Binary Search on a Virtual 1D Array**.
