# Day 01 · 复杂度分析 + 数组与哈希表

> 📅 **今日主题**：复杂度分析 + 数组与哈希表

> 算法学习从「地基」开始：先学会用大 O 记号评价算法好坏，再掌握数组与哈希表两大基础结构，并理解贯穿整个算法生涯的核心思想——空间换时间。今天 4 道题全部围绕哈希表展开，由易到难：先感受哈希表的威力，最后挑战「原地哈希」。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 2 题、中等 1 题、困难 1 题

---

## 第1步 · 复杂度分析 + 数组与哈希表

🎯 **本步目标**：学会用大 O 记号评价算法好坏；掌握数组与哈希表两大基础结构；理解「空间换时间」。

📖 **先修要求**：无。会写最基本的循环和函数即可，这是唯一不需要前置知识的一步。

📚 **核心知识**：① 时间复杂度/空间复杂度：不看运行秒数，看 n 增大时运行时间与内存的增长趋势，忽略常数与低阶项，得到 O(1)、O(log n)、O(n)、O(n²) 等表达。② 数组：连续内存、按下标 O(1) 随机访问。③ 哈希表：用哈希函数把「键」映射到存储位置，实现 O(1) 平均查找，代价是需要额外空间——这就是「空间换时间」。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《两数之和》（哈希表入门）——暴力的 O(n²) 双层循环改成「边遍历边查表」的 O(n)：把见过的数记进哈希表，每次只问「还差多少」。这是空间换时间的第一课，也是哈希表 90% 的用途。
2. 再学《移动零》（双指针萌芽）——一个「慢指针」指向非零元素该放的位置，快指针扫描。原地整理数组的动作，是后续海量双指针题目的基础。
3. 然后学《最长连续序列》（哈希集合）——用集合去重并在 O(1) 内判断「下一个数在不在」，只从序列起点扩展，体会查找类问题的哈希解法。
4. 最后学《缺失的第一个正数》（原地哈希）——不额外开哈希表，把数组本身当哈希表用（x 放到下标 x-1），是对「数组即哈希」的深度理解，也是本题单第一个硬核进阶题。

---

## 📝 今日题目

### 1. 两数之和（LeetCode 1）⭐ 简单

**考察知识点**：哈希表（数组 + 哈希映射）

**题目描述**  
给定一个整数数组 `nums` 和一个整数目标值 `target`，请在数组中找出**和为目标值**的两个整数，并返回它们的数组下标（每个输入只对应一个答案，不能重复使用同一元素）。

**💡 思路提示**：能不能用空间换时间？把见过的数记下来，每次只问自己：还差多少？

**解题思路**  
遍历数组，用哈希表记录「值 → 下标」。对每个元素 `nums[i]`，查找 `target - nums[i]` 是否已在哈希表中，若在则直接返回两个下标。一次遍历即可完成。

**参考代码**

**Python 3**

```python
def twoSum(nums, target):
    d = {}
    for i, x in enumerate(nums):
        if target - x in d:
            return [d[target - x], i]
        d[x] = i
    return []
```

> 📖 **Python 3 代码解析**：`enumerate(nums)` 同时取出「下标 i 与值 x」；字典 `d` 就是哈希表，`target - x in d` 是 O(1) 键查询，`d[x] = i` 记录「值 → 下标」。



**C++**

```cpp
#include <vector>
#include <unordered_map>
using namespace std;

vector<int> twoSum(vector<int>& nums, int target) {
    unordered_map<int, int> d;
    for (int i = 0; i < (int)nums.size(); i++) {
        if (d.count(target - nums[i]))
            return {d[target - nums[i]], i};
        d[nums[i]] = i;
    }
    return {};
}
```

> 📖 **C++ 代码解析**：`unordered_map`（哈希表）提供 O(1) 的 `count()` 键存在判断与 `[]` 写入；`vector<int>` 是动态数组；`nums.size()` 返回元素个数；花括号 `{}` 初始化列表直接构造返回数组。



**C**

```c
#include <stdlib.h>

int* twoSum(int* nums, int numsSize, int target, int* returnSize) {
    int* res = (int*)malloc(2 * sizeof(int));
    for (int i = 0; i < numsSize; i++) {
        for (int j = i + 1; j < numsSize; j++) {
            if (nums[i] + nums[j] == target) {
                res[0] = i;
                res[1] = j;
                *returnSize = 2;
                return res;
            }
        }
    }
    *returnSize = 0;
    return NULL;
}
```

