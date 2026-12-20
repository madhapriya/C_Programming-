# C Pattern Printing – 30 Questions with C Programs

## Easy Level (1–10)

### 1. Solid Square Star Pattern

```c
// Given a number n, print a solid square of stars with n rows and n columns.
// Input: n = 4
// Output:
// * * * *
// * * * *
// * * * *
// * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 2. Right-Angled Triangle Pattern

```c
// Given a number n, print a right-angled triangle of stars with n rows.
// Input: n = 5
// Output:
// *
// * *
// * * *
// * * * *
// * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 3. Inverted Right-Angled Triangle Pattern

```c
// Given a number n, print an inverted right-angled triangle of stars with n rows.
// Input: n = 4
// Output:
// * * * *
// * * *
// * *
// *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 4. Right-Aligned Triangle Pattern

```c
// Given a number n, print a right-aligned right-angled triangle of stars.
// Input: n = 5
// Output:
//         *
//       * *
//     * * *
//   * * * *
// * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n - i; j++) {
            printf("  ");
        }
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 5. Pyramid Star Pattern

```c
// Given a number n, print a centered pyramid of stars with n rows.
// Input: n = 4
// Output:
//       *
//     * * *
//   * * * * *
// * * * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n - i; j++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 6. Inverted Pyramid Star Pattern

```c
// Given a number n, print an inverted centered pyramid of stars with n rows.
// Input: n = 4
// Output:
// * * * * * * *
//   * * * * *
//     * * *
//       *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= n - i; j++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 7. Diamond Star Pattern

```c
// Given a number n, print a diamond pattern with 2*n-1 rows.
// Input: n = 3
// Output:
//     *
//   * * *
// * * * * *
//   * * *
//     *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n - i; j++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    for (int i = n - 1; i >= 1; i--) {
        for (int j = 1; j <= n - i; j++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 8. Increasing Number Triangle

```c
// Given a number n, print numbers from 1 to the current row number.
// Input: n = 4
// Output:
// 1
// 1 2
// 1 2 3
// 1 2 3 4

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        printf("\n");
    }

    return 0;
}
```

### 9. Repeated Row Number Triangle

```c
// Given a number n, print the row number i exactly i times on row i.
// Input: n = 4
// Output:
// 1
// 2 2
// 3 3 3
// 4 4 4 4

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", i);
        }
        printf("\n");
    }

    return 0;
}
```

### 10. Floyd's Triangle

```c
// Given a number n, print Floyd's triangle using consecutive natural numbers.
// Input: n = 4
// Output:
// 1
// 2 3
// 4 5 6
// 7 8 9 10

#include <stdio.h>

int main(void) {
    int n;
    int number = 1;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", number);
            number++;
        }
        printf("\n");
    }

    return 0;
}
```

## Intermediate Level (11–20)

### 11. Inverted Number Triangle

```c
// Given a number n, print an inverted number triangle starting from 1 on every row.
// Input: n = 5
// Output:
// 1 2 3 4 5
// 1 2 3 4
// 1 2 3
// 1 2
// 1

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        printf("\n");
    }

    return 0;
}
```

### 12. Binary 0–1 Triangle

```c
// Given a number n, print a triangle of alternating 0s and 1s, starting with 1.
// Input: n = 5
// Output:
// 1
// 0 1
// 1 0 1
// 0 1 0 1
// 1 0 1 0 1

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%d ", (i + j) % 2 == 0 ? 1 : 0);
        }
        printf("\n");
    }

    return 0;
}
```

### 13. Alphabet Triangle

```c
// Given a number n, print an alphabet triangle starting from A on every row.
// Input: n = 4
// Output:
// A
// A B
// A B C
// A B C D

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 0; j < i; j++) {
            printf("%c ", 'A' + j);
        }
        printf("\n");
    }

    return 0;
}
```

### 14. Repeated Alphabet Triangle

```c
// Given a number n, print the alphabet for the current row i exactly i times.
// Input: n = 4
// Output:
// A
// B B
// C C C
// D D D D

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("%c ", 'A' + i - 1);
        }
        printf("\n");
    }

    return 0;
}
```

### 15. Palindromic Number Pyramid

```c
// Given a number n, print a centered number pyramid that increases and then decreases on each row.
// Input: n = 4
// Output:
//       1
//     1 2 1
//   1 2 3 2 1
// 1 2 3 4 3 2 1

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= i; j++) {
            printf("%d ", j);
        }
        for (int j = i - 1; j >= 1; j--) {
            printf("%d ", j);
        }
        printf("\n");
    }

    return 0;
}
```

### 16. Hollow Square Star Pattern

```c
// Given a number n, print an n-by-n hollow square using stars on the boundary only.
// Input: n = 5
// Output:
// * * * * *
// *       *
// *       *
// *       *
// * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            if (i == 1 || i == n || j == 1 || j == n) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 17. Hollow Right-Angled Triangle

