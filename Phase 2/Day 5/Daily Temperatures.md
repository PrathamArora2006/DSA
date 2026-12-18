# Daily Temperatures

Given an array of daily temperatures, return an array where each index holds the number of days to wait until a warmer temperature; `0` if no future day is warmer. This is LeetCode 739.

## Brute Force

For each day `i`, scan forward day by day until a strictly warmer temperature is found, and record the gap. If none is found, the answer stays `0`.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)` excluding the output array

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        int[] ans = new int[n];
        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (temperatures[j] > temperatures[i]) {
                    ans[i] = j - i;
                    break;
                }
            }
        }
        return ans;
    }
}
```

## Optimal Approach — Monotonic Stack

- Walk the array right to left, keeping a stack of indices whose temperatures form a decreasing (or equal) sequence from the current position onward, the only candidates that could be a "next warmer day" for something further back.
- Before processing index `i`, pop off every index whose temperature is `<= temperatures[i]`, since those can never be the answer for anything to the left of `i` either, `i` itself blocks them.
- Whatever remains on top of the stack after popping is the nearest warmer day to the right of `i`, so the answer is the gap between its index and `i`.
- Push `i` itself so it can serve as a candidate for indices further left.
- Each index is pushed once and popped at most once, so the inner while loop doesn't change the overall linear time.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public int[] dailyTemperatures(int[] temperatures) {
        int n = temperatures.length;
        Stack<Integer> st = new Stack<>();
        int[] ans = new int[n];

        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() && temperatures[i] >= temperatures[st.peek()]) {
                st.pop();
            }
            if (!st.isEmpty()) {
                ans[i] = st.peek() - i;
            }
            st.push(i);
        }
        return ans;
    }
}
```
