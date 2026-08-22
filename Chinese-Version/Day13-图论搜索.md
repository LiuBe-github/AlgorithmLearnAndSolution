# Day 13 · 图论：DFS / BFS / 拓扑排序

> 📅 **今日主题**：图论：DFS / BFS / 拓扑排序

> 图论把前面学的东西串起来：DFS 靠递归、BFS 靠队列。今天用网格图入门（岛屿数量=连通块计数、腐烂橘子=多源扩散），再用课程表学习拓扑排序判断环。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 3 题

---

## 第11步 · 图论：DFS / BFS / 拓扑排序

🎯 **本步目标**：理解图的两种遍历；掌握连通块计数、多源扩散与环检测三大能力。

📖 **先修要求**：第四步（队列）、第六步（递归）。

📚 **核心知识**：① 图 = 顶点 + 边；二维网格可视为图的特例（上下左右四个邻居）。② DFS：用递归深入到底再回溯，适合连通块计数。③ BFS：用队列逐层扩散，首次到达即最短路径，适合最短步数与多源扩散。④ 拓扑排序：用「入度 + 队列」处理依赖关系，处理不完说明有环。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《岛屿数量》（网格 DFS）——遇到 1 就计数，并把整块连通陆地「沉没」为 0。从网格图入门，比抽象的邻接表好上手得多。
2. 再学《腐烂的橘子》（多源 BFS）——所有坏橘子同时入队、逐层扩散，层数就是分钟数；最后检查还剩多少新鲜橘子判断是否无解。BFS 的标准练手。
3. 然后学《课程表》（拓扑排序）——处理入度为 0 的课程，每处理一个就把后继课程入度减 1；最终处理不完，说明存在循环依赖（环）。图论三件套收官。

---

## 📝 今日题目

### 40. 岛屿数量（LeetCode 200）⭐ 中等

**考察知识点**：图（网格）+ DFS（连通块）

**题目描述**  
给你一个由 `'1'`（陆地）和 `'0'`（水）组成的的二维网格，请你计算网格中岛屿的数量。岛屿总是被水包围，并且每座岛屿只能由水平方向和/或竖直方向上相邻的陆地连接形成。

**💡 思路提示**：遇到 1 就计数，并把它所在连通块全部「沉没」为 0，避免重复计数。

**解题思路**  
DFS 沉没法：遍历每个格子，遇到 `'1'` 时计数 +1，并从该格开始 DFS 把所有相连的 `'1'` 置为 `'0'`（避免重复计数）。

**参考代码**

**Python 3**

```python
def numIslands(grid):
    def dfs(i, j):
        if i < 0 or i >= len(grid) or j < 0 or j >= len(grid[0]) or grid[i][j] == '0':
            return
        grid[i][j] = '0'                      # 沉没
        for di, dj in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            dfs(i + di, j + dj)

    count = 0
    for i in range(len(grid)):
        for j in range(len(grid[0])):
            if grid[i][j] == '1':
                count += 1
                dfs(i, j)
    return count
```

> 📖 **Python 3 代码解析**：嵌套函数 `dfs` 闭包捕获 `grid`；元组迭代 `for di, dj in ((1,0), (-1,0), ...)` 表达四方向；`grid[i][j] == '0'` 边界与沉没判断。



**C++**

```cpp
void dfs(vector<vector<char>>& g, int i, int j) {
    if (i < 0 || i >= (int)g.size() || j < 0 || j >= (int)g[0].size() || g[i][j] == '0')
        return;
    g[i][j] = '0';
    dfs(g, i + 1, j); dfs(g, i - 1, j);
    dfs(g, i, j + 1); dfs(g, i, j - 1);
}

int numIslands(vector<vector<char>>& grid) {
    int cnt = 0;
    for (int i = 0; i < (int)grid.size(); i++)
        for (int j = 0; j < (int)grid[0].size(); j++)
            if (grid[i][j] == '1') { cnt++; dfs(grid, i, j); }
    return cnt;
}
```

> 📖 **C++ 代码解析**：`vector<vector<char>>&` 引用传递网格实现原地修改（沉没）；递归 DFS 四方向；`(int)` 类型转换比较。



**C**

```c
void dfs(char** grid, int m, int n, int i, int j) {
    if (i < 0 || i >= m || j < 0 || j >= n || grid[i][j] == '0') return;
    grid[i][j] = '0';
    dfs(grid, m, n, i + 1, j);
    dfs(grid, m, n, i - 1, j);
    dfs(grid, m, n, i, j + 1);
    dfs(grid, m, n, i, j - 1);
}

int numIslands(char** grid, int gridSize, int* gridColSize) {
    if (gridSize == 0) return 0;
    int cnt = 0;
    for (int i = 0; i < gridSize; i++)
        for (int j = 0; j < gridColSize[0]; j++)
            if (grid[i][j] == '1') { cnt++; dfs(grid, gridSize, gridColSize[0], i, j); }
    return cnt;
}
```

