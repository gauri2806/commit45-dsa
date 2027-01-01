# 24. Maximum Product Subarray in an Array

[View Problem on TakeUForward](https://takeuforward.org/practice/dsa/maximum-product-subarray-in-an-array?source=commit-45)

## Problem Statement

Given an integer array nums. Find the subarray with the largest product, and return the product of the elements present in that subarray.

A subarray is a contiguous non-empty sequence of elements within an array.

## Examples

### Example 1:

Input: nums = [4, 5, 3, 7, 1, 2]

Output: 840

Explanation:

The largest product is given by the whole array itself

### Example 2:

Input: nums = [-5, 0, -2]

Output: 0

Explanation:

The largest product is achieved with the following subarrays [0], [-5, 0], [0, -2], [-5, 0, -2].

## Constraints

- 1 <= nums.length <= 104
- -10 <= nums[i] <= 10
- -109 <= product of any prefix or suffix of nums <= 109
