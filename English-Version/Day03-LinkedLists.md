# Day 03 · Linked Lists: Pointer Operations & Fast-Slow Pointers

> 📅 **Today's Topic**：Linked Lists: Pointer Operations & Fast-Slow Pointers

> Linked lists are the best vehicle for "pointer" thinking. Today learn four core skills: save the next node before rewiring (Reverse Linked List), dummy head for unified boundary handling (Merge Two Sorted Lists), two pointers at equal pace (Intersection of Two Linked Lists), and fast-slow pointers for cycle detection (Linked List Cycle II).

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Easy 2 / Medium 2

---

## Step 3 · Linked Lists

🎯 **Goal**：Become fluent in pointer manipulation; master the dummy head node and the fast-slow pointer patterns.

📖 **Prerequisites**：Step 1 (arrays); understand the concept of nodes linked by pointers in memory.

📚 **Core Knowledge**：① A linked list node = value + next pointer; before rewiring connections, always save the reference of the "next" node or the chain is lost. ② Dummy head: add a sentinel before the head to unify boundary handling such as empty lists. ③ Fast-slow pointers: one moves two steps, one moves one step, for cycle detection and finding the middle.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start with Reverse Linked List (pointer manipulation) — "save the next node first, then rewire the pointer", the universal opening move of linked-list problems. Practice until you can write it with your eyes closed.
2. Then Merge Two Sorted Lists (merge + dummy head) — two pointers take the smaller node one at a time; the dummy head removes the special case of the first node.
3. Then Intersection of Two Linked Lists (a math trick) — each pointer walks its own list then switches to the other; both walk the same total distance, so they must meet at the intersection.
4. Finally, Linked List Cycle II (fast-slow pointers) — meeting proves a cycle; then walk synchronously from the head, and the meeting point is the cycle entry. Understanding this math also prepares you for graph theory in Step 11.

---

## 📝 Today's Problems

### 6. Reverse Linked List（LeetCode 206）⭐ Easy

**Knowledge Points**：Linked list (pointer manipulation)

**Problem Description**  
Given the head of a singly linked list, reverse the list and return the new head.

**💡 Hint**：Point each node's next to its predecessor; save the "next" reference before rewiring.

**Approach**  
Iterative: three pointers `prev`, `cur`, `nxt` flip the pointer direction one node at a time. The recursive version reverses the tail first, then attaches the current node.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：No external libraries; `nxt = cur.next` saves the successor before rewiring; `prev, cur = cur, nxt` moves both pointers in one multiple assignment.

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

> 📖 **C++ Code Notes**：`nullptr` is the type-safe null pointer literal; access members with `->`; iterate three pointers prev/cur/nxt flipping each `next`.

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

> 📖 **C Code Notes**：`NULL` is the null pointer; `struct ListNode*` declares a node pointer; use a temporary `nxt` to save the successor before rewiring.

**Complexity**：Time O(n), space O(1).

### 8. Merge Two Sorted Lists（LeetCode 21）⭐ Easy

**Knowledge Points**：Linked list + two pointers (merge idea)

**Problem Description**  
Merge two sorted linked lists into one sorted list by splicing together the nodes of the two lists.

**💡 Hint**：Use a dummy head to unify boundary handling; compare and take the smaller node one at a time.

**Approach**  
Dummy head + two pointers: attach the smaller node to the result chain each time; when one list empties, attach the remainder of the other.

**Reference Code**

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

> 📖 **Python 3 Code Notes**：`ListNode(0)` constructs a sentinel node with value 0; `dummy.next` is the real head; `l1 or l2` returns whichever list is non-empty (attaching the remainder).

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

> 📖 **C++ Code Notes**：`ListNode dummy(0)` creates a stack sentinel via the constructor, `&dummy` takes its address; each iteration attaches the smaller node to `cur->next`.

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

> 📖 **C Code Notes**：Declare `struct ListNode dummy` on the stack as the sentinel (no malloc, no free); `cur = &dummy` initializes the pointer with the address; `l1 ? l1 : l2` picks the non-empty remainder.

**Complexity**：Time O(n + m), space O(1).

### 10. Intersection of Two Linked Lists（LeetCode 160）⭐ Easy

**Knowledge Points**：Linked list + two pointers (equal-pace traversal)

**Problem Description**  
Given the heads of two singly linked lists `headA` and `headB`, return the node at which they intersect; return `null` if they do not intersect.

**💡 Hint**：Each pointer walks its own list and then the other's; the total distances are equal, so they must meet at the intersection.

**Approach**  
The romantic two-pointer method: `pA` walks A then B, `pB` walks B then A. Both travel the same total distance, so they meet at the intersection if one exists, or both reach `null` simultaneously.

**Reference Code**

**Python 3**
```python
def getIntersectionNode(headA, headB):
    pA, pB = headA, headB
    while pA != pB:
        pA = pA.next if pA else headB
        pB = pB.next if pB else headA
    return pA

```

> 📖 **Python 3 Code Notes**：Ternary expression `pA.next if pA else headB`: move the current pointer one step if non-null, otherwise jump to the head of the other list; `while pA != pB` compares node objects.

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

> 📖 **C++ Code Notes**：`pa ? pa->next : headB` ternary operator; `pa != pb` compares pointer addresses to detect the meeting (same address = intersection); no external library.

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

> 📖 **C Code Notes**：Same logic as C++: `pa = pa ? pa->next : headB`; compare pointer addresses for intersection; `NULL` null pointer.

**Complexity**：Time O(n + m), space O(1).

### 7. Linked List Cycle II（LeetCode 142）⭐ Medium

**Knowledge Points**：Linked list + fast-slow pointers

**Problem Description**  
Given the head of a linked list, return the node where the cycle begins. If there is no cycle, return `null`.

**💡 Hint**：The fast and slow pointers meeting proves a cycle; what is the distance relationship from the meeting point to the cycle entry?

**Approach**  
Fast-slow pointers: fast moves two steps, slow moves one; if they meet, there is a cycle. After meeting, move one pointer back to the head and advance both one step at a time — they meet again at the cycle entry (the math: `a = c`).

**Reference Code**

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

> 📖 **Python 3 Code Notes**：No external libraries; both `slow`/`fast` start from head; `fast and fast.next` short-circuits to avoid null-pointer errors.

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

> 📖 **C++ Code Notes**：`nullptr` null pointer; `fast && fast->next` guarantees the fast pointer can move two steps; after the meeting, walk synchronously to find the entry.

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

> 📖 **C Code Notes**：`NULL` null pointer; `&&` short-circuit evaluation; before `fast = fast->next->next`, confirm `fast->next` is non-null.

**Complexity**：Time O(n), space O(1).


## ✅ Today's Checklist

- [ ] Can write Reverse Linked List with eyes closed
- [ ] Understand the purpose of the dummy head; write Merge Two Sorted Lists independently
- [ ] Can explain the math behind finding the cycle entry after the fast and slow pointers meet

## 🔮 Preview for Tomorrow

Tomorrow: stacks, queues and monotonic stacks — order-based thinking for parentheses, min stack, and trapping rain water.

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
