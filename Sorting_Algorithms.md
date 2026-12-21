# Sorting Algorithms in Java --- Notes, Programs and Dry Runs

A step-by-step sorting reference based on the notebook topics.

## How to Read the Visual Iterations

The visual traces below show the actual movement of array values and algorithm pointers.

- `i`, `j`, `left`, `right`, `min`, `key`, and `pivot` identify the active index/value.
- `↓` shows where a pointer is currently positioned.
- `<->` means two values are being swapped.
- `->` means a value is being shifted or copied to another position.
- `|` separates the active/unsorted region from the completed/sorted region.
- Each snapshot shows the array **after** the action described on that line.

## 1. Introduction to Sorting

### Definition

**Sorting** is the process of arranging data elements in a particular
order. The most common order is ascending order (smallest to largest) or
descending order (largest to smallest).

Example:

``` text
Unsorted:  10, 5, 40, 8, 9
Sorted:     5, 8, 9, 10, 40
```

Sorting is useful because it makes data easier to search, compare,
analyse and process.

### Where sorting is used

-   Searching efficiently, especially with binary search.
-   Arranging student marks, employee records and product prices.
-   Finding minimum, maximum, median and duplicate values.
-   Preparing data for two-pointer problems.
-   Organising data before merging or other processing.

## 2. Sorted Input: Why Does It Matter?

Some problem-solving techniques require the input to be sorted.

### Binary Search

Binary search works only when the input is sorted. It repeatedly checks
the middle element and eliminates half of the remaining search range.

-   Sorted array: `[2, 5, 8, 10, 15, 20]`
-   Search key: `10`
-   Middle value is `8`; search the right half.
-   Next middle value is `15`; search the left part.
-   Find `10`.

Time complexity: `O(log n)`.

### Two-Pointer Method

The two-pointer method often uses one pointer at the beginning and
another at the end of a sorted array.

Example: Find whether two numbers add up to 15.

``` text
Array: [1, 3, 5, 7, 8, 10]
left = 0, right = 5

1 + 10 = 11  -> too small; move left forward
3 + 10 = 13  -> too small; move left forward
5 + 10 = 15  -> pair found
```

Sorting can make this kind of problem easier to solve.

------------------------------------------------------------------------

# 3. Types of Sorting Algorithms

  ---------------------------------------------------------------------------
  Algorithm   Main idea               Best time   Average time     Worst time
  ----------- ------------------ -------------- -------------- --------------
  Bubble Sort Swap adjacent              O(n)\*          O(n²)          O(n²)
              elements that are                                
              out of order                                     

  Selection   Select the                  O(n²)          O(n²)          O(n²)
  Sort        smallest element                                 
              and place it next                                

  Insertion   Insert each                  O(n)          O(n²)          O(n²)
  Sort        element into its                                 
              correct position                                 
              in the sorted part                               

  Merge Sort  Divide, sort and       O(n log n)     O(n log n)     O(n log n)
              merge                                            

  Quick Sort  Partition around a     O(n log n)     O(n log n)          O(n²)
              pivot                                            

  Heap Sort   Repeatedly remove      O(n log n)     O(n log n)     O(n log n)
              the                                              
              maximum/minimum                                  
              from a heap                                      

  Counting    Count occurrences        O(n + k)       O(n + k)       O(n + k)
  Sort        of each value                                    

  Radix Sort  Sort by               O(d(n + b))    O(d(n + b))    O(d(n + b))
              digits/positions                                 
  ---------------------------------------------------------------------------

`n` = number of elements, `k` = value range, `d` = number of digit
positions, `b` = digit base.

`*` Bubble Sort achieves O(n) best-case time only when an early-stop
flag is used and the input is already sorted.

------------------------------------------------------------------------

# 4. Bubble Sort

## Definition

Bubble Sort repeatedly compares **adjacent elements**. If the left
element is greater than the right element, they are swapped. After each
complete pass, the largest unsorted element moves to the end of the
array.

### Java Program

``` java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 5, 40, 8, 9};
        int n = arr.length;

        for (int i = 0; i < n - 1; i++) {
            boolean swapped = false;

            for (int j = 0; j < n - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    swapped = true;
                }
            }

            System.out.println("After pass " + (i + 1) + ": "
                    + Arrays.toString(arr));

            if (!swapped) {
                break;
            }
        }

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Initial array:

``` text
[10, 5, 40, 8, 9]
```

**Pass 1** --- compare adjacent elements from left to right.

  Comparison   Action    Array after comparison
  ------------ --------- ------------------------
  10 and 5     Swap      \[5, 10, 40, 8, 9\]
  10 and 40    No swap   \[5, 10, 40, 8, 9\]
  40 and 8     Swap      \[5, 10, 8, 40, 9\]
  40 and 9     Swap      \[5, 10, 8, 9, 40\]

Largest element `40` is now fixed at the last position.

**Pass 2**

  Comparison   Action    Array after comparison
  ------------ --------- ------------------------
  5 and 10     No swap   \[5, 10, 8, 9, 40\]
  10 and 8     Swap      \[5, 8, 10, 9, 40\]
  10 and 9     Swap      \[5, 8, 9, 10, 40\]

`10` is now fixed in its correct position.

**Pass 3**

``` text
Compare 5 and 8  -> no swap
Compare 8 and 9  -> no swap

