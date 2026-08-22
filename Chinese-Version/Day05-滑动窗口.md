# Day 05 · 滑动窗口（双指针进阶）

> 📅 **今日主题**：滑动窗口（双指针进阶）

> 滑动窗口是面试最高频的套路之一：右指针扩展、左指针收缩。今天只有 2 道题但都极重要：先学标准模板（无重复字符的最长子串），再挑战困难题最小覆盖子串（两个计数表 + 满足计数）。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 1 题、困难 1 题

---

## 第5步 · 滑动窗口（双指针进阶）

🎯 **本步目标**：掌握「窗口伸缩」模板，把子串/子数组类问题从 O(n²) 降到 O(n)。

📖 **先修要求**：第二步（双指针）。

📚 **核心知识**：① 滑动窗口 = 同向双指针 + 窗口状态维护：右指针扩展直到窗口满足（或不满足）条件，再移动左指针收缩，如此往复。② 配合计数表（数组/哈希）判断「窗口是否满足要求」。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《无重复字符的最长子串》（窗口入门）——右扩时如果字符重复就左缩，窗口永远保持「无重复」，答案在移动过程中取最大。这是最标准的窗口模板。
2. 再学《最小覆盖子串》（窗口进阶）——两个计数表 + 一个「已满足的需求数」：先让窗口覆盖目标，再收缩找最小。完整版的窗口伸缩，吃透后子串类问题基本通杀。

---

## 📝 今日题目

### 11. 无重复字符的最长子串（LeetCode 3）⭐⭐ 中等

**考察知识点**：滑动窗口 + 哈希集合

**题目描述**  
给定一个字符串 `s`，请你找出其中不含有重复字符的**最长子串**的长度。

**💡 思路提示**：窗口内维护字符出现情况，右指针扩展、左指针收缩；什么时候该收缩？

**解题思路**  
滑动窗口：右指针不断右扩，用集合记录窗口内字符；若出现重复，左指针右移并移除字符，直到窗口无重复。每次更新答案 `max(ans, right - left)`。

**参考代码**

**Python 3**

```python
def lengthOfLongestSubstring(s):
    seen = set()
    left = ans = 0
    for right, ch in enumerate(s):
        while ch in seen:              # 收缩窗口
            seen.remove(s[left])
            left += 1
        seen.add(ch)
        ans = max(ans, right - left + 1)
    return ans
```

> 📖 **Python 3 代码解析**：`set()` 集合支持 O(1) 的 `add`（添加）与 `remove`（删除）；`while ch in seen` 判断重复并收缩窗口。



**C++**

```cpp
#include <string>
#include <algorithm>
using namespace std;

int lengthOfLongestSubstring(string s) {
    int seen[128] = {0};
    int left = 0, ans = 0;
    for (int right = 0; right < (int)s.size(); right++) {
        seen[s[right]]++;
        while (seen[s[right]] > 1) {
            seen[s[left]]--;
            left++;
        }
        ans = max(ans, right - left + 1);
    }
    return ans;
}
```

> 📖 **C++ 代码解析**：`string` 标准字符串类型；`s.size()` 取长度；`int seen[128]` 用数组做字符计数（ASCII 128 个）；`max(a, b)` 更新答案。



**C**

```c
int lengthOfLongestSubstring(char* s) {
    int seen[128] = {0};
    int left = 0, ans = 0;
    for (int right = 0; s[right]; right++) {
        seen[(unsigned char)s[right]]++;
        while (seen[(unsigned char)s[right]] > 1) {
            seen[(unsigned char)s[left]]--;
            left++;
        }
        int len = right - left + 1;
        if (len > ans) ans = len;
    }
    return ans;
}
```

> 📖 **C 代码解析**：`char*` 是 C 字符串，以 `\0` 结尾作遍历终止条件；`(unsigned char)` 强制转换防止负字符下标越界；`seen[128]` 计数数组。



**复杂度**：时间 O(n)，空间 O(字符集大小)。

---
### 14. 最小覆盖子串（LeetCode 76）⭐⭐ 困难

**考察知识点**：滑动窗口 + 哈希计数

**题目描述**  
给你一个字符串 `s`、一个字符串 `t`，返回 `s` 中涵盖 `t` 所有字符的最小子串。如果 `s` 中不存在涵盖 `t` 所有字符的子串，则返回空字符串 `""`。

