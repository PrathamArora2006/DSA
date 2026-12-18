# Intersection of Two Linked Lists

Given the heads of two singly linked lists, return the node at which they intersect, or `null` if they don't intersect. This is LeetCode 160.

## Brute Force

For every node in list A, scan through the entirety of list B checking for a reference match. The first match found is the intersection point.

Time Complexity: `O(n * m)`
Space Complexity: `O(1)`

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        for (ListNode a = headA; a != null; a = a.next) {
            for (ListNode b = headB; b != null; b = b.next) {
                if (a == b) {
                    return a;
                }
            }
        }
        return null;
    }
}
```

## Optimal Approach — Two Pointer (Switch Heads)

- Two pointers, `a` and `b`, start at `headA` and `headB` respectively.
- Both advance one node at a time. When a pointer hits the end of its own list (`null`), redirect it to the head of the *other* list instead of stopping.
- If the lists intersect, both pointers end up traveling the exact same total distance, `lenA + lenB`, by the time they reach the intersection point, so they arrive there together.
- If the lists don't intersect, both pointers still travel the same total distance and reach `null` at the same time, so the loop ends with `a == b == null`.
- Either way, the loop condition `a != b` naturally stops at the right node.

Time Complexity: `O(n + m)`
Space Complexity: `O(1)`

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        ListNode a = headA;
        ListNode b = headB;
        while (a != b) {
            a = (a == null) ? headB : a.next;
            b = (b == null) ? headA : b.next;
        }
        return a;
    }
}
```