```c
// Given a number n, print a hollow right-angled triangle with a completely filled bottom row.
// Input: n = 5
// Output:
// *
// * *
// *   *
// *     *
// * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            if (j == 1 || j == i || i == n) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 18. Hollow Pyramid

```c
// Given a number n, print a centered hollow pyramid with stars on its boundary and base.
// Input: n = 4
// Output:
//       *
//     *   *
//   *       *
// * * * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            if (j == 1 || j == 2 * i - 1 || i == n) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 19. Hollow Diamond

```c
// Given a number n, print a hollow diamond with 2*n-1 rows.
// Input: n = 4
// Output:
//       *
//     *   *
//   *       *
// *           *
//   *       *
//     *   *
//       *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            if (j == 1 || j == 2 * i - 1) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    for (int i = n - 1; i >= 1; i--) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            if (j == 1 || j == 2 * i - 1) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 20. Mirrored Star Triangles

```c
// Given a number n, print two mirrored right-angled star triangles with a gap between them.
// Input: n = 4
// Output:
// *             *
// * *         * *
// * * *     * * *
// * * * * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        for (int s = 1; s <= 2 * (n - i); s++) {
            printf("  ");
        }
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

## Hard Level (21–30)

### 21. Butterfly Star Pattern

```c
// Given a number n, print a butterfly pattern using two star triangles.
// Input: n = 4
// Output:
// *             *
// * *         * *
// * * *     * * *
// * * * * * * * *
// * * * * * * * *
// * * *     * * *
// * *         * *
// *             *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        for (int s = 1; s <= 2 * (n - i); s++) {
            printf("  ");
        }
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    for (int i = n; i >= 1; i--) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        for (int s = 1; s <= 2 * (n - i); s++) {
            printf("  ");
        }
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 22. Hourglass Star Pattern

```c
// Given a number n, print an hourglass pattern with 2*n-1 rows.
// Input: n = 4
// Output:
// * * * * * * *
//   * * * * *
//     * * *
//       *
//     * * *
//   * * * * *
// * * * * * * *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = n; i >= 1; i--) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    for (int i = 2; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("* ");
        }
        printf("\n");
    }

    return 0;
}
```

### 23. Pascal's Triangle

```c
// Given a number n, print the first n rows of Pascal's triangle.
// Input: n = 5
// Output:
//         1
//       1   1
//     1   2   1
//   1   3   3   1
// 1   4   6   4   1

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        for (int s = 0; s < n - i - 1; s++) {
            printf("    ");
        }

        long long value = 1;
        for (int j = 0; j <= i; j++) {
            printf("%4lld", value);
            value = value * (i - j) / (j + 1);
        }
        printf("\n");
    }

    return 0;
}
```

### 24. Concentric Square Number Pattern

```c
// Given a number n, print a (2*n-1)-by-(2*n-1) square with decreasing numbers toward the center.
// Input: n = 3
// Output:
// 3 3 3 3 3
// 3 2 2 2 3
// 3 2 1 2 3
// 3 2 2 2 3
// 3 3 3 3 3

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    int size = 2 * n - 1;

    for (int i = 0; i < size; i++) {
        for (int j = 0; j < size; j++) {
            int top = i;
            int left = j;
            int bottom = size - 1 - i;
            int right = size - 1 - j;
            int minDistance = top;

            if (left < minDistance) minDistance = left;
            if (bottom < minDistance) minDistance = bottom;
            if (right < minDistance) minDistance = right;

            printf("%d ", n - minDistance);
        }
        printf("\n");
    }

    return 0;
}
```

### 25. Palindromic Alphabet Pyramid

```c
// Given a number n, print a centered alphabet pyramid that increases and then decreases on each row.
// Input: n = 4
// Output:
//       A
//     A B A
//   A B C B A
// A B C D C B A

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 0; j < i; j++) {
            printf("%c ", 'A' + j);
        }
        for (int j = i - 2; j >= 0; j--) {
            printf("%c ", 'A' + j);
        }
        printf("\n");
    }

    return 0;
}
```

### 26. X Star Pattern

```c
// Given an odd positive number n, print an n-by-n X pattern using stars.
// Input: n = 5
// Output:
// *       *
//   *   *
//     *
//   *   *
// *       *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i == j || i + j == n - 1) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 27. Plus (+) Star Pattern

