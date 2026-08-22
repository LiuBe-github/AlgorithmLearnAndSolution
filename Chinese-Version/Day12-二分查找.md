# Day 12 · 二分查找（含进阶）

> 📅 **今日主题**：二分查找（含进阶）

> 二分是「边界条件」的艺术：今天先把标准模板的循环条件、中点取法抠清楚，再学旋转数组（一半有序的性质）与寻找中位数（二分划分点）两个进阶。第 3 题是全手册唯一困难题，量力而行。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 1 题、中等 1 题、困难 1 题

---

## 第10步 · 二分查找（含进阶）

🎯 **本步目标**：抠清二分边界条件；掌握「二分性」思维——二分不只用于有序数组。

📖 **先修要求**：第二步（排序）。

📚 **核心知识**：① 二分模板：while (l <= r)，mid = l + (r-l)/2，按比较结果收缩区间；边界写错是二分最常见的错误。② 二分性：只要数据具备「一侧满足、一侧不满足」的性质（不一定有序），就能二分，如旋转数组、答案区间、划分位置。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《二分查找》（标准模板）——把循环条件、中点取法、区间收缩三个细节一次抠清楚。模板不牢，后面全垮。
2. 再学《搜索旋转排序数组》（二分变形）——每次二分后必有一半是有序的，判断 target 落在哪个半区。学会利用「部分有序」进行二分。
3. 最后学《寻找两个正序数组的中位数》（二分划分）——不是找数，而是二分「分割位置」，使左半最大值 ≤ 右半最小值。二分思维的巅峰，也是本手册唯一的三星题。

---

## 📝 今日题目

### 37. 二分查找（LeetCode 704）⭐ 简单

**考察知识点**：二分查找

**题目描述**  
给定一个 n 个元素有序的（升序）整型数组 `nums` 和一个目标值 `target`，写一个函数搜索 `nums` 中的 target，如果目标值存在返回下标，否则返回 -1。

**💡 思路提示**：每次排除一半区间，注意循环条件（<=）与中点的写法。

**解题思路**  
经典二分：`while left <= right`，每次比较中间值收缩区间。注意边界条件是核心考点。

**参考代码**

**Python 3**

```python
def search(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

> 📖 **Python 3 代码解析**：`(left + right) // 2` 整数除法取中；`while left <= right` 循环条件（闭区间）；三种分支收缩。



**C++**

