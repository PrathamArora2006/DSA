# Symmetric Tree

Given the `root` of a binary tree, check whether it is a mirror of itself (that is, symmetric around its center). This is LeetCode 101.

## Optimal Approach — Recursive DFS (Mirror Comparison)

- Call `traversal(root.left, root.right)` to compare the left and right subtrees as mirror images.
- **Both null**: if `left == null && right == null`, both mirror positions are empty, so return `true`.
- **One null**: if `left == null || right == null`, only one side has a node, so the tree is not symmetric; return `false`.
- **Value mismatch**: if `left.val != right.val`, the mirrored nodes do not match; return `false`.
- **Mirror recursion**: check both the outer pair `traversal(left.left, right.right)` and the inner pair `traversal(left.right, right.left)` combined with `&&`.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree)

```java
class Solution {
    public static boolean traversal(TreeNode left, TreeNode right) {
        if (left == null && right == null) return true;
        if (left == null || right == null) return false;
        if (left.val != right.val) return false;
        return traversal(left.left, right.right) && traversal(left.right, right.left);
    }
    public boolean isSymmetric(TreeNode root) {
        return traversal(root.left, root.right);
    }
}
```
