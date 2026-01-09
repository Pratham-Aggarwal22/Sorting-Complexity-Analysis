# Sorting Algorithms Source Code

This directory contains C++ implementations of various sorting algorithms and utility files for performance testing and benchmarking. The code is designed to analyze time complexity across different scenarios (Best, Average, Worst cases).

## Files Description

### 1. Main Driver
- **`main.cpp`**: The entry point of the application. It provides a command-line interface (CLI) allowing the user to:
  - Input a custom array size.
  - Choose from 8 different sorting algorithms to benchmark.
  - Automatically runs specific test cases (Random, Sorted, Reverse) for the selected algorithm using functions from `sorts.h` and `generate.h`.

### 2. Sorting Implementations
 Each file implements a specific sorting logic, often including helper functions for benchmarking.

- **`QuickSort.cpp`**: 
  - **Logic**: Divide and Conquer using the **Hoare Partition scheme**.
  - **Pivot Strategies**:
    1.  **First Element**: Good for random data, worst-case O(n^2) for sorted data.
    2.  **Random Element**: Minimizes the probability of worst-case scenarios.
    3.  **Median of Three**: Selects median of (First, Middle, Last). Best general-purpose strategy.
  - **Complexity**: Average O(n log n).

- **`MergeSort.cpp`**:
  - **Logic**: Recursive Divide and Conquer. Splits array into halves, sorts them, and merges sorted halves.
  - **Stability**: Yes.
  - **Complexity**: O(n log n) in all cases.

- **`HeapSort.cpp`**:
  - **Logic**: Converts array into a Binary Heap (Max-Heap) and repeatedly extracts the root.
  - **In-Place**: Yes, requires no extra memory unlike Merge Sort.
  - **Complexity**: O(n log n).

- **`BubbleSort.cpp`**:
  - **Logic**: Repeatedly steps through the list, swaps adjacent elements if they are in the wrong order. 
  - **Optimization**: Stops early if no swaps occur in a pass.
  - **Complexity**: O(n^2).

- **`SelectionSort.cpp`**:
  - **Logic**: Selects the smallest element from the unsorted sort and moves it to the beginning.
  - **Complexity**: O(n^2).

- **`InsertionSort.cpp`**:
  - **Logic**: Builds the sorted array one item at a time. Very efficient for small or nearly sorted datasets.
  - **Complexity**: O(n^2).

- **`CountingSort.cpp`**:
  - **Logic**: Non-comparative integer sort. Counts occurrences of each value.
  - **Constraints**: Requires knowing the range of input values.
  - **Complexity**: O(n + k).

- **`RadixSort.cpp`**:
  - **Logic**: Sorts numbers digit by digit (LSD approach) using Counting Sort as a subroutine.
  - **Complexity**: O(nk).

### 3. Utilities
- **`generate.cpp` / `generate.h`**: 
  - Contains helper functions to create test datasets:
    - `randomGen()`: Generates random integers.
    - `sortedGen()`: Generates an array sorted in ascending order.
    - `unsortedGen()`: Generates an array sorted in descending order (worst-case for many algorithms).
- **`sorts.h`**: Header file exposing the test functions (e.g., `QuickSortTest`, `MergeSortTest`) to `main.cpp`.



## Compilation & Usage
To run the benchmarking suite:
1.  Compile `main.cpp` along with all implementation files.
2.  Run the executable.
3.  Enter an array size (e.g., 10000).
4.  Select an algorithm to see its execution time in seconds.
