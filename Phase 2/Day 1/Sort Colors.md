# Sort Colors

Given an array with only the values 0, 1, and 2, sort it in place so all the same values are grouped together in order.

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

## Optimal Approach — Dutch National Flag (Three Pointers)

- Three pointers divide the array into regions: `low` is the boundary for 0s, `high` is the boundary for 2s, and `mid` scans through the unexplored middle.
- If `nums[mid] == 0`, swap it to the `low` boundary and advance both `low` and `mid`, since the swapped-in value at `mid` is already known to be correct (it came from the sorted-0 region or is itself unprocessed, either way safe to move past).
- If `nums[mid] == 1`, it's already in the right place, so just advance `mid`.
- If `nums[mid] == 2`, swap it to the `high` boundary and shrink `high`, but don't advance `mid` yet, since the value swapped in from `high` still needs to be checked.
- The array is fully partitioned in one pass once `mid` crosses `high`.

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
