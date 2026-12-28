---
title: "CSC3200 Lecture 06｜Linked Lists 链表：从零理解到题目实战"
course: CSC3200
lecture: 6
topic: Linked Lists
source: lecture-06-linked-lists-student.pdf
tags:
  - CSC3200
  - 数据结构
  - LinkedList
  - C++
  - Obsidian笔记
---

# CSC3200 · Lecture 06：链表（Linked Lists）——引导式中文详解

> [!info] 笔记说明
> - 对应原讲义 **Lecture 6: Linked Lists**（共 58 页）。小节后的 `Pxx` 表示原 PDF 页码，便于对照。
> - 采用“**先理解为什么 → 再看内存示意 → 再读代码 → 最后做题**”的学习顺序，而不是逐页生硬翻译。
> - **加粗中文 + 英文** 是建议同时记住的课堂术语。代码均采用 C++；涉及的示意图是文字重画，不表示真实内存地址。
> - 部分讲义的答案被直接放在幻灯片上；本笔记将它们改写为可自行追踪的推理过程。

## 0. 先建立知识地图：这节课究竟要学什么？（P01–P12）

**本讲核心问题：当一串数据需要频繁改变前后顺序时，我们如何不靠挪动所有元素来维护它？**

从最简单的序列 `10, 20, 30` 开始：

- **数组 / 动态数组（Array / `vector`）**：元素通常连续存放，按下标定位特别快，但在中间插入元素往往需要整体移动后面的数据。
- **链表（Linked List）**：每个节点除了存数据，还保存“下一个节点在哪里”。修改顺序通常只需要改几个链接，但不能直接按下标跳到第 $i$ 个节点。

本讲学习路线：

1. 复习指针和内存：如何通过地址找到节点？
2. 认识**单向链表（Singly Linked List）**：创建、遍历、查找、插入、删除、释放。
3. 完成两个课堂选择题与 **LeetCode 206 链表反转**。
4. 认识**双向链表（Doubly Linked List）**：为什么多一个 `prev`，操作变得更方便？
5. 完成 **Move to Front（移到表头）** 填空题。
6. 认识**循环链表（Circular Linked List）**，完成 **LeetCode 1823 圆圈游戏**。
7. 认识一般的**环（Cycle）**，用**快慢指针（Slow and Fast Pointers）**完成 **LeetCode 141**。
8. 学会**哑节点（Dummy Head / Sentinel Node）**，用统一方法处理头节点边界。

**贯穿全讲的一条主线**：每次改动指针前，都要先回答三个问题：

1. **要保留哪条旧链接？**
2. **修改后哪些节点还必须可达（reachable）？**
3. **头、尾、空表、单节点会不会因此改变？**

---

## 1. 学链表之前：把值、引用、指针彻底分开（P02–P03）

### 1.1 三种访问变量的方式

```cpp
int x = 10;   // x 是一个 int 对象
int& r = x;   // r 是 x 的引用（Reference），即别名
int* p = &x;  // p 是指针（Pointer），其值是 x 的地址
```

想象 `x` 住在“房间 100 号”，里面放着整数 `10`：

```text
变量名        存储的意义
x            10                  （房间里的值）
r            x 的另一个名字         （同一个房间）
p            地址 &x              （记录房间号码的纸条）
*p           10                  （根据房间号码取出的值）
```

- `&x`：**取地址（Address-of）**，表示“`x` 在哪里”。
- `p`：指针变量本身，里面保存一个地址。
- `*p`：**解引用（Dereference）**，访问指针指向的对象。
- `r`：引用不是普通的可重新指向其他对象的指针；定义后绑定在 `x` 上。

```cpp
*p = 25;          // 通过 p 修改 x
// 此时 x == 25，r == 25
```

> [!warning] 很重要
> `*p` 只有在 `p` 确实指向一个仍然存在的、可访问的对象时才安全。`p == nullptr` 或 `p` 已经悬空时不能解引用。

### 1.2 `Node*`、`->`、`new`、`delete` 分别做什么？

```cpp
struct Node {
    int value;
    Node* next;
};

Node* p = new Node{10, nullptr};
cout << p->value;     // 输出 10
p->value = 20;       // 等价于 (*p).value = 20

delete p;            // 释放该动态分配节点
p = nullptr;         // 避免继续误用此变量中的旧地址
```

逐句解释：

1. `struct Node` 定义一种节点类型：包含 `value` 和 `next` 两个成员。
2. `new Node{10, nullptr}` 创建一个动态分配的节点，并返回它的地址。
3. `Node* p` 保存这个地址。注意：**`p` 和节点不是同一个对象**。
4. `p->value` 是“先根据地址找到节点，再访问成员”；它等价于 `(*p).value`。
5. `delete p` 终止这个节点的生命周期并释放对应内存；`p` 的旧地址此后是**悬空指针（Dangling Pointer）**。
6. `p = nullptr` 只清空了这个指针变量。如果还有别的指针指向已释放的节点，它们仍会悬空。

理解下面这句是读懂整讲的基础：

```cpp
p = p->next;
```

它的含义是：**从 `p` 当前指向的节点中，读取 `next` 保存的地址，再让 `p` 指向那个地址**。它不是移动内存中的对象，也不是 `p++`。

---

## 2. 链表为什么存在？它和数组到底有什么差别？（P04–P13）

### 2.1 节点与链接（Node and Link）

```text
head
 |
 v
[10 | next] ---> [20 | next] ---> [30 | nullptr]
```

- **节点（Node）**：存放一个值和一个（或多个）指针的对象。
- **头指针（Head Pointer）**：指向第一个节点。
- **后继节点（Successor）**：沿 `next` 找到的下一个节点。
- **空指针（Null Pointer）**：`nullptr`，在线性单向链表中用于表示没有下一个节点。
- **可达性（Reachability）**：能否从 `head` 不断沿 `next` 找到某个节点。

⚠️ 图上节点排成一行，只是方便画图；它们在真实内存中**不需要连续**。

### 2.2 用插歌单的场景想清楚“链接”

歌单是：

```text
A → B → C → D
```

想在 `B` 后面插入 `X`：

- 用 `vector` 存储，`C`、`D` 通常需要挪位置，给 `X` 腾空。
- 用链表存储，保持 `A/B/C/D` 节点原地不动，只把 `B` 的后继改为 `X`，并让 `X` 指向 `C`。

```text
修改前：B ─────────> C

修改后：B ──> X ──> C
```

由此得出**条件性优势**：如果我们**已经拿到指向 B 的有效指针**，链表插入只需常数次数的链接更新，是 $O(1)$。但如果我们只知道“插到第 100 个元素后面”，先找那个位置依然要沿链遍历，通常是 $O(n)$。

### 2.3 `vector` 与链表的真实对比

