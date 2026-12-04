
## Problem: Valid Parentheses (Easy)

**Link:** https://leetcode.com/problems/valid-parentheses/

### Problem Description
Given a string containing brackets, determine whether the brackets are valid.
Every opening bracket must be closed by the same type of bracket in the correct order.

### Approach
We use a stack data structure.
Push every opening bracket onto the stack.
For every closing bracket, check whether the top element is its matching opening bracket.
If it matches, pop the element.
If it does not match, return false.
At the end, the stack must be empty for the string to be valid.

### Test Cases

**Test Case 1:**
- Input: "()[]{}"
- Output: true

**Test Case 2:**
- Input: "(]"
- Output: false

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

### Notes
A stack follows the LIFO principle (Last In, First Out).
The order of opening and closing brackets matters.
