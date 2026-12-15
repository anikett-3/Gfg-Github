## 01. Easy Java Solution !

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/find-distinct-elements--130928/1?source=explore)

### Problem Description

**Task:** Given an integer array arr[], return the count of all the distinct elements in an arrayExamples:Input: arr[] = [2, 2, 3, 2]

#### Examples

##### Example 1

- **Output:**
```text
5Explanation: Distinct elements are {12, 1, 14, 3, 16}Input: arr[] = [1, 1, 1, 1]Output: 1Explanation: Only one distinct element {1}
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (5)

#### Solution 1 (Python)

- **Submitted:** 2026-12-15 22:09:06
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countDistinct(self, arr: list[int]) -> int:
        return len(set(arr))
```

#### Solution 2 (Python)

- **Submitted:** 2026-12-08 21:51:51
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def countDistinct(self, arr: list[int]) -> int:
        return len(set(arr))
```

#### Solution 3 (Python)

- **Submitted:** 2026-10-05 19:12:56
- **Status:** Correct
- **Marks:** 0

```python
// import java.util.*;

// class Solution {
//     public int countDistinct(int arr[]) {

//         Map<Integer, Integer> freq = new HashMap<>();

//         for(int i = 0; i < arr.length; i++){
//             freq.put(arr[i], freq.getOrDefault(arr[i], 0) + 1);
//         }

//         return freq.size();
//                             // Yahan freq.size() directly bata dega kitni unique keys hain.
//     }
// }



// // // -->yaha hum  HashMap ki jagah HashSet use kar satkte hai ,
// // // because hume sirf distinct elements count karne hain, frequency nahi.

import java.util.*;

class Solution {
    public int countDistinct(int arr[]) {

        Set<Integer> distinct = new HashSet<>();

        for(int i = 0; i < arr.length; i++){
            distinct.add(arr[i]);
        }

        return distinct.size();
    }
}
```

#### Solution 4 (Python)

- **Submitted:** 2026-09-30 22:16:54
- **Status:** Correct
- **Marks:** 0

```python
// import java.util.*;

// class Solution {
//     public int countDistinct(int arr[]) {

//         Map<Integer, Integer> freq = new HashMap<>();

//         for(int i = 0; i < arr.length; i++){
//             freq.put(arr[i], freq.getOrDefault(arr[i], 0) + 1);
//         }

//         return freq.size();
//                             // Yahan freq.size() directly bata dega kitni unique keys hain.
//     }
// }



// // // yaha hum  HashMap ki jagah HashSet use kar satkte hai ,
// // // because hume sirf distinct elements count karne hain, frequency nahi.

import java.util.*;

class Solution {
    public int countDistinct(int arr[]) {

        Set<Integer> distinct = new HashSet<>();

        for(int i = 0; i < arr.length; i++){
            distinct.add(arr[i]);
        }

        return distinct.size();
    }
}
```

#### Solution 5 (Python)

- **Submitted:** 2026-09-29 18:28:15
- **Status:** Correct
- **Marks:** 1

```python
import java.util.*;

class Solution {
    public int countDistinct(int arr[]) {

        Map<Integer, Integer> freq = new HashMap<>();

        for(int i = 0; i < arr.length; i++){
            freq.put(arr[i], freq.getOrDefault(arr[i], 0) + 1);
        }

        return freq.size();
                            // Yahan freq.size() directly bata dega kitni unique keys hain.
    }
}
```

*Generated on: 12/15/2026, 10:11:24 PM*