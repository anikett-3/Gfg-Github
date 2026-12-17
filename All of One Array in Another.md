## 01. All of One Array in Another

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/array-subset-of-another-array2317/1?source=explore)

### Problem Description

**Task:** Given two arrays a[] and b[], check whether every element of b[] is present in a[] with at least the same frequency.Return true if all elements of b[] are present in a[] with the required frequency; otherwise, return false.Examples:Input: a[] = [11, 7, 1, 13, 21, 3, 7, 3], b[] = [11, 3, 7, 1, 7]

#### Examples

##### Example 1

- **Output:**
```text
false
```
- **Explanation:** Element 3 is not present in a[].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (3)

#### Solution 1 (Python)

- **Submitted:** 2026-12-17 12:46:12
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def isArrayPresent(self, a, b):
        # code here
        
    
        freq_dict  = {}
        for num in a :
            freq_dict[num] = freq_dict.get(num ,0)+1
            
        for x in b :
            if (x not in freq_dict):
                return False
                
            if freq_dict[x] == 0:
                return False
            
            freq_dict[x] = freq_dict[x] - 1
        
        return True 
    
    
'''
Problem kya hai?

Tumhe 2 arrays a aur b diye gaye hain.

Check karna hai ki array b ka har element, array a mein kam se kam utni baar present hai ya nahi, jitni baar woh b mein hai.

- Sab elements required frequency ke saath present hain → True
- Koi element missing hai ya frequency kam hai → False

Hamara solution kya kar raha hai?

Hum ek dictionary use kar rahe hain.

1. First loop: Array a ke har element ki frequency dictionary mein store karta hai.

2. Second loop: Array b ke har element ko check karta hai:

- Element dictionary mein nahi hai → False
- Element ki frequency 0 hai → False
- Otherwise, uski frequency 1 se decrease kar deta hai.

3. Finally: Agar saare elements successfully check ho jaate hain, toh True return karta hai.

Ek line mein logic

Count the frequency of elements in a, then consume those frequencies while traversing b.

Complexity

- Time: O(n + m)
- Space: O(k), where k is the number of distinct elements in a.

Yaad rakhna: Hum frequency decrease isliye kar rahe hain taaki same element ko array b mein jitni baar required hai, utni baar hi match kar sakein.
'''
```

#### Solution 2 (Python)

- **Submitted:** 2026-10-27 21:22:11
- **Status:** Correct
- **Marks:** 0

```python
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean isSubset(int a[], int b[]) {
        // code here-->
        //
        // Frequency map for array a
        Map<Integer, Integer> freqA = new HashMap<>();
        for (int num : a) {
            freqA.put(num, freqA.getOrDefault(num, 0) + 1);
        }

        // Check each element in b against freqA
        for (int num : b) {
            int count = freqA.getOrDefault(num, 0);
            if (count == 0) {
                return false; // Element not found enough times
            }
            freqA.put(num, count - 1); // Reduce count for duplicates
        }

        return true; // All elements matched
    }
}
```

#### Solution 3 (Python)

- **Submitted:** 2026-10-06 21:39:21
- **Status:** Correct
- **Marks:** 1

```python
import java.util.HashMap;
import java.util.Map;

class Solution {
    public boolean isSubset(int a[], int b[]) {
        // Frequency map for array a
        Map<Integer, Integer> freqA = new HashMap<>();
        for (int num : a) {
            freqA.put(num, freqA.getOrDefault(num, 0) + 1);
        }

        // Check each element in b against freqA
        for (int num : b) {
            int count = freqA.getOrDefault(num, 0);
            if (count == 0) {
                return false; // Element not found enough times
            }
            freqA.put(num, count - 1); // Reduce count for duplicates
        }

        return true; // All elements matched
    }
}
```

*Generated on: 12/17/2026, 12:47:55 PM*