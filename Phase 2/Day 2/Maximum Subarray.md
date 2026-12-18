# Maximum Subarray

Given an integer array, find the contiguous subarray with the largest sum and return that sum.

## Brute Force

Check every possible subarray by using two nested loops. The outer loop picks the starting index and the inner loop extends the ending index while accumulating the sum. Track the maximum sum seen across all subarrays.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int max = Integer.MIN_VALUE;
        for (int i = 0; i < nums.length; i++) {
            int sum = 0;
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                if (sum > max) {
                    max = sum;
                }
            }
        }
        return max;
    }
}
```

## Optimal Approach — Kadane's Algorithm

- Keep a running sum of the current subarray while scanning left to right.
- At every index, add the current value into the running sum, then check if it beats the best sum seen so far.
- If the running sum ever drops below `0`, reset it to `0`, since a negative prefix can only drag down any subarray that extends through it.
- This way the running sum always represents the best subarray ending at the current index, and the global max tracks the best subarray seen anywhere.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int max = Integer.MIN_VALUE;
        int sum = 0;
        for (int i = 0; i < nums.length; i++) {
            sum = sum + nums[i];
            if (sum > max) max = sum;
            if (sum < 0) sum = 0;
        }
        return max;
    }
}
```
