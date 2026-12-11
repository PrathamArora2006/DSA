# Majority Element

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

## Optimal Approach (Array)

Use the Boyer Moore Voting Algorithm with a candidate and a counter. When the counter reaches zero, pick the current element as the new candidate. Increment the counter when the element matches the candidate and decrement it otherwise.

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

## Optimal Approach (HashMap)

Store the frequency of each element in a HashMap while scanning the array. As soon as any element reaches a frequency greater than half the array length, return that element.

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
