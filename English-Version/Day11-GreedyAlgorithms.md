# Day 11 · Greedy Algorithms

> 📅 **Today's Topic**：Greedy Algorithms

> The core of greedy is whether "local optimum implies global optimum". Today's three classic models: Assign Cookies (sort + two-pointer matching), Jump Game (maintain the farthest reachable position), Gas Station (total gas + restart at the breakpoint). Remember: greedy is not always correct — when you cannot prove it, prefer DP.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 1 / Medium 2

---

## Step 9 · Greedy Algorithms

🎯 **Goal**：Understand "local optimum → global optimum"; judge whether a problem fits greedy and learn the common greedy patterns.

📖 **Prerequisites**：Step 2 (sorting: greedy often pairs with sorting).

📚 **Core Knowledge**：① Greedy = at every step make the choice that looks best right now, hoping it yields the global optimum. ② Key: you must be able to prove (or confidently assume) that local optimum implies global optimum; otherwise prefer dynamic programming. ③ Common patterns: sort and process in order, or maintain a "current best state" updated on the fly.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Assign Cookies (sort + greedy intro) — satisfy the smallest appetite first, using the smallest cookie that barely fits. Sort both arrays and match with two pointers: the simplest greedy.
2. Then Jump Game (maintain the farthest reach) — one scan keeps updating the farthest reachable position; fail when you cannot reach the current index. Understand greedy's "real-time best" thinking.
3. Then Gas Station (a greedy conclusion) — if the total gas is insufficient there is no solution; once the cumulative gas at some point goes negative, the start can only be after that point. A beautiful greedy conclusion and an interview favorite.

---

## 📝 Today's Problems

### 35. Assign Cookies（LeetCode 455）⭐ Easy

**Knowledge Points**：Greedy + sorting

**Problem Description**  
Assume you are a great parent giving cookies to your children. Each child i has a greed factor g[i], each cookie j has a size s[j], and each child gets at most one cookie. Maximize the number of satisfied children.

**💡 Hint**：Satisfy the smallest appetite first, using the smallest cookie that barely fits.

**Approach**  
Greedy: sort both arrays, match with two pointers from the smallest greed and smallest cookie; count when the cookie satisfies the child, otherwise move to a bigger cookie.

**Reference Code**

**Python 3**
```python
def findContentChildren(g, s):
    g.sort()
    s.sort()
    i = j = 0
    while i < len(g) and j < len(s):
        if s[j] >= g[i]:
            i += 1
        j += 1
    return i

```

> 📖 **Python 3 Code Notes**：`g.sort()` / `s.sort()` sort both arrays in place; two pointers `i` (child) and `j` (cookie); `s[j] >= g[i]` checks satisfaction.

**C++**
```cpp
int findContentChildren(vector<int>& g, vector<int>& s) {
    sort(g.begin(), g.end());
    sort(s.begin(), s.end());
    int i = 0, j = 0;
    while (i < (int)g.size() && j < (int)s.size()) {
        if (s[j] >= g[i]) i++;
        j++;
    }
    return i;
}

```

> 📖 **C++ Code Notes**：`sort(g.begin(), g.end())` sorts; two-pointer matching; `(int)` casts for size_t comparisons.

**C**
```c
#include <stdlib.h>

int cmp(const void* a, const void* b) { return *(int*)a - *(int*)b; }

int findContentChildren(int* g, int gSize, int* s, int sSize) {
    qsort(g, gSize, sizeof(int), cmp);
    qsort(s, sSize, sizeof(int), cmp);
    int i = 0, j = 0;
    while (i < gSize && j < sSize) {
        if (s[j] >= g[i]) i++;
        j++;
    }
    return i;
}

```

> 📖 **C Code Notes**：`qsort` sorts both arrays; the `cmp` comparator returns the difference; two-pointer `while (i < gSize && j < sSize)`.

**Complexity**：Time O(n log n + m log m), space O(1).

### 34. Jump Game（LeetCode 55）⭐ Medium

**Knowledge Points**：Greedy (farthest reachable)

**Problem Description**  
Given a non-negative integer array `nums`, you start at the first index, and each element is the maximum jump length from that position. Determine whether you can reach the last index.

**💡 Hint**：Maintain the farthest reachable position; if a step cannot be reached, the game is lost.

