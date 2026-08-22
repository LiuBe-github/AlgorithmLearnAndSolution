# Day 03 · 链表：指针操作与快慢指针

> 📅 **今日主题**：链表：指针操作与快慢指针

> 链表是「指针」思想的最佳载体。今天学会四大基本功：先保存后继再改指向（反转链表）、虚拟头节点统一边界（合并有序链表）、双指针等距遍历（相交链表）、快慢指针环检测（环形链表 II）。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：简单 3 题、中等 1 题

---

## 第3步 · 链表

🎯 **本步目标**：熟练指针操作；掌握虚拟头节点（dummy）与快慢指针两大套路。

📖 **先修要求**：第一步（数组）；理解「内存中通过指针相连的节点」这一概念。

📚 **核心知识**：① 链表节点 = 值 + next 指针；修改连接顺序前，一定要先保存「下一个」节点的引用，否则会丢链。② 虚拟头节点（dummy）：在头部前加一个哨兵，统一「空链表」等边界处理。③ 快慢指针：一个走两步、一个走一步，用于环检测、找中点。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学《反转链表》（指针操作）——「先保存后继、再改指向」，是链表题的万能起手式，必须练到闭眼能写。
2. 再学《合并两个有序链表》（归并 + 虚拟头）——双指针逐个取较小的节点接上，dummy 头让代码免于处理「第一个节点」的特殊情况。
3. 然后学《相交链表》（数学技巧）——两个指针各自走完一条链再走另一条，总路程相同，必然在交点相遇。一个巧妙的「追及」思想。
4. 最后学《环形链表 II》（快慢指针）——相遇证明有环；再从头同步走，相遇处即环入口。理解这个数学关系，也为第十一步图论做铺垫。

---

## 📝 今日题目

### 6. 反转链表（LeetCode 206）⭐ 简单

**考察知识点**：链表（指针操作）

**题目描述**  
给你单链表的头节点 `head`，请你反转链表，并返回反转后的链表头节点。

**💡 思路提示**：把每个节点的 next 指向前一个节点即可，动手前先保存好「下一个」的引用。

**解题思路**  
迭代法：用 `prev`、`cur`、`nxt` 三个指针逐个翻转指针方向。递归法同理，先反转后面的子链表，再把当前节点接到尾部。

**参考代码**

**Python 3**

```python
def reverseList(head):
    prev, cur = None, head
    while cur:
        nxt = cur.next
        cur.next = prev
        prev = cur
        cur = nxt
    return prev
```

> 📖 **Python 3 代码解析**：无外部库；`nxt = cur.next` 先保存后继再改指向；`prev, cur = cur, nxt` 多变量同时赋值完成指针后移。



**C++**

```cpp
ListNode* reverseList(ListNode* head) {
    ListNode* prev = nullptr;
    while (head) {
        ListNode* nxt = head->next;
        head->next = prev;
        prev = head;
        head = nxt;
    }
    return prev;
}
```

> 📖 **C++ 代码解析**：`nullptr` 是类型安全的空指针字面量；指针成员 `->` 访问；迭代三指针 prev/cur/nxt 逐个翻转 `next` 方向。



**C**

```c
struct ListNode* reverseList(struct ListNode* head) {
    struct ListNode* prev = NULL;
    while (head) {
        struct ListNode* nxt = head->next;
        head->next = prev;
        prev = head;
        head = nxt;
    }
    return prev;
}
```

> 📖 **C 代码解析**：`NULL` 表示空指针；`struct ListNode*` 声明链表节点指针；翻转时先用临时变量 `nxt` 保存后继节点。



**复杂度**：时间 O(n)，空间 O(1)。

---
### 8. 合并两个有序链表（LeetCode 21）⭐ 简单

**考察知识点**：链表 + 双指针（归并思想）

**题目描述**  
将两个升序链表合并为一个新的升序链表并返回。新链表是通过拼接给定的两个链表的所有节点组成的。

**💡 思路提示**：用虚拟头节点统一边界，两个指针比较大小，逐个取较小的接上。

**解题思路**  
虚拟头节点 + 双指针比较，逐个把较小节点接到结果链上；一方为空后直接接上剩余部分。

**参考代码**

**Python 3**

```python
def mergeTwoLists(l1, l2):
    dummy = cur = ListNode(0)
    while l1 and l2:
        if l1.val <= l2.val:
            cur.next, l1 = l1, l1.next
        else:
            cur.next, l2 = l2, l2.next
        cur = cur.next
    cur.next = l1 or l2
    return dummy.next
```

> 📖 **Python 3 代码解析**：`ListNode(0)` 构造一个值为 0 的哨兵节点；`dummy.next` 返回真正的头节点；`l1 or l2` 返回非空的那个链表（接上剩余部分）。



**C++**

```cpp
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
    ListNode dummy(0), *cur = &dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) { cur->next = l1; l1 = l1->next; }
        else { cur->next = l2; l2 = l2->next; }
        cur = cur->next;
    }
    cur->next = l1 ? l1 : l2;
    return dummy.next;
}
```

