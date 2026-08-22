# Day 04 · Stacks, Queues & Monotonic Stacks

> 📅 **Today's Topic**：Stacks, Queues & Monotonic Stacks

> Stacks (LIFO) and queues (FIFO) are two kinds of "restricted arrays". Today we start with the most classic parentheses matching, move on to auxiliary stacks (Min Stack), monotonic stacks (Daily Temperatures), and finally verify your full understanding with Trapping Rain Water.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 1 / Medium 2 / Hard 1

---

## Step 4 · Stacks, Queues & Monotonic Stacks

🎯 **Goal**：Understand the LIFO / FIFO order semantics; master the auxiliary stack and the monotonic stack variants.

📖 **Prerequisites**：Step 1 (arrays).

📚 **Core Knowledge**：① Stack: last-in-first-out (LIFO), operations at one end; queue: first-in-first-out (FIFO), enqueue at one end and dequeue at the other; both are "restricted arrays". ② Auxiliary stack: maintain an extra stack that records additional information (e.g., the current minimum). ③ Monotonic stack: the stack stays monotonic (increasing/decreasing), finding the next greater/smaller element in O(n).

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Valid Parentheses (stack intro) — why is parentheses matching exactly the classic use of a stack? Because the most recently seen opening bracket must be matched first, which is precisely LIFO semantics.
2. Then Min Stack (auxiliary stack) — the main stack works normally while an auxiliary stack pushes the "current minimum"; getMin becomes O(1). Learn the one-main-one-auxiliary structure combination.
3. Then Daily Temperatures (monotonic stack debut) — find the next greater element to the right: keep indices in a decreasing stack, compute the answer on pop, all in O(n).
4. Finally, Trapping Rain Water (the peak of monotonic stacks) — each pit holds min(left boundary, right boundary) − pit bottom; a monotonic stack finds both boundaries in O(n). Master it and monotonic stacks are done.

---

## 📝 Today's Problems

### 15. Valid Parentheses（LeetCode 20）⭐ Easy

**Knowledge Points**：Stack (LIFO)

**Problem Description**  
Given a string `s` containing only `( ) { } [ ]`, determine whether it is valid: opening brackets must be closed by the same type in the correct order.

**💡 Hint**：Push opening brackets onto a stack and match closing brackets against the top — a wrong order or an empty stack fails immediately.

**Approach**  
Stack: push left brackets; on a right bracket, check it matches the top and pop; otherwise invalid. The stack must be empty at the end.

**Reference Code**

**Python 3**
```python
def isValid(s):
    stack = []
    pairs = {')': '(', ']': '[', '}': '{'}
    for ch in s:
        if ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
        else:
            stack.append(ch)
    return not stack

```

> 📖 **Python 3 Code Notes**：Dict `pairs = {')': '(', ...}` maps right brackets to left brackets; `stack.append` pushes and `stack.pop()` pops and returns; `not stack` checks emptiness.

**C++**
```cpp
#include <string>
#include <vector>
using namespace std;

bool isValid(string s) {
    vector<char> st;
    for (char c : s) {
        if (c == '(' || c == '[' || c == '{') {
            st.push_back(c);
        } else {
            if (st.empty()) return false;
            char top = st.back();
            if ((c == ')' && top != '(') ||
                (c == ']' && top != '[') ||
                (c == '}' && top != '{')) return false;
            st.pop_back();
        }
    }
    return st.empty();
}

```

> 📖 **C++ Code Notes**：Simulate the stack with `vector<char>`: `push_back` pushes, `back()` peeks, `pop_back()` pops, `empty()` checks; iterate over the `string`.

**C**
```c
#include <stdbool.h>

bool isValid(char* s) {
    char st[10000];
    int top = 0;
    for (int i = 0; s[i]; i++) {
        char c = s[i];
        if (c == '(' || c == '[' || c == '{') {
            st[top++] = c;
        } else {
            if (top == 0) return false;
            char t = st[--top];
            if ((c == ')' && t != '(') ||
                (c == ']' && t != '[') ||
                (c == '}' && t != '{')) return false;
        }
    }
    return top == 0;
}

```

> 📖 **C Code Notes**：A fixed array `char st[10000]` plus a `top` index simulates the stack: `st[top++] = c` pushes, `st[--top]` pops; `stdbool.h` provides `bool`.

