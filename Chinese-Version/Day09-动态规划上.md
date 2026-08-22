# Day 09 · 动态规划（上）：一维 DP 与背包

> 📅 **今日主题**：动态规划（上）：一维 DP 与背包

> 动态规划的核心是「状态定义 → 状态转移 → 初始化」。今天先学三个最基础的一维模型：爬楼梯（斐波那契式）、打家劫舍（选/不选决策）、零钱兑换（完全背包 + 无解判断）。完成本步前 3 题，后 3 题明天继续。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 1 题、中等 2 题

---

## 第8步 · 动态规划

🎯 **本步目标**：掌握「状态定义 → 状态转移方程 → 初始化」三件套；能识别最优子结构问题；从一维到二维、到背包。

📖 **先修要求**：第六步（递归）。

📚 **核心知识**：① 动态规划 = 把大问题分解为重叠子问题，用递推（查表）代替重复递归计算。② 三要素：状态定义（dp[i] 代表什么）、状态转移（dp[i] 如何由更小的状态推出）、初始化（边界值）。③ 关键性质：最优子结构、重叠子问题、无后效性。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《爬楼梯》（DP 入门）——最后一步要么爬 1 阶要么爬 2 阶：dp[i] = dp[i-1] + dp[i-2]。把暴力递归改成查表递推，第一次感受「状态转移」。
2. 再学《打家劫舍》（决策型 DP）——当前位置只有「偷/不偷」两种决策：不偷继承上一个，偷则要跳过前一个。学会用 max 表达决策。
3. 然后学《零钱兑换》（完全背包）——dp[i] = min(dp[i-coin]) + 1；初始化成「无穷大」、无解返回 -1，是背包类问题的标准写法。

---

## 📝 今日题目

### 28. 爬楼梯（LeetCode 70）⭐ 简单

**考察知识点**：动态规划（一维滚动）

**题目描述**  
假设你正在爬楼梯，需要 n 阶你才能到达楼顶。每次你可以爬 1 或 2 个台阶，你有多少种不同的方法可以爬到楼顶？

**💡 思路提示**：最后一步要么爬 1 阶要么爬 2 阶：dp[i] = dp[i-1] + dp[i-2]。

**解题思路**  
经典斐波那契：`dp[i] = dp[i-1] + dp[i-2]`（最后一步爬 1 阶或 2 阶）。用两个变量滚动即可省空间。

**参考代码**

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

> 📖 **Python 3 代码解析**：无库，滚动变量 `a, b` 保存 dp[i-2]、dp[i-1]；`for _ in range(...)` 用下划线忽略循环变量；多变量赋值 `a, b = b, a + b`。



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

> 📖 **C++ 代码解析**：无库，`int a, b` 滚动更新；`for (int i = 3; i <= n; i++)` 标准循环；临时变量 `t` 完成交换。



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

> 📖 **C 代码解析**：同 C++ 逻辑；`n <= 2` 提前返回处理边界；时间复杂度 O(n)、空间 O(1)。



**复杂度**：时间 O(n)，空间 O(1)。

---
### 31. 打家劫舍（LeetCode 198）⭐ 中等

**考察知识点**：动态规划（选/不选决策）

**题目描述**  
你是一个专业的小偷，计划偷窃沿街的房屋。每间房内都藏有一定的现金，相邻的房屋装有相互连通的防盗系统，如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警。求在不触发警报的前提下能偷到的最高金额。

**💡 思路提示**：当前位置只有偷/不偷两种决策：偷它就不能偷前一个。

**解题思路**  
`dp[i] = max(dp[i-1], dp[i-2] + nums[i])`：不偷当前 vs 偷当前。滚动变量优化空间。

**参考代码**

**Python 3**

```python
def rob(nums):
    prev2, prev1 = 0, 0
    for x in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + x)
    return prev1
```

> 📖 **Python 3 代码解析**：滚动变量 `prev2, prev1` 分别表示 dp[i-2]、dp[i-1]；`max(prev1, prev2 + x)` 表达「不偷 / 偷」两种决策；多变量赋值同步更新。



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

> 📖 **C++ 代码解析**：`max(prev1, prev2 + x)` 决策转移；临时变量 `t = prev1` 保存旧值再更新；无库。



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

> 📖 **C 代码解析**：同 C++；`take > prev1 ? take : prev1` 三元实现 max；两个变量滚动，空间 O(1)。



**复杂度**：时间 O(n)，空间 O(1)。

---
### 33. 零钱兑换（LeetCode 322）⭐ 中等

**考察知识点**：动态规划（完全背包）

**题目描述**  
给你一个整数数组 `coins`，表示不同面额的硬币；以及一个整数 `amount`，表示总金额。计算并返回可以凑成总金额所需的**最少的硬币个数**。如果没有任何一种硬币组合能组成总金额，返回 `-1`。

**💡 思路提示**：dp[i] = min(dp[i - coin]) + 1；完全背包问题，金额从小到大遍历。

**解题思路**  
完全背包：`dp[i]` 表示凑出金额 i 的最少硬币数，初始化为 `inf`，`dp[0] = 0`。对每个金额遍历所有硬币：`dp[i] = min(dp[i], dp[i - coin] + 1)`。

**参考代码**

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

> 📖 **Python 3 代码解析**：`[float('inf')] * (amount + 1)` 构造全为正无穷的列表作「不可达」初始化；`min(dp[i], dp[i - c] + 1)` 状态转移；`!= float('inf')` 判断是否有解。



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

> 📖 **C++ 代码解析**：`vector<int> dp(amount + 1, amount + 1)`：用「amount+1」作为不可能的大数标记（比 inf 更易比较）；`for (int c : coins)` 范围 for 遍历硬币。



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

> 📖 **C 代码解析**：`malloc` 分配 dp 数组并循环初始化为 `amount + 1`（标记不可达）；`dp[i - coins[k]] + 1 < dp[i]` 手写 min；`free` 释放。



**复杂度**：时间 O(amount × n)，空间 O(amount)。

---
## ✅ 今日自测清单

- [ ] 能写出并解释爬楼梯的转移方程 dp[i] = dp[i-1] + dp[i-2]
- [ ] 独立写出《打家劫舍》（滚动变量优化空间）
- [ ] 理解零钱兑换的初始化（amount+1 表示不可达）与完全背包内层正序

## 🔮 明日预告

明天完成第 8 步剩余：最长递增子序列（贪心+二分）、最长公共子序列与编辑距离（二维 DP）。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