**💡 思路提示**：先让窗口覆盖目标，再尝试收缩找最小；用两个计数表判断「覆盖是否满足」。

**解题思路**  
滑动窗口 + 计数：用两个计数器统计需求与窗口内字符。右指针扩展窗口直至满足覆盖条件，然后左指针收缩寻找最小窗口。

**参考代码**

**Python 3**

```python
from collections import Counter, defaultdict

def minWindow(s, t):
    need = Counter(t)
    window = defaultdict(int)
    have, need_len = 0, len(need)
    left = 0
    ans = (0, float('inf'))
    for right, ch in enumerate(s):
        window[ch] += 1
        if ch in need and window[ch] == need[ch]:
            have += 1
        while have == need_len:          # 满足条件，收缩
            if right - left < ans[1] - ans[0]:
                ans = (left, right)
            left_ch = s[left]
            window[left_ch] -= 1
            if left_ch in need and window[left_ch] < need[left_ch]:
                have -= 1
            left += 1
    return s[ans[0]:ans[1] + 1] if ans[1] != float('inf') else ""
```

> 📖 **Python 3 代码解析**：`collections.Counter(t)` 统计 t 中字符频次（字典子类）；`collections.defaultdict(int)` 是缺省值为 0 的字典，直接 `window[ch] += 1` 不会 KeyError；`float('inf')` 表示正无穷作初始答案；切片 `s[a:b]` 截取子串。



**C++**

```cpp
#include <string>
#include <climits>
using namespace std;

string minWindow(string s, string t) {
    int need[128] = {0}, have[128] = {0};
    int needCnt = 0;
    for (char c : t)
        if (need[c]++ == 0) needCnt++;
    int left = 0, matched = 0, bestL = -1, bestLen = INT_MAX;
    for (int right = 0; right < (int)s.size(); right++) {
        have[s[right]]++;
        if (need[s[right]] > 0 && have[s[right]] == need[s[right]]) matched++;
        while (matched == needCnt) {
            if (right - left + 1 < bestLen) {
                bestLen = right - left + 1;
                bestL = left;
            }
            have[s[left]]--;
            if (need[s[left]] > 0 && have[s[left]] < need[s[left]]) matched--;
            left++;
        }
    }
    return bestL == -1 ? "" : s.substr(bestL, bestLen);
}
```

> 📖 **C++ 代码解析**：`INT_MAX`（climits 头）作无穷大初始值；`int need[128]` 双计数数组；`s.substr(pos, len)` 提取子串；`string` 支持 `==` 比较与 `""` 空串。



**C**

```c
#include <string.h>
#include <stdlib.h>
#include <limits.h>

char* minWindow(char* s, char* t) {
    int need[128] = {0}, have[128] = {0};
    int needCnt = 0;
    for (int i = 0; t[i]; i++)
        if (need[(unsigned char)t[i]]++ == 0) needCnt++;
    int left = 0, matched = 0, bestL = -1, bestLen = INT_MAX;
    int n = strlen(s);
    for (int right = 0; right < n; right++) {
        unsigned char c = s[right];
        have[c]++;
        if (need[c] > 0 && have[c] == need[c]) matched++;
        while (matched == needCnt) {
            int len = right - left + 1;
            if (len < bestLen) { bestLen = len; bestL = left; }
            unsigned char lc = s[left];
            have[lc]--;
            if (need[lc] > 0 && have[lc] < need[lc]) matched--;
            left++;
        }
    }
    if (bestL == -1) return "";
    char* res = (char*)malloc(bestLen + 1);
    strncpy(res, s + bestL, bestLen);
    res[bestLen] = '\0';
    return res;
}
```

> 📖 **C 代码解析**：`strlen`（string.h）求字符串长度；`strncpy(res, s + bestL, bestLen)` 拷贝指定长度字符（不自动补 `\0`，需手动 `res[bestLen] = '\0'`）；`malloc` 分配结果；`INT_MAX` 来自 limits.h。



**复杂度**：时间 O(n + m)，空间 O(字符集大小)。

---
## ✅ 今日自测清单

- [ ] 背下并理解滑动窗口模板（右扩-收缩-更新）
- [ ] 独立写出《无重复字符的最长子串》
- [ ] 能解释最小覆盖子串中 have/need 计数的含义

## 🔮 明日预告

明天进入递归与二叉树：递归是「算法的心脏」，后续回溯、DP 都建立在它之上。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
