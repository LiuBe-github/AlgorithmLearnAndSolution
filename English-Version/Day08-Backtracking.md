# Day 08 · Backtracking: Permutations, Combinations & Pruning

> 📅 **Today's Topic**：Backtracking: Permutations, Combinations & Pruning

> Backtracking = recursive exhaustive search + state restoration (undo the choice). Today we start with the simplest subsets, understand the fundamental difference between "combinations use start" and "permutations use used", learn sorted pruning with Combination Sum, and finally experience constraint-based search with N-Queens.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 3 / Hard 1

---

## Step 7 · Backtracking (Advanced Recursion)

🎯 **Goal**：Master the "choose → recurse → undo" template; understand the difference between permutations and combinations; learn pruning.

📖 **Prerequisites**：Step 6 (recursion).

📚 **Core Knowledge**：① Backtracking = recursive exhaustive search + state restoration: make a choice, recurse, then undo the choice to try other branches. ② Permutations care about order (use a used array); combinations/subsets do not (use a start parameter). ③ Pruning: eliminate obviously impossible branches before recursing, greatly reducing the search space.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Subsets (simplest form of backtracking) — every element is chosen or not; the start parameter prevents going back and duplicates. Master it and every later backtracking problem is a variant.
2. Then Permutations (introduce the used array) — permutations allow choosing any unused number at each level, so each level starts from 0 and skips used elements. Compare with Subsets to understand the fundamental difference: does order matter?
3. Then Combination Sum (combination + pruning) — repeated selection of the same number means the recursive index does not +1; sort first so that once the current number exceeds the remaining target you can break (prune).
4. Finally, N-Queens (the peak of backtracking + pruning) — place queens row by row and detect conflicts with three sets: columns, row−col, row+col; prune on conflict. The classic finale of search problems.

---

## 📝 Today's Problems

### 25. Subsets（LeetCode 78）⭐ Medium

**Knowledge Points**：Backtracking (subset)

**Problem Description**  
Given an array `nums` of **distinct** integers, return all possible subsets (the power set) without duplicates.

**💡 Hint**：Each element is chosen or not; a start parameter prevents going back and generating duplicates.

**Approach**  
Backtracking: every element has choose/skip options. The `start` index prevents revisiting, so subsets are generated in order without duplicates.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`path[:]` copies the subset; `backtrack(i + 1)` advances the start to avoid going back; `res.append(path[:])` records every node as a subset.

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

> 📖 **C++ Code Notes**：`std::function<void(int)>` recursive lambda; `bt(i + 1)` passes the next start index; `res.push_back(path)` records the current path.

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

> 📖 **C Code Notes**：`1 << numsSize` computes 2^n with a bit shift (the total result count); `memcpy` copies the current path; the global `pathSize` records the subset length.

**Complexity**：Time O(n × 2ⁿ), space O(n).

### 24. Permutations（LeetCode 46）⭐ Medium

**Knowledge Points**：Backtracking (permutation)

**Problem Description**  
Given an array `nums` of distinct integers, return all possible permutations.

**💡 Hint**：Permutations care about order: at every level choose from all unused numbers, marked with a used array.

**Approach**  
Backtracking: maintain `path` and `used` flags. At each level try every unused number, recurse to the bottom, then undo the choice. Permutations restart the selection from the beginning at every level.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`path[:]` is a list slice copy (a new list) so later backtracking mutations do not affect stored results; `used` is a boolean list marking used numbers; `len(path) == len(nums)` is the termination check.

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

> 📖 **C++ Code Notes**：`std::function<void()>` (in <functional>) stores a lambda so it can call itself recursively; `vector<bool> used` marks used elements; `res.push_back(path)` copies the path.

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

> 📖 **C Code Notes**：Global arrays/variables hold the recursion state (`path`, `resSize`); `memcpy` (string.h) copies the path into the result byte by byte; `int used[10]` marks used elements.

**Complexity**：Time O(n × n!), space O(n).

### 26. Combination Sum（LeetCode 39）⭐ Medium

**Knowledge Points**：Backtracking + pruning (combination)

**Problem Description**  
Given a distinct-integer array `candidates` and a target `target`, return **all unique combinations** of candidates that sum to target (the same number may be chosen an unlimited number of times).

**💡 Hint**：Unlimited reuse of the same number means the recursive index does not +1; sort first so you can prune early.

**Approach**  
Backtracking + pruning: sort first, start each level from the current index (allowing re-selection); prune when `rest < 0`, record when `rest == 0`.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`candidates.sort()` sorts (enabling pruning); `backtrack(i, rest - candidates[i])` keeps the index (unlimited reuse); `rest == 0` terminates.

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

> 📖 **C++ Code Notes**：After `sort`, `candidates[i] > rest` breaks immediately (pruning); `function<void(int,int)>` carries two parameters; `rest - candidates[i]` is the remaining target.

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

> 📖 **C Code Notes**：`qsort` sorts; `memcpy` copies the combination into the result; recursion parameters `start` and `rest` (remaining target); `path` capacity is allocated by target size.

**Complexity**：Time O(n^(target/min)) order, space O(target).

### 27. N-Queens（LeetCode 51）⭐ Hard

**Knowledge Points**：Backtracking + pruning (constrained search)

**Problem Description**  
The n-queens puzzle: place n queens on an n×n board so that no two queens attack each other (same row, column, or diagonal). Return all distinct solutions.

**💡 Hint**：Place queens row by row; use column and two diagonal sets to detect conflicts.

**Approach**  
Backtracking row by row; three sets track occupied columns and both diagonals (`row-col`, `row+col`); prune on conflict.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：Three `set()`s track occupied columns and the two diagonals (`row - col`, `row + col` uniquely identify a diagonal); `[''.join(r) for r in board]` is a list comprehension joining each row's characters into a string.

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

> 📖 **C++ Code Notes**：`vector<string> board(n, string(n, '.'))` builds n rows of n dots; three `vector<bool>` arrays track conflicts; a `function` lambda recurses.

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

> 📖 **C Code Notes**：`memset(board[i], '.', n)` fills each board row byte by byte; `strcpy` (string.h) copies each row into the result; `calloc` allocates and zero-fills the conflict flags.

**Complexity**：Time O(n!), space O(n).


## ✅ Today's Checklist

- [ ] Can draw the recursion tree of subsets / permutations
- [ ] Explain the fundamental difference between permutation and combination (does order matter?), mapped to the used vs start patterns
- [ ] Write Subsets and Permutations independently; understand the pruning principle behind N-Queens' three diagonals

## 🔮 Preview for Tomorrow

Tomorrow: dynamic programming — the interview heavyweight. Start with Climbing Stairs, House Robber, and Coin Change.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
