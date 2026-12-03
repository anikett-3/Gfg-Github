## 01. Sorted Distinct Along With Frequencies

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sorted-frequency/1)

### Problem Description

**Task:** You are given an integer array arr[]. You need to return the distinct elements of array in increasing order along with their frequencies.Examples:Input: arr[] = [3, 3, 2, 2, 1, 4]

#### Examples

##### Example 1

- **Output:**
```text
[[10 1], [20 1], [30 1]]
```
- **Explanation:** All elements appear once only.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-03 22:55:05
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def freqSorted(self, arr: list[int]) -> list[list[int]]:
        freq = {}

        # Count frequency of each element
        for num in arr:
            freq[num] = freq.get(num, 0) + 1

        # Return elements in increasing order with frequencies
        return [[num, freq[num]] for num in sorted(freq)]
```

*Generated on: 12/3/2026, 10:55:56 PM*