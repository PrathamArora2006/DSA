# Combination Sum

Given an array of **distinct** integers `candidates` and a target integer `target`, return a list of all **unique combinations** of `candidates` where the chosen numbers sum to `target`. You may return the combinations in any order. The **same** number may be chosen from `candidates` an **unlimited number of times**. Two combinations are unique if the frequency of at least one of the chosen numbers is different. For example, for `candidates = [2, 3, 6, 7]` and `target = 7`, the output is `[[2, 2, 3], [7]]`. This is LeetCode 39.

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

When looking at recursion, trying to trace every branch of the entire call stack at once causes mental overload. Instead of holding the whole tree in your head, zoom in and visualize only the **smallest unit** of the problem.

At any single step, you are looking at one candidate `candidates[index]`, the remaining `target` left to reach, and one `current` list built so far. You only ever have two choices for `candidates[index]`:
1. **Pick `candidates[index]`**: add it to `current`, subtract it from `target`, and **stay at `index`** (because the same number can be reused unlimited times).
2. **Skip `candidates[index]`**: undo the pick (if taken) and **move to `index + 1`** (never come back to `candidates[index]`, which prevents duplicate combinations in different orders like `[2, 3, 2]` vs `[2, 2, 3]`).

```mermaid
flowchart TD
    Unit["At index i, remaining target, current list"] --> Pick["Choice 1: Pick candidates[i]\ncurrent.add(candidates[i]) -> stay at index i with target - candidates[i]"]
    Unit --> Skip["Choice 2: Skip candidates[i]\n(remove candidates[i] to undo) -> move to index i + 1 with same target"]
```

## Point of the Helper (`solve`) Function

LeetCode only gives you `public List<List<Integer>> combinationSum(int[] candidates, int target)`, which does not track the current `index` in `candidates`, the `current` combination being built, or the `ans` list collecting valid combinations. We create `solve(candidates, target, index, current, ans)` to carry that state across recursive calls.

Notice why there is no `start` index or `for` loop: at each `index`, we simply decide **pick (stay at `index`)** vs. **skip (move to `index + 1`)**. Moving forward only on skip guarantees every combination is generated in non-decreasing index order, so `[2, 2, 3]` is found once and `[3, 2, 2]` is never generated.

## Recursion Tree Visualization (`candidates = [2, 3, 6, 7], target = 7`)

Left branches **pick** `candidates[idx]` (staying at `idx`), and right branches **skip** `candidates[idx]` (moving to `idx + 1`). Branches stop immediately when `target == 0` (valid combination) or `target < 0` / `idx == 4` (invalid).

```mermaid
flowchart TD
    R["idx=0 (2), tgt=7, curr=[]"] -->|"pick 2"| A["idx=0, tgt=5, [2]"]
    R -->|"skip 2"| B["idx=1 (3), tgt=7, []"]

    A -->|"pick 2"| A1["idx=0, tgt=3, [2, 2]"]
    A -->|"skip 2"| A2["idx=1 (3), tgt=5, [2]"]

    A1 -->|"pick 2"| A11["idx=0, tgt=1, [2, 2, 2]"]
    A1 -->|"skip 2"| A12["idx=1 (3), tgt=3, [2, 2]"]

    A11 -->|"pick 2"| X1["tgt=-1 (stop)"]
    A11 -->|"skip 2"| X2["idx=1..4, tgt=1 (stop)"]

    A12 -->|"pick 3"| F1["idx=1, tgt=0: ADD [2, 2, 3]"]
    A12 -->|"skip 3"| X3["idx=2..4, tgt=3 (stop)"]

    A2 -->|"pick 3"| A21["idx=1, tgt=2, [2, 3] (stop)"]
    A2 -->|"skip 3"| X4["idx=2..4, tgt=5 (stop)"]

    B -->|"pick 3 / skip 3"| B1["idx=2 (6), tgt=7, []"]
    B1 -->|"skip 6"| B2["idx=3 (7), tgt=7, []"]
    B2 -->|"pick 7"| F2["idx=3, tgt=0: ADD [7]"]
    B2 -->|"skip 7"| X5["idx=4 (stop)"]
```

## Pseudocode

```text
function combinationSum(candidates, target):
    ans = empty list of lists
    current = empty list
    solve(candidates, target, 0, current, ans)
    return ans

function solve(candidates, target, index, current, ans):
    if target == 0:
        add a copy of current to ans
        return
    if index == length(candidates) or target < 0:
        return

    // Choice 1: Pick candidates[index] (stay at index)
    append candidates[index] to current
    solve(candidates, target - candidates[index], index, current, ans)

    // Backtrack: Undo pick before skip branch
    remove last element from current

    // Choice 2: Skip candidates[index] (move to index + 1)
    solve(candidates, target, index + 1, current, ans)
```

## Optimal Approach — Backtracking

- Declare `ans` (`List<List<Integer>>`) and `current` (`List<Integer>`) up front in `combinationSum`, then call `solve(candidates, target, 0, current, ans)`.
- **Base cases**:
  - If `target == 0`, the current combination sums to the target — add a copy (`new ArrayList<>(current)`) to `ans` and `return`.
  - If `index == candidates.length || target < 0`, no valid combination can be formed from this path, so `return`.
- **Pick (stay at `index`)**: add `candidates[index]` to `current` and recurse with `target - candidates[index]` and the same `index`, allowing unlimited reuse of `candidates[index]`.
- **Backtrack**: remove the last element from `current` (`current.remove(current.size() - 1)`) so `current` returns to its exact state before the pick branch.
- **Skip (move to `index + 1`)**: recurse with the same `target` and `index + 1`.

Time Complexity: `O(2^(T/M) * k)` in the worst case, where `T` is `target`, `M` is the minimum value in `candidates`, and `k` is the average length of a valid combination copied into `ans`
Space Complexity: `O(T/M)` for the recursion stack and `current` list, excluding the output

```java
class Solution {
    public static void solve(int[] candidates, int target, int index, List<Integer> current, List<List<Integer>> ans) {
        if (target == 0) {
            ans.add(new ArrayList<>(current));
            return;
        }
        if (index == candidates.length || target < 0) {
            return;
        }
        // Pick candidates[index] (stay at index)
        current.add(candidates[index]);
        solve(candidates, target - candidates[index], index, current, ans);
        // Backtrack (undo pick)
        current.remove(current.size() - 1);
        // Skip candidates[index] (move to index + 1)
        solve(candidates, target, index + 1, current, ans);
    }
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> ans = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        solve(candidates, target, 0, current, ans);
        return ans;
    }
}
```