**Complexity**：Time O(n), space O(n).

### 16. Min Stack（LeetCode 155）⭐ Medium

**Knowledge Points**：Stack + auxiliary stack

**Problem Description**  
Design a stack that supports `push`, `pop`, `top`, and retrieving the minimum element in **constant time**.

**💡 Hint**：Maintain a second "current minimum" stack that is pushed/popped in sync with the main stack.

**Approach**  
Auxiliary stack: on every push, push `min(value, top of min_stack)` onto the min stack; pop both together; getMin reads the min-stack top in O(1).

**Reference Code**

**Python 3**
```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val):
        self.stack.append(val)
        cur_min = val if not self.min_stack else min(val, self.min_stack[-1])
        self.min_stack.append(cur_min)

    def pop(self):
        self.stack.pop()
        self.min_stack.pop()

    def top(self):
        return self.stack[-1]

    def getMin(self):
        return self.min_stack[-1]

```

> 📖 **Python 3 Code Notes**：Lists `stack`/`min_stack` simulate two stacks; `min(a, b)` takes the smaller; `self.min_stack[-1]` reads the auxiliary top (the current minimum).

**C++**
```cpp
class MinStack {
public:
    vector<int> st, mn;
    void push(int val) {
        st.push_back(val);
        mn.push_back(mn.empty() ? val : min(val, mn.back()));
    }
    void pop() { st.pop_back(); mn.pop_back(); }
    int top() { return st.back(); }
    int getMin() { return mn.back(); }
};

```

> 📖 **C++ Code Notes**：Two `vector<int>` as the main and min stacks; `mn.empty()` checks emptiness, `mn.back()` peeks; on push: `mn.push_back(mn.empty() ? val : min(val, mn.back()))`.

**C**
```c
#include <stdlib.h>

typedef struct {
    int* st;
    int* mn;
    int top;
} MinStack;

MinStack* minStackCreate() {
    MinStack* m = (MinStack*)malloc(sizeof(MinStack));
    m->top = 0;
    m->st = (int*)malloc(10000 * sizeof(int));
    m->mn = (int*)malloc(10000 * sizeof(int));
    return m;
}
void minStackPush(MinStack* m, int val) {
    m->st[m->top] = val;
    if (m->top == 0) m->mn[m->top] = val;
    else m->mn[m->top] = val < m->mn[m->top - 1] ? val : m->mn[m->top - 1];
    m->top++;
}
void minStackPop(MinStack* m) { m->top--; }
int minStackTop(MinStack* m) { return m->st[m->top - 1]; }
int minStackGetMin(MinStack* m) { return m->mn[m->top - 1]; }

```

> 📖 **C Code Notes**：`typedef struct` wraps two arrays plus a top index; `?:` ternary takes the minimum; `malloc` allocates both stacks at once.

**Complexity**：All operations O(1), space O(n).

### 17. Daily Temperatures（LeetCode 739）⭐ Medium

**Knowledge Points**：Monotonic stack (next greater element)

**Problem Description**  
Given an array `temperatures`, for each day compute how many days you must wait until a warmer temperature; if it never gets warmer, use 0.

**💡 Hint**：Finding the "next greater element to the right" is the classic monotonic-stack scenario — should the stack store values or indices?

**Approach**  
Monotonic decreasing stack: store indices, keeping temperatures decreasing from bottom to top. When the current temperature is higher than the top's, pop and compute the day difference.

**Reference Code**

**Python 3**
```python
def dailyTemperatures(temperatures):
    n = len(temperatures)
    ans = [0] * n
    stack = []                        # 存下标，栈内温度递减
    for i, t in enumerate(temperatures):
        while stack and temperatures[stack[-1]] < t:
            j = stack.pop()
            ans[j] = i - j
        stack.append(i)
    return ans

```

> 📖 **Python 3 Code Notes**：`enumerate(temperatures)` yields index and temperature together; the list `stack` is the monotonic decreasing stack (storing indices); `stack[-1]` peeks at the top index.

**C++**
```cpp
vector<int> dailyTemperatures(vector<int>& t) {
    int n = t.size();
    vector<int> ans(n, 0), st;
    for (int i = 0; i < n; i++) {
        while (!st.empty() && t[st.back()] < t[i]) {
            ans[st.back()] = i - st.back();
            st.pop_back();
        }
        st.push_back(i);
    }
    return ans;
}

```

