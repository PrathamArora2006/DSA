# Factorial of a Number

Compute the factorial of a number `n`, i.e. `n * (n-1) * (n-2) * ... * 1`.

## Brute Force

Multiply the numbers from `2` up to `n` in a simple loop, with no function calls involved.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
public class Main {

    static int factorialIterative(int n) {
        int result = 1;
        for (int i = 2; i <= n; i++) {
            result *= i;
        }
        return result;
    }

    public static void main(String[] args) {
        int n = 5;
        System.out.println(factorialIterative(n));
    }
}
```

## Optimal Approach — Recursion

- Base case: `0!` and `1!` are both `1`.
- Otherwise, `n! = n * (n-1)!`, so the function calls itself with `n - 1` and multiplies the result by `n`.
- Each call shrinks `n` by one until it hits the base case, unwinding back up multiplying along the way.
- Not faster than the loop, same `O(n)` work, but it directly mirrors the mathematical definition, which is the point of the exercise.

Time Complexity: `O(n)`
Space Complexity: `O(n)` for the recursion call stack

```java
public class Main {

    static int factorial(int n) {
        if (n == 0 || n == 1) {
            return 1;
        }
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {
        int n = 5;
        System.out.println(factorial(n));
    }
}
```
