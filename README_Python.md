# Python Pattern Printing – 30 Questions with Python Programs

## Easy Level (1–10)

### 1. Solid Square Star Pattern

```python
# Given a number n, print a solid square of stars with n rows and n columns.
# Input: n = 4
# Output:
# * * * *
# * * * *
# * * * *
# * * * *

n = int(input())

for i in range(n):
    for j in range(n):
        print("*", end=" ")
    print()
```

### 2. Right-Angled Triangle Pattern

```python
# Given a number n, print a right-angled triangle of stars with n rows.
# Input: n = 5
# Output:
# *
# * *
# * * *
# * * * *
# * * * * *

n = int(input())

for i in range(1, n + 1):
    for j in range(i):
        print("*", end=" ")
    print()
```

### 3. Inverted Right-Angled Triangle Pattern

```python
# Given a number n, print an inverted right-angled triangle of stars with n rows.
# Input: n = 4
# Output:
# * * * *
# * * *
# * *
# *

n = int(input())

for i in range(n, 0, -1):
    for j in range(i):
        print("*", end=" ")
    print()
```

### 4. Right-Aligned Triangle Pattern

```python
# Given a number n, print a right-aligned right-angled triangle of stars.
# Input: n = 5
# Output:
#         *
#       * *
#     * * *
#   * * * *
# * * * * *

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i) + "* " * i)
```

### 5. Pyramid Star Pattern

```python
# Given a number n, print a centered pyramid of stars with n rows.
# Input: n = 4
# Output:
#       *
#     * * *
#   * * * * *
# * * * * * * *

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

### 6. Inverted Pyramid Star Pattern

```python
# Given a number n, print an inverted centered pyramid of stars with n rows.
# Input: n = 4
# Output:
# * * * * * * *
#   * * * * *
#     * * *
#       *

n = int(input())

