## 01. Even Odd Segregation and Sorting

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/segregate-even-and-odd-numbers4629/1?source=explore)

### Problem Description

**Task:** Given an array arr[], segregate the even and odd elements such that all even elements appear first in ascending order, followed by all odd elements in ascending order.Note: Modify the given array in-place.Example:Input: arr[] = [12, 34, 45, 9, 8, 90, 3]

#### Examples

##### Example 1

- **Output:**
```text
[8, 12, 34, 90, 3, 9, 45]
```
- **Explanation:** The array is segregated into even elements [8, 12, 34, 90] and odd elements [3, 9, 45], both in ascending order.

##### Example 2

- **Input:**
```text
arr[] = [0, 1, 2, 3, 4]
```
- **Output:**
```text
[4, 6, 10, 22]
```
- **Explanation:** Since all elements are even, no segregation is required. The array is simply sorted in ascending order.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-31 23:30:21
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def segregateEvenOdd(self, arr: list[int]) -> None:
        arr.sort(key=lambda x: (x % 2, x))
```

*Generated on: 12/31/2026, 11:31:38 PM*