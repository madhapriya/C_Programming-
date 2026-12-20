# NPTEL C Programming Assignments --- Java Solutions

**Weeks 1--8 \| 22 assignment questions \| Complete standalone
programs**

> The problem statements, input/output descriptions, constraints, and
> sample cases are transcribed from the uploaded PDF. The programs below
> are translations into Java.

## Contents

-   [Week 01 · Assignment 1 · Question 1: Three integers: all different
    or not](#week-1-assignment-1-question-1)
-   [Week 01 · Assignment 2 · Question 2: Check whether M is an exact
    multiple of N](#week-1-assignment-2-question-2)
-   [Week 01 · Assignment 3 · Question 3: Check whether a triplet is
    strictly descending](#week-1-assignment-3-question-3)
-   [Week 02 · Assignment 1 · Question 1: Determine whether a matrix is
    triangular](#week-2-assignment-1-question-1)
-   [Week 02 · Assignment 2 · Question 2: Count distinct values in a
    sorted sequence](#week-2-assignment-2-question-2)
-   [Week 02 · Assignment 3 · Question 3: Check whether a sequence has
    at least two distinct values](#week-2-assignment-3-question-3)
-   [Week 03 · Assignment 1 · Question 1: Find the k-th occurrence of an
    even integer](#week-3-assignment-1-question-1)
-   [Week 03 · Assignment 2 · Question 2: Calculate a moving average
    over three values](#week-3-assignment-2-question-2)
-   [Week 03 · Assignment 3 · Question 3: Check whether a sequence has
    at least two distinct values (repeated
    question)](#week-3-assignment-3-question-3)
-   [Week 04 · Assignment 1 · Question 1: Find the smallest value in the
    first array that is absent from the
    second](#week-4-assignment-1-question-1)
-   [Week 04 · Assignment 2 · Question 2: Count distinct numbers in an
    unsorted sequence](#week-4-assignment-2-question-2)
-   [Week 04 · Assignment 3 · Question 3: Find the longest prefix that
    occurs multiple times](#week-4-assignment-3-question-3)
-   [Week 05 · Assignment 1 · Question 1: Count the number of Collatz
    iterations to reach 1](#week-5-assignment-1-question-1)
-   [Week 05 · Assignment 2 · Question 2: Find the quadrant with the
    smallest minimum element](#week-5-assignment-2-question-2)
-   [Week 05 · Assignment 3 · Question 3: Reverse a line of characters
    using recursion](#week-5-assignment-3-question-3)
-   [Week 06 · Assignment 1 · Question 1: Check anagrams and count
    matching positions](#week-6-assignment-1-question-1)
-   [Week 06 · Assignment 2 · Question 2: Find the length of the longest
    run in a string](#week-6-assignment-2-question-2)
-   [Week 06 · Assignment 3 · Question 3: Find the number of distinct
    values in a modular orbit](#week-6-assignment-3-question-3)
-   [Week 07 · Assignment 1 · Question 1: Sort student records using
    subject marks and name](#week-7-assignment-1-question-1)
-   [Week 07 · Assignment 2 · Question 2: Keep only the last N elements
    of a linked list](#week-7-assignment-2-question-2)
-   [Week 08 · Assignment 1 · Question 1: Remove the first matching node
    from a doubly linked list](#week-8-assignment-1-question-1)
-   [Week 08 · Assignment 2 · Question 2: Split a number into Indian
    place-value components](#week-8-assignment-2-question-2)

------------------------------------------------------------------------

## Week 1 \| Assignment 1 \| Question 1

### Three integers: all different or not

**Problem**\
You will be given 3 integers as input. The inputs may or may not be
different from each other. Output 1 if all three inputs are different
from each other, and 0 if any input is repeated more than once.

**Input**\
Three integers on three lines.

**Output**\
Print 1 if the three inputs are different from each other; otherwise
print 0.

**Sample Input**

``` text
100
5
100
```

**Sample Output**

``` text
0
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        System.out.println((a == b || a == c || b == c) ? 0 : 1);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 1 \| Assignment 2 \| Question 2

### Check whether M is an exact multiple of N

**Problem**\
You are given two integers, say M and N. Check whether M is an exact
multiple of N, without using loops. Output 0 if M is not a multiple of
N. Output M/N if M is a multiple of N.

**Input**\
Two integers, M and N.

**Output**\
Print 0 if M is not a multiple of N. Otherwise print M/N.

**Sample Input**

``` text
100 5
```

**Sample Output**

``` text
20
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int m = sc.nextInt();
        int n = sc.nextInt();

        if (n != 0 && m % n == 0) {
            System.out.println(m / n);
        } else {
            System.out.println(0);
        }
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 1 \| Assignment 3 \| Question 3

### Check whether a triplet is strictly descending

**Problem**\
Input: a triplet of three numbers (a, b, c). Output 1 if a \> b \> c;
output 0 otherwise.

**Input**\
Three integers a, b and c.

**Output**\
Print 1 when a \> b and b \> c. Otherwise print 0.

**Sample Input**

``` text
1 -1 -4
```

**Sample Output**

``` text
1
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        System.out.println((a > b && b > c) ? 1 : 0);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 2 \| Assignment 1 \| Question 1

### Determine whether a matrix is triangular

**Problem**\
You are given an N x N matrix M. The main diagonal consists of M(0,0),
M(1,1), ..., M(N-1,N-1). The matrix is upper triangular if every entry
below the main diagonal is 0, and lower triangular if every entry above
the main diagonal is 0. A matrix is called triangular if it is upper
triangular, lower triangular, or both. Determine whether the given
matrix is triangular. You are not allowed to use arrays.

**Input**\
First, N, the size of the matrix. Then N rows, each containing N
integers separated by spaces.

**Output**\
Print yes if the input matrix is triangular; otherwise print no.

**Constraints**\
The matrix is square. Arrays must not be used.

**Sample Input**

``` text
3
1 0 0
0 1 0
1 1 2
```

**Sample Output**

``` text
yes
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        boolean isUpper = true;
        boolean isLower = true;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                int value = sc.nextInt();

                if (i > j && value != 0) {
                    isUpper = false;
                }
                if (i < j && value != 0) {
                    isLower = false;
                }
            }
        }

        System.out.println(isUpper || isLower ? "yes" : "no");
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 2 \| Assignment 2 \| Question 2

### Count distinct values in a sorted sequence

**Problem**\
You are given a sorted sequence of numbers, either in increasing or
decreasing order, ending with -1. You can assume that there are at least
two numbers before the ending -1. Let the sequence be x0, x1, ..., xn,
-1. Output the number of distinct elements in the sorted sequence. Do
not use arrays.

**Input**\
A sorted sequence of integers terminated by -1. The -1 is not part of
the sequence.

**Output**\
The number of distinct elements in the sequence.

**Constraints**\
The sequence is sorted in either increasing or decreasing order and
contains at least two values before -1. Do not use arrays.

**Sample Input**

``` text
5 4 4 3 -1
```

**Sample Output**

``` text
3
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int distinct = 0;
        int previous = 0;
        boolean first = true;

        while (sc.hasNextInt()) {
            int current = sc.nextInt();
            if (current == -1) {
                break;
            }

            if (first || current != previous) {
                distinct++;
                previous = current;
                first = false;
            }
        }

        System.out.println(distinct);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 2 \| Assignment 3 \| Question 3

### Check whether a sequence has at least two distinct values

**Problem**\
You are given a sequence of non-negative integers terminated by -1.
Output 1 if there are at least 2 distinct elements in the sequence and 0
if the sequence consists of only 1 distinct integer. The value -1 is not
part of the sequence. The sequence is not necessarily sorted. Do not use
arrays.

**Input**\
A sequence of non-negative integers terminated by -1.

**Output**\
Print 1 if at least two distinct values occur; otherwise print 0.

**Constraints**\
The sequence is not necessarily sorted. Do not use arrays.

**Sample Input**

``` text
1 1 1 2 -1
```

**Sample Output**

``` text
1
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Integer first = null;
        boolean foundDifferent = false;

        while (sc.hasNextInt()) {
            int value = sc.nextInt();
            if (value == -1) {
                break;
            }

            if (first == null) {
                first = value;
            } else if (value != first) {
                foundDifferent = true;
                break;
            }
        }

        System.out.println(foundDifferent ? 1 : 0);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 3 \| Assignment 1 \| Question 1

### Find the k-th occurrence of an even integer

**Problem**\
Write a function to find the k-th occurrence of an even integer in a
sequence of non-negative integers. The sequence ends with -1.

**Input**\
The input is in two lines. The first line contains a positive integer k.
The second line contains a sequence of non-negative integers terminated
by -1. The -1 is not part of the sequence.

**Output**\
If there are at least k even numbers in the sequence, output the k-th
even number. Otherwise output -1.

**Constraints**\
k is positive. Sequence values are non-negative integers and the
sequence ends with -1.

**Sample Input**

``` text
2
1 1 2 3 3 -1
```

**Sample Output**

``` text
-1
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    static int findEven(int k, Scanner sc) {
        int count = 0;

        while (sc.hasNextInt()) {
            int value = sc.nextInt();
            if (value == -1) {
                break;
            }

            if (value % 2 == 0) {
                count++;
                if (count == k) {
                    return value;
                }
            }
        }
        return -1;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int k = sc.nextInt();
        System.out.println(findEven(k, sc));
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 3 \| Assignment 2 \| Question 2

### Calculate a moving average over three values

**Problem**\
A moving average is used to identify the general trend in a sequence,
for example, daily stock prices or body weights. In this question,
output the moving average of a sequence of non-negative numbers. The
moving average is the sequence of averages of every three consecutive
entries: (x0+x1+x2)/3, (x1+x2+x3)/3, and so on. No average is output for
the first two numbers.

**Input**\
A sequence of non-negative floating-point numbers terminated by -1. The
-1 is not part of the sequence. There are at least 3 numbers in the
sequence.

**Output**\
Print the moving averages, each correct to one digit after the decimal
point.

**Constraints**\
The sequence contains at least 3 values and ends with -1.

**Sample Input**

``` text
70.8 70.9 71.2 70.7 70.2 -1
```

**Sample Output**

``` text
71.0 70.9 70.7
```

**Java Code**

``` java
import java.util.ArrayList;
import java.util.Locale;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        sc.useLocale(Locale.US);

        double a = sc.nextDouble();
        double b = sc.nextDouble();
        double c = sc.nextDouble();

        System.out.printf(Locale.US, "%.1f", (a + b + c) / 3.0);

        while (sc.hasNextDouble()) {
            double x = sc.nextDouble();
            if (x == -1.0) {
                break;
            }

            a = b;
            b = c;
            c = x;
            System.out.printf(Locale.US, " %.1f", (a + b + c) / 3.0);
        }

        System.out.println();
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 3 \| Assignment 3 \| Question 3

### Check whether a sequence has at least two distinct values (repeated question)

**Problem**\
You are given a sequence of non-negative integers terminated by -1.
Output 1 if there are at least 2 distinct elements in the sequence and 0
if the sequence consists of only 1 distinct integer. The value -1 is not
part of the sequence. The sequence is not necessarily sorted. Do not use
arrays.

**Input**\
A sequence of non-negative integers terminated by -1.

**Output**\
Print 1 if at least two distinct values occur; otherwise print 0.

**Constraints**\
The sequence is not necessarily sorted. Do not use arrays.

**Sample Input**

``` text
1 1 1 2 -1
```

**Sample Output**

``` text
1
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Integer first = null;
        boolean foundDifferent = false;

        while (sc.hasNextInt()) {
            int value = sc.nextInt();
            if (value == -1) {
                break;
            }

            if (first == null) {
                first = value;
            } else if (value != first) {
                foundDifferent = true;
                break;
            }
        }

        System.out.println(foundDifferent ? 1 : 0);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 4 \| Assignment 1 \| Question 1

### Find the smallest value in the first array that is absent from the second

**Problem**\
Given two arrays of integers, output the smallest number in the first
array that is not present in the second one.

**Input**\
The first line contains the size N1 of the first array. The next line
contains its elements. The next line contains the size N2 of the second
array. The following line contains its elements.

**Output**\
Output the smallest number occurring in the first array that does not
occur in the second. If there is no such number, output NO.

**Constraints**\
Both array sizes are smaller than 20. Each array element is an integer
that fits in the int data type.

**Sample Input**

``` text
3
2 3 4
4
1 3 5 7
```

**Sample Output**

``` text
2
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n1 = sc.nextInt();
        int[] a = new int[n1];
        for (int i = 0; i < n1; i++) {
            a[i] = sc.nextInt();
        }

        int n2 = sc.nextInt();
        int[] b = new int[n2];
        for (int i = 0; i < n2; i++) {
            b[i] = sc.nextInt();
        }

        boolean found = false;
        int answer = 0;

        for (int i = 0; i < n1; i++) {
            boolean present = false;
            for (int j = 0; j < n2; j++) {
                if (a[i] == b[j]) {
                    present = true;
                    break;
                }
            }

            if (!present && (!found || a[i] < answer)) {
                answer = a[i];
                found = true;
            }
        }

        if (found) {
            System.out.println(answer);
        } else {
            System.out.println("NO");
        }
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 4 \| Assignment 2 \| Question 2

### Count distinct numbers in an unsorted sequence

**Problem**\
Find the number of distinct numbers in a given sequence. The sequence
need not be sorted.

**Input**\
The input consists of two lines. The first line contains a positive
number N, where N is at most 1000. The second line contains N numbers
separated by spaces.

**Output**\
The number of distinct elements in the sequence.

**Constraints**\
1 \<= N \<= 1000.

**Sample Input**

``` text
4
1 2 3 1
```

**Sample Output**

``` text
3
```

**Java Code**

``` java
import java.util.HashSet;
import java.util.Scanner;
import java.util.Set;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        Set<Integer> distinct = new HashSet<>();

        for (int i = 0; i < n; i++) {
            distinct.add(sc.nextInt());
        }

        System.out.println(distinct.size());
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 4 \| Assignment 3 \| Question 3

### Find the longest prefix that occurs multiple times

**Problem**\
You are given a sequence of lower-case alphabetical characters A\[0\],
A\[1\], ..., A\[N-1\]. A prefix is an initial segment A\[0\], ...,
A\[K-1\], where 1 \<= K \<= N. Output the longest prefix that occurs
more than once in the sequence. If no prefix occurs again, output NO.
For example, in the string ababaa, the prefix aba occurs again, and it
is the longest prefix that does.

**Input**\
A string of lower-case alphabetical characters.

**Output**\
The longest prefix that occurs more than once, or NO if no prefix occurs
again.

**Constraints**\
The string length N is at most 100.

**Sample Input**

``` text
ababaa
```

**Sample Output**

``` text
aba
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.next();

        String answer = "NO";

        for (int length = s.length() - 1; length >= 1; length--) {
            String prefix = s.substring(0, length);
            if (s.indexOf(prefix, 1) != -1) {
                answer = prefix;
                break;
            }
        }

        System.out.println(answer);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 5 \| Assignment 1 \| Question 1

### Count the number of Collatz iterations to reach 1

**Problem**\
The Collatz function is defined for a positive integer n as follows: if
n is odd, f(n) = 3n + 1; if n is even, f(n) = n/2. Starting with n,
repeatedly apply the function until the value 1 is reached. Output the
number of applications required. For example, starting with 7 gives 22,
11, 34, 17, 52, 26, 13, 40, 20, 10, 5, 16, 8, 4, 2, 1, which takes 16
applications.

**Input**\
A positive integer n.

**Output**\
The number of applications of the Collatz function required to first
reach 1.

**Constraints**\
n \<= 32000.

**Sample Input**

``` text
7
```

**Sample Output**

``` text
16
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        long n = sc.nextLong();
        int steps = 0;

        while (n != 1) {
            if (n % 2 == 1) {
                n = 3 * n + 1;
            } else {
                n = n / 2;
            }
            steps++;
        }

        System.out.println(steps);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 5 \| Assignment 2 \| Question 2

### Find the quadrant with the smallest minimum element

**Problem**\
Consider a matrix M of integers and divide it into four sub-matrices
called quadrants. Output the quadrant number whose minimum element is
the smallest. If two or more quadrants have the same smallest minimum,
output the smallest quadrant index. Number the quadrants as Q1
(top-left), Q2 (top-right), Q3 (bottom-left), Q4 (bottom-right). If a
row or column count is odd, the first half must be one smaller than the
second half.

**Input**\
Two integers m and n, followed by m lines of n integers each,
representing an m x n matrix.

**Output**\
Print the number of the quadrant with the smallest minimum element.

**Constraints**\
m and n are greater than 1 and less than 12.

**Sample Input**

``` text
2 3
1 2 3
-1 3 4
```

**Sample Output**

``` text
3
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int m = sc.nextInt();
        int n = sc.nextInt();
        int rowSplit = m / 2;
        int colSplit = n / 2;

        int[] minimum = new int[4];
        boolean[] initialized = new boolean[4];

        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                int value = sc.nextInt();
                int quadrant;

                if (i < rowSplit) {
                    quadrant = (j < colSplit) ? 0 : 1;
                } else {
                    quadrant = (j < colSplit) ? 2 : 3;
                }

                if (!initialized[quadrant] || value < minimum[quadrant]) {
                    minimum[quadrant] = value;
                    initialized[quadrant] = true;
                }
            }
        }

        int best = 0;
        for (int q = 1; q < 4; q++) {
            if (minimum[q] < minimum[best]) {
                best = q;
            }
        }

        System.out.println(best + 1);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 5 \| Assignment 3 \| Question 3

### Reverse a line of characters using recursion

**Problem**\
Write a recursive program that inputs a line of characters from the
user. The line may contain blanks. Output the line with its characters
reversed. The input ends with EOF. You must use recursion and are not
allowed to use an array to store the input.

**Input**\
A line of characters, possibly containing blanks, followed by EOF.

**Output**\
The input line with its characters in reverse order.

**Constraints**\
Use recursion. Do not use an array to store the input.

**Sample Input**

``` text
This is easy
```

**Sample Output**

``` text
ysae si sihT
```

**Java Code**

``` java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;

public class Main {
    static BufferedReader reader =
        new BufferedReader(new InputStreamReader(System.in));

    static void reverseLine() throws IOException {
        int ch = reader.read();

        if (ch == -1 || ch == '\n') {
            return;
        }

        reverseLine();
        System.out.print((char) ch);
    }

    public static void main(String[] args) throws IOException {
        reverseLine();
        System.out.println();
    }
}
```

------------------------------------------------------------------------

## Week 6 \| Assignment 1 \| Question 1

### Check anagrams and count matching positions

**Problem**\
A string s is an anagram of another string t if the letters in s can be
rearranged to form t. A position i in s and t matches if s is an anagram
of t and s\[i\] == t\[i\]. Given two words s and t, output the number of
matching positions if s is an anagram of t, and -1 otherwise.

**Input**\
Two lines. The first contains the first string and the second contains
the second string. Each string has at most 100 characters.

**Output**\
If the strings are anagrams, output the number of matching positions.
Otherwise print -1.

**Constraints**\
Each string has length \<= 100. The strings contain lower-case English
letters.

**Sample Input**

``` text
butterfly
flutterby
```

**Sample Output**

``` text
2
```

**Java Code**

``` java
import java.util.Arrays;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String s = sc.nextLine();
        String t = sc.nextLine();

        if (s.length() != t.length()) {
            System.out.println(-1);
        } else {
            char[] a = s.toCharArray();
            char[] b = t.toCharArray();

            Arrays.sort(a);
            Arrays.sort(b);

            if (!Arrays.equals(a, b)) {
                System.out.println(-1);
            } else {
                int matches = 0;
                for (int i = 0; i < s.length(); i++) {
                    if (s.charAt(i) == t.charAt(i)) {
                        matches++;
                    }
                }
                System.out.println(matches);
            }
        }
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 6 \| Assignment 2 \| Question 2

### Find the length of the longest run in a string

**Problem**\
A run in a string is a substring consisting of two or more consecutive
occurrences of the same character. For example, the string mississippi
has three runs: ss, ss and pp. Given a string, output the length of the
longest run.

**Input**\
A string of length at most 100. The string is guaranteed to have at
least one run.

**Output**\
The length of the longest run in the string.

**Constraints**\
String length \<= 100.

**Sample Input**

``` text
abbaaacccc
```

**Sample Output**

``` text
4
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.next();

        int current = 1;
        int maximum = 1;

        for (int i = 1; i < s.length(); i++) {
            if (s.charAt(i) == s.charAt(i - 1)) {
                current++;
            } else {
                current = 1;
            }

            maximum = Math.max(maximum, current);
        }

        System.out.println(maximum);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 6 \| Assignment 3 \| Question 3

### Find the number of distinct values in a modular orbit

**Problem**\
You are given two positive integers M and N, where M \< N and N \<= 100.
The orbit of M with respect to N is the sequence M, (2*M) mod N,
(2\^2*M) mod N, and so on. Output the maximum number of distinct
integers in this orbit.

**Input**\
Two positive integers M and N.

**Output**\
The number of distinct integers in the orbit before a value repeats.

**Constraints**\
M \< N and N \<= 100.

**Sample Input**

``` text
5 8
```

**Sample Output**

``` text
4
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int m = sc.nextInt();
        int n = sc.nextInt();

        boolean[] seen = new boolean[n];
        int current = m;
        int count = 0;

        while (!seen[current]) {
            seen[current] = true;
            count++;
            current = (2 * current) % n;
        }

        System.out.println(count);
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 7 \| Assignment 1 \| Question 1

### Sort student records using subject marks and name

**Problem**\
Create a database of students. Each entry has a name (at most 128
characters) and marks in physics, chemistry and mathematics (each an
integer from 0 to 100). Output the students in this order: lower physics
marks first; if physics marks are equal, lower chemistry marks first; if
both are equal, lower mathematics marks first; if all marks are equal,
use dictionary order of the name.

**Input**\
The first line contains n, the number of students (1 \<= n \<= 100).
Each of the next n lines contains a name and marks in physics, chemistry
and mathematics, separated by spaces.

**Output**\
The sorted database of n lines. Print each record as
name-physics-chemistry-mathematics.

**Constraints**\
1 \<= n \<= 100. Each subject mark is between 0 and 100. Name length \<=
128 characters.

**Sample Input**

``` text
4
apurva 72 78 84
mayank 83 76 86
abha 72 79 75
jyoti 83 76 92
```

**Sample Output**

``` text
apurva-72-78-84
abha-72-79-75
mayank-83-76-86
jyoti-83-76-92
```

**Java Code**

``` java
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Scanner;

public class Main {
    static class Student {
        String name;
        int physics, chemistry, mathematics;

        Student(String name, int physics, int chemistry, int mathematics) {
            this.name = name;
            this.physics = physics;
            this.chemistry = chemistry;
            this.mathematics = mathematics;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();

        List<Student> students = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            String name = sc.next();
            int physics = sc.nextInt();
            int chemistry = sc.nextInt();
            int mathematics = sc.nextInt();

            students.add(new Student(name, physics, chemistry, mathematics));
        }

        students.sort(
            Comparator.comparingInt((Student s) -> s.physics)
                .thenComparingInt(s -> s.chemistry)
                .thenComparingInt(s -> s.mathematics)
                .thenComparing(s -> s.name)
        );

        for (Student s : students) {
            System.out.println(s.name + "-" + s.physics + "-"
                + s.chemistry + "-" + s.mathematics);
        }
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 7 \| Assignment 2 \| Question 2

### Keep only the last N elements of a linked list

**Problem**\
You are given a sequence of integers terminated by -1; -1 is not part of
the sequence. Next, you are given a positive number N. Create a linked
list with the input sequence as entries. Delete all but the last N
elements and print the resulting list. If N is longer than the linked
list, print -1.

**Input**\
A sequence of integers terminated by -1, followed by a positive integer
N.

**Output**\
The last N elements of the linked list, separated by a single space. If
N is greater than the list length, print -1.

**Constraints**\
N is positive. The sentinel -1 is not part of the list.

**Sample Input**

``` text
1 2 3 4 -1
3
```

**Sample Output**

``` text
2 3 4
```

**Java Code**

``` java
import java.util.ArrayList;
import java.util.List;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        List<Integer> values = new ArrayList<>();

        while (sc.hasNextInt()) {
            int value = sc.nextInt();
            if (value == -1) {
                break;
            }
            values.add(value);
        }

        int n = sc.nextInt();

        if (n > values.size()) {
            System.out.println(-1);
        } else {
            for (int i = values.size() - n; i < values.size(); i++) {
                if (i > values.size() - n) {
                    System.out.print(" ");
                }
                System.out.print(values.get(i));
            }
            System.out.println();
        }
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 8 \| Assignment 1 \| Question 1

### Remove the first matching node from a doubly linked list

**Problem**\
Write code to remove the first node in a doubly linked list containing a
specified number. The code to create the linked list is already given.
Complete the missing function; you may write additional functions if
needed.

**Input**\
A positive number N, followed by N integers, followed by an integer M.

**Output**\
The list after deleting the first occurrence of M. Print remaining
values separated by commas.

**Constraints**\
Delete only the first node containing the specified value.

**Sample Input**

``` text
5
10 20 30 20 40
20
```

**Sample Output**

``` text
10,30,20,40
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    static class Node {
        int data;
        Node prev;
        Node next;

        Node(int data) {
            this.data = data;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        Node head = null;
        Node tail = null;

        for (int i = 0; i < n; i++) {
            Node node = new Node(sc.nextInt());
            node.prev = tail;

            if (tail != null) {
                tail.next = node;
            } else {
                head = node;
            }
            tail = node;
        }

        int key = sc.nextInt();
        Node target = head;

        while (target != null && target.data != key) {
            target = target.next;
        }

        if (target != null) {
            if (target.prev != null) {
                target.prev.next = target.next;
            } else {
                head = target.next;
            }

            if (target.next != null) {
                target.next.prev = target.prev;
            } else {
                tail = target.prev;
            }
        }

        Node current = head;
        boolean first = true;

        while (current != null) {
            if (!first) {
                System.out.print(",");
            }
            System.out.print(current.data);
            first = false;
            current = current.next;
        }

        System.out.println();
        sc.close();
    }
}
```

------------------------------------------------------------------------

## Week 8 \| Assignment 2 \| Question 2

### Split a number into Indian place-value components

**Problem**\
You are given a non-negative number less than or equal to 100000000.
Divide it into components and print them in this order: the part less
than a thousand; the part between a thousand and a lakh; the part
between a lakh and a crore; and so on. Stop printing when no higher
power-of-10 component is present. The question can be done with or
without arrays.

**Input**\
A non-negative integer not greater than 100000000.

**Output**\
Print each component on a separate line, starting with the part below
1000.

**Constraints**\
0 \<= number \<= 100000000.

**Sample Input**

``` text
134847
```

**Sample Output**

``` text
847
34
1
```

**Java Code**

``` java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        System.out.println(n % 1000);
        n /= 1000;

        while (n != 0) {
            System.out.println(n % 100);
            n /= 100;
        }

        sc.close();
    }
}
```

------------------------------------------------------------------------