[5, 8, 9, 10, 40]
```

No swaps occurred, so the algorithm stops early.

### Visual iteration — watch adjacent elements move

**Pointer meaning:** `j` points to the left element; `j+1` points to its neighbour. Only adjacent elements can swap.

```text
INDEX:    0       1       2       3       4
START:   [10]    [ 5]    [40]    [ 8]    [ 9]

PASS 1
         j       j+1
         ↓        ↓
        [10]  <-> [ 5]       10 > 5, swap
ARRAY:   [ 5]    [10]    [40]    [ 8]    [ 9]

                 j       j+1
                 ↓        ↓
        [ 5]    [10]  <-> [40]           10 < 40, no swap
ARRAY:   [ 5]    [10]    [40]    [ 8]    [ 9]

                         j       j+1
                         ↓        ↓
        [ 5]    [10]    [40]  <-> [ 8]   40 > 8, swap
ARRAY:   [ 5]    [10]    [ 8]    [40]    [ 9]

                                 j       j+1
                                 ↓        ↓
        [ 5]    [10]    [ 8]    [40]  <-> [ 9]   swap
ARRAY:   [ 5]    [10]    [ 8]    [ 9]    [40]  <- largest fixed

PASS 2
         j       j+1
         ↓        ↓
        [ 5]    [10]             5 < 10, no swap

                 j       j+1
                 ↓        ↓
        [ 5]    [10]  <-> [ 8]   swap
ARRAY:   [ 5]    [ 8]    [10]    [ 9]    [40]

                         j       j+1
                         ↓        ↓
        [ 5]    [ 8]    [10]  <-> [ 9]  swap
ARRAY:   [ 5]    [ 8]    [ 9]    [10]    [40] <- 10 fixed

PASS 3
         j       j+1
         ↓        ↓
        [ 5]    [ 8]             no swap

                 j       j+1
                 ↓        ↓
        [ 5]    [ 8]    [ 9]     no swap

No swap in this pass -> stop early.
FINAL:   [ 5]    [ 8]    [ 9]    [10]    [40]
```

**What is moving?** The larger value moves one position to the right every time it is swapped. The largest unsorted value “bubbles” to the end of the active section after each pass.

### Important Points

-   Compare neighbouring elements.
-   Swap only when they are in the wrong order.
-   After each pass, one largest unsorted element reaches its final
    position.
-   In-place sorting; extra space is `O(1)`.
-   Stable when equal elements are not swapped.

------------------------------------------------------------------------

# 5. Selection Sort

## Definition

Selection Sort divides the array into a sorted part and an unsorted
part. In every pass, it finds the **smallest element** in the unsorted
part and swaps it with the first element of that unsorted part.

### Java Program

``` java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {10, 1, 20, 4, 5};
        int n = arr.length;

        for (int i = 0; i < n - 1; i++) {
            int minIndex = i;

            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }

            int temp = arr[i];
            arr[i] = arr[minIndex];
            arr[minIndex] = temp;

            System.out.println("After pass " + (i + 1) + ": "
                    + Arrays.toString(arr));
        }

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Initial array:

``` text
[10, 1, 20, 4, 5]
```

**Pass 1 --- `i = 0`**

-   Unsorted part: `[10, 1, 20, 4, 5]`
-   Start by assuming `10` is the minimum.
-   Compare `1` with `10` → new minimum is `1`.
-   Compare `20` with `1` → no change.
-   Compare `4` with `1` → no change.
-   Compare `5` with `1` → no change.
-   Swap `arr[0]` and `arr[1]`.

``` text
[1, 10, 20, 4, 5]
```

**Pass 2 --- `i = 1`**

-   Unsorted part: `[10, 20, 4, 5]`
-   Minimum is `4` at index 3.
-   Swap `arr[1]` and `arr[3]`.

``` text
[1, 4, 20, 10, 5]
```

**Pass 3 --- `i = 2`**

-   Unsorted part: `[20, 10, 5]`
-   Minimum is `5` at index 4.
-   Swap `arr[2]` and `arr[4]`.

``` text
[1, 4, 5, 10, 20]
```

**Pass 4 --- `i = 3`**

-   Unsorted part: `[10, 20]`
-   Minimum is already `10`.
-   No effective change.

``` text
[1, 4, 5, 10, 20]
```

### Visual iteration — watch the minimum pointer move

**Pointer meaning:** `i` marks the first unsorted position. `min` moves whenever a smaller value is found while scanning the unsorted section.

```text
INDEX:     0       1       2       3       4
START:    [10]    [ 1]    [20]    [ 4]    [ 5]
           i
PASS 1: search the complete unsorted section

min=10    [10]    [ 1]    [20]    [ 4]    [ 5]
                    ↑
                    1 is smaller -> min moves to index 1

min=1     [10]    [ 1]    [20]    [ 4]    [ 5]
                                    ↑
                                    4 is not smaller than 1

min=1     [10]    [ 1]    [20]    [ 4]    [ 5]
                                            ↑
                                            5 is not smaller than 1

Swap i=0 with minIndex=1:
          [ 1]    [10]    [20]    [ 4]    [ 5]
           FIXED  |------ unsorted ------|

PASS 2: i=1, search only indices 2 through 4
          [ 1]    [10]    [20]    [ 4]    [ 5]
                           i      min

min moves from 20 to 4:
          [ 1]    [10]    [20]    [ 4]    [ 5]
                                           ↑ min

Swap index 1 with index 3:
          [ 1]    [ 4]    [20]    [10]    [ 5]
          FIXED   FIXED  |---- unsorted ----|

PASS 3: search [20, 10, 5]
min moves to 5 at index 4; swap index 2 and index 4:
          [ 1]    [ 4]    [ 5]    [10]    [20]
          FIXED   FIXED   FIXED  |-- unsorted --|

PASS 4: search [10, 20]
10 is already the minimum; no effective change.

FINAL:    [ 1]    [ 4]    [ 5]    [10]    [20]
```

