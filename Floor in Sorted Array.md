## 01. Floor in Sorted Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/floor-in-a-sorted-array-1587115620/1?source=explore)

### Problem Description

**Task:** Given a sorted array arr[] and an integer x, find the index (0-based) of the largest element in arr[] that is less than or equal to x. This element is called the floor of x. If such an element does not exist, return -1.Note: In case of multiple occurrences of floor of x, return the index of the last occurrence.ExamplesInput: arr[] = [1, 2, 8, 10, 10, 12, 19], x = 5

#### Examples

##### Example 1

- **Output:**
```text
4
```
- **Explanation:** No element less than or equal to 0 is found. So, output is -1

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-13 21:26:58
- **Status:** Correct
- **Marks:** 2

```python
class Solution:
    def findFloor(self, arr: list[int], x: int) -> int:
        low = 0
        high = len(arr) - 1
        ans = -1

        while low <= high:
            mid = (low + high) // 2

            if arr[mid] <= x:
                ans = mid
                low = mid + 1
            else:
                high = mid - 1

        return ans
```

*Generated on: 12/13/2026, 9:28:47 PM*