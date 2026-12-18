# Min Cost Climbing Stairs

Given an array `cost` where `cost[i]` is the cost of stepping on stair `i`, find the minimum cost to reach the top of the staircase, starting from either step `0` or step `1`, and moving one or two steps at a time. This is LeetCode 746.

## Brute Force

Plain recursion matching the recurrence directly: the minimum cost to reach step `n` is the cost of landing on it plus the cheaper of the two ways to have arrived there, from `n-1` or from `n-2`. With no memoization, the same steps get recomputed repeatedly across overlapping call paths.

Time Complexity: `O(2^n)`
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;
        return Math.min(minCost(cost, n - 1), minCost(cost, n - 2));
    }
    private int minCost(int[] cost, int n) {
        if (n < 0) return 0;
        if (n == 0 || n == 1) return cost[n];
        return cost[n] + Math.min(minCost(cost, n - 1), minCost(cost, n - 2));
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up)

- Only the minimum cost to reach the previous two steps is ever needed to compute the cost of reaching the next one.
- Track two running values, `prev2` (cost to reach two steps back) and `prev1` (cost to reach one step back), both starting at `0` since the top of the staircase itself is free to stand on once reached, and both step `0` and step `1` are valid free starting points.
- Walk forward from step `2` to step `n` (one past the last stair, representing "off the top"). At each step, the cost to land there is `cost[i-1] + min(prev1, prev2)` or `cost[i-2] + min(...)`, taking the cheaper of arriving from one or two steps back and adding that step's own cost.
- Slide `prev2` and `prev1` forward by one position each iteration.
- The final `prev1` is the minimum cost to reach just past the last stair, which is the answer.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int minCostClimbingStairs(int[] cost) {
        int n = cost.length;
        int prev2 = 0, prev1 = 0;
        for (int i = 2; i <= n; i++) {
            int curr = Math.min(prev1 + cost[i - 1], prev2 + cost[i - 2]);
            prev2 = prev1;
            prev1 = curr;
        }
        return prev1;
    }
}
```
