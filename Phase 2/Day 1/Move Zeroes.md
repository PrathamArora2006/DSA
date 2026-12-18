# Move Zeroes

Given an integer array, move all zeros to the end while keeping the relative order of the non-zero elements.

## Brute Force

Track the next write index with `pos` and scan the array. Whenever a nonzero element is found, swap it with the element at `pos` and increment `pos`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int pos = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                int a = nums[pos];
                nums[pos] = nums[i];
                nums[i] = a;
                pos++;
            }
        }
    }
}
```

## Optimal Approach — Two Pointer (Write Index)

- `pos` tracks where the next non-zero value should be written, starting at 0.
- Walk the array once with `i`; whenever `nums[i]` is non-zero, copy it to `nums[pos]` and increment `pos`.
- This compacts every non-zero value to the front, in their original order, in a single pass.
- After the pass, every index from `pos` to the end is filled with `0`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public void moveZeroes(int[] nums) {
        int pos = 0;
        for (int i = 0; i < nums.length; i++) {
            if (nums[i] != 0) {
                nums[pos++] = nums[i];
            }
        }
        while (pos < nums.length) {
            nums[pos++] = 0;
        }
    }
}
```
