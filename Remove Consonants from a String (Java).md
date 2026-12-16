## 01. Remove Consonants from a String (Java)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/c-program-to-remove-consonants-from-a-string1945/1?source=explore)

### Problem Description

**Task:** Given a string s, remove all consonants and return the modified string containing only vowels.
If the string does not contain any vowels, return an empty string.

#### Examples

##### Example 1

- **Input:**
```text
s = "abEkipo"
```
- **Output:**
```text
"aEio"
```
- **Explanation:** a, E, i, o are only vowels in the string.

##### Example 2

- **Input:**
```text
s = "rrty"
```
- **Output:**
```text
""Explanation: There are no vowels.
```

#### Constraints

- **1.** `1 ≤ n ≤ 10⁵, n is length of the stringThe string should consist of only alphabets.`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Python)

- **Submitted:** 2026-12-16 23:09:42
- **Status:** Correct
- **Marks:** 0

```python
class Solution:
    def remConsonants(self, s):
        return ''.join(ch for ch in s if ch in 'aeiouAEIOU')
```

#### Solution 2 (Python)

- **Submitted:** 2026-11-29 21:20:12
- **Status:** Correct
- **Marks:** 1

```python
class Solution:
    def remConsonants(self, s):
        return ''.join(ch for ch in s if ch in 'aeiouAEIOU')
```

*Generated on: 12/16/2026, 11:10:52 PM*