# Binary Tree Inorder Traversal

Given the `root` of a binary tree, return the inorder traversal of its nodes' values. In inorder traversal, nodes are visited in the order: left subtree, root, then right subtree. This is LeetCode 94.

## Optimal Approach — Recursive DFS

- Declare `ans` (`List<Integer>`) up front in `inorderTraversal` and pass it to the helper `traversal(root, ans)`.
- **Base case**: if `root == null`, return immediately since there is no node to process.
- **Recurse left**: call `traversal(root.left, ans)` to process the entire left subtree first.
- **Visit root**: add `root.val` to `ans` after the left subtree finishes.
- **Recurse right**: call `traversal(root.right, ans)` to process the right subtree last.

Time Complexity: `O(n)` where `n` is the number of nodes in the binary tree
Space Complexity: `O(h)` for the recursion call stack, where `h` is the height of the tree (`O(n)` in the worst case for a skewed tree, `O(log n)` for a balanced tree), excluding the output list

```java
class Solution {
    public static void traversal(TreeNode root, List<Integer> ans) {
        if (root == null) {
            return;
        }
        traversal(root.left, ans);
        ans.add(root.val);
        traversal(root.right, ans);
    }
    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> ans = new ArrayList<>();
        traversal(root, ans);
        return ans;
    }
}
```