| 操作 / 属性 | `vector` | 单向链表 |
|---|---|---|
| 根据下标读取第 $i$ 个元素 | $O(1)$ | $O(n)$（从头走） |
| 已知前驱，插入其后 | 通常 $O(n)$（元素移动） | $O(1)$ |
| 已知前驱，删除其后 | 通常 $O(n)$ | $O(1)$ |
| 遍历全部元素 | $O(n)$，缓存局部性通常较好 | $O(n)$，需沿指针跳转 |
| 每个元素的额外存储 | 无节点指针，但可能有额外容量 | 至少一个 `next` 指针 |
| 位置关系 | 由连续下标表示 | 由节点之间的链接表示 |

> [!tip] 考试常见陷阱
> **“链表中插入是 $O(1)$”不代表“找到插入位置也是 $O(1)$”。** 必须明确操作开始时已知什么：`head`、前驱节点 `p`、目标节点本身，还是索引。

### 2.4 三个应用直觉（P07–P10）

**（1）浏览器历史（Browser History）**

从 `A ↔ B ↔ C ↔ D` 回退到 `B` 后再访问 `E`，就可能形成 `A ↔ B ↔ E`。这里既要向前也要向后，因此双向链接很自然。但真正的浏览器实现可能使用其他组合结构，讲义提供的是简化模型。

**（2）最近最少使用缓存（Least Recently Used Cache, LRU Cache）**

```text
最新 ← B → A → C → 最久未使用
```

使用 B 后，把 B 移到最前；装入 D 且容量已满时，淘汰尾部 C：

```text
D → B → A
```

双向链表能高效调整已知节点的顺序；**哈希表（Hash Table）** 负责根据键快速找到对应节点。因此经典 LRU 往往是 **Hash Map + Doubly Linked List** 的组合，而不是仅靠链表完成所有操作。

**（3）轮转调度（Round-Robin Scheduling）**

任务 `A → B → C → A → …` 一轮接一轮，没有天然的 `nullptr` 终点，这就是循环链表的直觉。

---

## 3. 单向链表（Singly Linked List）：从创建到释放（P11–P21）

### 3.1 定义与不变量（Invariant）

我们沿用以下节点类型：

```cpp
struct Node {
    int value;
    Node* next;
};
```

一个**线性单向链表（Linear Singly Linked List）**满足：

1. 空表：`head == nullptr`。
2. 非空表：`head` 指向第一个有效节点。
3. 末尾节点：`last->next == nullptr`。
4. 从 `head` 沿 `next` 能访问全部节点，没有意外形成环。

这种操作后必须维持的条件称作**不变量（Invariant）**。指针代码对不对，检查不变量比死记每一行更靠谱。

### 3.2 创建链表：`head` 和 `tail` 为什么都要有？（P14）

假设输入为 `[10, 20, 30]`，我们希望逐个追加到表尾。

```cpp
Node* buildList(const vector<int>& values) {
    Node* head = nullptr;
    Node* tail = nullptr;

    for (int value : values) {
        Node* fresh = new Node{value, nullptr};

        if (head == nullptr) {
            head = fresh;               // 第一颗节点，同时是头
        } else {
            tail->next = fresh;         // 接到原尾节点后面
        }
        tail = fresh;                   // 更新尾指针
    }
    return head;
}
```

**手动走一遍：**

| 读入值 | 操作 | 链表 | `head` | `tail` |
|---|---|---|---|---|
| 开始 | 初始化 | 空 | `nullptr` | `nullptr` |
| 10 | 首节点，头尾都指向它 | `10 → null` | 10 | 10 |
| 20 | 原尾连 20，尾指针后移 | `10 → 20 → null` | 10 | 20 |
| 30 | 原尾连 30，尾指针后移 | `10 → 20 → 30 → null` | 10 | 30 |

为什么 `tail = fresh` 要**无论首次还是后续都执行**？因为下一轮追加必须知道当前的尾节点。

> [!important] 边界情况
> 空输入时循环一次都不执行，返回 `nullptr`；这正是正确的空链表。记得释放这段代码通过 `new` 创建的节点。

### 3.3 遍历（Traversal）：游标和头指针的区别（P15）

```cpp
for (Node* p = head; p != nullptr; p = p->next) {
    cout << p->value << ' ';
}
```

遍历分成三段：

1. `Node* p = head`：令**游标（Cursor）** `p` 从第一个节点出发。
2. `p != nullptr`：只在游标指向有效节点时访问它。
3. `p = p->next`：沿实际链接向后走一步。

`p` 是新的指针变量；改变 `p` **不会改变调用方的 `head`**。当 `p` 走到 `nullptr` 时遍历结束。

容易混淆的两个写法：

```cpp
p = p->next;  // 正确：沿链表前进
p++;         // 错误：做指针算术，不是沿 next 前进
```

### 3.4 查找（Search）（P16）

```cpp
Node* findNode(Node* head, int target) {
    Node* p = head;
    while (p != nullptr && p->value != target) {
        p = p->next;
    }
    return p;
}
```

函数可能返回两种结果：

- 找到：返回**真正指向该节点的指针**，后面可以用它修改链接。
- 没找到：返回 `nullptr`，调用方使用前必须先判断。

`&&` 的**短路求值（Short-Circuit Evaluation）**很关键：先检查 `p != nullptr`，只有它为真才会求 `p->value`，否则访问空指针是错误的。查找复杂度最坏 $O(n)$。

### 3.5 在已知 `p` 后插入：真正需要理解的是“不能断线”（P17、P22）

目标：

```text
原来： p(10) ───────────> 30
插入： p(10) ───> 20 ───> 30
```

正确步骤：

```cpp
// 前提：p != nullptr，且 p 是链表中的有效节点
Node* fresh = new Node{20, p->next};  // ① 新节点先接旧后继
p->next = fresh;                      // ② 前驱再接新节点
```

为什么顺序重要？把讲义 P22 的选择题拆开：

**错误选项 A：**

```cpp
p->next = fresh;
fresh->next = p->next;
```

第一句执行后，`p->next` 已经指向 `fresh`。于是第二句事实上变成：

```cpp
fresh->next = fresh;  // 自己指向自己！
```

原来的 30 不再能从 `p` 正常到达，还意外形成了一个自环。**不是最后一行“没接上”，而是第一行太早覆盖了旧后继地址。**

**正确选项 B：**

```cpp
fresh->next = p->next;  // 先记住 30
p->next = fresh;        // 再改 10 的指向
```

> [!success] 核心原则
> **先保存 / 连接旧后继，再覆盖原先的链接。** 这条规则贯穿链表插入、删除、反转和释放。

### 3.6 在表头插入：为什么参数写 `Node*& head`？（P18）

```cpp
void pushFront(Node*& head, int value) {
    Node* fresh = new Node{value, head};
    head = fresh;
}
```

在原表 `10 → 20 → 30` 前插入 5：

```text
先： fresh(5) ───> 10 → 20 → 30
后： head ───> fresh(5) ───> 10 → 20 → 30
```

这次被更新的是**调用者原有的头指针变量**，而不是节点的一个成员，因此使用 **指针的引用（Reference to Pointer）**：`Node*& head`。

```cpp
Node* head = nullptr;
pushFront(head, 10);
pushFront(head, 5);
// head 指向 5，链表为 5 → 10
```

