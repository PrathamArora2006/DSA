# Same Tree

Given the roots of two binary trees `p` and `q`, return `true` if they are structurally identical and all corresponding nodes have the same values, or `false` otherwise. This is LeetCode 100.

## Optimal Approach — Recursive DFS

- **Both null**: if `p == null && q == null`, both subtrees are empty at this position, so return `true`.
- **One null**: if `p == null || q == null`, only one tree has a node here, so their structures differ; return `false`.
- **Value mismatch**: if `p.val != q.val`, the current nodes do not match; return `false`.
- **Recurse on children**: both left subtrees (`isSameTree(p.left, q.left)`) and right subtrees (`isSameTree(p.right, q.right)`) must match, combined with `&&`.

Time Complexity: `O(min(n, m))` where `n` and `m` are the numbers of nodes in `p` and `q`
Space Complexity: `O(min(h1, h2))` for the recursion call stack, where `h1` and `h2` are the heights of `p` and `q`

```java
class Solution {
    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        if (p.val != q.val) return false;
        return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
    }
}
```
