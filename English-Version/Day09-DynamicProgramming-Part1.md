# Day 09 · Dynamic Programming (Part 1): 1D DP & Knapsack

> 📅 **Today's Topic**：Dynamic Programming (Part 1): 1D DP & Knapsack

> The core of DP is "state definition → state transition → initialization". Today learn three basic one-dimensional models: Climbing Stairs (Fibonacci-style), House Robber (take/skip decisions), Coin Change (complete knapsack + no-solution detection). Complete the first 3 problems today; the last 3 continue tomorrow.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 1 / Medium 2

---

## Step 8 · Dynamic Programming

🎯 **Goal**：Master the three-step routine "state definition → state transition → initialization"; recognize optimal-substructure problems; go from 1D to 2D DP and knapsack.

📖 **Prerequisites**：Step 6 (recursion).

📚 **Core Knowledge**：① Dynamic programming = decompose the problem into overlapping subproblems and use recurrence (table lookup) instead of repeated recursive calls. ② Three elements: state definition (what dp[i] means), state transition (how dp[i] is derived from smaller states), initialization (boundary values). ③ Key properties: optimal substructure, overlapping subproblems, and no aftereffect.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Climbing Stairs (DP intro) — the last step is either 1 or 2 stairs: dp[i] = dp[i-1] + dp[i-2]. Turning brute-force recursion into table-based recurrence is your first taste of state transitions.
2. Then House Robber (decision-based DP) — at each house you either skip (inherit the previous best) or rob (must skip the previous house). Learn to express decisions with max.
3. Then Coin Change (complete knapsack) — dp[i] = min(dp[i-coin]) + 1; initializing to "infinity" and returning -1 when impossible is the standard knapsack pattern.

---

## 📝 Today's Problems

### 28. Climbing Stairs（LeetCode 70）⭐ Easy

**Knowledge Points**：Dynamic programming (1D rolling)

**Problem Description**  
You are climbing a staircase that takes n steps to reach the top. Each time you can climb 1 or 2 steps. In how many distinct ways can you climb to the top?

**💡 Hint**：The last step is either 1 or 2 stairs: dp[i] = dp[i-1] + dp[i-2].

**Approach**  
Classic Fibonacci: `dp[i] = dp[i-1] + dp[i-2]`. Two rolling variables save space.

**Reference Code**

**Python 3**
```python
def climbStairs(n):
    if n <= 2:
        return n
    a, b = 1, 2                    # dp[1], dp[2]
    for _ in range(3, n + 1):
        a, b = b, a + b
    return b

```

> 📖 **Python 3 Code Notes**：No libraries; rolling variables `a, b` hold dp[i-2] and dp[i-1]; `for _ in range(...)` uses an underscore to ignore the loop variable; `a, b = b, a + b` updates both in one assignment.

**C++**
```cpp
int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        int t = a + b;
        a = b;
        b = t;
    }
    return b;
}

```

> 📖 **C++ Code Notes**：No libraries; `int a, b` roll forward; a standard `for` loop; a temporary `t` handles the swap.

**C**
```c
int climbStairs(int n) {
    if (n <= 2) return n;
    int a = 1, b = 2;
    for (int i = 3; i <= n; i++) {
        int t = a + b;
        a = b;
        b = t;
    }
    return b;
}

```

> 📖 **C Code Notes**：Same logic as C++; `n <= 2` returns early for the boundary; time O(n), space O(1).

**Complexity**：Time O(n), space O(1).

### 31. House Robber（LeetCode 198）⭐ Medium

**Knowledge Points**：Dynamic programming (take/skip decision)

**Problem Description**  
You are a professional robber planning to rob houses along a street. Adjacent houses are connected by an alarm system, so you cannot rob two adjacent houses on the same night. Return the maximum amount you can rob without alerting the police.

**💡 Hint**：At each house you either skip (inherit the previous best) or rob (must skip the previous house).

**Approach**  
`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`: skip the current vs rob it. Rolling variables save space.

**Reference Code**

**Python 3**
```python
def rob(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1

```

