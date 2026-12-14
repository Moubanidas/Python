
# Find the Index of the First Occurrence in a String

## Problem Statement
Given two strings `needle` and `haystack`, return the index of the first occurrence of `needle` in `haystack`. If `needle` is not found, return `-1`.

## Examples

### Example 1
**Input:**
```python
haystack = "sadbutsad"
needle = "sad"
```
**Output:**
```python
0
```
**Explanation:** "sad" occurs at index 0 and 6. The first occurrence is at index 0.

### Example 2
**Input:**
```python
haystack = "leetcode"
needle = "leeto"
```
**Output:**
```python
-1
```
**Explanation:** "leeto" is not present in "leetcode".

## Approach: Sliding Window
1. Calculate the lengths of both strings.
2. Check every possible starting position in `haystack`.
3. Compare the substring with `needle`.
4. Return the index if a match is found.
5. If no match is found, return `-1`.

## Python Solution

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        n = len(haystack)
        m = len(needle)

        for i in range(n - m + 1):
            if haystack[i:i + m] == needle:
                return i

        return -1
```

## Complexity Analysis
- **Time Complexity:** O(n × m)
- **Space Complexity:** O(m)

Where:
- n = Length of haystack
- m = Length of needle

## Constraints
- 1 <= haystack.length, needle.length <= 10^4
- Both strings contain only lowercase English letters.

## Key Takeaway
Use the sliding window approach to check each possible substring and return the first matching index.