> 📖 **C 代码解析**：`malloc`（stdlib.h）在堆上申请内存，返回 `int*`；`*returnSize` 通过指针参数把结果长度回传给调用方；`NULL` 表示空指针。



**复杂度**：时间 O(n)，空间 O(n)。

---
### 12. 移动零（LeetCode 283）⭐ 简单

**考察知识点**：双指针（快慢指针）

**题目描述**  
给定一个数组 `nums`，编写一个函数将所有 `0` 移动到数组的末尾，同时保持非零元素的相对顺序（原地操作）。

**💡 思路提示**：快指针找非零元素，慢指针指向下一个放置位置，原地交换即可。

**解题思路**  
快慢指针：`slow` 指向下一个非零元素应放的位置，遍历数组把非零元素依次前移，最后把剩余位置填 0。

**参考代码**

**Python 3**

```python
def moveZeroes(nums):
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1
```

> 📖 **Python 3 代码解析**：多变量赋值 `nums[slow], nums[fast] = nums[fast], nums[slow]` 一步完成交换；无需临时变量。



**C++**

```cpp
void moveZeroes(vector<int>& nums) {
    int slow = 0;
    for (int fast = 0; fast < (int)nums.size(); fast++) {
        if (nums[fast] != 0)
            swap(nums[slow++], nums[fast]);
    }
}
```

> 📖 **C++ 代码解析**：`swap(nums[slow++], nums[fast])`：交换两元素并把 slow 后移；`vector<int>&` 引用参数实现原地修改。



**C**

```c
void moveZeroes(int* nums, int numsSize) {
    int slow = 0;
    for (int fast = 0; fast < numsSize; fast++) {
        if (nums[fast] != 0) {
            int t = nums[slow];
            nums[slow] = nums[fast];
            nums[fast] = t;
            slow++;
        }
    }
}
```

> 📖 **C 代码解析**：手动三步交换（`t = a; a = b; b = t`）；`numsSize` 由调用方传入，C 函数无法从裸数组得知长度。



**复杂度**：时间 O(n)，空间 O(1)。

---
### 3. 最长连续序列（LeetCode 128）⭐ 中等

**考察知识点**：哈希集合（O(1) 查找）

**题目描述**  
给定一个未排序的整数数组 `nums`，找出数字连续的最长序列（不要求序列元素在原数组中连续）的长度。

**💡 思路提示**：连续序列只需关心起点和终点——用什么结构能在 O(1) 判断「下一个数在不在」？

**解题思路**  
用哈希集合去重。只对「序列起点」元素（即 `x - 1` 不在集合中的 `x`）开始向后扩展计数，保证每个序列只被扫描一次。

**参考代码**

**Python 3**

```python
def longestConsecutive(nums):
    s = set(nums)
    best = 0
    for x in s:
        if x - 1 not in s:          # 只从起点开始
            cur = x
            length = 1
            while cur + 1 in s:
                cur += 1
                length += 1
            best = max(best, length)
    return best
```

> 📖 **Python 3 代码解析**：`set(nums)` 由列表构造集合并自动去重；`x - 1 not in s` 与 `cur + 1 in s` 都是集合的 O(1) 成员判断，这正是本算法能 O(n) 的原因。



**C++**

```cpp
#include <vector>
#include <unordered_set>
#include <algorithm>
using namespace std;

int longestConsecutive(vector<int>& nums) {
    unordered_set<int> s(nums.begin(), nums.end());
    int best = 0;
    for (int x : s) {
        if (s.count(x - 1)) continue;      // 只从序列起点扩展
        int cur = x, len = 1;
        while (s.count(cur + 1)) { cur++; len++; }
        best = max(best, len);
    }
    return best;
}
```

> 📖 **C++ 代码解析**：`unordered_set<int> s(nums.begin(), nums.end())` 用迭代器区间构造哈希集合（去重 + O(1) 查询）；`s.count(x)` 返回成员出现次数（0 或 1）。



**C**（C 无内置哈希表，用排序 + 扫描的等价做法）

