## 01. First Occurence

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/implement-strstr/1?source=explore)

### Problem Description

**Task:** Given two strings txt and pat, return the 0-based index of the first occurrence of the substring pat in txt. If pat is not found, return -1.Examples :Input: txt = "GeeksForGeeks", pat = "Fr"

#### Examples

##### Example 1

- **Output:**
```text
-1
```
- **Explanation:** "gr" is not present in the string "GeeksForGeeks" as substring.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-04 18:20:45
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def firstOccurence(self, txt, pat):
        return txt.find(pat)
```

*Generated on: 12/4/2026, 6:21:26 PM*