对比：

| 函数形参 | 函数里 `head = fresh` 会怎样？ |
|---|---|
| `Node* head` | 只改变函数形参这一份指针，调用者的头指针不变 |
| `Node*& head` | 改变调用者原本的那个头指针变量 |

**注意**：即使形参是普通 `Node* head`，通过 `head->value = ...` 仍能修改它指向的节点；两者差别在于**是否能修改指针变量本身**。

### 3.7 删除表头（P19）

```cpp
void popFront(Node*& head) {
    if (head == nullptr) return;
    Node* victim = head;       // 保存待删除节点
    head = head->next;         // 先让表头指向后继
    delete victim;             // 再释放旧表头
}
```

为什么不能先 `delete head` 再写 `head = head->next`？因为删除后已无法合法访问旧头节点的 `next` 成员：这叫**释放后使用（Use After Free）**。

### 3.8 删除 `p` 后面的节点（P20）

```cpp
void eraseAfter(Node* p) {
    if (p == nullptr || p->next == nullptr) return;

    Node* victim = p->next;     // ① 记住待删节点
    p->next = victim->next;     // ② 绕过它，保持后半段连通
    delete victim;              // ③ 释放节点
}
```

示意：

```text
删除前：10(p) → 20(victim) → 30
删除后：10(p) ────────────→ 30
                     20 已释放
```

此函数需要**前驱（Predecessor）** `p`，不是要删的 `victim`；因为单向链表节点只知道后继，不知道前驱。如果只给要删除的节点，处理一般情形就不那么直接。

### 3.9 释放整条链表（Cleanup / Memory Management）（P21）

```cpp
void clearList(Node*& head) {
    while (head != nullptr) {
        Node* savedNext = head->next;  // 在释放前记住下一个
        delete head;                   // 释放当前节点
        head = savedNext;              // 继续处理剩余链表
    }
}
```

想一想：循环每执行一轮，未释放的后半段会变成新的 `head`，因此最后 `head == nullptr`。这段代码兼容空表和单节点表。

**生命周期（Lifetime）与拥有关系（Ownership）**：讲义示例通过 `new` 创建节点，因此我们负责相应的 `delete`，否则会造成**内存泄漏（Memory Leak）**。真实工程还可以使用标准容器、RAII、智能指针减少手动管理错误；但手写链表非常有助于理解指针。

---

## 4. 课堂重点题一：删除条件判断，为什么答案不是直觉中的结果？（P23–P24）

> [!question] 题目（基于讲义题意改写）
> 初始链表：`1 → 5 → 2 → 3 → 6`。程序检查 **`p` 的下一个节点**：如果下一个值不大于当前值，就删除下一个节点；否则 `p` 前进一步。最后剩下什么？

核心循环（补充了空表讨论；讲义此段默认 `head` 非空）：

```cpp
Node* p = head;
while (p != nullptr && p->next != nullptr) {
    if (p->next->value <= p->value) {
        Node* victim = p->next;
        p->next = victim->next;
        delete victim;
    } else {
        p = p->next;
    }
}
```

### 4.1 逐轮追踪：千万别凭感觉看结果

| 轮次 | 当前 `p` | `p->next` | 条件 `next <= p` | 采取的操作 | 剩余链表 |
|---|---:|---:|---|---|---|
| 开始 | 1 | 5 | `5 <= 1` 为假 | `p` 移到 5 | `1 → 5 → 2 → 3 → 6` |
| 第 2 次 | 5 | 2 | `2 <= 5` 为真 | 删除 2，`p` 不动 | `1 → 5 → 3 → 6` |
| 第 3 次 | 5 | 3 | `3 <= 5` 为真 | 删除 3，`p` 不动 | `1 → 5 → 6` |
| 第 4 次 | 5 | 6 | `6 <= 5` 为假 | `p` 移到 6 | `1 → 5 → 6` |
| 结束 | 6 | 空 | `p->next == nullptr` | 停止 | `1 → 5 → 6` |

**答案：B，剩余 `1, 5, 6`。**

### 4.2 为什么删除后 `p` 不往前走？

因为刚删除的是 **`p->next`**，不是 `p` 本身。删除 2 后，`5` 的新后继变成 3。**3 还没有被检查过，必须继续拿 5 与 3 比较。** 若此时让 `p = p->next`，就会跳过应当检查的节点，得到错误结果。

**适用记忆法：**

- **删除后继成功** → 保持前驱 `p` 原地，对“新后继”再判断。
- **没有删除** → `p` 向后走一格。

> [!warning] 关于原讲义代码的前提
> 幻灯片用的是 `while (p->next != nullptr)`，前提是 `head` 非空；如果链表允许为空，必须先排除 `p == nullptr`，如上面的更稳妥写法。

---

## 5. 核心算法：反转单向链表（Reverse Linked List / LeetCode 206）（P25–P27）

### 5.1 题目到底让你改变什么？

输入：

```text
head → 10 → 20 → 30 → 40 → null
```

输出：

```text
newHead → 40 → 30 → 20 → 10 → null
```

这里主要要求**把 `next` 链接反过来**，不是交换节点 `value`，也不是重新创建同样数字的新链表。

### 5.2 为什么至少需要三个指针？

设：

- `previous`：**已反转部分的表头**；最开始为空。
- `current`：**当前准备处理的节点**；最开始是旧表头。
- `savedNext`：**未处理部分的下一个节点**，防止原后继丢失。

循环开始时，可以把整条链表看成两段：

```text
已经反转：previous → ... → null
尚未处理：current → ... → null
```

每一轮把 `current` 从“尚未处理”搬到“已经反转”的最前面。

### 5.3 用 `10 → 20 → 30` 手工反转

初始：

```text
previous = null
current  = 10 → 20 → 30 → null
```

**第 1 轮：处理 10**

1. 保存 `savedNext = 20`。
2. 让 `10->next = nullptr`，旧的 10 不再指向 20。
3. `previous = 10`。
4. `current = 20`。

```text
已反转：10 → null
未处理：20 → 30 → null
```

**第 2 轮：处理 20**

1. 保存 `savedNext = 30`。
2. 让 `20->next = 10`。
3. `previous = 20`。
4. `current = 30`。

```text
已反转：20 → 10 → null
未处理：30 → null
```

**第 3 轮：处理 30**

1. `savedNext = nullptr`。
2. `30->next = 20`。
3. `previous = 30`。
4. `current = nullptr`。

结束，返回 `previous`：

```text
30 → 20 → 10 → null
```

### 5.4 完整、可直接用于 LeetCode 206 的 C++ 解法

> LeetCode 提供的节点类型是 `ListNode`，因此这里与课堂自定义的 `Node` 仅名称不同。

```cpp
class Solution {
public:
    ListNode* reverseList(ListNode* head) {
        ListNode* previous = nullptr;
        ListNode* current = head;

        while (current != nullptr) {
            ListNode* savedNext = current->next; // ① 保住剩余链表
            current->next = previous;           // ② 反向指向
            previous = current;                 // ③ 已反转部分扩展一格
            current = savedNext;                // ④ 继续处理下一格
        }
        return previous;                         // 反转后的新头
    }
};
```