> 📖 **C++ 代码解析**：`ListNode dummy(0)` 用构造函数创建栈上哨兵节点，`&dummy` 取其地址；循环内逐个把较小节点接到 `cur->next`。



**C**

```c
struct ListNode* mergeTwoLists(struct ListNode* l1, struct ListNode* l2) {
    struct ListNode dummy;
    dummy.next = NULL;
    struct ListNode* cur = &dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) { cur->next = l1; l1 = l1->next; }
        else { cur->next = l2; l2 = l2->next; }
        cur = cur->next;
    }
    cur->next = l1 ? l1 : l2;
    return dummy.next;
}
```

> 📖 **C 代码解析**：在栈上声明 `struct ListNode dummy` 作哨兵（无需 malloc，省去释放）；`cur = &dummy` 用地址初始化指针；`l1 ? l1 : l2` 三元取剩余链表。



**复杂度**：时间 O(n + m)，空间 O(1)。

---
### 10. 相交链表（LeetCode 160）⭐ 简单

**考察知识点**：链表 + 双指针（等距遍历）

**题目描述**  
给你两个单链表的头节点 `headA` 和 `headB`，找出并返回两个单链表相交的起始节点；若不相交返回 `null`。

**💡 思路提示**：两个指针各自走完一条链再去走另一条，总路程相同——交点处它们必然相遇。

**解题思路**  
双指针浪漫相遇法：`pA` 走完 A 后走 B，`pB` 走完 B 后走 A，两者走过的总路程相同，若有交点必然在交点处相遇，无交点则同时走到 `null`。

**参考代码**

**Python 3**

```python
def getIntersectionNode(headA, headB):
    pA, pB = headA, headB
    while pA != pB:
        pA = pA.next if pA else headB
        pB = pB.next if pB else headA
    return pA
```

> 📖 **Python 3 代码解析**：三元表达式 `pA.next if pA else headB`：当前指针非空则后移一步，否则跳到另一条链表开头；`while pA != pB` 比较节点对象。



**C++**

```cpp
ListNode* getIntersectionNode(ListNode* headA, ListNode* headB) {
    ListNode *pa = headA, *pb = headB;
    while (pa != pb) {
        pa = pa ? pa->next : headB;
        pb = pb ? pb->next : headA;
    }
    return pa;
}
```

> 📖 **C++ 代码解析**：`pa ? pa->next : headB` 三元运算符；指针相等 `pa != pb` 判断相遇（同地址即交点）；无外部库。



**C**

```c
struct ListNode* getIntersectionNode(struct ListNode* headA, struct ListNode* headB) {
    struct ListNode *pa = headA, *pb = headB;
    while (pa != pb) {
        pa = pa ? pa->next : headB;
        pb = pb ? pb->next : headA;
    }
    return pa;
}
```

> 📖 **C 代码解析**：同 C++ 逻辑：`pa = pa ? pa->next : headB`；比较指针地址判断相交；`NULL` 空指针。



**复杂度**：时间 O(n + m)，空间 O(1)。

---
### 7. 环形链表 II（LeetCode 142）⭐ 中等

**考察知识点**：链表 + 快慢指针

**题目描述**  
给定一个链表的头节点 `head`，返回链表开始入环的第一个节点。如果链表无环，则返回 `null`。

**💡 思路提示**：快慢指针相遇证明有环；从相遇点到环入口，再从头走到环入口，路程有什么关系？

**解题思路**  
快慢指针：快指针每次走两步、慢指针走一步，若相遇则有环。相遇后，让一个指针回到头节点，两个指针每次各走一步，再次相遇处即为环入口（数学推导：`a = c` 关系）。

**参考代码**

**Python 3**

```python
def detectCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:          # 有环
            p = head
            while p != slow:
                p = p.next
                slow = slow.next
            return p
    return None
```

> 📖 **Python 3 代码解析**：无外部库；快慢指针 `slow`/`fast` 均从 head 出发；`fast and fast.next` 短路判断避免空指针。



**C++**

```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {                 // 相遇，找入口
            ListNode* p = head;
            while (p != slow) { p = p->next; slow = slow->next; }
            return p;
        }
    }
    return nullptr;
}
```

> 📖 **C++ 代码解析**：`nullptr` 空指针；`fast && fast->next` 保证快指针能走两步；相遇后同步移动找环入口。



**C**

```c
struct ListNode* detectCycle(struct ListNode* head) {
    struct ListNode *slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            struct ListNode* p = head;
            while (p != slow) { p = p->next; slow = slow->next; }
            return p;
        }
    }
    return NULL;
}
```

> 📖 **C 代码解析**：`NULL` 空指针；`&&` 短路求值；快指针走两步 `fast = fast->next->next` 前先确认 `fast->next` 非空。



**复杂度**：时间 O(n)，空间 O(1)。

---
## ✅ 今日自测清单

- [ ] 闭眼能写出《反转链表》
- [ ] 理解虚拟头节点 dummy 的作用，独立写出《合并两个有序链表》
- [ ] 能解释环形链表 II 中「相遇后从头同步走找入口」的原理

## 🔮 明日预告

明天学习栈、队列与单调栈——用「顺序」思想解决括号匹配、最小栈和接雨水。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
