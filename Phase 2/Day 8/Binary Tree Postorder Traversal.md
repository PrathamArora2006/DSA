# Binary Tree Postorder Traversal

Given the `root` of a binary tree, return the postorder traversal of its nodes' values. In postorder traversal, nodes are visited in the order: left subtree, right subtree, then root. This is LeetCode 145.

## Optimal Approach — Recursive DFS

- Declare `ans` (`List<Integer>`) up front in `postorderTraversal` and pass it to the helper `traversal(root, ans)`.
- **Base case**: if `root == null`, return immediately since there is no node to process.
- **Recurse left, then right**: call `traversal(root.left, ans)` followed by `traversal(root.right, ans)` to process both subtrees before the current node.
- **Visit root**: add `root.val` to `ans` after both subtrees finish.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree), excluding the output list

```java
class Solution {
    public static void traversal(TreeNode root, List<Integer> ans) {
        if (root == null) {
            return;
        }
        traversal(root.left, ans);
        traversal(root.right, ans);
        ans.add(root.val);
    }
    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> ans = new ArrayList<>();
        traversal(root, ans);
        return ans;
    }
}
```
