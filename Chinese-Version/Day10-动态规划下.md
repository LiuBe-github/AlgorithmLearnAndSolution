# Day 10 · 动态规划（下）：子序列与二维 DP

> 📅 **今日主题**：动态规划（下）：子序列与二维 DP

> 今天攻克动态规划的进阶形态：LIS 掌握 O(n log n) 的贪心+二分解法，LCS 与编辑距离是二维 DP 的双串母版。吃透这 3 题，字符串类 DP 基本通杀。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 3 题

---

## 第8步 · 动态规划

🎯 **本步目标**：掌握「状态定义 → 状态转移方程 → 初始化」三件套；能识别最优子结构问题；从一维到二维、到背包。

📖 **先修要求**：第六步（递归）。

📚 **核心知识**：① 动态规划 = 把大问题分解为重叠子问题，用递推（查表）代替重复递归计算。② 三要素：状态定义（dp[i] 代表什么）、状态转移（dp[i] 如何由更小的状态推出）、初始化（边界值）。③ 关键性质：最优子结构、重叠子问题、无后效性。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 再学《最长递增子序列》（子序列 DP）——O(n²) 的经典转移；再进阶到「贪心 + 二分」的 O(n log n)，一题两解，理解 DP 与贪心的互补。
2. 再学《最长公共子序列》（第一个二维 DP）——dp\[i\]\[j] 表示两个前缀的 LCS，看最后一个字符是否相等。这是所有双串 DP 的母版。
3. 最后学《编辑距离》（二维 DP 集大成）——插入、删除、替换三种操作对应三个转移方向，状态从「字符相等」处继承。吃透它，字符串 DP 基本都能解。

---

## 📝 今日题目

### 29. 最长递增子序列（LeetCode 300）⭐ 中等

**考察知识点**：动态规划 / 贪心 + 二分查找

**题目描述**  
给你一个整数数组 `nums`，找到其中最长严格递增子序列的长度。

**💡 思路提示**：维护「长度为 i 的递增子序列的最小结尾」，它单调递增，可二分定位。

**解题思路**  
法一：DP，`dp[i] = max(dp[j] + 1)`（`nums[j] < nums[i]`），O(n²)。  
法二（推荐）：贪心 + 二分，维护 `tails` 数组（长度为 i 的递增子序列的最小结尾），用二分查找替换位置，O(n log n)。

**参考代码**

**Python 3**

```python
def lengthOfLIS(nums):
    import bisect
    tails = []
    for x in nums:
        idx = bisect.bisect_left(tails, x)
        if idx == len(tails):
            tails.append(x)
        else:
            tails[idx] = x
    return len(tails)
```

> 📖 **Python 3 代码解析**：`bisect.bisect_left(tails, x)`（bisect 模块）在有序列表上二分查找第一个 ≥ x 的位置，返回下标；`tails.append(x)` 扩展最长子序列。



**C++**

```cpp
#include <algorithm>

int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return tails.size();
}
```

> 📖 **C++ 代码解析**：`lower_bound(tails.begin(), tails.end(), x)`（algorithm 头）返回第一个 ≥ x 的迭代器；`it == tails.end()` 判断是否插到末尾；`*it = x` 替换。



**C**

```c
#include <stdlib.h>

int lengthOfLIS(int* nums, int numsSize) {
    int* tails = (int*)malloc(numsSize * sizeof(int));
    int len = 0;
    for (int i = 0; i < numsSize; i++) {
        int l = 0, r = len;                 // 二分找第一个 >= nums[i] 的位置
        while (l < r) {
            int mid = (l + r) / 2;
            if (tails[mid] < nums[i]) l = mid + 1;
            else r = mid;
        }
        tails[l] = nums[i];
        if (l == len) len++;
    }
    free(tails);
    return len;
}
```

> 📖 **C 代码解析**：手写二分（C 标准库无 lower_bound）：`l < r` 循环找第一个 ≥ `nums[i]` 的位置；`malloc/free` 管理 tails 数组。



**复杂度**：时间 O(n log n)，空间 O(n)。

---
### 30. 最长公共子序列（LeetCode 1143）⭐ 中等

**考察知识点**：动态规划（二维）

**题目描述**  
给定两个字符串 `text1` 和 `text2`，返回这两个字符串的最长公共子序列的长度。如果不存在公共子序列，返回 0。

**💡 思路提示**：dp\[i\]\[j] 只看最后一个字符：相等则 +1，不等则取上方/左方较大值。

**解题思路**  
二维 DP：`dp[i][j]` 表示 `text1[:i]` 与 `text2[:j]` 的 LCS。若 `text1[i-1] == text2[j-1]` 则 `dp[i][j] = dp[i-1][j-1] + 1`，否则取 `max(dp[i-1][j], dp[i][j-1])`。

