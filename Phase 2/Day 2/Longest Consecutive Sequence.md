# Longest Consecutive Sequence

Given an unsorted array of integers, find the length of the longest run of consecutive integers, in `O(n)` time.

## Brute Force

For each element in the array, treat it as the start of a consecutive sequence and repeatedly search the array linearly for the next consecutive integer (`current + 1`). Track the longest streak found across all starting elements.

Time Complexity: `O(n^3)`
Space Complexity: `O(1)`

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        int longest = 0;
        for (int num : nums) {
            int current = num;
            int streak = 1;
            while (contains(nums, current + 1)) {
                current += 1;
                streak += 1;
            }
            if (streak > longest) {
                longest = streak;
            }
        }
        return longest;
    }

    private boolean contains(int[] nums, int target) {
        for (int num : nums) {
            if (num == target) {
                return true;
            }
        }
        return false;
    }
}
```

## Optimal Approach — Hash Set

- Dump every number into a `HashSet`, which gives `O(1)` average lookups.
- For each unique number, only start counting a streak if `num - 1` is not in the set. That means `num` is guaranteed to be the smallest element of its sequence.
- From that starting point, keep checking `current + 1` in the set and extend the streak as far as it goes.
- Because a streak is only ever started from its smallest element, every number in the array is visited a constant number of times overall, keeping the whole scan linear.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public int longestConsecutive(int[] nums) {
        Set<Integer> set = new HashSet<>();
        for (int num : nums) {
            set.add(num);
        }
        int longest = 0;
        for (int num : set) {
            if (!set.contains(num - 1)) {
                int current = num;
                int streak = 1;
                while (set.contains(current + 1)) {
                    current += 1;
                    streak += 1;
                }
                if (streak > longest) {
                    longest = streak;
                }
            }
        }
        return longest;
    }
}
```
