
# Valid Parentheses

- Difficulty: Easy
- Topic: Stack, Strings
- Language: C++
- LeetCode: https://leetcode.com/problems/valid-parentheses/

## Approach
Used a stack to store opening brackets. For every closing bracket, checked whether the top of the stack contains its matching opening bracket.

## Complexity
- Time: O(n)
- Space: O(n)

## Notes
The expression is valid only when all brackets match and the stack is empty at the end.