**复杂度：**每个节点访问一次，时间 $O(n)$；只使用少量指针，额外空间 $O(1)$。

### 5.5 四个最容易犯的错误

1. **先反转再保存后继**：`current->next = previous; current = current->next;` 会让 `current` 回头走，丢失未处理链表。
2. **最终返回 `head`**：原头节点已经成为新尾节点，必须返回 `previous`。
3. **忘记更新调用者的头**：如果在课堂程序里写 `head = reverseList(head);` 才能用新头继续遍历/释放。
4. **忽略边界测试**：空表返回 `nullptr`；单节点仍是自身；两节点能检查指针方向是否正确。

> [!example] 自测
> 为什么 `previous` 初始为 `nullptr`，不能初始为 `head`？因为第一颗节点反转后必须成为**新链表的尾节点**，其 `next` 应为 `nullptr`；而且将 `previous` 设为 `head` 很容易让第一轮出现错误的自指向。

---

## 6. 双向链表（Doubly Linked List）：每个节点记住前后两个方向（P29–P35）

### 6.1 为什么还需要 `prev`？

单向链表中的 `p` 只知道“下一个是谁”。如果已知一个节点，想直接找到“上一个是谁”，一般做不到；通常只能从 `head` 再遍历。双向链表在节点中增加**前驱指针（Previous Pointer / `prev`）**。

```cpp
struct DNode {
    int value;
    DNode* prev;
    DNode* next;
};

struct DList {
    DNode* head = nullptr;
    DNode* tail = nullptr;
};
```

图形：

```text
null <- [10] <-> [20] <-> [30] -> null
         ^                  ^
        head               tail
```

非空时必须同时满足：

- `head->prev == nullptr`
- `tail->next == nullptr`
- 若 `a->next == b`，则相应地 `b->prev == a`
- 从 `head` 向后走和从 `tail` 向前走应给出相反顺序。

`DList` 只是把头尾两个指针放在一起，**并不自动管理内存**。

### 6.2 追加节点（Append）（P30）

```cpp
void append(DList& list, int value) {
    DNode* fresh = new DNode{value, list.tail, nullptr};

    if (list.tail != nullptr) {
        list.tail->next = fresh;
    } else {
        list.head = fresh;       // 空表时，新节点也是头
    }
    list.tail = fresh;
}
```

分析：

1. 新节点的 `prev` 默认连接旧尾节点，`next == nullptr`。
2. 非空：原尾节点的 `next` 指向新节点。
3. 空表：没有旧尾节点，因此直接设置 `head`。
4. 无论哪一种情况，`tail` 必须更新。

若有有效尾指针，追加为 $O(1)$。

### 6.3 双向遍历（P31）

```cpp
// 从前往后
for (DNode* p = list.head; p != nullptr; p = p->next)
    cout << p->value << ' ';

// 从后往前
for (DNode* p = list.tail; p != nullptr; p = p->prev)
    cout << p->value << ' ';
```

第二段并不是“倒序读取数组”：它使用每颗节点独立保存的 `prev` 链接。

### 6.4 在 `pos` 前插入节点（Insert Before）（P32）

假设：

```text
L ↔ R(pos)
```

想把 `X` 放在 `R` 前：

```text
L ↔ X ↔ R
```

需要维护四条方向上的关系：

```cpp
void insertBefore(DList& list, DNode* pos, int value) {
    if (pos == nullptr) {          // 约定：空位置表示追加到末尾
        append(list, value);
        return;
    }

    DNode* fresh = new DNode{value, pos->prev, pos};

    if (pos->prev != nullptr) {
        pos->prev->next = fresh;  // 原前驱的 next → 新节点
    } else {
        list.head = fresh;       // pos 本来是表头
    }
    pos->prev = fresh;           // pos 的 prev → 新节点
}
```

为什么 `fresh` 一开始初始化为 `{value, pos->prev, pos}`？因为这一步先保存了新节点的两侧关系，不会在更新旧节点时迷失旧前驱。

**边界**：`pos` 是表头时必须更新 `head`；`pos == nullptr` 时依代码约定在尾部追加；其他情况下 `tail` 保持不变。

### 6.5 删除已知节点（Erase Node）（P33）

```cpp
void eraseNode(DList& list, DNode* node) {
    if (node == nullptr) return;

    if (node->prev != nullptr)
        node->prev->next = node->next;
    else
        list.head = node->next;   // 删除的是表头

    if (node->next != nullptr)
        node->next->prev = node->prev;
    else
        list.tail = node->prev;   // 删除的是表尾

    delete node;
}
```

> [!important] 两个方向必须都修
> 如果只让前驱的 `next` 跳过被删节点，却没有调整后继的 `prev`，从前往后可能看似正确，从后往前却会走到已释放内存。**“单向输出正确”不能证明“双向链表正确”。**

### 6.6 头尾和单节点：用一张表统一记忆（P34）

| 场景 | `head` 最终 | `tail` 最终 |
|---|---|---|
| 空表插入第一节点 | 新节点 | 新节点 |
| 多节点表删除第一个 | 原第二个 | 不变 |
| 多节点表删除最后一个 | 不变 | 原倒数第二个 |
| 单节点表删除唯一节点 | `nullptr` | `nullptr` |

**删除单节点为何不需要特殊写一大段？** 因为上述 `eraseNode` 的两次 `if/else` 会分别把 `head`、`tail` 设置为 `nullptr`，自然覆盖这个情况。

### 6.7 释放双向链表（P35）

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

释放节点时只需沿 `next` 保存未释放部分，无须再沿已经可能指向无效节点的 `prev` 走；最后把两个端点都清空。

---

## 7. 课堂重点题二：把双向链表中的某个节点移到表头（Move to Front）（P36–P38）

> [!question] 题目
> 初始 `8 ↔ 3 ↔ 6`，`front` 指向 8，`toMove` 指向 6。**不能创建、删除节点，只能修改链接**，最终变成 `6 ↔ 8 ↔ 3`。填写代码中的三处空白，并理解为什么要先摘节点再插到表头。

### 7.1 先做“摘除”（Detach）

初始：

```text
null <- 8 <-> 3 <-> 6 -> null
        ^           ^
       front       toMove
```

把 6 从原位置上拆下来，关键语句为：

```cpp
toMove->prev->next = toMove->next;
if (toMove->next != nullptr)
    toMove->next->prev = toMove->prev;
```

在本例中：

- `toMove->prev` 是 3；
- `toMove->next` 是 `nullptr`；
- 第一行令 `3->next = nullptr`；
- 第二段跳过，因为 6 后面没有节点。

此时剩下 `8 ↔ 3`，而 6 单独被拿出来（它的旧 `prev`/`next` 随后会重设）。

### 7.2 再做“头插”（Attach at Front）

