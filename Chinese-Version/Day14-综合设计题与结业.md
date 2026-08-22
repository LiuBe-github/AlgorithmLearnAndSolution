# Day 14 · 综合设计题 + 结业复习

> 📅 **今日主题**：综合设计题 + 结业复习

> 收官之作：LRU 缓存要求 get/put 都 O(1)——哈希表负责查找、双向链表负责顺序，是「按需求组合数据结构」的典范。能独立写出它，说明你已具备算法选型的整体观。今天同时安排全手册复习。

> ⏱️ **建议时长**：约 2~3 小时　📚 **难度分布**：中等 1 题

---

## 第12步 · 综合设计题（收尾进阶）

🎯 **本步目标**：学会「组合多种数据结构」设计数据结构题；能按操作的时间复杂度要求反推结构选型。

📖 **先修要求**：第一步（哈希表）、第三步（链表）。

📚 **核心知识**：① 设计题 = 数据结构的组合：每种结构解决一个维度的需求，再串起来。② 分析每个操作的时间复杂度要求，选择合适结构：O(1) 查找 → 哈希表；O(1) 调整顺序 → 双向链表。

**🧭 今日学习顺序（先学什么、后学什么）：**

1. 先学（也是本步唯一）《LRU 缓存》——get/put 都要 O(1)：哈希表负责查找，双向链表负责记录「最近使用」顺序，命中即移到头部、满则淘汰尾部。能独立写出它，说明你已具备「为需求选型数据结构」的整体观——这正是算法能力的毕业检验。

---

## 📝 今日题目

### 9. LRU 缓存（LeetCode 146）⭐⭐ 中等

**考察知识点**：哈希表 + 双向链表

**题目描述**  
设计一个 LRU（最近最少使用）缓存机制：`get(key)` 与 `put(key, value)` 都应在 O(1) 时间内完成；容量满时淘汰最久未使用的键。

**💡 思路提示**：get/put 都要 O(1)：哈希表负责查找，双向链表负责记录访问顺序，「最近使用」放头部。

**解题思路**  
哈希表 + 双向链表。哈希表实现 O(1) 查找，双向链表维护访问顺序（头=最近使用，尾=最久未使用）。每次 get/put 命中节点都移到头部。

**参考代码**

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

> 📖 **Python 3 代码解析**：自定义类 `Node` 作双向链表节点（含 prev/next）；`self.d` 字典作哈希表；`del self.d[key]` 删除键；`len(self.d)` 取当前大小。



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

> 📖 **C++ 代码解析**：`list<pair<int,int>>` 是标准双向链表容器：`push_front/begin` 插头部、`erase` 删节点、`back/pop_back` 淘汰尾部；`unordered_map<int, iterator>` 哈希表存「键 → 链表迭代器」；`pair` 是键值对结构。



**C**（数组节点池模拟双向链表 + key 直接映射，适用于 LeetCode 的 key ≥ 0 约束）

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

> 📖 **C 代码解析**：用结构体数组模拟节点池：`prev/next` 存前驱/后继下标，0、1 号作哨兵；`hash[key]` 数组直接把键当下标实现 O(1) 映射（适用于键 ≥ 0 的约束）；`malloc` 申请缓存结构。



**复杂度**：get/put 均为 O(1)，空间 O(capacity)。

---
## ✅ 今日自测清单

- [ ] 独立写出 LRU 缓存（哈希表 + 双向链表，含哨兵节点）
- [ ] 对照 12 步路线图，逐条自评：每一步的核心知识能否讲清？
- [ ] 重做 Day 1-4 的任意 4 道题，检验记忆留存
- [ ] 把每题的「考察知识点」当自测清单，标出薄弱项

## 🔮 明日预告

结业 🎉 建议：把薄弱知识点对应的步骤重刷一遍，然后开始一题多解与限时训练（每题 25 分钟）。

---

*本文件由《算法系统学习手册》按天自动拆解生成，每日内容自包含，可离线学习。*

---

> ⚠️ 完整「刷题编码注意事项」见本文件夹 README.md 中同名章节（含 Python / C++ / C 常见坑）。
