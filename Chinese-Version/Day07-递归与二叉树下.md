# Day 07 · 递归与二叉树（下）：BST 与分治

> 📅 **今日主题**：递归与二叉树（下）：BST 与分治

> 今天是第 6 步的收官：验证二叉搜索树教你会用「取值范围区间」约束递归；最近公共祖先是分治递归的经典——左右子树各找一边，两边都找到即答案。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 2 题

---

## 第6步 · 递归与二叉树

🎯 **本步目标**：掌握递归三要素；会用递归与迭代（栈）遍历二叉树；理解二叉搜索树。

📖 **先修要求**：第四步（栈：迭代遍历依赖栈）。

📚 **核心知识**：① 递归三要素：终止条件、递归调用、本层处理逻辑。② 二叉树遍历：前/中/后序（DFS）与层序（BFS）。③ 二叉搜索树（BST）：左子树全部小于根、右子树全部大于根，中序遍历得到升序序列。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 再学《验证二叉搜索树》（递归 + 区间约束）——给每个节点传入「允许的取值范围」，左子树收窄上界、右子树收窄下界。学会用约束缩小搜索空间。

---

## 📝 今日题目

### 21. 验证二叉搜索树（LeetCode 98）⭐ 中等

**考察知识点**：二叉搜索树 + 递归（区间约束）

**题目描述**  
给你一个二叉树的根节点 `root`，判断其是否是一个有效的二叉搜索树（左子树所有节点 < 根 < 右子树所有节点）。

**💡 思路提示**：给每个节点传一个「允许的取值范围」，递归验证左右子树收窄区间。

**解题思路**  
中序遍历应为严格递增序列；或递归时给每个节点传入合法取值范围 `(low, high)`，只需判断当前节点值是否落在区间内。

**参考代码**

**Python 3**

```python
def isValidBST(root, low=float('-inf'), high=float('inf')):
    if not root:
        return True
    if not (low < root.val < high):
        return False
    return (isValidBST(root.left, low, root.val) and
            isValidBST(root.right, root.val, high))
```

> 📖 **Python 3 代码解析**：`float('-inf')` / `float('inf')` 分别表示负/正无穷，作根节点的边界；默认参数 `low, high` 在递归中自动传递区间。



**C++**

```cpp
#include <climits>

bool helper(TreeNode* root, long long lo, long long hi) {
    if (!root) return true;
    if (root->val <= lo || root->val >= hi) return false;
    return helper(root->left, lo, root->val) &&
           helper(root->right, root->val, hi);
}

bool isValidBST(TreeNode* root) {
    return helper(root, LLONG_MIN, LLONG_MAX);
}
```

> 📖 **C++ 代码解析**：`LLONG_MIN` / `LLONG_MAX`（climits 头）是 long long 的极值，防止节点值恰好等于 int 极值导致的边界误判；`root->val` 用 long long 比较。



**C**

```c
#include <stdbool.h>
#include <limits.h>

bool helper(struct TreeNode* root, long long lo, long long hi) {
    if (!root) return true;
    if (root->val <= lo || root->val >= hi) return false;
    return helper(root->left, lo, root->val) &&
           helper(root->right, root->val, hi);
}

bool isValidBST(struct TreeNode* root) {
    return helper(root, LLONG_MIN, LLONG_MAX);
}
```

> 📖 **C 代码解析**：`LLONG_MIN` / `LLONG_MAX` 来自 limits.h；`long long` 类型拓宽比较范围；递归传 `lo`/`hi` 区间。



**复杂度**：时间 O(n)，空间 O(树高)。

---
### 22. 二叉树的最近公共祖先（LeetCode 236）⭐ 中等

**考察知识点**：二叉树 + 递归（分治）

**题目描述**  
给定一个二叉树, 找到该树中两个指定节点 `p` 和 `q` 的最近公共祖先（一个节点也可以是它自己的祖先）。

**💡 思路提示**：p、q 分居左右两侧时当前节点就是答案；在同一侧就递归那侧。

**解题思路**  
递归：若当前节点为空或等于 p/q 则直接返回。分别递归左右子树，若左右都非空说明 p、q 分居两侧，当前节点即答案；否则返回非空的一侧。

**参考代码**

**Python 3**

```python
def lowestCommonAncestor(root, p, q):
    if not root or root == p or root == q:
        return root
    left = lowestCommonAncestor(root.left, p, q)
    right = lowestCommonAncestor(root.right, p, q)
    if left and right:
        return root
    return left or right
```

> 📖 **Python 3 代码解析**：纯递归无库：`root == p or root == q` 用 `==` 比较节点对象；`left or right` 返回非空的那一侧结果。



**C++**

```cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* l = lowestCommonAncestor(root->left, p, q);
    TreeNode* r = lowestCommonAncestor(root->right, p, q);
    if (l && r) return root;
    return l ? l : r;
}
```

> 📖 **C++ 代码解析**：`!root || root == p || root == q` 短路判断；左右递归结果都存在时当前节点即 LCA；`l ? l : r` 返回非空侧。



**C**

```c
struct TreeNode* lowestCommonAncestor(struct TreeNode* root,
                                      struct TreeNode* p,
                                      struct TreeNode* q) {
    if (!root || root == p || root == q) return root;
    struct TreeNode* l = lowestCommonAncestor(root->left, p, q);
    struct TreeNode* r = lowestCommonAncestor(root->right, p, q);
    if (l && r) return root;
    return l ? l : r;
}
```

> 📖 **C 代码解析**：递归函数返回 `struct TreeNode*`；`&&`/`||`/`?:` 组合判断；无需额外库。



**复杂度**：时间 O(n)，空间 O(树高)。

---
## ✅ 今日自测清单

- [ ] 能独立写出《验证二叉搜索树》（边界用 long long / ±inf）
- [ ] 理解 LCA 递归返回值的语义，独立写出《最近公共祖先》
- [ ] 回顾：中序遍历 + BST 的关系是什么？

## 🔮 明日预告

明天学习回溯算法：选择-递归-撤销的模板，解决排列、组合、子集问题。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
