# Product of Array Except Self

Given an integer array, return an array where each index holds the product of every element except the one at that index, without using division.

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

## Optimal Approach — Prefix / Suffix Product

- Build the result array so that `prod[i]` first holds the product of everything to the left of `i` (the prefix product), computed left to right.
- `prod[0]` starts at `1` since there's nothing to its left.
- Walk the array a second time, right to left, keeping a running `suffix` product of everything seen so far on the right.
- Multiply that running suffix into `prod[i]` at each step, so every index ends up holding prefix × suffix, which is the product of everything except itself.
- No division is used, and only the output array is allocated.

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
