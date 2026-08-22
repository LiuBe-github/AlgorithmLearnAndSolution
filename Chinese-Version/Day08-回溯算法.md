# Day 08 · 回溯：排列、组合与剪枝

> 📅 **今日主题**：回溯：排列、组合与剪枝

> 回溯 = 递归穷举 + 状态恢复（撤销选择）。今天从最简单的子集开始，理解「组合用 start、排列用 used」的根本区别，再用组合总和学会排序剪枝，最后用 N 皇后体会约束搜索的威力。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 3 题、困难 1 题

---

## 第7步 · 回溯（递归进阶）

🎯 **本步目标**：掌握「选择 → 递归 → 撤销选择」模板；理解排列与组合的区别；学会剪枝。

📖 **先修要求**：第六步（递归）。

📚 **核心知识**：① 回溯 = 递归穷举 + 状态恢复：做选择 → 递归 → 撤销选择，回到上一层继续尝试其他可能。② 排列强调顺序（用 used 数组标记已用），组合/子集不强调顺序（用 start 参数避免回头）。③ 剪枝：在递归前排除明显不可能的分支，大幅减少搜索量。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《子集》（回溯最简单形态）——每个元素「选或不选」，start 参数保证不回头、不重复。把它吃透，后面的回溯题全是它的变体。
2. 再学《全排列》（引入 used 数组）——排列要求每层都能选任意未用的数，所以每层从 0 开始、用 used 跳过已选。与子集对照，理解「顺序是否重要」这一根本区别。
3. 然后学《组合总和》（组合 + 剪枝）——允许重复选同一个数：递归下标不 +1；先排序，一旦当前数大于剩余目标立即剪枝。
4. 最后学《N 皇后》（回溯 + 剪枝集大成）——逐行放置，用「列、行-列、行+列」三个集合判断冲突，冲突直接剪枝。搜索问题的最经典压轴。

---

## 📝 今日题目

### 25. 子集（LeetCode 78）⭐ 中等

**考察知识点**：回溯（子集）

**题目描述**  
给你一个整数数组 `nums`，数组中的元素**互不相同**。返回该数组所有可能的子集（幂集），解集不能包含重复的子集。

**💡 思路提示**：每个元素选或不选；用 start 参数避免回头，保证不重复。

**解题思路**  
回溯：每个元素有「选/不选」两种选择。用 start 索引避免回头，保证子集按顺序生成不重复。

**参考代码**

**Python 3**

```python
def subsets(nums):
    res = []
    path = []

    def backtrack(start):
        res.append(path[:])            # 每个节点都是子集
        for i in range(start, len(nums)):
            path.append(nums[i])
            backtrack(i + 1)           # 不回头
            path.pop()

    backtrack(0)
    return res
```

> 📖 **Python 3 代码解析**：`path[:]` 拷贝子集；`backtrack(i + 1)` 递归时下标 +1 避免回头；`res.append(path[:])` 每个节点都记为一个子集。



**C++**

```cpp
#include <functional>

vector<vector<int>> subsets(vector<int>& nums) {
    vector<vector<int>> res;
    vector<int> path;
    function<void(int)> bt = [&](int start) {
        res.push_back(path);
        for (int i = start; i < (int)nums.size(); i++) {
            path.push_back(nums[i]);
            bt(i + 1);
            path.pop_back();
        }
    };
    bt(0);
    return res;
}
```

> 📖 **C++ 代码解析**：`std::function<void(int)>` 递归 lambda；`bt(i + 1)` 传递下一开始位置；`res.push_back(path)` 记录当前路径。



**C**

```c
#include <stdlib.h>
#include <string.h>

int** subsetRes;
int* subsetCols;
int resSize;
int* path;
int pathSize;

void dfs(int* nums, int n, int start) {
    subsetRes[resSize] = (int*)malloc(pathSize * sizeof(int));
    memcpy(subsetRes[resSize], path, pathSize * sizeof(int));
    subsetCols[resSize] = pathSize;
    resSize++;
    for (int i = start; i < n; i++) {
        path[pathSize++] = nums[i];
        dfs(nums, n, i + 1);
        pathSize--;
    }
}

int** subsets(int* nums, int numsSize, int* returnSize, int** returnColumnSizes) {
    int total = 1 << numsSize;
    subsetRes = (int**)malloc(total * sizeof(int*));
    subsetCols = (int*)malloc(total * sizeof(int));
    path = (int*)malloc(numsSize * sizeof(int));
    resSize = 0;
    pathSize = 0;
    dfs(nums, numsSize, 0);
    *returnSize = resSize;
    *returnColumnSizes = subsetCols;
    return subsetRes;
}
```

