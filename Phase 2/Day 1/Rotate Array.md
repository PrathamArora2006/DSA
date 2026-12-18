# Rotate Array

Given an integer array, rotate it to the right by `k` steps.

## Brute Force

Rotate the array to the right by one position, repeating `k % n` times. In each step, save the last element, shift all other elements one position to the right, and place the saved element at index zero.

Time Complexity: `O(n * k)`
Space Complexity: `O(1)`

```java
class Solution {
    public void rotate(int[] nums, int k) {
        int n = nums.length;
        k %= n;
        for (int step = 0; step < k; step++) {
            int last = nums[n - 1];
            for (int i = n - 1; i > 0; i--) {
                nums[i] = nums[i - 1];
            }
            nums[0] = last;
        }
    }
}
```

## Optimal Approach — Three Reversals

- Reduce `k` modulo `n` first, since rotating by `n` is the same as not rotating at all.
- Reverse the entire array. This puts every element in reverse order, but the last `k` elements (the ones that should end up at the front) are now at the front, just internally reversed.
- Reverse just the first `k` elements, fixing their internal order.
- Reverse the remaining `n - k` elements, fixing their internal order too.
- Three reversals in place land the array in its fully rotated state, with no extra array needed.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public void rotate(int[] nums, int k) {
        int n = nums.length;
        k %= n;
        reverse(nums, 0, n - 1);
        reverse(nums, 0, k - 1);
        reverse(nums, k, n - 1);
    }

    private void reverse(int[] nums, int start, int end) {
        while (start < end) {
            int temp = nums[start];
            nums[start] = nums[end];
            nums[end] = temp;
            start++;
            end--;
        }
    }
}
```
