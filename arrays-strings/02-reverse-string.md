
## Problem: Reverse String (Easy)

**Link:** https://leetcode.com/problems/reverse-string/

### Approach

We use the two-pointer approach.
One pointer starts at the beginning of the string
and another starts at the end.
We swap the characters and move both pointers
towards the centre until the string is reversed.

### Complexity

- Time: O(n)
- Space: O(1)

### Notes

The string is reversed in-place without creating
another string. It also works for a single character
because no swapping is required.
