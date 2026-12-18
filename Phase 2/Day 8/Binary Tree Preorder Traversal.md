# Binary Tree Preorder Traversal

Given the `root` of a binary tree, return the preorder traversal of its nodes' values. In preorder traversal, nodes are visited in the order: root, left subtree, then right subtree. This is LeetCode 144.

## Optimal Approach — Recursive DFS

- Declare `ans` (`List<Integer>`) up front in `preorderTraversal` and pass it to the helper `traversal(root, ans)`.
- **Base case**: if `root == null`, return immediately since there is no node to process.
- **Visit root**: add `root.val` to `ans` before visiting any children.
- **Recurse left, then right**: call `traversal(root.left, ans)` followed by `traversal(root.right, ans)` to process the entire left subtree before the right subtree.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree), excluding the output list

```java
class Solution {
    public static void traversal(TreeNode root, List<Integer> ans) {
        if (root == null) {
            return;
        }
        ans.add(root.val);
        traversal(root.left, ans);
        traversal(root.right, ans);
    }
    public List<Integer> preorderTraversal(TreeNode root) {
        List<Integer> ans = new ArrayList<>();
        traversal(root, ans);
        return ans;
    }
}
```