**参考代码**

**Python 3**

```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]
```

> 📖 **Python 3 代码解析**：二维列表推导 `[[0] * (n + 1) for _ in range(m + 1)]` 生成 m+1 行、每行 n+1 个 0 的 DP 表；`max(a, b)` 取转移较大值。



**C++**

```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i - 1] == text2[j - 1])
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }
    return dp[m][n];
}
```

> 📖 **C++ 代码解析**：`vector<vector<int>> dp(m+1, vector<int>(n+1, 0))` 构造二维 DP 表；`text1[i-1]` 字符串按下标取字符；`max` 更新。



**C**（滚动一维数组优化空间）

```c
#include <stdlib.h>
#include <string.h>

int longestCommonSubsequence(char* text1, char* text2) {
    int m = strlen(text1), n = strlen(text2);
    int* dp = (int*)calloc(n + 1, sizeof(int));
    for (int i = 1; i <= m; i++) {
        int prev = 0;                        // dp[i-1][j-1]
        for (int j = 1; j <= n; j++) {
            int tmp = dp[j];                 // dp[i-1][j]
            if (text1[i - 1] == text2[j - 1])
                dp[j] = prev + 1;
            else
                dp[j] = dp[j] > dp[j - 1] ? dp[j] : dp[j - 1];
            prev = tmp;
        }
    }
    return dp[n];
}
```

> 📖 **C 代码解析**：C 版用一维滚动数组优化空间：`calloc(n+1, sizeof(int))` 清零；`prev` 变量暂存 `dp[i-1][j-1]`（左上角值），避免被覆盖；`strlen` 求长度。



**复杂度**：时间 O(mn)，空间 O(mn)（C 版滚动至 O(n)）。

---
### 32. 编辑距离（LeetCode 72）⭐⭐ 中等

**考察知识点**：动态规划（二维）

**题目描述**  
给你两个单词 `word1` 和 `word2`，请返回将 word1 转换成 word2 所使用的最少操作数。你可以对一个单词进行：插入一个字符、删除一个字符、替换一个字符。

**💡 思路提示**：dp\[i\]\[j] 由三种操作转移：插入、删除、替换（或字符相等直接继承）。

**解题思路**  
二维 DP：`dp[i][j]` 表示 `word1[:i]` → `word2[:j]` 的最小编辑距离。三种操作对应三个转移：插入 `dp[i][j-1]+1`、删除 `dp[i-1][j]+1`、替换/相等 `dp[i-1][j-1]+(不等?1:0)`。

**参考代码**

**Python 3**

```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]
```

> 📖 **Python 3 代码解析**：二维列表构建 DP 表；`min(a, b, c)` 支持多参数取最小；三组转移分别对应插入 `dp[i][j-1]`、删除 `dp[i-1][j]`、替换 `dp[i-1][j-1]`。



**C++**

```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1])
                dp[i][j] = dp[i - 1][j - 1];
            else
                dp[i][j] = min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]}) + 1;
        }
    }
    return dp[m][n];
}
```

> 📖 **C++ 代码解析**：`min({a, b, c})` 用初始化列表（initializer_list）对三个数取最小，需 C++11；`vector<vector<int>>` 二维表；`word1[i-1] == word2[j-1]` 判断字符相等。



**C**

```c
#include <stdlib.h>
#include <string.h>

int minDistance(char* word1, char* word2) {
    int m = strlen(word1), n = strlen(word2);
    int** dp = (int**)malloc((m + 1) * sizeof(int*));
    for (int i = 0; i <= m; i++) {
        dp[i] = (int*)malloc((n + 1) * sizeof(int));
        dp[i][0] = i;
    }
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                int t = dp[i - 1][j] < dp[i][j - 1] ? dp[i - 1][j] : dp[i][j - 1];
                if (dp[i - 1][j - 1] < t) t = dp[i - 1][j - 1];
                dp[i][j] = t + 1;
            }
        }
    }
    int ans = dp[m][n];
    for (int i = 0; i <= m; i++) free(dp[i]);
    free(dp);
    return ans;
}
```

> 📖 **C 代码解析**：`strlen`（string.h）求两串长度；`malloc` 逐行分配二维 DP 表、`free` 逐行释放；手写 min 逻辑（嵌套三元）。



**复杂度**：时间 O(mn)，空间 O(mn)。

---
## ✅ 今日自测清单

- [ ] 能独立写出 LIS 的 O(n²) 与 O(n log n) 两种解法
- [ ] 写出 LCS 的转移方程并解释边界 dp[0][j]=0
- [ ] 能说清编辑距离三种操作对应的三个转移方向

## 🔮 明日预告

明天换换口味学贪心：每步取局部最优，学会判断题目是否适合贪心。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