```c
#include <stdlib.h>

int cmp(const void* a, const void* b) { return *(int*)a - *(int*)b; }

int longestConsecutive(int* nums, int numsSize) {
    if (numsSize == 0) return 0;
    qsort(nums, numsSize, sizeof(int), cmp);
    int best = 1, cur = 1;
    for (int i = 1; i < numsSize; i++) {
        if (nums[i] == nums[i - 1]) continue;          // 跳过重复
        if (nums[i] == nums[i - 1] + 1) {
            cur++;
            if (cur > best) best = cur;
        } else {
            cur = 1;
        }
    }
    return best;
}
```

> 📖 **C 代码解析**：C 无内置哈希表，改用 `qsort` 排序后线性扫描；`NULL` 与指针数组用于参数；排序法的时间复杂度为 O(n log n)。



**复杂度**：时间 O(n)，空间 O(n)；C 版为 O(n log n)。

---
### 4. 缺失的第一个正数（LeetCode 41）⭐⭐ 困难

**考察知识点**：数组（原地哈希）

**题目描述**  
给你一个未排序的整数数组 `nums`，请你找出其中**没有出现的最小的正整数**。要求时间复杂度 O(n) 且只使用常数级别额外空间。

**💡 思路提示**：答案一定落在 1 ~ n+1 之间；能不能把每个数「放回」它该在的下标位置？

**解题思路**  
原地哈希：把每个正整数 `x` 放到下标 `x - 1` 的位置上（`1 <= x <= n`）。然后扫描数组，第一个 `nums[i] != i + 1` 的位置对应的数就是答案；若全部就位则答案为 `n + 1`。

**参考代码**

**Python 3**

```python
def firstMissingPositive(nums):
    n = len(nums)
    for i in range(n):
        while 1 <= nums[i] <= n and nums[nums[i] - 1] != nums[i]:
            nums[nums[i] - 1], nums[i] = nums[i], nums[nums[i] - 1]
    for i in range(n):
        if nums[i] != i + 1:
            return i + 1
    return n + 1
```

> 📖 **Python 3 代码解析**：利用多重赋值 `a, b = b, a` 完成交换；`range(n)` 生成 0~n-1；`nums[nums[i] - 1]` 用元素值作为下标，实现「原地哈希」。



**C++**

```cpp
#include <vector>
#include <algorithm>
using namespace std;

int firstMissingPositive(vector<int>& nums) {
    int n = nums.size();
    for (int i = 0; i < n; i++) {
        while (nums[i] >= 1 && nums[i] <= n && nums[nums[i] - 1] != nums[i])
            swap(nums[nums[i] - 1], nums[i]);   // 归位
    }
    for (int i = 0; i < n; i++)
        if (nums[i] != i + 1) return i + 1;
    return n + 1;
}
```

> 📖 **C++ 代码解析**：`swap(a, b)`（algorithm 头）交换两变量的值；`nums.size()` 获取长度；核心是 while 循环把每个数放到下标 `x-1` 处。



**C**

```c
int firstMissingPositive(int* nums, int numsSize) {
    for (int i = 0; i < numsSize; i++) {
        while (nums[i] >= 1 && nums[i] <= numsSize &&
               nums[nums[i] - 1] != nums[i]) {
            int t = nums[nums[i] - 1];
            nums[nums[i] - 1] = nums[i];
            nums[i] = t;
        }
    }
    for (int i = 0; i < numsSize; i++)
        if (nums[i] != i + 1) return i + 1;
    return numsSize + 1;
}
```

> 📖 **C 代码解析**：交换需手动用临时变量 `t` 完成；`nums[nums[i] - 1]` 以值作下标是 C 数组的常规用法，注意先保存被覆盖的值。



**复杂度**：时间 O(n)，空间 O(1)。

---
## ✅ 今日自测清单

- [ ] 能说出 O(1)/O(n)/O(n²) 分别表示什么，并解释两数之和从 O(n²) 到 O(n) 的变化
- [ ] 不看答案，独立写出《两数之和》与《移动零》
- [ ] 理解「原地哈希」：为什么缺失的第一个正数能把数组当哈希表用

## 🔮 明日预告

明天的主题是「排序 + 双指针」，会用到今天的数组与复杂度知识，把 O(n²) 暴力降到 O(n)。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
