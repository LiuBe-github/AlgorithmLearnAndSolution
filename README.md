# 算法系统学习手册 · Algorithm Learning Manual

> 一份面向算法初学者的**系统性学习路线**，按 14 天、12 个知识点递进编排，每道题配套 **Python 3 / C++ / C** 三种语言实现、代码解析与编码注意事项。
>
> A systematic, beginner-friendly algorithm study path — organized into **14 days / 12 topics** with **Python 3 / C++ / C** solutions, code walkthroughs, and common coding pitfalls for every problem.

---

## 📂 仓库结构 · Repository Structure

```
AlgorithmLearnAndSolution/
├── README.md                    ← 本文件（中英双语说明）
├── Chinese-Version/             ← 中文版（简体中文）
│   ├── README.md                ← 14 天学习日历总览
│   ├── 算法题精选与题解.md        ← 完整主文档（速览 + 42 题）
│   └── Day01 ~ Day14.md         ← 按天拆解的每日学习文件
└── English-Version/             ← English Version
    ├── README.md                ← 14-day study calendar overview
    └── Day01 ~ Day14.md         ← daily study files (fully translated)
```

---

## 📖 内容概览 · What's Inside

本仓库把 42 道 LeetCode 高频经典题，重排为一条有依赖关系的**学习路径**，而不是零散的题单。

This repo reorganizes **42 classic LeetCode problems** into a dependency-aware **learning path**, rather than a flat list.

| 步骤 Step | 主题 Topic | 先修 Prerequisite |
|---|---|---|
| 1 | 复杂度分析 + 数组与哈希 / Complexity & Arrays-Hash | — |
| 2 | 排序 + 双指针 / Sorting & Two Pointers | Step 1 |
| 3 | 链表 / Linked Lists | Step 1 |
| 4 | 栈、队列与单调栈 / Stacks, Queues & Monotonic Stack | Step 1 |
| 5 | 滑动窗口 / Sliding Window | Step 2 |
| 6 | 递归与二叉树（上/下）/ Recursion & Binary Trees | Step 4 |
| 7 | 回溯算法 / Backtracking | Step 6 |
| 8 | 动态规划（上/下）/ Dynamic Programming | Step 6 |
| 9 | 贪心算法 / Greedy | Step 2 |
| 10 | 二分查找 / Binary Search | Step 2 |
| 11 | 图论：DFS / BFS / 拓扑 / Graph (DFS/BFS/Topo) | Step 4, 6 |
| 12 | 综合设计题收尾 / Design Problems | Step 1, 3 |

---

## ✨ 文档特点 · Features

- **三语言对照**（Python 3 / C++ / C）：同一思路在三种语言下实现，方便对比语言差异；C 标准库无容器时给出等价实现（如排序替代哈希）。
  *Three-language comparison (Python 3 / C++ / C): same idea implemented in all three, highlighting language differences; C uses equivalent approaches (e.g. sorting instead of hash maps) where STL containers are unavailable.*

- **代码解析**：每段代码后附「代码解析」，解释用到的库与函数（如 `collections.Counter`、`unordered_map`、`malloc` 等）。
  *Code Notes after every snippet explain the libraries/functions used.*

- **编码注意事项**：每个版本都含「刷题编码注意事项 / Coding Pitfalls」章节，覆盖语言无关的边界/溢出/越界问题，以及 Python、C++、C 各自的典型坑。
  *A dedicated "Coding Pitfalls" section covers language-agnostic gotchas plus Python-/C++-/C-specific traps.*

- **学习引导**：每题含「考察知识点」「💡 思路提示」「解题思路」「复杂度分析」，引导"先想再做"。
  *Each problem lists knowledge points, a hint, the full solution, and complexity analysis to encourage "think first, then code".*

- **按天拆解**：`Day01 ~ Day14` 每日文件含当日导读、核心知识、学习顺序、自测清单与明日预告。
  *Day-by-day files include daily intro, core knowledge, study order, self-check, and next-day preview.*

---

## 🚀 如何使用 · How to Use

1. 选择语言版本：中文看 `Chinese-Version/`，英文看 `English-Version/`。
   *Pick a language: `Chinese-Version/` or `English-Version/`.*

2. 先读对应版本里的 `README.md`（14 天学习日历），规划你的节奏。
   *Read that folder's `README.md` (the 14-day calendar) to plan your pace.*

3. 从 `Day01` 开始，每天打开对应文件；先看「💡 思路提示」自己思考，再对照「解题思路」与三语言代码。
   *Start at `Day01`. Read the hint first, attempt it yourself, then compare with the solution and code.*

4. 遇到语言层面的疑问，查阅每段代码后的「代码解析」；写代码前翻一遍「编码注意事项」。
   *Check "Code Notes" for language details, and skim "Coding Pitfalls" before coding.*

---

## 📌 说明 · Notes

- 题目来源于 LeetCode 公开题库，本仓库仅作学习整理之用。
  *Problems are sourced from the public LeetCode catalog; this repo is for study only.*
- 代码以教学清晰为主，非竞赛级最优写法。
  *Code prioritizes clarity over contest-grade micro-optimization.*

---

⭐ 如果这份手册对你有帮助，欢迎 Star / Fork！
If this manual helps you, feel free to star or fork it!
