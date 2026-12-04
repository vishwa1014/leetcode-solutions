
## Problem: Binary Search (Easy)

**Link:** https://leetcode.com/problems/binary-search/

### Problem Description
Given a sorted array of integers and a target value, return the index of the target.
If the target is not found, return -1.

### Approach
We use the binary search approach.
Set two pointers, left and right, to represent the search range.
Find the middle element and compare it with the target.
If it matches, return its index.
If the target is greater, search the right half.
Otherwise, search the left half.
Repeat until the target is found or the range becomes empty.

### Test Cases

**Test Case 1:**
- Input: nums = [-1,0,3,5,9,12], target = 9
- Output: 4

**Test Case 2:**
- Input: nums = [-1,0,3,5,9,12], target = 2
- Output: -1

### Complexity
- Time Complexity: O(log n)
- Space Complexity: O(1)

### Notes
Binary search requires the array to be sorted.
It repeatedly divides the search range into two halves.
