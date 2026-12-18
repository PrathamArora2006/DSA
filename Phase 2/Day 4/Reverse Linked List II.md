# Reverse Linked List II

Given the head of a singly linked list and two positions `left` and `right`, reverse the nodes of the list from position `left` to position `right`, and return the head. This is LeetCode 92.

## Brute Force

Walk to position `left`, collect every value from `left` to `right` into a list, reverse that list, then walk the same range again writing the reversed values back into the existing nodes.

Time Complexity: `O(n)`
Space Complexity: `O(right - left)`

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode curr = head;
        for (int i = 1; i < left; i++) {
            curr = curr.next;
        }
        java.util.List<Integer> vals = new java.util.ArrayList<>();
        ListNode node = curr;
        for (int i = 0; i < right - left + 1; i++) {
            vals.add(node.val);
            node = node.next;
        }
        java.util.Collections.reverse(vals);
        node = curr;
        for (int v : vals) {
            node.val = v;
            node = node.next;
        }
        return head;
    }
}
```

## Optimal Approach — In-Place Pointer Reversal Within Bounds

- Walk `leftPrev` to just before position `left`, so it marks the boundary right before the segment that needs reversing.
- Save `curr` at this point as `subListHead`, since after reversal this node becomes the tail of the reversed segment.
- Reverse the segment from `left` to `right` exactly like a full list reversal, using the usual `prev` / `curr` / `next` three-pointer walk, but only for `right - left + 1` steps.
- After the loop, `prev` is the new head of the reversed segment and `curr` is the node right after it.
- Reconnect the pieces: point `leftPrev.next` to `prev` (the new segment head), and `subListHead.next` to `curr` (the node after the segment), stitching the reversed middle back into the rest of the list.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode dummy = new ListNode(0);
        dummy.next = head;
        ListNode leftPrev = dummy;

        ListNode curr = head;

        for (int i = 0; i < left - 1; i++) {
            curr = curr.next;
            leftPrev = leftPrev.next;
        }
        ListNode subListHead = curr;

        ListNode prev = null;
        for (int i = 0; i < right - left + 1; i++) {
            ListNode next = curr.next;
            curr.next = prev;
            prev = curr;
            curr = next;
        }
        leftPrev.next = prev;
        subListHead.next = curr;
        return dummy.next;
    }
}
```
