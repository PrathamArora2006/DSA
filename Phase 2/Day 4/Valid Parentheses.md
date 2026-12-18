# Valid Parentheses

Given a string containing just the characters `(`, `)`, `{`, `}`, `[`, `]`, determine if the input string is valid, meaning every bracket is closed by the same type of bracket and in the correct order. This is LeetCode 20.

## Brute Force

Repeatedly scan the string for any adjacent matching pair like `()`, `{}`, or `[]` and remove it, until no more pairs can be removed. The string is valid if it becomes empty.

Time Complexity: `O(n^2)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean isValid(String s) {
        StringBuilder sb = new StringBuilder(s);
        boolean removed = true;
        while (removed) {
            removed = false;
            int i = sb.indexOf("()");
            if (i == -1) i = sb.indexOf("{}");
            if (i == -1) i = sb.indexOf("[]");
            if (i != -1) {
                sb.delete(i, i + 2);
                removed = true;
            }
        }
        return sb.length() == 0;
    }
}
```

## Optimal Approach — Stack

- Push the *expected closing bracket* onto the stack whenever an opening bracket is seen (push `)` for `(`, `}` for `{`, `]` for `[`).
- When a closing bracket shows up, it has to match whatever is on top of the stack. Pop the stack and compare; a mismatch, or an empty stack with nothing to pop, means the string is invalid.
- Every valid bracket pair gets pushed and popped in last-in-first-out order, which is exactly how nested brackets need to close.
- At the end, the stack must be completely empty; anything left means some opening bracket was never closed.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean isValid(String s) {
        Stack<Character> st = new Stack<>();

        for (char c : s.toCharArray()) {
            if (c == '(') {
                st.push(')');
            } else if (c == '[') {
                st.push(']');
            } else if (c == '{') {
                st.push('}');
            } else {
                if (st.isEmpty() || st.pop() != c) {
                    return false;
                }
            }
        }
        return st.isEmpty();
    }
}
```
