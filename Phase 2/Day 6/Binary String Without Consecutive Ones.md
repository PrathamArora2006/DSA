# Binary String Without Consecutive Ones

Given `n`, count the number of binary strings of length `n` that have no two consecutive `1`s. This is a GeeksforGeeks problem, not a numbered LeetCode question.

## Brute Force

Plain recursion matching the recurrence directly: a valid string of length `n` is built from a valid string of length `n-1` (append a `0`) plus a valid string of length `n-2` (append `01`), giving `countStrings(n) = countStrings(n-1) + countStrings(n-2)`. With no memoization, the same smaller values get recomputed repeatedly down both branches.

Time Complexity: `O(phi^n)` (exponential, same branching shape as naive Fibonacci)
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    int countStrings(int n) {
        if (n == 1) return 2;
        if (n == 2) return 3;

        return countStrings(n - 1) + countStrings(n - 2);
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up)

- The recurrence is identical in shape to Fibonacci, so the same bottom-up trick applies: only the last two values are ever needed to compute the next one.
- Start from the base cases, `countStrings(1) = 2` and `countStrings(2) = 3`.
- Walk forward from `3` to `n`, at each step computing `next = prev + curr`, then sliding both variables forward.
- No repeated subcalls, no call stack, each value computed exactly once.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    int countStrings(int n) {
        if (n == 1) return 2;
        int prev = 2, curr = 3;
        for (int i = 3; i <= n; i++) {
            int next = prev + curr;
            prev = curr;
            curr = next;
        }
        return curr;
    }
}
```
