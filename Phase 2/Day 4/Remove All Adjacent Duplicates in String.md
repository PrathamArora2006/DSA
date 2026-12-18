# Remove All Adjacent Duplicates in String

Given a string, repeatedly remove any two adjacent characters that are the same until no such pair remains, and return the final string. This is LeetCode 1047.

## Brute Force

Repeatedly scan the whole string for the first adjacent matching pair and remove it, starting the scan over each time something gets removed.

Time Complexity: `O(n^2)`
Space Complexity: `O(n)`

```java
class Solution {
    public String removeDuplicates(String s) {
        StringBuilder sb = new StringBuilder(s);
        boolean removed = true;
        while (removed) {
            removed = false;
            for (int i = 0; i < sb.length() - 1; i++) {
                if (sb.charAt(i) == sb.charAt(i + 1)) {
                    sb.delete(i, i + 2);
                    removed = true;
                    break;
                }
            }
        }
        return sb.toString();
    }
}
```

## Optimal Approach — Stack

- Walk the string left to right, pushing each character onto a stack.
- Before pushing, check the top of the stack: if it's the same character as the current one, pop it instead of pushing. The two identical, adjacent characters cancel each other out.
- This handles chains correctly too: removing one pair can expose a new matching pair right underneath it on the stack, which gets cancelled automatically on the next matching character.
- Whatever is left on the stack at the end, read from bottom to top, is the fully reduced string. Since the stack naturally comes out top-first, reverse it when building the result.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public String removeDuplicates(String s) {
        Stack<Character> st = new Stack<>();
        for (char c : s.toCharArray()) {
            if (!st.isEmpty() && st.peek() == c) {
                st.pop();
            } else {
                st.push(c);
            }
        }
        StringBuilder result = new StringBuilder();
        while (!st.isEmpty()) {
            result.append(st.pop());
        }
        return result.reverse().toString();
    }
}
```
