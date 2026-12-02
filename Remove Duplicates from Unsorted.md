## 01. Remove Duplicates from Unsorted

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-duplicates-from-unsorted-array4141/1)

### Problem Description

**Task:** Given an array arr[] of integers which may or may not contain duplicate elements. Your task is to remove duplicate elements. Your result should have elements according their first appearance in the input array.Examples:Input: arr[] = [1, 2, 3, 1, 4, 2]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3, 4]Explanation: There is no duplicate element.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-02 19:56:34
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def removeDuplicate(self, arr):
        seen = set()
        result = []

        for num in arr:
            if num not in seen:
                result.append(num)
                seen.add(num)

        return result
```

*Generated on: 12/2/2026, 7:57:04 PM*