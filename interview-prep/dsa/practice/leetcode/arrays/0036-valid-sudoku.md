# 36. Valid Sudoku

- **Platform:** LeetCode
    
- **Difficulty:** Medium
    
- **Topic:** Arrays & Hashing
    
- **Pattern:** Hash Set, Matrix Traversal
    
- **Language:** JavaScript
    
- **Status:** Solved with guidance
    
- **Problem:** [Valid Sudoku](https://leetcode.com/problems/valid-sudoku/)
    

## 1. Problem Understanding

Determine whether a partially filled 9 × 9 Sudoku board is valid.

A Sudoku board is valid if:

1. Each row contains no repeated digits from `1` to `9`.
    
2. Each column contains no repeated digits from `1` to `9`.
    
3. Each 3 × 3 box contains no repeated digits from `1` to `9`.
    

Empty cells are represented by `"."` and should be ignored.

**Important:** We only need to validate the existing numbers. We do not need to solve the Sudoku puzzle or check whether it has a unique solution.

### Example

A Sudoku board is divided into nine 3 × 3 boxes:

```css
+-------+-------+-------+
|       |       |       |
| Box 0 | Box 1 | Box 2 |
|       |       |       |
+-------+-------+-------+
|       |       |       |
| Box 3 | Box 4 | Box 5 |
|       |       |       |
+-------+-------+-------+
|       |       |       |
| Box 6 | Box 7 | Box 8 |
|       |       |       |
+-------+-------+-------+
```

Each box, row, and column must contain unique digits.

## 2. Approach

### Hash Sets + Matrix Traversal

The main idea is to traverse the board and maintain three separate collections to track previously encountered numbers.

- `rows`: Tracks numbers in each row.
    
- `cols`: Tracks numbers in each column.
    
- `boxes`: Tracks numbers in each 3 × 3 box.
    

A `Set` is useful because it stores unique values and provides efficient membership checks using `.has()`.

### Step 1: Initialize the Sets

```js
const rows = Array.from({ length: 9 }, () => new Set());
const cols = Array.from({ length: 9 }, () => new Set());
const boxes = Array.from({ length: 9 }, () => new Set());
```

Each collection contains nine independent Sets.

Conceptually:

```js
rows = [
  Set(), // Row 0
  Set(), // Row 1
  ...
  Set()  // Row 8
]
```

The same structure is used for columns and boxes.

`Array.from()` creates the array, while the callback creates a new Set for each position.

### Step 2: Traverse the Board

```js
for (let r = 0; r < 9; r++) {
  for (let c = 0; c < 9; c++) {
    const val = board[r][c];
  }
}
```

The nested loops visit every cell in the board.

- `r` represents the row index.
    
- `c` represents the column index.
    
- `board[r][c]` accesses the current cell.
    

Since the board is 9 × 9, we inspect 81 cells.

Empty cells are skipped:

```js
if (val === ".") continue;
```

### Step 3: Calculate the 3 × 3 Box Index

This was the most challenging part of the implementation.

```js
const boxIndex = Math.floor(r / 3) * 3 + Math.floor(c / 3);
```

The board has nine boxes, indexed from `0` to `8`.

To determine which box contains a particular cell, first calculate its box row and box column.

**Box row:**

```js
Math.floor(r / 3)
```

**Box column:**

```js
Math.floor(c / 3)
```

Every group of three rows or columns belongs to the same box group.

|Board index|Group index|
|---|---|
|0|0|
|1|0|
|2|0|
|3|1|
|4|1|
|5|1|
|6|2|
|7|2|
|8|2|

We then combine the two coordinates into one unique box index:

$$  
boxIndex = boxRow \times 3 + boxColumn  
$$

#### Example

Suppose the current cell is at:

```css
r = 4;
c = 7;
```

Calculate the box row:

```js
Math.floor(4 / 3); // 1
```

Calculate the box column:

```js
Math.floor(7 / 3); // 2
```

Calculate the final box index:

```js
1 * 3 + 2; // 5
```

Therefore, the current cell belongs to `boxes[5]`.

#### Box Index Mapping

```css
+-------+-------+-------+
|   0   |   1   |   2   |
+-------+-------+-------+
|   3   |   4   |   5   |
+-------+-------+-------+
|   6   |   7   |   8   |
+-------+-------+-------+
```

This formula converts a two-dimensional box position into a single array index.

### Step 4: Check for Duplicates

```js
if (
  rows[r].has(val) ||
  cols[c].has(val) ||
  boxes[boxIndex].has(val)
) {
  return false;
}
```

Before inserting the current number, check whether it already exists in any of the three relevant Sets.

- `rows[r].has(val)`: The number already exists in this row.
    
- `cols[c].has(val)`: The number already exists in this column.
    
- `boxes[boxIndex].has(val)`: The number already exists in this 3 × 3 box.
    

If any condition is true, the board is invalid.

### Step 5: Register the Number

If no duplicate is found, add the current number to all three Sets:

```js
rows[r].add(val);
cols[c].add(val);
boxes[boxIndex].add(val);
```

The same number is registered in three collections because every cell participates in three independent Sudoku constraints.

For example, if `"5"` is found at row `0`, column `0`:

```js
rows[0].add("5");
cols[0].add("5");
boxes[0].add("5");
```

A later occurrence of `"5"` in the same row, column, or box will be detected by the corresponding Set.

## 3. Implementation

```js
/**
 * @param {character[][]} board
 * @return {boolean}
 */
var isValidSudoku = function (board) {
  const rows = Array.from({ length: 9 }, () => new Set());
  const cols = Array.from({ length: 9 }, () => new Set());
  const boxes = Array.from({ length: 9 }, () => new Set());

  for (let r = 0; r < 9; r++) {
    for (let c = 0; c < 9; c++) {
      const val = board[r][c];

      if (val === ".") continue;

      const boxIndex = Math.floor(r / 3) * 3 + Math.floor(c / 3);

      if (
        rows[r].has(val) ||
        cols[c].has(val) ||
        boxes[boxIndex].has(val)
      ) {
        return false;
      }

      rows[r].add(val);
      cols[c].add(val);
      boxes[boxIndex].add(val);
    }
  }

  return true;
};
```

The implementation follows a single board traversal. Each non-empty cell is checked against its corresponding row, column, and box Sets before being registered.

## 4. Complexity Analysis

Let `n` represent the dimension of the Sudoku board.

For a standard Sudoku board, `n = 9`.

### Time Complexity: O(n²)

- Initializing the three collections takes O(n).
    
- Traversing the board takes O(n²).
    
- Each Set lookup and insertion takes O(1) average time.
    

Therefore:

$$  
O(n^2)  
$$

For a fixed 9 × 9 board, we always inspect at most 81 cells.

### Space Complexity: O(n²)

There are:

- `n` row Sets, each storing up to `n` values.
    
- `n` column Sets, each storing up to `n` values.
    
- `n` box Sets, each storing up to `n` values.
    

The total storage is proportional to the number of board cells.

$$  
O(n^2)  
$$

## 5. Key Takeaways

1. **Hash Sets:** Useful for detecting duplicates through efficient membership checks.
    
2. **Matrix Traversal:** Nested loops allow us to inspect every cell in a two-dimensional array.
    
3. **Multiple Constraints:** A single value can belong to multiple independent groups. Here, each cell belongs to a row, column, and box.
    
4. **Index Mapping:** Mathematical formulas can convert two-dimensional coordinates into a single index.
    
5. **Early Return:** Once a duplicate is detected, there is no reason to continue checking the board.
    
6. **Empty Cells:** Empty values should be skipped rather than inserted into the tracking Sets.
    

### Learning Notes

- Implemented Sudoku validation using three collections of Sets with some guidance.
    
- Learned how `Array.from()` can initialize multiple independent Sets.
    
- Understood how to calculate the 3 × 3 box index using row and column coordinates.
    
- Learned why each non-empty number must be registered in three separate Sets.
    
- Still need more practice with the box-index formula and how the three collections work together.
    

> [!tip] Pattern Recognition  
> When validating a matrix against multiple uniqueness constraints, consider maintaining separate Hash Sets for each constraint.
> 
> This avoids repeatedly scanning rows, columns, or submatrices to detect duplicates.