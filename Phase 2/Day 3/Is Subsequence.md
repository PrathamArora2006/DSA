# Is Subsequence

Given two strings `s` and `t`, return true if `s` is a subsequence of `t`, meaning the characters of `s` appear in `t` in the same order, not necessarily contiguously.

## Brute Force

Recursively generate all subsequences of `t` by choosing whether to include or skip each character. Return true if any generated subsequence matches `s`.

Time Complexity: `O(2^n * n)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        return helper(s, t, 0, new StringBuilder());
    }

    private boolean helper(String s, String t, int index, StringBuilder current) {
        if (current.length() == s.length() && current.toString().equals(s)) {
            return true;
        }
        if (index == t.length()) {
            return false;
        }
        current.append(t.charAt(index));
        if (helper(s, t, index + 1, current)) {
            return true;
        }
        current.deleteCharAt(current.length() - 1);
        return helper(s, t, index + 1, current);
    }
}
```

## Optimal Approach — Two Pointer

- Two pointers, `l` on `s` and `r` on `t`, both start at `0`.
- Walk `r` through every character of `t`. Whenever `s.charAt(l)` matches `t.charAt(r)`, advance `l` as well, since that character of `s` has now been matched in order.
- `r` always advances; `l` only advances on a match.
- If `l` reaches the end of `s` before `r` runs out, every character of `s` was found in order inside `t`, so `s` is a subsequence.

Time Complexity: `O(n)` (using `charAt`)
Space Complexity: `O(1)`

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        int l = 0;
        int r = 0;
        while (l < s.length() && r < t.length()) {
            if (s.charAt(l) == t.charAt(r)) {
                l++;
                r++;
            } else {
                r++;
            }
        }
        return l == s.length();
    }
}
```

## Alternative Optimal Approach — Two Pointer (Character Array)

- Same two pointer walk as above, but both strings are first converted to `char[]` arrays with `toCharArray()`.
- Array indexing (`sArr[l]`) is a direct memory access, while `charAt` carries a small method-call and bounds-check overhead in Java.
- The logic is identical; this version only trades a bit of extra space for fewer repeated `charAt` calls on long strings.

Time Complexity: `O(m + n)`
Space Complexity: `O(m + n)`

```java
class Solution {
    public boolean isSubsequence(String s, String t) {
        char[] sArr = s.toCharArray();
        char[] tArr = t.toCharArray();
        int l = 0;
        int r = 0;
        while (l < sArr.length && r < tArr.length) {
            if (sArr[l] == tArr[r]) {
                l++;
            }
            r++;
        }
        return l == sArr.length;
    }
}
```
