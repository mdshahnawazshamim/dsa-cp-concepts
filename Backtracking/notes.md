# Backtracking
## Subarray, subsequence and subsets
Subarray: Contiguous part of an array. 

Subsequence: Select any element from the array & arrange them in order of index.

Subset: Similar to subsequence bo no need of any order.

NOTE1: For a subset, only thing matters is data.

NOTE2: Empty subsets and subsequence are allowed.

## Backtracking
Definition: Generating all the solutions using recursion.

- While generating all solutions
  - take a choice and go forward
    - block state (go back and look for other paths)
    - Outside/Solution (go back and look for other paths)
  - Repeat until you reach the start point.