```cpp
toMove->prev = nullptr;  // （1）新表头没有前驱
toMove->next = front;    // （2）接到旧表头 8 前面
front->prev = toMove;   // 旧表头也必须反向接到新头
front = toMove;         // （3）更新表头指针
```

**填空答案：** `(1) nullptr`；`(2) front`；`(3) toMove`。

### 7.3 这道题的本质是“先拆，再接”

尝试一个更一般的链表：

```text
8 ↔ 3 ↔ 6 ↔ 1
```

移动中间的 6，必须同时让 3 的 `next` 接 1、1 的 `prev` 接 3；然后再把 6 放到 8 前面。这样才满足双向一致性。

如果移动对象本来已经是表头，应立即返回：

```cpp
if (front == toMove) return;
```

否则在没有拆除前就胡乱重连，容易制造环、错误端点和自引用。

### 7.4 写出兼容尾指针的可复用版本

讲义填空题只需要更新 `front`；**真正维护 `head` 与 `tail` 的双向链表**还得处理移走尾节点的情况：

```cpp
void moveToFront(DList& list, DNode* node) {
    if (node == nullptr || node == list.head) return;
    // 前提：node 确实属于 list，且 list 非空

    // 第一步：从当前位置摘除
    node->prev->next = node->next;       // 非头节点必有 prev
    if (node->next != nullptr) {
        node->next->prev = node->prev;
    } else {
        list.tail = node->prev;          // 原来是尾节点
    }

    // 第二步：接到头部
    node->prev = nullptr;
    node->next = list.head;
    list.head->prev = node;
    list.head = node;
}
```

### 7.5 别只检查正向输出（P38）

每次都用**新建的独立链表**测试：

| 初始 | 操作 | 正向应为 | 反向应为 |
|---|---|---|---|
| `8 ↔ 3 ↔ 6 ↔ 1` | 将 6 移到表头 | `6,8,3,1` | `1,3,8,6` |
| `8 ↔ 3 ↔ 6 ↔ 1` | 将尾部 1 移到表头 | `1,8,3,6` | `6,3,8,1` |
| `8 ↔ 3 ↔ 6 ↔ 1` | 移动原表头 8 | `8,3,6,1` | `1,6,3,8` |
| 只有 8 | 移动 8 | `8` | `8` |

> [!tip] 重点思维方式
> 把双向链表操作拆成两段：**先让旧邻居相互认识（detach），再让新邻居相互认识（attach）**。每一步都检查 `head`、`tail`，复杂度就是 $O(1)$（已知待操作节点时）。

---

## 8. 循环链表（Circular Linked List）：没有 `nullptr` 的终点（P39–P47）

### 8.1 它和普通链表有什么不同？

普通线性单向链表：

```text
10 → 20 → 30 → null
```

循环单向链表：

```text
     ┌─────────────────┐
     ↓                 │
    10 ──→ 20 ──→ 30 ──┘
```

末节点的 `next` 指向第一个节点，而不是 `nullptr`。讲义选择了一个很巧的实现：**只用 `tail` 保存整个圆圈**。

```cpp
// 非空：head == tail->next
// 空：  tail == nullptr
```

为什么只保存 `tail` 反而方便？因为：

- `tail` 就是最后一个节点；
- `tail->next` 可以 $O(1)$ 找到第一个节点；
- 在头部或尾部插入，都只需要调整少量指针。

循环链表的不变量：

1. 空圈：`tail == nullptr`。
2. 非空：`tail->next` 一定是一个有效节点，即逻辑上的 `head`。
3. 沿 `next` 一圈后回到起点，不应碰到 `nullptr`。
4. 单节点圈：唯一节点满足 `node->next == node`。

### 8.2 在循环链表头部插入（P40–P41）

```cpp
void circlePushFront(Node*& tail, int value) {
    Node* fresh = new Node{value, nullptr};

    if (tail == nullptr) {
        fresh->next = fresh;           // 一个人的圆圈：指向自己
        tail = fresh;
    } else {
        fresh->next = tail->next;      // 先记住旧表头
        tail->next = fresh;           // 新节点成为 tail 的后继
    }
}
```

**画图理解：**

```text
原来：tail(20) ─→ head(10) ─→ 20
插入 5：tail(20) ─→ 5 ─→ 10 ─→ 20
```

注意：**头插不改变原来的 `tail`**；只改变 `tail->next`。插入后的 `head` 实际是 `tail->next`，现在指向 5。

空圈更特殊：只有一个节点时“头”和“尾”就是同一个节点，必须自己指向自己。

### 8.3 尾部插入为何只需要两行？（P42）

```cpp
void circlePushBack(Node*& tail, int value) {
    circlePushFront(tail, value);
    tail = tail->next;
}
```

这是讲义非常精妙的复用：

1. `circlePushFront` 先把新节点插到原尾节点的后面。此时新节点临时是“新头”。
2. 再让 `tail` 走到 `tail->next`，即刚插入的新节点；这样它变成“新尾”。

例子：

```text
旧： 10 → 20 → (回到 10)，tail = 20
插入 30 后，先得到：30 → 10 → 20 → (回到 30)
移动 tail 后：tail = 30，head = tail->next = 10
最终逻辑顺序：10, 20, 30
```

即使是空圈，`tail->next == tail`，因此第二行仍然正确。**头插和尾插的区别是尾指针是否前移。**

### 8.4 循环链表如何遍历一次？（P43）

普通写法 `while (p != nullptr)` 会出问题：非空的健康循环链表始终不会遇到 `nullptr`，因此会无限循环。

我们改为“从起点出发，回到起点就停”，并用 **`do ... while`** 确保第一个节点被处理：

```cpp
void printCircle(Node* tail) {
    if (tail == nullptr) return;

    Node* start = tail->next;
    Node* p = start;
    do {
        cout << p->value << ' ';
        p = p->next;
    } while (p != start);
}
```

为什么不用普通的 `while (p != start)`？因为 `p` 初始就等于 `start`，循环体会一次都不执行。`do ... while` 先做一次，再检查是否绕完一圈。单节点圈也能正确打印一次。

### 8.5 已知节点后插入与删除（P44–P46）

**在 `p` 后插入：**

```cpp
void circleInsertAfter(Node*& tail, Node* p, int value) {
    // 前提：tail 非空，p 属于这个圆圈
    Node* fresh = new Node{value, p->next};
    p->next = fresh;
    if (p == tail) tail = fresh;
}
```

与线性链表的节点插入操作几乎一样，区别在于 **如果插在尾节点后面，新节点就是新尾**。

**删除 `previous` 后一个节点：**

```cpp
void circleEraseAfter(Node*& tail, Node* previous) {
    if (tail == nullptr) return;
    // 前提：previous 非空且属于这个圆圈
    Node* victim = previous->next;

    if (victim == previous) {        // 只有一个节点
        tail = nullptr;
    } else {
        previous->next = victim->next;
        if (victim == tail) tail = previous;
    }
    delete victim;
}
```

分情况推理：