> 📖 **C 代码解析**：`char**` 表示二维字符网格；`gridSize`/`gridColSize` 参数给出行列数；递归四方向 DFS，`'0'` 标记已访问。



**复杂度**：时间 O(mn)，空间 O(mn)（最坏递归深度）。

---
### 42. 腐烂的橘子（LeetCode 994）⭐ 中等

**考察知识点**：图（网格）+ 多源 BFS

**题目描述**  
在给定的 m x n 网格 grid 中，每个单元格可以有以下三个值之一：0 表示空单元格；1 表示新鲜橘子；2 表示腐烂橘子。每分钟，腐烂的橘子周围 4 个方向上相邻的新鲜橘子都会腐烂。返回直到单元格中没有新鲜橘子为止所必须经过的最小分钟数，如果不可能则返回 -1。

**💡 思路提示**：多源 BFS：所有坏橘子同时扩散，层数就是分钟数；数一下还剩多少新鲜橘子。

**解题思路**  
多源 BFS：先把所有腐烂橘子入队，同时统计新鲜橘子数。逐层扩散（层数即分钟数），每感染一个新鲜橘子就计数减一。最后若新鲜橘子还有剩余则返回 -1。

**参考代码**

**Python 3**

```python
from collections import deque

def orangesRotting(grid):
    m, n = len(grid), len(grid[0])
    q = deque()
    fresh = 0
    for i in range(m):
        for j in range(n):
            if grid[i][j] == 2:
                q.append((i, j))
            elif grid[i][j] == 1:
                fresh += 1
    minutes = 0
    while q and fresh > 0:
        minutes += 1
        for _ in range(len(q)):
            i, j = q.popleft()
            for di, dj in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                ni, nj = i + di, j + dj
                if 0 <= ni < m and 0 <= nj < n and grid[ni][nj] == 1:
                    grid[ni][nj] = 2
                    fresh -= 1
                    q.append((ni, nj))
    return minutes if fresh == 0 else -1
```

> 📖 **Python 3 代码解析**：`collections.deque` 多源 BFS：先所有坏橘子入队；`for _ in range(len(q))` 按层扩散；`0 <= ni < m and 0 <= nj < n` 链式比较判断边界。



**C++**

```cpp
#include <queue>
#include <utility>

int orangesRotting(vector<vector<int>>& grid) {
    int m = grid.size(), n = grid[0].size();
    queue<pair<int, int>> q;
    int fresh = 0;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) q.push({i, j});
            else if (grid[i][j] == 1) fresh++;
        }
    int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    int minutes = 0;
    while (!q.empty() && fresh > 0) {
        minutes++;
        int size = q.size();
        for (int k = 0; k < size; k++) {
            auto [i, j] = q.front(); q.pop();
            for (auto& d : dirs) {
                int ni = i + d[0], nj = j + d[1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                    grid[ni][nj] = 2;
                    fresh--;
                    q.push({ni, nj});
                }
            }
        }
    }
    return fresh == 0 ? minutes : -1;
}
```

> 📖 **C++ 代码解析**：`queue<pair<int,int>>` 存坐标；结构化绑定 `auto [i, j] = q.front()`（C++17 语法）解构 pair；`dirs[4][2]` 方向数组。



**C**

```c
#include <stdlib.h>

int orangesRotting(int** grid, int gridSize, int* gridColSize) {
    int m = gridSize, n = gridColSize[0];
    int* qx = (int*)malloc(m * n * sizeof(int));
    int* qy = (int*)malloc(m * n * sizeof(int));
    int head = 0, tail = 0, fresh = 0;
    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++) {
            if (grid[i][j] == 2) { qx[tail] = i; qy[tail] = j; tail++; }
            else if (grid[i][j] == 1) fresh++;
        }
    int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
    int minutes = 0;
    while (head < tail && fresh > 0) {
        minutes++;
        int size = tail - head;
        for (int k = 0; k < size; k++) {
            int i = qx[head], j = qy[head];
            head++;
            for (int d = 0; d < 4; d++) {
                int ni = i + dirs[d][0], nj = j + dirs[d][1];
                if (ni >= 0 && ni < m && nj >= 0 && nj < n && grid[ni][nj] == 1) {
                    grid[ni][nj] = 2;
                    fresh--;
                    qx[tail] = ni; qy[tail] = nj; tail++;
                }
            }
        }
    }
    free(qx);
    free(qy);
    return fresh == 0 ? minutes : -1;
}
```