> 📖 **C 代码解析**：`1 << numsSize` 位运算计算 2^n（结果总数上限）；`memcpy` 拷贝当前路径；全局 `pathSize` 记录子集长度。



**复杂度**：时间 O(n × 2ⁿ)，空间 O(n)。

---
### 24. 全排列（LeetCode 46）⭐ 中等

**考察知识点**：回溯（排列）

**题目描述**  
给定一个不含重复数字的数组 `nums`，返回其所有可能的全排列。

**💡 思路提示**：排列重顺序：每层从所有「未使用」的数里选，用 used 数组标记。

**解题思路**  
回溯：维护 `path` 与 `used` 标记。每层尝试所有未使用的数字，递归到底后回溯撤销选择。排列强调顺序，每层都要从头选。

**参考代码**

**Python 3**

```python
def permute(nums):
    res = []
    path = []
    used = [False] * len(nums)

    def backtrack():
        if len(path) == len(nums):
            res.append(path[:])
            return
        for i in range(len(nums)):
            if used[i]:
                continue
            used[i] = True
            path.append(nums[i])
            backtrack()
            path.pop()
            used[i] = False

    backtrack()
    return res
```

> 📖 **Python 3 代码解析**：`path[:]` 是列表切片拷贝（复制新列表），防止后续回溯修改影响已存结果；`used` 布尔列表标记已用数字；`len(path) == len(nums)` 判断终止。



**C++**

```cpp
#include <functional>

vector<vector<int>> permute(vector<int>& nums) {
    vector<vector<int>> res;
    vector<int> path;
    vector<bool> used(nums.size(), false);
    function<void()> bt = [&]() {
        if (path.size() == nums.size()) { res.push_back(path); return; }
        for (int i = 0; i < (int)nums.size(); i++) {
            if (used[i]) continue;
            used[i] = true;
            path.push_back(nums[i]);
            bt();
            path.pop_back();
            used[i] = false;
        }
    };
    bt();
    return res;
}
```

> 📖 **C++ 代码解析**：`std::function<void()>`（functional 头）存储 lambda 匿名函数以便递归调用自身；`vector<bool> used` 标记数组；`res.push_back(path)` 拷贝路径。



**C**

```c
#include <stdlib.h>
#include <string.h>

int** permuteRes;
int* permuteCols;
int resSize;
int* path;
int pathSize;

void dfs(int* nums, int n, int* used) {
    if (pathSize == n) {
        permuteRes[resSize] = (int*)malloc(n * sizeof(int));
        memcpy(permuteRes[resSize], path, n * sizeof(int));
        permuteCols[resSize] = n;
        resSize++;
        return;
    }
    for (int i = 0; i < n; i++) {
        if (used[i]) continue;
        used[i] = 1;
        path[pathSize++] = nums[i];
        dfs(nums, n, used);
        pathSize--;
        used[i] = 0;
    }
}

int** permute(int* nums, int numsSize, int* returnSize, int** returnColumnSizes) {
    permuteRes = (int**)malloc(100000 * sizeof(int*));
    permuteCols = (int*)malloc(100000 * sizeof(int));
    path = (int*)malloc(numsSize * sizeof(int));
    int used[10] = {0};
    resSize = 0;
    pathSize = 0;
    dfs(nums, numsSize, used);
    *returnSize = resSize;
    *returnColumnSizes = permuteCols;
    return permuteRes;
}
```

> 📖 **C 代码解析**：用全局数组/变量保存递归状态（`path`、`resSize`）；`memcpy`（string.h）按字节拷贝路径到结果；`int used[10]` 数组标记。



**复杂度**：时间 O(n × n!)，空间 O(n)。

---
### 26. 组合总和（LeetCode 39）⭐ 中等

**考察知识点**：回溯 + 剪枝（组合）

**题目描述**  
给你一个无重复元素的整数数组 `candidates` 和一个目标整数 `target`，找出 candidates 中可以使数字和为目标数 target 的**所有不同组合**（同一数字可无限重复选取）。

**💡 思路提示**：允许重复选同一个数 → 递归时下标不 +1；先排序便于剪枝。

