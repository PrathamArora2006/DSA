# Coin Change

Given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money, return the **fewest number of coins** that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return `-1`. You may assume that you have an **infinite number of each kind of coin**. For example, for `coins = [1, 2, 5]` and `amount = 11`, the answer is `3` (`5 + 5 + 1`). This is LeetCode 322.

## Approach 1 — Greedy (Wrong Approach)

- **Idea**: Sort `coins` in ascending order, start from the largest coin (`coins.length - 1`), greedily take as many of that coin as possible (`while (remaining - coins[index] >= 0)`), and then recurse to `index - 1` for whatever `remaining` is left.
- **Why this approach is wrong**: Greedy assumes that always taking the largest possible coin leads to the fewest total coins, and that once you use `count` copies of `coins[index]`, you never need to undo any of them. Both assumptions fail for arbitrary coin systems:
  1. **Suboptimal count**: For `coins = [1, 3, 4]` and `amount = 6`, greedy picks `4` once (leaving `2`), then `1` twice -> `4 + 1 + 1` = **3 coins**. The true optimal answer is `3 + 3` = **2 coins**.
  2. **False `-1` (misses valid solutions)**: For `coins = [3, 4]` and `amount = 6`, greedy picks `4` (leaving `2`), moves to `3` (cannot fit `3` into `2`), and returns **`-1`**. The true optimal answer is `3 + 3` = **2 coins**.

```mermaid
flowchart TD
    G0["Greedy: coins=[3, 4], amount=6"] -->|"Pick largest coin 4"| G1["remaining = 2, index = 0 (coin 3)"]
    G1 -->|"3 > 2, cannot use 3"| G2["index = -1 -> returns -1 (WRONG)"]

    O0["Optimal: coins=[3, 4], amount=6"] -->|"Skip 4, pick 3"| O1["remaining = 3"]
    O1 -->|"Pick 3 again"| O2["remaining = 0 -> returns 2 coins (CORRECT)"]
```

Time Complexity: `O(n log n + amount)`
Space Complexity: `O(n)` for the recursion stack

```java
class Solution {
    public static int coinage(int[] coins, int remaining, int index) {
        if (remaining == 0) {
            return 0;
        }
        if (index < 0 || remaining < 0) {
            return -1;
        }
        int count = 0;
        while (remaining - coins[index] >= 0) {
            remaining -= coins[index];
            count++;
        }
        if (remaining == 0) {
            return count;
        }
        int next = coinage(coins, remaining, index - 1);
        return (next == -1) ? -1 : count + next;
    }
    public int coinChange(int[] coins, int amount) {
        Arrays.sort(coins);
        return coinage(coins, amount, coins.length - 1);
    }
}
```

## Approach 2 — Recursion (Correct Logic, Gets TLE)

### Why Recursion Is Hard to Visualize (And the Smallest Unit)

Instead of trying to trace every possible coin combination in your head, focus on the **smallest unit** of the problem at any single `amount`:
- If `amount == 0`, we need `0` coins (base case).
- If `amount < 0`, this path overshot the target, so return `Integer.MAX_VALUE` (invalid sentinel).
- Otherwise, try **every coin** `coins[i]` as our next choice, recursively ask for `minCoins(coins, amount - coins[i])`, and if that subproblem is valid (`!= Integer.MAX_VALUE`), update `minimum = Math.min(subResult + 1, minimum)`.

```mermaid
flowchart TD
    U["At amount"] -->|"Try coins[0]"| C0["1 + minCoins(amount - coins[0])"]
    U -->|"Try coins[1]"| C1["1 + minCoins(amount - coins[1])"]
    U -->|"Try coins[k-1]"| Ck["1 + minCoins(amount - coins[k-1])"]
    C0 --> M["Take minimum valid result"]
    C1 --> M
    Ck --> M
```

### Recursion Tree Visualization (`coins = [1, 2], amount = 4`)

Notice how the exact same subproblems (`amt=2`, `amt=1`, `amt=0`) appear repeatedly across different branches:

```mermaid
flowchart TD
    R["amt=4"] -->|"-1"| A["amt=3"]
    R -->|"-2"| B["amt=2 (REPEATED)"]

    A -->|"-1"| A1["amt=2 (REPEATED)"]
    A -->|"-2"| A2["amt=1 (REPEATED)"]

    A1 -->|"-1"| A11["amt=1 (REPEATED)"]
    A1 -->|"-2"| A12["amt=0 -> 0"]

    A2 -->|"-1"| A21["amt=0 -> 0"]
    A2 -->|"-2"| A22["amt=-1 -> INF"]

    A11 -->|"-1"| A111["amt=0 -> 0"]
    A11 -->|"-2"| A112["amt=-1 -> INF"]

    B -->|"-1"| B1["amt=1 (REPEATED)"]
    B -->|"-2"| B2["amt=0 -> 0"]

    B1 -->|"-1"| B11["amt=0 -> 0"]
    B1 -->|"-2"| B12["amt=-1 -> INF"]
```

### Why This Correct Code Gets TLE (Time Limit Exceeded)

- **Overlapping Subproblems**: `minCoins` only depends on `amount`, not on *how* we reached `amount`. In the tree above for `amount = 4`, `minCoins(2)` is computed twice and `minCoins(1)` is computed three times.
- **Exponential Blowup**: At each `amount`, we branch `k` times (`k = coins.length`), and the tree depth can be up to `amount` (when taking `1` repeatedly). That produces up to `O(k^amount)` recursive calls.
- On LeetCode, `amount` can be up to `10^4` and `coins.length` up to `12`, so `12^10000` calls immediately hits **Time Limit Exceeded (TLE)**. Caching results per `amount` (Memoization / Bottom-Up DP) collapses those repeated calls down to `O(amount * k)`.

### Pseudocode

```text
function coinChange(coins, amount):
    ans = minCoins(coins, amount)
    return -1 if ans == INF else ans

function minCoins(coins, amount):
    if amount == 0:
        return 0
    if amount < 0:
        return INF

    minimum = INF
    for each coin in coins:
        res = minCoins(coins, amount - coin)
        if res != INF:
            minimum = min(res + 1, minimum)
    return minimum
```

Time Complexity: `O(k^amount)` where `k = coins.length` (exponential, causes TLE)
Space Complexity: `O(amount)` for the maximum recursion call stack depth

```java
class Solution {
    public static int minCoins(int[] coins, int amount) {
        // base condition
        if (amount == 0) return 0;
        if (amount < 0) return Integer.MAX_VALUE;
        // choice diagram
        int minimum = Integer.MAX_VALUE;
        for (int i = 0; i < coins.length; i++) {
            int NumberOfRecursiveCall = minCoins(coins, amount - coins[i]);
            if (NumberOfRecursiveCall != Integer.MAX_VALUE) {
                minimum = Math.min(NumberOfRecursiveCall + 1, minimum);
            }
        }
        return minimum;
    }
    public int coinChange(int[] coins, int amount) {
        int NumberOfRecursiveCall = minCoins(coins, amount);
        return (NumberOfRecursiveCall == Integer.MAX_VALUE) ? -1 : NumberOfRecursiveCall;
    }
}
```
