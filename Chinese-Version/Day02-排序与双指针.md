# Day 02 · 排序 + 双指针

> 📅 **今日主题**：排序 + 双指针

> 「排序让相邻信息可用」是算法的常用起手式。今天学习相向双指针：两个指针从两端向中间夹逼，配合排序解决求和类与容器类问题。重点是理解三数之和的去重技巧，以及盛水容器中「为什么移动较矮的一边」。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 3 题

---

## 第2步 · 排序 + 双指针

🎯 **本步目标**：理解「排序是很多问题的第一步」；掌握相向双指针与去重技巧，把 O(n²) 暴力降到 O(n)。

📖 **先修要求**：第一步（数组、复杂度）。

📚 **核心知识**：① 排序（O(n log n)）：把无序变有序后，「相邻元素」就携带了可用信息，很多问题迎刃而解。② 双指针：两个指针从两端向中间夹逼（相向），或一快一慢同向移动（同向），把双重循环降为单次扫描。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《合并区间》（排序 + 一次扫描）——排序后区间自动按起点排好，只需维护当前右端点即可完成合并。学会「排序让相邻信息可用」这一招。
2. 再学《三数之和》（排序 + 相向双指针）——固定第一个数，剩下的就是两数之和；排序 + 双指针把 O(n³) 降到 O(n²)，同时学习最常考的去重技巧（跳过相同元素）。
3. 然后学《盛最多水的容器》（相向双指针）——每次移动「较矮」的一边，为什么移动高的一边容量只会更小？把这个为什么想透，双指针就真正入门了。

---

## 📝 今日题目

### 5. 合并区间（LeetCode 56）⭐ 中等

**考察知识点**：排序 + 数组（区间合并）

**题目描述**  
以数组 `intervals` 表示若干个区间的集合，其中单个区间为 `[start, end]`。请你合并所有重叠的区间，并返回一个不重叠的区间数组。

**💡 思路提示**：重叠判断的前提是区间有序，先排序，再贪心地逐个合并。

**解题思路**  
按区间起点排序。维护当前合并区间的右端点，若新区间起点 ≤ 当前右端点则合并（更新右端点取 max），否则把当前区间加入结果并开始新区间。

**参考代码**

**Python 3**

```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0])
    res = []
    for l, r in intervals:
        if not res or l > res[-1][1]:
            res.append([l, r])
        else:
            res[-1][1] = max(res[-1][1], r)
    return res
```

> 📖 **Python 3 代码解析**：`intervals.sort(key=lambda x: x[0])` 指定排序键：`lambda` 匿名函数取每个区间的首元素；`res[-1]` 取结果列表最后一个元素（合并目标）。



**C++**

```cpp
#include <vector>
#include <algorithm>
using namespace std;

vector<vector<int>> merge(vector<vector<int>>& intervals) {
    sort(intervals.begin(), intervals.end());
    vector<vector<int>> res;
    for (auto& iv : intervals) {
        if (res.empty() || iv[0] > res.back()[1])
            res.push_back(iv);
        else
            res.back()[1] = max(res.back()[1], iv[1]);
    }
    return res;
}
```

> 📖 **C++ 代码解析**：`sort` 默认按区间第一维排序（`vector` 支持字典序比较）；`res.back()` 取末尾元素；`max(a, b)` 取较大值更新右端点。



**C**

```c
#include <stdlib.h>

int cmp(const void* a, const void* b) {
    int* x = *(int**)a;
    int* y = *(int**)b;
    if (x[0] != y[0]) return x[0] - y[0];
    return x[1] - y[1];
}

int** merge(int** intervals, int intervalsSize, int* intervalsColSize,
            int* returnSize, int** returnColumnSizes) {
    qsort(intervals, intervalsSize, sizeof(int*), cmp);
    int** res = (int**)malloc(sizeof(int*) * intervalsSize);
    *returnColumnSizes = (int*)malloc(sizeof(int) * intervalsSize);
    int cnt = 0;
    for (int i = 0; i < intervalsSize; i++) {
        if (cnt == 0 || intervals[i][0] > res[cnt - 1][1]) {
            int* t = (int*)malloc(2 * sizeof(int));
            t[0] = intervals[i][0];
            t[1] = intervals[i][1];
            res[cnt] = t;
            (*returnColumnSizes)[cnt] = 2;
            cnt++;
        } else if (intervals[i][1] > res[cnt - 1][1]) {
            res[cnt - 1][1] = intervals[i][1];
        }
    }
    *returnSize = cnt;
    return res;
}
```

> 📖 **C 代码解析**：`qsort` 对 `int**` 排序，`cmp` 用 `*(int**)a` 解引用取出区间数组再比较首元素；`malloc` 分配结果行与列尺寸数组。



**复杂度**：时间 O(n log n)（排序主导），空间 O(n)。

---
### 2. 三数之和（LeetCode 15）⭐ 中等

**考察知识点**：排序 + 双指针

**题目描述**  
给你一个整数数组 `nums`，判断是否存在三元组 `[nums[i], nums[j], nums[k]]` 满足 `i != j、i != k 且 j != k`，同时还满足 `nums[i] + nums[j] + nums[k] == 0`。返回所有和为 0 且**不重复**的三元组。

**💡 思路提示**：先固定一个数，问题就退化成两数之和；排序后双指针可行，别忘了跳过重复元素。

**解题思路**  
排序 + 双指针。先排序，固定第一个数 `nums[i]`，再用左右双指针在剩余区间找两个数使和为 `-nums[i]`。注意通过跳过重复元素来去重。

**参考代码**

**Python 3**