```c
// Given an odd positive number n, print an n-by-n plus pattern using stars.
// Input: n = 5
// Output:
//     *
//     *
// * * * * *
//     *
//     *

#include <stdio.h>

int main(void) {
    int n;
    scanf("%d", &n);

    int middle = n / 2;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            if (i == middle || j == middle) {
                printf("* ");
            } else {
                printf("  ");
            }
        }
        printf("\n");
    }

    return 0;
}
```

### 28. Spiral Number Matrix

```c
// Given a number n, fill an n-by-n matrix with numbers from 1 to n*n in clockwise spiral order.
// Input: n = 4
// Output:
//   1  2  3  4
//  12 13 14  5
//  11 16 15  6
//  10  9  8  7

#include <stdio.h>

int main(void) {
    int n;
    int matrix[100][100];
    scanf("%d", &n);

    if (n < 1 || n > 100) {
        return 1;
    }

    int top = 0;
    int bottom = n - 1;
    int left = 0;
    int right = n - 1;
    int number = 1;

    while (top <= bottom && left <= right) {
        for (int j = left; j <= right; j++) {
            matrix[top][j] = number++;
        }
        top++;

        for (int i = top; i <= bottom; i++) {
            matrix[i][right] = number++;
        }
        right--;

        if (top <= bottom) {
            for (int j = right; j >= left; j--) {
                matrix[bottom][j] = number++;
            }
            bottom--;
        }

        if (left <= right) {
            for (int i = bottom; i >= top; i--) {
                matrix[i][left] = number++;
            }
            left++;
        }
    }

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            printf("%3d", matrix[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

### 29. Snake Number Matrix

```c
// Given a number n, print an n-by-n matrix filled with consecutive numbers in a snake pattern.
// Input: n = 4
// Output:
//  1  2  3  4
//  8  7  6  5
//  9 10 11 12
// 16 15 14 13

#include <stdio.h>

int main(void) {
    int n;
    int matrix[100][100];
    scanf("%d", &n);

    if (n < 1 || n > 100) {
        return 1;
    }

    int number = 1;

    for (int i = 0; i < n; i++) {
        if (i % 2 == 0) {
            for (int j = 0; j < n; j++) {
                matrix[i][j] = number++;
            }
        } else {
            for (int j = n - 1; j >= 0; j--) {
                matrix[i][j] = number++;
            }
        }
    }

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            printf("%3d", matrix[i][j]);
        }
        printf("\n");
    }

    return 0;
}
```

### 30. Centered Floyd's Triangle

```c
// Given a number n, print a centered triangle with 1, 3, 5, ... consecutive numbers in each row.
// Input: n = 4
// Output:
//       1
//     2 3 4
//   5 6 7 8 9
// 10 11 12 13 14 15 16

#include <stdio.h>

int main(void) {
    int n;
    int number = 1;
    scanf("%d", &n);

    for (int i = 1; i <= n; i++) {
        for (int s = 1; s <= n - i; s++) {
            printf("  ");
        }
        for (int j = 1; j <= 2 * i - 1; j++) {
            printf("%d ", number++);
        }
        printf("\n");
    }

    return 0;
}
```