**What is moving?** The `minIndex` marker scans from left to right and remembers the position of the smallest value. At the end of the pass, one swap brings that minimum to position `i`. The sorted region grows from left to right.

### Important Points

-   Find the minimum element in the unsorted section.
-   Swap it with the first unsorted element.
-   The sorted section grows from left to right.
-   Time complexity is `O(n²)` in best, average and worst cases.
-   In-place with `O(1)` extra space.
-   Standard Selection Sort is not stable.

------------------------------------------------------------------------

# 6. Insertion Sort

## Definition

Insertion Sort builds the sorted array one element at a time. It takes
the next element (called the **key**), shifts larger elements one
position to the right, and inserts the key into its correct position.

Think of arranging playing cards in your hand.

### Java Program

``` java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {40, 20, 30, 50, 5};

        for (int i = 1; i < arr.length; i++) {
            int key = arr[i];
            int j = i - 1;

            while (j >= 0 && arr[j] > key) {
                arr[j + 1] = arr[j];
                j--;
            }

            arr[j + 1] = key;

            System.out.println("After pass " + i + ": "
                    + Arrays.toString(arr));
        }

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Initial array:

``` text
[40, 20, 30, 50, 5]
```

At the beginning, the first element `[40]` is considered sorted.

**Pass 1 --- `i = 1`**

``` text
key = 20
Sorted part = [40]
```

-   Compare `40 > 20` → shift 40 one position right.
-   Insert 20 at index 0.

``` text
[20, 40, 30, 50, 5]
```

**Pass 2 --- `i = 2`**

``` text
key = 30
Sorted part = [20, 40]
```

-   Compare `40 > 30` → shift 40 right.
-   Compare `20 > 30` → false; stop shifting.
-   Insert 30 after 20.

``` text
[20, 30, 40, 50, 5]
```

**Pass 3 --- `i = 3`**

``` text
key = 50
Sorted part = [20, 30, 40]
```

-   Compare `40 > 50` → false.
-   No shifting is needed.
-   50 remains in its position.

``` text
[20, 30, 40, 50, 5]
```

**Pass 4 --- `i = 4`**

``` text
key = 5
Sorted part = [20, 30, 40, 50]
```

-   `50 > 5` → shift 50 right.
-   `40 > 5` → shift 40 right.
-   `30 > 5` → shift 30 right.
-   `20 > 5` → shift 20 right.
-   No elements remain to the left.
-   Insert 5 at index 0.

``` text
[5, 20, 30, 40, 50]
```

### Visual iteration — watch the key create a moving gap

**Pointer meaning:** `key` is temporarily held outside the array. `j` scans left through the sorted section. Larger elements are shifted one cell right, creating a gap for the key.

```text
START:  [40] [20] [30] [50] [ 5]
         sorted | unsorted

PASS 1: i=1, key=20
Hold key=20. j points to 40.

             j
             ↓
          [40] [  ] [30] [50] [ 5]
           └──────→
          40 shifts one position right

Insert key=20 into the gap:
          [20] [40] [30] [50] [ 5]
          sorted

PASS 2: i=2, key=30
j points to 40. Since 40 > 30, shift it right.

               j
               ↓
          [20] [40] [  ] [50] [ 5]
                └──────→
          [20] [40] [40] [50] [ 5]

Move j left to 20. Since 20 <= 30, stop.
Insert key=30 into the gap:
          [20] [30] [40] [50] [ 5]

PASS 3: i=3, key=50
40 <= 50, so nothing shifts.
          [20] [30] [40] [50] [ 5]

PASS 4: i=4, key=5
Hold key=5. Every value to its left is greater than 5.

          [20] [30] [40] [50] [  ]
                      50 ───────→ index 4
          [20] [30] [40] [  ] [50]
                40 ───────→ index 3
          [20] [30] [  ] [40] [50]
          30 ───────→ index 2
          [20] [  ] [30] [40] [50]
          20 ───────→ index 1
          [  ] [20] [30] [40] [50]

Insert held key=5 into the first gap:
          [ 5] [20] [30] [40] [50]

FINAL:    [ 5] [20] [30] [40] [50]
```

**What is moving?** The key waits while larger values move right. The `j` pointer moves left. When `j` reaches the beginning or finds a value smaller than or equal to the key, the key is inserted into the empty position.

### Important Points

-   The left portion is always sorted.
-   The key is inserted into the correct position.
-   Best case is `O(n)` when the array is already sorted.
-   Average and worst cases are `O(n²)`.
-   In-place and stable.
-   Useful for small or nearly sorted arrays.

------------------------------------------------------------------------

# 7. Merge Sort

## Definition

Merge Sort follows the **Divide and Conquer** technique.

1.  Divide the array into two halves.
2.  Recursively divide each half until each part has one element.
3.  Merge the small sorted parts into larger sorted parts.
4.  Continue until the complete array is merged.

### Java Program

``` java
import java.util.Arrays;

public class Main {

    static void mergeSort(int[] arr, int start, int end) {
        if (start >= end) {
            return;
        }

        int mid = start + (end - start) / 2;

        mergeSort(arr, start, mid);
        mergeSort(arr, mid + 1, end);

        merge(arr, start, mid, end);
    }