```python
def threeSum(nums):
    nums.sort()
    res = []
    n = len(nums)
    for i in range(n - 2):
        if i > 0 and nums[i] == nums[i - 1]:   # 跳过重复
            continue
        left, right = i + 1, n - 1
        while left < right:
            s = nums[i] + nums[left] + nums[right]
            if s == 0:
                res.append([nums[i], nums[left], nums[right]])
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                left += 1
                right -= 1
            elif s < 0:
                left += 1
            else:
                right -= 1
    return res
```

> 📖 **Python 3 代码解析**：`nums.sort()` 原地升序排序；`res.append([...])` 向结果列表追加三元组；列表 `res` 动态扩容，无需手动管理内存。



**C++**

```cpp
#include <vector>
#include <algorithm>
using namespace std;

vector<vector<int>> threeSum(vector<int>& nums) {
    sort(nums.begin(), nums.end());
    vector<vector<int>> res;
    int n = nums.size();
    for (int i = 0; i < n - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;   // 去重
        int l = i + 1, r = n - 1;
        while (l < r) {
            int s = nums[i] + nums[l] + nums[r];
            if (s == 0) {
                res.push_back({nums[i], nums[l], nums[r]});
                while (l < r && nums[l] == nums[l + 1]) l++;
                while (l < r && nums[r] == nums[r - 1]) r--;
                l++; r--;
            } else if (s < 0) l++;
            else r--;
        }
    }
    return res;
}
```

> 📖 **C++ 代码解析**：`sort(nums.begin(), nums.end())` 对迭代器区间升序排序（algorithm 头）；`vector<vector<int>>` 是二维动态数组；`push_back` 尾部追加元素。



**C**

```c
#include <stdlib.h>

int cmp(const void* a, const void* b) { return *(int*)a - *(int*)b; }

int** threeSum(int* nums, int numsSize, int* returnSize, int** returnColumnSizes) {
    qsort(nums, numsSize, sizeof(int), cmp);
    int** res = (int**)malloc(sizeof(int*) * numsSize * numsSize);
    *returnColumnSizes = (int*)malloc(sizeof(int) * numsSize * numsSize);
    int cnt = 0;
    for (int i = 0; i < numsSize - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) continue;
        int l = i + 1, r = numsSize - 1;
        while (l < r) {
            int s = nums[i] + nums[l] + nums[r];
            if (s == 0) {
                int* t = (int*)malloc(3 * sizeof(int));
                t[0] = nums[i]; t[1] = nums[l]; t[2] = nums[r];
                res[cnt] = t;
                (*returnColumnSizes)[cnt] = 3;
                cnt++;
                while (l < r && nums[l] == nums[l + 1]) l++;
                while (l < r && nums[r] == nums[r - 1]) r--;
                l++; r--;
            } else if (s < 0) l++;
            else r--;
        }
    }
    *returnSize = cnt;
    return res;
}
```

> 📖 **C 代码解析**：`qsort`（stdlib.h）用比较函数 `cmp` 对数组排序，cmp 返回正/负/零表示大小；`malloc` 动态分配二维结果数组；`int**` 表示「指向指针数组的指针」即二维数组。



**复杂度**：时间 O(n²)，空间 O(1)（不计答案）。

---
### 13. 盛最多水的容器（LeetCode 11）⭐ 中等

**考察知识点**：双指针（相向移动）

**题目描述**  
给定长度为 n 的整数数组 `height`，其中每条垂直线的高度为 `height[i]`。找出其中两条线使其与 x 轴共同构成的容器可以容纳最多的水。

**💡 思路提示**：容量由「短板」决定；移动较矮的一边，容量才可能变大。

**解题思路**  
相向双指针：初始左右指针在两端，容量 = `min(height[l], height[r]) * (r - l)`。每次移动较矮的一边（因为移动高的一边容量只可能更小），更新最大值。

**参考代码**

**Python 3**

```python
def maxArea(height):
    l, r = 0, len(height) - 1
    ans = 0
    while l < r:
        area = min(height[l], height[r]) * (r - l)
        ans = max(ans, area)
        if height[l] < height[r]:
            l += 1
        else:
            r -= 1
    return ans
```

> 📖 **Python 3 代码解析**：`min(height[l], height[r])` 取两柱较矮者（容量由短板决定）；`max(ans, area)` 更新最大值；无外部库。



**C++**

```cpp
int maxArea(vector<int>& h) {
    int l = 0, r = h.size() - 1, ans = 0;
    while (l < r) {
        ans = max(ans, min(h[l], h[r]) * (r - l));
        if (h[l] < h[r]) l++;
        else r--;
    }
    return ans;
}
```

> 📖 **C++ 代码解析**：`min` / `max` 来自 algorithm 头；`h.size()` 取长度；`r - l` 是两柱距离。



**C**

```c
int maxArea(int* h, int hSize) {
    int l = 0, r = hSize - 1, ans = 0;
    while (l < r) {
        int area = (h[l] < h[r] ? h[l] : h[r]) * (r - l);
        if (area > ans) ans = area;
        if (h[l] < h[r]) l++;
        else r--;
    }
    return ans;
}
```

> 📖 **C 代码解析**：用三元运算符 `h[l] < h[r] ? h[l] : h[r]` 代替 min（C 标准库无 min/max 宏）；`hSize` 参数传入数组长度。



**复杂度**：时间 O(n)，空间 O(1)。

---
## ✅ 今日自测清单

- [ ] 能解释为什么排序后三数之和可以用双指针 O(n²) 完成
- [ ] 独立写出《合并区间》与《三数之和》（含去重）
- [ ] 能说明盛最多水的容器中移动高边只会更差

## 🔮 明日预告

明天进入链表专题：学会指针操作、虚拟头节点与快慢指针，为后续树与图打基础。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
