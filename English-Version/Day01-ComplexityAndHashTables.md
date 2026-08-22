# Day 01 · Complexity Analysis + Arrays & Hash Tables

> 📅 **Today's Topic**：Complexity Analysis + Arrays & Hash Tables

> Algorithm learning starts from the foundation: learn to evaluate solutions with Big-O notation, master arrays and hash tables, and understand the core idea that runs through the whole field — trading space for time. Today's 4 problems all revolve around hash tables, from easy to hard: first feel the power of hashing, and finally tackle "in-place hashing".

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 2 / Medium 1 / Hard 1

---

## Step 1 · Complexity Analysis + Arrays & Hash Tables

🎯 **Goal**：Learn to evaluate algorithms with Big-O notation; master the two foundational structures (arrays & hash tables); understand "trading space for time".

📖 **Prerequisites**：None. You only need to write basic loops and functions — this is the only step with no prerequisites.

📚 **Core Knowledge**：① Time/space complexity: ignore running seconds, look at how runtime and memory grow as n grows, drop constants and lower-order terms to get O(1), O(log n), O(n), O(n²). ② Arrays: contiguous memory, O(1) random access by index. ③ Hash tables: map a key to a slot via a hash function for O(1) average lookup, at the cost of extra space — that is "trading space for time".

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Two Sum (hash table intro) — turn the O(n²) nested loop into O(n) "scan and look up": store every number you have seen in a hash table and only ask "what is the missing difference". This is the first lesson in space-time trade-off and 90% of hash table usage.
2. Then Move Zeroes (the seed of two pointers) — a "slow pointer" marks where the next non-zero element should go while a fast pointer scans. Rearranging an array in place is the basic move behind countless later problems.
3. Next, Longest Consecutive Sequence (hash set) — deduplicate with a set and check "is the next number present" in O(1); only expand from sequence starts, and feel the power of hash-based lookup.
4. Finally, First Missing Positive (in-place hashing) — instead of allocating a hash table, use the array itself (put x at index x-1). This is a deep understanding of "the array as a hash table" and the first hard problem of the manual.

---

## 📝 Today's Problems

### 1. Two Sum（LeetCode 1）⭐ Easy

**Knowledge Points**：Hash table (array + hash mapping)

**Problem Description**  
Given an array of integers `nums` and an integer target `target`, return indices of the two numbers that **add up to target**. Each input has exactly one solution, and you may not use the same element twice.

**💡 Hint**：Can you trade space for time? Remember every number you have seen and only ask: how much is missing?

**Approach**  
Scan once with a hash table recording "value → index". For each element `nums[i]`, check whether `target - nums[i]` is already in the table; if so, return both indices immediately.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`enumerate(nums)` yields the index and value together; the dict `d` IS a hash table — `target - x in d` is an O(1) key lookup, and `d[x] = i` records "value → index".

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

> 📖 **C++ Code Notes**：`unordered_map` (hash table) provides O(1) `count()` membership checks and `[]` writes; `vector<int>` is a dynamic array; `nums.size()` returns the element count; the brace `{}` initializer list directly builds the returned array.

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

> 📖 **C Code Notes**：`malloc` (stdlib.h) allocates memory on the heap and returns an `int*`; `*returnSize` passes the result length back through a pointer parameter; `NULL` is the null pointer.

**Complexity**：Time O(n), space O(n).

### 12. Move Zeroes（LeetCode 283）⭐ Easy

**Knowledge Points**：Two pointers (fast-slow pointers)

**Problem Description**  
Given an array `nums`, move all `0`s to the end while preserving the relative order of non-zero elements (in place).

**💡 Hint**：A fast pointer finds non-zero elements and a slow pointer marks where to place them — swap in place.

**Approach**  
Fast-slow pointers: `slow` points to where the next non-zero element should go; scan with `fast`, swapping each non-zero element forward.

**Reference Code**

**Python 3**
```python
def moveZeroes(nums):
    slow = 0
    for fast in range(len(nums)):
        if nums[fast] != 0:
            nums[slow], nums[fast] = nums[fast], nums[slow]
            slow += 1

```

> 📖 **Python 3 Code Notes**：Multiple assignment `nums[slow], nums[fast] = nums[fast], nums[slow]` swaps in one step; no temporary variable needed.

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

> 📖 **C++ Code Notes**：`swap(nums[slow++], nums[fast])` swaps the two elements and advances slow; the `vector<int>&` reference parameter modifies in place.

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

> 📖 **C Code Notes**：Manual three-step swap (`t = a; a = b; b = t`); `numsSize` comes from the caller because C cannot infer the length from a bare array.

**Complexity**：Time O(n), space O(1).

### 3. Longest Consecutive Sequence（LeetCode 128）⭐ Medium

**Knowledge Points**：Hash set (O(1) lookup)

**Problem Description**  
Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence (elements do not need to be adjacent in the original array).

**💡 Hint**：A consecutive sequence only cares about its start and end — what structure can check "is the next number present" in O(1)?

**Approach**  
Deduplicate with a hash set. Only extend from "sequence starts" (elements whose `x - 1` is not in the set), guaranteeing every sequence is scanned exactly once.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`set(nums)` builds a set from the list and deduplicates automatically; `x - 1 not in s` and `cur + 1 in s` are both O(1) set membership checks — that is why the algorithm runs in O(n).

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

> 📖 **C++ Code Notes**：`unordered_set<int> s(nums.begin(), nums.end())` constructs a hash set from an iterator range (dedup + O(1) lookup); `s.count(x)` returns whether x is present.

**C**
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

> 📖 **C Code Notes**：C has no built-in hash table, so this version sorts with `qsort` and scans linearly; `NULL` and pointer arrays are used for parameters; the sorting approach runs in O(n log n).

**Complexity**：Time O(n), space O(n); the C version is O(n log n).

### 4. First Missing Positive（LeetCode 41）⭐ Hard

**Knowledge Points**：Array (in-place hashing)

**Problem Description**  
Given an unsorted integer array `nums`, return the smallest **missing positive integer**. The algorithm must run in O(n) time and use only constant extra space.

**💡 Hint**：The answer must lie between 1 and n+1; can you put every number "back" into its own index?

**Approach**  
In-place hashing: place every positive integer `x` (with `1 <= x <= n`) at index `x - 1`. Then scan for the first index where `nums[i] != i + 1`; if all are in place, the answer is `n + 1`.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：Multiple assignment `a, b = b, a` performs the swap; `range(n)` generates 0..n-1; `nums[nums[i] - 1]` uses the element value as an index to implement "in-place hashing".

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

> 📖 **C++ Code Notes**：`swap(a, b)` (in <algorithm>) swaps two values; `nums.size()` gets the length; the core is a while loop that puts every number at index `x-1`.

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

> 📖 **C Code Notes**：Swaps are done manually with a temporary variable `t`; `nums[nums[i] - 1]` uses a value as an index — a normal C idiom, but save the value being overwritten first.

**Complexity**：Time O(n), space O(1).


## ✅ Today's Checklist

- [ ] Can explain what O(1)/O(n)/O(n²) mean, and explain why Two Sum drops from O(n²) to O(n)
- [ ] Write Two Sum and Move Zeroes independently without peeking at the answer
- [ ] Understand "in-place hashing": why First Missing Positive treats the array as a hash table

## 🔮 Preview for Tomorrow

Tomorrow's topic is Sorting + Two Pointers, which builds on today's arrays and complexity knowledge to reduce O(n²) brute force to O(n).

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