> 📖 **Python 3 Code Notes**：Rolling variables `prev2, prev1` represent dp[i-2] and dp[i-1]; `max(prev1, prev2 + x)` expresses the skip/rob decision; multiple assignment updates them together.

**C++**
```cpp
int rob(vector<int>& nums) {
    int prev2 = 0, prev1 = 0;
    for (int x : nums) {
        int t = prev1;
        prev1 = max(prev1, prev2 + x);
        prev2 = t;
    }
    return prev1;
}

```

> 📖 **C++ Code Notes**：`max(prev1, prev2 + x)` is the decision transition; a temporary `t = prev1` saves the old value before updating; no library.

**C**
```c
int rob(int* nums, int numsSize) {
    int prev2 = 0, prev1 = 0;
    for (int i = 0; i < numsSize; i++) {
        int t = prev1;
        int take = prev2 + nums[i];
        prev1 = take > prev1 ? take : prev1;
        prev2 = t;
    }
    return prev1;
}

```

> 📖 **C Code Notes**：Same as C++; `take > prev1 ? take : prev1` implements max with a ternary; two rolling variables, space O(1).

**Complexity**：Time O(n), space O(1).

### 33. Coin Change（LeetCode 322）⭐ Medium

**Knowledge Points**：Dynamic programming (complete knapsack)

**Problem Description**  
Given an integer array `coins` and an amount `amount`, return the **fewest number of coins** that make up that amount; return `-1` if the amount cannot be made.

**💡 Hint**：dp[i] = min(dp[i - coin]) + 1; it is a complete knapsack, so iterate the amount forward.

**Approach**  
Complete knapsack: `dp[i]` is the min coin count for amount i, initialized to `inf` with `dp[0] = 0`. For each amount, try every coin: `dp[i] = min(dp[i], dp[i - coin] + 1)`.

**Reference Code**

**Python 3**
```python
def coinChange(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for i in range(1, amount + 1):
        for c in coins:
            if i >= c:
                dp[i] = min(dp[i], dp[i - c] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1

```

> 📖 **Python 3 Code Notes**：`[float('inf')] * (amount + 1)` builds an all-infinity list marking "unreachable"; `min(dp[i], dp[i - c] + 1)` is the transition; `!= float('inf')` checks solvability.

**C++**
```cpp
int coinChange(vector<int>& coins, int amount) {
    vector<int> dp(amount + 1, amount + 1);
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int c : coins)
            if (i >= c)
                dp[i] = min(dp[i], dp[i - c] + 1);
    return dp[amount] > amount ? -1 : dp[amount];
}

```

> 📖 **C++ Code Notes**：`vector<int> dp(amount + 1, amount + 1)` uses "amount+1" as an impossible large marker (easier to compare than inf); `for (int c : coins)` is a range-based loop over coins.

**C**
```c
#include <stdlib.h>

int coinChange(int* coins, int coinsSize, int amount) {
    int* dp = (int*)malloc((amount + 1) * sizeof(int));
    for (int i = 0; i <= amount; i++) dp[i] = amount + 1;
    dp[0] = 0;
    for (int i = 1; i <= amount; i++)
        for (int k = 0; k < coinsSize; k++)
            if (i >= coins[k] && dp[i - coins[k]] + 1 < dp[i])
                dp[i] = dp[i - coins[k]] + 1;
    int ans = dp[amount] > amount ? -1 : dp[amount];
    free(dp);
    return ans;
}

```

> 📖 **C Code Notes**：`malloc` allocates dp and initializes each entry to `amount + 1` (unreachable marker); `dp[i - coins[k]] + 1 < dp[i]` hand-writes min; `free` releases.

**Complexity**：Time O(amount × n), space O(amount).


## ✅ Today's Checklist

- [ ] Can write and explain the Climbing Stairs recurrence dp[i] = dp[i-1] + dp[i-2]
- [ ] Write House Robber independently (with rolling variables)
- [ ] Understand Coin Change's initialization (amount+1 means unreachable) and why the knapsack inner loop goes forward

## 🔮 Preview for Tomorrow

Tomorrow completes Step 8: Longest Increasing Subsequence (greedy + binary search), Longest Common Subsequence and Edit Distance (2D DP).

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
