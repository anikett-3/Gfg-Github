## 01. Logical Operators

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/logical-operators-1605596247--132814/1?selectedLang=python3&source=python-programming-360)

### Problem Description

**Task:** Given two boolean variables x and y, perform the following logical operations:p: Logical AND of x and y.q: Logical OR of x and y.r: Logical NOT of x.s: Logical NOT of y.Examples:Input: x = true, y = falseOutput: false true false trueExplanation: The given logical operations are performed:Logical AND of x and y = falseLogical OR of x and y = trueLogical NOT of x = falseLogical NOT of y = trueHence, the output is false true false true.Input: x = true, y = trueOutput: true true false falseExplanation: The given logical operations are performed:Logical AND of x and y = trueLogical OR of x and y = trueLogical NOT of x = falseLogical NOT of y = falseHence, the output is true true false false.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Python)

- **Submitted:** 2026-12-25 23:01:40
- **Status:** Correct
- **Marks:** 1

```python
x = input().strip().lower() == "true"
y = input().strip().lower() == "true"

p = x and y
q = x or y
r = not x
s = not y

print(f"{str(p).lower()} {str(q).lower()} {str(r).lower()} {str(s).lower()}",
      end="")
```

*Generated on: 12/25/2026, 11:04:58 PM*