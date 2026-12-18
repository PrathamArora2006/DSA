# Subsets

Given an integer array `nums` of unique elements, return all possible subsets (the power set). The solution set must not contain duplicate subsets, and you may return the subsets in any order. Both the empty subset `[]` and the full array itself are valid subsets. If `nums` has `n` elements, there are always `2^n` total subsets because each element independently has two choices: either it is included in a subset, or it is excluded. For example, for `nums = [1, 2, 3]`, the output is `[[], [1], [2], [3], [1, 2], [1, 3], [2, 3], [1, 2, 3]]`. This is LeetCode 78.

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

When looking at recursion, trying to trace every function call in the entire call stack at once causes mental overload because an array of size `n` produces `2^(n+1) - 1` nodes. Instead of holding the whole tree in your head, zoom in and visualize only the **smallest unit** of the problem.

At any single step, you are looking at one element `nums[index]` and one `current` list built so far. You only ever have two choices for that single element: include (pick) `nums[index]` in `current` and move to `index + 1`, or exclude (skip) `nums[index]` and move to `index + 1`. Every node in the recursion tree repeats only this 2-choice unit until `index == nums.length`.

```mermaid
flowchart TD
    Unit["At index i with current list"] --> Pick["Choice 1: Include nums[i]\ncurrent.add(nums[i]) -> go to index i + 1"]
    Unit --> Skip["Choice 2: Exclude nums[i]\n(remove nums[i] first to undo) -> go to index i + 1"]
```

## Point of the Helper (`solve`) Function

LeetCode only gives you `public List<List<Integer>> subsets(int[] nums)`, which does not track which `index` we are currently deciding on, the `current` subset being built along the path, or the `result` list collecting finished subsets. We create `solve(nums, index, current, result)` to carry that state across recursive calls.

There is no `start` index or `for` loop because we process the entire array one element at a time (`index = 0 -> 1 -> 2 -> ... -> n`). At each `index`, we simply decide include vs. exclude for `nums[index]` and move to `index + 1`.

## Recursion Tree Visualization (`nums = [1, 2, 3]`)

Every left branch includes `nums[index]`, and every right branch excludes `nums[index]`. The leaves at `index = 3` are the 8 final subsets added to `result`.

```mermaid
flowchart TD
    R["idx=0, curr=[]"] -->|"+1 (include)"| L1A["idx=1, curr=[1]"]
    R -->|"skip 1 (exclude)"| L1B["idx=1, curr=[]"]

    L1A -->|"+2"| L2A["idx=2, curr=[1, 2]"]
    L1A -->|"skip 2"| L2B["idx=2, curr=[1]"]

    L1B -->|"+2"| L2C["idx=2, curr=[2]"]
    L1B -->|"skip 2"| L2D["idx=2, curr=[]"]

    L2A -->|"+3"| F1["idx=3: [1, 2, 3]"]
    L2A -->|"skip 3"| F2["idx=3: [1, 2]"]

    L2B -->|"+3"| F3["idx=3: [1, 3]"]
    L2B -->|"skip 3"| F4["idx=3: [1]"]

    L2C -->|"+3"| F5["idx=3: [2, 3]"]
    L2C -->|"skip 3"| F6["idx=3: [2]"]

    L2D -->|"+3"| F7["idx=3: [3]"]
    L2D -->|"skip 3"| F8["idx=3: []"]
```

## Pseudocode

```text
function subsets(nums):
    result = empty list of lists
    current = empty list
    solve(nums, 0, current, result)
    return result

function solve(nums, index, current, result):
    if index == length(nums):
        add a copy of current to result
        return

    // Choice 1: Include nums[index]
    append nums[index] to current
    solve(nums, index + 1, current, result)

    // Backtrack: Undo include before exclude branch
    remove last element from current

    // Choice 2: Exclude nums[index]
    solve(nums, index + 1, current, result)
```

## Optimal Approach — Backtracking

- Declare `result` (`List<List<Integer>>`) and `current` (`List<Integer>`) up front in `subsets`, then call `solve(nums, 0, current, result)` starting at `index = 0`.
- **Base case**: when `index == nums.length`, every element has been decided. Add a copy of `current` (`new ArrayList<>(current)`) to `result` and `return`. Adding a copy matters because `current` is mutated and reused across the whole recursion.
- **Include**: add `nums[index]` to `current` and recurse with `index + 1` to explore all subsets that contain `nums[index]`.
- **Backtrack**: remove the last element from `current` (`current.remove(current.size() - 1)`) so `current` returns to its exact state before the include branch.
- **Exclude**: recurse with `index + 1` without `nums[index]` in `current` to explore all subsets that skip `nums[index]`.

Time Complexity: `O(2^n * n)`
Space Complexity: `O(n)` for the recursion stack and the `current` list, excluding the output

```java
class Solution {

    public static void subsetFunc(int[] nums, List<List<Integer>> ans, int index, List<Integer> subList){
        // adding the sublist into the ans list
        ans.add(new ArrayList<>(subList));
        for(int i = index; i < nums.length; i++) {
            // adding the current data into the sublist
            subList.add(nums[i]);
            // calling a recursive call for the complete array 
            subsetFunc(nums, ans, i + 1, subList);
            // backtracking to check the notpick posibility means removing the last data
            subList.remove(subList.size() - 1);
        }
    }

    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        subsetFunc(nums, ans, 0, new ArrayList<>());
        return ans;
    }
}
```
