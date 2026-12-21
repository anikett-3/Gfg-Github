## 01. Reverse String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-string/1?source=explore)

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

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-21 23:40:40
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def reverseString(self, s: str) -> str:
        # code here---->>
        return s[::-1]
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-09 23:36:59
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def reverseString(self, s: str) -> str:
        # code here---->>
        return s[::-1]
```

#### Solution 3 (Python)

- **Submitted:** 2026-11-30 21:14:44
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def reverseString(self, s: str) -> str:
        return s[::-1]
```

*Generated on: 12/21/2026, 11:42:27 PM*