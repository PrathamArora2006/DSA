# Balanced Binary Tree

Given a binary tree, determine if it is height-balanced. A height-balanced binary tree is a binary tree in which the depth of the two subtrees of every node never differs by more than `1`. This is LeetCode 110.

## Brute Force — Top-Down DFS

- **Base case**: if `root == null`, an empty tree is balanced, so return `true`.
- **Check current node**: compute the heights of both subtrees (`l = maxDepth(root.left)` and `r = maxDepth(root.right)`). If `Math.abs(l - r) > 1`, return `false`.
- **Recurse on subtrees**: verify both `isBalanced(root.left)` and `isBalanced(root.right)` are also balanced.
- Because `maxDepth` recomputes heights from scratch at every node, the same nodes are visited multiple times across levels.

Time Complexity: `O(n^2)` in the worst case for a skewed tree (`O(n log n)` for a balanced tree)
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree

```java
class Solution {
    public boolean isBalanced(TreeNode root) {
        if (root == null) return true;
        int l = maxDepth(root.left);
        int r = maxDepth(root.right);
        if (Math.abs(l - r) > 1) return false;
        return isBalanced(root.left) && isBalanced(root.right);
    }
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        int l = maxDepth(root.left);
        int m = maxDepth(root.right);
        return Math.max(l, m) + 1;
    }
}
```

## Optimal Approach — Bottom-Up DFS

- Compute height and balance in a single post-order traversal using a helper `height(root)` that returns `-1` as soon as any subtree is unbalanced.
- **Base case**: if `root == null`, return `0`.
- **Check subtrees**: get `left = height(root.left)` and `right = height(root.right)`. If either is `-1`, propagate `-1` upward immediately without further checks.
- **Check current node**: if `Math.abs(left - right) > 1`, return `-1`; otherwise return `Math.max(left, right) + 1`.
- In `isBalanced(root)`, return `height(root) != -1`.

Time Complexity: `O(n)` where `n` is the number of nodes, since each node is visited once
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree

```java
class Solution {
    public int height(TreeNode root) {
        if (root == null) return 0;
        int left = height(root.left);
        if (left == -1) return -1;
        int right = height(root.right);
        if (right == -1) return -1;
        if (Math.abs(left - right) > 1) return -1;
        return Math.max(left, right) + 1;
    }
    public boolean isBalanced(TreeNode root) {
        return height(root) != -1;
    }
}
```
