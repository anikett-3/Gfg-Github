## 01. Prime Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/prime-number2314/1?source=explore)

### Problem Description

**Task:** Given a number n, find if it is a prime number or not.Examples :Input: n = 7

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** 1 has only one divisor (1 itself), which is not sufficient for it to be considered prime.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(sqrt(n))
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-22 21:04:10
- **Status:** Correct
- **Marks:** 0

```python
import math
class Solution:
    def isPrime(self, n: int) -> bool:
        # code here
        if(n<=1):
            return False
        for i in range (2,int(math.sqrt(n)+1)):
            if (n%i==0):
                return False
        return True
```

#### Solution 2 (Python)

- **Submitted:** 2026-10-30 22:37:07
- **Status:** Correct
- **Marks:** 0

```python
import math
class Solution:
    def isPrime(self, n):
        # code here
        if(n<2):
            return False
        if(n == 2):
            return True
        isPrime = True
        for i in range(2, int(math.sqrt(n))+1):
                if(n%i== 0):
                    isPrime = False
        return isPrime
```

#### Solution 3 (Python)

- **Submitted:** 2026-10-30 22:33:05
- **Status:** Correct
- **Marks:** 2

```python
import math
class Solution:
    def isPrime(self, n):
        # code here
        if(n<2):
            return False
        if(n == 2):
            return True
        isPrime = True
        for i in range(2, int(math.sqrt(n)+1)):
                if(n%i== 0):
                    isPrime = False
        return isPrime
```

*Generated on: 12/22/2026, 9:04:38 PM*