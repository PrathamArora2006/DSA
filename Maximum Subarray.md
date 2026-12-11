# Maximum Subarray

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

## Optimal Approach

Use Kadane's algorithm to scan the array once. Maintain a running sum and update the global maximum whenever the running sum exceeds it. If the running sum becomes negative, reset it to zero because a negative prefix cannot help any future subarray.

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
