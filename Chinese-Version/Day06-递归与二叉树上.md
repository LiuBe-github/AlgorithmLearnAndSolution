# Day 06 · 递归与二叉树（上）：递归入门与树遍历

> 📅 **今日主题**：递归与二叉树（上）：递归入门与树遍历

> 今天正式学习递归三要素（终止条件/递归调用/本层逻辑），并用二叉树练手：最大深度（递归起手式）、中序遍历（递归 vs 迭代栈）、层序遍历（BFS + 队列）。今天完成本步前 3 题，后 2 题明天继续。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 2 题、中等 1 题

---

## 第6步 · 递归与二叉树

🎯 **本步目标**：掌握递归三要素；会用递归与迭代（栈）遍历二叉树；理解二叉搜索树。

📖 **先修要求**：第四步（栈：迭代遍历依赖栈）。

📚 **核心知识**：① 递归三要素：终止条件、递归调用、本层处理逻辑。② 二叉树遍历：前/中/后序（DFS）与层序（BFS）。③ 二叉搜索树（BST）：左子树全部小于根、右子树全部大于根，中序遍历得到升序序列。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《二叉树的最大深度》（递归起手式）——空树返回 0，否则 1 + max(左子树深度, 右子树深度)。三行代码讲透递归的写法与思考方式。
2. 再学《二叉树的中序遍历》（递归 vs 迭代）——递归版直观；迭代版用「栈模拟一路向左」，理解系统调用栈如何被显式栈替代。
3. 然后学《二叉树的层序遍历》（BFS + 队列）——每层先记下队列长度，只弹该层的节点。这是所有「按层/按分钟扩散」问题的模板，第十一步还要复用。

---

## 📝 今日题目

### 20. 二叉树的最大深度（LeetCode 104）⭐ 简单

**考察知识点**：二叉树 + 递归

**题目描述**  
给定一个二叉树，找出其最大深度（根节点到最远叶子节点的最长路径上的节点数）。

**💡 思路提示**：树高 = 1 + max(左子树高, 右子树高)，空节点高为 0。

**解题思路**  
递归：`深度 = 1 + max(左子树深度, 右子树深度)`，空节点返回 0。

**参考代码**

**Python 3**

```python
def maxDepth(root):
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))
```

> 📖 **Python 3 代码解析**：纯递归：`not root` 判断空节点返回 0；`max(a, b)` 取左右子树较大深度；递归栈由解释器管理。



**C++**

```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}
```

> 📖 **C++ 代码解析**：`!root` 判断空指针；`max(root->left... , root->right...)` 递归比较；函数调用栈即递归栈。



**C**

```c
int maxDepth(struct TreeNode* root) {
    if (!root) return 0;
    int l = maxDepth(root->left);
    int r = maxDepth(root->right);
    return (l > r ? l : r) + 1;
}
```

> 📖 **C 代码解析**：C 递归写法：先取左右深度到局部变量 `l`/`r`，再用 `l > r ? l : r` 取较大值；无库依赖。



**复杂度**：时间 O(n)，空间 O(树高)。

---
### 19. 二叉树的中序遍历（LeetCode 94）⭐ 简单

**考察知识点**：二叉树 + 栈（迭代遍历）

**题目描述**  
给定一个二叉树的根节点 `root`，返回它的**中序遍历**（左-根-右）。

**💡 思路提示**：递归即左-根-右；迭代用栈模拟「一路向左到底」。

**解题思路**  
递归最直观；迭代用栈模拟：一直向左压栈，弹出访问后转向右子树。

**参考代码**

**Python 3**

```python
def inorderTraversal(root):
    res, stack = [], []
    cur = root
    while cur or stack:
        while cur:                    # 一路向左
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        res.append(cur.val)
        cur = cur.right
    return res
```

> 📖 **Python 3 代码解析**：列表 `stack` 模拟递归栈；`cur = cur.left` 一路向左压栈；`stack.pop()` 弹出访问；循环条件 `cur or stack` 同时判断两状态。



**C++**

```cpp
vector<int> inorderTraversal(TreeNode* root) {
    vector<int> res;
    vector<TreeNode*> st;
    TreeNode* cur = root;
    while (cur || !st.empty()) {
        while (cur) { st.push_back(cur); cur = cur->left; }
        cur = st.back();
        st.pop_back();
        res.push_back(cur->val);
        cur = cur->right;
    }
    return res;
}
```

