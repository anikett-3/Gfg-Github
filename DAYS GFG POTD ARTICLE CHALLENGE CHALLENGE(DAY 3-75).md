## 01. 75 DAYS GFG POTD ARTICLE CHALLENGE CHALLENGE(DAY 3/75)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-string/1)

### Problem Description

**Task:** Given a string s, reverse the string.Examples:Input: s = "Geeks"

#### Examples

##### Example 1

- **Output:**
```text
"skeeG"
```

##### Example 2

- **Input:**
```text
s = "for"
```
- **Output:**
```text
"a"
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-11-30 21:14:44
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def reverseString(self, s: str) -> str:
        return s[::-1]
```

*Generated on: 11/30/2026, 9:20:44 PM*