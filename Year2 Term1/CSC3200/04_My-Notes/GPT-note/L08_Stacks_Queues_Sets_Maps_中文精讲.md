---
title: "CSC3200 · L08｜Stacks, Queues, Sets and Maps：四种常用 ADT"
course: CSC3200
lecture: 8
source: lecture-08-stacks-queues-sets-maps-student.pdf
aliases: ["CSC3200 L8", "Stacks Queues Sets Maps"]
tags: [CSC3200, C++, ADT, Stack, Queue, CircularQueue, Set, Map, LeetCode]
---

# L08 · Stacks, Queues, Sets and Maps｜从“需要什么操作”选择数据结构

> [!abstract] 全讲核心问题
> 面对不断到来的数据，程序是要**撤销最近操作、先处理最早的任务、避免重复，还是按键查记录**？这些需求分别导向 **栈（Stack）**、**队列（Queue）**、**集合（Set）**和**映射（Map）**。要先理解操作契约（ADT），再研究数组、链表或 STL 怎样实现。

> [!info] 使用说明
> 对应 **Lecture 8（78 页）**，`Pxx` 是 PDF 的实际页码。笔记重点强化：括号匹配、中缀与后缀表达式、循环队列索引、Recent Requests 时间窗口、Set/Map 的查找副作用，以及 LeetCode 1/20/217 等典型题。

## 一眼看懂学习地图

| 模块 | 操作规则 | 课堂例子 | 页码 |
|---|---|---|---|
| 抽象数据类型 | 规定“能做什么”，不限定内部存储 | 接口 vs 实现 | P02–P03 |
| Stack | 后进先出（LIFO） | 撤销、括号匹配、表达式 | P04–P32 |
| Queue | 先进先出（FIFO） | 打印排队、扑克牌、请求窗口 | P34–P45 |
| Circular Queue | 用取模复用数组前端空位 | Reusing Front Slots | P46–P48 |
| deque | 两端都可以操作 | 双端队列 | P49 |
| Set | 记录唯一键、判断是否出现 | 签到、217 | P51–P59 |
| Map | 由 key 找到关联 value | 成绩表、Two Sum | P60–P70 |
| 综合比较 | ADT 与底层结构如何配合 | 数组 vs 链表 | P71–P77 |

---

## 1. 什么是抽象数据类型（Abstract Data Type, ADT）？（P02–P03）⭐⭐

### 1.1 用问题反推需要哪些操作

想象程序每秒收到一条新信息：

- 写作软件要撤销编辑：先撤销**最近**发生的；
- 打印机处理任务：先服务**最早**等待的；
- 考勤系统查重：知道某个学号**是否出现过**；
- 成绩系统：通过学号找到**对应分数**。

这四类问题最根本的区别不是“存什么类型的值”，而是“**哪些操作最重要**”。

### 1.2 ADT vs Data Structure

| 名词 | 中文 | 关注的问题 |
|---|---|---|
| **ADT** | 抽象数据类型 | 支持什么操作？行为规则是什么？ |
| **Data Structure** | 数据结构/具体表示 | 数据如何在内存里组织？每次操作要做多少事？ |

例如 **Stack ADT**：`push`、`top`、`pop`、`empty`、`size`。它可由数组+计数器实现，也可由链表+头指针实现。**相同接口与 LIFO 语义，不代表相同存储布局。**

> [!tip] 选择数据结构的固定步骤
> **① 写出“谁先被访问” → ② 写出必须支持的 API → ③ 选择最合适的 ADT → ④ 才考虑 STL/数组/链表实现与复杂度。**

---

## 2. 栈（Stack）：后进先出（LIFO，P04–P14）⭐⭐

### 2.1 撤销编辑为什么天然是栈？

假设按顺序记录三次编辑：插入 `C`，再插入 `A`，最后插入 `T`。要撤销，顺序应是：

```text
最后编辑 T  ← 先撤销
中间编辑 A
最早编辑 C  ← 最后撤销
```

这叫 **Last In, First Out（LIFO）**。栈只允许访问**栈顶（Top）**，不允许随意从中间抽取最旧记录。

### 2.2 最常用的三种操作（P06–P07）

- `push(x)`：把新元素放到栈顶；
- `top()`：读取栈顶但**不移除**；
- `pop()`：移除栈顶（C++ 标准 `stack::pop()` **不返回被移除值**）。

```text
空栈：        []
push(10)：    [10]
push(20)：    [10,20]    ← top 为 20
top()：      20        ← 栈未改变
pop()：      [10]      ← 删除的是 20
```

### 2.3 用数组手动实现栈（P08–P12）

```cpp
class ArrayStack {
    static constexpr int Capacity = 5;
    int a[Capacity]{};
    int used = 0;
public:
    bool push(int x) {
        if (used == Capacity) return false; // 满了不能压入
        a[used] = x;
        ++used;
        return true;
    }
    bool pop() {
        if (used == 0) return false; // 空栈不能弹出
        --used;
        return true;
    }
    bool top(int& value) const {
        if (used == 0) return false;
        value = a[used - 1];
        return true;
    }
    bool empty() const { return used == 0; }
    int size() const { return used; }
};
```

**数组不变量（Invariant）**：

$$0\le used\le Capacity, \qquad \text{有效元素占据 }a[0..used-1].$$

