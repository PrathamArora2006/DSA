# Middle of the Linked List

Given the head of a singly linked list, return its middle node. If there are two middle nodes, return the second one.

## Brute Force

Walk the list once to count its length `n`, then walk it again for `n / 2` steps to land on the middle node.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode middleNode(ListNode head) {
        int n = 0;
        for (ListNode node = head; node != null; node = node.next) {
            n++;
        }
        ListNode curr = head;
        for (int i = 0; i < n / 2; i++) {
            curr = curr.next;
        }
        return curr;
    }
}
```

## Optimal Approach — Fast & Slow Pointers

- `slow` and `fast` both start at `head`.
- Each step: `slow` moves 1 node, `fast` moves 2 nodes.
- Since `fast` covers ground twice as quickly, by the time `fast` falls off the end of the list, `slow` has only covered half the distance, landing it exactly on the middle node.
- For an even-length list this naturally lands `slow` on the second of the two middle nodes, matching the problem's requirement, since `fast` runs out one step earlier.
- One pass, no need to know the length ahead of time.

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
