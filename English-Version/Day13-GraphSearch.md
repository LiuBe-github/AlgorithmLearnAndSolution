# Day 13 · Graph Theory: DFS / BFS / Topological Sort

> 📅 **Today's Topic**：Graph Theory: DFS / BFS / Topological Sort

> Graph theory ties everything together: DFS relies on recursion, BFS on queues. Today we enter through grid graphs (Number of Islands = connected components, Rotting Oranges = multi-source spread), then learn topological sort with Course Schedule for cycle detection.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 3

---

## Step 11 · Graph Theory: DFS / BFS / Topological Sort

🎯 **Goal**：Understand the two graph traversals; master connected components, multi-source spread, and cycle detection.

📖 **Prerequisites**：Step 4 (queue), Step 6 (recursion).

📚 **Core Knowledge**：① A graph = vertices + edges; a 2D grid can be seen as a special graph (four neighbors: up/down/left/right). ② DFS: recursion goes deep then backtracks, great for connected-component counting. ③ BFS: expand level by level with a queue; the first arrival is the shortest path, great for shortest steps and multi-source spread. ④ Topological sort: process dependencies with "indegree + queue"; if it cannot finish, there is a cycle.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Number of Islands (grid DFS) — on hitting a '1', count it and "sink" the whole connected land to '0'. Grid graphs are much easier to get started with than abstract adjacency lists.
2. Then Rotting Oranges (multi-source BFS) — enqueue all rotten oranges at once and spread level by level; the number of levels is the minutes; finally check how many fresh oranges remain to decide if it is impossible.
3. Then Course Schedule (topological sort) — process courses with indegree 0, decrementing the indegree of their successors; if processing stops early, a dependency cycle exists.

---

## 📝 Today's Problems

### 40. Number of Islands（LeetCode 200）⭐ Medium

**Knowledge Points**：Graph (grid) + DFS (connected components)

**Problem Description**  
Given a 2D grid of `'1'`s (land) and `'0'`s (water), count the number of islands. An island is surrounded by water and formed by adjacent lands horizontally or vertically.

**💡 Hint**：On hitting a '1', count it and DFS to "sink" the whole connected component to '0'.

**Approach**  
DFS sinking method: scan every cell; on '1', increment the count and DFS to flip all connected '1's to '0' (avoiding double counting).

**Reference Code**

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

> 📖 **Python 3 Code Notes**：A nested function `dfs` captures `grid` by closure; tuple iteration `for di, dj in ((1,0), (-1,0), ...)` expresses the four directions; `grid[i][j] == '0'` checks the boundary and sinking.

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

> 📖 **C++ Code Notes**：`vector<vector<char>>&` passes the grid by reference for in-place modification (sinking); recursive DFS in four directions; `(int)` casts for comparisons.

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

> 📖 **C Code Notes**：`char**` is the 2D character grid; `gridSize`/`gridColSize` give dimensions; recursive four-direction DFS with `'0'` marking visited.

**Complexity**：Time O(mn), space O(mn) (worst-case recursion depth).

### 42. Rotting Oranges（LeetCode 994）⭐ Medium

**Knowledge Points**：Graph (grid) + multi-source BFS

**Problem Description**  
In an m×n grid, each cell is 0 (empty), 1 (fresh orange), or 2 (rotten orange). Every minute, fresh oranges adjacent (4-directionally) to rotten ones rot. Return the minimum minutes until no fresh oranges remain, or -1 if impossible.

**💡 Hint**：Multi-source BFS: all rotten oranges spread at once; the level count is the minutes; count the remaining fresh oranges to detect impossibility.

**Approach**  
Multi-source BFS: enqueue all rotten oranges and count fresh ones. Spread level by level (levels = minutes), decrementing the fresh count. If fresh remains at the end, return -1.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`collections.deque` multi-source BFS: enqueue all rotten oranges first; `for _ in range(len(q))` spreads level by level; chained comparison `0 <= ni < m and 0 <= nj < n` checks bounds.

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

> 📖 **C++ Code Notes**：`queue<pair<int,int>>` stores coordinates; structured binding `auto [i, j] = q.front()` (C++17) destructures the pair; `dirs[4][2]` is the direction array.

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

> 📖 **C Code Notes**：Two arrays `qx`/`qy` simulate the coordinate queue; `tail - head` gives the current level size; `malloc/free` manage the queue memory.

**Complexity**：Time O(mn), space O(mn).

### 41. Course Schedule（LeetCode 207）⭐ Medium

**Knowledge Points**：Graph + topological sort (cycle detection)

**Problem Description**  
You must take numCourses courses (0 to numCourses-1). Some courses require prerequisites: prerequisites[i] = [a, b] means you must take course b before course a. Determine whether you can finish all courses (i.e., whether the directed graph has a cycle).

**💡 Hint**：Topological sort: process nodes with indegree 0; if it cannot finish, there is a cycle.

**Approach**  
Topological sort (Kahn's algorithm): count indegrees, process indegree-0 nodes with a queue, decrementing successors' indegrees. If the processed count equals the node count, there is no cycle.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`collections.deque` is the BFS queue; `collections.defaultdict(list)` builds the adjacency list (auto-initializes missing keys to empty lists); `q.popleft()` dequeues.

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

> 📖 **C++ Code Notes**：`queue<int>` (in <queue>) is the topological queue; `vector<vector<int>> g(numCourses)` is the adjacency list; `--indeg[v] == 0` enqueues when indegree hits 0.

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

> 📖 **C Code Notes**：An array queue `q[2000]` with head/tail; `g[i] = malloc(...)` allocates each node's adjacency list; `indeg` is the indegree array; `free` releases.

**Complexity**：Time O(V + E), space O(V + E).


## ✅ Today's Checklist

- [ ] Write Number of Islands independently (the sinking method)
- [ ] Can explain why BFS suits shortest-step problems; write Rotting Oranges independently
- [ ] Understand Kahn's algorithm: indegree + queue; if processing stops early, there is a cycle

## 🔮 Preview for Tomorrow

Tomorrow is the last day: LRU Cache, a comprehensive design problem that tests everything you have learned in 13 days — graduate!

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
