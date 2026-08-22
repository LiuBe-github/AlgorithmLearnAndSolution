# Day 14 · Design Problem + Graduation Review

> 📅 **Today's Topic**：Design Problem + Graduation Review

> The finale: LRU Cache requires O(1) for both get and put — the hash map handles lookup, the doubly linked list handles order. It is the epitome of "combining data structures to fit requirements". Writing it independently means you have the holistic view of data-structure selection. Today also includes a full-manual review.

> ⏱️ **Est. Time**: about 2–3 hours　📚 **Difficulty**: Medium 1

---

## Step 12 · Design Problem (Finale)

🎯 **Goal**：Learn to combine multiple data structures to design data-structure problems; reverse-engineer structure choices from the time-complexity requirements of each operation.

📖 **Prerequisites**：Step 1 (hash table), Step 3 (linked list).

📚 **Core Knowledge**：① Design problems = combinations of data structures: each structure solves one dimension of the requirement, then they are wired together. ② Analyze the time-complexity requirement of every operation and pick the structure accordingly: O(1) lookup → hash table; O(1) order adjustment → doubly linked list.

**🧭 Today's Learning Order (what to learn first, then what):**

1. Start (and finish) with LRU Cache — both get and put must be O(1): the hash map handles lookup, the doubly linked list records "most recently used" order, moving a hit to the head and evicting the tail when full. Writing it independently means you have the holistic view of structure selection for requirements — the graduation test of your algorithm skills.

---

## 📝 Today's Problems

### 9. LRU Cache（LeetCode 146）⭐ Medium

**Knowledge Points**：Hash table + doubly linked list

**Problem Description**  
Design an LRU (Least Recently Used) cache: both `get(key)` and `put(key, value)` must run in O(1) time; when full, evict the least recently used key.

**💡 Hint**：Both ops need O(1): the hash map handles lookup, the doubly linked list records access order — put "most recently used" at the head.

**Approach**  
Hash map + doubly linked list. The hash map gives O(1) lookup; the doubly linked list maintains access order (head = most recent, tail = least recent). Every get/put hit moves the node to the head.

**Reference Code**

**Python 3**
```python
class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.d = {}                          # key -> node
        self.head = Node(0, 0)               # 哨兵头
        self.tail = Node(0, 0)               # 哨兵尾
        self.head.next, self.tail.prev = self.tail, self.head

    def _remove(self, node):
        node.prev.next, node.next.prev = node.next, node.prev

    def _add_to_head(self, node):
        node.next, node.prev = self.head.next, self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key):
        if key not in self.d:
            return -1
        node = self.d[key]
        self._remove(node)
        self._add_to_head(node)
        return node.val

    def put(self, key, value):
        if key in self.d:
            node = self.d[key]
            node.val = value
            self._remove(node)
            self._add_to_head(node)
        else:
            if len(self.d) == self.cap:      # 淘汰尾部
                last = self.tail.prev
                self._remove(last)
                del self.d[last.key]
            node = Node(key, value)
            self.d[key] = node
            self._add_to_head(node)

```

> 📖 **Python 3 Code Notes**：A custom class `Node` is the doubly linked list node (with prev/next); `self.d` dict is the hash table; `del self.d[key]` deletes a key; `len(self.d)` returns the current size.

**C++**
```cpp
class LRUCache {
public:
    list<pair<int, int>> lst;                       // 头 = 最近使用
    unordered_map<int, list<pair<int, int>>::iterator> mp;
    int cap;

    LRUCache(int capacity) : cap(capacity) {}

    int get(int key) {
        if (!mp.count(key)) return -1;
        auto it = mp[key];
        int val = it->second;
        lst.erase(it);
        lst.push_front({key, val});
        mp[key] = lst.begin();
        return val;
    }

    void put(int key, int value) {
        if (mp.count(key)) {
            lst.erase(mp[key]);
        } else if ((int)lst.size() == cap) {        // 淘汰尾部
            auto last = lst.back();
            mp.erase(last.first);
            lst.pop_back();
        }
        lst.push_front({key, value});
        mp[key] = lst.begin();
    }
};

```

> 📖 **C++ Code Notes**：`list<pair<int,int>>` is the standard doubly linked list container: `push_front/begin` insert at the head, `erase` removes a node, `back/pop_back` evict the tail; `unordered_map<int, iterator>` maps key → list iterator; `pair` is the key-value struct.

**C**
```c
#include <stdlib.h>

typedef struct {
    int key, val;
    int prev, next;          // 双向链表：0 = 头哨兵，1 = 尾哨兵
} Node;

typedef struct {
    Node nodes[20005];
    int cnt;                 // 已用节点数
    int cap;
    int hash[20005];         // key -> 节点下标，-1 表示不存在
} LRUCache;

LRUCache* lRUCacheCreate(int capacity) {
    LRUCache* c = (LRUCache*)malloc(sizeof(LRUCache));
    for (int i = 0; i < 20005; i++) c->hash[i] = -1;
    c->nodes[0].next = 1;  c->nodes[0].prev = -1;
    c->nodes[1].prev = 0;  c->nodes[1].next = -1;
    c->cnt = 2;
    c->cap = capacity;
    return c;
}

void remove_node(LRUCache* c, int idx) {
    c->nodes[c->nodes[idx].prev].next = c->nodes[idx].next;
    c->nodes[c->nodes[idx].next].prev = c->nodes[idx].prev;
}

void add_to_head(LRUCache* c, int idx) {
    c->nodes[idx].next = c->nodes[0].next;
    c->nodes[idx].prev = 0;
    c->nodes[c->nodes[0].next].prev = idx;
    c->nodes[0].next = idx;
}

int lRUCacheGet(LRUCache* c, int key) {
    if (c->hash[key] == -1) return -1;
    int idx = c->hash[key];
    remove_node(c, idx);
    add_to_head(c, idx);
    return c->nodes[idx].val;
}

void lRUCachePut(LRUCache* c, int key, int value) {
    if (c->hash[key] != -1) {
        int idx = c->hash[key];
        c->nodes[idx].val = value;
        remove_node(c, idx);
        add_to_head(c, idx);
        return;
    }
    if (c->cnt - 2 == c->cap) {          // 已满，复用尾节点
        int last = c->nodes[1].prev;
        c->hash[c->nodes[last].key] = -1;
        remove_node(c, last);
        c->nodes[last].key = key;
        c->nodes[last].val = value;
        add_to_head(c, last);
        c->hash[key] = last;
        return;
    }
    int idx = c->cnt++;
    c->nodes[idx].key = key;
    c->nodes[idx].val = value;
    add_to_head(c, idx);
    c->hash[key] = idx;
}

```

> 📖 **C Code Notes**：Simulate a node pool with a struct array: `prev/next` store predecessor/successor indices with nodes 0 and 1 as sentinels; `hash[key]` uses the key directly as an index for O(1) mapping (valid for key ≥ 0 constraints); `malloc` allocates the cache structure.

**Complexity**：Both get/put O(1), space O(capacity).


## ✅ Today's Checklist

- [ ] Write LRU Cache independently (hash map + doubly linked list with sentinel nodes)
- [ ] Walk through the 12-step roadmap and self-assess each step's core knowledge
- [ ] Redo any 4 problems from Day 1-4 to check memory retention
- [ ] Use each problem's "Knowledge Points" as a checklist and mark your weak spots

## 🔮 Preview for Tomorrow

Graduation 🎉 Suggested next: redo the steps covering your weak spots, then practice one-problem-multiple-solutions and timed training (25 minutes per problem).

---

*English version auto-generated from the Chinese 14-day plan. Each day is self-contained.*
