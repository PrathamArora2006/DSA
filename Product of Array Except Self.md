# Product of Array Except Self

## Brute Force

For each index `i`, iterate through the entire array and multiply every element whose index is not equal to `i`. Store each computed product in the result array.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)` excluding the output array

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int[] prod = new int[nums.length];
        for (int i = 0; i < nums.length; i++) {
            int current = 1;
            for (int j = 0; j < nums.length; j++) {
                if (i != j) {
                    current *= nums[j];
                }
            }
            prod[i] = current;
        }
        return prod;
    }
}
```

## Optimal Approach

Compute prefix products in a forward pass and store them in the output array. Then traverse backward while maintaining a running suffix product and multiply it into each position.

Time Complexity: `O(n)`
Space Complexity: `O(1)` excluding the output array

```java
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int[] prod = new int[nums.length];
        prod[0] = 1;
        for (int i = 1; i < nums.length; i++) {
            prod[i] = prod[i - 1] * nums[i - 1];
        }
        int suffix = 1;
        for (int i = nums.length - 2; i >= 0; i--) {
            suffix *= nums[i + 1];
            prod[i] *= suffix;
        }
        return prod;
    }
}
```
