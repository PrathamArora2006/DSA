# Linked List Cycle II

Given the head of a linked list, return the node where the cycle begins, or `null` if there is no cycle.

## Brute Force

Walk the list while recording every visited node in a HashSet. The first node you encounter that's already in the set is where the cycle begins; if you reach `null` first, there's no cycle.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        Set<ListNode> visited = new HashSet<>();
        ListNode curr = head;
        while (curr != null) {
            if (visited.contains(curr)) {
                return curr;
            }
            visited.add(curr);
            curr = curr.next;
        }
        return null;
    }
}
```

## Optimal Approach — Fast & Slow Pointers (Floyd's Cycle Detection, Two Phases)

- **Phase 1 — detect the cycle:** `slow` and `fast` both start at `head`; `slow` moves 1 node and `fast` moves 2 nodes per step until they meet. If `fast` (or `fast.next`) hits `null` first, there's no cycle, return `null`.
- **Phase 2 — find the entry point:** once `slow` and `fast` meet, reset `slow` back to `head` and leave `fast` at the meeting point.
- Move both pointers one node at a time from here.
- Because the distance from `head` to the cycle's start equals the distance from the meeting point back to the cycle's start (modulo the cycle length), the two pointers are now guaranteed to meet exactly at the cycle's entry node.
- Return that meeting node.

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
