# Two Sum

- **Difficulty:** Easy
- **Topic:** Array, Hash Map
- **Language:** C++
- **LeetCode:** https://leetcode.com/problems/two-sum/

## Approach
I used an unordered map to store array elements and their indices. For each element, I calculate its complement and check whether it already exists in the map. If found, I return both indices.

## Complexity
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

## Notes
Hashing helps find the required pair efficiently.
