# DSA Arrays Study Guide for MAANG Interviews

## Pattern 1: Two Pointers

### Problem 1: Two Sum (LeetCode 1)
**Description:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to target.

**Example:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
```

**Approach:** Use hash map for O(n) time, or sort + two pointers for O(n log n) time.

### Problem 2: Container With Most Water (LeetCode 11)
**Description:** Given n non-negative integers representing an elevation map, find two lines that together with the x-axis forms a container, such that the container contains the most water.

**Example:**
```
Input: height = [1,8,6,2,5,4,8,3,7]
Output: 49
```

**Approach:** Two pointers from both ends, move the pointer with smaller height.

---

## Pattern 2: Sliding Window

### Problem 1: Maximum Sum Subarray of Size K (LeetCode 209)
**Description:** Given an array of positive integers `nums` and a positive integer `k`, find the maximum sum of any contiguous subarray of size `k`.

**Example:**
```
Input: nums = [2,1,5,1,3,2], k = 3
Output: 9
Explanation: Subarray [5,1,3] has maximum sum 9
```

**Approach:** Maintain a window of size k, slide and update max sum.

### Problem 2: Longest Substring Without Repeating Characters (LeetCode 3)
**Description:** Given a string, find the length of the longest substring without repeating characters.

**Example:**
```
Input: s = "abcabcbb"
Output: 3
Explanation: "abc" is the longest substring
```

**Approach:** Use sliding window with hash set to track characters.

---

## Pattern 3: Prefix Sum

### Problem 1: Range Sum Query - Immutable (LeetCode 303)
**Description:** Given an integer array `nums`, handle multiple queries of the following type: Calculate the sum of the elements of `nums` between indices `left` and `right` inclusive.

**Example:**
```
Input: nums = [-2,0,3,-5,2,-1]
Query: sumRange(0,2) -> 1
Query: sumRange(2,5) -> -1
```

**Approach:** Precompute prefix sum array, answer queries in O(1).

### Problem 2: Subarray Sum Equals K (LeetCode 560)
**Description:** Given an array of integers `nums` and an integer `k`, return the total number of subarrays whose sum equals to `k`.

**Example:**
```
Input: nums = [1,1,1], k = 2
Output: 2
```

**Approach:** Use prefix sum with hash map to count subarrays.

---

## Pattern 4: Kadane's Algorithm (Maximum Subarray)

### Problem 1: Maximum Subarray (LeetCode 53)
**Description:** Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

**Example:**
```
Input: nums = [-2,1,-3,4,-1,2,1,-5,4]
Output: 6
Explanation: [4,-1,2,1] has the largest sum = 6
```

**Approach:** Kadane's algorithm - keep track of maximum sum ending at current index.

### Problem 2: Maximum Product Subarray (LeetCode 152)
**Description:** Given an integer array `nums`, find a contiguous non-empty subarray within the array that has the largest product.

**Example:**
```
Input: nums = [2,3,-2,4]
Output: 6
Explanation: [2,3] has the largest product 6
```

**Approach:** Track both max and min product (handles negative numbers).

---

## Pattern 5: Binary Search on Arrays

### Problem 1: Search in Rotated Sorted Array (LeetCode 33)
**Description:** Given the array `nums` after the rotation and an integer `target`, return the index of `target` if it is in `nums`, or `-1` if it is not in `nums`.

**Example:**
```
Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
```

**Approach:** Modified binary search - determine which half is sorted.

### Problem 2: Find First and Last Position of Element in Sorted Array (LeetCode 34)
**Description:** Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

**Example:**
```
Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]
```

**Approach:** Two binary searches - one for first occurrence, one for last.

---

## Pattern 6: Sorting and Searching

### Problem 1: Merge Intervals (LeetCode 56)
**Description:** Given an array of `intervals` where `intervals[i] = [starti, endi]`, merge all overlapping intervals.

**Example:**
```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
```

**Approach:** Sort by start time, merge overlapping intervals.

### Problem 2: Meeting Rooms II (LeetCode 253)
**Description:** Given an array of meeting time intervals, find the minimum number of conference rooms required.

**Example:**
```
Input: intervals = [[0,30],[5,10],[15,20]]
Output: 2
```

**Approach:** Sort start and end times separately, use two pointers to count overlaps.

---

## Pattern 7: Cyclic Sort

### Problem 1: Find All Numbers Disappeared in an Array (LeetCode 448)
**Description:** Given an array `nums` of `n` integers where `nums[i]` is in the range `[1, n]`, return an array of all the integers in the range `[1, n]` that do not appear in `nums`.

**Example:**
```
Input: nums = [4,3,2,7,8,2,3,1]
Output: [5,6]
```

**Approach:** Use cyclic sort to place numbers at correct indices, find missing.

### Problem 2: First Missing Positive (LeetCode 41)
**Description:** Given an unsorted integer array `nums`, return the smallest missing positive integer.

**Example:**
```
Input: nums = [1,2,0]
Output: 3
```

**Approach:** Cyclic sort to place positive numbers at correct positions.

---

## Pattern 8: Fast and Slow Pointers

### Problem 1: Find the Duplicate Number (LeetCode 287)
**Description:** Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]` inclusive, find the duplicate number.

