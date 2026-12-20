## 01. Highest and Lowest Frequencies

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/difference-between-highest-and-lowest-occurrence4613/1?source=explore)

### Problem Description

**Task:** Given an array, the task is to find the difference between the highest occurrence and lowest occurrence of any numbers in an array. If only one type of element is present in the array return 0Examples:Input: arr[] = [1, 2, 2]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Lowest occurring element (2) occurs once. Highest occurring element (7) occurs 3 times

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-20 23:31:27
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def findDiff(self, arr):
        # code here
    
        freq_dict = {}
        
        for i in arr:
            freq_dict[i] = freq_dict.get(i,0)+1
            
            
        # a = max(freq_dict.values()) 
        # b = min(freq_dict.values())
        # sub = a-b 
        
        
        sub = max(freq_dict.values()) - min(freq_dict.values())
    
        return sub
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-18 23:21:38
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def findDiff(self, arr):
        # code here
    
        freq_dict = {}
        
        for i in arr:
            freq_dict[i] = freq_dict.get(i,0)+1
            
            
        # a = max(freq_dict.values()) 
        # b = min(freq_dict.values())
        # sub = a-b 
        
        
        sub = max(freq_dict.values()) - min(freq_dict.values())
    
        return sub
```

*Generated on: 12/20/2026, 11:31:57 PM*