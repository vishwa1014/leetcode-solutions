
## Problem: Valid Anagram (Easy)

**Link:** https://leetcode.com/problems/valid-anagram/

### Problem Description
Given two strings s and t, determine whether t is an anagram of s.
An anagram contains exactly the same characters with the same frequencies.

### Approach
We use a frequency counting approach.
Create an array of size 26 to count lowercase English letters.
Increase the count for each character in s and decrease it for each character in t.
If all counts are zero, the strings are anagrams.

### Test Cases

**Test Case 1:**
- Input: s = "anagram", t = "nagaram"
- Output: true

**Test Case 2:**
- Input: s = "rat", t = "car"
- Output: false

### Complexity
- Time Complexity: O(n)
- Space Complexity: O(1), because the frequency array has fixed size 26.

### Notes
Both strings must have the same length.
This solution assumes lowercase English letters, as specified in the problem.
