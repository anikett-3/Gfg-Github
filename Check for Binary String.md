## 01. Check for Binary String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-for-binary/1?source=explore)

### Problem Description

**Task:** Given a non-empty sequence of characters s, return true if sequence is Binary, else false.Examples:Input: s = "101"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** Since string contains only '0' and '1', output is true.

##### Example 2

- **Input:**
```text
s = "75"
```
- **Output:**
```text
false
```
- **Explanation:** Since string contains digits other than '0' and '1', output is false.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-05 20:52:55
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def isBinary(self, s):
        for ch in s:
            if ch not in '01':
                return False
        return True
```

*Generated on: 12/5/2026, 8:53:52 PM*