**解题思路**  
回溯 + 剪枝：排序后每层从当前下标开始（允许重复取自身），当 `target < 0` 时剪枝，等于 0 时记录结果。

**参考代码**

**Python 3**

```python
def combinationSum(candidates, target):
    candidates.sort()
    res = []
    path = []

    def backtrack(start, rest):
        if rest == 0:
            res.append(path[:])
            return
        for i in range(start, len(candidates)):
            if candidates[i] > rest:      # 剪枝
                break
            path.append(candidates[i])
            backtrack(i, rest - candidates[i])   # i 不 +1，允许重复取
            path.pop()

    backtrack(0, target)
    return res
```

> 📖 **Python 3 代码解析**：`candidates.sort()` 排序（配合剪枝）；`backtrack(i, rest - candidates[i])` 下标不 +1 实现「同一数字可重复选取」；`rest == 0` 终止。



**C++**

```cpp
#include <functional>
#include <algorithm>

vector<vector<int>> combinationSum(vector<int>& candidates, int target) {
    sort(candidates.begin(), candidates.end());
    vector<vector<int>> res;
    vector<int> path;
    function<void(int, int)> bt = [&](int start, int rest) {
        if (rest == 0) { res.push_back(path); return; }
        for (int i = start; i < (int)candidates.size(); i++) {
            if (candidates[i] > rest) break;
            path.push_back(candidates[i]);
            bt(i, rest - candidates[i]);
            path.pop_back();
        }
    };
    bt(0, target);
    return res;
}
```

> 📖 **C++ 代码解析**：`sort` 排序后 `candidates[i] > rest` 直接 break 剪枝；`function<void(int,int)>` 携带双参数递归；`rest - candidates[i]` 剩余目标。



**C**

```c
#include <stdlib.h>
#include <string.h>

int** combRes;
int* combCols;
int resSize;
int* path;
int pathSize;

void dfs(int* c, int n, int start, int rest) {
    if (rest == 0) {
        combRes[resSize] = (int*)malloc(pathSize * sizeof(int));
        memcpy(combRes[resSize], path, pathSize * sizeof(int));
        combCols[resSize] = pathSize;
        resSize++;
        return;
    }
    for (int i = start; i < n; i++) {
        if (c[i] > rest) break;
        path[pathSize++] = c[i];
        dfs(c, n, i, rest - c[i]);
        pathSize--;
    }
}

int cmp(const void* a, const void* b) { return *(int*)a - *(int*)b; }

int** combinationSum(int* candidates, int candidatesSize, int target,
                     int* returnSize, int** returnColumnSizes) {
    qsort(candidates, candidatesSize, sizeof(int), cmp);
    combRes = (int**)malloc(100000 * sizeof(int*));
    combCols = (int*)malloc(100000 * sizeof(int));
    path = (int*)malloc(target * sizeof(int));
    resSize = 0;
    pathSize = 0;
    dfs(candidates, candidatesSize, 0, target);
    *returnSize = resSize;
    *returnColumnSizes = combCols;
    return combRes;
}
```

> 📖 **C 代码解析**：`qsort` 排序；`memcpy` 拷贝组合到结果；递归参数 `start` 与 `rest`（剩余目标值）；`path` 容量按 target 大小分配。



**复杂度**：时间 O(n^(target/min)) 量级，空间 O(target)。

---
### 27. N 皇后（LeetCode 51）⭐⭐ 困难

**考察知识点**：回溯 + 剪枝（约束搜索）

**题目描述**  
按照国际象棋的规则，皇后可以攻击与之处在同一行或同一列或同一斜线上的棋子。n 皇后问题研究的是如何将 n 个皇后放置在 n×n 的棋盘上，并且使皇后彼此之间不能相互攻击。返回所有不同的 n 皇后问题的解决方案。

**💡 思路提示**：逐行放置皇后，用「列、行-列、行+列」三个集合判断冲突。

**解题思路**  
回溯：逐行放置皇后，用 `cols`、`diag1`（行-列）、`diag2`（行+列）三个集合记录被占用的列与对角线，冲突则剪枝。

**参考代码**

**Python 3**

