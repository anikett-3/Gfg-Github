## 01. le re lund ke

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bitwise-right-shift/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given two positive integers a and b, perform a right bitwise shift of a by b positions, followed by a left bitwise shift of a by b positions. Print both results separated by a space, followed by new line.Examples:Input: a = 5, b = 2

#### Examples

##### Example 1

- **Output:**
```text
2 8
```
- **Explanation:** 4 in binary is 100. Shifting right by 1 gives 010, which equals 2. Shifting left by 1 gives 1000, which equals 8.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-26 22:05:18
- **Status:** Correct
- **Marks:** 1

```python
a = int(input())
b = int(input())

print(a >> b, a << b)
```

*Generated on: 12/26/2026, 10:06:26 PM*