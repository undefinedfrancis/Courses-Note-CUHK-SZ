# Lecture 08: Stacks, Queues, Sets and Maps

> **课程：** CSC3200 — Data Structures and Advanced Programming
> **Lecture：** 08 — Stacks, Queues, Sets and Maps（栈、队列、集合与映射）
> **主讲：** Jingbang Chen
> **说明：** 本笔记以中文讲解为主，关键概念首次出现时标注 PPT 上的英文原文；关键代码、追踪和易错点尽可能展开。
> **承接：** 本课是"手工数据结构"（L5 数组指针、L6 链表、L7 类）与"标准库容器 STL"之间的枢纽——先建立 **ADT（抽象数据类型）** 思维，再学四种基础容器。

---

## 目录

1. [概念奠基：ADT 与数据结构](#1-概念奠基adt-与数据结构)
2. [栈 Stack：后进先出 LIFO](#2-栈-stack后进先出-lifo)
3. [括号匹配 Nested Brackets](#3-括号匹配-nested-brackets)
4. [后缀表达式 Postfix Expressions](#4-后缀表达式-postfix-expressions)
5. [中缀表达式 Infix：双栈求值](#5-中缀表达式-infix双栈求值)
6. [中缀转前缀 Infix to Prefix](#6-中缀转前缀-infix-to-prefix)
7. [队列 Queue：先进先出 FIFO](#7-队列-queue先进先出-fifo)
8. [循环队列与 deque](#8-循环队列-circular-queue-与-deque)
9. [集合 Set：成员判定](#9-集合-set成员判定)
10. [映射 Map：键值关联](#10-映射-map键值关联)
11. [总结：ADT 与表示](#11-总结adt-与表示)
12. [高危考点速查清单](#12-高危考点速查清单)
13. [自测题与答案](#13-自测题与答案)

---

## 1. 概念奠基：ADT 与数据结构

### 1.1 数据随时间到达（Data Arrive Over Time）

程序总是一条条接收编辑、请求或记录，四种典型场景（幻灯片原文对照）：

| 场景（Situation） | 程序需要什么（What the program needs） | 暗示的操作 |
|------------------|-------------------------------------|-----------|
| 撤销一次编辑（Undo an edit） | **记住并反转最近一次操作** | 读/删最新项 |
| 处理等待请求（Process waiting requests） | **服务最早还在等待的请求** | 读/删最老项 |
| 避免重复记录（Avoid repeated records） | **检查某个值是否出现过** | 成员测试 |
| 查学生分数（Look up a student's score） | **按名字取回关联的值** | 键值查找 |

> 💡 **设计起点永远是"程序需要什么操作"**——这与 Lecture 1 的主线完全一致：
> *Requirements → Operations → Data Structures → Efficiency*
> （需求决定操作 → 操作决定数据结构 → 数据结构决定效率。）

### 1.2 ADT vs 数据结构（考试必考的基础区分）

```text
ADT（Abstract Data Type，抽象数据类型）
    = 存什么值 + 有哪些操作 + 操作是什么含义        （WHAT：契约）

数据结构（Data Structure）
    = 如何组织和存储数据来实现这些操作              （HOW：实现）
```

> 🔑 **幻灯片原话：** *The same ADT can have different implementations, with different efficiency and storage characteristics.*
> **同一个 ADT 可以有不同实现，效率和存储特性各不相同。**

**例子：** 同一个 **Stack ADT**（push/top/pop/empty/size），既可以用"数组 + used 计数"实现，也可以用"链表节点 + head 指针"实现（见 §11.3）——**调用者感受不到区别，但代价不同**。

> 💡 这是软件工程"**接口与实现分离（separation of interface and implementation）**"思想在本课的正式登场，也是 Lecture 7 封装概念的自然延伸。

---

## 2. 栈 Stack：后进先出 LIFO

### 2.1 撤销场景引出栈规则

从文本 `C` 开始，依次插入 `A`、`T`，然后连续撤销：

```text
编辑历史（底 → 顶）:   [A] [T]        ← T 在顶
撤销顺序: T 先撤 → 再撤 A → 无记录可撤，停止
```

**四条需求与效果对照（What the program needs → Effect）：**

| 程序需要 | 效果 |
|---------|------|
| 记录新编辑 | 新记录**盖在旧记录之上**（Keep the older records underneath） |
| 读最新记录 | 知道要撤销哪个动作（Find out which action to undo） |
| 删除最新记录 | **露出前一个动作**（Expose the previous action） |
| 检查无记录 | 没得撤时**停止**（Stop when there is nothing to undo） |

> **LIFO = Last In, First Out（后进先出）。**
> 可访问的一端叫 **top（栈顶）**；**push 从顶加入，pop 从顶移除，top 从顶读取**。
>
> 💡 同样的规则出现在**嵌套工作（nested work）**：*finish the newest unfinished task first*——最先完成的永远是**最新未完成的任务**（函数调用、括号嵌套、撤销都是它）。

---

### 2.2 数组实现：状态设计

```cpp
const int Capacity = 5;
int A[Capacity];
int used = 0;
// push 三次后: used = 3, top 是 A[used - 1] = A[2]
//   [10] [20] [30] [ · ] [ · ]
//    [0]  [1]  [2]  [3]  [4]
```

**状态规则：**
- 活动元素是 `A[0] .. A[used - 1]`（**前 used 个槽位**）；
- **`used == 0` 就是空栈**（*When used is 0, the stack is empty*）；
- top 永远是 **`A[used - 1]`**。

> 📌 这正是 **Lecture 5 §2.8 "容量 vs 已用长度（Capacity vs Used Length）"** 的复用——**分配长度（Capacity）固定，已用长度（used）变化**。数据结构设计的语言是相通的。

---

### 2.3 三个操作的边界保护（Guards）

```cpp
bool push(int x) {
    if (used == Capacity) return false;   // 满栈保护：A 和 used 原样不动
    A[used] = x;                          // 写进第一个空闲槽
    ++used;
    return true;
}

bool pop() {
    if (used == 0) return false;          // 空栈保护：used 保持 0
    --used;                               // 只后退 used
    return true;                          // 数组旧值不必擦除
}

bool top(int& value) {
    if (used == 0) return false;          // 空时 value 保持不变
    value = A[used - 1];                  // 复制栈顶到输出参数
    return true;                          // 绝不修改 used
}

bool empty() { return used == 0; }
int  size()  { return used; }
```

**三条设计要点（每条都有考试价值）：**

1. **返回 `bool` 表示成功与否**：
   - 满栈 push → `false`，**状态原样保留**（*A full stack returns false and leaves A and used unchanged*）；
   - 空栈 pop/top → `false`，什么都不动。
2. **`top` 用 `int& value` 输出参数**——这是 **Lecture 4 引用参数**的经典用法：函数通过引用"带出"结果，同时用返回值表达成败。**top 只读，永远不动 `used`**。
3. **pop 不擦除数组值**（*The array value need not be erased*）——只是 `used` 后退，旧值留在原地**无害**（它们不再是"活动元素"）。这叫**惰性删除（lazy removal）**思想。

> ⚠️ **对比 Lecture 6 链表 popFront**：链表必须 `delete victim`（真释放内存），数组栈只需 `--used`——**不同表示，不同清理代价**，这正是 ADT "同一个契约、不同实现"的体现。

---

### 2.4 栈里存 struct：撤销记录

一个撤销记录需要**位置 + 插入的字符**两个信息：

```cpp
struct Edit { int position; char inserted; };

Edit A[Capacity];
int used = 0;
A[used++] = Edit{1, 'A'};     // 构造一个 Edit 记录并入栈
```

> 💡 **栈的元素可以是任意类型**——int、string，或整个 struct（**L7 的知识直接用上**）。*The rule stays the same whether an item is an integer or an entire struct.*
>
> 撤销时：取出记录 → 对文档施加它的逆操作（删除该位置的字符）——**"应用其逆"是另一个操作（applying its inverse）**，与栈本身无关。

---

### 2.5 使用 std::stack

```cpp
#include <stack>

std::stack<Edit> history;          // 创建空栈
history.push(Edit{1, 'A'});        // 入栈
Edit latest = history.top();       // 读栈顶（返回引用）
history.pop();                     // 出栈（返回 void）
```

**接口差异对照表（自写数组版 vs `std::stack`，易考）：**

| 接口项 | 我们的固定数组版 | `std::stack` |
|--------|----------------|--------------|
| push | 返回 `bool`（满则 false） | 通常不返回成败（先自己查满/异常策略） |
| top | `top(int&)` 输出参数版 | **`top()` 返回引用** |
| pop | 返回 `bool` | **返回 `void`** |
| 保护责任 | 每个函数自带边界保护 | **调用者必须先 `empty()` 再 `top()`/`pop()`** |
| size | `int size()` | `size()` 报告元素个数 |

> ⚠️ **最重要的差异：`std::stack` 对空栈调用 `top()`/`pop()` 是未定义行为（undefined behavior）。**
> *For `std::stack`, check `empty()` before `top()` or `pop()`.*
> 标准库把**契约的另一半（前置条件）交给了调用者**——这是"防御性写在接口里"和"防御性写在调用点"两种风格的对比。

---

## 3. 括号匹配 Nested Brackets

### 3.1 规则与四种失败情况

> **核心规则：右括号必须匹配最近一个未匹配的左括号**
> （*A closing bracket must match the most recent unmatched opening bracket.*）

| 输入 | 结果 | 原因 |
|------|------|------|
| `([])` | ✅ Accept | 每个 closer 都匹配**当前栈顶** |
| `([)]` | ❌ Reject | `)` 到达时 **`[` 还在栈顶** |
| `((` | ❌ Reject | 结束时**还有未闭合的左括号** |
| `)` | ❌ Reject | **没有左括号可匹配** |

> ⚠️ **只数个数是不够的**（*Matching counts alone cannot establish correct nesting*）：
> `([)]` 左右括号各两个、个数完全平衡，但**嵌套顺序错误**。
>
> 💡 **为什么用栈？** 因为需求是"最近一个未匹配的（most recent unmatched）"——**LIFO 恰好保存了未完成工作的顺序**。栈顶永远是"下一个必须被闭合"的左括号。

---

### 3.2 算法逐步展开（成功追踪：`([])`）

**伪代码：**

```text
for each bracket c:
    if c 是左括号:        push c
    else if 栈空:         reject          ← 先查空！
    else if 栈顶不匹配 c:  reject
    else:                 pop
accept 仅当 栈空                            ← 最终检查
```

**追踪 `([])`：**

| 读到 | 动作 | 栈状态 | 结果 |
|------|------|--------|------|
| `(` | push | `(` | 继续 |
| `[` | push | `(` `[` | 继续 |
| `]` | 栈非空、栈顶 `[` 匹配 → pop | `(` | 继续 |
| `)` | 栈非空、栈顶 `(` 匹配 → pop | 空 | 继续 |
| 结束 | `empty()` 检查 | 空 | ✅ **Accept** |

**失败追踪（`([)]`）：**

| 读到 | 动作 | 栈状态 |
|------|------|--------|
| `(` | push | `(` |
| `[` | push | `(` `[` |
| `)` | 栈顶是 `[`，**不匹配** | `(` `[` → ❌ **Reject** |

> 💡 **关键洞察（幻灯片原文）：** *Reject: `)` cannot close `[`. A matching `(` lower in the stack does not help.*
> **下层那个能匹配的 `(` 帮不上忙——栈只让你看到顶。** 这就是嵌套必须用栈（而非计数）的原因。

---

### 3.3 C++ 实现

```cpp
// helpers: isOpening(c) 识别左括号；matches(open, close) 判断配对
bool valid(const string& text) {
    stack<char> s;
    for (char c : text) {
        if (isOpening(c))
            s.push(c);
        else if (s.empty() || !matches(s.top(), c))   // ★ 先 empty 再 top
            return false;
        else
            s.pop();
    }
    return s.empty();                                  // ★ 最终查空
}
```

**两个必须记住的检查点：**

1. **循环内：`s.empty()` 写在 `||` 左边**——短路求值保证栈空时**不会**读 `s.top()`（Lecture 6 `&&` 顺序规则的翻版）；
2. **循环后：`return s.empty()`**——捕获"`((` 左括号没消化完"这类**在输入读完时才暴露**的错误。

---

## 4. 后缀表达式 Postfix Expressions

### 4.1 三种记号法对照

**后缀（Postfix）= 每个运算符跟在它的两个操作数后面。**

| 中缀 Infix | 后缀 Postfix | 说明 |
|-----------|-------------|------|
| `4 - 1` | `4 1 -` | 运算符后置 |
| `3 * (4 - 1)` | `3 4 1 - *` | **不需要括号！** |
| `2 + 3 * (4 - 1)` | `2 3 4 1 - * +` | 优先级由顺序自然体现 |

> 💡 **核心洞察：** *When an operator arrives, its operands are the two most recent unfinished values.*
> **运算符到达时，它的操作数就是最近两个未完成的值**——栈的 LIFO 与后缀天然配对。

---

### 4.2 求值规则

| 记号或条件 | 动作 |
|-----------|------|
| 数字 | **push** 它的值 |
| 二元运算符 | **pop 右、pop 左**，push 结果 |
| 输入结束 | **恰好剩一个值**就是答案 |

```cpp
int right = values.top(); values.pop();      // ★ 第一个弹出的是右操作数
int left  = values.top(); values.pop();      //   第二个弹出的是左操作数
values.push(apply(op, left, right));
```

**合法性前提：** 对合法的二元表达式，每个运算符到达时栈里**至少有两个值**可用。

---

### 4.3 完整追踪：`2 3 4 1 - * +`

对应中缀 `2 + 3 * (4 - 1)`，答案应为 `11`。

| 步骤 | 读到 | 动作 | 值栈（底 → 顶） |
|:---:|------|------|----------------|
| 1 | `2` | push 2 | `2` |
| 2 | `3` | push 3 | `2 3` |
| 3 | `4` | push 4 | `2 3 4` |
| 4 | `1` | push 1 | `2 3 4 1` |
| 5 | `-` | **先弹 1（右）、再弹 4（左）** → `4 - 1 = 3` push | `2 3 3` |
| 6 | `*` | 弹 3（右）、弹 3（左） → `3 * 3 = 9` push | `2 9` |
| 7 | `+` | 弹 9（右）、弹 2（左） → `2 + 9 = 11` push | `11` |
| 8 | 结束 | 栈里**恰好一个值** | **答案 `11`** ✅ |

> 📌 **第 5 步值得细看**：栈顶是 `4` 和 `1`，弹出顺序**先 1（右操作数）后 4（左操作数）**，算出 `4 - 1 = 3` 压回——此时栈是 `2, 3, 3`（底部的 `3` 是原表达式里的乘数，顶部的 `3` 是 `4-1` 的结果）。
> 第 6 步 `*` 正好把这两个 `3` 相乘得 `9`——**这正是 `3 * (4 - 1)` 在后缀里的样子：运算符在两个操作数之后到达**。
> 第 7 步 `+` 把 `2` 和 `9` 相加，**结束时恰好一个值 = 答案**。

---

### 4.4 三个关键易错点（幻灯片专门标注）

**① 先弹出的是右操作数（The first value popped is the right operand.）**

| 后缀 | 计算 | 结果 |
|------|------|------|
| `13 5 /` | `13 / 5` | **2** |
| `5 13 /` | `5 / 13` | **0** |
| `-7 3 /` | `-7 / 3` | **-2** |

> ⚠️ **操作数顺序完全由弹出顺序决定**——`13 5 /` 和 `5 13 /` 结果天差地别。记忆口诀：**先弹右、再弹左**（right popped first）。

**② C++ 整数除法向零取整**
`-7 / 3 = -2`（丢弃小数部分朝零方向），不是 `-3`。

**③ 数字记号 vs 运算符记号**
**`"-11"` 是一个数字（number token），`"-"` 才是运算符**——读 token 时必须区分"负号贴在数字上"和"独立的减号"。（本课的求值器假设**不含一元符号 unary signs**，所以这在合法输入中不出现，但读题时要小心。）

---

## 5. 中缀表达式 Infix：双栈求值

### 5.1 为什么需要两个栈

在 `2 + 3 * (4 - 1)` 中，**值和运算符都要"等一等"**：

- 读到 `2`：想立刻用它？不行——后面可能跟着 `+`；
- 读到 `+`：想立刻算？不行——后面可能有更高优先级的 `*`；
- 读到 `(`：必须**暂停**当前运算，等括号里的先算完。

```text
值栈 values        : 存操作数和中间结果（operands and intermediate results）
运算符栈 operators  : 存"还完不成的活"（work that cannot be finished yet）
```

**两者职责不同：** values 等待被计算，operators 等待合适的时机被触发。

---

### 5.2 Infix Token 规则表（完整版）

| 到达的 token | 动作 |
|-------------|------|
| **数字** | 读完整个数（如 `120`），push 到 values |
| **`(`** | push 到 operators（**边界标记 boundary**） |
| **`)`** | **reduce 直到遇到 `(`**，然后**丢弃 `(`** |
| **二元运算符** | 先 reduce **优先级 ≥ 自己**的（遇到 `(` 停），再 push 自己 |
| **输入结束** | **reduce 剩余所有运算符** |

> **优先级：** `*` 和 `/` = 2；`+` 和 `-` = 1。
>
> ```cpp
> int precedence(char op) {
>     if (op == '*' || op == '/') return 2;
>     return 1;
> }
> ```

---

### 5.3 reduce()：一次归约

**触发时机：** 两个操作数 + 一个二元运算符都就绪（*Two operands and a binary operator are ready*）。

```cpp
int  right = values.top();    values.pop();
int  left  = values.top();    values.pop();
char op    = operators.top(); operators.pop();
values.push(apply(op, left, right));
```

**示例（幻灯片追踪片段）：** `4 - 1` 就绪时执行一次 reduce：

```text
reduce 前:  values = [2, 3, 4, 1]     operators = [..., -, (]
                        ↑弹出1  ↑弹出4
reduce 后:  values = [2, 3, 3]         operators = [..., (]
                          ↑ push(4-1=3)
```

> 💡 **注意：** 一次 reduce 只消化**一个运算符 + 两个值**——更老的值（这里的 `2`、`3`）和运算符（外层的 `+`）**继续等待**（*The older values and operators still wait*）。这是**逐步归约**，不是一次算完。

---

### 5.4 完整追踪：`2 + 3 * (4 - 1)`

| 读到 | values（底→顶） | operators（底→顶） | 动作 |
|------|----------------|-------------------|------|
| `2` | `2` | 空 | push 数字 |
| `+` | `2` | `+` | 无更高优先级，push |
| `3` | `2 3` | `+` | push 数字 |
| `*` | `2 3` | `+ *` | `*` 优先级 > `+`，不 reduce，直接 push |
| `(` | `2 3` | `+ * (` | push 边界 |
| `4` | `2 3 4` | `+ * (` | push 数字 |
| `-` | `2 3 4` | `+ * ( -` | **`(` 在栈顶，停止 reduce**，push `-` |
| `1` | `2 3 4 1` | `+ * ( -` | push 数字 |
| `)` | `2 3 4` → `2 3` → 结果 `2 3 3` | `+ *` | **reduce 到 `(`**：算 `4-1=3`，丢弃 `(` |
| 结束 | `2 3 3` → `2 9` → `11` | 空 | **reduce 所有剩余**：`3*3=9`，再 `2+9=11` |

**最终：** 无运算符剩、**恰好一个值 `11`** = 答案。

> 📌 与后缀求值殊途同归——**同样的 reduce 核心代码**，只是触发时机由"优先级规则"而非"记号顺序"决定。

---

### 5.5 ⭐ 同优先级：左结合（关键规则）

**问题：** `8 - 3 - 2` 应该算成 `(8 - 3) - 2 = 3`，而不是 `8 - (3 - 2) = 7`。

**解法——reduce 条件用 `>=`：**

```cpp
while (!operators.empty()
       && operators.top() != '('
       && precedence(operators.top()) >= precedence(incoming))   // ★ >=
    reduce();
operators.push(incoming);
```

**追踪 `8 - 3 - 2`（第二个 `-` 到达时）：**

| 检查 | 值 | 结论 |
|------|-----|------|
| `operators.top() != '('` | 顶是 `-` | ✅ 不是左括号 |
| `precedence('-') >= precedence('-')` | `1 >= 1` | ✅ **相等也要 reduce！** |
| 动作 | | **先算 `8 - 3 = 5`**，再 push 新的 `-` |

输入结束 reduce `5 - 2 = 3` → **分组是 `(8 - 3) - 2`**。

> ⚠️ **如果把 `>=` 改成 `>`：** 第二个 `-` 到达时优先级相等、**不 reduce**，`-` 压在旧 `-` 之上，最后变成 `8 - (3 - 2) = 7`——**右结合，与数学惯例矛盾**。
>
> 💡 **口诀：同优先级先到先算（左结合），所以条件必须包含"等于"。**

---

### 5.6 程序假设与细节

```cpp
int precedence(char op) { if (op == '*' || op == '/') return 2; return 1; }
```

1. **读完整的整数 token**（如 `120`），跳过 token 之间的空格；
2. **用 reduce() 把两个值和一个待处理运算符合并**；
3. 本程序假设：**表达式合法**、算术装得下 `int`、**不含一元符号（unary signs excluded）**；
4. **负结果是允许的**：`8 / (3 - 5)` 求值为 `-4`（整数除法向零取整）。

---

## 6. 中缀转前缀 Infix to Prefix

### 6.1 前缀记号（Prefix）

**前缀 = 运算符放在两个操作数之前：**

| 中缀 Infix | 前缀 Prefix |
|-----------|------------|
| `4 - 1` | `- 4 1` |
| `3 * (4 - 1)` | `* 3 - 4 1` |
| `2 + 3 * (4 - 1)` | `+ 2 * 3 - 4 1` |

> 💡 **幻灯片原话：** *The prefix token order preserves the grouping, so no parentheses are needed.*
> **前缀的记号顺序本身保留了分组信息，所以不需要括号。**（和后缀一样——这是"无括号记号法"的共同性质。）

---

### 6.2 双栈结构：拼文本而非算数值

与求值器**同一套括号和优先级规则**，区别只在"combine 而非 apply"：

| 栈 | 存什么 |
|----|--------|
| `stack<string> pieces` | 一个**完整的前缀片段**，如 `"4"` 或 `"- 4 1"` |
| `stack<char> operators` | 待处理的二元运算符，或 `(` |

**combine() —— 两个小片段合成一个大片段：**

```text
right = top(pieces); pop(pieces)
left  = top(pieces); pop(pieces)
op    = top(operators); pop(operators)
push(pieces, join(op, left, right))

join("-", "4", "1")  →  "- 4 1"     // 用空格分隔记号
```

> ⚠️ **两个顺序细节：**
> 1. **先弹右片段、再弹左片段**（与求值器"先右后左"一致）；
> 2. **拼接顺序是 `op left right`**——运算符放最前，左片段在中间，右片段在最后。
>
> 📌 **"构建文本而不是计算 4 - 1"**（*Build text instead of evaluating `4 - 1`*）——同一个算法骨架，换一个 combine 就从中缀求值变成中缀转前缀。

---

### 6.3 Infix-to-Prefix 规则表

从左到右扫描，括号与优先级规则**与求值器完全相同**：

| Token | 动作 |
|-------|------|
| 数字 | 把完整的数字**记号作为文本** push 到 pieces |
| `(` | push 到 operators |
| `)` | **combine 直到 `(`**，然后丢弃 `(` |
| 运算符 | **combine 优先级 ≥ 自己的**（遇 `(` 停），再 push 自己 |
| 输入结束 | **combine 所有剩余运算符** |

> **同优先级依然左结合：`8 - 3 - 2` 变成 `- - 8 3 2`**（先算 `8-3`，其片段 ` - 8 3` 再参与外层）。

---

### 6.4 追踪：`2 + 3 * (4 - 1)` → `+ 2 * 3 - 4 1`

| 读到 | pieces（底→顶） | operators（底→顶） |
|------|----------------|-------------------|
| `2` | `"2"` | 空 |
| `+` | `"2"` | `+` |
| `3` | `"2" "3"` | `+` |
| `*` | `"2" "3"` | `+ *` |
| `(` | `"2" "3"` | `+ * (` |
| `4` | `"2" "3" "4"` | `+ * (` |
| `-` | `"2" "3" "4"` | `+ * ( -` |
| `1` | `"2" "3" "4" "1"` | `+ * ( -` |
| `)` | combine 到 `(`：`join("-","4","1")="- 4 1"` → `"2" "3" "- 4 1"` | `+ *` |
| 结束 | `*`：`join("*","3","- 4 1")` → `"2" "* 3 - 4 1"`；`+`：`join("+","2",...)` | 空 |

**最终 pieces 里只剩一个片段：`+ 2 * 3 - 4 1`** ✅

> 📌 **combine 的时机与 reduce 完全同步**——`)` 触发消化、同优先级提前消化、结束全消化。**改变的只有"产物"：数值 → 文本。**

---

## 7. 队列 Queue：先进先出 FIFO

### 7.1 打印机场景

打印机一次处理一个作业，忙碌时新作业持续到达：

```text
到达顺序:  Job A → Job B → Job C     （front 在左，back 在右）

A 完成后应当运行 B，而不是 C；
后来的作业排到 C 后面。
```

> 💡 **幻灯片原话：** *The program must preserve the order of the waiting jobs.*
> **程序必须保持等待作业的顺序**——这正是队列（Queue）的用武之地。

---

### 7.2 队列操作表

| 需要的动作（Required action） | 队列操作 | 说明 |
|------------------------------|---------|------|
| 新到达项加到**尾部** | `push(x)` | 新来者排到 back |
| 读**最老**的等待项 | `front()` | **只读，队列不变** |
| 移除最老项 | `pop()` | 真正移除 |
| 检查有无等待项 | `empty()` | 读端点前必查 |

> **FIFO = First In, First Out（先进先出）。**
> *Reading `front()` leaves the queue unchanged. `pop()` removes the item.*
> **出队顺序 = 到达顺序。**

**视觉模型：**

```text
front（出）  ←  [C] [D]  ← back（入）
                ↑ pop() 移除 C；新到达从 back 追加
```

---

### 7.3 数组队列：head / tail

```cpp
class ArrayQueue {                                // ← L7 的 class 实战
    static constexpr int Capacity = 5;
    int A[Capacity]{}, head = 0, tail = 0;
public:
    bool push(int x);
    bool empty() const;
    int  front() const;
    void pop();
};
```

**状态设计：**

- `head` 标记**第一个等待项**的位置；`tail` 标记**下一个空闲槽**；
- 初始空队列：`head = 0, tail = 0`；
- **活动区间 = `A[head .. tail)`（半开区间）**，大小 = `tail - head`。

```cpp
bool push(int x) {
    if (tail == Capacity) return false;   // 满（tail 到头）
    A[tail++] = x;                        // 写入并后移 tail
    return true;                          // 一次写入，零移动！
}
bool empty() const { return head == tail; }
int  front() const { assert(!empty()); return A[head]; }
void pop()         { assert(!empty()); ++head; }   // 只前移 head，不擦值
```

**示例追踪：** 两个等待值 `10, 20`（head=1, tail=4 之前的状态），push 40：

```text
push(40): tail=4 → A[4]=40, tail=5, return true
          [10] [20] [30] [40] [ · ]
           [0]  [1]  [2]  [3]  [4]
                      head=1      tail=5(或4，按具体状态)
```

**pop 前进 head 的效果（head=1 tail=4 → pop）：**

```text
pop(): head → 2，等待值变成 30 和 40；槽 0、1 成为"废弃区"
       [10] [20] [30] [40] [ · ]
        ↑废弃       head=2    tail=4
```

> ⚠️ **朴素数组队列的根本缺陷：** `head` 单调右移，**前面的废弃槽永远用不上**——最终 `tail == Capacity` 拒绝一切新作业，即使队列里只有 2 个元素。**这正是 §8 循环队列要解决的问题。**

---

### 7.4 使用 std::queue

```cpp
#include <queue>

queue<int> jobs;
jobs.push(10);
jobs.push(20);
jobs.front();    // 读第一个等待值（只读）
jobs.pop();      // 移除第一个（返回 void）
jobs.empty();    // 是否为空
jobs.size();     // 等待项个数
```

| 操作 | 含义 |
|------|------|
| `front()` / `back()` | 读第一个 / 最后一个等待值 |
| `pop()` | 移除 front 值，**返回 void** |
| `empty()` / `size()` | 判空 / 计数 |

> ⚠️ **调用 `front()`、`back()` 或 `pop()` 之前必须检查 `empty()`**——与 `std::stack` 同样的保护责任外移。

---

### 7.5 丢牌问题（UVA 10935 · Throwing Cards Away I）

**规则：** 牌 `1..n`，front 在左。**丢掉最前一张 → 把新的最前一张移到末尾**，重复到只剩一张。问剩下哪张？

**追踪（n = 5）：**

```text
初始:        [1] [2] [3] [4] [5]
丢 1，移 2 到尾:   [3] [4] [5] [2]
丢 3，移 4 到尾:   [5] [2] [4]
丢 5，移 2 到尾:   [4] [2]
丢 4（最后剩一张，停止）
剩余: [2]        ✅ 输出 2
```

（幻灯片：**Discarded: 1, 3, 5, 4 → 剩 2**）

**C++ 实现：**

```cpp
queue<int> cards;
for (int i = 1; i <= n; ++i) cards.push(i);

while (cards.size() > 1) {
    cards.pop();                 // ① 丢掉最前一张
    int x = cards.front();       // ② ★ 先把新的最前复制到 x
    cards.pop();                 // ③ 再移除它
    cards.push(x);               // ④ 追加到队尾
}
cout << cards.front() << '\n';   // 报告剩下的一张
```

> ⚠️ **两个关键点（幻灯片标注）：**
> 1. **`pop()` 返回 void——必须先 `front()` 复制进 x 再 pop**（否则信息丢失）；
> 2. **每轮淘汰一张，n 张牌需要 n − 1 轮**（Five cards therefore need four rounds）。
>
> 📌 **算法结构完全贴合 FIFO：** "丢弃"和"轮转"都是对 front/back 的天然操作——**模拟题的难点不在队列，在规则翻译**。

---

### 7.6 统计最近请求（Counting Recent Requests）

**问题：** 每个请求带严格递增的时间戳 `t`（毫秒）。每次到达后，统计闭区间 `[t − 3000, t]` 内的请求数。

| 新时间戳 | 窗口 | 计数 |
|---------|------|------|
| 1 | [-2999, 1] | 1 |
| 100 | [-2900, 100] | 2 |
| 3001 | [1, 3001] | 3 |
| 3002 | [2, 3002] | 3（时间戳 1 过期被移出） |

> 📌 **边界规则：时间戳等于 `t − 3000` 的请求保留**（闭区间 inclusive interval，所以判断用 `<` 而非 `<=`）。

**核心代码（极短但精妙）：**

```cpp
q.push(t);
while (!q.empty() && q.front() < t - 3000)
    q.pop();                 // 只清理过期的（队首）
return q.size();
```

**追踪（下界 = t − 3000）：**

| 到达 t | 下界 | push 后队列 | 清理（队首 < 下界才弹） | 最终队列 | size |
|:---:|:---:|-----------|---------------------|---------|:---:|
| 1 | -2999 | `[1]` | 无 | `[1]` | 1 |
| 100 | -2900 | `[1, 100]` | 无（1、100 都 ≥ -2900） | `[1, 100]` | 2 |
| 3001 | 1 | `[1, 100, 3001]` | `1 < 1` 假 → 不弹（**等于下界保留！**） | `[1, 100, 3001]` | 3 |
| 3002 | 2 | `[1, 100, 3001, 3002]` | `1 < 2` 真 → 弹 1；`100 < 2` 停 | `[100, 3001, 3002]` | 3 |

> 📌 **两处最易错：**
> - `t=3001` 时时间戳 **1 恰等于下界 1，闭区间保留**（若手滑写成 `<=` 就多弹了）；
> - `t=3002` 时**只弹掉 1**，因为 `100 ≥ 2` 还在窗口内——`while` 逐个检查，直到队首达标为止。

> 💡 **为什么用队列？** 时间戳严格递增 ⇒ **FIFO 顺序 = 时间顺序** ⇒ **过期请求永远在队首**——一次 `while` 就把窗口左端扫干净。这就是 **Week 3 滑动窗口（sliding window）** 思想的容器化实现。
> （幻灯片统计：四次到达共 **4 次 push、1 次 pop**——每个元素最多进一次出一次，**均摊 O(1)**。）

---

## 8. 循环队列 Circular Queue 与 deque

### 8.1 问题：重用前端槽位

**场景：** `Capacity = 3, head = 1, tail = 3`，只有 20 和 30 在等待，**槽 0 已空闲**：

```text
[ · ] [20] [30]
 [0]   [1]   [2]
 ↑槽0可用，但 tail == Capacity → push 被拒绝！
```

> *Our first array queue still rejects a push because `tail` has reached `Capacity`.*
> **朴素队列的浪费**——必须让索引**绕回零（wrapping an index to zero）**。

---

### 8.2 方案：head + count 环形索引（考试重点）

**用 `count`（元素个数）替代 `tail`，索引用取模运算绕回：**

```text
capacity = 3, head = 1, count = 3（已满）
[40] [20] [30]
 [0]  [1]  [2]
  ↑插入 40 的槽位 = (1 + 2) % 3 = 0 —— 跨过数组末尾绕回！

队列逻辑顺序: 20 → 30 → 40
```

**索引规则表（Index Rules，必须背下）：**

| 动作或条件 | 规则 |
|-----------|------|
| 空 / 满 | `count == 0` / `count == Capacity` |
| **插入槽位**（不满时） | `A[(head + count) % Capacity]` |
| **移除非空队列** | `head = (head + 1) % Capacity; --count;` |
| 插入成功 | `++count; return true;` |

**逐条解释：**

1. **`(head + count) % Capacity`**：`head + count` 逻辑上是"队尾后一格"，取模让它**绕回**数组起点；
2. **`(head + 1) % Capacity`**：出队时 head 前进一格，到末尾时**绕回 0**；
3. **`count` 是唯一的空/满判据**——`head` 和 `count` 足以推导一切（`tail = (head + count) % Capacity` 隐含在公式里）；
4. **被拒绝的操作不改变队列**（与数组栈一致的设计哲学）；
5. 前提：**capacity 是正数（The capacity is positive）**。

> 🔑 **思想同源：** 这与 **Lecture 6 循环链表**一模一样——**用取模把线性存储变成逻辑上的环**。区别是：链表绕的是"指针指向"，数组队列绕的是"下标数字"。
>
> ⚠️ **对比 `std::queue`：** 标准库默认就是高效实现（通常底层是 deque），你**不需要手写循环队列**——但考试要能**写出规则表和 `%` 公式**。（LeetCode 622 Design Circular Queue 正是练这个。）

---

### 8.3 deque：双端队列（Double-Ended Queue）

```cpp
#include <deque>
deque<int> values;

// 插入
values.push_front(x);    // 从 front 端插入
values.push_back(x);     // 从 back 端插入
// 读取
values.front();  values.back();
// 移除
values.pop_front();      // 从 front 端移除
values.pop_back();       // 从 back 端移除
// 检查
values.empty();
```

> 💡 **A deque lets the program choose either end.**
> **deque 让程序任选一端操作**——比 stack（只许一端）和 queue（固定进/出端）都灵活。
>
> **注意事项（与 stack/queue 相同）：**
> - 读任一端前先 `empty()`；
> - **pop 操作返回 void**（先复制再删）；
> - 标准库管理底层存储（通常也是分段数组），程序不碰索引。

**四容器一屏对照（本课中段的 "Few More Containers"）：**

| 容器 | 关键操作 | 选择场景 |
|------|---------|---------|
| `deque` | 两端都能增删 | 需要**任选一端** |
| `set` | 存唯一值 + 成员测试 | **"见过没有？"** |
| `map` | 每键关联一个值 | **"按名字取值"** |

---

## 9. 集合 Set：成员判定

### 9.1 签到场景（Student Check-In）

学生在门口扫 ID，**可能重复扫**：

```text
扫描顺序: A17  B04  A17  C12
四次扫描，但只有 三个不同学生（A17, B04, C12）
```

两个问题：**B04 签到了吗？** **一共来了几个不同的学生？**

> 💡 **核心需求：** *Remember which IDs have appeared, without counting the same ID twice.*
> **记住哪些 ID 出现过，且不重复计数**——这就是**成员判定（membership test）**。

---

### 9.2 为什么不用 vector？

vector 方案：每个 checked-in ID 存一份，**插入前必须全表搜索去重**：

```text
当前存的 ID: [A17] [B04] [C12]
查 D08: 逐个比较 → 3 次比较（每个新 ID 都是 O(n) 搜索）
```

> **幻灯片原话：** *Before adding an ID, our code must search for it to prevent a duplicate.*
> *A set packages membership checks, insertion and removal into one interface.*
>
> **set 把"成员检查 + 插入 + 删除"打包成一个接口**——这正是 **Lecture 7 封装（encapsulation）** 思想在标准库容器上的体现：**去重逻辑不再散落在调用者代码里**。

---

### 9.3 Set 的定义与应用场景

**集合（Set）存储唯一的键（unique keys）。** 这里每个键是一个学生 ID。

```text
{ A17, C12 }
问: B04 在吗？ → No
```

> 💡 **可以问任意键，不只是最新/最老的**（*We can ask about any ID, not only the newest or oldest one*）——**对比 stack/queue 只能碰端点，set 打破了"访问位置"的限制**。

| 应用 | 存的键 | 成员问题 |
|------|--------|---------|
| 发邀请（Send invitations） | Email 地址 | 这个地址邀过了吗？ |
| 网页爬取（Explore web pages） | 访问过的 URL | 这页爬过了吗？ |
| 权限检查（Check access） | 授权用户 ID | 这用户有权限吗？ |

> 💡 **选一个能标识一个实体的键（a key that identifies one entity）；重复插入只留一份。**

---

### 9.4 std::set 用法

```cpp
#include <set>       // set 容器
#include <string>    // string 键

set<string> s;             // 创建空的 string 键集合
s.insert(key);             // 缺则添加；重复 key 不产生副本
s.erase(key);              // 删除；返回 1（删了）或 0（没这键）
s.clear();                 // 清空
```

> 📌 `set<T>` 中的 `T` 就是**键类型（key type）**。

**检查与遍历：**

| 语法 | 含义 |
|------|------|
| `s.find(key)` | 返回 key 的**迭代器**；不存在返回 `s.end()` |
| `s.count(key)` | 存在 → **1**，不存在 → **0** |
| `s.size()` / `s.empty()` | 键个数 / 是否为空 |
| `s.begin()` / `s.end()` | 遍历起点 / 末尾标记 |
| `for (const auto& key : s)` | **按键序遍历**；**永远不解引用 `end()`** |

> ⚠️ **两个易混点：**
> 1. **`count()` 不是"数重复个数"**——set 里没有重复，它**只回答存在性（0 或 1）**，是 `find() != end()` 的简写；
> 2. **遍历是有序的**——`std::set` 内部是**平衡 BST**（见 §11.4），所以 `for` 循环**按键从小到大**访问。

**完整示例：**

```cpp
set<string> present{"A17", "B04", "A17"};   // ★ 初始化列表里 A17 重复 → 只留一份
present.insert("C12");

bool hasB04 = present.find("B04") != present.end();   // true（找到迭代器）
present.erase("B04");

for (const string& id : present)
    cout << id << ' ';        // 输出: A17 C12（按键序，B04 已删）
```

---

### 9.5 LeetCode 217 · Contains Duplicate

**题目：** 任一值出现至少两次则返回 true。

**示例：** `nums = [1, 2, 3, 1]` → true（1 在下标 0 和 3 重复）。

**思想：** *Let `seen` contain all values from earlier positions.*——**`seen` 集合记住之前出现过的值**。

```text
seen = 空 set
for 每个值 x in nums:
    if x 已在 seen:  return true      ← 当前值在"更早位置"里出现过
    把 x 插入 seen
return false
```

**追踪 `[1, 2, 3, 1]`：**

| 下标 | x | seen（处理前） | 动作 |
|:---:|:---:|--------------|------|
| 0 | 1 | `{}` | 不在 → insert → `{1}` |
| 1 | 2 | `{1}` | 不在 → insert → `{1, 2}` |
| 2 | 3 | `{1, 2}` | 不在 → insert → `{1, 2, 3}` |
| 3 | 1 | `{1, 2, 3}` | **已在！→ return true** ✅ |

> 💡 **复杂度对比：**
> - vector 搜索：每个元素 O(n) → 总 O(n²)；
> - **set：插入/查询期望 O(log n) → 总 O(n log n)**（内部是平衡树）。
>
> 📌 这题在你 Week 1 的练习清单里——**当时你可能用排序或暴力做的，现在有了容器化的标准解法**。

---

## 10. 映射 Map：键值关联

### 10.1 从 set 到 map 的需求跃迁

签到集合只知道"B04 **来没来**"，不知道"B04 **多少分**"：

```text
学号(key) → 分数(value)
A17  → 84
B04  → 93      ← 同一个 key 可反复更新
C12  → 84      ← 不同 key 可以同值
```

> **定义：map 给每个唯一键关联一个值（A map associates one value with each unique key）。**
> 这里 ID 是键，分数是值。

**记录与更新的规则：**
- 每个 ID 只保留**一个**分数；
- **"查无记录" ≠ "存储了 0 分"**（*Missing is different from a stored score of 0*）——这是 map 语义里最容易踩的坑（见 §10.4）。

---

### 10.2 应用场景表

| 应用 | 键（Key） | 关联值（Associated value） |
|------|----------|--------------------------|
| 通讯录（Contact book） | 联系人 ID | 主电话号码 |
| 库存（Inventory） | 商品 ID | 库存数量 |
| 词频统计（Word counts） | 单词 | 出现次数 |

> **词频例子：** 输入 `cat, dog, cat` → `cat: 2, dog: 1`。
> 💡 **同一个键总能回到同一条记录，即使它的值改过**（*The same key leads back to the same record, even when its value changes*）——**键是地址，值是内容**。

---

### 10.3 std::map 用法

```cpp
#include <map>
#include <string>

map<string, int> m;        // string 键、int 值的空映射
m[key] = value;            // 键缺失 → 添加；已存在 → 更新（一个运算符两用）
m.erase(key);              // 删记录；返回 1 或 0
m.clear();                 // 清空
```

> 📌 `map<K, V>` 中 **K = 键类型，V = 关联值类型**（*In `map<K, V>`, K is the key type and V is the associated value type*）。

**检查与遍历：**

| 语法 | 含义 |
|------|------|
| `m.find(key)` | 返回记录的迭代器；无则 `m.end()`；**永不插入** |
| `m.size()` / `m.empty()` | 记录数 / 是否为空 |
| `m.begin()` / `m.end()` | 遍历起点 / 末尾标记 |
| `it->first` / `it->second` | **键 / 关联值**（迭代器有效时） |
| `for (const auto& e : m)` | **按键序遍历**，访问 `e.first` / `e.second` |

```cpp
for (const auto& entry : m)
    cout << entry.first << ": " << entry.second << '\n';
// 遍历按键序；找到记录后先判 it != m.end() 再读 it->second
```

**完整示例（更新语义）：**

```cpp
map<string, int> score;
score["A17"] = 84;
score["B04"] = 91;
score["C12"] = 84;
score["B04"] = 93;    // ★ 更新：B04 变 93，不会创建第二条 B04
// 结果: A17→84, B04→93, C12→84
```

---

### 10.4 ⭐⭐ find vs `[]` —— 本课最重要的陷阱

**假设 score 有 A17、B04、C12，但没有 D08：**

```cpp
auto it = score.find("D08");
if (it != score.end()) cout << it->second;
// 结果: 返回 end()。缺失键 D08 依旧不存在。

int x = score["D08"];
// 结果: ★ 把 D08 插入 map（值为 0）！x 变成 0。map 里多了一条记录！
```

| 操作 | 对缺失键的结果 | 副作用 |
|------|--------------|--------|
| `find("D08")` | 返回 `end()` | **无**——缺失键保持缺失 |
| `score["D08"]` | **添加 D08，值为默认 0** | **map.size() +1，数据被污染！** |

> ⚠️ **`operator[]` 会静默插入缺失键**（*`map[key]` may insert a missing key*）。
>
> **两条使用规则：**
> 1. **只读查询 → 用 `find`**（然后判 `!= end()`）；
> 2. **要插入或更新 → 才用 `[]`**。
>
> 💡 **设计原因：** `[]` 的语义是"**给我这个键的值，没有就给我一个默认值**"——对"读取并回写"场景很方便，但对"查询"场景是**有副作用的假查询**。
>
> 📌 **LeetCode 1 用 `index[need]` 判断存在恰好是"无害"的**（缺失时插入 0 不影响结果）——但**通用习惯仍然首选 `find`**，因为不是每次插入都无害。

---

### 10.5 LeetCode 1 · Two Sum

**题目：** 返回两个**不同下标**，其值之和为 target。

**示例：** `nums = [2, 7, 11, 15], target = 9` → `[0, 1]`（2 + 7 = 9）。

**思想：** **map 的键 = 数字，值 = 该数字更早出现的下标。**

```text
index = 空 map
for 每个下标 i in nums:
    need = target - nums[i]
    if need 是 index 的键:   return (index[need], i)   ← ★ 先查！
    index[nums[i]] = i                                    ← 后记！
```

**追踪 `[2, 7, 11, 15], target = 9`：**

| i | nums[i] | need = 9−nums[i] | need 在 map 中？ | 动作 |
|:---:|:---:|:---:|:---:|------|
| 0 | 2 | 7 | 否 | 记录 `2 → 0` |
| 1 | 7 | **2** | **是！`2 → 0`** | **return (0, 1)** ✅ |

**关键边界：`nums = [3, 3], target = 6`**

| i | nums[i] | need | 状态 | 动作 |
|:---:|:---:|:---:|------|------|
| 0 | 3 | 3 | map 空 → 3 不在 | **先查后记**：记 `3 → 0` |
| 1 | 3 | 3 | `3 → 0` 在！ | return **(0, 1)** ✅ |

> ⚠️ **必须"查询在前、记录在后"（Query before recording the current index）！**
> 若先记后查：i=0 时记下 `3→0`，紧接着查 need=3 **命中自己**，返回 `(0, 0)`——**同一个下标用了两次，违反题目要求**。
>
> 📌 **顺带的复杂度飞跃：** 暴力两层循环 O(n²) → **map 一次遍历 O(n log n)**。**"记住之前见过什么"就是 map/set 的本质用途。**

---

### 10.6 Sets and Maps as ADTs

| 问题 | ADT | 结果 |
|------|-----|------|
| B04 签到了吗？ | **Set** | Yes / No |
| B04 多少分？ | **Map** | 关联的分数，或"无记录" |

> 💡 **两者都让程序按"自己选的键"工作，而不只是碰 top/front。**
> *The ADT defines these operations and their meaning. The data structure determines how to implement them.*
> ——**再次呼应本课主题：ADT 定义含义，数据结构决定实现。**

---

## 11. 总结：ADT 与表示

### 11.1 Stack vs Queue 访问规则（必背对照表）

| | Stack | Queue |
|---|---|---|
| **下一项是什么** | 最近加入的（the newest item） | 最早还在等的（the oldest waiting item） |
| **从哪端加** | Top | Back |
| **从哪端删** | Top | Front |
| **典型应用** | 嵌套工作（nested work）、撤销 | 等待工作（waiting work）、**时间窗口** |

> *A stack completes the newest unfinished task first. A queue preserves arrival order.*
>
> 💡 **栈：完成最新未完成的任务；队列：保持到达顺序。**
> **规则不随元素类型改变**——int 还是整个 struct（如撤销记录 `Edit`）都一样。

---

### 11.2 需求 → 操作 → ADT（全课总纲）

| 真实需求 | 程序操作 | 有用的 ADT |
|---------|---------|-----------|
| 撤销最新编辑 | 读/删最新项 | **Stack** |
| 服务等待工作 | 读/删最老项 | **Queue** |
| 检测重复记录 | 成员测试 | **Set** |
| 按名字查分数 | 查关联值 | **Map** |

> 💡 **先决定程序需要什么操作，再选支持这些操作的实现。**
> 这张表就是 Lecture 1 "Requirements → Operations → Data Structures" 的第一次具体落地。

---

### 11.3 一个 ADT，多种实现（实验验证 ADT 概念）

**Stack ADT：`push, top, pop, empty, size`** 的两种实现：

```text
实现 A: 数组 + used 计数          实现 B: 链表节点 + head
[10] [20] [30] ← top              top → [30] → [20] → [10] → nullptr
```

**同一个操作，不同实现的代价（幻灯片的队列反例最震撼）：**

| 设计选择 | 工作量 / 存储后果 |
|---------|-----------------|
| 数组 + 余量的栈 | push = 写一个元素 + `used++`（O(1)） |
| 链表节点的栈 | push = 分配节点 + 改链接（Lecture 6 的 `new Node`） |
| **每次删除都移动元素的队列** | 删 n 项要移动 **n(n−1)/2 个元素（O(n²)！）** |
| **移动索引或循环队列** | 删除只改索引，**不移动任何等待项** |

> 🔑 **本课最重要的概念句（教授原话）：**
> ***A linked list is a representation we can use to implement an ADT. It does not automatically impose stack or queue behavior.***
> **链表只是一种可用来实现 ADT 的表示；它本身不自带栈或队列的语义。**
>
> **展开理解：**
> - 同一条 Lecture 6 的链表，**只从 head 端进出** = 栈；
> - **head 进、tail 出** = 队列；
> - **语义由你选择的操作端定义，不由存储定义。**
>
> ⚠️ **常见错误说法：** "链表实现的是队列" ✗——**链表实现的是"可以选择"，栈还是队列取决于用法**。

---

### 11.4 为什么 ADT 重要（两个收获）

1. **明确契约（clear contract）**：有哪些操作、各自必须做什么（*what operations exist and what they must do*）；
2. **换实现不换调用者**：先用契约推理正确性，再选存储布局并分析代价（*check the contract for correctness, then analyze a representation for cost*）。

> *Correctness depends on the promised behavior. Efficiency also depends on how we implement that behavior.*
> **正确性看契约，效率看实现**——这为 Lecture 9（渐近分析）埋好了问题意识。

**未来容器预告（Future Classes）：**

| STL 容器 | 后续课程将学的表示 | 遍历顺序 |
|---------|------------------|---------|
| `set`, `map` | 通常是**平衡二叉搜索树（BBST, Balanced Binary Search Tree）** | **按键序**（sorted traversal） |
| `unordered_set`, `unordered_map` | **哈希表（Hash table）** | **不保证顺序** |

- **有序容器**：可以按键序访问；
- **无序容器**：不能假设遍历顺序；
- **内部表示决定每个操作的代价**（*its internal representation determines the cost of each operation*）——这正是 Lecture 9 要量化的东西。

---

### 11.5 使用四容器的三条纪律（幻灯片原文）

> 1. **知道你的选择（know your choice）**：为什么选它、读取返回什么、操作**是否修改容器**；
> 2. **读末端之前查 `empty()`**（*Check `empty()` before reading an endpoint*）；
> 3. **记住 `map[key]` 可能插入缺失键**（*Remember that `map[key]` may insert a missing key*）。

---

## 12. 高危考点速查清单

| # | 考点 | 常见错误 |
|:---:|------|---------|
| 1 | ADT vs 数据结构 | ADT = **what**（契约）；data structure = **how**（实现）；**同一 ADT 多种实现，代价不同** |
| 2 | 栈的 `top(int&)` 输出参数 | 只读不动 `used`；空栈时 value 不变；返回 bool 表成败 |
| 3 | 括号匹配 | 数个数 ≠ 嵌套正确（`([)]`）；**循环内先 `empty()` 再 `top()`；最后必查空** |
| 4 | 后缀求值弹出顺序 | **先弹右操作数、再弹左**——`13 5 /` = 2，`5 13 /` = 0 |
| 5 | 整数除法 | `-7 / 3` = **-2**（向零取整），不是 -3 |
| 6 | 中缀左结合 | reduce 条件必须 **`>=`**；改成 `>` 则 `8-3-2` 错算成 7 |
| 7 | 中缀双栈职责 | values 存值、operators 存待处理运算符；`)` 触发 reduce 到 `(` 并丢弃它 |
| 8 | 前缀 combine 顺序 | 先弹右片段再弹左，拼接为 `op left right`；`8-3-2` → `- - 8 3 2` |
| 9 | std::stack/queue 无保护 | `top()/front()/pop()` 前必须 `empty()`；**`pop()` 返回 void** |
| 10 | queue 取元素 | **先 `front()` 复制到变量，再 `pop()`**（丢牌问题） |
| 11 | 朴素队列的浪费 | `head` 单调右移，废弃槽永不复用 → 循环队列 |
| 12 | 循环队列公式 | 插入 `A[(head + count) % Capacity]`；出队 `head = (head + 1) % Capacity`；空满都看 `count` |
| 13 | Recent Requests 边界 | 闭区间：`q.front() < t - 3000` 才弹（**等于下界保留**） |
| 14 | set::count 的语义 | 只返回 0/1（存在性），**不是数重复** |
| 15 | ⭐ map::find vs `[]` | **`[]` 会静默插入缺失键（默认值 0）+ size()**；只读查询必须用 `find` |
| 16 | Two Sum 顺序 | **先查 `need` 再记录当前下标**——否则 `[3,3]` 自己配自己得 (0,0) |
| 17 | set/map 遍历 | **按键序**；不解引用 `end()`；初始化列表中重复键只留一份 |

---

## 13. 自测题与答案

**Q1**：`([)]` 为什么被拒绝？只统计左右括号个数能判断嵌套合法性吗？

**Q2**：后缀 `5 13 /` 与 `13 5 /` 结果为何不同？规则是什么？

**Q3**：`8 - 3 - 2` 转前缀是什么？reduce 条件 `>=` 改成 `>` 会有什么后果？

**Q4**：数组队列 `head=1, tail=5, Capacity=5` 时 push 一个 40 会发生什么？循环队列怎么解决？

**Q5**：`score.find("D08")` 和 `score["D08"]` 对缺失键的行为差异？各自的适用场景？

**Q6**：为什么说"链表不自动带来栈/队列语义"？请举两种用法说明。

**Q7**：丢牌问题中为什么必须 `int x = q.front(); q.pop(); q.push(x);` 三步而不能只写 `q.push(q.front()); q.pop();`？（提示：表达式求值时机）

**Q8**：Recent Requests 里若把条件写成 `q.front() <= t - 3000`，哪个时间戳会被错误清除？

<details>
<summary>点击展开答案</summary>

**A1**：读到 `)` 时栈顶是 `[`——`)` 只能闭合 `(`，栈里**更下层**能匹配的 `(` 帮不上忙（栈只能看到顶）。**只数个数不行**：`([)]` 左右各两个完全平衡，但顺序错误——**嵌套合法性是"顺序问题"，计数只回答"数量问题"**。

**A2**：后缀**先弹出的是右操作数**。`13 5 /`：先弹 5（右）、再弹 13（左）→ `13/5 = 2`；`5 13 /`：先弹 13（右）、再弹 5（左）→ `5/13 = 0`。**操作数顺序由弹出顺序唯一决定**——这就是"先右后左"规则存在的意义。

**A3**：前缀是 `- - 8 3 2`（先算 `8-3`，再用结果减 2）。若 `>=` 改成 `>`：第二个 `-` 到达时优先级**相等不触发 reduce**，新 `-` 压在旧 `-` 之上，结束时变成 `8 - (3 - 2) = 7`——**右结合，违背数学惯例的左结合**。

**A4**：`tail == Capacity` → push 返回 false，**入队被拒绝**——尽管槽 0 空闲。循环队列用 `(head + count) % Capacity` 计算插入槽位、`(head + 1) % Capacity` 前进头指针，**索引绕回 0** 复用废弃槽。

**A5**：`find("D08")` → 返回 `end()`，**无副作用**，缺失键保持缺失；`score["D08"]` → **插入 D08 = 0**，`size()` 加 1，**污染数据**。规则：**只读查询用 `find`；确实要插入/更新才用 `[]`**。

**A6**：链表只是**表示（representation）**：同一份链表，**只在 head 端 push/pop** 就是栈（LIFO）；**head 端 push、tail 端 pop** 就是队列（FIFO）。**语义由 ADT 的操作端定义，不由存储结构定义**——改变用法就改变了 ADT。

**A7**：`q.push(q.front())` 中，表达式求值顺序在某些实现上不保证——更重要的是 `push` 的参数是**值传递的复制**，但**紧随其后的 `pop()` 可能使刚 push 的引用语境失效**；教授强调的规范写法是：**先把 `front()` 复制进局部变量 x（pop 返回 void，信息只在 front 处），再 pop，再 push x**——顺序保证每一步信息都还活着。直接嵌套调用在 `pop()` 返回 void 的接口下**无法表达**"取值-删除-追加"的先后依赖。

**A8**：时间戳**恰好等于 `t - 3000`** 的请求会被错误清除（如 `t=3001` 时时间戳 `1`）。闭区间 `[t-3000, t]` 要求**等于下界的保留**，所以判断必须是 `<` 而非 `<=`——一个字符的差别，窗口少一个人。
</details>

---

## 附录：配套阅读与练习

**配套笔记：**
- `Lecture-03-Standard-Library.md` — std::string/vector 基础，本课容器语法的前置
- `Lecture-04-Functions-References-Iterators.md` — 迭代器循环（set/map 的 `begin/end/find`）
- `Lecture-06-Linked-Lists.md` — 链表表示（§11.3 "一个 ADT 多种实现"的实现 B）
- `Lecture-07-Structs-Classes-Templates.md` — class 封装（ArrayQueue、std::set 的接口设计）

**练习清单（`Leetcode 练习清单.md` Week 5）：**
- **20. Valid Parentheses** — 对应 §3 括号匹配
- **155. Min Stack** — 栈 ADT 的接口扩展
- **739. Daily Temperatures** — 栈的经典应用
- 另推荐：**622. Design Circular Queue**（§8.2 循环队列手写实现）

