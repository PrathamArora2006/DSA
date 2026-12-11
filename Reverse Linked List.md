# Reverse Linked List

## Optimal Approach

Reverse the singly linked list iteratively in place by redirecting each node's `next` pointer to point backward toward the previous node.

1. Initialize `prev` to `null` (which becomes the new tail's `next` pointer) and `curr` to `head`.
2. While `curr` is not `null`, repeat the following four pointer updates:
3. Save `curr.next` in a temporary variable `next` so the rest of the list is not lost when the link is reversed.
4. Point `curr.next` to `prev`, reversing the direction of the current node's link.
5. Advance `prev` to `curr` so `prev` tracks the new head of the reversed portion.
6. Advance `curr` to `next` to move to the next node in the original list.
7. When `curr` reaches `null`, `prev` points to the last node of the original list, which is the new head. Return `prev`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode prev = null;
        ListNode curr = head;
        while(curr!=null){
            ListNode next = curr.next;
            curr.next=prev;
            prev=curr;
            curr=next;
        }
    return prev;
    }
}
```

```