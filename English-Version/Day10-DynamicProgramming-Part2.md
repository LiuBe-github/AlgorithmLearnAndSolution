# Day 10 · Dynamic Programming (Part 2): Subsequences & 2D DP

> 📅 **Today's Topic**：Dynamic Programming (Part 2): Subsequences & 2D DP

> Today we conquer the advanced forms of DP: LIS with the O(n log n) greedy + binary search solution; LCS and Edit Distance are the 2D DP dual-string templates. Master these 3 and string DP is basically covered.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 3

---

## Step 8 · Dynamic Programming

🎯 **Goal**：Master the three-step routine "state definition → state transition → initialization"; recognize optimal-substructure problems; go from 1D to 2D DP and knapsack.

📖 **Prerequisites**：Step 6 (recursion).

📚 **Core Knowledge**：① Dynamic programming = decompose the problem into overlapping subproblems and use recurrence (table lookup) instead of repeated recursive calls. ② Three elements: state definition (what dp[i] means), state transition (how dp[i] is derived from smaller states), initialization (boundary values). ③ Key properties: optimal substructure, overlapping subproblems, and no aftereffect.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Then Longest Increasing Subsequence (subsequence DP) — the classic O(n²) transition; then advance to the O(n log n) "greedy + binary search" solution. Two solutions for one problem show how greedy and DP complement each other.
2. Then Longest Common Subsequence (first 2D DP) — dp[i][j] is the LCS of two prefixes, decided by whether the last characters are equal. This is the mother template of all dual-string DP.
3. Finally, Edit Distance (the peak of 2D DP) — insert, delete and replace correspond to three transition directions, and equal characters inherit the diagonal. Master it and string DP is mostly covered.

---

## 📝 Today's Problems

### 29. Longest Increasing Subsequence（LeetCode 300）⭐ Medium

**Knowledge Points**：Dynamic programming / greedy + binary search

**Problem Description**  
Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

**💡 Hint**：Maintain "the minimal ending value of an increasing subsequence of length i"; it is monotonic, so binary search works.

**Approach**  
Method 1: DP, `dp[i] = max(dp[j] + 1)` where `nums[j] < nums[i]`, O(n²). Method 2 (recommended): greedy + binary search maintaining a `tails` array (minimal ending value of length i), replacing with binary search, O(n log n).

**Reference Code**

**Python 3**
```python
def lengthOfLIS(nums):
    import bisect
    tails = []
    for x in nums:
        idx = bisect.bisect_left(tails, x)
        if idx == len(tails):
            tails.append(x)
        else:
            tails[idx] = x
    return len(tails)

```

> 📖 **Python 3 Code Notes**：`bisect.bisect_left(tails, x)` (bisect module) binary-searches the first position ≥ x in a sorted list and returns the index; `tails.append(x)` extends the subsequence.

**C++**
```cpp
#include <algorithm>

int lengthOfLIS(vector<int>& nums) {
    vector<int> tails;
    for (int x : nums) {
        auto it = lower_bound(tails.begin(), tails.end(), x);
        if (it == tails.end()) tails.push_back(x);
        else *it = x;
    }
    return tails.size();
}

```

> 📖 **C++ Code Notes**：`lower_bound(tails.begin(), tails.end(), x)` (in <algorithm>) returns an iterator to the first element ≥ x; `it == tails.end()` decides whether to append; `*it = x` replaces.

**C**
```c
#include <stdlib.h>

int lengthOfLIS(int* nums, int numsSize) {
    int* tails = (int*)malloc(numsSize * sizeof(int));
    int len = 0;
    for (int i = 0; i < numsSize; i++) {
        int l = 0, r = len;                 // 二分找第一个 >= nums[i] 的位置
        while (l < r) {
            int mid = (l + r) / 2;
            if (tails[mid] < nums[i]) l = mid + 1;
            else r = mid;
        }
        tails[l] = nums[i];
        if (l == len) len++;
    }
    free(tails);
    return len;
}

```

> 📖 **C Code Notes**：Hand-written binary search (C has no lower_bound): the `l < r` loop finds the first position ≥ `nums[i]`; `malloc/free` manage the tails array.

**Complexity**：Time O(n log n), space O(n).

### 30. Longest Common Subsequence（LeetCode 1143）⭐ Medium

**Knowledge Points**：Dynamic programming (2D)

**Problem Description**  
Given two strings `text1` and `text2`, return the length of their longest common subsequence; return 0 if none exists.

**💡 Hint**：dp[i][j] looks at the last characters: equal → +1, otherwise take the larger of the top/left states.

**Approach**  
2D DP: `dp[i][j]` is the LCS of `text1[:i]` and `text2[:j]`. If `text1[i-1] == text2[j-1]`, `dp[i][j] = dp[i-1][j-1] + 1`; otherwise `max(dp[i-1][j], dp[i][j-1])`.

**Reference Code**

**Python 3**
```python
def longestCommonSubsequence(text1, text2):
    m, n = len(text1), len(text2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if text1[i - 1] == text2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
    return dp[m][n]

```

