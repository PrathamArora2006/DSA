# Move Zeroes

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

## Optimal Approach

Track the next write index with `pos` and copy every nonzero element to the front of the array. After the pass finishes, fill all remaining positions from `pos` to the end with zeros.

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
