# Linked List Cycle

Given the head of a linked list, determine whether it contains a cycle.

## Brute Force

Walk the list while recording every visited node in a HashSet. If you ever land on a node already in the set, a cycle exists; if you reach `null`, there isn't one.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        Set<ListNode> visited = new HashSet<>();
        ListNode curr = head;
        while (curr != null) {
            if (visited.contains(curr)) {
                return true;
            }
            visited.add(curr);
            curr = curr.next;
        }
        return false;
    }
}
```

## Optimal Approach — Fast & Slow Pointers (Floyd's Cycle Detection)

- `slow` and `fast` both start at `head`.
- Each step: `slow` moves 1 node, `fast` moves 2 nodes.
- If a cycle exists, `fast` eventually laps `slow` from behind inside the loop and they land on the same node → cycle confirmed, return `true`.
- If there's no cycle, `fast` (or `fast.next`) hits `null` first, since it's moving twice as fast → the loop ends safely, return `false`.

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
