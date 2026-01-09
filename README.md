# Sorting Complexity Analysis & Optimization

This project involves a comprehensive study of algorithmic efficiency, focusing on Sorting Algorithms and optimization techniques. It combines theoretical analysis with practical C++ benchmarking to understand how different algorithms perform under various constraints.

## Project Structure

### 1. `Sorting-Source-Code/`
Contains the complete C++ codebase used for benchmarking.
- **Benchmarking Suite**: A generic driver (`main.cpp`) that runs stress tests on 8 different sorting algorithms.
- **Implementations**: From basic O(n^2) sorts (Bubble, Selection) to efficient O(n log n) sorts (Quick, Merge, Heap) and non-comparative sorts (Radix, Counting).
- **Documentation**: See `Sorting-Source-Code/README.md` for technical details on code logic and pivot strategies.

### 2. Analysis Reports
This folder contain Project docs (`.docx`) or Excel sheets (`.xlsx`) detailing the empirical results.
- **Time Complexity Analysis**: Comparing theoretical Big-O bounds with actual execution times recorded during testing.
- **Pivot Strategy Analysis**: Evaluating how QuickSort performance changes with random vs. fixed pivots.

## Key Learnings
- **Big-O Matters**: Demonstrated the massive performance gap between O(n^2) and O(n log n) algorithms on large datasets (100k+ elements).
- **Best vs. Worst Case**: Highlighted how algorithms like QuickSort can degrade to O(n^2) on sorted data if a poor pivot strategy is used.
- **Space-Time Tradeoff**: Analyzed algorithms like Merge Sort (faster but uses O(n) memory) vs. Heap Sort (slower constant factors but O(1) memory).