    static void merge(int[] arr, int start, int mid, int end) {
        int[] temp = new int[end - start + 1];

        int i = start;
        int j = mid + 1;
        int k = 0;

        while (i <= mid && j <= end) {
            if (arr[i] <= arr[j]) {
                temp[k++] = arr[i++];
            } else {
                temp[k++] = arr[j++];
            }
        }

        while (i <= mid) {
            temp[k++] = arr[i++];
        }

        while (j <= end) {
            temp[k++] = arr[j++];
        }

        for (int x = 0; x < temp.length; x++) {
            arr[start + x] = temp[x];
        }
    }

    public static void main(String[] args) {
        int[] arr = {20, 10, 0, 80, 40, 15};

        mergeSort(arr, 0, arr.length - 1);

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Initial array:

``` text
[20, 10, 0, 80, 40, 15]
```

## Step 1 --- Divide

Find the middle index:

``` text
start = 0
end   = 5
mid   = (0 + 5) / 2 = 2
```

Split into:

``` text
Left  = [20, 10, 0]
Right = [80, 40, 15]
```

Divide again:

``` text
[20, 10, 0]       [80, 40, 15]

[20] [10, 0]      [80] [40, 15]

[20] [10] [0]     [80] [40] [15]
```

Every single-element array is already sorted.

## Step 2 --- Merge the left half

Merge `[10]` and `[0]`:

-   Compare 10 and 0 → take 0.
-   Copy the remaining 10.

``` text
[0, 10]
```

Merge `[20]` and `[0, 10]`:

-   Compare 20 and 0 → take 0.
-   Compare 20 and 10 → take 10.
-   Copy the remaining 20.

``` text
[0, 10, 20]
```

## Step 3 --- Merge the right half

Merge `[40]` and `[15]`:

-   Compare 40 and 15 → take 15.
-   Copy the remaining 40.

``` text
[15, 40]
```

Merge `[80]` and `[15, 40]`:

-   Compare 80 and 15 → take 15.
-   Compare 80 and 40 → take 40.
-   Copy the remaining 80.

``` text
[15, 40, 80]
```

## Step 4 --- Final merge

Merge the two sorted halves:

``` text
Left  = [0, 10, 20]
Right = [15, 40, 80]
```

  Comparison     Selected value Temporary array
  ------------ ---------------- ---------------------------
  0 and 15                    0 \[0\]
  10 and 15                  10 \[0, 10\]
  20 and 15                  15 \[0, 10, 15\]
  20 and 40                  20 \[0, 10, 15, 20\]
  40 and 80                  40 \[0, 10, 15, 20, 40\]
  Remaining                  80 \[0, 10, 15, 20, 40, 80\]

Final sorted array:

``` text
[0, 10, 15, 20, 40, 80]
```

### Visual iteration — follow the split tree and merge pointers

**Pointer meaning during merge:** `i` moves through the left sorted half, `j` moves through the right sorted half, and `k` moves through the temporary output array.

**A. Divide: the array keeps splitting**

```text
                    [20, 10, 0, 80, 40, 15]
                       /                 \
             [20, 10, 0]                 [80, 40, 15]
               /      \                   /       \
             [20]   [10, 0]              [80]    [40, 15]
                     /  \                        /   \
                   [10] [0]                    [40] [15]

Every single-element part is already sorted.
```

**B. Merge the small parts**

```text
[10] + [0]
 i       j
 ↓       ↓
[10]   [0]       -> take 0 first
                 -> then copy 10
Result: [0, 10]

[20] + [0, 10]
 i       j
 ↓       ↓
[20]   [0, 10]   -> take 0, then 10, then 20
Result: [0, 10, 20]

[40] + [15]
 i       j
 ↓       ↓
[40]   [15]      -> take 15, then copy 40
Result: [15, 40]

[80] + [15, 40]
 i       j
 ↓       ↓
[80]   [15, 40]  -> take 15, then 40, then 80
Result: [15, 40, 80]
```

**C. Final merge: watch `i`, `j` and `k` move**

```text
LEFT  = [ 0, 10, 20]       RIGHT = [15, 40, 80]
          i                         j
          ↓                         ↓
TEMP = [ ]

Compare 0 and 15 -> copy 0 to TEMP; i and k move right.
LEFT  = [ 0, 10, 20]       RIGHT = [15, 40, 80]
              i                       j
              ↓                       ↓
TEMP = [ 0 ]

Compare 10 and 15 -> copy 10; i and k move right.
LEFT  = [ 0, 10, 20]       RIGHT = [15, 40, 80]
                  i                     j
                  ↓                     ↓
TEMP = [ 0, 10 ]

Compare 20 and 15 -> copy 15; j and k move right.
LEFT  = [ 0, 10, 20]       RIGHT = [15, 40, 80]
                  i                          j
                  ↓                          ↓
TEMP = [ 0, 10, 15 ]

Compare 20 and 40 -> copy 20; i and k move right.
TEMP = [ 0, 10, 15, 20 ]

Left side is finished. Copy the remaining right values:
TEMP = [ 0, 10, 15, 20, 40, 80 ]

Copy TEMP back into the original array.
FINAL = [0, 10, 15, 20, 40, 80]
```

**What is moving?** During division, the problem becomes smaller. During merging, two read pointers move only forward, and the output pointer moves forward each time a value is copied. The two sorted halves become one larger sorted section.

### Important Points

-   Uses Divide and Conquer.
-   Always takes `O(n log n)` time.
-   Requires `O(n)` auxiliary space for arrays.
-   Stable when equal elements are taken from the left half first.
-   Useful for large datasets and linked-list sorting.

------------------------------------------------------------------------

# 8. Quick Sort

## Definition

Quick Sort also follows the **Divide and Conquer** technique.

1.  Select an element as the pivot.
2.  Partition the array so that smaller or equal elements move to the
    left of the pivot and larger elements move to the right.
3.  Place the pivot in its correct sorted position.
4.  Recursively sort the left and right partitions.

The notebook example uses the **first element as the pivot** and two
pointers.

### Java Program --- First Element as Pivot

``` java
import java.util.Arrays;

public class Main {

    static void quickSort(int[] arr, int low, int high) {
        if (low >= high) {
            return;
        }

        int pivotIndex = partition(arr, low, high);

        quickSort(arr, low, pivotIndex - 1);
        quickSort(arr, pivotIndex + 1, high);
    }

    static int partition(int[] arr, int low, int high) {
        int pivot = arr[low];
        int i = low;
        int j = high;

        while (i < j) {
            while (i <= high - 1 && arr[i] <= pivot) {
                i++;
            }

            while (j >= low + 1 && arr[j] > pivot) {
                j--;
            }

            if (i < j) {
                swap(arr, i, j);
            }
        }

        swap(arr, low, j);
        return j;
    }

    static void swap(int[] arr, int i, int j) {
        int temp = arr[i];
        arr[i] = arr[j];
        arr[j] = temp;
    }

    public static void main(String[] args) {
        int[] arr = {4, 6, 2, 5, 7, 9, 1, 3};

        quickSort(arr, 0, arr.length - 1);

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Initial array:

``` text
[4, 6, 2, 5, 7, 9, 1, 3]
```

First call:

``` text
low = 0
high = 7
pivot = arr[0] = 4
i = 0
j = 7
```

**Partition 1**

1.  Move `i` from the left while values are less than or equal to 4.
    -   `arr[0] = 4` → move i.
    -   `arr[1] = 6` → stop. Now `i = 1`.
2.  Move `j` from the right while values are greater than 4.
    -   `arr[7] = 3` → stop. Now `j = 7`.
3.  Since `i < j`, swap `arr[1]` and `arr[7]`.

``` text
[4, 3, 2, 5, 7, 9, 1, 6]
```

4.  Move `i` forward:
    -   3 \<= 4 → move.
    -   2 \<= 4 → move.
    -   5 \> 4 → stop. Now `i = 3`.
5.  Move `j` backward:
    -   6 \> 4 → move.
    -   1 \<= 4 → stop. Now `j = 6`.
6.  Since `i < j`, swap 5 and 1.

``` text
[4, 3, 2, 1, 7, 9, 5, 6]
```

7.  Move `i` forward:
    -   1 \<= 4 → move.
    -   7 \> 4 → stop. Now `i = 4`.
8.  Move `j` backward:
    -   7 \> 4 → move.
    -   1 \<= 4 → stop. Now `j = 3`.
9.  Now `i >= j`, so the pointer scan stops.
10. Swap the pivot `arr[0]` with `arr[3]`.

``` text
[1, 3, 2, 4, 7, 9, 5, 6]
```

Pivot `4` is now in its correct position at index 3.

**Partition 2 --- Left side**

``` text
[1, 3, 2] | 4 | [7, 9, 5, 6]
```

Sort `[1, 3, 2]` using pivot 1:

-   No element is smaller than 1.
-   Pivot remains at the beginning.

``` text
[1, 3, 2]
```

Sort `[3, 2]` using pivot 3:

-   2 is smaller than 3.
-   Pivot 3 moves after 2.

``` text
[1, 2, 3]
```

**Partition 3 --- Right side**

Sort `[7, 9, 5, 6]` using pivot 7:

-   Move `i` past 7 and 9, stopping at 5.
-   Move `j` past 6, stopping at 5.
-   Pointers cross; swap pivot 7 with 5.

``` text
[1, 2, 3, 4, 5, 9, 7, 6]
```

Sort `[9, 7, 6]` using pivot 9:

-   All remaining values are smaller than 9.
-   Pivot 9 moves to the end of this partition.

``` text
[1, 2, 3, 4, 5, 6, 7, 9]
```

Final sorted array:

``` text
[1, 2, 3, 4, 5, 6, 7, 9]
```

### Visual iteration — watch the pivot, `i` and `j`

**Pointer meaning:** The first value is the pivot. `i` scans from the left until it finds a value greater than the pivot. `j` scans from the right until it finds a value less than or equal to the pivot. Swap those out-of-place values. When the pointers cross, place the pivot at `j`.

```text
START:
Index:   0   1   2   3   4   5   6   7
Array:  [4] [6] [2] [5] [7] [9] [1] [3]
         P   i                       j
Pivot = 4

MOVE i:
4 <= 4 -> i moves to index 1.
6 > 4  -> i stops at index 1.

MOVE j:
3 > 4? No -> j stops at index 7.

i=1 and j=7 -> swap 6 and 3:
        [4] [3] [2] [5] [7] [9] [1] [6]
             i                   j

MOVE i:
3 <= 4 -> index 2
2 <= 4 -> index 3
5 > 4  -> stop at index 3.

MOVE j:
6 > 4 -> move to index 6
1 > 4? No -> stop at index 6.

Swap 5 and 1:
        [4] [3] [2] [1] [7] [9] [5] [6]
                     i       j

MOVE i:
1 <= 4 -> moves to index 4; 7 > 4, stop.

MOVE j:
5 > 4 -> index 5
9 > 4 -> index 4
7 > 4 -> index 3
Now i=4 and j=3: pointers crossed.

Place pivot 4 at index 3:
        [1] [3] [2] [4] [7] [9] [5] [6]
                     P
Pivot 4 is now fixed in its final position.

RECURSION:
Left part:  [1, 3, 2]
Right part: [7, 9, 5, 6]

Sort left part:
Pivot 1 -> no smaller value; 1 stays first.
Then pivot 3 in [3, 2] -> swap pivot with 2.
Left becomes [1, 2, 3].

Sort right part:
Pivot 7 in [7, 9, 5, 6].
i stops at 9; j stops at 6 -> swap:
[7, 6, 5, 9]
i moves past 6 and 5; j moves left past 9 and stops at 5.
Pointers cross -> swap pivot 7 with 5:
[5, 6, 7, 9]
Pivot 7 is fixed. The remaining [5, 6] and [9] are already sorted.

FINAL:
[1, 2, 3, 4, 5, 6, 7, 9]
```

**What is moving?** The pivot is not repeatedly swapped with every element. The `i` and `j` pointers search for values on the wrong side. After they cross, the pivot swaps into its final position, and Quick Sort repeats on the two smaller sections.

### Important Points

-   Pivot selection is important.
-   Partitioning places the pivot in its final position.
-   Average time complexity is `O(n log n)`.
-   Worst-case time complexity is `O(n²)`, for example with consistently
    poor pivot choices.
-   Usually in-place apart from recursion stack space.
-   Standard Quick Sort is not stable.

------------------------------------------------------------------------

# 9. Heap Sort

## Definition

Heap Sort uses a **Binary Heap**, a complete binary tree that follows
the heap property.

For ascending order, build a **max heap**: - The largest value is at the
root. - Swap the root with the last element. - Reduce the heap size. -
Heapify the root again. - Repeat until the array is sorted.

### Java Program

``` java
import java.util.Arrays;

public class Main {

    static void heapSort(int[] arr) {
        int n = arr.length;

        // Build max heap
        for (int i = n / 2 - 1; i >= 0; i--) {
            heapify(arr, n, i);
        }

        // Move maximum to the end one by one
        for (int end = n - 1; end > 0; end--) {
            int temp = arr[0];
            arr[0] = arr[end];
            arr[end] = temp;

            heapify(arr, end, 0);
        }
    }

    static void heapify(int[] arr, int size, int root) {
        int largest = root;
        int left = 2 * root + 1;
        int right = 2 * root + 2;

        if (left < size && arr[left] > arr[largest]) {
            largest = left;
        }

        if (right < size && arr[right] > arr[largest]) {
            largest = right;
        }

        if (largest != root) {
            int temp = arr[root];
            arr[root] = arr[largest];
            arr[largest] = temp;

            heapify(arr, size, largest);
        }
    }

    public static void main(String[] args) {
        int[] arr = {10, 5, 40, 8, 9};

        heapSort(arr);

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Main Idea

Input:

``` text
[10, 5, 40, 8, 9]
```

Build a max heap from the input array:

``` text
        40
       /  \\
      9    10
     / \\
    8   5

Array representation: [40, 9, 10, 8, 5]
```

Repeatedly swap the root with the last element in the active heap and
heapify the reduced heap.

``` text
Start: [40, 9, 10, 8, 5]

Pass 1:
swap 40 and 5 -> [5, 9, 10, 8, 40]
heapify         -> [10, 9, 5, 8, 40]

Pass 2:
swap 10 and 8 -> [8, 9, 5, 10, 40]
heapify         -> [9, 8, 5, 10, 40]

Pass 3:
swap 9 and 5  -> [5, 8, 9, 10, 40]
heapify         -> [8, 5, 9, 10, 40]

Pass 4:
swap 8 and 5  -> [5, 8, 9, 10, 40]
```

Sorted array:

``` text
[5, 8, 9, 10, 40]
```

### Visual iteration — watch the root move to the sorted end

**Pointer meaning:** The root at index 0 contains the largest value in a max heap. `end` marks the last position still belonging to the heap. Everything to the right of `end` is already sorted.

**A. Build the max heap**

```text
Array: [10, 5, 40, 8, 9]

Tree before heap construction:
             10 (index 0)
            /            \
      5 (index 1)      40 (index 2)
       /       \
  8 (index 3) 9 (index 4)

Heapify index 1:
Children are 8 and 9. Largest child is 9.
Swap 5 with 9.

             10
            /  \
           9    40
          / \
         8   5

Heapify root index 0:
Children are 9 and 40. Largest is 40.
Swap 10 with 40.

             40
            /  \
           9    10
          / \
         8   5

MAX HEAP ARRAY = [40, 9, 10, 8, 5]
```

**B. Remove the root one by one**

```text
START: [40, 9, 10, 8, 5] | sorted = [ ]

PASS 1: end=4
Swap root 40 with arr[4]=5:
        [5, 9, 10, 8 | 40]
         ↑           sorted
Heapify from root:
Children are 9 and 10. Largest is 10.
Move 10 up by swapping with 5:
        [10, 9, 5, 8 | 40]

PASS 2: end=3
Swap root 10 with arr[3]=8:
        [8, 9, 5 | 10, 40]
Heapify: child 9 is larger than 8; swap:
        [9, 8, 5 | 10, 40]

PASS 3: end=2
Swap root 9 with arr[2]=5:
        [5, 8 | 9, 10, 40]
Heapify: child 8 is larger than 5; swap:
        [8, 5 | 9, 10, 40]

PASS 4: end=1
Swap root 8 with arr[1]=5:
        [5 | 8, 9, 10, 40]

FINAL:
        [5, 8, 9, 10, 40]
```

**What is moving?** The largest element repeatedly moves from the root to the far-right end. After that, the heap boundary moves one position left. Heapify moves the new root downward until the max-heap property is restored.

### Important Points

-   Build a max heap for ascending order.
-   Time complexity is `O(n log n)` in all cases.
-   In-place with `O(1)` auxiliary array space in this iterative
    extraction approach (recursive heapify uses call-stack space).
-   Not stable.

------------------------------------------------------------------------

# 10. Counting Sort

## Definition

Counting Sort counts how many times each value occurs. It then uses
those counts to rebuild the sorted array.

It is suitable when the input contains integers from a **small, known
range**.

### Java Program --- Non-negative Integers

``` java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {
        int[] arr = {4, 2, 2, 8, 3, 3, 1};

        int max = arr[0];
        for (int value : arr) {
            if (value > max) {
                max = value;
            }
        }

        int[] count = new int[max + 1];

        for (int value : arr) {
            count[value]++;
        }

        int index = 0;

        for (int value = 0; value < count.length; value++) {
            while (count[value] > 0) {
                arr[index++] = value;
                count[value]--;
            }
        }

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Input:

``` text
[4, 2, 2, 8, 3, 3, 1]
```

Count each value:

    Value   Frequency
  ------- -----------
        0           0
        1           1
        2           2
        3           2
        4           1
        5           0
        6           0
        7           0
        8           1

Rebuild the array in increasing order:

``` text
1 appears once -> [1]
2 appears twice -> [1, 2, 2]
3 appears twice -> [1, 2, 2, 3, 3]
4 appears once -> [1, 2, 2, 3, 3, 4]
8 appears once -> [1, 2, 2, 3, 3, 4, 8]
```

### Visual iteration — watch the frequency counters and output index

**Pointer meaning:** The `count[value]` cell records how many times a value occurs. The output index moves forward whenever that value is written back.

```text
INPUT ARRAY:
[4, 2, 2, 8, 3, 3, 1]

STEP 1: Count occurrences
Read 4 -> count[4] increases to 1
Read 2 -> count[2] increases to 1
Read 2 -> count[2] increases to 2
Read 8 -> count[8] increases to 1
Read 3 -> count[3] increases to 1
Read 3 -> count[3] increases to 2
Read 1 -> count[1] increases to 1

Value:   0  1  2  3  4  5  6  7  8
Count:   0  1  2  2  1  0  0  0  1
            ↑  ↑  ↑  ↑              ↑
          one two two one           one

STEP 2: Rebuild from value 0 upwards

value=0, count=0 -> write nothing
value=1, count=1 -> write 1 once
output index: 0 -> 1
OUTPUT: [1]

value=2, count=2 -> write 2 twice
output index: 1 -> 2 -> 3
OUTPUT: [1, 2, 2]

value=3, count=2 -> write 3 twice
output index: 3 -> 4 -> 5
OUTPUT: [1, 2, 2, 3, 3]

value=4, count=1 -> write 4 once
OUTPUT: [1, 2, 2, 3, 3, 4]

values 5, 6 and 7 have count 0 -> skip

value=8, count=1 -> write 8 once
OUTPUT: [1, 2, 2, 3, 3, 4, 8]

FINAL ARRAY:
[1, 2, 2, 3, 3, 4, 8]
```

**What is moving?** No two input elements are compared or swapped. The algorithm moves through the count array from the smallest value to the largest and writes each value as many times as its frequency.

### Important Points

-   Counts frequencies instead of comparing pairs of elements.
-   Time complexity is `O(n + k)`.
-   Space complexity is `O(k)` for this simple version.
-   This implementation assumes non-negative integers.
-   For a very large value range, counting sort may use too much memory.

------------------------------------------------------------------------

# 11. Radix Sort

## Definition

Radix Sort sorts numbers digit by digit. A common approach processes
digits from the least significant digit (units) to the most significant
digit (hundreds, thousands, etc.).

It uses a **stable counting sort** for each digit position.

### Java Program --- Non-negative Integers

``` java
import java.util.Arrays;

public class Main {

    static void countingSortByDigit(int[] arr, int exp) {
        int n = arr.length;
        int[] output = new int[n];
        int[] count = new int[10];

        for (int value : arr) {
            int digit = (value / exp) % 10;
            count[digit]++;
        }

        for (int i = 1; i < 10; i++) {
            count[i] += count[i - 1];
        }

        for (int i = n - 1; i >= 0; i--) {
            int digit = (arr[i] / exp) % 10;
            output[count[digit] - 1] = arr[i];
            count[digit]--;
        }

        System.arraycopy(output, 0, arr, 0, n);
    }

    static void radixSort(int[] arr) {
        int max = 0;

        for (int value : arr) {
            if (value > max) {
                max = value;
            }
        }

        for (int exp = 1; max / exp > 0; exp *= 10) {
            countingSortByDigit(arr, exp);
        }
    }

    public static void main(String[] args) {
        int[] arr = {170, 45, 75, 90, 802, 24, 2, 66};

        radixSort(arr);

        System.out.println("Sorted array: " + Arrays.toString(arr));
    }
}
```

### Dry Run --- Step by Step

Input:

``` text
[170, 45, 75, 90, 802, 24, 2, 66]
```

**Pass 1 --- Units digit**

``` text
170 -> 0
90  -> 0
802 -> 2
2   -> 2
24  -> 4
45  -> 5
75  -> 5
66  -> 6

After units-digit sorting:
[170, 90, 802, 2, 24, 45, 75, 66]
```

**Pass 2 --- Tens digit**

``` text
170 -> 7
90  -> 9
802 -> 0
2   -> 0
24  -> 2
45  -> 4
75  -> 7
66  -> 6

After tens-digit sorting:
[802, 2, 24, 45, 66, 170, 75, 90]
```

**Pass 3 --- Hundreds digit**

``` text
802 -> 8
2   -> 0
24  -> 0
45  -> 0
66  -> 0
170 -> 1
75  -> 0
90  -> 0

After hundreds-digit sorting:
[2, 24, 45, 66, 75, 90, 170, 802]
```

Final sorted array:

``` text
[2, 24, 45, 66, 75, 90, 170, 802]
```

### Visual iteration — watch values move through digit buckets

**Pointer meaning:** `exp` selects the digit position: `1` = units, `10` = tens, `100` = hundreds. Each pass uses a stable counting sort, so values with the same current digit keep their relative order.

```text
INPUT:
[170, 45, 75, 90, 802, 24, 2, 66]

PASS 1 — UNITS DIGIT (exp = 1)

Digit 0: 170, 90
Digit 2: 802, 2
Digit 4: 24
Digit 5: 45, 75
Digit 6: 66

Read buckets from digit 0 to digit 9:
[170, 90] -> [802, 2] -> [24] -> [45, 75] -> [66]

After units pass:
[170, 90, 802, 2, 24, 45, 75, 66]
                         ↑
                  ones digit sorted

PASS 2 — TENS DIGIT (exp = 10)

Current order is important. Keep the order of values inside each bucket.

Digit 0: 802, 2
Digit 2: 24
Digit 4: 45
Digit 6: 66
Digit 7: 170, 75
Digit 9: 90

Read buckets from digit 0 to digit 9:
[802, 2] -> [24] -> [45] -> [66] -> [170, 75] -> [90]

After tens pass:
[802, 2, 24, 45, 66, 170, 75, 90]
                                  ↑
                           tens digit sorted

PASS 3 — HUNDREDS DIGIT (exp = 100)

Digit 0: 2, 24, 45, 66, 75, 90
Digit 1: 170
Digit 8: 802

Read buckets from digit 0 to digit 9:
[2, 24, 45, 66, 75, 90] -> [170] -> [802]

After hundreds pass:
[2, 24, 45, 66, 75, 90, 170, 802]

FINAL SORTED ARRAY:
[2, 24, 45, 66, 75, 90, 170, 802]
```

**What is moving?** Values are grouped into digit buckets on every pass. The algorithm collects the buckets in digit order, then moves to the next digit position. Stability preserves the order established by earlier digit passes.

### Important Points

-   Sorts digit by digit.
-   The digit-level sorting method must be stable.
-   Time complexity is `O(d(n + b))`.
-   This implementation handles non-negative integers.
-   It is useful when the number of digits is limited.

------------------------------------------------------------------------

# 12. Comparison: Which Sorting Algorithm Should You Use?

  ---------------------------------------------------------------------
  Situation                          Suitable algorithm
  ---------------------------------- ----------------------------------
  Very small or nearly sorted input  Insertion Sort

  Learning adjacent swaps and nested Bubble Sort
  loops                              

  Want fewer swaps, and stability is Selection Sort
  not required                       

  Need guaranteed `O(n log n)` time  Merge Sort
  and stability                      

  Want fast average performance on   Quick Sort
  arrays                             

  Need `O(n log n)` worst-case time  Heap Sort
  and in-place array sorting         

  Integers have a small known range  Counting Sort

  Non-negative integers with a       Radix Sort
  manageable number of digits        
  ---------------------------------------------------------------------

## 13. Key Interview Questions

1.  What is sorting? Why is it needed?
2.  What is the difference between Bubble Sort and Selection Sort?
3.  Why does Insertion Sort perform well on nearly sorted arrays?
4.  Explain the Divide and Conquer technique used in Merge Sort.
5.  What is a pivot in Quick Sort?
6.  What causes Quick Sort's worst-case time complexity?
7.  What is the difference between a max heap and a min heap?
8.  Why does Counting Sort depend on the input range?
9.  Why must the digit-level sort in Radix Sort be stable?
10. Which sorting algorithms are stable?
11. Which sorting algorithms are in-place?
12. Why does Binary Search require sorted input?

## 14. Final Revision

-   **Bubble:** Compare neighbours and swap.
-   **Selection:** Find the minimum and place it at the beginning of the
    unsorted part.
-   **Insertion:** Take a key, shift larger values and insert the key.
-   **Merge:** Divide the array and merge sorted halves.
-   **Quick:** Choose a pivot and partition the array.
-   **Heap:** Build a heap and repeatedly extract the root.
-   **Counting:** Count occurrences and rebuild the array.
-   **Radix:** Sort by digit positions.

**Remember:** Understand the pointer/index movement and dry-run each
pass. Memorising code alone is not enough to solve sorting questions in
interviews.
