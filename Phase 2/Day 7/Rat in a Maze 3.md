# Rat in a Maze 3

Given a user-defined `4x4` matrix `maze` of `0`s and `1`s where `0` represents an open cell and `1` represents a wall, find and return the **best (shortest) possible path** from `(0, 0)` to `(n - 1, m - 1)`. If no path exists, print `"No path found"`. The rat moves **Right** (`col + 1`) and **Down** (`row + 1`).

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

To find the **best** path, we cannot stop at the first exit we find — we explore valid branches and compare each completed path against `best[0]`. (Note: when only Right and Down moves are allowed on an `n x m` grid, every valid path has the exact same step count `n + m - 2`, while tracking `best[0]` with pruning also generalizes directly if other moves or costs are added.)

Zoom in on the **smallest unit** at `(row, col)`:
1. If `row >= n || col >= m || maze[row][col] == 1`, return.
2. **Prune**: if `best[0] != null && path.length() >= best[0].length()`, return early.
3. If `row == n - 1 && col == m - 1`, update `best[0] = path.toString()` and return.
4. Otherwise, try **Right** (`'R'`) and **Down** (`'D'`), backtracking `path` after each call.

```mermaid
flowchart TD
    Unit["At (row, col) with path"] --> Check{"Blocked, out of bounds,\nor path >= best?"}
    Check -->|"Yes"| Ret["return"]
    Check -->|"No"| Exit{"row == n-1 and col == m-1?"}
    Exit -->|"Yes"| Save["best[0] = path.toString()\nreturn"]
    Exit -->|"No"| Explore["Try 'R' (col + 1) -> backtrack\nTry 'D' (row + 1) -> backtrack"]
```

## Point of the Helper (`ratInMaze`) Function

`ratInMaze(maze, n, m, row, col, path, best)` carries the grid dimensions, current coordinates, running `path`, and a 1-element array `String[] best` so every recursive call can read and update the shortest path found across the entire tree.

## Recursion Flow Visualization

For `maze`:
```text
0 0 0 0
0 1 0 0
0 1 1 0
0 0 0 0
```

```mermaid
flowchart TD
    S["(0,0) ''"] -->|"R... -> (3,3)"| P1["best = 'RRRDDD' (len 6)"]
    S -->|"D -> D -> D -> R -> R -> R"| P2["len 6 (pruned / not shorter)"]
```

## Pseudocode

```text
function ratInMaze(maze, n, m, row, col, path, best):
    if row >= n or col >= m or maze[row][col] == 1:
        return
    if best[0] != null and length(path) >= length(best[0]):
        return
    if row == n - 1 and col == m - 1:
        best[0] = path as string
        return

    append 'R' to path
    ratInMaze(maze, n, m, row, col + 1, path, best)
    remove last char from path

    append 'D' to path
    ratInMaze(maze, n, m, row + 1, col, path, best)
    remove last char from path
```

## Optimal Approach — Backtracking

- Declare `StringBuilder path = new StringBuilder();` and `String[] best = {null};` in `main` before calling `ratInMaze`.
- Return early if blocked, out of bounds, or `best[0] != null && path.length() >= best[0].length()`.
- When `row == n - 1 && col == m - 1`, save `best[0] = path.toString()` and return.
- Explore **Right** (`col + 1`) then **Down** (`row + 1`), deleting the appended character after each recursive call.

Time Complexity: `O(2^(n + m))` in the worst case
Space Complexity: `O(n + m)` for `path` and the recursion stack

```java
public class Main {
    public static void ratInMaze(int[][] maze, int n, int m, int row, int col, StringBuilder path, String[] best) {
        // blocked cells
        if (row >= n || col >= m || maze[row][col] == 1) {
            return;
        }
        // prune if already at least as long as best
        if (best[0] != null && path.length() >= best[0].length()) {
            return;
        }
        // base condition
        if (row == n - 1 && col == m - 1) {
            best[0] = path.toString();
            return;
        }
        // moving right
        path.append('R');
        ratInMaze(maze, n, m, row, col + 1, path, best);
        path.deleteCharAt(path.length() - 1);
        // moving down
        path.append('D');
        ratInMaze(maze, n, m, row + 1, col, path, best);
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
        String[] best = {null};
        ratInMaze(maze, maze.length, maze[0].length, 0, 0, path, best);
        System.out.println(best[0] != null ? best[0] : "No path found");
    }
}
```