> 📖 **C++ 代码解析**：`vector<TreeNode*>` 存放节点指针作栈；`push_back/back()/pop_back` 模拟压弹栈；`res.push_back(cur->val)` 记录中序值。



**C**

```c
#include <stdlib.h>

int* inorderTraversal(struct TreeNode* root, int* returnSize) {
    int* res = (int*)malloc(10000 * sizeof(int));
    struct TreeNode** st = (struct TreeNode**)malloc(10000 * sizeof(struct TreeNode*));
    int top = 0, cnt = 0;
    struct TreeNode* cur = root;
    while (cur || top > 0) {
        while (cur) { st[top++] = cur; cur = cur->left; }
        cur = st[--top];
        res[cnt++] = cur->val;
        cur = cur->right;
    }
    *returnSize = cnt;
    free(st);
    return res;
}
```

> 📖 **C 代码解析**：`malloc` 预分配结果数组与栈数组（大小 10000 覆盖题目规模）；`struct TreeNode**` 是指针数组作栈；`--top` 弹栈。



**复杂度**：时间 O(n)，空间 O(n)（最坏为树高）。

---
### 23. 二叉树的层序遍历（LeetCode 102）⭐ 中等

**考察知识点**：二叉树 + 队列（BFS 层序遍历）

**题目描述**  
给你二叉树的根节点 `root`，返回其节点值的**层序遍历**（即逐层地，从左到右访问所有节点）。

**💡 思路提示**：BFS + 队列；每层开始前先记下队列长度，只弹出该层的节点。

**解题思路**  
BFS + 队列。每轮先记录队列长度 `size`，只弹出 `size` 个节点构成一层，同时把下一层节点入队。

**参考代码**

**Python 3**

```python
from collections import deque

def levelOrder(root):
    if not root:
        return []
    res, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):
            node = q.popleft()
            level.append(node.val)
            if node.left:
                q.append(node.left)
            if node.right:
                q.append(node.right)
        res.append(level)
    return res
```

> 📖 **Python 3 代码解析**：`collections.deque` 是双端队列：`deque([root])` 初始化、`popleft()` O(1) 左侧出队、`append` 右侧入队；`len(q)` 取当前层节点数。



**C++**

```cpp
#include <queue>

vector<vector<int>> levelOrder(TreeNode* root) {
    vector<vector<int>> res;
    if (!root) return res;
    queue<TreeNode*> q;
    q.push(root);
    while (!q.empty()) {
        int size = q.size();
        vector<int> level;
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        res.push_back(level);
    }
    return res;
}
```

> 📖 **C++ 代码解析**：`std::queue<TreeNode*>`（queue 头）：`push` 入队、`front()` 看队首、`pop()` 出队、`empty()` 判空、`q.size()` 取层节点数。



**C**

```c
#include <stdlib.h>

int** levelOrder(struct TreeNode* root, int* returnSize, int** returnColumnSizes) {
    int** res = (int**)malloc(10000 * sizeof(int*));
    *returnColumnSizes = (int*)malloc(10000 * sizeof(int));
    if (!root) { *returnSize = 0; return res; }
    struct TreeNode** q = (struct TreeNode**)malloc(10000 * sizeof(struct TreeNode*));
    int head = 0, tail = 0, cnt = 0;
    q[tail++] = root;
    while (head < tail) {
        int size = tail - head;
        int* level = (int*)malloc(size * sizeof(int));
        for (int i = 0; i < size; i++) {
            struct TreeNode* node = q[head++];
            level[i] = node->val;
            if (node->left) q[tail++] = node->left;
            if (node->right) q[tail++] = node->right;
        }
        res[cnt] = level;
        (*returnColumnSizes)[cnt] = size;
        cnt++;
    }
    *returnSize = cnt;
    free(q);
    return res;
}
```

> 📖 **C 代码解析**：用数组 `q[10000]` + `head`/`tail` 下标模拟环形队列：`q[tail++] = node` 入队、`q[head++]` 出队；`malloc` 分配结果。



**复杂度**：时间 O(n)，空间 O(n)。

---
## ✅ 今日自测清单

- [ ] 能用三要素描述任意递归函数
- [ ] 独立写出《二叉树的最大深度》与递归版中序遍历
- [ ] 能说出递归版与迭代版中序遍历的关系（系统栈 vs 显式栈）

## 🔮 明日预告

明天完成第 6 步剩余 2 题：验证二叉搜索树（区间约束）与最近公共祖先（分治递归）。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
