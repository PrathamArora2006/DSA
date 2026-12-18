# Contains Duplicate

Given an integer array, return true if any value appears at least twice.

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

## Optimal Approach — Hash Set

- Keep a `HashSet` of every value seen so far.
- For each element, check if it's already in the set before inserting it.
- If it's already there, two equal values have been seen → return `true` immediately.
- If the loop finishes with no match, every value was unique → return `false`.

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