> 📖 **C 代码解析**：两个数组 `qx`/`qy` 模拟坐标队列；`tail - head` 计算当前层大小；`malloc/free` 管理队列内存。



**复杂度**：时间 O(mn)，空间 O(mn)。

---
### 41. 课程表（LeetCode 207）⭐ 中等

**考察知识点**：图 + 拓扑排序（环检测）

**题目描述**  
你这个学期必须选修 numCourses 门课程，记为 0 到 numCourses-1。在选修某些课程之前需要一些先修课程（prerequisites[i] = [a, b] 表示想学习课程 a 之前必须先学习课程 b）。请你判断是否可能完成所有课程的学习（即判断有向图是否存在环）。

**💡 思路提示**：拓扑排序：不断处理入度为 0 的节点；若处理不完，说明存在环。

**解题思路**  
拓扑排序（Kahn 算法）：统计每个节点的入度，用队列处理入度为 0 的节点，每处理一个将其后继入度 -1。最终处理数量等于总节点数则无环。

**参考代码**

**Python 3**

```python
from collections import deque, defaultdict

def canFinish(numCourses, prerequisites):
    indeg = [0] * numCourses
    graph = defaultdict(list)
    for a, b in prerequisites:
        graph[b].append(a)
        indeg[a] += 1
    q = deque([i for i in range(numCourses) if indeg[i] == 0])
    done = 0
    while q:
        u = q.popleft()
        done += 1
        for v in graph[u]:
            indeg[v] -= 1
            if indeg[v] == 0:
                q.append(v)
    return done == numCourses
```

> 📖 **Python 3 代码解析**：`collections.deque` 作 BFS 队列；`collections.defaultdict(list)` 构建邻接表（键不存在时自动初始化为空列表）；`q.popleft()` 出队。



**C++**

```cpp
#include <queue>
#include <vector>
using namespace std;

bool canFinish(int numCourses, vector<vector<int>>& prerequisites) {
    vector<int> indeg(numCourses, 0);
    vector<vector<int>> g(numCourses);
    for (auto& p : prerequisites) {
        g[p[1]].push_back(p[0]);
        indeg[p[0]]++;
    }
    queue<int> q;
    for (int i = 0; i < numCourses; i++)
        if (indeg[i] == 0) q.push(i);
    int done = 0;
    while (!q.empty()) {
        int u = q.front(); q.pop();
        done++;
        for (int v : g[u])
            if (--indeg[v] == 0) q.push(v);
    }
    return done == numCourses;
}
```

> 📖 **C++ 代码解析**：`queue<int>`（queue 头）拓扑队列；`vector<vector<int>> g(numCourses)` 邻接表；`--indeg[v] == 0` 入度减到 0 时入队。



**C**

```c
#include <stdlib.h>

int canFinish(int numCourses, int** prerequisites, int prerequisitesSize,
              int* prerequisitesColSize) {
    int indeg[2000] = {0};
    int* g[2000] = {0};
    int gsize[2000] = {0};
    for (int i = 0; i < prerequisitesSize; i++)
        gsize[prerequisites[i][1]]++;
    for (int i = 0; i < numCourses; i++)
        g[i] = (int*)malloc(gsize[i] * sizeof(int));
    int fill[2000] = {0};
    for (int i = 0; i < prerequisitesSize; i++) {
        int b = prerequisites[i][1], a = prerequisites[i][0];
        g[b][fill[b]++] = a;
        indeg[a]++;
    }
    int q[2000], head = 0, tail = 0;
    for (int i = 0; i < numCourses; i++)
        if (indeg[i] == 0) q[tail++] = i;
    int done = 0;
    while (head < tail) {
        int u = q[head++];
        done++;
        for (int k = 0; k < gsize[u]; k++) {
            int v = g[u][k];
            if (--indeg[v] == 0) q[tail++] = v;
        }
    }
    for (int i = 0; i < numCourses; i++) free(g[i]);
    return done == numCourses;
}
```

> 📖 **C 代码解析**：数组模拟队列 `q[2000]` + head/tail；用 `g[i] = malloc(...)` 逐节点分配邻接表；`indeg` 入度数组；`free` 释放。



**复杂度**：时间 O(V + E)，空间 O(V + E)。

---
## ✅ 今日自测清单

- [ ] 独立写出《岛屿数量》（沉没法）
- [ ] 能说清 BFS 为什么适合求最短步数，独立写出《腐烂的橘子》
- [ ] 理解 Kahn 算法：入度 + 队列，处理不完说明有环

## 🔮 明日预告

明天最后一天：LRU 缓存综合设计题，检验 13 天所学，顺利结业！

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
