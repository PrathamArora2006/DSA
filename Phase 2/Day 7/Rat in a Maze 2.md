# Rat in a Maze 2

Given a user-defined `4x4` matrix `maze` of `0`s and `1`s where `0` represents an open cell and `1` represents a wall, find and return **a valid path** (as a string of `'R'` and `'D'` moves) from `(0, 0)` to `(n - 1, m - 1)`. If no path exists, print `"No path found"`. The rat can only move **Right** (`col + 1`) or **Down** (`row + 1`).

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

In Rat in a Maze 1, we only returned `true` or `false`. Here, we also want the actual sequence of moves. Focus on the **smallest unit** at `(row, col)`:
1. If `row >= n || col >= m || maze[row][col] == 1`, return `false`.
2. If `row == n - 1 && col == m - 1`, we reached the exit — return `true` while keeping the `path` built so far.
3. Try moving **Right** (`path.append('R')`) or **Down** (`path.append('D')`). If either returns `true`, immediately return `true`. Otherwise, delete the last character from `path` (backtrack) and return `false`.

```mermaid
flowchart TD
    Unit["At (row, col) with path"] --> Check{"Blocked or out of bounds?"}
    Check -->|"Yes"| RetF["return false"]
    Check -->|"No"| Exit{"row == n-1 and col == m-1?"}
    Exit -->|"Yes"| RetT["return true (path complete)"]
    Exit -->|"No"| TryR["Append 'R' -> recurse(row, col + 1)"]
    TryR -->|"true"| RetT
    TryR -->|"false"| TryD["Delete 'R', append 'D' -> recurse(row + 1, col)"]
    TryD -->|"true"| RetT
    TryD -->|"fxalse"| Back["Delete 'D' -> return false"]
```

## Point of the Helper (`ratInMaze`) Function

`ratInMaze(maze, n, m, row, col, path)` carries the grid bounds `(n, m)`, current cell `(row, col)`, and a `StringBuilder path` down the recursion. Returning `boolean` lets us stop as soon as the first valid path reaches `(n - 1, m - 1)`.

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
    S["(0,0) ''"] -->|"R"| C01["(0,1) 'R'"]
    C01 -->|"R"| C02["(0,2) 'RR'"]
    C02 -->|"R"| C03["(0,3) 'RRR'"]
    C03 -->|"D"| C13["(1,3) 'RRRD'"]
    C13 -->|"D"| C23["(2,3) 'RRRDD'"]
    C23 -->|"D"| C33["(3,3) EXIT -> 'RRRDDD'"]
```

## Pseudocode

```text
function ratInMaze(maze, n, m, row, col, path):
    if row >= n or col >= m or maze[row][col] == 1:
        return false
    if row == n - 1 and col == m - 1:
        return true

    append 'R' to path
    if ratInMaze(maze, n, m, row, col + 1, path):
        return true
    remove last char from path

    append 'D' to path
    if ratInMaze(maze, n, m, row + 1, col, path):
        return true
    remove last char from path

    return false
```

## Optimal Approach — Backtracking

- Declare `StringBuilder path = new StringBuilder();` in `main` before calling `ratInMaze`.
- Check blocked / out-of-bounds cells (`row >= n || col >= m || maze[row][col] == 1`) and exit base condition (`row == n - 1 && col == m - 1`).
- Try **Right** (`'R'`, `col + 1`); if it fails, delete `'R'` from `path`.
- Try **Down** (`'D'`, `row + 1`); if it fails, delete `'D'` from `path` and return `false`.

Time Complexity: `O(2^(n + m))` in the worst case
Space Complexity: `O(n + m)` for `path` and the recursion stack

```java
public class Main {
    public static boolean ratInMaze(int[][] maze, int n, int m, int row, int col, StringBuilder path) {
        // blocked cells
        if (row >= n || col >= m || maze[row][col] == 1) {
            return false;
        }
        // base condition
        if (row == n - 1 && col == m - 1) {
            return true;
        }
        // moving right
        path.append('R');
        if (ratInMaze(maze, n, m, row, col + 1, path)) {
            return true;
        }
        path.deleteCharAt(path.length() - 1);
        // moving down
        path.append('D');
        if (ratInMaze(maze, n, m, row + 1, col, path)) {
            return true;
        }
        path.deleteCharAt(path.length() - 1);
        return false;
    }
    public static void main(String[] args) {
        int[][] maze = {
            {0, 0, 0, 0},
            {0, 1, 0, 0},
            {0, 1, 1, 0},
            {0, 0, 0, 0}
        };
        StringBuilder path = new StringBuilder();
        if (ratInMaze(maze, maze.length, maze[0].length, 0, 0, path)) {
            System.out.println(path.toString());
        } else {
            System.out.println("No path found");
        }
    }
}
```
