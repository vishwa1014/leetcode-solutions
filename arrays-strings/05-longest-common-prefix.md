
## Problem: Longest Common Prefix (Easy)

**Link:** https://leetcode.com/problems/longest-common-prefix/

### Problem Description
Given an array of strings, find the longest common prefix shared by all strings.
If there is no common prefix, return an empty string.

### Approach
We use the horizontal scanning approach.
Initially, consider the first string as the prefix.
Compare it with every other string character by character.
Shorten the prefix whenever a mismatch occurs.
The remaining prefix is the answer.

### Test Cases

**Test Case 1:**
- Input: ["flower", "flow", "flight"]
- Output: "fl"

**Test Case 2:**
- Input: ["dog", "racecar", "car"]
- Output: ""

### Complexity
- Time Complexity: O(n × m), where n is the number of strings and m is the length of the shortest string.
- Space Complexity: O(m) for the prefix buffer.

### Notes
If the first character does not match across all strings, the result is an empty string.
