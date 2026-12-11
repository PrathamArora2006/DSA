# Is Subsequence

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

## Two Pointer (charAt)

Use two pointers `l` on `s` and `r` on `t`. Advance `l` whenever the characters match and always advance `r`. Return true if `l` reaches the end of `s`.

Time Complexity: `O(n)`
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

## Optimal Approach (charArray)

Convert both strings to character arrays so two pointer comparisons use direct array indexing instead of `charAt` calls, reducing method call overhead in Java.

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
