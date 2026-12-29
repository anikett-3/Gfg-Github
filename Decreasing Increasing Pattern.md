## 01. Decreasing Increasing Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-pattern3549/1?source=explore)

### Problem Description

**Task:** Given an integer n, generate a sequence following these rules:Start with n and repeatedly subtract 5 until the number becomes less than or equal to 0.Then, repeatedly add 5 until the sequence reaches the original number n.Solve the problem without using loops.Examples:Input: n = -16

#### Examples

##### Example 1

- **Output:**
```text
[10, 5, 0, 5, 10]
```
- **Explanation:** The value decreases by 5 until it reaches 0:10 - > 5 - > 0. Then, 5 is repeatedly added until it returns to 10: 0 - > 5 - > 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-29 23:31:16
- **Status:** Correct
- **Marks:** 2

```python
# class Solution:
#     def pattern(self, n: int) -> list:

#         if n <= 0:
#             return [n]

#         result = [n]

#         temp = self.pattern(n - 5)

#         result.extend(temp)

#         result.append(n)

#         return result
        
        
class Solution:
    def pattern(self, n: int) -> list:
        if n <= 0:
            return [n]

        result = self.pattern(n - 5)
        result.insert(0, n)
        result.append(n)

        return result
```

*Generated on: 12/29/2026, 11:33:23 PM*