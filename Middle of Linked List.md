# Middle of the Linked List

## Optimal Approach

Find the middle node in a single pass using the slow and fast pointer technique.

1. Handle the base case: if `head` is `null` or `head.next` is `null` (zero or one node), return `head` immediately.
2. Initialize two pointers, `slow` and `fast`, both starting at `head`.
3. Loop while `fast != null && fast.next != null` so `fast` can safely jump two nodes ahead without a null pointer error.
4. On each iteration, move `slow` forward by one node (`slow = slow.next`) and move `fast` forward by two nodes (`fast = fast.next.next`).
5. Because `fast` travels twice as fast as `slow`, when `fast` reaches the end of the list (`null` for even length, or the last node where `fast.next == null` for odd length), `slow` lands at the middle node (and the second middle node when the length is even).
6. Return `slow`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode middleNode(ListNode head) {
        if(head==null || head.next == null) return head;
        ListNode slow=head,fast=head;
        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
        }
        return slow;
    }
}
```

```