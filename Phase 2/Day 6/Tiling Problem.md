# Tiling Problem

Given a `4 x n` grid and tiles of size `1 x 4` or `4 x 1`, count the number of ways to fully tile the grid. This is a GeeksforGeeks problem, not a numbered LeetCode question.

## Brute Force

Plain recursion matching the recurrence directly: the last column is filled either by a vertical `4x1` tile covering just one column (leaving a `4 x (n-1)` grid), or by four horizontal `1x4` tiles stacked together covering four columns (leaving a `4 x (n-4)` grid), giving `tiling(n) = tiling(n-1) + tiling(n-4)`. With no memoization, overlapping subproblems get recomputed many times.

Time Complexity: exponential (roughly `O(1.9^n)`, since the branching factor is just under 2)
Space Complexity: `O(n)` for the recursion call stack

```java
public class Main {
    static int tiling(int n) {
        if (n < 4) return 1;
        if (n == 4) return 2;

        return tiling(n - 1) + tiling(n - 4);
    }
    public static void main(String[] args) {
        int n = 5;
        System.out.println(tiling(n));
    }
}
```

## Optimal Approach — Dynamic Programming (Bottom-Up, Sliding Window)

- Every call only ever needs the result from 1 and 4 columns back, so there's no need to store the whole table, just the last 4 values.
- Seed the window with the base cases: columns `1`, `2`, and `3` each have exactly `1` way (only vertical tiles fit), and column `4` has `2` ways (all vertical, or four horizontal stacked).
- For every column past `4`, the new value is the sum of the value 1 step back and the value 4 steps back, taken directly from the window.
- Slide the window forward by one position each time, dropping the oldest value and appending the new one.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
public class Main {
    static int tiling(int n) {
        if (n < 4) return 1;
        if (n == 4) return 2;

        int[] last4 = {1, 1, 1, 2}; // ways for columns 1, 2, 3, 4
        for (int i = 5; i <= n; i++) {
            int next = last4[3] + last4[0];
            last4[0] = last4[1];
            last4[1] = last4[2];
            last4[2] = last4[3];
            last4[3] = next;
        }
        return last4[3];
    }
    public static void main(String[] args) {
        int n = 5;
        System.out.println(tiling(n));
    }
}
```