- 满时 `used==Capacity`，`push` 返回 false，不允许越界写；
- 空时 `used==0`，`pop` 返回 false，不允许访问 `a[-1]`；
- 弹出只要 `--used`，**不必把旧槽位清零**；之后再次压入会覆盖旧内容。

> [!warning] 课堂里的 `top(int& value)` 和 STL `top()` 是两种 API
> 自己的实现通过 `bool` 报告成功与否并把结果写入引用；`std::stack<T>::top()` 直接返回栈顶元素的引用，**使用前必须确保非空**。

### 2.4 栈元素不仅是整数（P13）

```cpp
struct Edit {
    int position;
    char inserted;
};
```

撤销信息可封装为一条 `Edit` 记录，而非只存单个字符。**ADT 规则与元素类型相互独立**。

### 2.5 使用 `std::stack`（P14）

```cpp
#include <stack>
stack<int> s;
s.push(10);
s.push(20);
if (!s.empty()) {
    int x = s.top(); // 20
    s.pop();         // 删除 20；不返回值
}
```

`stack` 是**容器适配器（Container Adaptor）**，只暴露符合栈约束的操作，并不提供随机下标访问。

---

## 3. LeetCode 20 · Valid Parentheses：括号为什么要“栈”？（P15–P18）⭐⭐⭐

### 3.1 题意与关键观察

合法的三类括号是 `()`, `[]`, `{}`。不仅数量要对，**嵌套（Nesting）顺序也必须正确**。

| 字符串 | 合法？ | 原因 |
|---|---|---|
| `([])` | ✅ | 最新的 `[` 先被 `]` 关闭，再关闭 `(` |
| `([)]` | ❌ | `)` 来时栈顶是 `[` |
| `((` | ❌ | 遍历结束还有未闭合的 `(` |
| `)` | ❌ | 没有可供匹配的左括号 |

### 3.2 为什么光数左括号/右括号数量不够？

`([)]` 三种括号的数量也许能分别配对，但次序交叉。**一个右括号只能关闭“尚未关闭的最近一个左括号”**，所以用 LIFO。

### 3.3 手动追踪 `([])`

| 当前字符 | 行为 | 栈（左底右顶） |
|---|---|---|
| `(` | 左括号 → push | `(` |
| `[` | 左括号 → push | `( [` |
| `]` | 和栈顶 `[` 匹配 → pop | `(` |
| `)` | 和栈顶 `(` 匹配 → pop | 空 |
| 结束 | 栈为空 → true | 空 |

### 3.4 完整实现与每行的安全目的

```cpp
#include <stack>
#include <string>
using namespace std;

class Solution {
public:
    bool isValid(string s) {
        stack<char> opened;
        for (char c : s) {
            if (c == '(' || c == '[' || c == '{') {
                opened.push(c);
            } else {
                if (opened.empty()) return false;
                char top = opened.top();
                if ((c == ')' && top != '(') ||
                    (c == ']' && top != '[') ||
                    (c == '}' && top != '{')) {
                    return false;
                }
                opened.pop(); // 仅匹配成功的右括号才 pop
            }
        }
        return opened.empty();
    }
};
```

**易错点逐条辨析**：

1. `opened.push(c)`，不是 `opened.push(s[c])`：`c` 已经是字符，不是字符串下标；
2. `opened.top()` 前必须判断 `empty()`，否则空栈取顶不合法；
3. `pop()` 必须放在**处理成功匹配的右括号**之后，不能每轮都 pop；
4. 三类匹配条件之间缺少 `&&`/`||` 会导致语法或逻辑错误；
5. 结束后仍有左括号时必须返回 false。

**复杂度**：长度 $n$ 遍历一遍 $O(n)$；最坏全部是左括号，额外栈空间 $O(n)$。

---

## 4. 后缀表达式（Postfix Expression）：运算符为什么“等”在后面？（P19–P22）⭐⭐

### 4.1 Infix vs Postfix

日常写法是**中缀（Infix）**：`2 + 3 * (4 - 1)`。

后缀表示为：

```text
2 3 4 1 - * +
```

含义：**每当读到运算符，就对当前最近两个尚未组合的数值执行计算**；因表达式已经编码好分组，通常不需要括号。

### 4.2 完整跟踪表（教材 P21）

栈写作底→顶：

| Token | 操作 | 数值栈 |
|---|---|---|
| `2` | push 2 | `[2]` |
| `3` | push 3 | `[2,3]` |
| `4` | push 4 | `[2,3,4]` |
| `1` | push 1 | `[2,3,4,1]` |
| `-` | 弹 1（右）、4（左）→ 4−1=3 | `[2,3,3]` |
| `*` | 弹 3（右）、3（左）→ 3×3=9 | `[2,9]` |
| `+` | 弹 9（右）、2（左）→ 11 | `[11]` |

最后只剩一个值 **11**。

### 4.3 为什么“弹出的第一个数”是右操作数？（P22）⭐

以后缀 `13 5 /` 为例：

```text
push 13 → [13]
push 5  → [13,5]
读到 / ：right = 5；left = 13；计算 left / right = 13/5 = 2
```

若把弹出顺序颠倒会变成 `5/13=0`（整数除法），答案完全不同。对于减法与除法尤其要小心。`-7 3 /` 的结果是 `-2`（C++ 整数除法向 0 截断）。

### 4.4 使用空格 token 的学习版代码