- **删普通节点**：前驱跳过它，`tail` 不变。
- **删尾节点**：前驱变成新尾节点，所以 `tail = previous`。
- **删唯一节点**：它的 `next` 指向它自己；删完后 `tail = nullptr`，整个圈变空。

> [!warning] 安全前提
> `previous` 必须是圆圈里一个**仍然有效的节点**。函数只检查圆圈是否为空，并不会自动验证外部传入的指针是否属于该圈。删除唯一节点后，传入的 `previous` 也已经被释放，不能继续使用。

### 8.6 释放整个圆圈（P47）

不能直接把循环链表交给 `clearList`：后者依赖 `nullptr` 作为终点，而循环链表原本没有终点。

巧妙处理：**先剪断最后一个节点回表头的链接，再当线性链表释放**。

```cpp
void clearCircle(Node*& tail) {
    if (tail == nullptr) return;

    Node* head = tail->next;
    tail->next = nullptr;  // 断开闭环，使之成为线性链表
    tail = nullptr;        // 不再保留旧尾地址
    clearList(head);       // 复用第三节的释放函数
}
```

`clearList(head)` 会删除全部动态创建的节点，结束后 `head == nullptr`，`tail` 也已经为 `nullptr`。

---

## 9. 核心题：圆圈游戏 / 约瑟夫问题（Josephus Problem, LeetCode 1823）（P48–P50）

### 9.1 先把“数数规则”说清楚

有 $n$ 个玩家围成一圈，编号 `1, 2, …, n`。从当前玩家开始计数：**当前玩家算第 1 个**，数到第 $k$ 个将其淘汰，然后从被淘汰玩家的**下一个玩家**重新数数。最后留下的玩家获胜。

讲义例子：$n=5,k=2$。

```text
最初：1  2  3  4  5
```

- 第一轮从 1 开始：`1(1), 2(2)` → 淘汰 **2**，下次从 3 开始。
- 第二轮从 3 开始：`3(1), 4(2)` → 淘汰 **4**，下次从 5 开始。
- 第三轮从 5 开始：`5(1), 1(2)` → 淘汰 **1**，下次从 3 开始。
- 第四轮从 3 开始：`3(1), 5(2)` → 淘汰 **5**。
- 最后留下 **3**。

**淘汰顺序：`2 → 4 → 1 → 5`，获胜者是 `3`。**

### 9.2 为什么维护 `previous` 而不是只维护 `current`？

我们已经有函数 `circleEraseAfter(tail, previous)`：删除的是 `previous->next`。因此让 `previous` 指向**本轮待数第 1 个玩家的前驱**，会更好操作。

初始：

```text
players: 1 → 2 → 3 → 4 → 5 → (回到 1)
previous = tail = 5
```

当前数数从 `previous->next == 1` 开始。要淘汰第 $k$ 个，就需要让 `previous` 向前移动 **$k-1$ 步**，此时 `previous->next` 才是待删除者。

**为什么是 $k-1$ 而不是 $k$？**

`previous->next` 是当前第 1 个玩家，移动 0 步就能删除“第 1 人”；要删除“第 2 人”才需要移动 1 步；一般化就是 $k-1$。

### 9.3 圆圈与 `previous` 的完整追踪

| 轮次 | 剩余玩家（从本轮起点读） | `previous` 初值 | 向前走 $k-1=1$ 步后 | 删除 `previous->next` | 下次从谁开始 |
|---|---|---:|---:|---:|---:|
| 1 | `1,2,3,4,5` | 5 | 1 | 2 | 3 |
| 2 | `3,4,5,1` | 1 | 3 | 4 | 5 |
| 3 | `5,1,3` | 3 | 5 | 1 | 3 |
| 4 | `3,5` | 5 | 3 | 5 | 3 |

每次删除后，`previous` 保持在被删节点之前；它的 `next` 就自然成为下一轮新的起点。这与第四节“删除后不乱移动前驱”的思想相通。

### 9.4 按讲义链表模拟法实现（完整版本）

这里假定第八节的 `Node`、`circlePushBack` 和 `circleEraseAfter` 已经定义：

```cpp
int findTheWinnerByCircle(int n, int k) {
    if (n <= 0 || k <= 0) return -1; // 非 LeetCode 合法输入时的保护

    Node* tail = nullptr;
    for (int value = 1; value <= n; ++value) {
        circlePushBack(tail, value);
    }

    Node* previous = tail;            // 它的 next 是计数起点
    while (previous->next != previous) { // 圈中不止一人
        for (int count = 1; count < k; ++count) {
            previous = previous->next;
        }
        circleEraseAfter(tail, previous);
    }

    int winner = previous->value;     // 最后一个节点仍然有效
    circleEraseAfter(tail, previous); // 释放最后一个节点
    return winner;
}
```

**时间复杂度**：

- 构建 $n$ 个节点：$O(n)$。
- 大约淘汰 $n-1$ 轮，每轮沿链数 $k-1$ 步，时间上界 $O(nk)$；如果直接按原始计数循环，`k` 很大时也会很慢。
- 额外空间：$O(n)$ 个链表节点。

**补充认识**：LeetCode 1823 也可用约瑟夫递推、无需创建链表，并在 $O(n)$ 时间、$O(1)$ 额外空间求出胜者。但本讲选择循环链表，是为了练习**指针、删除、边界条件**，不是为了追求最快解法。

### 9.5 三个边界情况

- **`n = 1`**：直接剩 1 位玩家，不应进入删除多节点的循环；记得在返回前释放节点。
- **`k = 1`**：每轮不移动 `previous`，直接删“本轮第 1 位”。
- **跨越尾节点**：一旦遇到末尾，`next` 会回到表头，不需要人为判断索引是否越界。

---

## 10. 普通链表为什么也可能“有环”？环检测（Linked List Cycle / LeetCode 141）（P51–P54）

### 10.1 “循环链表”与“有环链表”不是完全相同的概念

**规范的循环链表（Circular Linked List）**把末尾连回第一个节点：

```text
1 → 2 → 3
↑       │
└───────┘
```

**一般带环链表（Linked List with a Cycle）**可能先有一段不在环中的前缀，再进入环：

```text
1 → 2 → 3 → 4
    ↑       │
    └───────┘
```

**判环的定义是：沿 `next` 走，是否可能再次访问同一个节点对象。** 因此环**不一定回到 `head`**，也不需要节点数据值相等。

> [!important] 比较地址，不比较数值
> `slow == fast` 判断两个指针是否指向**同一节点地址**；`slow->value == fast->value` 只说明数值相同，不能证明形成了环。例如两个不同节点都存 5，仍可能是正常线性链表。

### 10.2 为什么两个速度不同的指针可以检测环？

这是 **Floyd's Cycle Detection Algorithm（弗洛伊德判圈算法）**，也叫 **Tortoise and Hare（龟兔赛跑）**。

- **慢指针（Slow Pointer）** 每轮走 1 条链接。
- **快指针（Fast Pointer）** 每轮走 2 条链接。