for i in range(n, 0, -1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

### 7. Diamond Star Pattern

```python
# Given a number n, print a diamond pattern with 2*n-1 rows.
# Input: n = 3
# Output:
#     *
#   * * *
# * * * * *
#   * * *
#     *

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i) + "* " * (2 * i - 1))

for i in range(n - 1, 0, -1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

### 8. Increasing Number Triangle

```python
# Given a number n, print numbers from 1 to the current row number.
# Input: n = 4
# Output:
# 1
# 1 2
# 1 2 3
# 1 2 3 4

n = int(input())

for i in range(1, n + 1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

### 9. Repeated Row Number Triangle

```python
# Given a number n, print the row number i exactly i times on row i.
# Input: n = 4
# Output:
# 1
# 2 2
# 3 3 3
# 4 4 4 4

n = int(input())

for i in range(1, n + 1):
    for j in range(i):
        print(i, end=" ")
    print()
```

### 10. Floyd's Triangle

```python
# Given a number n, print Floyd's triangle using consecutive natural numbers.
# Input: n = 4
# Output:
# 1
# 2 3
# 4 5 6
# 7 8 9 10

n = int(input())
number = 1

for i in range(1, n + 1):
    for j in range(i):
        print(number, end=" ")
        number += 1
    print()
```

## Intermediate Level (11–20)

### 11. Inverted Number Triangle

```python
# Given a number n, print an inverted number triangle starting from 1 on every row.
# Input: n = 5
# Output:
# 1 2 3 4 5
# 1 2 3 4
# 1 2 3
# 1 2
# 1

n = int(input())

for i in range(n, 0, -1):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
```

### 12. Binary 0–1 Triangle

```python
# Given a number n, print a triangle of alternating 0s and 1s, starting with 1.
# Input: n = 5
# Output:
# 1
# 0 1
# 1 0 1
# 0 1 0 1
# 1 0 1 0 1

n = int(input())

for i in range(1, n + 1):
    for j in range(1, i + 1):
        value = 1 if (i + j) % 2 == 0 else 0
        print(value, end=" ")
    print()
```

### 13. Alphabet Triangle

```python
# Given a number n, print an alphabet triangle starting from A on every row.
# Input: n = 4
# Output:
# A
# A B
# A B C
# A B C D

n = int(input())

for i in range(1, n + 1):
    for j in range(i):
        print(chr(ord("A") + j), end=" ")
    print()
```

### 14. Repeated Alphabet Triangle

```python
# Given a number n, print the alphabet for the current row i exactly i times.
# Input: n = 4
# Output:
# A
# B B
# C C C
# D D D D

n = int(input())

for i in range(1, n + 1):
    letter = chr(ord("A") + i - 1)
    for j in range(i):
        print(letter, end=" ")
    print()
```

### 15. Palindromic Number Pyramid

```python
# Given a number n, print a centered number pyramid that increases and then decreases on each row.
# Input: n = 4
# Output:
#       1
#     1 2 1
#   1 2 3 2 1
# 1 2 3 4 3 2 1

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(1, i + 1):
        print(j, end=" ")
    for j in range(i - 1, 0, -1):
        print(j, end=" ")
    print()
```

### 16. Hollow Square Star Pattern

```python
# Given a number n, print an n-by-n hollow square using stars on the boundary only.
# Input: n = 5
# Output:
# * * * * *
# *       *
# *       *
# *       *
# * * * * *

n = int(input())

for i in range(n):
    for j in range(n):
        if i == 0 or i == n - 1 or j == 0 or j == n - 1:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 17. Hollow Right-Angled Triangle

```python
# Given a number n, print a hollow right-angled triangle with a completely filled bottom row.
# Input: n = 5
# Output:
# *
# * *
# *   *
# *     *
# * * * * *

n = int(input())

for i in range(1, n + 1):
    for j in range(1, i + 1):
        if j == 1 or j == i or i == n:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 18. Hollow Pyramid

```python
# Given a number n, print a centered hollow pyramid with stars on its boundary and base.
# Input: n = 4
# Output:
#       *
#     *   *
#   *       *
# * * * * * * *

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(1, 2 * i):
        if j == 1 or j == 2 * i - 1 or i == n:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 19. Hollow Diamond

```python
# Given a number n, print a hollow diamond with 2*n-1 rows.
# Input: n = 4
# Output:
#       *
#     *   *
#   *       *
# *           *
#   *       *
#     *   *
#       *

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(1, 2 * i):
        if j == 1 or j == 2 * i - 1:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()

for i in range(n - 1, 0, -1):
    print("  " * (n - i), end="")
    for j in range(1, 2 * i):
        if j == 1 or j == 2 * i - 1:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 20. Mirrored Star Triangles

```python
# Given a number n, print two mirrored right-angled star triangles with a gap between them.
# Input: n = 4
# Output:
# *             *
# * *         * *
# * * *     * * *
# * * * * * * * *

n = int(input())

for i in range(1, n + 1):
    print("* " * i + "  " * (2 * (n - i)) + "* " * i)
```

## Hard Level (21–30)

### 21. Butterfly Star Pattern

```python
# Given a number n, print a butterfly pattern using two star triangles.
# Input: n = 4
# Output:
# *             *
# * *         * *
# * * *     * * *
# * * * * * * * *
# * * * * * * * *
# * * *     * * *
# * *         * *
# *             *

n = int(input())

for i in range(1, n + 1):
    print("* " * i + "  " * (2 * (n - i)) + "* " * i)

for i in range(n, 0, -1):
    print("* " * i + "  " * (2 * (n - i)) + "* " * i)
```

### 22. Hourglass Star Pattern

```python
# Given a number n, print an hourglass pattern with 2*n-1 rows.
# Input: n = 4
# Output:
# * * * * * * *
#   * * * * *
#     * * *
#       *
#     * * *
#   * * * * *
# * * * * * * *

n = int(input())

for i in range(n, 0, -1):
    print("  " * (n - i) + "* " * (2 * i - 1))

for i in range(2, n + 1):
    print("  " * (n - i) + "* " * (2 * i - 1))
```

### 23. Pascal's Triangle

```python
# Given a number n, print the first n rows of Pascal's triangle.
# Input: n = 5
# Output:
#         1
#       1   1
#     1   2   1
#   1   3   3   1
# 1   4   6   4   1

n = int(input())

for i in range(n):
    print("    " * (n - i - 1), end="")
    value = 1
    for j in range(i + 1):
        print(f"{value:4d}", end="")
        value = value * (i - j) // (j + 1)
    print()
```

### 24. Concentric Square Number Pattern

```python
# Given a number n, print a (2*n-1)-by-(2*n-1) square with decreasing numbers toward the center.
# Input: n = 3
# Output:
# 3 3 3 3 3
# 3 2 2 2 3
# 3 2 1 2 3
# 3 2 2 2 3
# 3 3 3 3 3

n = int(input())
size = 2 * n - 1

for i in range(size):
    for j in range(size):
        distance = min(i, j, size - 1 - i, size - 1 - j)
        print(n - distance, end=" ")
    print()
```

### 25. Palindromic Alphabet Pyramid

```python
# Given a number n, print a centered alphabet pyramid that increases and then decreases on each row.
# Input: n = 4
# Output:
#       A
#     A B A
#   A B C B A
# A B C D C B A

n = int(input())

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(i):
        print(chr(ord("A") + j), end=" ")
    for j in range(i - 2, -1, -1):
        print(chr(ord("A") + j), end=" ")
    print()
```

### 26. X Star Pattern

```python
# Given an odd positive number n, print an n-by-n X pattern using stars.
# Input: n = 5
# Output:
# *       *
#   *   *
#     *
#   *   *
# *       *

n = int(input())

for i in range(n):
    for j in range(n):
        if i == j or i + j == n - 1:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 27. Plus (+) Star Pattern

```python
# Given an odd positive number n, print an n-by-n plus pattern using stars.
# Input: n = 5
# Output:
#     *
#     *
# * * * * *
#     *
#     *

n = int(input())
middle = n // 2

for i in range(n):
    for j in range(n):
        if i == middle or j == middle:
            print("*", end=" ")
        else:
            print(" ", end=" ")
    print()
```

### 28. Spiral Number Matrix

```python
# Given a number n, fill an n-by-n matrix with numbers from 1 to n*n in clockwise spiral order.
# Input: n = 4
# Output:
#   1  2  3  4
#  12 13 14  5
#  11 16 15  6
#  10  9  8  7

n = int(input())

if n < 1 or n > 100:
    raise SystemExit("Enter n between 1 and 100.")

matrix = [[0] * n for _ in range(n)]
top, bottom = 0, n - 1
left, right = 0, n - 1
number = 1

while top <= bottom and left <= right:
    for j in range(left, right + 1):
        matrix[top][j] = number
        number += 1
    top += 1

    for i in range(top, bottom + 1):
        matrix[i][right] = number
        number += 1
    right -= 1

    if top <= bottom:
        for j in range(right, left - 1, -1):
            matrix[bottom][j] = number
            number += 1
        bottom -= 1

    if left <= right:
        for i in range(bottom, top - 1, -1):
            matrix[i][left] = number
            number += 1
        left += 1

for row in matrix:
    print("".join(f"{value:3d}" for value in row))
```

### 29. Snake Number Matrix

```python
# Given a number n, print an n-by-n matrix filled with consecutive numbers in a snake pattern.
# Input: n = 4
# Output:
#  1  2  3  4
#  8  7  6  5
#  9 10 11 12
# 16 15 14 13

n = int(input())

if n < 1 or n > 100:
    raise SystemExit("Enter n between 1 and 100.")

matrix = [[0] * n for _ in range(n)]
number = 1

for i in range(n):
    if i % 2 == 0:
        for j in range(n):
            matrix[i][j] = number
            number += 1
    else:
        for j in range(n - 1, -1, -1):
            matrix[i][j] = number
            number += 1

for row in matrix:
    print("".join(f"{value:3d}" for value in row))
```

### 30. Centered Floyd's Triangle

```python
# Given a number n, print a centered triangle with 1, 3, 5, ... consecutive numbers in each row.
# Input: n = 4
# Output:
#       1
#     2 3 4
#   5 6 7 8 9
# 10 11 12 13 14 15 16

n = int(input())
number = 1

for i in range(1, n + 1):
    print("  " * (n - i), end="")
    for j in range(2 * i - 1):
        print(number, end=" ")
        number += 1
    print()
```
