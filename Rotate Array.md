# Rotate Array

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

## Optimal Approach

Rotate the array in three reversals after reducing `k` modulo `n`. First reverse the entire array, then reverse the first `k` elements, and finally reverse the remaining elements.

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
