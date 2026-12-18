# Maximum Depth of Binary Tree

Given the `root` of a binary tree, return its maximum depth. A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node. This is LeetCode 104.

## Optimal Approach — Recursive DFS

- **Base case**: if `root == null`, return `0` since an empty tree has depth `0`.
- **Recurse on subtrees**: compute the maximum depth of the left subtree (`l = maxDepth(root.left)`) and the right subtree (`m = maxDepth(root.right)`).
- **Combine**: take the larger of the two subtree depths (`Math.max(l, m)`) and add `1` for the current `root` node.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree)

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        int l = maxDepth(root.left);
        int m = maxDepth(root.right);
        return Math.max(l, m) + 1;
    }
}
```
