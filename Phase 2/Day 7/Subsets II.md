# Subsets II

Given an integer array `nums` that **may contain duplicates**, return all possible subsets (the power set). The solution set must not contain duplicate subsets, and you may return the subsets in any order. Both the empty subset `[]` and the full array itself are valid subsets. Unlike Subsets I, where all elements are unique and there are always `2^n` subsets, duplicate elements can produce identical subsets along different branches unless we prune duplicate choices at the same recursion level. For example, for `nums = [1, 2, 2]`, the output is `[[], [1], [1, 2], [1, 2, 2], [2], [2, 2]]`. This is LeetCode 90.

## Why Recursion Is Hard to Visualize (And the Smallest Unit)

When looking at recursion, trying to trace every function call in the entire call stack at once causes mental overload. Instead of holding the whole tree in your head, zoom in and visualize only the **smallest unit** of the problem.

At any single call `subsetFunc(nums, ans, index, subList)`, `subList` is already a valid subset, so we immediately add a copy of it to `ans`. Then, for the remaining elements from `index` to `nums.length - 1`, we make one simple decision per element `nums[i]`:
- If `i > index && nums[i] == nums[i - 1]`, **skip** it (we already explored this value at the current recursion level).
- Otherwise, **pick** `nums[i]` into `subList`, recurse starting from `i + 1`, and **backtrack** by removing `nums[i]` before trying the next `i`.

```mermaid
flowchart TD
    Unit["At index with subList\n1. Add copy of subList to ans"] --> Loop["For i from index to nums.length - 1"]
    Loop -->|"i > index and nums[i] == nums[i - 1]"| Skip["Skip nums[i] (duplicate at same level)"]
    Loop -->|"First time seeing this value at this level"| Pick["Add nums[i] -> recurse(i + 1) -> remove nums[i]"]
```

## Point of the Helper (`subsetFunc`) Function

LeetCode only gives you `public List<List<Integer>> subsetsWithDup(int[] nums)`, which does not track the current starting `index` in `nums`, the running `subList` being built, or the `ans` list collecting all subsets. We create `subsetFunc(nums, ans, index, subList)` to carry that state across recursive calls.

Before calling `subsetFunc`, we run `Arrays.sort(nums)`. Sorting groups identical numbers next to each other, which is what makes `nums[i] == nums[i - 1]` reliable. The condition `i > index` is the key detail:
- When `i == index`, we are picking the **first** occurrence of a value at a new depth (for example, picking the second `2` in `[1, 2, 2]` after already picking the first `2`), so it is **allowed** — this is how `[2, 2]` and `[1, 2, 2]` are formed.
- When `i > index` and `nums[i] == nums[i - 1]`, we are at the **same** recursion level trying to start a new branch with the same value we already processed earlier in the loop, so we `continue` to avoid duplicate subsets.

## Recursion Tree Visualization (`nums = [1, 2, 2]`)

After sorting, `nums = [1, 2, 2]`. Every node adds its current `subList` to `ans`, and pruned duplicate branches are skipped at the same level.

```mermaid
flowchart TD
    R["idx=0, subList=[]\nadd []"] -->|"i=0: pick 1"| A["idx=1, subList=[1]\nadd [1]"]
    R -->|"i=1: pick 2"| B["idx=2, subList=[2]\nadd [2]"]
    R -->|"i=2: nums[2]==nums[1], i>0"| X1["SKIP 2 (avoids duplicate [2])"]

    A -->|"i=1: pick 2"| A1["idx=2, subList=[1, 2]\nadd [1, 2]"]
    A -->|"i=2: nums[2]==nums[1], i>1"| X2["SKIP 2 (avoids duplicate [1, 2])"]

    A1 -->|"i=2: pick 2 (i==idx)"| A11["idx=3, subList=[1, 2, 2]\nadd [1, 2, 2]"]

    B -->|"i=2: pick 2 (i==idx)"| B1["idx=3, subList=[2, 2]\nadd [2, 2]"]
```

## Pseudocode

```text
function subsetsWithDup(nums):
    ans = empty list of lists
    sort(nums)
    subsetFunc(nums, ans, 0, empty list)
    return ans

function subsetFunc(nums, ans, index, subList):
    add a copy of subList to ans

    for i from index to length(nums) - 1:
        if i > index and nums[i] == nums[i - 1]:
            continue

        append nums[i] to subList
        subsetFunc(nums, ans, i + 1, subList)
        remove last element from subList
```

## Optimal Approach — Backtracking

- Sort `nums` with `Arrays.sort(nums)` so duplicate elements sit next to each other.
- Declare `ans` (`List<List<Integer>>`), then call `subsetFunc(nums, ans, 0, new ArrayList<>())`.
- At the start of `subsetFunc`, add a copy of `subList` (`new ArrayList<>(subList)`) to `ans` because every prefix reached along the path is a valid subset.
- Loop `i` from `index` to `nums.length - 1`:
  - If `i > index && nums[i] == nums[i - 1]`, `continue` to skip starting a duplicate branch at the same recursion level.
  - Add `nums[i]` to `subList`, recurse with `i + 1`, then remove the last element from `subList` (`subList.remove(subList.size() - 1)`) to backtrack before the next iteration.

Time Complexity: `O(2^n * n)` (sorting takes `O(n log n)`, and generating and copying up to `2^n` subsets takes `O(2^n * n)`)
Space Complexity: `O(n)` for the recursion stack and `subList`, excluding the output

```java
class Solution {
    public static void subsetFunc(int[] nums, List<List<Integer>> ans, int index, List<Integer> subList) {
        ans.add(new ArrayList<>(subList));
        for (int i = index; i < nums.length; i++) {
            if (i > index && nums[i] == nums[i - 1]) {
                continue;
            }
            subList.add(nums[i]);
            subsetFunc(nums, ans, i + 1, subList);
            subList.remove(subList.size() - 1);
        }
    }
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        Arrays.sort(nums);
        subsetFunc(nums, ans, 0, new ArrayList<>());
        return ans;
    }
}
```
