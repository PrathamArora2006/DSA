# Trapping Rain Water

Given an array `height` of `n` nonnegative integers where each element is the height of a vertical bar of width 1, compute how much rainwater can be trapped between the bars after it rains.

Water can only sit above a bar at index `i` if there are taller bars on both its left and right. The water level at `i` rises until it spills over the shorter of the two tallest walls enclosing it: if `maxLeft[i]` is the tallest bar from `0` to `i` and `maxRight[i]` is the tallest bar from `i` to `n - 1`, the water trapped above index `i` is `min(maxLeft[i], maxRight[i]) - height[i]`.

## Brute Force

For every index `i`, scan left to find the tallest bar before it and scan right to find the tallest bar after it. Add `min(maxLeft, maxRight) - height[i]` to the running total. Recomputing both maxes for every index is what makes this quadratic.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int water = 0;
        for (int i = 0; i < n; i++) {
            int maxLeft = 0, maxRight = 0;
            for (int l = 0; l <= i; l++) {
                maxLeft = Math.max(maxLeft, height[l]);
            }
            for (int r = i; r < n; r++) {
                maxRight = Math.max(maxRight, height[r]);
            }
            water += Math.min(maxLeft, maxRight) - height[i];
        }
        return water;
    }
}
```

## Optimal Approach — Two Pointer

- Two pointers, `start` and `end`, move inward from both ends of `height`, alongside two running maxes, `left` and `right`.
- At every step, update `left` with the tallest bar seen so far from the start side, and `right` with the tallest bar seen so far from the end side.
- Compare `left` and `right`. Whichever is smaller is guaranteed to be the limiting wall for its own pointer, because the other side is known to have an equal or taller bar somewhere in the unseen range.
- Add the difference between that side's max and its current bar height to the water total, then move that pointer inward.
- This replaces the two inner scans with two running values, so each bar is visited exactly once.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        int water = 0;
        int left = 0;
        int right = 0;
        int start = 0;
        int end = n - 1;

        while (start < end) {
            left = Math.max(left, height[start]);
            right = Math.max(right, height[end]);
            if (left < right) {
                water += left - height[start];
                start++;
            } else {
                water += right - height[end];
                end--;
            }
        }
        return water;
    }
}
```
