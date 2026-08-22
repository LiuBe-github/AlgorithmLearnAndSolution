# Day 02 · Sorting + Two Pointers

> 📅 **Today's Topic**：Sorting + Two Pointers

> "Sorting makes adjacent information usable" is a common opening move. Today we learn opposite-direction two pointers: two pointers squeeze from both ends, combined with sorting to solve sum-type and container-type problems. Key focus: deduplication in 3Sum, and why the container problem moves the shorter side.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 3

---

## Step 2 · Sorting + Two Pointers

🎯 **Goal**：Understand that "sorting is the first step of many problems"; master opposite-direction two pointers and deduplication, reducing O(n²) brute force to O(n).

📖 **Prerequisites**：Step 1 (arrays, complexity).

📚 **Core Knowledge**：① Sorting (O(n log n)): once order is imposed, "adjacent elements" carry usable information and many problems become trivial. ② Two pointers: two pointers squeeze from both ends toward the middle (opposite direction), or move together one fast and one slow (same direction), turning double loops into a single scan.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Merge Intervals (sort + single scan) — after sorting, intervals are ordered by start point, so one pass maintaining the current right endpoint completes the merge. Learn the trick "sorting makes adjacent information usable".
2. Then 3Sum (sort + opposite two pointers) — fix the first number and the rest becomes Two Sum; sorting + two pointers reduce O(n³) to O(n²), while learning the most frequently tested deduplication skill (skip equal elements).
3. Then Container With Most Water (opposite two pointers) — move the shorter side each time; why can moving the taller side only make the area smaller? Think this through and two pointers truly click.

---

## 📝 Today's Problems

### 5. Merge Intervals（LeetCode 56）⭐ Medium

**Knowledge Points**：Sorting + array (interval merging)

**Problem Description**  
Given an array of intervals `intervals` where `intervals[i] = [start, end]`, merge all overlapping intervals and return an array of the non-overlapping intervals.

**💡 Hint**：Detecting overlaps needs ordered intervals — sort first, then merge greedily.

**Approach**  
Sort by interval start. Maintain the right endpoint of the current merged interval: if the next interval's start ≤ current right, merge (take max of the rights); otherwise push the current interval and start a new one.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`intervals.sort(key=lambda x: x[0])` sets the sort key with a `lambda` anonymous function taking each interval's first element; `res[-1]` gets the last element of the result list (the merge target).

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

> 📖 **C++ Code Notes**：`sort` sorts by the first dimension by default (vectors compare lexicographically); `res.back()` gets the last element; `max(a, b)` updates the right endpoint.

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

> 📖 **C Code Notes**：`qsort` sorts `int**`, with `cmp` dereferencing via `*(int**)a` to compare the first elements; `malloc` allocates the result rows and the column-size array.

**Complexity**：Time O(n log n) (sorting dominates), space O(n).

### 2. 3Sum（LeetCode 15）⭐ Medium

**Knowledge Points**：Sorting + two pointers

**Problem Description**  
Given an integer array `nums`, return all triplets `[nums[i], nums[j], nums[k]]` such that `i != j, i != k, j != k` and `nums[i] + nums[j] + nums[k] == 0`. The solution set must not contain **duplicate** triplets.

**💡 Hint**：Fix one number first and the problem degrades to Two Sum; after sorting, two pointers become possible — and do not forget to skip duplicates.

**Approach**  
Sort first, fix `nums[i]`, then use opposite-direction two pointers over the remaining range to find two numbers summing to `-nums[i]`. Skip duplicate elements to deduplicate.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`nums.sort()` sorts in place in ascending order; `res.append([...])` appends a triplet to the result list; the list resizes automatically with no manual memory management.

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

> 📖 **C++ Code Notes**：`sort(nums.begin(), nums.end())` sorts an iterator range ascending (in <algorithm>); `vector<vector<int>>` is a 2D dynamic array; `push_back` appends at the back.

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

> 📖 **C Code Notes**：`qsort` (stdlib.h) sorts the array with a comparator `cmp` returning positive/negative/zero; `malloc` allocates the 2D result array; `int**` means "a pointer to an array of pointers", i.e., a 2D array.

**Complexity**：Time O(n²), space O(1) (excluding the answer).

### 13. Container With Most Water（LeetCode 11）⭐ Medium

**Knowledge Points**：Two pointers (opposite direction)

**Problem Description**  
Given an integer array `height` of length n, where each line has height `height[i]`, find two lines that together with the x-axis form a container holding the most water.

**💡 Hint**：Capacity is decided by the shorter side; which side should you move to possibly make it bigger?

**Approach**  
Opposite two pointers: start at both ends; capacity = `min(height[l], height[r]) * (r - l)`. Always move the shorter side (moving the taller side can only shrink capacity), updating the maximum.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`min(height[l], height[r])` takes the shorter line (the bottleneck); `max(ans, area)` updates the maximum; no external library.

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

> 📖 **C++ Code Notes**：`min`/`max` come from <algorithm>; `h.size()` gets the length; `r - l` is the distance between the two lines.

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

> 📖 **C Code Notes**：Use the ternary `h[l] < h[r] ? h[l] : h[r]` instead of min (C has no min/max macro in the standard library); `hSize` is passed as a parameter.

**Complexity**：Time O(n), space O(1).


## ✅ Today's Checklist

- [ ] Can explain why 3Sum with sorting + two pointers runs in O(n²)
- [ ] Write Merge Intervals and 3Sum (with deduplication) independently
- [ ] Can explain why moving the taller side in Container With Most Water can only make the area worse

## 🔮 Preview for Tomorrow

Tomorrow: linked lists — pointer manipulation, dummy head nodes, and fast-slow pointers.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
