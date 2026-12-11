# Valid Anagram

## Brute Force

Check whether both strings have the same length. Convert both strings to character arrays, sort each array, and return whether the two sorted arrays are equal.

Time Complexity: `O(n log n)`
Space Complexity: `O(n)`

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }
        char[] sChars = s.toCharArray();
        char[] tChars = t.toCharArray();
        Arrays.sort(sChars);
        Arrays.sort(tChars);
        return Arrays.equals(sChars, tChars);
    }
}
```

## Optimal Approach

Check whether both strings have the same length, then use a fixed 26 element frequency array for lowercase English letters. Increment the count for each character in `s` and decrement for each character in `t`, then verify every entry is zero.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) {
            return false;
        }
        int[] counts = new int[26];
        for (int i = 0; i < s.length(); i++) {
            counts[s.charAt(i) - 'a']++;
            counts[t.charAt(i) - 'a']--;
        }
        for (int count : counts) {
            if (count != 0) {
                return false;
            }
        }
        return true;
    }
}
```
