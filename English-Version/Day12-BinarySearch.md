# Day 12 · Binary Search (Including Advanced)

> 📅 **Today's Topic**：Binary Search (Including Advanced)

> Binary search is the art of boundary conditions: today first nail the standard template (loop condition, midpoint formula), then learn Search in Rotated Sorted Array (one half is always sorted) and Median of Two Sorted Arrays (binary search on the partition point). Problem 3 is the only Hard problem in the manual — do your best.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 1 / Medium 1 / Hard 1

---

## Step 10 · Binary Search (Including Advanced)

🎯 **Goal**：Nail the binary search boundary conditions; master "binary-searchability" thinking — binary search is not only for sorted arrays.

📖 **Prerequisites**：Step 2 (sorting).

📚 **Core Knowledge**：① Binary search template: while (l <= r), mid = l + (r-l)/2, shrink the interval by the comparison result; boundary mistakes are the most common binary search errors. ② Binary-searchability: as long as the data has a "one side satisfies, the other does not" property (not necessarily sorted), you can binary search — e.g., rotated arrays, answer ranges, partition positions.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Binary Search (standard template) — nail the loop condition, midpoint formula and interval shrinking in one go. A shaky template ruins everything downstream.
2. Then Search in Rotated Sorted Array (binary search variant) — after each midpoint, one half is guaranteed sorted; decide which half target falls in. Learn to binary search on "partially sorted" data.
3. Finally, Median of Two Sorted Arrays (binary search on the partition) — instead of searching for a number, binary search the "split position" so that max(left) ≤ min(right). The peak of binary search thinking and the manual's only 3-star problem.

---

## 📝 Today's Problems

### 37. Binary Search（LeetCode 704）⭐ Easy

**Knowledge Points**：Binary search

**Problem Description**  
Given a sorted (ascending) integer array `nums` and a target value `target`, write a function to search for target; return its index if present, otherwise -1.

**💡 Hint**：Eliminate half the range each time; mind the loop condition and midpoint formula.

**Approach**  
Classic binary search: `while left <= right`, compare the middle and shrink the interval.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`(left + right) // 2` integer-divides for the midpoint; `while left <= right` is the closed-interval condition; three branches shrink.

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

> 📖 **C++ Code Notes**：`mid = l + (r - l) / 2` avoids `(l+r)` integer overflow; the `<=` closed interval pairs with `l = mid + 1`; no library.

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

> 📖 **C Code Notes**：Same as C++; `numsSize` comes from the parameter; returns `-1` when not found.

**Complexity**：Time O(log n), space O(1).

### 38. Search in Rotated Sorted Array（LeetCode 33）⭐ Medium

**Knowledge Points**：Binary search (rotated array)

**Problem Description**  
An integer array `nums` sorted ascending with distinct values is rotated at some unknown pivot k before being passed to your function. Search for target in O(log n) time; return its index or -1.

**💡 Hint**：After each midpoint, one half is guaranteed sorted — check which half target falls into.

**Approach**  
Binary search variant: after taking the midpoint, one half is always sorted. Decide which half target lies in by comparing with the sorted half.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`//` floors for the midpoint; `nums[left] <= nums[mid]` detects the sorted left half; chained comparison `nums[left] <= target < nums[mid]` checks the range in one expression.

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

> 📖 **C++ Code Notes**：`nums[l] <= nums[mid]` detects the sorted half; `&&` combines range checks; `mid = l + (r - l) / 2` avoids overflow.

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

> 📖 **C Code Notes**：Same binary-search logic as C++; exploits the property that "one half is always sorted" in a rotated array.

**Complexity**：Time O(log n), space O(1).

### 39. Median of Two Sorted Arrays（LeetCode 4）⭐ Hard

**Knowledge Points**：Binary search (array partition)

**Problem Description**  
Given two sorted arrays `nums1` (size m) and `nums2` (size n), return the median of the two sorted arrays, with a time complexity of O(log (m+n)).

**💡 Hint**：Binary search the split point on the shorter array so that max(left) ≤ min(right); then pick the median by parity.

**Approach**  
Binary search the partition index `i` on the shorter array; `j = (m+n+1)//2 - i`. A valid partition satisfies `nums1[i-1] <= nums2[j]` and `nums2[j-1] <= nums1[i]`; then take the boundary max/min by parity.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`float('-inf')` / `float('inf')` are sentinel boundaries (handling out-of-range indices); `max(l1, l2)` / `min(r1, r2)` take the extremes of the partition; `(m + n) % 2` checks parity.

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

> 📖 **C++ Code Notes**：`INT_MIN` / `INT_MAX` (in <climits>) are the infinite boundaries; `swap(nums1, nums2)` guarantees binary search on the shorter array; `max/min` combine.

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

> 📖 **C Code Notes**：`INT_MIN` / `INT_MAX` from limits.h; swapping uses pointer variables `tmp` (no real array move); `(maxL + minR) / 2.0` uses floating division for the median.

**Complexity**：Time O(log min(m, n)), space O(1).


## ✅ Today's Checklist

- [ ] Can write the binary search template and explain why while(l<=r) pairs with l=mid+1
- [ ] Write Search in Rotated Sorted Array independently
- [ ] Understand the median problem's idea: binary search the partition so that max(left) ≤ min(right)

## 🔮 Preview for Tomorrow

Tomorrow: graph theory — DFS connected components, multi-source BFS, and topological sort for cycle detection.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