```cpp
int search(vector<int>& nums, int target) {
    int l = 0, r = nums.size() - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

> 📖 **C++ 代码解析**：`mid = l + (r - l) / 2` 防止 `(l+r)` 整数溢出；`<=` 闭区间写法与 `l = mid + 1` 配套；无库。



**C**

```c
int search(int* nums, int numsSize, int target) {
    int l = 0, r = numsSize - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

> 📖 **C 代码解析**：同 C++；`numsSize` 由参数传入；返回 `-1` 表示未找到。



**复杂度**：时间 O(log n)，空间 O(1)。

---
### 38. 搜索旋转排序数组（LeetCode 33）⭐ 中等

**考察知识点**：二分查找（旋转数组）

**题目描述**  
整数数组 `nums` 按升序排列，数组中的值互不相同。在传递给函数之前，`nums` 在预先未知的某个下标 k 上进行了旋转。请你在旋转后的数组中搜索 target，若存在返回下标，否则返回 -1。要求 O(log n) 时间。

**💡 思路提示**：每次二分后必有一半有序：判断 target 是否落在有序半区，决定向哪边收缩。

**解题思路**  
二分变形：每次取中点后，必有一半是有序的。判断 target 是否落在有序半区，决定向哪边收缩。

**参考代码**

**Python 3**

```python
def search(nums, target):
    left, right = 0, len(nums) - 1
    while left <= right:
        mid = (left + right) // 2
        if nums[mid] == target:
            return mid
        if nums[left] <= nums[mid]:              # 左半有序
            if nums[left] <= target < nums[mid]:
                right = mid - 1
            else:
                left = mid + 1
        else:                                    # 右半有序
            if nums[mid] < target <= nums[right]:
                left = mid + 1
            else:
                right = mid - 1
    return -1
```

> 📖 **Python 3 代码解析**：`//` 取整；`nums[left] <= nums[mid]` 判断左半是否有序；链式比较 `nums[left] <= target < nums[mid]` 一次判断区间归属。



**C++**

```cpp
int search(vector<int>& nums, int target) {
    int l = 0, r = nums.size() - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        if (nums[l] <= nums[mid]) {              // 左半有序
            if (nums[l] <= target && target < nums[mid]) r = mid - 1;
            else l = mid + 1;
        } else {                                 // 右半有序
            if (nums[mid] < target && target <= nums[r]) l = mid + 1;
            else r = mid - 1;
        }
    }
    return -1;
}
```

> 📖 **C++ 代码解析**：`nums[l] <= nums[mid]` 判断有序半区；`&&` 组合区间判断；`mid = l + (r - l) / 2` 防溢出写法。



**C**

```c
int search(int* nums, int numsSize, int target) {
    int l = 0, r = numsSize - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        if (nums[l] <= nums[mid]) {
            if (nums[l] <= target && target < nums[mid]) r = mid - 1;
            else l = mid + 1;
        } else {
            if (nums[mid] < target && target <= nums[r]) l = mid + 1;
            else r = mid - 1;
        }
    }
    return -1;
}
```

> 📖 **C 代码解析**：同 C++ 二分逻辑；利用旋转数组「必有一半有序」的性质收缩区间。



**复杂度**：时间 O(log n)，空间 O(1)。

---
### 39. 寻找两个正序数组的中位数（LeetCode 4）⭐⭐ 困难

**考察知识点**：二分查找（数组划分）

**题目描述**  
给定两个大小分别为 m 和 n 的正序（从小到大）数组 `nums1` 和 `nums2`。请你找出并返回这两个正序数组的中位数，要求算法的时间复杂度为 O(log (m+n))。

**💡 思路提示**：在较短的数组上二分「划分点」，使左半最大值 ≤ 右半最小值，再按奇偶取中位数。

**解题思路**  
在较短的数组上二分划分点 `i`，则 `j = (m+n+1)//2 - i`。保证 `nums1[i-1] <= nums2[j]` 且 `nums2[j-1] <= nums1[i]` 即为正确划分，再根据奇偶取边界最大值/最小值。

**参考代码**

**Python 3**

```python
def findMedianSortedArrays(nums1, nums2):
    if len(nums1) > len(nums2):
        nums1, nums2 = nums2, nums1
    m, n = len(nums1), len(nums2)
    lo, hi = 0, m
    while lo <= hi:
        i = (lo + hi) // 2
        j = (m + n + 1) // 2 - i
        l1 = nums1[i - 1] if i > 0 else float('-inf')
        r1 = nums1[i] if i < m else float('inf')
        l2 = nums2[j - 1] if j > 0 else float('-inf')
        r2 = nums2[j] if j < n else float('inf')
        if l1 <= r2 and l2 <= r1:
            if (m + n) % 2 == 0:
                return (max(l1, l2) + min(r1, r2)) / 2
            return max(l1, l2)
        elif l1 > r2:
            hi = i - 1
        else:
            lo = i + 1
```

> 📖 **Python 3 代码解析**：`float('-inf')` / `float('inf')` 作哨兵边界（处理越界下标）；`max(l1, l2)` / `min(r1, r2)` 取划分两侧极值；`(m + n) % 2` 判断奇偶。



**C++**

```cpp
#include <climits>
#include <algorithm>

double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
    if (nums1.size() > nums2.size()) swap(nums1, nums2);
    int m = nums1.size(), n = nums2.size();
    int lo = 0, hi = m;
    while (lo <= hi) {
        int i = (lo + hi) / 2;
        int j = (m + n + 1) / 2 - i;
        int l1 = i > 0 ? nums1[i - 1] : INT_MIN;
        int r1 = i < m ? nums1[i] : INT_MAX;
        int l2 = j > 0 ? nums2[j - 1] : INT_MIN;
        int r2 = j < n ? nums2[j] : INT_MAX;
        if (l1 <= r2 && l2 <= r1) {
            if ((m + n) % 2 == 0)
                return (max(l1, l2) + min(r1, r2)) / 2.0;
            return max(l1, l2);
        } else if (l1 > r2) hi = i - 1;
        else lo = i + 1;
    }
    return 0.0;
}
```

> 📖 **C++ 代码解析**：`INT_MIN` / `INT_MAX`（climits 头）作无穷边界；`swap(nums1, nums2)` 保证在较短数组上二分；`max/min` 组合。



**C**

```c
#include <limits.h>

double findMedianSortedArrays(int* nums1, int nums1Size,
                              int* nums2, int nums2Size) {
    int m = nums1Size, n = nums2Size;
    if (m > n) {                        // 保证在较短数组上二分
        int* tmp = nums1; nums1 = nums2; nums2 = tmp;
        int t = m; m = n; n = t;
    }
    int lo = 0, hi = m;
    while (lo <= hi) {
        int i = (lo + hi) / 2;
        int j = (m + n + 1) / 2 - i;
        int l1 = i > 0 ? nums1[i - 1] : INT_MIN;
        int r1 = i < m ? nums1[i] : INT_MAX;
        int l2 = j > 0 ? nums2[j - 1] : INT_MIN;
        int r2 = j < n ? nums2[j] : INT_MAX;
        if (l1 <= r2 && l2 <= r1) {
            int maxL = l1 > l2 ? l1 : l2;
            if ((m + n) % 2 == 0) {
                int minR = r1 < r2 ? r1 : r2;
                return (maxL + minR) / 2.0;
            }
            return maxL;
        } else if (l1 > r2) hi = i - 1;
        else lo = i + 1;
    }
    return 0.0;
}
```

> 📖 **C 代码解析**：`INT_MIN` / `INT_MAX` 来自 limits.h；交换用指针变量 `tmp`（不真正移动数组）；`(maxL + minR) / 2.0` 用浮点除法得中位数。



**复杂度**：时间 O(log min(m, n))，空间 O(1)。

---
## ✅ 今日自测清单

- [ ] 能默写二分模板并说清 while(l<=r) 与 l=mid+1 的配套关系
- [ ] 独立写出《搜索旋转排序数组》
- [ ] 理解中位数题「二分划分点使左半最大值 ≤ 右半最小值」的思路

## 🔮 明日预告

明天进入图论：DFS 连通块、多源 BFS、拓扑排序环检测三大件。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