**Example:**
```
Input: nums = [1,3,4,2,2]
Output: 2
```

**Approach:** Treat array as linked list, use Floyd's cycle detection.

### Problem 2: Remove Duplicates from Sorted Array (LeetCode 26)
**Description:** Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once.

**Example:**
```
Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
```

**Approach:** Two pointers - slow for unique elements, fast for scanning.

---

## Pattern 9: Dutch National Flag

### Problem 1: Sort Colors (LeetCode 75)
**Description:** Given an array `nums` with `n` objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent.

**Example:**
```
Input: nums = [2,0,2,1,1,0]
Output: [0,0,1,1,2,2]
```

**Approach:** Three pointers - left (0s), current, right (2s).

### Problem 2: Move Zeroes (LeetCode 283)
**Description:** Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Example:**
```
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]
```

**Approach:** Two pointers - one for non-zero elements, one for scanning.

---

## Pattern 10: Array Manipulation

### Problem 1: Product of Array Except Self (LeetCode 238)
**Description:** Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`.

**Example:**
```
Input: nums = [1,2,3,4]
Output: [24,12,8,6]
```

**Approach:** Use left and right product arrays, or single pass with division.

### Problem 2: Trapping Rain Water (LeetCode 42)
**Description:** Given `n` non-negative integers representing an elevation map, compute how much water it can trap after raining.

**Example:**
```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
```

**Approach:** Two pointers or stack - track max left and right heights.

---

## Pattern 11: Subarray Problems

### Problem 1: Minimum Size Subarray Sum (LeetCode 209)
**Description:** Given an array of positive integers `nums` and a positive integer `target`, return the minimal length of a contiguous subarray whose sum is greater than or equal to `target`.

**Example:**
```
Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: [4,3] is the minimal subarray
```

**Approach:** Sliding window - expand right, shrink left when sum >= target.

### Problem 2: Subarray Sum Divisible by K (LeetCode 974)
**Description:** Given an integer array `nums` and an integer `k`, return the number of non-empty subarrays that have a sum divisible by `k`.

**Example:**
```
Input: nums = [4,5,0,-2,-3,1], k = 5
Output: 7
```

**Approach:** Prefix sum with modulo - count subarrays with same remainder.

---

## Pattern 12: Matrix Traversal

### Problem 1: Spiral Matrix (LeetCode 54)
**Description:** Given an `m x n` matrix, return all elements of the matrix in spiral order.

**Example:**
```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [1,2,3,6,9,8,7,4,5]
```

**Approach:** Use boundaries (top, bottom, left, right) and traverse in spiral order.

### Problem 2: Rotate Image (LeetCode 48)
**Description:** You are given an `n x n` 2D matrix representing an image, rotate the image by 90 degrees (clockwise).

**Example:**
```
Input: matrix = [[1,2,3],[4,5,6],[7,8,9]]
Output: [[7,4,1],[8,5,2],[9,6,3]]
```

**Approach:** Transpose then reverse each row, or rotate in layers.

---

## Pattern 13: Array Rotation

### Problem 1: Rotate Array (LeetCode 189)
**Description:** Given an integer array `nums`, rotate the array to the right by `k` steps.

**Example:**
```
Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
```

**Approach:** Reverse entire array, then reverse first k and last n-k elements.

### Problem 2: Search in Rotated Sorted Array II (LeetCode 81)
**Description:** There is an integer array `nums` sorted in non-decreasing order (not necessarily with distinct values). Given `target`, return `true` if `target` is in `nums`, or `false` if it is not.

**Example:**
```
Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
```

**Approach:** Modified binary search handling duplicates.

---

## Pattern 14: Monotonic Stack

### Problem 1: Next Greater Element (LeetCode 496)
**Description:** The next greater element of some element `x` in an array is the first greater element that is to the right of `x` in the same array.

**Example:**
```
Input: nums1 = [4,1,2], nums2 = [1,3,4,2]
Output: [-1,3,-1]
```

**Approach:** Use monotonic decreasing stack to find next greater element.

### Problem 2: Largest Rectangle in Histogram (LeetCode 84)
**Description:** Given an array of integers `heights` representing the histogram's bar height, return the area of the largest rectangle in the histogram.

**Example:**
```
Input: heights = [2,1,5,6,2,3]
Output: 10
```

**Approach:** Monotonic stack to track increasing heights, calculate area when popping.

---

## Pattern 15: Greedy on Arrays

### Problem 1: Jump Game (LeetCode 55)
**Description:** You are given an integer array `nums`. You are initially positioned at the array's first index, and each element in the array represents your maximum jump length at that position. Return `true` if you can reach the last index, or `false` otherwise.

**Example:**
```
Input: nums = [2,3,1,1,4]
Output: true
```

**Approach:** Greedy - track the farthest reachable index.

### Problem 2: Jump Game II (LeetCode 45)
**Description:** Given the same array, return the minimum number of jumps to reach the last index.

**Example:**
```
Input: nums = [2,3,1,1,4]
Output: 2
```

**Approach:** Greedy BFS - track current jump's end and farthest reach.

---

## Pattern 16: Divide and Conquer

### Problem 1: Maximum Subarray (LeetCode 53) - Alternative Approach
**Description:** Same as Pattern 4, but solve using divide and conquer.

**Approach:** Divide array, find max in left, right, and crossing subarrays.

### Problem 2: Count of Smaller Numbers After Self (LeetCode 315)
**Description:** You are given an integer array `nums` and you have to return a new counts array. The counts array has the property where `counts[i]` is the number of smaller elements to the right of `nums[i]`.

**Example:**
```
Input: nums = [5,2,6,1]
Output: [2,1,1,0]
```

**Approach:** Merge sort with counting inversions.

---

## Pattern 17: Backtracking on Arrays

### Problem 1: Subsets (LeetCode 78)
**Description:** Given an integer array `nums` of unique elements, return all possible subsets (the power set).

**Example:**
```
Input: nums = [1,2,3]
Output: [[],[1],[2],[1,2],[3],[1,3],[2,3],[1,2,3]]
```

**Approach:** Backtracking - include/exclude each element.

### Problem 2: Combination Sum (LeetCode 39)
**Description:** Given an array of distinct integers `candidates` and a target integer `target`, return a list of all unique combinations of `candidates` where the chosen numbers sum to `target`.

**Example:**
```
Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
```

**Approach:** Backtracking with pruning - try each candidate, backtrack if sum exceeds target.

---

## Pattern 18: Hash Map with Arrays

### Problem 1: Group Anagrams (LeetCode 49)
**Description:** Given an array of strings `strs`, group the anagrams together.

**Example:**
```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]
```

**Approach:** Use sorted string as key, group strings with same sorted key.

### Problem 2: Longest Consecutive Sequence (LeetCode 128)
**Description:** Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence.

**Example:**
```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: [1,2,3,4] is the longest consecutive sequence
```

**Approach:** Use hash set, for each number check if it's start of sequence.

---

## Study Tips

1. **Time Complexity:** Aim for O(n) or O(n log n) for most problems.
2. **Space Complexity:** Try O(1) when possible; O(n) is acceptable for hash maps.
3. **Edge Cases:** Empty arrays, single element, all same elements, negative numbers.
4. **Practice:** Solve each problem, then optimize.
5. **Patterns:** Recognize the pattern quickly; many problems combine multiple patterns.

**Total: 18 patterns × 2 problems = 36 problems to master.**

Good luck with your MAANG preparation! 🚀

