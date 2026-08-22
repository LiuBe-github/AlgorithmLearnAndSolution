# Day 06 · Recursion & Binary Trees (Part 1): Recursion Basics & Tree Traversal

> 📅 **Today's Topic**：Recursion & Binary Trees (Part 1): Recursion Basics & Tree Traversal

> Today we formally learn the three elements of recursion (termination condition / recursive call / per-level logic), and practice on binary trees: Maximum Depth (the recursion starter), Inorder Traversal (recursion vs. iterative stack), Level-order Traversal (BFS + queue). Complete the first 3 problems today; the last 2 continue tomorrow.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 2 / Medium 1

---

## Step 6 · Recursion & Binary Trees

🎯 **Goal**：Master the three elements of recursion; traverse binary trees recursively and iteratively (with a stack); understand binary search trees.

📖 **Prerequisites**：Step 4 (stack: iterative traversal relies on it).

📚 **Core Knowledge**：① Three elements of recursion: termination condition, recursive call, per-level logic. ② Tree traversal: preorder/inorder/postorder (DFS) and level order (BFS). ③ Binary search tree (BST): left subtree < root < right subtree; inorder traversal yields a sorted sequence.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Maximum Depth of Binary Tree (recursion starter) — an empty tree returns 0, otherwise 1 + max(depth of left, depth of right). Three lines of code teach you how to write and think about recursion.
2. Then Binary Tree Inorder Traversal (recursion vs iteration) — the recursive version is intuitive; the iterative version uses a stack to simulate "go left all the way", showing how the system call stack is replaced by an explicit stack.
3. Then Binary Tree Level Order Traversal (BFS + queue) — record the queue length before each level and pop only that many nodes. This is the template for all "per-level / per-minute spread" problems and will be reused in Step 11.

---

## 📝 Today's Problems

### 20. Maximum Depth of Binary Tree（LeetCode 104）⭐ Easy

**Knowledge Points**：Binary tree + recursion

**Problem Description**  
Given the root of a binary tree, return its maximum depth (the number of nodes along the longest path from the root to the farthest leaf).

**💡 Hint**：Tree height = 1 + max(left height, right height), with an empty node at 0.

**Approach**  
Recursion: `depth = 1 + max(depth(left), depth(right))`, empty node returns 0.

**Reference Code**

**Python 3**
```python
def maxDepth(root):
    if not root:
        return 0
    return 1 + max(maxDepth(root.left), maxDepth(root.right))

```

> 📖 **Python 3 Code Notes**：Pure recursion: `not root` detects the empty node and returns 0; `max(a, b)` takes the deeper subtree; the recursion stack is managed by the interpreter.

**C++**
```cpp
int maxDepth(TreeNode* root) {
    if (!root) return 0;
    return 1 + max(maxDepth(root->left), maxDepth(root->right));
}

```

> 📖 **C++ Code Notes**：`!root` checks the null pointer; `max(...)` compares the two recursive results; the call stack is the recursion stack.

**C**
```c
int maxDepth(struct TreeNode* root) {
    if (!root) return 0;
    int l = maxDepth(root->left);
    int r = maxDepth(root->right);
    return (l > r ? l : r) + 1;
}

```

> 📖 **C Code Notes**：C recursion: store left/right depths in locals `l`/`r` first, then `l > r ? l : r`; no library dependency.

**Complexity**：Time O(n), space O(tree height).

### 19. Binary Tree Inorder Traversal（LeetCode 94）⭐ Easy

**Knowledge Points**：Binary tree + stack (iterative traversal)

**Problem Description**  
Given the root of a binary tree, return the **inorder traversal** (left-root-right) of its node values.

**💡 Hint**：Recursion is left-root-right; iteration uses a stack to simulate "go left all the way".

**Approach**  
Recursion is most intuitive; iteration uses a stack: push left all the way, pop and visit, then move to the right subtree.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：The list `stack` simulates the recursion stack; `cur = cur.left` pushes left all the way; `stack.pop()` pops for visiting; the loop condition `cur or stack` checks both states.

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

> 📖 **C++ Code Notes**：`vector<TreeNode*>` stores node pointers as the stack; `push_back/back()/pop_back` simulate push/peek/pop; `res.push_back(cur->val)` records the inorder value.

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

> 📖 **C Code Notes**：`malloc` pre-allocates the result and stack arrays (size 10000 covers the problem scale); `struct TreeNode**` is a pointer array as the stack; `--top` pops.

**Complexity**：Time O(n), space O(n) (worst case, tree height).

### 23. Binary Tree Level Order Traversal（LeetCode 102）⭐ Medium

**Knowledge Points**：Binary tree + queue (BFS level order)

**Problem Description**  
Given the root of a binary tree, return the **level order traversal** of its nodes' values (i.e., from left to right, level by level).

**💡 Hint**：BFS with a queue; record the queue length before each level and pop only that many nodes.

**Approach**  
BFS + queue. Before each round, record the queue size `size` and pop exactly `size` nodes to form one level, enqueueing the next level's nodes.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`collections.deque` is a double-ended queue: `deque([root])` initializes, `popleft()` dequeues from the left in O(1), `append` enqueues on the right; `len(q)` gives the current level's node count.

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

> 📖 **C++ Code Notes**：`std::queue<TreeNode*>` (in <queue>): `push` enqueues, `front()` peeks, `pop()` dequeues, `empty()` checks, `q.size()` gives the level size.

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

> 📖 **C Code Notes**：An array `q[10000]` with `head`/`tail` indices simulates a queue: `q[tail++] = node` enqueues, `q[head++]` dequeues; `malloc` allocates the result.

**Complexity**：Time O(n), space O(n).


## ✅ Today's Checklist

- [ ] Can describe any recursive function using the three elements
- [ ] Write Maximum Depth and the recursive inorder traversal independently
- [ ] Can explain the relationship between the recursive and iterative inorder (system stack vs explicit stack)

## 🔮 Preview for Tomorrow

Tomorrow completes Step 6: Validate Binary Search Tree (range constraints) and Lowest Common Ancestor (divide-and-conquer recursion).

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
