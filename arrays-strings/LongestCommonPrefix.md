
# Longest Common Prefix

- Difficulty: Easy
- Topic: Strings
- Language: C++
- LeetCode: https://leetcode.com/problems/longest-common-prefix/

## Approach
Started with the first string as the prefix. Compared it with each remaining string and shortened it until it matched the beginning of every string.

## Complexity
- Time: O(n × m), where n is the number of strings and m is the maximum string length
- Space: O(1) auxiliary

## Notes
Returns an empty string if no common prefix exists.
