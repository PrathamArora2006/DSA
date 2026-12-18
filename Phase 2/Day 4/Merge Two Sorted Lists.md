# Merge Two Sorted Lists

Given the heads of two sorted linked lists, merge them into one sorted list and return its head. This is LeetCode 21.

## Brute Force

Collect every value from both lists into an array, sort the array, then build a brand new list from the sorted values. Ignores that both inputs were already sorted.

Time Complexity: `O((n + m) log(n + m))`
Space Complexity: `O(n + m)`

```java
import java.util.Arrays;

class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        java.util.List<Integer> values = new java.util.ArrayList<>();
        for (ListNode n = list1; n != null; n = n.next) values.add(n.val);
        for (ListNode n = list2; n != null; n = n.next) values.add(n.val);
        Integer[] sorted = values.toArray(new Integer[0]);
        Arrays.sort(sorted);
        ListNode dummy = new ListNode(-1);
        ListNode curr = dummy;
        for (int v : sorted) {
            curr.next = new ListNode(v);
            curr = curr.next;
        }
        return dummy.next;
    }
}
```

## Optimal Approach — Two Pointer Merge

- Two pointers walk `list1` and `list2` at the same time, alongside a dummy head and a tail pointer for the result.
- At each step, compare the current node of each list and attach whichever one is smaller to the result, then advance only that list's pointer.
- Once one list is fully consumed, the other list is already sorted, so attach whatever remains of it directly, no further comparisons needed.
- This is the same merge step used in merge sort, just applied to two already-sorted linked lists instead of arrays.

Time Complexity: `O(n + m)`
Space Complexity: `O(1)` (reuses existing nodes, no new list allocated)

```java
class Solution {
    public ListNode mergeTwoLists(ListNode list1, ListNode list2) {
        ListNode tempList = new ListNode(-1);
        ListNode curr = tempList;

        while (list1 != null && list2 != null) {
            if (list1.val < list2.val) {
                curr.next = list1;
                list1 = list1.next;
            } else {
                curr.next = list2;
                list2 = list2.next;
            }
            curr = curr.next;
        }
        if (list1 != null) {
            curr.next = list1;
            list1 = list1.next;
        }
        if (list2 != null) {
            curr.next = list2;
            list2 = list2.next;
        }
        return tempList.next;
    }
}
```
