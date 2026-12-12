## 01. Kth call

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/kth-call--141631/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given a function utility() which prints count every time it is called. The function will be called by the driver's code n times. You just need to declare count variable in its right place in the code.Examples:Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
1 2
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-12 20:24:44
- **Status:** Correct
- **Marks:** 2

```python
class Solution:

    # declare the variable count here
    
    cnt = 0
    def utility(self):

        # make count variable global

        # Increase the count by 1
        self.cnt += 1

        # Print the count
        print(self.cnt, end=' ')
```

*Generated on: 12/12/2026, 8:31:00 PM*