```python
def solveNQueens(n):
    res = []
    cols, diag1, diag2 = set(), set(), set()
    board = [['.'] * n for _ in range(n)]

    def backtrack(row):
        if row == n:
            res.append([''.join(r) for r in board])
            return
        for col in range(n):
            d1, d2 = row - col, row + col
            if col in cols or d1 in diag1 or d2 in diag2:
                continue
            board[row][col] = 'Q'
            cols.add(col); diag1.add(d1); diag2.add(d2)
            backtrack(row + 1)
            board[row][col] = '.'
            cols.remove(col); diag1.remove(d1); diag2.remove(d2)

    backtrack(0)
    return res
```

> 📖 **Python 3 代码解析**：三个 `set()` 集合分别记录占用列、两条对角线（`row - col`、`row + col` 唯一标识斜线）；`[''.join(r) for r in board]` 列表推导把每行字符数组拼成字符串。



**C++**

```cpp
#include <functional>
#include <string>

vector<vector<string>> solveNQueens(int n) {
    vector<vector<string>> res;
    vector<string> board(n, string(n, '.'));
    vector<bool> cols(n, false), diag1(2 * n - 1, false), diag2(2 * n - 1, false);
    function<void(int)> bt = [&](int row) {
        if (row == n) { res.push_back(board); return; }
        for (int col = 0; col < n; col++) {
            int d1 = row - col + n - 1, d2 = row + col;
            if (cols[col] || diag1[d1] || diag2[d2]) continue;
            board[row][col] = 'Q';
            cols[col] = diag1[d1] = diag2[d2] = true;
            bt(row + 1);
            board[row][col] = '.';
            cols[col] = diag1[d1] = diag2[d2] = false;
        }
    };
    bt(0);
    return res;
}
```

> 📖 **C++ 代码解析**：`vector<string> board(n, string(n, '.'))` 构造 n 行、每行 n 个点号的棋盘；`vector<bool>` 三组布尔数组记录冲突；`function` lambda 递归。



**C**

```c
#include <stdlib.h>
#include <string.h>

char*** nqRes;
int* nqCols;
int resSize;
char** board;
int boardSize;
int* cols;
int* diag1;
int* diag2;

void dfs(int row) {
    if (row == boardSize) {
        nqRes[resSize] = (char**)malloc(boardSize * sizeof(char*));
        for (int i = 0; i < boardSize; i++) {
            nqRes[resSize][i] = (char*)malloc((boardSize + 1) * sizeof(char));
            strcpy(nqRes[resSize][i], board[i]);
        }
        nqCols[resSize] = boardSize;
        resSize++;
        return;
    }
    for (int col = 0; col < boardSize; col++) {
        int d1 = row - col + boardSize - 1, d2 = row + col;
        if (cols[col] || diag1[d1] || diag2[d2]) continue;
        board[row][col] = 'Q';
        cols[col] = diag1[d1] = diag2[d2] = 1;
        dfs(row + 1);
        board[row][col] = '.';
        cols[col] = diag1[d1] = diag2[d2] = 0;
    }
}

char*** solveNQueens(int n, int* returnSize, int** returnColumnSizes) {
    nqRes = (char***)malloc(100000 * sizeof(char**));
    nqCols = (int*)malloc(100000 * sizeof(int));
    board = (char**)malloc(n * sizeof(char*));
    for (int i = 0; i < n; i++) {
        board[i] = (char*)malloc((n + 1) * sizeof(char));
        memset(board[i], '.', n);
        board[i][n] = '\0';
    }
    cols = (int*)calloc(n, sizeof(int));
    diag1 = (int*)calloc(2 * n - 1, sizeof(int));
    diag2 = (int*)calloc(2 * n - 1, sizeof(int));
    boardSize = n;
    resSize = 0;
    dfs(0);
    *returnSize = resSize;
    *returnColumnSizes = nqCols;
    return nqRes;
}
```

> 📖 **C 代码解析**：`memset(board[i], '.', n)` 用字节填充棋盘行；`strcpy`（string.h）拷贝每行字符串到结果；`calloc` 申请并清零冲突标记数组。



**复杂度**：时间 O(n!)，空间 O(n)。

---
## ✅ 今日自测清单

- [ ] 能画出子集/全排列的递归树
- [ ] 说清排列与组合的本质区别（顺序是否重要），对应 used 与 start 两种写法
- [ ] 独立写出《子集》《全排列》；理解 N 皇后三条对角线的剪枝原理

## 🔮 明日预告

明天开始动态规划——面试重灾区。先学爬楼梯、打家劫舍、零钱兑换三个入门模型。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