如果没有环：快指针最终会走到 `nullptr`，或它的下一个是 `nullptr`，可以断定无环。

如果存在环：一旦两者都进入环内，快指针每轮相对慢指针“多走 1 格”。把环想成周长为 $L$ 的操场，两者相对位置每轮都变化 1（模 $L$）；有限轮之后必然重合。于是**不需要记住每一个访问过的节点地址**。

### 10.3 用四个节点的环来追踪

假设：

```text
A → B → C → D
    ↑       │
    └───────┘
```

`D->next == B`，环长为 3，`A` 是环外前缀。

| 回合 | `slow` | `fast` | 是否相遇 |
|---|---|---|---|
| 初始 | A | A | 不在循环前直接判断 |
| 1 | B | C | 否 |
| 2 | C | B | 否 |
| 3 | D | D | **是 → 有环** |

注意：初始化时两个指针都指向 `head` 并不能马上返回 `true`！必须至少执行一次移动，再检查相遇。

### 10.4 LeetCode 141 正式代码

```cpp
class Solution {
public:
    bool hasCycle(ListNode* head) {
        ListNode* slow = head;
        ListNode* fast = head;

        while (fast != nullptr && fast->next != nullptr) {
            slow = slow->next;           // 一步
            fast = fast->next->next;     // 两步
            if (slow == fast) return true;
        }
        return false;
    }
};
```

**为什么 `while` 里要同时检查两个条件？** 因为只有 `fast != nullptr` 才能安全访问 `fast->next`；只有 `fast->next != nullptr` 才能安全走两步。这体现了 C++ 的短路求值。

**复杂度：** 时间 $O(n)$；额外空间 $O(1)$。不会修改节点的 `next`，因此判环本身不会破坏原链表。

### 10.5 与循环链表的两个对照问题

**问题 A：能否直接用 `while (p != nullptr)` 遍历有环链表？**

不能。有环时沿 `next` 永远可能不会走到 `nullptr`；应使用专门的停止条件或先判环。

**问题 B：如果两个节点的 `value` 都为 2，是否有环？**

不能推断。是否形成环只与“`next` 指向哪一个节点对象”有关。

---

## 11. 哑节点 / 虚拟头节点（Dummy Head / Sentinel Node）（P55–P56）

### 11.1 为什么“删除头节点”总要单独处理？

一般删除后继的函数需要前驱 `p`。但如果要删除的就是 `head`，它的前面没有正常的数据节点，导致要专门写 `head = head->next`。

一种办法是在真实数据之前额外放一个**哑节点（Dummy / Sentinel）**。它的 `value` 只是占位，不代表业务数据：

```text
dummy → 10 → 20 → 30 → null
          ^
       真正第一个数据节点
```

这样，无论删的是第 1 个还是第 20 个真实数据节点，都能理解为“删除某个前驱的 `next`”。

### 11.2 使用栈上的临时哑节点删除头节点

```cpp
Node dummy{0, head};
Node* p = &dummy;

if (p->next != nullptr) {
    Node* victim = p->next;
    p->next = victim->next;
    delete victim;
}
head = dummy.next;
```

重点是最后一句：`dummy.next` 现在指向新的真实表头，必须**把它写回 `head`**。

**内存细节：** `dummy` 是当前作用域中的局部对象，不是通过 `new` 创建的，所以不能对 `&dummy` 使用 `delete`。它消失后，真正的数据节点仍在动态分配内存中，只要它们仍正确链接且由调用方管理即可。

### 11.3 这个技巧解决的核心问题

使用哑节点后，链表前端不再是孤立的特殊情况：

```text
“修改 head 的情况” → “修改 dummy.next 的情况”
```

这是一种**减少边界分支（Reduce Special Cases）**的设计方法。做 LeetCode 链表题（如删除指定值节点、合并链表）时非常实用。

---

## 12. 把整讲的时间复杂度与前提收拢到一张表（P12、P55）

下面以 $n$ 表示节点总数。**复杂度必须和“已知条件”一起看。**

| 任务 | 已知信息 | 典型时间 | 原因 |
|---|---|---:|---|
| 读取第 $i$ 个单向链表节点 | 只有 `head` | $O(n)$ | 必须沿 `next` 走 $i$ 步 |
| 遍历 / 搜索单向链表 | 只有 `head` | $O(n)$ | 最多遍历全部节点 |
| 单向链表头插 | 可修改 `head` | $O(1)$ | 更新常数条链接 |
| 单向链表删表头 | 可修改 `head` | $O(1)$ | 头指针前移、释放旧头 |
| 单向链表在 `p` 后插入/删除 | 已知有效前驱 `p` | $O(1)$ | 改少量 `next` |
| 双向链表删指定节点 | 已知有效 `node` 及链表端点 | $O(1)$ | 有 `prev`、`next` 可直接链接邻居 |
| 双向链表将节点移到表头 | 已知待移动节点 | $O(1)$ | 摘除 + 头插 |
| 尾指针循环链表头插/尾插 | 已知 `tail` | $O(1)$ | `tail->next` 提供表头 |
| 反转单向链表 | 已知 `head` | $O(n)$ | 每个节点的链接改一次 |
| 快慢指针判环 | 已知 `head` | $O(n)$ | 两指针沿链前进 |

**空间代价补充：** 单向节点有一个链接字段；双向节点有两个链接字段；链表一般还承受节点分配和指针访问的额外开销。并不是所有场景用链表都比 `vector` 更快。

---

## 13. 五类最容易出错的指针操作：考试前逐条检查

### 13.1 覆盖链接前没有保存后继

❌：

```cpp
p->next = fresh;
fresh->next = p->next; // 已经读不到旧后继
```

✅：

```cpp
fresh->next = p->next;
p->next = fresh;
```

### 13.2 删除了节点，还使用它的成员

❌：

```cpp
delete victim;
p->next = victim->next; // 释放后使用
```

✅：

```cpp
p->next = victim->next;
delete victim;
```

### 13.3 需要修改头指针，却只传了指针的副本

若函数内部要让**调用方的 `head`** 改变，可选：

```cpp
void changeHead(Node*& head);       // 传指针的引用
// 或
Node* changeHead(Node* head);       // 返回新头，调用方写 head = changeHead(head);
```

### 13.4 假设列表非空或只有一种边界

至少单独思考：

- 空表（Empty List）
- 单节点（Single-Node List）
- 头部（Head）
- 尾部（Tail）
- 删除 / 移动的对象本来就在目标位置
- 是否存在环，以及停止条件是否适合该结构

### 13.5 只验证 `next`，不验证 `prev`

对双向链表而言，要用两次遍历检查结果：从 `head` 往后和从 `tail` 往前。如果正向看没问题、反向却有问题，十有八九是某一步忘记更新 `prev`。

---

## 14. 贯通练习：按顺序自我提问（题后附思路）

### 练习 1：修改 `p` 是否会修改 `head`？

```cpp
Node* p = head;
p = p->next;
```

**答：** 不会。`p` 与 `head` 是两个指针变量；修改 `p` 存储的地址，不会修改 `head` 中的地址。节点也没有被删除。