> 📖 **C++ Code Notes**：`vector<int> ans(n, 0)` builds an answer array of n zeros; `st.back()` peeks, `pop_back` pops; the monotonic stack keeps temperatures strictly decreasing.

**C**
```c
#include <stdlib.h>

int* dailyTemperatures(int* t, int tSize, int* returnSize) {
    int* ans = (int*)calloc(tSize, sizeof(int));
    int* st = (int*)malloc(tSize * sizeof(int));
    int top = 0;
    for (int i = 0; i < tSize; i++) {
        while (top > 0 && t[st[top - 1]] < t[i]) {
            ans[st[top - 1]] = i - st[top - 1];
            top--;
        }
        st[top++] = i;
    }
    *returnSize = tSize;
    free(st);
    return ans;
}

```

> 📖 **C Code Notes**：`calloc(tSize, sizeof(int))` allocates and zero-fills memory (no manual 0-init needed); `free` releases it; `int* st` array simulates the stack.

**Complexity**：Time O(n), space O(n).

### 18. Trapping Rain Water（LeetCode 42）⭐ Hard

**Knowledge Points**：Monotonic stack (water in pits)

**Problem Description**  
Given n non-negative integers representing an elevation map where each bar has width 1, compute how much water it can trap after rain.

**💡 Hint**：Each pit's water = min(left boundary, right boundary) − pit bottom; a monotonic stack helps you find both boundaries.

**Approach**  
Monotonic stack: maintain a decreasing stack of bar heights. When a taller bar appears, pop the top as the pit bottom; width = `i - left - 1`, height = `min(boundaries) - bottom`, and accumulate.

**Reference Code**

**Python 3**
```python
def trap(height):
    stack = []
    ans = 0
    for i, h in enumerate(height):
        while stack and height[stack[-1]] < h:
            bottom = stack.pop()
            if not stack:
                break
            left = stack[-1]
            width = i - left - 1
            ans += width * (min(height[left], h) - height[bottom])
        stack.append(i)
    return ans

```

> 📖 **Python 3 Code Notes**：The list `stack` stores bar indices (monotonic decreasing); `stack.pop()` pops the pit bottom; `min(height[left], h)` takes the shorter boundary.

**C++**
```cpp
int trap(vector<int>& h) {
    vector<int> st;
    int ans = 0;
    for (int i = 0; i < (int)h.size(); i++) {
        while (!st.empty() && h[st.back()] < h[i]) {
            int bottom = st.back();
            st.pop_back();
            if (st.empty()) break;
            int left = st.back();
            ans += (i - left - 1) * (min(h[left], h[i]) - h[bottom]);
        }
        st.push_back(i);
    }
    return ans;
}

```

> 📖 **C++ Code Notes**：`vector<int> st` monotonic stack; `st.empty()` / `st.back()` manage the top; `min(a, b)` computes the boundary height.

**C**
```c
#include <stdlib.h>

int trap(int* h, int hSize) {
    int* st = (int*)malloc(hSize * sizeof(int));
    int top = 0, ans = 0;
    for (int i = 0; i < hSize; i++) {
        while (top > 0 && h[st[top - 1]] < h[i]) {
            int bottom = st[--top];
            if (top == 0) break;
            int left = st[top - 1];
            int minH = h[left] < h[i] ? h[left] : h[i];
            ans += (i - left - 1) * (minH - h[bottom]);
        }
        st[top++] = i;
    }
    free(st);
    return ans;
}

```

> 📖 **C Code Notes**：`malloc` allocates the stack array, `free` releases it; maintain `top` manually; `h[left] < h[i] ? h[left] : h[i]` ternary takes the min boundary.

**Complexity**：Time O(n), space O(n).


## ✅ Today's Checklist

- [ ] Can explain why parentheses matching uses a stack (LIFO semantics)
- [ ] Write Valid Parentheses and Min Stack independently
- [ ] Can explain how a monotonic stack finds the next greater element in O(n); implement Trapping Rain Water

## 🔮 Preview for Tomorrow

Tomorrow: sliding window — same-direction two pointers + window expansion, reducing substring problems to O(n).

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