> 📖 **Python 3 Code Notes**：2D list comprehension `[[0] * (n + 1) for _ in range(m + 1)]` builds an (m+1)×(n+1) DP table of zeros; `max(a, b)` takes the larger transition.

**C++**
```cpp
int longestCommonSubsequence(string text1, string text2) {
    int m = text1.size(), n = text2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1[i - 1] == text2[j - 1])
                dp[i][j] = dp[i - 1][j - 1] + 1;
            else
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1]);
        }
    }
    return dp[m][n];
}

```

> 📖 **C++ Code Notes**：`vector<vector<int>> dp(m+1, vector<int>(n+1, 0))` builds the 2D table; `text1[i-1]` indexes characters; `max` updates.

**C**
```c
#include <stdlib.h>
#include <string.h>

int longestCommonSubsequence(char* text1, char* text2) {
    int m = strlen(text1), n = strlen(text2);
    int* dp = (int*)calloc(n + 1, sizeof(int));
    for (int i = 1; i <= m; i++) {
        int prev = 0;                        // dp[i-1][j-1]
        for (int j = 1; j <= n; j++) {
            int tmp = dp[j];                 // dp[i-1][j]
            if (text1[i - 1] == text2[j - 1])
                dp[j] = prev + 1;
            else
                dp[j] = dp[j] > dp[j - 1] ? dp[j] : dp[j - 1];
            prev = tmp;
        }
    }
    return dp[n];
}

```

> 📖 **C Code Notes**：The C version uses a 1D rolling array: `calloc(n+1, sizeof(int))` zero-fills; the `prev` variable keeps `dp[i-1][j-1]` (the top-left value) from being overwritten; `strlen` gets lengths.

**Complexity**：Time O(mn), space O(mn) (C version rolls to O(n)).

### 32. Edit Distance（LeetCode 72）⭐ Medium

**Knowledge Points**：Dynamic programming (2D)

**Problem Description**  
Given two words `word1` and `word2`, return the minimum number of operations to convert word1 into word2. Allowed operations: insert a character, delete a character, replace a character.

**💡 Hint**：dp[i][j] transitions from three operations: insert, delete, replace (or inherit when characters are equal).

**Approach**  
2D DP: `dp[i][j]` is the min edit distance from `word1[:i]` to `word2[:j]`. Transitions: insert `dp[i][j-1]+1`, delete `dp[i-1][j]+1`, replace/inherit `dp[i-1][j-1]+(unequal?1:0)`.

**Reference Code**

**Python 3**
```python
def minDistance(word1, word2):
    m, n = len(word1), len(word2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    for i in range(m + 1):
        dp[i][0] = i
    for j in range(n + 1):
        dp[0][j] = j
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if word1[i - 1] == word2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            else:
                dp[i][j] = min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]) + 1
    return dp[m][n]

```

> 📖 **Python 3 Code Notes**：A 2D list builds the DP table; `min(a, b, c)` takes the minimum of multiple arguments; the three transitions map to insert `dp[i][j-1]`, delete `dp[i-1][j]`, replace `dp[i-1][j-1]`.

**C++**
```cpp
int minDistance(string word1, string word2) {
    int m = word1.size(), n = word2.size();
    vector<vector<int>> dp(m + 1, vector<int>(n + 1, 0));
    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1])
                dp[i][j] = dp[i - 1][j - 1];
            else
                dp[i][j] = min({dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1]}) + 1;
        }
    }
    return dp[m][n];
}

```

> 📖 **C++ Code Notes**：`min({a, b, c})` uses an initializer_list (needs C++11); `vector<vector<int>>` is the 2D table; `word1[i-1] == word2[j-1]` checks character equality.

**C**
```c
#include <stdlib.h>
#include <string.h>

int minDistance(char* word1, char* word2) {
    int m = strlen(word1), n = strlen(word2);
    int** dp = (int**)malloc((m + 1) * sizeof(int*));
    for (int i = 0; i <= m; i++) {
        dp[i] = (int*)malloc((n + 1) * sizeof(int));
        dp[i][0] = i;
    }
    for (int j = 0; j <= n; j++) dp[0][j] = j;
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1[i - 1] == word2[j - 1]) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                int t = dp[i - 1][j] < dp[i][j - 1] ? dp[i - 1][j] : dp[i][j - 1];
                if (dp[i - 1][j - 1] < t) t = dp[i - 1][j - 1];
                dp[i][j] = t + 1;
            }
        }
    }
    int ans = dp[m][n];
    for (int i = 0; i <= m; i++) free(dp[i]);
    free(dp);
    return ans;
}

```

> 📖 **C Code Notes**：`strlen` (string.h) gets both lengths; `malloc` allocates the 2D table row by row and `free` releases it; min is hand-written with nested ternaries.

**Complexity**：Time O(mn), space O(mn).


## ✅ Today's Checklist

- [ ] Write both the O(n²) and O(n log n) LIS solutions independently
- [ ] Write the LCS recurrence and explain the boundary dp[0][j] = 0
- [ ] Can explain the three transition directions of Edit Distance (insert / delete / replace)

## 🔮 Preview for Tomorrow

Tomorrow: greedy — take the locally optimal step; learn to judge whether a problem actually fits greedy.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
