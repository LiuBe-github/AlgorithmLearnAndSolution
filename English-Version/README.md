# 📚 Algorithm System Learning Manual · 14-Day Plan (English Version)

> This is the **English version** of the folder `算法系统学习手册-按天拆解` on the desktop.
> It contains a **14-day plan** with **42 classic problems** — every day is self-contained (goal, prerequisites, core knowledge, full problem solutions, checklist).
> Code is provided in **Python 3 / C++ / C**, identical to the Chinese version (code is language-independent).
> A **Coding Pitfalls** section is included below — read it before you start coding.

---

## 🗓️ 14-Day Calendar

| Day | File | Theme | Problems | Difficulty |
| --- | --- | --- | --- | --- |
| Day 01 | Day01-ComplexityAndHashTables.md | Complexity + Arrays & Hash Tables | 1, 12, 3, 4 | Easy 2 / Medium 1 / Hard 1 |
| Day 02 | Day02-SortingAndTwoPointers.md | Sorting + Two Pointers | 5, 2, 13 | Medium 3 |
| Day 03 | Day03-LinkedLists.md | Linked Lists | 6, 8, 10, 7 | Easy 2 / Medium 2 |
| Day 04 | Day04-StacksQueuesMonotonicStacks.md | Stacks, Queues & Monotonic Stacks | 15, 16, 17, 18 | Easy 1 / Medium 2 / Hard 1 |
| Day 05 | Day05-SlidingWindow.md | Sliding Window | 11, 14 | Medium 1 / Hard 1 |
| Day 06 | Day06-RecursionAndBinaryTrees-Part1.md | Recursion & Binary Trees (1) | 20, 19, 23 | Easy 2 / Medium 1 |
| Day 07 | Day07-RecursionAndBinaryTrees-Part2.md | Recursion & Binary Trees (2) | 21, 22 | Medium 2 |
| Day 08 | Day08-Backtracking.md | Backtracking | 25, 24, 26, 27 | Medium 3 / Hard 1 |
| Day 09 | Day09-DynamicProgramming-Part1.md | Dynamic Programming (1) | 28, 31, 33 | Easy 1 / Medium 2 |
| Day 10 | Day10-DynamicProgramming-Part2.md | Dynamic Programming (2) | 29, 30, 32 | Medium 3 |
| Day 11 | Day11-GreedyAlgorithms.md | Greedy Algorithms | 35, 34, 36 | Easy 1 / Medium 2 |
| Day 12 | Day12-BinarySearch.md | Binary Search | 37, 38, 39 | Easy 1 / Medium 1 / Hard 1 |
| Day 13 | Day13-GraphSearch.md | Graph Theory: DFS/BFS/Topological Sort | 40, 42, 41 | Medium 3 |
| Day 14 | Day14-DesignProblemsAndGraduation.md | Design Problem + Graduation | 9 | Medium 1 |

**Total**: 42 problems · Easy 10 / Medium 27 / Hard 5

---

## 📖 How to Use This Manual

1. **Follow the days in order, do not skip**: the prerequisites of Day N are covered on previous days.
2. **Standard daily routine**:
   - Read the "Today's Topic" intro and the "Core Knowledge" section to build concepts;
   - Follow the "Learning Order" and solve each problem: **think 10–15 min → if stuck, read the 💡 Hint → compare with the Approach → write code independently → compare with the three-language reference code**;
   - Tick each item of the "Today's Checklist" at the end — you only master a problem when you can explain it.
3. **Three-language comparison**: every code block is followed by "📖 Code Notes" explaining the libraries/functions used; master one language and read the other two for understanding.
4. **Splits**: Step 6 (Recursion & Binary Trees) is split across Day 06-07; Step 8 (Dynamic Programming) across Day 09-10; all other steps take one day.
5. **After graduation**: use each problem's "Knowledge Points" as a self-test checklist and redo your weak spots.

---

## ⚠️ Coding Pitfalls & Best Practices (Common Mistakes)

> This section collects the most common coding mistakes, grouped into Language-Agnostic / Python / C++ / C. **Check each problem against this list before submitting** — it will save you a lot of debugging time.