```cpp
#include <sstream>
#include <stack>
#include <string>
using namespace std;

int evalPostfix(const string& expression) {
    istringstream in(expression);
    stack<int> st;
    string token;
    while (in >> token) {
        if (token == "+" || token == "-" || token == "*" || token == "/") {
            int right = st.top(); st.pop();
            int left  = st.top(); st.pop();
            int value;
            if (token == "+") value = left + right;
            else if (token == "-") value = left - right;
            else if (token == "*") value = left * right;
            else value = left / right;
            st.push(value);
        } else {
            st.push(stoi(token)); // 假设 token 是合法整数；"-11" 可作为数值
        }
    }
    return st.top();
}
```

> [!warning] 上述是“输入保证合法”的教学版本
> 它假设 token 分隔规范、每个运算符都有两个操作数、没有除 0、没有整数溢出且结果合法。若用于真实表达式解析器，需要检查 token、栈容量、除零、溢出和末尾是否**恰好剩下一个值**。

---

## 5. 中缀表达式求值（Infix Evaluation）：为什么要两个栈？（P23–P28）⭐⭐⭐

### 5.1 关键难点不是算术，而是“何时可以算”

当扫描 `2 + 3 * (4 - 1)`：

- 读到 `2+3` 时不能马上算 5，因为紧接着的 `*` 具有更高优先级；
- 读到 `(` 时需要暂时把外面的运算搁置；
- 读到 `)` 才能完成括号里面的计算。

所以需要：

| 栈 | 存什么 | 举例 |
|---|---|---|
| Values（值栈） | 整数与中间结果 | `2,3,4` |
| Operators（运算符栈） | 等待处理的二元运算符和 `(` | `+,*,(` |

### 5.2 五条扫描规则（P24）

1. 读到**数字**：读完整多位数，如 `120`，压入值栈；
2. 读到 `'('`：压入运算符栈，当作边界；
3. 读到 `')'`：一直计算直到遇到匹配的 `'('`，再丢弃左括号；
4. 读到运算符 `op`：先把栈顶**优先级不低于 `op`** 的运算完成（不能越过 `'('`），再压入 `op`；
5. 读到输入结束：完成所有剩余运算符；最终值栈只剩答案。

**本讲简化范围**：二元 `+ - * /`、括号、非负整数 token；**不处理一元负号**，但中间结果可以为负。

### 5.3 为什么新来的减号要让旧减号先算？（P27）⭐

表达式 `8 - 3 - 2` 按通常规则是**左结合（Left Associativity）**：

$$\boxed{(8-3)-2=3},\qquad 8-(3-2)=7\;\text{不是这里的默认含义。}$$

扫描到第二个 `-` 时，运算符栈顶原本就有一个同级 `-`，应先完成 `8-3`，再把新的减号入栈。这就是 `precedence(old) >= precedence(new)` 的原因：**比较的是 `>=`，不是 `>`**。

### 5.4 分阶段理解 `reduce()`（P25）

```cpp
int right = values.top(); values.pop();
int left  = values.top(); values.pop();
char op = operators.top(); operators.pop();
values.push(apply(op, left, right));
```

“reduce” 就是**将两个尚未组合的值和一个待执行二元运算合成为一个值**。

### 5.5 推演 `2+3*(4-1)` 的关键状态

| 事件 | 值栈（底→顶） | 运算符栈（底→顶） | 解释 |
|---|---|---|---|
| 读 2 | `[2]` | `[]` | 数字直接压入 |
| 读 + | `[2]` | `[+]` | 等待右操作数 |
| 读 3 | `[2,3]` | `[+]` | 仍不能算 2+3 |
| 读 * | `[2,3]` | `[+,*]` | `*` 优先级更高 |
| 读 ( | `[2,3]` | `[+,*,(]` | 暂时建立括号边界 |
| 读 4、-、1 | `[2,3,4,1]` | `[+,*,(,-]` | 括号内待处理 |
| 读 ) | `[2,3,3]` | `[+,*]` | 完成 4−1=3，丢弃 `(` |
| 到末尾，归约 * | `[2,9]` | `[+]` | 3×3=9 |
| 再归约 + | `[11]` | `[]` | 2+9=11 |

### 5.6 一个可以直接运行的“有效输入”中缀求值器

```cpp
#include <cctype>
#include <stack>
#include <string>
using namespace std;

int precedence(char op) {
    return (op == '*' || op == '/') ? 2 : 1;
}

int apply(char op, int left, int right) {
    if (op == '+') return left + right;
    if (op == '-') return left - right;
    if (op == '*') return left * right;
    return left / right;
}

int evalInfix(const string& s) {
    stack<int> values;
    stack<char> ops;
    auto reduce = [&]() {
        int right = values.top(); values.pop();
        int left = values.top(); values.pop();
        char op = ops.top(); ops.pop();
        values.push(apply(op, left, right));
    };

    for (int i = 0; i < static_cast<int>(s.size()); ) {
        if (isspace(static_cast<unsigned char>(s[i]))) { ++i; continue; }

        if (isdigit(static_cast<unsigned char>(s[i]))) {
            int number = 0;
            while (i < static_cast<int>(s.size()) &&
                   isdigit(static_cast<unsigned char>(s[i]))) {
                number = number * 10 + (s[i] - '0');
                ++i;
            }
            values.push(number);
            continue;
        }

        char c = s[i++];
        if (c == '(') {
            ops.push(c);
        } else if (c == ')') {
            while (ops.top() != '(') reduce();
            ops.pop();
        } else { // 假设 c 是合法的二元 + - * /
            while (!ops.empty() && ops.top() != '(' &&
                   precedence(ops.top()) >= precedence(c)) {
                reduce();
            }
            ops.push(c);
        }
    }
    while (!ops.empty()) reduce();
    return values.top();
}
```

