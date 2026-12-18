# Delete the Middle Node of a Linked List

Given the head of a singly linked list, delete its middle node and return the head of the modified list. If there are two middle nodes, delete the second one. This is LeetCode 2095.

## Brute Force

Walk the list once to count its length `n`. If there's only one node, the list becomes empty. Otherwise walk again to the node just before index `n / 2` and unlink the node after it.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode deleteMiddle(ListNode head) {
        if (head == null || head.next == null) {
            return null;
        }
        int n = 0;
        for (ListNode node = head; node != null; node = node.next) {
            n++;
        }
        ListNode prev = head;
        for (int i = 0; i < n / 2 - 1; i++) {
            prev = prev.next;
        }
        prev.next = prev.next.next;
        return head;
    }
}
```

## Optimal Approach — Fast & Slow Pointers (Offset by One)

- Same fast/slow pattern as finding the middle, but `fast` starts one extra step ahead, at `head.next.next` instead of `head`.
- That one-step head start means when `fast` runs off the end, `slow` lands on the node right *before* the middle, instead of on the middle itself.
- With `slow` already positioned just before the node to delete, unlink it directly: `slow.next = slow.next.next`.
- This finds and deletes the middle node in a single pass, no separate length count needed.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode deleteMiddle(ListNode head) {
        if (head == null || head.next == null) {
            return null;
        }
        ListNode slow = head;
        ListNode fast = head.next.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        slow.next = slow.next.next;
        return head;
    }
}
```
