
## Problem: Best Time to Buy and Sell Stock (Easy)

**Link:** https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

### Problem Description
Given an array of stock prices, find the maximum profit possible by buying on one day and selling on a later day.
If no profit is possible, return 0.

### Approach
We use a single traversal approach.
Maintain the minimum price seen so far.
For every day, calculate the profit by selling at the current price.
Update the maximum profit whenever a higher profit is found.

### Test Cases

**Test Case 1:**
- Input: prices = [7,1,5,3,6,4]
- Output: 5

**Test Case 2:**
- Input: prices = [7,6,4,3,1]
- Output: 0

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1)

### Notes
The buying day must come before the selling day.
If prices continuously decrease, no transaction is made and the answer is 0.