> [!danger] 为什么代码中 `ops.top()` 没处处检查 `empty()`？
> 因为这份教学实现采用讲义的**输入保证有效（Valid Expression）**前提；对错误括号、非法 token 等必须在真实应用中增加校验。本讲目标是理解两个栈的操作顺序，而不是交付完整通用表达式解析器。

---

## 6. 中缀转前缀（Infix to Prefix，P29–P32）⭐

### 6.1 三种表达方式对比

| 类型 | 形式 | 运算的可见顺序 |
|---|---|---|
| **Infix** 中缀 | `2 + 3 * (4 - 1)` | 运算符在两个操作数中间 |
| **Postfix** 后缀 | `2 3 4 1 - * +` | 先放操作数，后放运算符 |
| **Prefix** 前缀 | `+ 2 * 3 - 4 1` | 先放运算符，再放子表达式 |

前缀表达式的一个操作数可以是整个子表达式。例如 `+` 的两个操作数分别是 `2` 和 `* 3 - 4 1`。

### 6.2 为什么也用两个栈？

和中缀求值的结构相同，但值栈换成：

- **Fragments / Pieces 栈**：每个元素是一段已经正确转换好的前缀字符串；
- **Operators 栈**：保存未处理的二元运算符与括号。

当一个运算准备好时，不再执行数值计算，而是组合字符串：

```text
right = "1"
left  = "4"
operator = '-'
组合 = "- 4 1"
```

**一定先 pop 右片段，再 pop 左片段**，否则减法与除法的结构会颠倒。

### 6.3 从 `2+3*(4-1)` 构造前缀表达式

1. `4 - 1` 合成 `"- 4 1"`；
2. `3 * (4-1)` 合成 `"* 3 - 4 1"`；
3. `2 + ...` 合成 `"+ 2 * 3 - 4 1"`。

最终答案：**`+ 2 * 3 - 4 1`**。

### 6.4 易混的结合性

`8-3-2` 先算左边减法，所以其前缀表示为：

```text
- - 8 3 2
```

不是 `- 8 - 3 2`（后者对应 `8-(3-2)`）。前缀转换时也必须执行**旧运算符优先级大于等于新运算符就先归约**。

> [!tip] 用同一套 reduce 思维记住两个算法
> **求值**：`push(apply(op,left,right))`。**转前缀**：`push(op + ' ' + left + ' ' + right)`。扫描与运算符优先级规则基本相同，只有最后“组合什么”不同。

---

## 7. 队列（Queue）：先进先出（FIFO，P34–P40）⭐⭐

### 7.1 打印机为什么不应该用栈？

如果打印任务按 A、B、C 进入，先打印 C 会让早到的任务不断被后来的请求挤走。正常的等待队列需要 **First In, First Out（FIFO）**：A 先到先处理。

```text
队首（Front）                       队尾（Back）
     A    →     B    →     C
pop() 移除 A                   push(D) 加到 C 后面
```

### 7.2 队列最核心的操作

| API | 含义 | 是否改变队列？ |
|---|---|---|
| `push(x)` | 从队尾加入 x | ✅ |
| `front()` | 读取队首 | ❌ |
| `back()` | 读取队尾 | ❌ |
| `pop()` | 移除队首 | ✅，不返回值 |
| `empty()` / `size()` | 检查状态 | ❌ |

### 7.3 用固定数组实现初级队列（P37–P39）

```cpp
class ArrayQueue {
    static constexpr int Capacity = 5;
    int a[Capacity]{};
    int head = 0, tail = 0; // [head, tail) 中是当前队列
public:
    bool push(int x) {
        if (tail == Capacity) return false;
        a[tail++] = x;
        return true;
    }
    bool empty() const { return head == tail; }
    int front() const { return a[head]; } // 调用者必须确认非空
    void pop() { ++head; }                 // 调用者必须确认非空
};
```

**不变量**：等待元素位于 `[head,tail)`，数量为 `tail-head`。例如 `head=1,tail=4`，有效的是 `a[1],a[2],a[3]`。

> [!warning] 这个“初级队列”有设计缺陷
> 即使 `head` 前面已经有空槽，只要 `tail==Capacity`，它仍不能压入新元素。因为它不会重用前面的槽位。这个问题将在 **Circular Queue** 中修复。

### 7.4 STL 版本 `std::queue`（P40）

```cpp
#include <queue>
queue<int> jobs;
jobs.push(10);
jobs.push(20);
if (!jobs.empty()) {
    int x = jobs.front(); // 10
    jobs.pop();           // 删除 10
}
```

所有首尾读写操作都要先确认队列非空。`pop()` 和 `stack.pop()` 一样，**不返回被移除元素**。

---

## 8. 课堂模拟题：UVA 10935 · Throwing Cards Away I（P41–P43）

**题意**：卡片 `1..n`，循环执行：丢弃队首卡片，把新的队首移到队尾；直到只剩下一张。

`n=5` 的完整过程：

