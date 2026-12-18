# Rat in a Maze 1

Given a user-defined `4x4` matrix `maze` of `0`s and `1`s where `0` represents an open cell the rat can move onto and `1` represents a wall, determine whether the rat can reach the exit at `(n - 1, m - 1)` starting from `(0, 0)`. Return `true` if at least one valid path exists, and `false` otherwise. In this version, the rat can only move **Right** (`col + 1`) or **Down** (`row + 1`), cannot step outside the grid, and cannot step on walls (`1`).

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

Trying to trace every possible maze path in your head at once is overwhelming. Instead, zoom in and visualize only the **smallest unit** of the problem at a single cell `(row, col)`:
1. **Blocked / Out of Bounds**: if `row >= n || col >= m || maze[row][col] == 1`, return `false`.
2. **Base Condition**: if `row == n - 1 && col == m - 1`, we reached the exit — return `true`.
3. **Choice**: try moving **Right** `(row, col + 1)` OR **Down** `(row + 1, col)`. If either returns `true`, return `true`.

Because the rat only moves Right and Down, it can never loop back to an earlier cell, so no `visited` matrix is needed.

```mermaid
flowchart TD
    Unit["At (row, col)"] --> Check{"row >= n or col >= m\nor maze[row][col] == 1?"}
    Check -->|"Yes"| RetF["return false"]
    Check -->|"No"| Exit{"row == n-1 and col == m-1?"}
    Exit -->|"Yes"| RetT["return true"]
    Exit -->|"No"| Move["Try Right (row, col + 1)\nOR Down (row + 1, col)"]
```

## Point of the Helper (`ratInMaze`) Function

`main` only defines the `maze` grid. We pass `maze`, `n` (`maze.length`), `m` (`maze[0].length`), `row` (`0`), and `col` (`0`) into `ratInMaze(maze, n, m, row, col)` so each recursive call knows the grid dimensions and the rat's current coordinates.

## Recursion Flow Visualization

For a `4x4` maze where `(3, 3)` is a wall (`1`):
```text
0 0 0 0
0 1 0 0
0 1 1 0
0 0 0 1
```

```mermaid
flowchart TD
    S["(0,0)"] -->|"R"| C01["(0,1)"]
    S -->|"D"| C10["(1,0)"]
    C01 -->|"R"| C02["(0,2)"]
    C01 -->|"D"| X1["(1,1) wall -> false"]
    C02 -->|"R"| C03["(0,3)"]
    C03 -->|"D"| C13["(1,3)"]
    C13 -->|"D"| C23["(2,3)"]
    C23 -->|"D"| X2["(3,3) wall -> false"]
    C10 -->|"D"| C20["(2,0)"]
    C20 -->|"D"| C30["(3,0)"]
    C30 -->|"R"| C31["(3,1)"]
    C31 -->|"R"| C32["(3,2)"]
    C32 -->|"R"| X3["(3,3) wall -> false"]
```

## Pseudocode

```text
function ratInMaze(maze, n, m, row, col):
    if row >= n or col >= m or maze[row][col] == 1:
        return false
    if row == n - 1 and col == m - 1:
        return true
    return ratInMaze(maze, n, m, row, col + 1) or
           ratInMaze(maze, n, m, row + 1, col)
```

## Optimal Approach — Recursion

- Check blocked / out-of-bounds cells first: `row >= n || col >= m || maze[row][col] == 1` returns `false`.
- Check the exit base condition: `row == n - 1 && col == m - 1` returns `true`.
- Recurse **Right** `(row, col + 1)` and **Down** `(row + 1, col)` with `||` so it short-circuits and returns `true` as soon as any valid path reaches the exit.

Time Complexity: `O(2^(n + m))` in the worst case
Space Complexity: `O(n + m)` for the recursion call stack

```java
public class Main {
    public static boolean ratInMaze(int[][] maze, int n, int m, int row, int col) {
        // blocked cells
        if (row >= n || col >= m || maze[row][col] == 1) {
            return false;
        }
        // base condition
        if (row == n - 1 && col == m - 1) {
            return true;
        }
        // moving right / down
        return ratInMaze(maze, n, m, row, col + 1) || ratInMaze(maze, n, m, row + 1, col);
    }
    public static void main(String[] args) {
        int[][] maze = {
            {0, 0, 0, 0},
            {0, 1, 0, 0},
            {0, 1, 1, 0},
            {0, 0, 0, 1}
        };
        System.out.println(ratInMaze(maze, maze.length, maze[0].length, 0, 0));
    }
}
```
