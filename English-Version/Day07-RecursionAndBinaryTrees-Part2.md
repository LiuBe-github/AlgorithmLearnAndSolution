# Day 07 · Recursion & Binary Trees (Part 2): BST & Divide and Conquer

> 📅 **Today's Topic**：Recursion & Binary Trees (Part 2): BST & Divide and Conquer

> Today wraps up Step 6: Validate Binary Search Tree teaches range-constrained recursion; Lowest Common Ancestor is a classic divide-and-conquer — search both subtrees, and if both return non-null, the current node is the answer.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 2

---

## Step 6 · Recursion & Binary Trees

🎯 **Goal**：Master the three elements of recursion; traverse binary trees recursively and iteratively (with a stack); understand binary search trees.

📖 **Prerequisites**：Step 4 (stack: iterative traversal relies on it).

📚 **Core Knowledge**：① Three elements of recursion: termination condition, recursive call, per-level logic. ② Tree traversal: preorder/inorder/postorder (DFS) and level order (BFS). ③ Binary search tree (BST): left subtree < root < right subtree; inorder traversal yields a sorted sequence.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Then Validate Binary Search Tree (recursion + range constraints) — pass an "allowed value range" into every node, narrowing the upper bound on the left and the lower bound on the right. Learn to shrink the search space with constraints.
2. Finally, Lowest Common Ancestor (divide-and-conquer recursion) — search both subtrees; if both return non-null, p and q lie on different sides and the current node is the answer. A beautiful use of the recursive return value.

---

## 📝 Today's Problems

### 21. Validate Binary Search Tree（LeetCode 98）⭐ Medium

**Knowledge Points**：Binary search tree + recursion (range constraints)

**Problem Description**  
Given the root of a binary tree, determine whether it is a valid binary search tree (all left-subtree nodes < root < all right-subtree nodes).

**💡 Hint**：Pass an "allowed value range" into every node and check recursively, narrowing the range.

**Approach**  
Recursion with a value range `(low, high)` passed to each node: the node's value must lie strictly inside; recurse left with `(low, val)` and right with `(val, high)`. (Inorder must be strictly increasing.)

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`float('-inf')` / `float('inf')` are negative/positive infinity for the root's boundaries; default parameters `low, high` carry the range through recursion automatically.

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

> 📖 **C++ Code Notes**：`LLONG_MIN` / `LLONG_MAX` (in <climits>) are long long extremes, avoiding misjudgment when a node value equals an int extreme; compare `root->val` as long long.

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

> 📖 **C Code Notes**：`LLONG_MIN` / `LLONG_MAX` from limits.h; `long long` widens the comparison range; recursion carries `lo`/`hi`.

**Complexity**：Time O(n), space O(tree height).

### 22. Lowest Common Ancestor of a Binary Tree（LeetCode 236）⭐ Medium

**Knowledge Points**：Binary tree + recursion (divide and conquer)

**Problem Description**  
Given a binary tree and two nodes `p` and `q`, find their lowest common ancestor (a node can be its own ancestor).

**💡 Hint**：If p and q are on different sides, the current node is the answer; if they are on the same side, recurse into that side.

**Approach**  
Recursion: return the current node if it is null or equals p/q. Recurse into both subtrees; if both return non-null, p and q are on different sides and the current node is the answer; otherwise return the non-null side.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：Pure recursion without libraries: `root == p or root == q` compares node objects; `left or right` returns the non-null side.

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

> 📖 **C++ Code Notes**：`!root || root == p || root == q` short-circuits; when both recursive results exist, the current node is the LCA; `l ? l : r` returns the non-null side.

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

> 📖 **C Code Notes**：The recursive function returns `struct TreeNode*`; `&&`/`||`/`?:` combine the checks; no extra library needed.

**Complexity**：Time O(n), space O(tree height).


## ✅ Today's Checklist

- [ ] Write Validate Binary Search Tree independently (use long long / ±inf for boundaries)
- [ ] Understand the return-value semantics of the LCA recursion; write Lowest Common Ancestor independently
- [ ] Review: what is the relationship between inorder traversal and BST?

## 🔮 Preview for Tomorrow

Tomorrow: backtracking — the choose-explore-undo template for permutations, combinations and subsets.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
