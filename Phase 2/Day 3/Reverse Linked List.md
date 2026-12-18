# Reverse Linked List

Given the head of a singly linked list, reverse it and return the new head.

## Brute Force

Walk the list once, collecting every node's value into an array, then walk the list a second time writing the values back in reverse order. This reverses the values without touching any pointers, at the cost of extra space.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        java.util.List<Integer> values = new java.util.ArrayList<>();
        ListNode node = head;
        while (node != null) {
            values.add(node.val);
            node = node.next;
        }
        node = head;
        for (int i = values.size() - 1; i >= 0 && node != null; i--) {
            node.val = values.get(i);
            node = node.next;
        }
        return head;
    }
}
```

## Optimal Approach — In-Place Pointer Reversal (Three Pointers)

- Three references move through the list together: `prev` (starts `null`), `curr` (starts at `head`), and a temporary `next`.
- At each node: save `curr.next` into `next` first, so the rest of the list isn't lost once the link is flipped.
- Point `curr.next` back to `prev`, reversing this node's direction.
- Advance `prev` to `curr`, and `curr` to the saved `next`.
- Repeat until `curr` is `null`. At that point `prev` is sitting on the last node of the original list, which is now the new head.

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
