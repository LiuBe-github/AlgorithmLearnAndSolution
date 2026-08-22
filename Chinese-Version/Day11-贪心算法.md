# Day 11 · 贪心算法

> 📅 **今日主题**：贪心算法

> 贪心的核心是「局部最优能否推出全局最优」。今天三个经典模型：分发饼干（排序+双指针匹配）、跳跃游戏（维护最远可达）、加油站（总油量 + 断点重选）。注意贪心不总是正确，无法证明时优先考虑 DP。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 1 题、中等 2 题

---

## 第9步 · 贪心算法

🎯 **本步目标**：理解「局部最优 → 全局最优」；学会判断题目是否适合贪心，并掌握常见贪心套路。

📖 **先修要求**：第二步（排序：贪心常与排序搭配）。

📚 **核心知识**：① 贪心 = 每一步都做当前看起来最优的选择，期望最终得到全局最优。② 关键：必须能证明（或凭经验确信）局部最优能推出全局最优；无法证明时优先考虑动态规划。③ 常见套路：排序后按顺序处理、维护「当前最优状态」实时更新。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《分发饼干》（排序 + 贪心入门）——先满足胃口最小的孩子，用「刚好能满足」的最小饼干。两个数组排序后双指针匹配，最朴素的贪心。
2. 再学《跳跃游戏》（维护最远可达）——一遍扫描，实时更新「能到达的最远位置」，走不到就失败。理解贪心的「实时最优」思维。
3. 然后学《加油站》（贪心结论）——总油量不足必然无解；一旦某点累计油量为负，起点只能从它之后重新选。一个漂亮的贪心结论，也是面试高频。

---

## 📝 今日题目

### 35. 分发饼干（LeetCode 455）⭐ 简单

**考察知识点**：贪心 + 排序

**题目描述**  
假设你是一位很棒的家长，想要给你的孩子们一些小饼干。每个孩子最多只能给一块饼干。对每个孩子 i，都有一个胃口值 g[i]；每块饼干 j，都有一个尺寸 s[j]。目标满足尽可能多的孩子。

**💡 思路提示**：先喂饱胃口最小的孩子，用「刚好能满足」的最小饼干。

**解题思路**  
贪心：两个数组都排序，用双指针从最小胃口与最小饼干开始匹配；饼干能满足当前孩子就计数，否则换更大的饼干。

**参考代码**

**Python 3**

```python
def findContentChildren(g, s):
    g.sort()
    s.sort()
    i = j = 0
    while i < len(g) and j < len(s):
        if s[j] >= g[i]:
            i += 1
        j += 1
    return i
```

> 📖 **Python 3 代码解析**：`g.sort()` / `s.sort()` 对两个数组原地排序；双指针 `i`（孩子）、`j`（饼干）；`s[j] >= g[i]` 判断满足。



**C++**

```cpp
int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end());
    sort(s.begin(), s.end());
    int i = 0, j = 0;
    while (i < (int)g.size() && j < (int)s.size()) {
        if (s[j] >= g[i]) i++;
        j++;
    }
    return i;
}
```

> 📖 **C++ 代码解析**：`sort(g.begin(), g.end())` 排序；双指针匹配；`(int)` 强制类型转换比较 size_t。



**C**

```c
#include <stdlib.h>

int cmp(const void* a, const void* b) { return *(int*)a - *(int*)b; }

int findContentChildren(int* g, int gSize, int* s, int sSize) {
    qsort(g, gSize, sizeof(int), cmp);
    qsort(s, sSize, sizeof(int), cmp);
    int i = 0, j = 0;
    while (i < gSize && j < sSize) {
        if (s[j] >= g[i]) i++;
        j++;
    }
    return i;
}
```

> 📖 **C 代码解析**：`qsort` 对两个数组分别排序；`cmp` 比较函数返回差值；双指针 `while (i < gSize && j < sSize)`。



**复杂度**：时间 O(n log n + m log m)，空间 O(1)。

---
### 34. 跳跃游戏（LeetCode 55）⭐ 中等

**考察知识点**：贪心算法（最远可达）

**题目描述**  
给定一个非负整数数组 `nums`，你最初位于数组的第一个下标。数组中的每个元素代表你在该位置可以跳跃的最大长度。判断你是否能够到达最后一个下标。

**💡 思路提示**：记录当前能到达的最远位置；某步走不到说明不可达。