| 轮次 | 丢弃 | 把哪张移到队尾 | 当前队列（左为队首） |
|---:|---:|---:|---|
| 初始 | — | — | `[1,2,3,4,5]` |
| 1 | 1 | 2 | `[3,4,5,2]` |
| 2 | 3 | 4 | `[5,2,4]` |
| 3 | 5 | 2 | `[4,2]` |
| 4 | 4 | 2 | `[2]` |

剩余 **2**。

```cpp
int lastCard(int n) {
    queue<int> q;
    for (int i = 1; i <= n; ++i) q.push(i);
    while (q.size() > 1) {
        q.pop();          // 丢弃第一张
        int x = q.front(); // 保存新队首
        q.pop();          // 移除保存的那张
        q.push(x);        // 放到队尾
    }
    return q.front(); // 题目保证 n>=1
}
```

**常见错误**：`q.push(q.pop())` 不合法，因为 `pop()` 返回 `void`；另外要保存新队首后再删除，避免取错值。模拟耗时 $O(n)$，空间 $O(n)$。

---

## 9. LeetCode 933 · Number of Recent Calls：队列中的时间窗口（P44–P45）⭐

**题意**：每次收到时间戳 `t`，返回当前闭区间 **`[t-3000, t]`** 中的请求数量。时间戳严格递增。

### 9.1 为什么过期请求只会在队首？

新时间戳总是更大，所以最旧请求永远位于队首。当队首已早于 `t-3000`，应反复弹出；剩下的请求都位于允许窗口内。

示例：

| 新 t | 窗口 | 加入后弹出过期项 | 剩余时间戳 | 返回 |
|---:|---|---|---|---:|
| 1 | [-2999,1] | 无 | `[1]` | 1 |
| 100 | [-2900,100] | 无 | `[1,100]` | 2 |
| 3001 | [1,3001] | 无 | `[1,100,3001]` | 3 |
| 3002 | [2,3002] | 弹出 1 | `[100,3001,3002]` | 3 |

**临界值**：时间戳恰好等于 `t-3000` 仍算合法。删除条件必须用 `<`，不能用 `<=`。

```cpp
class RecentCounter {
    queue<int> q;
public:
    int ping(int t) {
        q.push(t);
        while (!q.empty() && q.front() < t - 3000) {
            q.pop();
        }
        return static_cast<int>(q.size());
    }
};
```

复杂度：虽然某一次 `ping` 可能弹出多个元素，但每个时间戳一生**最多入队一次、出队一次**，故总 $m$ 次调用的队列操作总量 $O(m)$，**均摊 $O(1)$ / 调用**；空间与当前窗口内请求数成正比。

---

## 10. Reusing the Front Slots → Circular Queue（P46–P48）⭐⭐⭐

这是 L08 最容易“看图明白，写代码就糊涂”的部分。

### 10.1 先看旧队列的浪费

容量 `Capacity=3`。原数组曾装 `[10,20,30]`，后来 `10` 已被弹出：

```text
物理下标：    0     1     2
物理内容：   10    20    30
            ↑     ↑
          已出队  head=1
                  tail=3（已经等于 Capacity）
逻辑队列：        [20,30]
```

虽然下标 0 现在可以重复使用，旧实现依旧禁止 push，因为 `tail==3`。**问题不在于数组真的没有空间，而在于索引只会单向增加**。

### 10.2 环形存储不是把物理数组弯成环

**Circular Storage / Ring Buffer** 是一种索引规则：当下标走到末端，再次从 0 开始。物理数组仍是普通的连续内存区域。

```text
物理下标：    0      1      2
物理内容：   40     20     30

head = 1, count = 3
逻辑队列： 20 → 30 → 40
```

从 `head=1` 开始遍历三个元素，逻辑索引依次是：

$$1,\;(1+1)\bmod3=2,\;(1+2)\bmod3=0.$$

因此顺序是 `a[1]→a[2]→a[0]`，**不要按物理数组的 0,1,2 顺序错读**。

### 10.3 为什么只存 `head` 和 `count` 就足够？（P47–P48）

选择的状态量：

- `head`：逻辑队首在物理数组中的索引；
- `count`：当前有效元素数量；
- `Capacity`：固定正整数容量。

**入队应写的位置**：

$$\boxed{insertIndex=(head+count)\bmod Capacity}$$

**出队后的新队首**：

$$\boxed{head=(head+1)\bmod Capacity}$$

之后 `count` 减 1。这样就有明确的空满规则：

$$empty\iff count=0,\qquad full\iff count=Capacity.$$

### 10.4 完整循环队列实现（含空满保护）

```cpp
#include <vector>
using namespace std;

class CircularQueue {
    vector<int> a;
    int head = 0;
    int count = 0;
public:
    explicit CircularQueue(int capacity) : a(capacity) {}

    bool push(int x) {
        if (count == static_cast<int>(a.size())) return false;
        int capacity = static_cast<int>(a.size());
        if (capacity == 0) return false;
        int idx = (head + count) % capacity;
        a[idx] = x;
        ++count;
        return true;
    }
    bool pop() {
        if (count == 0) return false;
        head = (head + 1) % static_cast<int>(a.size());
        --count;
        return true;
    }
    bool front(int& value) const {
        if (count == 0) return false;
        value = a[head];
        return true;
    }
    bool empty() const { return count == 0; }
    bool full() const { return count == static_cast<int>(a.size()); }
    int size() const { return count; }
};
```

