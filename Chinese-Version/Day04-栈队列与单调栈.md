# Day 04 · 栈、队列与单调栈

> 📅 **今日主题**：栈、队列与单调栈

> 栈（后进先出）与队列（先进先出）是两种「受限的数组」。今天从最经典的括号匹配入门，再到辅助栈（最小栈）、单调栈（每日温度），最后用接雨水检验单调栈的完整理解。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 1 题、中等 2 题、困难 1 题

---

## 第4步 · 栈、队列与单调栈

🎯 **本步目标**：理解 LIFO / FIFO 两种顺序语义；掌握辅助栈与单调栈两个重要变体。

📖 **先修要求**：第一步（数组）。

📚 **核心知识**：① 栈：后进先出（LIFO），只在一端操作；队列：先进先出（FIFO），一端入一端出；它们都是「受限的数组」。② 辅助栈：额外维护一个栈，同步记录额外信息（如当前最小值）。③ 单调栈：栈内元素保持单调（增/减），O(n) 内找到「下一个更大/更小元素」。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《有效的括号》（栈入门）——为什么括号匹配恰好是栈的经典场景？因为最近出现的左括号必须最先被配对，这正是 LIFO 的顺序语义。
2. 再学《最小栈》（辅助栈）——主栈正常进出，辅助栈同步压入「当前最小值」，getMin 变 O(1)。学会「一主一辅」的结构组合。
3. 然后学《每日温度》（单调栈第一次出场）——找右边第一个更大的元素：栈内按下标存温度递减序列，出栈时顺便算出答案，O(n) 解决。
4. 最后学《接雨水》（单调栈集大成）——每个凹槽的水量 = min(左右边界) − 槽底，单调栈帮你在 O(n) 内找到左右边界。吃透它，单调栈就毕业了。

---

## 📝 今日题目

### 15. 有效的括号（LeetCode 20）⭐ 简单

**考察知识点**：栈（后进先出）

**题目描述**  
给定一个只包括 `( ) { } [ ]` 的字符串 `s`，判断字符串是否有效：左括号必须用相同类型的右括号闭合，且按正确的顺序。

**💡 思路提示**：左括号入栈，右括号与栈顶配对；顺序错误或栈空即失败。

**解题思路**  
栈：遇左括号入栈，遇右括号检查栈顶是否匹配，匹配则弹出，否则无效。遍历结束后栈必须为空。

**参考代码**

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

> 📖 **Python 3 代码解析**：字典 `pairs = {')': '(', ...}` 建立右括号→左括号映射；`stack.append` 压栈、`stack.pop()` 弹栈并返回值；`not stack` 判断栈空。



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

> 📖 **C++ 代码解析**：用 `vector<char>` 模拟栈：`push_back` 入栈、`back()` 看栈顶、`pop_back()` 出栈、`empty()` 判空；`string` 字符遍历。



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

> 📖 **C 代码解析**：`char st[10000]` 定长数组 + `top` 指针模拟栈：`st[top++] = c` 入栈、`st[--top]` 出栈；`stdbool.h` 提供 `bool` 类型。



**复杂度**：时间 O(n)，空间 O(n)。

---
### 16. 最小栈（LeetCode 155）⭐ 中等

**考察知识点**：栈 + 辅助栈

**题目描述**  
设计一个支持 `push`、`pop`、`top` 操作，并能在**常数时间内**检索到最小元素的栈。

**💡 思路提示**：额外维护一个「当前最小值」栈，与主栈同步进出。

**解题思路**  
辅助栈法：维护一个 `min_stack`，每次 push 时压入「当前最小值」（`min(当前值, min_stack 栈顶)`），pop 时同步弹出。

**参考代码**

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

> 📖 **Python 3 代码解析**：列表 `stack`/`min_stack` 模拟双栈；`min(a, b)` 取较小值；`self.min_stack[-1]` 取辅助栈顶（当前最小值）。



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

> 📖 **C++ 代码解析**：两个 `vector<int>` 作主栈与最小栈；`mn.empty()` 判空，`mn.back()` 取栈顶；构造时 `mn.push_back(mn.empty() ? val : min(val, mn.back()))`。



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

> 📖 **C 代码解析**：`typedef struct` 定义结构体封装两个数组与栈顶；`?:` 三元取最小值；`malloc` 一次性申请两块栈空间。



**复杂度**：所有操作 O(1)，空间 O(n)。

---
### 17. 每日温度（LeetCode 739）⭐ 中等

**考察知识点**：单调栈（下一个更大元素）

**题目描述**  
给定一个整数数组 `temperatures`，请计算对于每一天，需要等多少天才能等到一个更高的温度；如果之后都不会升高，则用 0 代替。

**💡 思路提示**：找「右边第一个更大的元素」是单调栈的典型场景——栈里该存值还是下标？

**解题思路**  
单调递减栈：栈中存下标，保持栈内温度从底到顶递减。遍历时若当前温度高于栈顶下标对应温度，则弹出并计算天数差。

**参考代码**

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

> 📖 **Python 3 代码解析**：`enumerate(temperatures)` 同时取下标与温度；列表 `stack` 作单调递减栈（存下标）；`stack[-1]` 访问栈顶下标。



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

> 📖 **C++ 代码解析**：`vector<int> ans(n, 0)` 构造 n 个 0 的答案数组；`st.back()` 栈顶、`pop_back` 出栈；单调栈保证栈内温度从底到顶递减。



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

> 📖 **C 代码解析**：`calloc(tSize, sizeof(int))` 申请并清零内存（省去手动初始化 0）；`free` 释放；`int* st` 数组模拟栈。



**复杂度**：时间 O(n)，空间 O(n)。

---
### 18. 接雨水（LeetCode 42）⭐⭐ 困难

**考察知识点**：单调栈（凹槽积水）

**题目描述**  
给定 n 个非负整数表示每个宽度为 1 的柱子的高度图，计算按此排列的柱子，下雨之后能接多少雨水。

**💡 思路提示**：每个凹槽接水量 = 两侧较矮边界 − 槽底；单调栈能帮你找到左右边界。

**解题思路**  
单调栈：维护递减的柱子高度栈。遇到比栈顶高的柱子时弹出栈顶（作为凹槽底部），宽度 = `i - left - 1`，高度 = `min(左右边界) - 槽底`，累加即可。

**参考代码**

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

> 📖 **Python 3 代码解析**：列表 `stack` 存柱子下标（单调递减）；`stack.pop()` 弹出凹槽底部；`min(height[left], h)` 取两侧较矮边界。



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

> 📖 **C++ 代码解析**：`vector<int> st` 单调栈；`st.empty()` 判空、`st.back()` 取栈顶；`min(a, b)` 计算边界高度。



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

> 📖 **C 代码解析**：`malloc` 分配栈数组、`free` 释放；手动维护 `top` 指针；`h[left] < h[i] ? h[left] : h[i]` 三元取最小边界。



**复杂度**：时间 O(n)，空间 O(n)。

---
## ✅ 今日自测清单

- [ ] 能解释为什么括号匹配恰好用栈（LIFO 顺序语义）
- [ ] 独立写出《有效的括号》与《最小栈》
- [ ] 能说清单调栈如何 O(n) 找到下一个更大元素；接雨水能独立完成

## 🔮 明日预告

明天学习滑动窗口：同向双指针 + 窗口伸缩，把子串类问题降到 O(n)。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
