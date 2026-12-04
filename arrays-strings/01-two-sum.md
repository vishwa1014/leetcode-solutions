
## Problem: Two Sum (Easy)

**Link:** https://leetcode.com/problems/two-sum/

### Problem Description
Given an array of integers nums and an integer target, return the indices of the two numbers such that they add up to the target.

### Approach
We use the Brute Force approach with two nested loops. The first loop selects an element, and the second loop checks the remaining elements to find the target sum. If the sum matches the target, we return both indices.

### C Code
Refer to 01-two-sum.c in this repository.

### Test Cases

**Test Case 1:**
- Input: nums = [2,7,11,15], target = 9
- Output: [0,1]

**Test Case 2:**
- Input: nums = [3,2,4], target = 6
- Output: [1,2]

### Complexity
- Time Complexity: O(n²)
- Space Complexity: O(1) auxiliary space

### Notes
The solution returns indices rather than the actual numbers. The same element cannot be used twice.
