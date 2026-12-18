# Rotate String

Given two strings `s` and `goal`, return true if `s` can become `goal` after some number of left shifts (rotations).

## Brute Force

Verify that both strings have equal length, then find every index in `goal` that matches the first character of `s`. For each matching index, build the rotated string using `StringBuilder` and compare it with `s`.

Time Complexity: `O(n^2)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean rotateString(String s, String goal) {
        if (s.length() != goal.length()) {
            return false;
        }
        StringBuilder sb = new StringBuilder();
        char start = s.charAt(0);
        for (int i = 0; i < goal.length(); i++) {
            if (goal.charAt(i) == start) {
                sb.setLength(0);
                sb.append(goal.substring(i)).append(goal.substring(0, i));
                if (sb.toString().equals(s)) {
                    return true;
                }
            }
        }
        return false;
    }
}
```

## Optimal Approach — Two Pointer with Modular Indexing

- Check both strings share the same length `n` first.
- Try every possible rotation offset `i` from `0` to `n - 1`.
- For a given offset, walk `j` from `0` to `n - 1` and compare `s.charAt(j)` against `goal.charAt((i + j) % n)`. The modulo wraps the index back to the start of `goal` once it runs past the end, simulating a rotation without ever building a new string.
- If all `n` characters match for some offset, `s` is a rotation of `goal`.
- This avoids the extra space of building rotated strings, at the same time complexity as the brute force.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public boolean rotateString(String s, String goal) {
        int n = s.length();
        if (n != goal.length()) return false;
        for (int i = 0; i < n; i++) {
            int j = 0;
            while (j < n && s.charAt(j) == goal.charAt((i + j) % n)) j++;
            if (j == n) return true;
        }
        return false;
    }
}
```
