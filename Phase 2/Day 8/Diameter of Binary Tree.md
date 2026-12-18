# Diameter of Binary Tree

Given the `root` of a binary tree, return the length of the diameter of the tree. The diameter of a binary tree is the length of the longest path between any two nodes in a tree, measured by the number of edges between them. This path may or may not pass through the root. This is LeetCode 543.

## Brute Force — Top-Down DFS

- At each node, the longest path passing through it equals `maxDepth(root.left) + maxDepth(root.right)`.
- Update `max` if this `current` path length is larger, then recurse into `root.left` and `root.right` to check every node as a potential turning point.
- Because `maxDepth` traverses the subtrees again for every node, the same nodes are visited repeatedly, leading to quadratic time in a skewed tree.

Time Complexity: `O(n^2)` in the worst case for a skewed tree (`O(n log n)` for a balanced tree)
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree

```java
class Solution {
    int max = 0;
    public int diameterOfBinaryTree(TreeNode root) {
        if (root == null) return 0;
        int current = maxDepth(root.left) + maxDepth(root.right);
        if (current > max) max = current;
        diameterOfBinaryTree(root.left);
        diameterOfBinaryTree(root.right);
        return max;
    }
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        int l = maxDepth(root.left);
        int r = maxDepth(root.right);
        return Math.max(l, r) + 1;
    }
}
```

## Optimal Approach — Bottom-Up DFS

- Compute subtree heights and update `maxDiameter` in a single post-order traversal using `traversal(root)`.
- **Base case**: if `root == null`, return `0`.
- **Recurse on subtrees**: compute `leftHeight = traversal(root.left)` and `rightHeight = traversal(root.right)`.
- **Update diameter**: the longest path through `root` has `leftHeight + rightHeight` edges, so update `maxDiameter = Math.max(maxDiameter, leftHeight + rightHeight)`.
- **Return height**: return `Math.max(leftHeight, rightHeight) + 1` to the parent so each node is visited only once.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree)

```java
class Solution {
    int maxDiameter = 0;
    public int traversal(TreeNode root) {
        if (root == null) {
            return 0;
        }
        int leftHeight = traversal(root.left);
        int rightHeight = traversal(root.right);
        maxDiameter = Math.max(maxDiameter, leftHeight + rightHeight);
        return Math.max(leftHeight, rightHeight) + 1;
    }
    public int diameterOfBinaryTree(TreeNode root) {
        traversal(root);
        return maxDiameter;
    }
}
```