### 练习 2：为什么新节点必须先接旧后继？

**答：** 如果先覆盖 `p->next`，后续再读取 `p->next` 就拿不到原来的后继；原链表可能断开或形成意外自环。参见第三节和 P22 题。

### 练习 3：`5 → 2 → 1` 中，先删除 `5` 后面的 2，游标为何保持在 5？

**答：** 因为新的后继是 1，尚未检查。若游标向前移动，就可能跳过 1。这也是 P23 题的关键。

### 练习 4：反转 `1 → 2 → 3`，第一轮为何要 `1->next = nullptr`？

**答：** 原头节点 1 最终会是新尾节点，尾节点应当指向空。此轮反转后得到 `1 → null`，后续才会构造 `2 → 1 → null`。

### 练习 5：双向链表中删除尾节点后，必须修改什么？

**答：** 原倒数第二个节点的 `next` 要变为 `nullptr`；`tail` 要更新为原倒数第二个节点；被删除节点最后才 `delete`。如果原本只有一个节点，`head` 和 `tail` 都要成为 `nullptr`。

### 练习 6：只有一个节点的循环链表，如何判断已经走完一圈？

**答：** 先处理该节点一次，再沿 `next` 走一格就返回起点。因此 `do ... while(p != start)` 正合适。

### 练习 7：圆圈游戏为什么让 `previous` 走 $k-1$ 步？

**答：** 因为真正删除的是 `previous->next`，它已经是当前要数的第 1 人；删除第 1 人走 0 步，删除第 $k$ 人走 $k-1$ 步。

### 练习 8：用数据值是否相等来判环可以吗？

**答：** 不行，链表允许不同节点保存相同值。环的判断依赖节点**地址身份**，因此比较 `slow == fast`。

---

## 15. 推荐配套 LeetCode 练习顺序

本讲出现了三道正式题目。建议按“先建立操作直觉，再解决组合问题”的顺序：

| 顺序 | 题号 / 英文名称 | 本讲关联 | 练习目标 |
|---:|---|---|---|
| 1 | **206. Reverse Linked List** | P25–P27 | `previous`、`current`、`savedNext` 三指针反转 |
| 2 | **141. Linked List Cycle** | P51–P54 | 快慢指针与指针地址比较 |
| 3 | **203. Remove Linked List Elements**（延伸） | P19–P22、P56 | 删除节点、使用 dummy 减少头节点特例 |
| 4 | **83. Remove Duplicates from Sorted List**（延伸） | P20、P23–P24 | 删除后继续检查新的后继 |
| 5 | **1823. Find the Winner of the Circular Game** | P48–P50 | 循环链表模拟、计数偏移、节点释放 |
| 6 | **146. LRU Cache**（综合进阶） | P08、P29–P38 | Hash Map + 双向链表，已知节点的 $O(1)$ 移动 |

**建议学习方法：** 每题先画链表图，再写“循环开始时，`p`/`slow`/`current` 各自指向哪里”，最后才实现代码。做完对照边界测试，不要只看是否通过普通样例。

---

## 16. 本讲核心英文术语速查

| 中文 | English | 一句话理解 |
|---|---|---|
| 链表 | **Linked List** | 通过节点间的指针维护顺序 |
| 单向链表 | **Singly Linked List** | 每节点只存向后链接 |
| 双向链表 | **Doubly Linked List** | 每节点同时有 `prev`、`next` |
| 循环链表 | **Circular Linked List** | 末尾链接回开头 |
| 节点 | **Node** | 数据和链接组成的单元 |
| 头指针 / 尾指针 | **Head Pointer / Tail Pointer** | 指向链表首/末节点 |
| 后继 / 前驱 | **Successor / Predecessor** | 当前位置的下一个/上一个节点 |
| 指针 / 引用 | **Pointer / Reference** | 保存地址的变量 / 对象的别名 |
| 解引用 | **Dereference** | 根据指针访问所指向对象 |
| 游标 | **Cursor** | 遍历时移动的指针 |
| 遍历 / 查找 | **Traversal / Search** | 依序访问 / 寻找目标节点 |
| 插入 / 删除 | **Insertion / Deletion** | 重连链接加入 / 移除节点 |
| 悬空指针 | **Dangling Pointer** | 指向已经失效对象的指针 |
| 空指针 | **Null Pointer** | 不指向有效对象的 `nullptr` |
| 内存泄漏 | **Memory Leak** | 动态内存不再可达且未释放 |
| 不变量 | **Invariant** | 操作前后必须满足的结构条件 |
| 可达性 | **Reachability** | 能否从某指针沿链接到达节点 |
| 链表反转 | **Reverse Linked List** | 反转链接方向 |
| 移到表头 | **Move to Front** | 从原位置拆除并插到最前 |
| 最近最少使用 | **Least Recently Used (LRU)** | 优先淘汰最久未访问项 |
| 轮转调度 | **Round-Robin Scheduling** | 任务按顺序循环获得执行机会 |
| 环 / 判环 | **Cycle / Cycle Detection** | 某条链接路径重复访问节点 / 判断是否存在 |
| 快慢指针 | **Slow and Fast Pointers** | 两个速度不同的遍历指针 |
| 弗洛伊德判圈算法 | **Floyd's Cycle Detection** | 速度差导致两指针在环内相遇 |
| 哑节点 / 哨兵节点 | **Dummy / Sentinel Node** | 不存有效数据，用于统一边界逻辑 |
| 约瑟夫问题 | **Josephus Problem** | 圆圈中按固定计数规则逐个淘汰 |
| 时间复杂度 / 空间复杂度 | **Time / Space Complexity** | 随输入规模变化的时间 / 额外空间成本 |

---

## 17. 最后总结：带走这六句话（P57）

1. **链表的顺序来自 `next`/`prev`，不是来自节点在内存里排得近。**
2. **已知节点可以高效改链接，不代表任意位置都能快速找到。**
3. **先保存需要的旧地址，再覆盖链接；节点释放后绝不再通过旧指针访问。**
4. **双向链表的两条方向都要正确；循环链表必须用“回到起点”作为停止条件。**
5. **反转靠 `previous/current/savedNext`，判环靠 `slow/fast`，圆圈删除靠 `previous` 指向待删节点前驱。**
6. **每次写完链表代码，都检查空表、单节点、头尾变化和节点生命周期。**

> [!abstract] 一句话通关 Lecture 6
> **链表题真正考察的是“哪些节点仍然可达，以及每个指针应该在何时被更新”。先画图，后写代码。**

---

### 原始讲义与笔记范围

- **课程**：CSC3200 · Data Structures and Advanced Programming
- **讲次**：Lecture 6 — Linked Lists
- **讲义页数**：58 页（P28 为课间音乐页，P58 为结束页；其余教学内容已按主题覆盖）
- **这份笔记**：面向入门的中文自学版，重构了讲义讲解顺序，并附上教学性推演、边界与扩展示例；不是逐页逐句翻译。
