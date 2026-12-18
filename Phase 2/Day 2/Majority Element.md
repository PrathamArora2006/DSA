# Majority Element

Given an array of size `n`, return the element that appears more than `n / 2` times. The majority element is guaranteed to exist.

## Brute Force

Count the frequency of every element using two nested loops. For each element, scan the array to count its occurrences and return it as soon as its count exceeds half the array length. This approach can hit time limit exceeded on large inputs.

Time Complexity: `O(n^2)`
Space Complexity: `O(1)`

```java
class Solution {
    public int majorityElement(int[] nums) {
        int length = nums.length / 2;
        for (int i = 0; i < nums.length; i++) {
            int count = 0;
            for (int j = 0; j < nums.length; j++) {
                if (nums[j] == nums[i]) count += 1;
                if (count > length) return nums[i];
            }
        }
        return 0;
    }
}
```

## Optimal Approach — Boyer-Moore Voting Algorithm

- Keep a `candidate` and a `count`, starting with `count = 0`.
- Whenever `count` hits `0`, the current element becomes the new `candidate`.
- If the current element matches `candidate`, increment `count`; otherwise decrement it.
- Since the majority element appears more than `n / 2` times, it can never be fully "cancelled out" by the other elements, so it survives as the final `candidate`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;
        for (int num : nums) {
            if (count == 0) {
                candidate = num;
            }
            if (num == candidate) {
                count++;
            } else {
                count--;
            }
        }
        return candidate;
    }
}
```

## Alternative Optimal Approach — Hash Map Frequency Count

- Store each element's running frequency in a `HashMap` while scanning once.
- After updating a count, check if it has crossed `n / 2`.
- Return the element the moment its frequency crosses that threshold, without needing to finish the scan.
- Trades the `O(1)` space of Boyer-Moore for `O(n)` space, in exchange for a more direct, easier-to-read counting approach.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public int majorityElement(int[] nums) {
        Map<Integer, Integer> counts = new HashMap<>();
        int threshold = nums.length / 2;
        for (int num : nums) {
            int freq = counts.getOrDefault(num, 0) + 1;
            if (freq > threshold) {
                return num;
            }
            counts.put(num, freq);
        }
        return 0;
    }
}
```
