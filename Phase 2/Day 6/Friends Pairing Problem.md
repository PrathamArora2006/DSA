# Friends Pairing Problem

Given `n` friends, count the number of ways each friend can either stay single or be paired up with exactly one other friend. This is a GeeksforGeeks problem, not a numbered LeetCode question.

## Brute Force

Plain recursion matching the recurrence directly: the `n`th friend either stays single, leaving `f(n-1)` ways for the rest, or pairs up with any one of the other `n-1` friends, leaving `f(n-2)` ways for the remaining group, giving `f(n) = f(n-1) + (n-1) * f(n-2)`. With no memoization, the same smaller subproblems get recomputed down both branches.

Time Complexity: exponential (same branching shape as naive Fibonacci, scaled by the `(n-1)` multiplier)
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    public int countFriendsPairings(int n) {
        if (n == 1) return 1;
        if (n == 2) return 2;

        return countFriendsPairings(n - 1) +
                countFriendsPairings(n - 2) * (n - 1);
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up)

- Only the previous two values are ever needed to compute the next one, same shape as Fibonacci, just with an extra multiplier term.
- Start from the base cases, `f(1) = 1` and `f(2) = 2`.
- Walk forward from `3` to `n`, at each step computing `next = curr + prev * (i - 1)`, then sliding both variables forward.
- No repeated subcalls, no call stack, each value computed exactly once.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int countFriendsPairings(int n) {
        if (n == 1) return 1;
        if (n == 2) return 2;

        int prev = 1, curr = 2;
        for (int i = 3; i <= n; i++) {
            int next = curr + prev * (i - 1);
            prev = curr;
            curr = next;
        }
        return curr;
    }
}
```
