# Missing Number

Given an array containing `n` distinct numbers taken from the range `[0, n]`, find the one number in that range missing from the array.

## Brute Force

For every integer `target` from zero to `n`, scan the entire array to check whether `target` is present. Return the first integer that is not found in the array.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        for (int target = 0; target <= n; target++) {
            boolean found = false;
            for (int num : nums) {
                if (num == target) {
                    found = true;
                    break;
                }
            }
            if (!found) {
                return target;
            }
        }
        return 0;
    }
}
```

## Optimal Approach — Gauss Sum Formula

- The numbers `0` through `n` would sum to exactly `n * (n + 1) / 2` if none were missing.
- Sum up the `n` actual elements in the array in one pass.
- Subtract the actual sum from the expected sum; whatever gap remains is the missing number.
- No sorting, hashing, or extra space needed, just one arithmetic fact and one pass.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int missingNumber(int[] nums) {
        int n = nums.length;
        int actualSum = 0;
        for (int num : nums) {
            actualSum += num;
        }
        return (n * (n + 1) / 2) - actualSum;
    }
}
```