> [!important] 边界检查与不变量
> - 容量为 0：`push` 直接失败；`pop` 与 `front` 在空时失败，不会取模 0。
> - 容量为 1：`head` 永远为 0，但 `count` 能区分空/满。
> - 满了：拒绝 push，不覆盖老元素；空了：拒绝 pop，不访问无效位置。
> - **切忌在队列非空时仅凭 `head==tail` 判断空满**，如果使用的是 head+tail 双指针设计，需要额外状态区分。

### 10.5 两种队列复杂度与行为对比

| 实现 | 入队 | 出队 | 容量占用 | 实际问题 |
|---|---|---|---|---|
| 每次 pop 都整体左移的数组 | O(1)（有空间） | O(n) | 可复用但搬动很多数据 | 大量移动 |
| 仅向右移动 head/tail | O(1) | O(1) | 前端槽不能重用 | 明明有空槽却失败 |
| **循环数组**（head+count） | O(1) | O(1) | 可重用所有槽 | 需维护取模、不变量 |
| `std::queue` | 通常端部常数操作 | 通常端部常数操作 | STL 管理 | 不直接暴露内部索引 |

### 10.6 `std::deque` 又有什么用？（P49）

**双端队列（Double-Ended Queue）**允许两端均可插入、读取或删除：

```cpp
#include <deque>
deque<int> d;
d.push_front(1);
d.push_back(2);
int a = d.front(); // 1
int b = d.back();  // 2
d.pop_front();
d.pop_back();
```

`deque` 和 `queue` 是不同接口：`deque` 提供两端操作；`std::queue` 通常默认用 `deque` 作为底层容器，但向用户隐藏不符合 FIFO 的任意前端插入等操作。

---

## 11. 集合（Set）：只存唯一键（P51–P59）⭐⭐

### 11.1 为什么签到系统不是队列？

有四次扫描：`A17, B04, A17, C12`，但只有三位不同学生。需求是：

- 已存在的 ID 不要重复存；
- 给定 ID，能判断有没有来过；
- 统计唯一 ID 数量。

这对应 **Set ADT** 的唯一键与成员检测（Membership Test），不在乎进队顺序。

### 11.2 `std::set` 的常用操作（P55–P57）

```cpp
#include <set>
#include <string>
using namespace std;

set<string> present{"A17","B04","A17"};
// 实际只有 A17、B04 两个不同键
present.insert("C12");
bool exists = (present.find("B04") != present.end());
present.erase("B04");
for (const string& id : present) cout << id << ' '; // A17 C12
```

| 操作 | 返回/效果 | 易错点 |
|---|---|---|
| `insert(x)` | 添加不存在的键 | 重复插入不会产生第二份 |
| `find(x)` | 迭代器或 `end()` | 判断后才能 `*it` |
| `count(x)` | `0` 或 `1` | set 中不会出现同一键两次 |
| `erase(x)` | 删除键，返回删除数量 | 找不到返回 0 |
| `size()` | 唯一键数量 | 不等于扫描次数 |
| 范围 for | 按键排序后顺序遍历 | `std::set` 是**有序**容器 |

现代 STL 中 `set` 操作典型为 $O(\log n)$；并不是“任何 set 都固定哈希 $O(1)$”。`unordered_set` 是另一类常用实现，之后会学。

### 11.3 LeetCode 217 · Contains Duplicate（P58–P59）

**题意**：输入一列整数，只要任何数出现至少两次就返回 true。

**保持不变量**：`seen` 恰好存储此前处理过的所有不同数。

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        set<int> seen;
        for (int x : nums) {
            if (seen.find(x) != seen.end()) return true;
            seen.insert(x);
        }
        return false;
    }
};
```

追踪 `[1,2,3,1]`：

| 当前 x | 检查之前 seen | 是否存在 | 新 seen |
|---:|---|---|---|
| 1 | `{}` | 否 | `{1}` |
| 2 | `{1}` | 否 | `{1,2}` |
| 3 | `{1,2}` | 否 | `{1,2,3}` |
| 1 | `{1,2,3}` | **是** | 立即返回 true |

用 `set` 时间 $O(n\log n)$，空间 $O(n)$；用 `unordered_set` 平均常见可达 $O(n)$，但与哈希表现有关，本讲主要讲 set 的 ADT。

---

## 12. 映射（Map）：一个 key 对应一个 value（P60–P66）⭐⭐

### 12.1 Set 只能回答“有没有”，Map 回答“对应什么”

例如签到集合能判断 `B04` 是否出现，但无法保存 `B04` 的分数 `93`。我们需要：

```text
学号（Key）      分数（Value）
A17             84
B04             93
C12             84
```

两位学生可以拥有相同分数，但**同一个 key 只能对应一个当前 value**。

### 12.2 `std::map<Key,Value>`（P63–P65）

```cpp
#include <map>
#include <string>
using namespace std;
map<string,int> score;
score["A17"] = 84;
score["B04"] = 91;
score["C12"] = 84;
score["B04"] = 93; // 更新 B04 的 value，不产生第二个 B04
```

访问有效迭代器时：

```cpp
auto it = score.find("B04");
if (it != score.end()) {
    cout << it->first << ' ' << it->second; // key 和 value
}
```

### 12.3 **`find(key)` 与 `m[key]` 绝不是一样的读操作（P66）** ⭐

假设不存在 `D08`：

```cpp
auto it = score.find("D08"); // 返回 end，不改变 map
int x = score["D08"];      // 新增 "D08"，其 int value 值初始化为 0
```

| 方法 | 键不存在时发生什么 | 是否修改 map |
|---|---|---|
| `m.find(key)` | 返回 `m.end()` | ❌ |
| `m[key]` | **插入键**，关联值被默认/值初始化 | ✅ |

> [!danger] 不要用 `m[key]` 判断某条记录是否存在
> 若原本不存在，就被你自己插入了！而“没有成绩记录”和“成绩是 0”含义可能完全不同。查询应优先用 `find`，必要时可以使用适当标准的 `contains`（C++20 才有）。

### 12.4 map 的遍历顺序与复杂度

```cpp
for (const auto& entry : score) {
    cout << entry.first << ": " << entry.second << '\n';
}
```

`std::map` 以键的比较顺序遍历；插入、查找与删除等典型为 $O(\log n)$。`std::unordered_map` 基于哈希组织，不保证排序遍历，一般具有平均常数查找的常见性能但最坏情形不同。

---

## 13. LeetCode 1 · Two Sum：为什么查找必须发生在插入之前？（P67–P68）⭐⭐⭐

**题意**：在数组中找两个**不同下标**的数，使它们的和为 `target`。返回二者下标。

例如 `nums=[2,7,11,15], target=9` → `[0,1]`。

### 13.1 先看暴力枚举

用双层循环试每对 `(i,j)`，时间 $O(n^2)$。但是否可以记住此前看到的数字及其下标，让寻找补数更快？

### 13.2 核心转化：当前数 x 需要谁？

$$need=target-x.$$

用 `map<int,int>` 保存 **数字 → 此前出现的下标**：

```text
当前 i=0，x=2，need=7：map 里还没有 7 → 记录 2→0
当前 i=1，x=7，need=2：map 里有 2→0 → 返回 {0,1}
```

### 13.3 完整 C++ 实现

```cpp
#include <map>
#include <vector>
using namespace std;

