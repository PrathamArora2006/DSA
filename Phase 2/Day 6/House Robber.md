# House Robber

Given an array of non-negative integers representing money stashed in houses along a street, find the maximum amount that can be robbed without ever robbing two adjacent houses. This is LeetCode 198.

## Brute Force

At every house, branch into two choices: rob it (and skip to `i + 2`) or skip it (and move to `i + 1`). Recursively try both and take the better result.

Time Complexity: `O(2^n)`
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    public int rob(int[] nums) {
        return helper(nums, 0);
    }

    private int helper(int[] nums, int i) {
        if (i >= nums.length) return 0;
        int robThis = nums[i] + helper(nums, i + 2);
        int skipThis = helper(nums, i + 1);
        return Math.max(robThis, skipThis);
    }
}
```

## Optimal Approach — Dynamic Programming (Space Optimized, Odd/Even Tracking)

- Only two running totals are kept: `even` (the best amount reachable landing on an even index) and `odd` (the best amount reachable landing on an odd index).
- At each index `i`, the current house only ever competes with houses two steps behind it, so its own slot gets updated from the other slot's value, not its own previous value.
- If `i` is even: `even = max(even + nums[i], odd)`. Either extend the best even-indexed total by robbing this house, or just inherit the best odd-indexed total so far (meaning this house gets skipped).
- If `i` is odd: same logic, mirrored, `odd = max(odd + nums[i], even)`.
- This is the classic House Robber DP (`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`) with the two alternating states split into their own variables instead of one shared "previous two" pair, same O(1) space, just organized by parity.
- The final answer is whichever of `odd` or `even` ends up larger, since the last house robbed could be at either parity.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int rob(int[] nums) {
        int odd = 0, even = 0;
        for (int i = 0; i < nums.length; i++) {
            if (i % 2 == 0) even = Math.max(even + nums[i], odd);
            else odd = Math.max(odd + nums[i], even);
        }
        return odd > even ? odd : even;
    }
}
```
