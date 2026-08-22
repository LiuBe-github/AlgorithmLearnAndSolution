# Day 05 · Sliding Window (Advanced Two Pointers)

> 📅 **Today's Topic**：Sliding Window (Advanced Two Pointers)

> Sliding window is one of the most frequently asked patterns: the right pointer expands, the left pointer shrinks. Only 2 problems today but both are critical: learn the standard template first (Longest Substring Without Repeating Characters), then tackle the Hard problem Minimum Window Substring (two count arrays + a matched counter).

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 1 / Hard 1

---

## Step 5 · Sliding Window (Advanced Two Pointers)

🎯 **Goal**：Master the "window expansion" template, reducing substring/subarray problems from O(n²) to O(n).

📖 **Prerequisites**：Step 2 (two pointers).

📚 **Core Knowledge**：① Sliding window = same-direction two pointers + window state: the right pointer expands until the window satisfies (or breaks) a condition, then the left pointer shrinks, and so on. ② Combine with a count table (array or hash) to judge whether the window meets the requirement.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Longest Substring Without Repeating Characters (window intro) — when a character repeats while expanding right, shrink from the left so the window stays duplicate-free; the answer is the max length during movement. This is the most standard window template.
2. Then Minimum Window Substring (window advanced) — two count tables plus a "satisfied requirements" counter: first make the window cover the target, then shrink to find the minimum. Once you master the full template, substring problems are basically solved.

---

## 📝 Today's Problems

### 11. Longest Substring Without Repeating Characters（LeetCode 3）⭐ Medium

**Knowledge Points**：Sliding window + hash set

**Problem Description**  
Given a string `s`, find the length of the **longest substring** without repeating characters.

**💡 Hint**：Maintain a window; expand the right pointer and shrink the left when a duplicate appears — when exactly should you shrink?

**Approach**  
Sliding window: the right pointer expands, a set records characters in the window; when a duplicate appears, move the left pointer and remove characters until the window is duplicate-free. Update the answer `max(ans, right - left + 1)`.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`set()` supports O(1) `add` and `remove`; `while ch in seen` detects duplicates and shrinks the window.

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

> 📖 **C++ Code Notes**：`string` is the standard string type; `s.size()` gets the length; `int seen[128]` counts characters with an array (ASCII has 128 entries); `max(a, b)` updates the answer.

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

> 📖 **C Code Notes**：`char*` is a C string terminated by `\0` (used as the loop condition); `(unsigned char)` casts prevent negative subscripts; `seen[128]` is the count array.

**Complexity**：Time O(n), space O(charset size).

### 14. Minimum Window Substring（LeetCode 76）⭐ Hard

**Knowledge Points**：Sliding window + hash counting

**Problem Description**  
Given two strings `s` and `t`, return the minimum window substring of `s` that contains every character of `t`; return empty string `""` if none exists.

**💡 Hint**：First make the window cover the target, then try to shrink; use counters to tell whether the coverage is satisfied.

**Approach**  
Sliding window + counting: two counters track the requirement and the window. Expand the right pointer until the coverage condition holds, then shrink the left pointer to find the minimum window.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`collections.Counter(t)` counts character frequencies in t (a dict subclass); `collections.defaultdict(int)` is a dict defaulting to 0 so `window[ch] += 1` never raises KeyError; `float('inf')` is positive infinity for the initial answer; slicing `s[a:b]` extracts a substring.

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

> 📖 **C++ Code Notes**：`INT_MAX` (in <climits>) is the infinite initial value; two count arrays `int need[128]`; `s.substr(pos, len)` extracts a substring; `string` supports `==` and the empty literal `""`.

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

> 📖 **C Code Notes**：`strlen` (string.h) returns the string length; `strncpy(res, s + bestL, bestLen)` copies exactly n characters (it does NOT add `\0` — set `res[bestLen] = '\0'` manually); `malloc` allocates the result; `INT_MAX` from limits.h.

**Complexity**：Time O(n + m), space O(charset size).


## ✅ Today's Checklist

- [ ] Memorize and understand the sliding window template (expand → shrink → update)
- [ ] Write Longest Substring Without Repeating Characters independently
- [ ] Can explain what the have/need counters mean in Minimum Window Substring

## 🔮 Preview for Tomorrow

Tomorrow: recursion and binary trees — recursion is the "heart of algorithms", on which backtracking and dynamic programming are built.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