class Solution {
public:
    vector<int> twoSum(vector<int>& nums, int target) {
        map<int,int> index;
        for (int i = 0; i < static_cast<int>(nums.size()); ++i) {
            int need = target - nums[i];
            auto it = index.find(need);
            if (it != index.end()) {
                return {it->second, i};
            }
            index[nums[i]] = i;
        }
        return {}; // 题目保证存在解时不会执行到这里
    }
};
```

### 13.4 课堂极限案例 `nums=[3,3], target=6`（P68）

**错误顺序**：若先存当前 `index[nums[i]]=i`，然后计算补数，那么在 `i=0` 可能查到刚存的 `3→0`，错误地把同一元素当成两次使用。

**正确顺序**：

| i | 当前数 | 此前 map | need | 行为 |
|---:|---:|---|---:|---|
| 0 | 3 | `{}` | 3 | 未找到，存 `3→0` |
| 1 | 3 | `{3→0}` | 3 | 找到较早下标 0，返回 `{0,1}` |

所以：**先查询此前信息，再记录当前值**。借此保证两个下标不同。

复杂度：`std::map` 方案 $O(n\log n)$ 时间、$O(n)$ 空间；若使用 `unordered_map`，期望/平均为 $O(n)$ 时间（需要考虑哈希行为）。

---

## 14. 四种 ADT 统一比较（P69–P77）⭐⭐

| 需求 | 推荐 ADT | 核心规则 | 典型 STL 组件 |
|---|---|---|---|
| 撤销最近操作 | Stack | LIFO：最新先处理 | `std::stack` |
| 服务排队任务 | Queue | FIFO：最早先处理 | `std::queue` |
| 两端都要操作 | Deque | 两端插入/删除 | `std::deque` |
| 避免重复、判断出现 | Set | 唯一 Key | `std::set` / `std::unordered_set` |
| 按学号找到成绩 | Map | Key → Value | `std::map` / `std::unordered_map` |

### 14.1 “不同底层表示实现同一个 ADT”的例子（P74）

Stack 可以用数组实现：

```text
底层：[10][20][30]
栈顶：            ↑
```

也可以用链表实现：

```text
head/top → [30] → [20] → [10] → nullptr
```

二者都可以做到 `push/pop/top` 遵循 LIFO；区别在于数组容量、扩容成本、链表节点分配及指针开销。

### 14.2 用“实际移动的元素数量”分析效率（P75）

若一个队列每次出队都把其余元素整体左移：

- 第一次移动 $n-1$ 个；
- 第二次移动 $n-2$ 个；
- ……总计：

$$\sum_{k=1}^{n-1}k=\frac{n(n-1)}2=\Theta(n^2).$$

如果采用移动 head 或循环索引，出队不再搬移所有元素，操作可成为 $O(1)$。这就是**正确表示（Representation）如何改变复杂度**的最佳案例之一。

---

## 15. 课堂题、代码题与易错点总复盘

### 15.1 先做题，再展开答案

**Q1：** 为什么 `([)]` 不能靠统计三类括号出现次数判断是否合法？

<details><summary>解析</summary>

因为括号需要严格按嵌套关系闭合。遇到 `)` 时，最近未闭合的是 `[`，匹配失败。应该用栈保存未匹配的左括号。</details>

**Q2：** 在后缀 `13 5 /` 中，先弹出的是什么操作数？

<details><summary>解析</summary>

先弹出 5，它是**右操作数**；然后弹出 13，是左操作数。实际计算 13/5=2（C++ 整数除法）。</details>

**Q3：** `8 - 3 - 2` 为什么不是 7？

<details><summary>解析</summary>

同级减法左结合：旧 `-` 应在新 `-` 到来时先 reduce，得到 `(8-3)-2=3`。</details>

**Q4：** 循环队列 `Capacity=5, head=4, count=3` 的三个逻辑索引是什么？

<details><summary>解析</summary>

`4`、`(4+1)%5=0`、`(4+2)%5=1`。队列逻辑顺序经过数组末尾并回绕。</details>

**Q5：** 对 RecentCounter，时间戳恰好等于 `t-3000` 是否应当删除？

<details><summary>解析</summary>

不删除。题目是闭区间 `[t-3000,t]`，只有 `<t-3000` 的请求过期。</details>

**Q6：** `map<string,int> m; int x=m["ghost"];` 之后 `m.empty()` 是 true 吗？

<details><summary>解析</summary>

是 false。`operator[]` 为缺失键插入值初始化为 0 的记录，map 已含一个键。</details>

**Q7：** Two Sum 为什么先 `find(need)` 后 `m[x]=i`？

<details><summary>解析</summary>

为了只查询已处理的下标，防止同一个数组位置被当作两个不同下标使用，尤其是 `[3,3]` 场景。</details>

**Q8：** 为什么 `pop()` 不宜直接用作值表达式？

<details><summary>解析</summary>

STL `stack::pop` 与 `queue::pop` 都返回 `void`，没有弹出值。先读取 `top/front` 并保存，再 `pop`。</details>

### 15.2 常见错误一览

| 错误写法/误解 | 为什么不对 | 正确原则 |
|---|---|---|
| `s.push(text[c])`，`c` 实际是 `char` | 把字符当作下标 | `s.push(c)` |
| 左括号入栈后无条件 pop | 未闭合信息被丢失 | 只在右括号匹配后 pop |
| 空栈时 `s.top()` | 不合法访问 | 先 `empty()` |
| 后缀运算把弹出的第一个数当左操作数 | 减法/除法倒序 | first popped = right |
| 中缀遇到同级运算符不归约 | 违反左结合性 | 使用 `>=` |
| 队列 `pop()` 后期待返回值 | C++ API 不返回元素 | 先 front，再 pop |
| `tail==Capacity` 就说物理数组没空间 | 前端槽位未复用 | 循环队列用模运算 |
| 循环队列只按物理下标读元素 | 把存储顺序当逻辑顺序 | 从 head 起取模访问 |
| `m[key]` 当作只读查找 | 未找到会插入 | 使用 `find` |
| `set` 会保留重复值 | set 键唯一 | 重复插入无第二条 |
| Two Sum 先记录当前索引 | 可能使用同一个元素两次 | 先查补数，再记录 |

---

## 16. 高频英语术语表与“最后 10 分钟”

| English | 中文 | 一句话记忆 |
|---|---|---|
| Abstract Data Type (ADT) | 抽象数据类型 | 接口与语义，而非具体存储 |
| Representation | 数据表示 | 内部用数组、链表还是其他结构 |
| Last In First Out (LIFO) | 后进先出 | Stack |
| First In First Out (FIFO) | 先进先出 | Queue |
| Push / Pop / Top | 压入 / 弹出 / 栈顶 | pop 不返回值 |
| Nested Brackets | 嵌套括号 | 最近未闭合者先匹配 |
| Infix / Postfix / Prefix | 中缀 / 后缀 / 前缀 | 运算符位于两个操作数何处 |
| Operator Precedence | 运算符优先级 | `*`、`/` 先于 `+`、`-` |
| Left Associativity | 左结合性 | `8-3-2` 的分组 |
| Reduction | 归约 | 两值+一运算符合成一值 |
| Circular Queue / Ring Buffer | 循环队列 / 环形缓冲区 | 数组索引取模回绕 |
| Front / Back | 队首 / 队尾 | FIFO 的两个端 |
| Deque | 双端队列 | 两端都能插入、删除 |
| Membership Test | 成员检测 | 某个键是否存在 |
| Set / Unique Key | 集合 / 唯一键 | 不重复 |
| Map / Key–Value | 映射 / 键值对 | 一个键对应一个值 |
| Ordered / Unordered | 有序 / 无序容器 | 遍历顺序与实现不同 |
| Amortized Complexity | 均摊复杂度 | 多次操作的总成本平均 |

> [!success] 最后五问
> **1.** 要找“最新”还是“最早”？
> **2.** 要的是“存在性”还是“关联值”？
> **3.** 栈/队列的 `pop()` 是否会返回被移除的值？
> **4.** 循环队列的逻辑位置如何通过 `% Capacity` 映射到物理位置？
> **5.** Map 查找会不会意外插入？
>
> 这五问能答清楚，就掌握了本讲最重要的设计判断。

**课程主线回顾**：从 [[L01_Introduction_中文精讲|L01 数据结构需求]] → [[L03_Standard_Library_中文精讲|L03 容器]] → [[L05_Arrays_Pointers_Memory_中文精讲|L05 内存布局]] → L06 链表 → [[L07_Structs_Classes_Templates_中文精讲|L07 封装与泛型]] → **L08 ADT 与容器选择**。你将逐渐学会不仅“解一道题”，还知道为什么这个结构适合它。
