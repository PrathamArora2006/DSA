# N-th Tribonacci Number

Given `n`, return the `n`th Tribonacci number, where `T(0) = 0`, `T(1) = T(2) = 1`, and `T(n) = T(n-1) + T(n-2) + T(n-3)` for `n >= 3`. This is LeetCode 1137.

## Brute Force

Plain recursion calling itself three times per level, directly mirroring the definition. With no memoization, the same sub-values get recomputed repeatedly across all three branches.

Time Complexity: `O(3^n)`
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    public int tribonacci(int n) {
        if (n == 0) return 0;
        if (n == 1 || n == 2) return 1;

        return tribonacci(n - 1) + tribonacci(n - 2) + tribonacci(n - 3);
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up)

- Same idea as Fibonacci, just carrying three running values instead of two, since `T(n)` only ever depends on the previous three terms.
- Start from the base cases `T(0) = 0`, `T(1) = 1`, `T(2) = 1`.
- Walk forward from `3` to `n`, at each step computing `next = a + b + c`, then sliding all three variables forward by one position.
- No repeated subcalls, no call stack growth, each value computed exactly once.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int tribonacci(int n) {
        if (n == 0) return 0;
        if (n == 1 || n == 2) return 1;

        int a = 0, b = 1, c = 1;
        for (int i = 3; i <= n; i++) {
            int next = a + b + c;
            a = b;
            b = c;
            c = next;
        }
        return c;
    }
}
```
