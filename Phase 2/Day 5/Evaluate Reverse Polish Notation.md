# Evaluate Reverse Polish Notation

Given an array of tokens representing an arithmetic expression in Reverse Polish Notation, evaluate it and return the result. Valid operators are `+`, `-`, `*`, `/`. This is LeetCode 150.

## Brute Force

Repeatedly scan the token list for the first operator, apply it to the two operand tokens right before it, and replace all three with the single result. Keep rescanning from the start until only one token remains.

Time Complexity: `O(n^2)`
Space Complexity: `O(n)`

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public int evalRPN(String[] tokens) {
        List<String> list = new ArrayList<>();
        for (String t : tokens) list.add(t);

        while (list.size() > 1) {
            for (int i = 0; i < list.size(); i++) {
                String c = list.get(i);
                if (c.equals("+") || c.equals("-") || c.equals("*") || c.equals("/")) {
                    int second = Integer.parseInt(list.get(i - 1));
                    int first = Integer.parseInt(list.get(i - 2));
                    int result = switch (c) {
                        case "+" -> first + second;
                        case "-" -> first - second;
                        case "*" -> first * second;
                        default -> first / second;
                    };
                    list.subList(i - 2, i + 1).clear();
                    list.add(i - 2, String.valueOf(result));
                    break;
                }
            }
        }
        return Integer.parseInt(list.get(0));
    }
}
```

## Optimal Approach — Stack

- Push every number token onto the stack as it's parsed.
- On hitting an operator, pop twice: the first pop is the right-hand operand, the second pop is the left-hand operand, since the stack reverses the order they were pushed in.
- Addition and multiplication are commutative so pop order doesn't matter there; subtraction and division need `second - first` / `second / first`.
- Push the computed result back so it's available for the next operator.
- After processing every token, exactly one value remains on the stack: the final answer.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public int evalRPN(String[] tokens) {
        Stack<Integer> st = new Stack<>();
        for (String c : tokens) {
            if (c.equals("+")) {
                int first = st.pop();
                int second = st.pop();
                st.push(first + second);
            } else if (c.equals("*")) {
                int first = st.pop();
                int second = st.pop();
                st.push(first * second);
            } else if (c.equals("-")) {
                int first = st.pop();
                int second = st.pop();
                st.push(second - first);
            } else if (c.equals("/")) {
                int first = st.pop();
                int second = st.pop();
                st.push(second / first);
            } else {
                st.push(Integer.parseInt(c));
            }
        }
        return st.peek();
    }
}
```