### I. Language-Agnostic (General)

1. **Boundary cases first**: empty input, single element, all-equal elements, min/max values — write boundary test cases before coding; most bugs hide at the edges.
2. **Integer overflow**: additions/multiplications can overflow `int` (e.g., `(l+r)/2` in binary search, adding two numbers for the median). Use `long long` in C/C++, and write the midpoint as `mid = l + (r - l) / 2`.
3. **Null pointers / empty containers**: check that `root` is non-null before accessing `root->left`; check `i > 0` before `nums[i-1]`; check that the stack is non-empty before `stack[-1]`.
4. **Array out of bounds**: C does not check bounds; out-of-bounds access is undefined behavior and very hard to debug; mind the row/column order in 2D arrays.
5. **Output parameters**: LeetCode C functions must assign `*returnSize` / `*returnColumnSizes`, otherwise the judge crashes.
6. **Complexity awareness**: O(n²) usually times out at n = 10^5; estimate the complexity before coding and pick the right algorithm first.

### II. Python Pitfalls

7. **Integer division**: `//` floors (e.g., `-3 // 2 == -2`); use `/` for mathematical division.
8. **Slicing**: `s[a:b]` is left-closed and right-open; a `b` beyond the length does not error; `s[::-1]` reverses; slices are copies, so modifying them does not affect the original.
9. **Mutable default arguments**: `def f(x, lst=[])` is a classic trap (the default list is shared across calls); write `lst=None` and initialize it inside.
10. **Backtracking must copy**: `res.append(path)` stores a reference; a later `path.pop()` pollutes the stored result — always copy with `path[:]`.
11. **Recursion depth**: deep trees/linked lists can raise `RecursionError`; use `sys.setrecursionlimit(1000000)` if needed.
12. **Counting with Counter**: `collections.Counter` / `defaultdict(int)` avoid manual `if key not in d` branches and KeyError.
13. **Do not mutate containers while iterating**: appending/popping during iteration corrupts lengths; copy first or iterate indices in reverse.

### III. C++ Pitfalls

14. **Unsigned comparison**: `nums.size()` returns `size_t`; `size()-1` on an empty container is a huge number — cast with `(int)nums.size()` or check emptiness first.
15. **Iterator invalidation**: after `erase`/`insert`, old iterators are invalid (e.g., a `list` iterator erased in LRU Cache cannot be reused); re-acquire them.
16. **Midpoint overflow**: `(l + r) / 2` can overflow; always write `l + (r - l) / 2`.
17. **Lambda recursion**: `auto bt = [&](){ bt(); };` will not compile (the auto type is undefined); explicitly declare `std::function<void()> bt = ...`.
18. **Multi-argument min**: `min({a, b, c})` needs C++11's `<initializer_list>`; `min`/`max` live in `<algorithm>`.
19. **Reference vs copy**: to modify a `vector` in place, pass `vector<int>&`; passing by value copies it and your changes will not take effect.

### IV. C Pitfalls

20. **malloc check & free**: check the result of `malloc` for `NULL`; `free` when done and set the pointer to `NULL` to avoid dangling pointers.
21. **String safety**: `strcpy` does not check the destination capacity; use `strncpy` and **manually add `'\0'`** (strncpy does not guarantee the terminator).
22. **Char subscripts**: `char` can be negative; cast to `(unsigned char)` before using it as an array subscript.
23. **qsort comparator**: `return a - b` can overflow; the safe form is `return (a > b) - (a < b);`.
24. **Local array initialization**: local arrays are not zero-initialized; use `{0}`, `calloc`, or `memset`.
25. **Never return a local array pointer**: returning the name of a stack array is a dangling pointer; use `malloc` or a caller-provided buffer instead.

---

## 🔗 Related

- Chinese version folder (中文版): `C:\Users\LiuBe\Desktop\算法系统学习手册-中文版\`
- This folder: `C:\Users\LiuBe\Desktop\Algorithm-Learning-Manual-EN\`

---

*Generated: 2026-08-22 · Language: Python 3 / C++ / C · Based on the Chinese manual auto-translated structure*
