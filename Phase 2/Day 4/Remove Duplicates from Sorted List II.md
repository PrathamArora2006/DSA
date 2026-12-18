# Remove Duplicates from Sorted List II

Given the head of a sorted linked list, delete all nodes that have duplicate values, leaving only distinct numbers from the original list. Unlike LeetCode 83, every node that had a duplicate gets removed completely, not just trimmed down to one copy. This is LeetCode 82.

## Brute Force

Count how many times each value occurs using a HashMap in one pass, then build a new list keeping only the values whose count is exactly 1.

Time Complexity: `O(n)`
Space Complexity: `O(n)`

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        Map<Integer, Integer> counts = new HashMap<>();
        for (ListNode n = head; n != null; n = n.next) {
            counts.merge(n.val, 1, Integer::sum);
        }
        ListNode dummy = new ListNode(0);
        ListNode tail = dummy;
        for (ListNode n = head; n != null; n = n.next) {
            if (counts.get(n.val) == 1) {
                tail.next = new ListNode(n.val);
                tail = tail.next;
            }
        }
        return dummy.next;
    }
}
```

## Optimal Approach — Dummy Node + Pointer Skip

- A `dummy` node is placed before `head`, with `prev` starting there. This matters because the duplicate run can include the very first node, so there needs to be a safe node before it to relink from.
- Walk `head` through the list. If `head.val` equals `head.next.val`, a duplicate run has started: keep advancing `head` through every node that shares this value.
- Once the run ends, relink `prev.next` to skip past the entire run in one move: `prev.next = head.next`.
- If `head.val` is not a duplicate, just advance `prev` normally to catch up.
- Because the list is sorted, every copy of a duplicated value is guaranteed to be adjacent, so a single forward pass is enough to find and remove every run.

Time Complexity: `O(n)`
Space Complexity: `O(1)`

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode dummy = new ListNode(0);
        ListNode prev = dummy;
        dummy.next = head;

        while (head != null) {
            if (head.next != null && head.val == head.next.val) {
                while (head.next != null && head.val == head.next.val) {
                    head = head.next;
                }
                prev.next = head.next;
            } else {
                prev = prev.next;
            }
            head = head.next;
        }
        return dummy.next;
    }
}
```
