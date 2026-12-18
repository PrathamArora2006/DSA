# Remove Duplicates from Sorted List

Given the head of a sorted singly linked list, delete all duplicate values so each value appears only once, and return the sorted list. This is LeetCode 83.

## Brute Force

Collect every distinct value into a list by checking membership before adding, then rebuild a fresh linked list from that list of values.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        java.util.List<Integer> values = new java.util.ArrayList<>();
        for (ListNode node = head; node != null; node = node.next) {
            if (values.isEmpty() || values.get(values.size() - 1) != node.val) {
                values.add(node.val);
            }
        }
        ListNode dummy = new ListNode(-1);
        ListNode curr = dummy;
        for (int v : values) {
            curr.next = new ListNode(v);
            curr = curr.next;
        }
        return dummy.next;
    }
}
```

## Optimal Approach — Single Pointer, Skip Adjacent Duplicate

- Because the list is already sorted, any duplicate of a value sits immediately next to it, there's never a gap.
- Walk the list with one pointer, `curr`.
- If `curr.val` equals `curr.next.val`, skip the duplicate by relinking `curr.next = curr.next.next`, and don't advance `curr` yet, since there might be more than one duplicate in a row.
- Otherwise advance `curr` normally.
- No extra list or extra space is needed, since the existing nodes are simply relinked around the duplicates.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode curr = head;
        while (curr != null && curr.next != null) {
            if (curr.val == curr.next.val) {
                curr.next = curr.next.next;
            } else {
                curr = curr.next;
            }
        }
        return head;
    }
}
```
