# Next Greater Element

For every element in an array, find the first element to its right that is strictly greater than it; if no such element exists, use -1. This is a GeeksforGeeks problem, not a numbered LeetCode question.

## Brute Force

For every index `i`, scan forward linearly until a strictly greater element is found.

Time Complexity: `O(n^2)`
Space Complexity: `O(n)` for the output

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        int n = arr.length;
        ArrayList<Integer> ans = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            int next = -1;
            for (int j = i + 1; j < n; j++) {
                if (arr[j] > arr[i]) {
                    next = arr[j];
                    break;
                }
            }
            ans.add(next);
        }
        return ans;
    }
}
```

## Optimal Approach — Monotonic Stack

- Walk the array right to left, keeping a stack that only ever holds values in decreasing order from bottom to top (a monotonic decreasing stack).
- Before handling index `i`, pop every value off the stack that is `<= arr[i]`. Those values can never be the "next greater" for anything still to be processed, since `arr[i]` itself is bigger and sits further left, blocking them.
- Whatever remains on top of the stack after popping, if anything, is the first element to the right of `i` that's strictly greater than `arr[i]`, that's the answer for this index.
- Push `arr[i]` onto the stack so it can serve as a candidate "next greater" answer for elements further to the left.
- Each element is pushed once and popped at most once, which is what keeps the whole pass linear despite the inner while loop.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        ArrayList<Integer> ans = new ArrayList<>();
        int n = arr.length;
        Stack<Integer> st = new Stack<>();

        for (int i = 0; i < n; i++) {
            ans.add(-1);
        }
        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() && st.peek() <= arr[i]) {
                st.pop();
            }
            if (!st.isEmpty()) {
                ans.set(i, st.peek());
            }
            st.push(arr[i]);
        }
        return ans;
    }
}
```