**解题思路**  
贪心：维护能到达的最远位置 `max_reach`，遍历时若当前位置超过 `max_reach` 则不可达；否则更新 `max_reach = max(max_reach, i + nums[i])`。

**参考代码**

**Python 3**

```python
def canJump(nums):
    max_reach = 0
    for i, jump in enumerate(nums):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + jump)
    return True
```

> 📖 **Python 3 代码解析**：`enumerate(nums)` 同时取下标与跳跃值；`max(max_reach, i + jump)` 实时更新最远可达；`i > max_reach` 判断不可达。



**C++**

```cpp
bool canJump(vector<int>& nums) {
    int maxReach = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        if (i > maxReach) return false;
        maxReach = max(maxReach, i + nums[i]);
    }
    return true;
}
```

> 📖 **C++ 代码解析**：`maxReach = max(maxReach, i + nums[i])`；`(int)nums.size()` 强制转换避免无符号比较告警；无库。



**C**

```c
#include <stdbool.h>

bool canJump(int* nums, int numsSize) {
    int maxReach = 0;
    for (int i = 0; i < numsSize; i++) {
        if (i > maxReach) return false;
        if (i + nums[i] > maxReach) maxReach = i + nums[i];
    }
    return true;
}
```

> 📖 **C 代码解析**：`#include <stdbool.h>` 提供 bool；`if (i + nums[i] > maxReach)` 手写 max 更新；一遍扫描。



**复杂度**：时间 O(n)，空间 O(1)。

---
### 36. 加油站（LeetCode 134）⭐ 中等

**考察知识点**：贪心算法（环路可行性）

**题目描述**  
在一条环路上有 n 个加油站，其中第 i 个加油站有汽油 gas[i]，从第 i 个加油站开往第 i+1 个加油站需要消耗汽油 cost[i]。你有一辆油箱容量无限的汽车，从某个加油站出发，如果能够绕环路行驶一周，则返回出发时加油站的编号，否则返回 -1。

**💡 思路提示**：总油量不足必然无解；一旦某处剩余油量为负，起点只能从它后面重新选。

**解题思路**  
关键结论：若从起点到某个位置的总油量小于 0，说明起点不可行，且这段区间内任何点都不能作为起点，直接把起点设为 `i + 1` 并重置剩余油量。若全程总油量 ≥ 0 则必有解。

**参考代码**

**Python 3**

```python
def canCompleteCircuit(gas, cost):
    total = cur = 0
    start = 0
    for i in range(len(gas)):
        cur += gas[i] - cost[i]
        total += gas[i] - cost[i]
        if cur < 0:
            start = i + 1
            cur = 0
    return start if total >= 0 else -1
```

> 📖 **Python 3 代码解析**：`enumerate` 或 range 循环；`cur` 累计当前剩余油量，`total` 累计全程；`cur < 0` 时重置起点；`total >= 0` 判断整体可行性。



**C++**

```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, cur = 0, start = 0;
    for (int i = 0; i < (int)gas.size(); i++) {
        cur += gas[i] - cost[i];
        total += gas[i] - cost[i];
        if (cur < 0) { start = i + 1; cur = 0; }
    }
    return total >= 0 ? start : -1;
}
```

> 📖 **C++ 代码解析**：`total`/`cur` 两个累加变量；`start = i + 1` 更新候选起点；三元 `total >= 0 ? start : -1` 返回。



**C**

```c
int canCompleteCircuit(int* gas, int gasSize, int* cost, int costSize) {
    int total = 0, cur = 0, start = 0;
    for (int i = 0; i < gasSize; i++) {
        cur += gas[i] - cost[i];
        total += gas[i] - cost[i];
        if (cur < 0) { start = i + 1; cur = 0; }
    }
    return total >= 0 ? start : -1;
}
```

> 📖 **C 代码解析**：同 C++ 逻辑；参数 `gasSize`/`costSize` 由调用方传入；`-1` 表示无解。



**复杂度**：时间 O(n)，空间 O(1)。

---
## ✅ 今日自测清单

- [ ] 能判断一道题是否适合贪心（并说明为什么零钱兑换的直觉贪心可能错）
- [ ] 独立写出《跳跃游戏》与《分发饼干》
- [ ] 理解加油站「某点油量变负则起点只能在其后」的结论

## 🔮 明日预告

明天学习二分查找：抠清边界条件，再挑战旋转数组与中位数两个进阶变形。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
