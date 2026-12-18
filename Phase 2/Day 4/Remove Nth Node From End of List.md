# Remove Nth Node From End of List

Given the head of a linked list, remove the `n`th node from the end of the list and return the head. This is LeetCode 19.

## Brute Force

Walk the list once to count its total length `len`. The node to remove is at position `len - n` from the start, so walk again to the node just before it and unlink it.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        int len = 0;
        for (ListNode node = head; node != null; node = node.next) {
            len++;
        }
        ListNode dummy = new ListNode(-1);
        dummy.next = head;
        ListNode prev = dummy;
        for (int i = 0; i < len - n; i++) {
            prev = prev.next;
        }
        prev.next = prev.next.next;
        return dummy.next;
    }
}
```

## Optimal Approach — Two Pointer (Gap of N)

- Two pointers, `ptr1` and `ptr2`, both start at a `dummy` node placed before `head`.
- Advance `ptr2` alone by `n` steps first, opening up a gap of exactly `n` nodes between `ptr1` and `ptr2`.
- Then move both pointers forward together, one step at a time, until `ptr2` reaches the last node.
- Because the gap stayed fixed at `n`, `ptr1` now sits exactly one node before the one to remove, regardless of the list's total length.
- Unlink it directly: `ptr1.next = ptr1.next.next`. This finds and removes the target node in a single pass, with no separate length count.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {

        if (head == null || head.next == null) {
            return null;
        }

        ListNode dummy = new ListNode(-1);
        dummy.next = head;
        ListNode ptr1 = dummy;
        ListNode ptr2 = dummy;

        for (int i = 0; i < n; i++) {
            ptr2 = ptr2.next;
        }
        while (ptr2.next != null) {
            ptr1 = ptr1.next;
            ptr2 = ptr2.next;
        }
        ptr1.next = ptr1.next.next;
        return dummy.next;
    }
}
```
