# Contains Duplicate

## Brute Force

Sort the array first so any duplicate values become adjacent. Scan through adjacent pairs and return true if two neighboring elements are equal, otherwise return false.

Time Complexity: `O(n log n)`
Space Complexity: `O(log n)`

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Arrays.sort(nums);
        for (int i = 0; i < nums.length - 1; i++) {
            if (nums[i] == nums[i + 1]) {
                return true;
            }
        }
        return false;
    }
}
```

## Optimal Approach

Use a HashSet to record elements as you iterate through the array. If an element is already present in the set, return true immediately; otherwise add it and return false at the end.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> set = new HashSet<>();
        for (int encountered : nums) {
            if (set.contains(encountered)) {
                return true;
            }
            set.add(encountered);
        }
        return false;
    }
}
```
