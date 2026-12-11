# Sort Colors

## Brute Force

Sort the array using insertion sort. For each element, shift larger elements to the right until it reaches its sorted position.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public void sortColors(int[] nums) {
        for (int i = 1; i < nums.length; i++) {
            int key = nums[i];
            int j = i - 1;
            while (j >= 0 && nums[j] > key) {
                nums[j + 1] = nums[j];
                j = j - 1;
            }
            nums[j + 1] = key;
        }
    }
}
```

## Optimal Approach

Use the Dutch National Flag algorithm with three pointers (`low`, `mid`, and `high`). Partition the array in one pass by swapping zeros to the front, keeping ones in the middle, and swapping twos to the end.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public void sortColors(int[] nums) {
        int low = 0, mid = 0, high = nums.length - 1;
        while (mid <= high) {
            if (nums[mid] == 0) {
                swap(nums, low, mid);
                low++;
                mid++;
            } else if (nums[mid] == 1) {
                mid++;
            } else {
                swap(nums, mid, high);
                high--;
            }
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```
