# Missing Number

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

## Optimal Approach

Compute the expected sum of integers from zero to `n` using the formula `n * (n + 1) / 2` and subtract the actual sum of elements in the array. The difference is the missing number.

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

```