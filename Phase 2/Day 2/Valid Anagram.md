# Valid Anagram

Given two strings, return true if the second is an anagram of the first, meaning it uses the exact same letters the same number of times.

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

## Optimal Approach — Frequency Array (Counting)

- Check both strings have equal length first; if not, they can't be anagrams.
- Use a fixed 26-slot array, one per lowercase letter.
- Walk both strings together: increment the slot for each character in `s`, decrement the slot for the same-position character in `t`.
- If `s` and `t` are anagrams, every letter added by `s` is cancelled out by `t`, so every slot ends at exactly `0`.
- If any slot is non-zero at the end, the letter counts didn't match, so return `false`.

Time Complexity: `O(n)`
Space Complexity: `O(1)` (fixed 26-slot array)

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
