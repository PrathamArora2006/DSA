# Trapping Rain Water

## Introduction

Given an array `height` of `n` nonnegative integers where each element represents the height of a vertical bar of width `1`, the goal is to compute how much rainwater can be trapped between the bars after raining.

Water can only stay above a bar at index `i` if there are taller bars on both its left side and its right side. Imagine pouring water from above onto the elevation map: the water level at index `i` rises until it spills over the shorter of the two tallest walls enclosing it. Formally, if `maxLeft[i]` is the tallest bar from index `0` to `i` and `maxRight[i]` is the tallest bar from index `i` to `n - 1`, then the water trapped directly above index `i` is:

`min(maxLeft[i], maxRight[i]) - height[i]`

Because `maxLeft[i]` and `maxRight[i]` both include `height[i]`, this value is always at least `0`. At the very first and last indices, water cannot be held on the outer edge, so they trap `0` units. Summing this quantity across all indices gives the total trapped water.

## Approach

A straightforward optimization precomputes `maxLeft` and `maxRight` in two arrays, which takes `O(n)` time and `O(n)` extra space. We can eliminate those extra arrays and achieve `O(1)` space using two pointers, `start` and `end`, moving inward from both ends of `height`.

Maintain four state variables:
1. `start` initialized to `0` and `end` initialized to `n - 1`
2. `left` initialized to `0`, tracking the tallest bar seen so far from the left up to `start`
3. `right` initialized to `0`, tracking the tallest bar seen so far from the right down to `end`
4. `water` initialized to `0` to accumulate the total trapped water

At each iteration while `start < end`:
1. Update `left = Math.max(left, height[start])` and `right = Math.max(right, height[end])`.
2. Compare `left` and `right`.
3. If `left < right`, then the true maximum bar to the right of `start` is at least `right`, which is strictly greater than `left`. Therefore, `left` is guaranteed to be the limiting wall for index `start`, regardless of any unseen bars between `start` and `end`. We add `left - height[start]` to `water` and advance `start++`.
4. Otherwise (`left >= right`), the true maximum bar to the left of `end` is at least `left`, which is greater than or equal to `right`. Therefore, `right` is guaranteed to be the limiting wall for index `end`. We add `right - height[end]` to `water` and move `end--`.

Because one pointer moves inward on every step, each bar is processed at most once until `start` meets `end`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

## Code

```java
class Solution {
    public int trap(int[] height) {
    int n = height.length;
    int water = 0;
    int left = 0;
    int right =0;
    int start = 0;
    int end = n-1;
    
    while(start<end){
        left=Math.max(left,height[start]);
        right=Math.max(right,height[end]);
        if(left<right){
            water+=left-height[start];
            start++;
            }
        else{
            water+=right-height[end];
            end--;
            }
        }
    return water;
    }
}
```

```