# Fibonacci Number

Given `n`, return the `n`th Fibonacci number, where `F(0) = 0`, `F(1) = 1`, and `F(n) = F(n-1) + F(n-2)` for `n > 1`. This is LeetCode 509.

## Brute Force

Plain recursion, calling itself twice per level, directly mirroring the definition. It recomputes the same sub-values many times over since there's no memoization, which is what makes it exponential.

Time Complexity: `O(2^n)`
Space Complexity: `O(n)` for the recursion call stack

```java
class Solution {
    public int fib(int n) {
        if (n == 0) return 0;
        if (n == 1 || n == 2) return 1;
        return fib(n - 1) + fib(n - 2);
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up)

- Instead of recomputing `fib(n-1)` and `fib(n-2)` from scratch at every call, build the sequence up from the base cases.
- Keep only the last two values, `prev` and `curr`, since computing `fib(n)` only ever needs `fib(n-1)` and `fib(n-2)`.
- At each step, advance both: the new `curr` becomes `prev + curr`, and the old `curr` becomes the new `prev`.
- Repeat `n` times. No repeated work, no call stack growth, each value computed exactly once.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int fib(int n) {
        if (n == 0) return 0;
        int prev = 0, curr = 1;
        for (int i = 2; i <= n; i++) {
            int next = prev + curr;
            prev = curr;
            curr = next;
        }
        return curr;
    }
}
```
