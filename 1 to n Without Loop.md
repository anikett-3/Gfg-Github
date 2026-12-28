## 01. 1 to n Without Loop

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-1-to-n-without-using-loops3621/1?source=explore)

### Problem Description

**Task:** Given a positive integer n, print numbers from 1 to n without using loops. Implement the function printTillN() to print the numbers from 1 to n as space-separated integers.Examples Input: n = 5

#### Examples

##### Example 1

- **Output:**
```text
1 2 3 4 5 6 7 8 9 10
```
- **Explanation:** We need to print numbers from 1 to 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-28 21:55:51
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def printTillN(self, n: int) -> None:
        # code here
        
        if(n == 0):
            return 
        
        
        self.printTillN(n-1)
        print(n,end=" ")
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-19 23:01:36
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def printTillN(self, n):
        #code here 
        if n == 0:
            return 
        self.printTillN(n-1)
        print(n,end=" ")
```

*Generated on: 12/28/2026, 9:56:32 PM*