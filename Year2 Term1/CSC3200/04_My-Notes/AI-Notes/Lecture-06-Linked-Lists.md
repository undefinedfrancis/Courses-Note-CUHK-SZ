# Lecture 06: Linked Lists

> **Course:** CSC3200 — Data Structures and Advanced Programming
> **Lecture:** 06 — Linked Lists
> **Professor:** Jingbang Chen
> **Style note:** Main content in English (following the slides); difficult / exam-critical points are explained in Chinese (中文详解).
> **Scope:** Final lecture covered by Assignment 1 (Lectures 2–6).

---

## Table of Contents

1. [From Values to Pointers: Three Weeks in One Picture](#1-from-values-to-pointers-three-weeks-in-one-picture)
2. [Why Linked Lists?](#2-why-linked-lists)
3. [Nodes and Links](#3-nodes-and-links)
4. [Arrays vs Linked Lists](#4-arrays-vs-linked-lists)
5. [Singly Linked List Operations](#5-singly-linked-list-operations)
6. [Two Exam Questions on Link Rewiring](#6-two-exam-questions-on-link-rewiring)
7. [Reversing a Linked List (LeetCode 206)](#7-reversing-a-linked-list-leetcode-206)
8. [Doubly Linked Lists](#8-doubly-linked-lists)
9. [Circular Linked Lists](#9-circular-linked-lists)
10. [Cycle Detection (LeetCode 141)](#10-cycle-detection-leetcode-141)
11. [Dummy Head: A Convenient Design](#11-dummy-head-a-convenient-design)
12. [Summary](#12-summary)
13. [Exam Checklist](#13-exam-checklist)

---

## 1. From Values to Pointers: Three Weeks in One Picture

The lecture opens by compressing the first three weeks into one progression:

```cpp
int x = 10;      // Week 1: Value       — a box holding 10
int& r = x;      // Week 2: Reference   — another name for the same box
int* p = &x;     // Week 3: Pointer     — a box holding the ADDRESS of x
```

| Week | Concept | Syntax | Essence |
|------|---------|--------|---------|
| 1 | Value | `int x = 10;` | an object holding data |
| 2 | Reference | `int& r = x;` | an **alias** — same object, second name |
| 3 | Pointer | `int* p = &x;` | an object **storing an address**; `*p` accesses the object at that address |

### Common Pointer Syntax (the five-line refresher)

```cpp
struct Item { int value; };

Item* p = new Item{10};   // ① create one Item{10}; store its address in p
p->value = 25;            // ② member access through a pointer ≡ (*p).value = 25
delete p;                 // ③ destroy the Item, release storage
                          //    → p is now a DANGLING pointer
p = nullptr;              // ④ p now points to no object
// Never access an object through a null or dangling pointer.
```

> **中文详解 — 为什么这五行是链表的全部地基：**
> 链表的所有操作只由四种动作组成：`new`（造节点）、`->`（读写成员）、改指针（改 `next`）、`delete`（释放节点）。
> `delete p` 之后 `p` 仍然保存着旧地址——它变成了**悬垂指针（dangling pointer）**。链表的 bug 十有八九来自"释放后还在用旧地址"，所以好习惯是 `delete` 后立刻把指针置空，或者先保存好后继再释放（见 §5.8）。

---

## 2. Why Linked Lists?

### 2.1 The music player scenario

A playlist is playing song B: `A B C D`. We want to:

1. Play a new song X **immediately after B**
2. **Remove** an upcoming song without losing our place
3. **Follow** the sequence to find the next song

> **Core insight:** *We need to keep track of neighbors while the sequence changes.*

### 2.2 Inserting without shifting

Insert X after B (position of B already known):

| Structure | What happens | Cost |
|-----------|--------------|------|
| Array / vector | **Shift C and D** to make room | moves O(n) elements |
| **Linked list** | **Link X between B and C** | changes O(1) links |

> *The existing nodes stay at the same addresses. Only their links change.*

> **中文详解 — 数组插数据 vs 链表改链接：**
> 数组的"顺序"由**内存位置**隐式表达——在第 i 个位置插入，后面所有元素必须搬家。
> 链表的"顺序"由**每个节点显式存储的地址**表达——插入只是把两根 `next` 指针换个指向，节点本身纹丝不动。
> 这就是 Lecture 5 结尾 `struct Node { int value; Node* next; };` 的全部意义。

### 2.3 Four motivating applications

| Application | Required operation | List flavor |
|-------------|-------------------|-------------|
| **Browser history** (Back / Forward) | move in **both** directions | **doubly linked** — "a link in each direction supports both Back and Forward" |
| **LRU cache** (Least Recently Used) | move a used node to front; remove the last node when full | doubly linked + a separate lookup structure |
| **Round-robin scheduling** | turns cycle through jobs forever | **circular** — "the last job links back to the first" |
| **Music playlist edits** | insert/remove at a known position | singly linked |

**Real software:**

- **Java `LinkedHashMap`** — a hash table finds entries by key; a **doubly linked list** records their order. Its access-order mode supports an LRU cache.
- **Linux kernel** — provides circular doubly linked list infrastructure with operations to move, rotate, and join lists.

> *The link structure handles order. Other structures may handle lookup.*

> **中文详解 — 分工思想：**
> LRU 缓存这个例子说明了一个重要的系统设计原则：**链表只负责"顺序"，不负责"查找"**。
> 要在 O(1) 时间内按 key 找到节点，需要哈希表；要在 O(1) 时间内调整顺序，需要链表。两者合体 = `LinkedHashMap`。
> 考试如果问"为什么 LRU 需要两种结构"，答案就是：**没有一种结构同时擅长按键查找和顺序维护**。

---

## 3. Nodes and Links

```cpp
struct Node { int value; Node* next; };
```

```
head → [10|•] → [20|•] → [30|•] → nullptr
```

**Three rules:**

1. Each node stores a **value** and the **address of its successor**.
2. `head` points to the first node; the final `next` is `nullptr`.
3. **The nodes can live at separate locations in memory.**

### Head pointer states and the `p++` trap

```cpp
Node* head = nullptr;   // the list is empty
Node* p = head;         // cursor starts at the head
```

| State / operation | Meaning |
|-------------------|---------|
| `head == nullptr` | the list is empty |
| `last->next == nullptr` | the last node has no successor |
| `p = p->next` | follow the stored link; **head stays unchanged** |
| `p++` | ❌ does **NOT** follow `next` — separate nodes are not an array |

> **中文详解 — 为什么 `p++` 对链表是灾难：**
> Lecture 5 里 `p++` 之所以有效，是因为数组元素**连续存储**——地址加 `sizeof(T)` 恰好到下一个元素。
> 链表节点由 `new` 在堆上**各自独立分配**，地址之间毫无规律。`p++` 只是把 p 的数值加了 `sizeof(Node)`，指向的几乎肯定是**不属于任何节点的内存**——未定义行为。
> **链表遍历只有唯一正确的移动方式：`p = p->next`。**

---

## 4. Arrays vs Linked Lists

| Operation | Array / vector | Linked list |
|-----------|---------------|-------------|
| Read element *i* | use its index — **O(1)** | follow links from the head — **O(i)** |
| Insert after a **known** position | shift the following values — O(n) | reconnect a few links — **O(1)** |
| Storage | contiguous elements | a value and link(s) per node |
| Grow the sequence | vector reallocates | allocate another node |

> ⚠️ **Two separate costs:** *Finding a position and changing its links are separate costs.*
> "Insert is O(1)" is only true **after you already hold the predecessor**. Walking to position *i* still costs O(i).
>
> *Frequent indexing or full scans often favor vector and its contiguous storage.*

---

## 5. Singly Linked List Operations

All six core operations below follow one discipline:

> **Before changing a link, preserve access to the nodes you still need.**

### 5.1 Building a list

```cpp
Node* buildList(const vector<int>& values) {
    Node* head = nullptr;
    Node* tail = nullptr;
    for (int value : values) {
        Node* fresh = new Node{value, nullptr};
        if (head == nullptr) head = fresh;   // first node
        else tail->next = fresh;             // link after old tail
        tail = fresh;                        // advance tail
    }
    return head;
}
```

*Keep the first node in `head` and the last node in `tail`.* Appending is then O(1) per value.

### 5.2 Traversing

```cpp
for (Node* p = head; p != nullptr; p = p->next) {
    cout << p->value << ' ';
}
```

The loop shape is **identical** to the array-index loop and the iterator loop (Lectures 4–5):

| | init | condition | advance | access |
|---|---|---|---|---|
| Array | `i = 0` | `i != n` | `++i` | `a[i]` |
| Iterator | `it = v.begin()` | `it != v.end()` | `++it` | `*it` |
| **Linked list** | `p = head` | `p != nullptr` | `p = p->next` | `p->value` |

*The cursor moves. The caller's head stays unchanged.*

### 5.3 Searching

```cpp
Node* findNode(Node* head, int target) {
    Node* p = head;
    while (p != nullptr && p->value != target)
        p = p->next;
    return p;   // found → the node; absent → nullptr
}
```

*If the value is absent, `p` eventually becomes `nullptr`.*

> **中文详解 — `&&` 的顺序为什么反过来就崩：**
> `p != nullptr && p->value != target` 依赖 **短路求值（short-circuit evaluation）**：
> 先确认 p 非空，才允许读 `p->value`。
> 若写成 `p->value != target && p != nullptr`，当 p 走完链表变成 `nullptr` 时，左边会先执行 `nullptr->value` ——空指针解引用，未定义行为。
> **所有"先判空、再用成员"的条件，判空必须写在 `&&` 左边。**

### 5.4 Inserting after a known node

```cpp
Node* fresh = new Node{value, p->next};  // ① fresh adopts the OLD successor
p->next = fresh;                         // ② then p adopts fresh
```

*First preserve the old successor. Then connect p to fresh.*

### 5.5 Inserting at the head

```cpp
void pushFront(Node*& head, int value) {
    Node* fresh = new Node{value, head};  // fresh points at the old head
    head = fresh;                         // head moves to fresh
}
```

> **中文详解 — `Node*&` 是引用，不是装饰：**
> `head` 是调用者手里的一个指针变量。函数要把"头"换掉，就必须改**调用者的那个变量**。
> Lecture 4 的规则在这里原样生效：值传递 `Node* head` 只改副本，函数返回后调用者的 head 依旧指向旧头——新节点直接"挂空"，链表看起来毫无变化（还泄漏了一个节点）。
> **`Node*& head` = "head 指针本身的别名"**，这是 Lectures 4+5 知识在数据结构里的第一次实战合流。

### 5.6 Removing the head

```cpp
void popFront(Node*& head) {
    if (head == nullptr) return;
    Node* victim = head;      // remember the node to destroy
    head = head->next;        // move head FIRST
    delete victim;            // destroy SECOND
}
```

*Move head before deleting the old first node.*

### 5.7 Removing the node after p

```cpp
void eraseAfter(Node* p) {
    if (p == nullptr || p->next == nullptr) return;
    Node* victim = p->next;
    p->next = victim->next;   // bypass victim (victim still alive here)
    delete victim;
}
```

*Bypass victim, then delete it. **Never read `victim->next` afterwards.***

> **中文详解 — 插入和删除共用一个铁律：**
> 改链接的顺序永远是 **"先保信息，再改结构，最后释放"**：
> - 插入：`fresh->next = p->next`（保存旧后继）→ `p->next = fresh`（改结构）
> - 删除：`victim` 记住目标 → `p->next = victim->next`（趁 victim 还活着取出它的后继）→ `delete victim`
>
> 一旦 `delete` 执行，victim 的内存就"还给了系统"——再读 `victim->next` 就是 **Use After Free（Lecture 5 的三大内存灾难之一）**。

### 5.8 Releasing the whole list

```cpp
void clearList(Node*& head) {
    while (head != nullptr) {
        Node* savedNext = head->next;   // save successor WHILE node is alive
        delete head;
        head = savedNext;
    }
}
```

*Save the successor while the node is still alive.* When the loop ends, the caller's `head` is `nullptr` — no leak, no dangling caller pointer.

---

## 6. Two Exam Questions on Link Rewiring

### 6.1 Insertion order (lecture multiple choice)

Insert `fresh` between `p` and its old successor. Which order is correct?

| Option | Code | Verdict |
|--------|------|---------|
| A | `p->next = fresh; fresh->next = p->next;` | ❌ — after line 1, `p->next` **is** `fresh`, so line 2 makes `fresh->next = fresh` (**self-loop**, old successor lost forever) |
| **B** | `fresh->next = p->next; p->next = fresh;` | ✅ — **save the old successor before replacing `p->next`** |

### 6.2 Deletion trace (Zhejiang University · postgraduate entrance exam)

Initially `1 → 5 → 2 → 3 → 6`. What remains?

```cpp
Node* p = head;
while (p->next != nullptr) {
    if (p->next->value <= p->value) {
        Node* victim = p->next;
        p->next = victim->next;
        delete victim;
    } else p = p->next;
}
```

**Trace:**

| Step | p | p->next | Test | Action |
|------|---|---------|------|--------|
| 1 | 1 | 5 | `5 <= 1` false | advance p → 5 |
| 2 | 5 | 2 | `2 <= 5` true | **delete 2**; p **stays** at 5; new successor is 3 |
| 3 | 5 | 3 | `3 <= 5` true | **delete 3**; p stays at 5; new successor is 6 |
| 4 | 5 | 6 | `6 <= 5` false | advance p → 6 |
| 5 | 6 | nullptr | loop ends | stop |

**Result: `1 → 5 → 6` (option B).**

> **中文详解 — 本题的灵魂："删除后 p 动不动？"**
> - **删除分支：p 原地不动。** 因为 `p->next` 已经换了新人，必须立刻复查"新后继"是否也 `<= p->value`——所以 2 和 3 被连续删掉。
> - **保留分支：p 前进一步。** 当前后继已确认安全，才轮到下一个。
>
> *After deleting a node, keep p in place and check its new successor.*
> 考研链表题最爱考这种"p 是否移动"的分支逻辑；画表格逐步追踪（如上）是零失误的解法。

---

## 7. Reversing a Linked List (LeetCode 206)

**Task:** reverse a singly linked list and return its new head.
`10 20 30 40` → `40 30 20 10`. *Reconnect the existing nodes. Keep their values unchanged.*

### The four-step rhythm

```cpp
Node* reverseList(Node* head) {
    Node* previous = nullptr;
    Node* current  = head;
    while (current != nullptr) {
        Node* savedNext = current->next;  // ① save the unprocessed suffix
        current->next   = previous;       // ② reverse this one link
        previous        = current;        // ③ previous advances
        current         = savedNext;      // ④ current advances via the SAVED link
    }
    return previous;                      // current==nullptr ⇒ previous is the new head
}
```

**Program anatomy:**

1. Start `previous` at `nullptr` and `current` at `head`.
2. Save the successor **before** reversing each link.
3. Return `previous` after `current` reaches `nullptr`.

**Easy to get wrong:**

- Write the returned pointer back to `head` (`head = reverseList(head);`).
- Test an **empty list, one node, and two nodes**.
- Release the list starting from the **new** head.

> **中文详解 — 为什么第一步必须是 savedNext：**
> 第②步 `current->next = previous` 会**覆盖** current 原本指向后继的唯一线索。
> 若不先用 `savedNext` 把"还没处理的后缀"存起来，后缀整段丢失——遍历变成死循环或直接崩。
> 这仍然是 §5 那条铁律的变体：**在改写任何链接之前，先用一个指针把"还需要的部分"抓住。**
> （*Keep the unprocessed suffix reachable.*）

---

## 8. Doubly Linked Lists

```cpp
struct DNode { int value; DNode* prev; DNode* next; };
struct DList { DNode* head = nullptr; DNode* tail = nullptr; };
```

```
head → [10] ↔ [20] ↔ [30] ← tail
      nullptr           nullptr
```

- `prev` gives **direct access to the predecessor** of a known node.
- `DList` simply groups the two endpoint pointers.
- **Invariant:** for a nonempty list, `head->prev` and `tail->next` are `nullptr`.

### 8.1 Appending

```cpp
void append(DList& list, int value) {
    DNode* fresh = new DNode{value, list.tail, nullptr};  // prev = old tail
    if (list.tail != nullptr) list.tail->next = fresh;
    else                      list.head = fresh;          // empty list: head too!
    list.tail = fresh;
}
```

*For an empty list, set head to fresh as well.*

### 8.2 Traversing both directions

```cpp
for (DNode* p = list.head; p != nullptr; p = p->next) cout << p->value << ' ';  // 10 20 30
for (DNode* p = list.tail; p != nullptr; p = p->prev) cout << p->value << ' ';  // 30 20 10
```

*Use the same stopping condition in either direction.*

### 8.3 Inserting between two nodes

```cpp
void insertBefore(DList& list, DNode* pos, int value) {
    if (pos == nullptr) { append(list, value); return; }   // null pos ⇒ append
    DNode* fresh = new DNode{value, pos->prev, pos};
    if (pos->prev != nullptr) pos->prev->next = fresh;
    else                      list.head = fresh;           // inserting at the front
    pos->prev = fresh;
}
```

*At the front, update head. A null pos means append.*

### 8.4 Removing a given node

```cpp
void eraseNode(DList& list, DNode* node) {
    if (node == nullptr) return;
    if (node->prev != nullptr) node->prev->next = node->next;
    else                       list.head = node->next;    // node was the head
    if (node->next != nullptr) node->next->prev = node->prev;
    else                       list.tail = node->prev;    // node was the tail
    delete node;
}
```

*Reconnect both neighbors before destroying node.*

### 8.5 Endpoint cases — memorize this table

| Operation | head afterwards | tail afterwards |
|-----------|-----------------|-----------------|
| Insert into an empty list | the new node | the new node |
| Delete the first of several | old head's successor | unchanged |
| Delete the last of several | unchanged | old tail's predecessor |
| Delete the only node | `nullptr` | `nullptr` |

*Check empty and single-node cases every time you change an endpoint.*

### 8.6 Releasing a doubly linked list

```cpp
void clearDoubly(DList& list) {
    while (list.head != nullptr) {
        DNode* savedNext = list.head->next;
        delete list.head;
        list.head = savedNext;
    }
    list.tail = nullptr;
}
```

*Only follow next during cleanup. Do not use old prev links* (they dangle as soon as their target is freed).

### 8.7 Move-to-front fill-in-the-blanks (Stanford University · final exam)

Move node 6 to the front by changing links only (no `new`/`delete`).
Before: `8 ↔ 3 ↔ 6` → After: `6 ↔ 8 ↔ 3`.

```cpp
if (front == toMove) return;
// First detach toMove from its neighbors:
toMove->prev->next = toMove->next;
if (toMove->next != nullptr) toMove->next->prev = toMove->prev;
// Then attach at the front:
toMove->prev = ___(1)___;
toMove->next = ___(2)___;
front->prev  = toMove;
front        = ___(3)___;
```

**Answers:** (1) `nullptr` (2) `front` (3) `toMove`

> **中文详解 — "先摘下，再戴上"（detach-then-attach）：**
> 所有"移动节点"的操作都是两阶段：
> 1. **Detach（摘下）**：让 toMove 的左右邻居互相指向对方，toMove 变成"自由身"——这一步和 `eraseNode` 的前半部分一模一样。
> 2. **Attach（戴上）**：把 toMove 缝到新位置——四个链接一个不能少：toMove 自己的 `prev`/`next`、新位置的 `front->prev`、最后更新 `front` 本身。
>
> 双向链表每动一个节点，**最多要维护 4 条链接**（节点的两条 + 左右邻居各一条）。漏任何一条，正向遍历可能看不出问题，反向遍历立刻露馅。

### 8.8 Test in both directions

| Test (fresh list each time) | Forward order | Backward order |
|------------------------------|---------------|----------------|
| Move 6 in `8,3,6,1` | `6,8,3,1` | `1,3,8,6` |
| Move the tail 1 | `1,8,3,6` | `6,3,8,1` |
| Move the head 8 | `8,3,6,1` | `1,6,3,8` |
| Move the only node 8 | `8` | `8` |

> ⚠️ *Correct forward output does not prove that prev is correct.*
> **双向链表的测试必须正、反各跑一遍**——只验证 `next` 方向，等于只测了一半的代码。

---

## 9. Circular Linked Lists

```
        ┌──────────────────────┐
        ↓                      │
head = tail->next → [10] → [20] → [30] = tail
```

*The last node links back to the first node.* We implement a singly linked circle using **one tail pointer** — because `tail->next` **is** the head.

| Direction | Linear ending | Circular ending |
|-----------|--------------|-----------------|
| Singly linked | `last->next` is `nullptr` | `last->next` is `head` |
| Doubly linked | `head->prev` and `tail->next` are `nullptr` | `head->prev` is `tail`; `tail->next` is `head` |

### 9.1 Building / front-insertion

```cpp
void circlePushFront(Node*& tail, int value) {
    Node* fresh = new Node{value, nullptr};
    if (tail == nullptr) {
        fresh->next = fresh;   // the first node points to ITSELF
        tail = fresh;
    } else {
        fresh->next = tail->next;   // fresh takes the old head's place
        tail->next  = fresh;        // old tail now points to fresh
    }
}
```

*The first node points to itself. Keep tail unchanged — the new head is `tail->next`.*

### 9.2 Appending — an elegant reuse

```cpp
void circlePushBack(Node*& tail, int value) {
    circlePushFront(tail, value);   // insert after the old tail
    tail = tail->next;              // then move tail onto the new node
}
```

*After inserting after the old tail, move tail onto the new node.* One `tail` pointer gives both ends in O(1).

### 9.3 One complete lap

```cpp
if (tail != nullptr) {
    Node* start = tail->next;   // start at the head
    Node* p = start;
    do {
        cout << p->value << ' ';
        p = p->next;
    } while (p != start);       // stop after exactly one lap
}
```

> **中文详解 — 为什么必须是 `do-while`：**
> 循环链表的停止条件是"**回到起点**"，而出发时 p **就在**起点。
> 若用 `while (p != start)`，条件在第一次迭代前就为 false——一个节点都不会处理。
> `do-while` 的语义恰好是"**先处理第一个节点，再测试是否回来了**"（*Process the first node before testing whether we are back*）。
> 遇到"起点即终点"的遍历，先想 `do-while`。

### 9.4 Insert / erase inside a circle

```cpp
void circleInsertAfter(Node*& tail, Node* p, int value) {
    Node* fresh = new Node{value, p->next};
    p->next = fresh;
    if (p == tail) tail = fresh;      // inserted after tail ⇒ fresh is the new tail
}

void circleEraseAfter(Node*& tail, Node* previous) {
    if (tail == nullptr) return;
    Node* victim = previous->next;
    if (victim == previous) tail = nullptr;         // only node ⇒ circle becomes empty
    else {
        previous->next = victim->next;
        if (victim == tail) tail = previous;        // deleted tail ⇒ tail steps back
    }
    delete victim;
}
```

*Deleting tail moves tail to previous. Deleting the only node empties the circle. Check tail before reading `tail->next`.*

### 9.5 Releasing a circle — break, then reuse

```cpp
void clearCircle(Node*& tail) {
    if (tail == nullptr) return;
    Node* head  = tail->next;
    tail->next  = nullptr;     // ① cut the return edge ⇒ now a LINEAR list
    tail        = nullptr;
    clearList(head);           // ② reuse the linear cleanup from §5.8
}
```

*Break the circle first, then reuse the linear-list cleanup.*

> **中文详解 — 这是"问题规约"的范本：**
> 环形结构没有 `nullptr` 终点，线性 `clearList` 的循环条件 `while (head != nullptr)` 会**永远转圈**。
> 教授的解法不是重写一个环形清理，而是**先切断回边把新问题变成已解决的老问题**——"规约（reduction）"思想在算法课里会反复出现。

### 9.6 LeetCode 1823 · Find the Winner of the Circular Game (Josephus)

Players 1..n form a circle. Count k players **including the current one**, remove the kth, continue from the next.
`n = 5, k = 2`: remove 2, 4, 1, 5 → **player 3 wins**.

```cpp
Node* previous = tail;
while (previous->next != previous) {          // more than one player remains
    for (int count = 1; count < k; ++count)   // move k − 1 times…
        previous = previous->next;
    circleEraseAfter(tail, previous);         // …then remove the next node
}
int winner = previous->value;                 // only node left
delete previous;
return winner;
```

**Easy to get wrong:**

- **Count the current player as 1** — hence the loop moves only `k − 1` times. (*Move k − 1 times, then remove the next node.*)
- Keep the next counting start **after** a deletion (`previous` stays at the removed node's predecessor).
- Test `n = 1`, `k = 1`, and a round that **wraps past tail**.

---

## 10. Cycle Detection (LeetCode 141)

**Three different shapes — don't confuse them:**

| Shape | Description |
|-------|-------------|
| Linear list | `1→2→3→nullptr` |
| Circular list (by design) | every node reachable from every node; `last->next == head` |
| **Prefix followed by a cycle** (a bug) | `1→2→3→4→5→2↺` — some `next` points back into the middle |

> **The cycle need not return to head. Compare node ADDRESSES, not values.**

### Slow and fast pointers (Floyd's algorithm)

```cpp
bool hasCycle(Node* head) {
    Node* slow = head;
    Node* fast = head;
    while (fast != nullptr && fast->next != nullptr) {
        slow = slow->next;              // one link
        fast = fast->next->next;        // two links
        if (slow == fast) return true;  // met ⇒ cycle exists
    }
    return false;                       // fast hit nullptr ⇒ linear list
}
```

> **中文详解 — 直觉与三条纪律：**
> **直觉：** 若存在环，两个指针最终都进环；进环后 fast 每轮比 slow 多走 1 步，距离每轮缩小 1，**必定追上**（*fast gains one link per round and catches slow*）。若无环，fast 先到 `nullptr`，循环结束。
>
> **三条纪律（考试爱考）：**
> 1. **移动后再比较**（*Compare after moving, not at the starting position*）——初始时 `slow == fast == head`，先比较会误判一切链表都有环。
> 2. **循环条件必须同时检查 `fast` 和 `fast->next`**——否则 `fast->next->next` 可能对空指针解引用。
> 3. **算法只改本地指针，不改链表**（*The algorithm changes only its local pointers, not the list*）——这是面试/考试判断"算法是否原地"的标准。

---

## 11. Dummy Head: A Convenient Design

Add an extra node **before** the data; its stored value is never used.

```cpp
Node dummy{0, head};        // stack node whose next is the old head
Node* p = &dummy;           // p now has a predecessor even for the first data node
if (p->next != nullptr) {   // example: delete the first data node
    Node* victim = p->next;
    p->next = victim->next;
    delete victim;
}
head = dummy.next;          // write the (possibly changed) head back
```

> **中文详解 — 哑节点（Dummy Head / Sentinel）为什么能消灭边界分支：**
> 回顾 §5.5–5.7：头部操作总要单独处理"空表"和"第一个节点"两种特殊情况，因为**第一个数据节点没有前驱**。
> 哑节点的设计让**每个数据节点（包括第一个）都有前驱**——头插、头删、中间插删从此共用**同一份代码**：
>
> - *A convenient design: even the first data node has a predecessor.*
> - *The same insertion and deletion code also works at the front.*
>
> 代价只是栈上多一个临时 `Node`（不用 `new`，无需 `delete`）。
> **LeetCode 链表题的标准起手式**：`Node dummy{0, head};` ——把三个分支压缩成一个。

---

## 12. Summary

> **A linked list stores order through links.** Singly, doubly and circular representations support different ways of reaching and modifying nodes.
>
> **Before changing a link, preserve access to the nodes you still need.** After the change, check the endpoints, the stopping condition and each node's lifetime.

**The four design axes:**

| Axis | Options | Consequence |
|------|---------|-------------|
| Link count | singly / doubly | doubly costs one more pointer per node but gives O(1) predecessor access |
| Ending | linear / circular | circular removes the `nullptr` terminator — stopping must be "one lap" |
| Endpoints kept | head / head+tail / tail-only (circle) | determines which operations are O(1) |
| Sentinel | none / dummy head | dummy head unifies front and interior cases |

---

## 13. Exam Checklist

| # | Rule | Trap if violated |
|---|------|------------------|
| 1 | Advance with `p = p->next`, never `p++` | `p++` steps by `sizeof(Node)` into unowned memory — UB |
| 2 | Insert: `fresh->next = p->next` **before** `p->next = fresh` | reversed order ⇒ self-loop, successor lost |
| 3 | Delete: bypass/save **before** `delete` | `victim->next` after `delete victim` = Use After Free |
| 4 | Functions that replace `head`/`tail` take `Node*&` | by-value `Node*` ⇒ caller's pointer unchanged, list silently unmodified |
| 5 | Reverse: `savedNext` before flipping each link; return `previous` | suffix lost / new head never recorded |
| 6 | After deleting in a loop, keep `p` in place and re-check its new successor | skipping nodes or double-advancing (Zhejiang exam) |
| 7 | Circular traversal uses `do-while` from `tail->next` | `while` exits immediately (start == stop) |
| 8 | Doubly linked edits maintain **up to 4 links**; test both directions | forward-only tests miss broken `prev` chains |
| 9 | `clearCircle`: cut the circle, then reuse `clearList` | linear cleanup on a circle never terminates |
| 10 | Cycle check: move first, then compare; guard `fast` and `fast->next` | false positive at start / null dereference |
| 11 | `delete` a node ⟹ every alias to it dangles | Lecture 5: Use After Free, Double Delete |
| 12 | Josephus: count current player as 1 ⇒ move `k − 1` times | off-by-one removes the wrong player |

---

## Appendix: Quick Self-Test

**Q1.** In `findNode`, why must the condition be `p != nullptr && p->value != target` and not the reverse order?

**Q2.** `pushFront(Node* head, int v)` (by value) compiles fine. What goes wrong at runtime?

**Q3.** During reversal, what happens if `current->next = previous` executes **before** `savedNext = current->next`?

**Q4.** For Josephus `n = 5, k = 2`, why does `for (count = 1; count < k; ++count)` move `previous` exactly once?

**Q5.** Why is "forward output correct" insufficient evidence that a doubly linked list edit is correct?

<details>
<summary>Answers</summary>

**A1.** `&&` short-circuits left to right. With the reversed order, when `p` becomes `nullptr` the left operand dereferences it (`p->value`) before the null check runs — undefined behavior. The null check must guard the member access.

**A2.** The function updates only its **local copy** of `head`. The caller's `head` still points to the old first node, so the new node is unreachable (and leaked). `Node*&` is required to modify the caller's pointer — the Lecture 4 reference-parameter rule.

**A3.** `savedNext` would capture `previous` (the just-written link) instead of the true successor. The unprocessed suffix becomes unreachable; traversal either loops forever or walks into freed/lost memory.

**A4.** `previous` starts **at** the current player, who counts as 1. Reaching the kth player therefore needs only `k − 1` further moves; with `k = 2` that is one move, leaving `previous` right before the player to remove.

**A5.** A doubly linked edit touches both `next` and `prev` links. A broken `prev` chain does not affect forward traversal at all — only backward traversal exposes it. Hence the professor's rule: *correct forward output does not prove that prev is correct*.
</details>
