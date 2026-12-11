# Linked List Cycle

## Optimal Approach

Detect whether the linked list contains a cycle using Floyd's Cycle Detection algorithm with two pointers moving at different speeds.

1. Initialize two pointers, `slow` and `fast`, both starting at `head`.
2. Loop while `fast != null && fast.next != null` so `fast` can safely advance two nodes per iteration without a null pointer error.
3. On each iteration, move `slow` forward by one node (`slow = slow.next`) and move `fast` forward by two nodes (`fast = fast.next.next`).
4. Check if `slow == fast`. If the two pointers meet at the same node, a cycle exists because `fast` has lapped `slow` inside the loop, so return `true`.
5. If the loop terminates because `fast` or `fast.next` becomes `null`, the list has an end and no cycle exists, so return `false`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
            if(slow == fast){
                return true;
            }
        }
        return false;
    }
}
```
