# Rat in a Maze 4

Given a user-defined `4x4` matrix `maze` of `0`s and `1`s where `0` represents an open cell and `1` represents a wall, find and return **all possible paths** from `(0, 0)` to `(n - 1, m - 1)`. Each path is represented as a string of `'R'` and `'D'` moves. The rat can only move **Right** (`col + 1`) or **Down** (`row + 1`).

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

When collecting **all** paths, we never stop early — every branch that reaches `(n - 1, m - 1)` adds its `path.toString()` snapshot to `allPaths`, and then we backtrack so every other branch can also be explored.

Zoom in on the **smallest unit** at `(row, col)`:
1. If `row >= n || col >= m || maze[row][col] == 1`, return.
2. If `row == n - 1 && col == m - 1`, add `path.toString()` to `allPaths` and return.
3. Try **Right** (`'R'`, `col + 1`), backtrack, then try **Down** (`'D'`, `row + 1`), backtrack.

```mermaid
flowchart TD
    Unit["At (row, col) with path"] --> Check{"Blocked or out of bounds?"}
    Check -->|"Yes"| Ret["return"]
    Check -->|"No"| Exit{"row == n-1 and col == m-1?"}
    Exit -->|"Yes"| Save["allPaths.add(path.toString())\nreturn"]
    Exit -->|"No"| Explore["Append 'R' -> recurse(col+1) -> delete 'R'\nAppend 'D' -> recurse(row+1) -> delete 'D'"]
```

## Point of the Helper (`ratInMaze`) Function

`ratInMaze(maze, n, m, row, col, path, allPaths)` carries the grid dimensions, current coordinates `(row, col)`, the mutable `StringBuilder path`, and `List<String> allPaths` across every branch so all valid routes are collected in one traversal.

## Recursion Tree Visualization

For `maze`:
```text
0 0 0 0
0 1 0 0
0 1 1 0
0 0 0 0
```

```mermaid
flowchart TD
    S["(0,0) ''"] -->|"R -> R -> R -> D -> D -> D"| P1["(3,3) ADD 'RRRDDD'"]
    S -->|"R -> R -> D -> R -> D -> D"| P2["(3,3) ADD 'RRDRDD'"]
    S -->|"D -> D -> D -> R -> R -> R"| P3["(3,3) ADD 'DDDRRR'"]
```

## Pseudocode

```text
function ratInMaze(maze, n, m, row, col, path, allPaths):
    if row >= n or col >= m or maze[row][col] == 1:
        return
    if row == n - 1 and col == m - 1:
        add path as string to allPaths
        return

    append 'R' to path
    ratInMaze(maze, n, m, row, col + 1, path, allPaths)
    remove last char from path

    append 'D' to path
    ratInMaze(maze, n, m, row + 1, col, path, allPaths)
    remove last char from path
```

## Optimal Approach — Backtracking

- Declare `StringBuilder path = new StringBuilder();` and `List<String> allPaths = new ArrayList<>();` in `main` before calling `ratInMaze`.
- Return if `row >= n || col >= m || maze[row][col] == 1`.
- When `row == n - 1 && col == m - 1`, add `path.toString()` to `allPaths` and return.
- Explore **Right** (`col + 1`) and **Down** (`row + 1`), deleting the appended character from `path` after each recursive call.

Time Complexity: `O(2^(n + m))` in the worst case
Space Complexity: `O(n + m)` for `path` and the recursion stack, excluding `allPaths`

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void ratInMaze(int[][] maze, int n, int m, int row, int col, StringBuilder path, List<String> allPaths) {
        // blocked cells
        if (row >= n || col >= m || maze[row][col] == 1) {
            return;
        }
        // base condition
        if (row == n - 1 && col == m - 1) {
            allPaths.add(path.toString());
            return;
        }
        // moving right
        path.append('R');
        ratInMaze(maze, n, m, row, col + 1, path, allPaths);
        path.deleteCharAt(path.length() - 1);
        // moving down
        path.append('D');
        ratInMaze(maze, n, m, row + 1, col, path, allPaths);
        path.deleteCharAt(path.length() - 1);
    }
    public static void main(String[] args) {
        int[][] maze = {
            {0, 0, 0, 0},
            {0, 1, 0, 0},
            {0, 1, 1, 0},
            {0, 0, 0, 0}
        };
        StringBuilder path = new StringBuilder();
        List<String> allPaths = new ArrayList<>();
        ratInMaze(maze, maze.length, maze[0].length, 0, 0, path, allPaths);
        System.out.println(allPaths);
    }
}
```
