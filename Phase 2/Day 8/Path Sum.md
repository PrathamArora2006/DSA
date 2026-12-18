# Path Sum

Given the `root` of a binary tree and an integer `targetSum`, return `true` if the tree has a root-to-leaf path such that adding up all the values along the path equals `targetSum`, or `false` otherwise. A leaf is a node with no children. This is LeetCode 112.

## Optimal Approach — Recursive DFS

- **Null node**: if `root == null`, there is no valid path through this branch, so return `false`.
- **Leaf check**: if `root.left == null && root.right == null`, we reached a leaf; return `targetSum - root.val == 0` to check whether the remaining sum matches this leaf's value.
- **Recurse on children**: subtract `root.val` from `targetSum` and check `hasPathSum(root.left, targetSum) || hasPathSum(root.right, targetSum)` so either valid root-to-leaf path returns `true`.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree)

```java
class Solution {
    public boolean hasPathSum(TreeNode root, int targetSum) {
        if (root == null) {
            return false;
        }
        if (root.left == null && root.right == null) {
            return targetSum - root.val == 0;
        }
        targetSum = targetSum - root.val;
        return hasPathSum(root.left, targetSum) || hasPathSum(root.right, targetSum);
    }
}
```
