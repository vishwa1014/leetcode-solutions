
## Problem: Move Zeroes (Easy)

**Link:** https://leetcode.com/problems/move-zeroes/

### Problem Description
Given an integer array, move all zeroes to the end while maintaining the relative order of non-zero elements.

### Approach
We use the two-pass approach.
First, move all non-zero elements to the beginning of the array using a position variable.
Then fill the remaining positions with zeroes.
This modifies the original array in-place.

### Test Cases

**Test Case 1:**
- Input: [0,1,0,3,12]
- Output: [1,3,12,0,0]

**Test Case 2:**
- Input: [0]
- Output: [0]

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

### Notes
The original relative order of non-zero elements is maintained.
The array is modified in-place without using another array.
