# Linked List Cycle II

## Optimal Approach

Find the node where the cycle begins using Floyd's Cycle Detection algorithm in two phases.

1. Initialize two pointers, `slow` and `fast`, both starting at `head`.
2. In the first phase, loop while `fast != null && fast.next != null`, advancing `slow` by one node (`slow = slow.next`) and `fast` by two nodes (`fast = fast.next.next`).
3. If `slow == fast`, a cycle is confirmed at this meeting point.
4. In the second phase, reset `slow` back to `head` while keeping `fast` at the meeting point.
5. Advance both `slow` and `fast` one node at a time (`slow = slow.next`, `fast = fast.next`) while `slow != fast`.
6. Because the distance from `head` to the cycle entry equals the remaining distance from the meeting point to the cycle entry modulo the cycle length, both pointers meet at the exact cycle start node. Return `slow`.
7. If the outer loop ends because `fast` or `fast.next` becomes `null`, no cycle exists, so return `null`.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head;
        ListNode fast = head;

        while(fast != null && fast.next != null){
            slow = slow.next;
            fast = fast.next.next;
            if(slow == fast){
                slow = head;
                while(slow != fast) {
                    slow = slow.next;
                    fast = fast.next;
                }
                return slow;
            }
        }
        return null;
    }
}
```