**Approach**  
Greedy: maintain `max_reach`; during the scan, if `i > max_reach` it is unreachable; otherwise update `max_reach = max(max_reach, i + nums[i])`.

**Reference Code**

**Python 3**
```python
def canJump(nums):
    max_reach = 0
    for i, jump in enumerate(nums):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + jump)
    return True

```

> 📖 **Python 3 Code Notes**：`enumerate(nums)` yields index and jump together; `max(max_reach, i + jump)` updates the farthest reach in real time; `i > max_reach` detects unreachability.

**C++**
```cpp
bool canJump(vector<int>& nums) {
    int maxReach = 0;
    for (int i = 0; i < (int)nums.size(); i++) {
        if (i > maxReach) return false;
        maxReach = max(maxReach, i + nums[i]);
    }
    return true;
}

```

> 📖 **C++ Code Notes**：`maxReach = max(maxReach, i + nums[i])`; `(int)nums.size()` casts to avoid unsigned-comparison warnings; no library.

**C**
```c
#include <stdbool.h>

bool canJump(int* nums, int numsSize) {
    int maxReach = 0;
    for (int i = 0; i < numsSize; i++) {
        if (i > maxReach) return false;
        if (i + nums[i] > maxReach) maxReach = i + nums[i];
    }
    return true;
}

```

> 📖 **C Code Notes**：`#include <stdbool.h>` provides bool; `if (i + nums[i] > maxReach)` hand-writes the max update; single scan.

**Complexity**：Time O(n), space O(1).

### 36. Gas Station（LeetCode 134）⭐ Medium

**Knowledge Points**：Greedy (circular feasibility)

**Problem Description**  
There are n gas stations on a circular route, station i has gas[i] and costs cost[i] to drive to station i+1. You start with an empty tank of unlimited capacity. Return the starting station index to complete the circuit, or -1.

**💡 Hint**：If the total gas is insufficient there is no solution; once the remaining gas turns negative, the start can only be after that point.

**Approach**  
Key conclusion: if the cumulative gas from the start turns negative at some point, the start is invalid and every station inside that segment is also invalid — restart from `i + 1` with zero balance. If the total is ≥ 0, a solution exists.

**Reference Code**

**Python 3**
```python
def canCompleteCircuit(gas, cost):
    total = cur = 0
    start = 0
    for i in range(len(gas)):
        cur += gas[i] - cost[i]
        total += gas[i] - cost[i]
        if cur < 0:
            start = i + 1
            cur = 0
    return start if total >= 0 else -1

```

> 📖 **Python 3 Code Notes**：`cur` accumulates the current remaining gas, `total` accumulates the whole trip; `cur < 0` resets the start; `total >= 0` checks overall feasibility.

**C++**
```cpp
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
    int total = 0, cur = 0, start = 0;
    for (int i = 0; i < (int)gas.size(); i++) {
        cur += gas[i] - cost[i];
        total += gas[i] - cost[i];
        if (cur < 0) { start = i + 1; cur = 0; }
    }
    return total >= 0 ? start : -1;
}

```

> 📖 **C++ Code Notes**：Two accumulators `total`/`cur`; `start = i + 1` updates the candidate start; the ternary `total >= 0 ? start : -1` returns.

**C**
```c
int canCompleteCircuit(int* gas, int gasSize, int* cost, int costSize) {
    int total = 0, cur = 0, start = 0;
    for (int i = 0; i < gasSize; i++) {
        cur += gas[i] - cost[i];
        total += gas[i] - cost[i];
        if (cur < 0) { start = i + 1; cur = 0; }
    }
    return total >= 0 ? start : -1;
}

```

> 📖 **C Code Notes**：Same logic as C++; `gasSize`/`costSize` come from the caller; `-1` means no solution.

**Complexity**：Time O(n), space O(1).


## ✅ Today's Checklist

- [ ] Can judge whether a problem fits greedy (and explain why the intuitive greedy for Coin Change can fail)
- [ ] Write Jump Game and Assign Cookies independently
- [ ] Understand Gas Station's conclusion: once the remaining gas goes negative, the start can only lie after that point

## 🔮 Preview for Tomorrow

Tomorrow: binary search — nail the boundary conditions, then two advanced variants: rotated array and median.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
