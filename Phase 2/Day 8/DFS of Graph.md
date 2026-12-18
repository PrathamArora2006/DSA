# DFS of Graph

Given a connected undirected graph represented by an adjacency list `adj`, where `adj.get(i)` contains the list of vertices connected to vertex `i`, return a list containing the Depth First Search (DFS) traversal of the graph starting from vertex `0` and visiting neighbors in the order they appear in `adj`.

## Optimal Approach — Recursive DFS with Visited Array

- Initialize a `visited` boolean array of size `n = adj.size()` and an `ans` list (`ArrayList<Integer>`) up front in `dfs`, then start `traversal(0, adj, visited, ans)`.
- **Mark and record**: upon entering `node`, set `visited[node] = true` and add `node` to `ans`.
- **Explore neighbors**: iterate through each neighbor `it` in `adj.get(node)`. If `!visited[it]`, recursively call `traversal(it, adj, visited, ans)`.
- Marking `visited[node] = true` before recursing prevents revisiting nodes and avoids infinite loops on cycles.

Time Complexity: `O(V + E)` where `V` is the number of vertices and `E` is the number of edges
Space Complexity: `O(V)` for the `visited` array and the recursion call stack, excluding the output list

```java
class Solution {
    public static void traversal(int node, ArrayList<ArrayList<Integer>> adj,
                                 boolean[] visited, ArrayList<Integer> ans) {
        visited[node] = true;
        ans.add(node);
        for (int it : adj.get(node)) {
            if (!visited[it]) {
                traversal(it, adj, visited, ans);
            }
        }
    }
    public ArrayList<Integer> dfs(ArrayList<ArrayList<Integer>> adj) {
        int n = adj.size();
        boolean[] visited = new boolean[n];
        ArrayList<Integer> ans = new ArrayList<>();
        traversal(0, adj, visited, ans);
        return ans;
    }
}
```
