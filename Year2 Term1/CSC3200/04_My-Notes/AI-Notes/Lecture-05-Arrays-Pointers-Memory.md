# Lecture 05: Arrays, Pointers and Memory

> **课程：** CSC3200 — Data Structures and Advanced Programming
> **Lecture：** 05
> **主题：** Arrays, Pointers and Memory（定长数组、指针与内存）
> **说明：** 本文为 Lecture 5 完整讲解笔记。三道考研指针谜题已单独整理至 [`Lecture-05-Pointer-Puzzles-详解.md`](./Lecture-05-Pointer-Puzzles-详解.md)，本文不再重复。
> **注：** 中文术语后标注 PPT 上的英文专有名词，便于对应教授授课内容。

---

## 目录

1. [课程主线与心智模型](#1-课程主线与心智模型)
2. [定长数组 Fixed-length Arrays](#2-定长数组-fixed-length-arrays)
3. [指针 Pointers](#3-指针-pointers)
4. [内存与生命周期 Memory and Lifetime](#4-内存与生命周期-memory-and-lifetime)
5. [二维数组与多维存储 Two-dimensional Arrays](#5-二维数组与多维存储-two-dimensional-arrays)
6. [LeetCode 实战题](#6-leetcode-实战题)
7. [通往链表 Toward Linked Structures](#7-通往链表-toward-linked-structures)
8. [Summary 总结](#8-summary-总结)
9. [高危考点速查清单](#9-高危考点速查清单)

---

## 1. 课程主线与心智模型

> **We have already used `vector`, references and iterators. This chapter looks at the storage mechanisms beneath them.**

前四节课都在用高层抽象：`vector` 自动管理存储、`int&` 引用是别名、`iterator` 迭代器描述位置。本节课**掀开盖子**看底层机制：

```cpp
int a[4] = {10, 20, 30, 40};
int* p = a;
```

**主线：**
- **定长数组（Fixed-length Array）** 把固定数量的元素存放在一起
- **指针（Pointer）** 记录存储中的一个位置
- 一个位置是否有效，还取决于对象的**生命周期（Lifetime）**

理解这三者，你才能真正明白：
1. 为什么 vector 的迭代器会失效（Lecture 4 遗留问题）
2. 为什么链表（Lecture 6）需要 `Node*`
3. 为什么 C++ 的内存安全如此重要

---

## 2. 定长数组 Fixed-length Arrays

### 2.1 数组基础 Array Basics

```cpp
int scores[4] = {80, 92, 75, 88};
cout << scores[0] << '\n';   // 80
scores[2] = 90;              // 替换第三个值
```

| 表达式 | 含义 |
|--------|------|
| `int scores[4]` | 四个**连续（consecutive）**的 int 元素 |
| `scores[0]` | 第一个元素，初始值 80 |
| `scores[2] = 90` | 替换第三个值；**长度保持为 4** |

> 📌 **有效索引（Valid Indices）**：0, 1, 2, 3。数组长度固定，**不能增长**——这是它和 vector 的本质区别。

---

### 2.2 数组初始化 Array Initialization

```cpp
int a[4] = {2, 5};    // 2, 5, 0, 0   —— 剩余位置补零
int b[4] = {};        // 0, 0, 0, 0   —— 全部补零
int c[]  = {2, 5, 8}; // 2, 5, 8      —— 编译器推断长度为 3
int d[4];             // ⚠️ 局部数组元素没有可用的初始值！
```

**三种初始化方式对照：**

| 写法 | 效果 | 用途 |
|------|------|------|
| `int a[N] = {v0, v1, ...};` | 部分元素给值，其余补零 | 想初始化部分元素 |
| `int a[N] = {};` | 全部补零 | 想快速清零 |
| `int a[N];` | **未初始化**（局部数组） | 不推荐——容易读到垃圾值 |

> ⚠️ **考试重点**：普通局部数组（ordinary local array）未初始化时**不要假设里面是零**！
> 全局（global）和静态（static）数组的初始化规则不同（它们会**零初始化 zero-initialized**）。

---

### 2.3 编译时大小 vs 运行时大小 Compile-time Size vs Runtime Size

```cpp
// 编译时已知 Known when compiling
const int N = 100;
int a[N] = {};     // ✅ 标准 C++

// 运行时读取 Read during execution
int n;
cin >> n;
vector<int> a(n);   // ✅ 正确做法
int b[n];           // ❌ 非标准 C++（n 是运行时输入）
```

| 场景 | 语言规则 | 推荐做法 |
|------|---------|---------|
| 数组长度编译期常量 | `int a[N]` 合法 | 直接用数组 |
| 数组长度运行期输入 | `int a[n]` **不合法** | 用 `vector<int> a(n)` 或动态分配（`new int[n]`） |

> 📌 **可移植性（Portability）**：某些编译器（如 GCC）接受 `int b[n]` 作为**扩展（Extension）**，但**标准 C++** 用 vector 或显式动态分配来处理运行时长度。考试遇到"以下哪个是标准 C++"的判断题时，`int b[n]` 是**错误选项**。

---

### 2.4 数组越界 Array Bounds

假设数组有 3 个元素，访问 `a[3]` 或 `a[-1]`：

| 语言 | `a[3]`（越过一个） | `a[-1]`（负索引） |
|------|-------------------|-------------------|
| Python list | `IndexError` | 最后一个元素（合法！） |
| Java array | Exception | Exception |
| **C++ 原生数组** | **未定义行为（Undefined Behavior, UB）** | **未定义行为** |

> ⚠️ **关键警告（Critical Warning）**：C++ **不保证抛出异常，也不保证立即崩溃**。一个"看起来能运行"的程序可能仍然是非法的（invalid）。
>
> 未定义行为可能：
> - 返回任意值（看起来像"能用"）
> - 改坏相邻变量
> - 程序崩溃
> - 甚至在某些情况下被编译器优化掉，导致代码"消失"
>
> 这是 C++ 最危险的特性之一。**写代码永远自己检查边界**。

---

### 2.5 数组长度与 sizeof Array Length and sizeof

```cpp
int a[] = {3, 6, 9, 12};
cout << sizeof(a) << '\n';                 // 16 bytes（假设 int 为 4 字节）
cout << sizeof(a) / sizeof(a[0]) << '\n';  // 4 个元素
```

| 量 | 值（sizeof(int) = 4 时） | 含义 |
|----|------------------------|------|
| `sizeof(a)` | 16 字节 | 整个数组占用的空间 |
| `sizeof(a[0])` | 4 字节 | 一个元素占用的空间 |
| `sizeof(a) / sizeof(a[0])` | **4** | 元素个数 |

> ⚠️ **重要**：这个公式要求 `a` 是**真正的数组**，不能是函数接收到的指针（函数参数里数组会退化为指针，见 §3.10）。
>
> **记忆口诀**：`sizeof(数组名) / sizeof(数组名[0])` = 元素个数，但**只在数组还是数组时有效**。

---

### 2.6 连续存储 Contiguous Storage

```cpp
int a[4] = {10, 20, 30, 40};
```

假设 int 占 4 字节（示例地址）：

| 元素 | a[0] | a[1] | a[2] | a[3] |
|------|------|------|------|------|
| 地址 | 1000 | 1004 | 1008 | 1012 |
| 值 | 10 | 20 | 30 | 40 |

**核心公式（关键推导）：**

$$\text{Address of element } i = \text{start address} + i \times \text{sizeof(int)}$$

代入验证：`a[2]` 的地址 = 1000 + 2 × 4 = 1008 ✓

> 💡 **这就是 vector "连续内存"（Contiguous Memory）的底层真相。**
>
> 数组元素在内存中一个挨一个，这正是**随机访问 O(1)** 的原因——用乘法直接算出地址，不需要逐个查找。
>
> 对比 Lecture 6 的链表：链表节点可以散落在内存各处，靠**显式指针**链接，所以访问第 i 个节点需要 O(i) 时间。

---

### 2.7 复制数组 vs 复制 vector Copying Arrays vs Copying Vectors

```cpp
// 原生数组：不能直接赋值
int a[3] = {4, 5, 6};
int b[3];
// b = a;              // ❌ 错误！数组不能整体赋值
for (int i = 0; i < 3; ++i) {
    b[i] = a[i];      // 循环逐个复制元素
}

// vector：自带独立拷贝
vector<int> a = {4, 5, 6};
vector<int> b = a;    // ✅ b 是独立副本
b[0] = 99;            // a 不受影响
```

| 操作 | 原生数组 | vector |
|------|---------|--------|
| 整体赋值 | ❌ 必须循环 | ✅ 自带拷贝 |
| 函数传参 | 退化为指针（共享） | 按值复制（副本） |

> 💡 这解释了为什么课程推荐用 vector：原生数组连最基本的"复制"都要手写循环。**vector 的默认拷贝是值语义（Value Semantics）**——Lecture 1 的核心概念。

---

### 2.8 容量与已用长度 Capacity and Used Length

```cpp
const int CAP = 6;
int a[CAP] = {4, 8, 12};
int used = 3;

if (used < CAP) {
    a[used] = 16;   // 在下一个空位写入
    ++used;
}
```

| 量 | 值 | 含义 |
|----|-----|------|
| `CAP` | 6 | **分配的（Allocated）** 元素位置数 |
| `used` | 3 | 当前实际存放数据的个数 |

> 💡 **重要思想**：`used` 会变，但数组的**分配长度（Allocated Length）**不会变。
>
> 这其实就是**你自己手动模拟 vector 的 size / capacity 机制**！Lecture 6 的链表和动态数组都会用到这个模式——**这就是数据结构的底层思维方式**。
>
> 对应关系：
> - `CAP` ↔ `v.capacity()`
> - `used` ↔ `v.size()`

---

### 2.9 本节自测

**Q1**：`int a[4];` 在 main 函数里声明后，`a[0]` 是多少？
**Q2**：`sizeof` 公式在函数参数 `void f(int a[])` 里还有效吗？
**Q3**：`int a[] = {2, 5};` 的 `sizeof(a) / sizeof(a[0])` 是多少？

<details>
<summary>答案</summary>

**A1**：**未定义**。局部数组未初始化元素的值是不确定的（可能是 0，可能是垃圾值）。

**A2**：**无效**。函数参数里的 `a[]` 退化为 `int*`，`sizeof(a)` = 指针大小（4 或 8 字节，取决于平台），不再是数组大小。见 §3.10。

**A3**：2。`int a[] = {2, 5}` 的长度由初始化列表推断为 2。
</details>

---

## 3. 指针 Pointers

### 3.1 地址与对象 Addresses and Objects

```cpp
int x = 42;
cout << x << '\n';   // 42（存储的整数值）
cout << &x << '\n';  // 这个 int 对象的地址（每次运行可能不同）
```

| 表达式 | 描述 | 类比 |
|--------|------|------|
| `x` | 存储的整数值：42 | 房子里住的人 |
| `&x` | 这个整数对象的**地址（Address）** | 房子的门牌号 |

> 💡 **地址告诉我们对象"住在哪里"（where an object lives）。**
>
> 这里的 `&` 是**取地址运算符（Address-of Operator）**，和 Lecture 4 里声明引用 `int& r` 的 `&` 是**不同的语法位置**（声明 vs 运算符），别混淆。

---

### 3.2 声明与解引用 Declaring and Dereferencing Pointers

```cpp
int x = 42;
int* p = &x;      // p 保存 x 的地址
cout << *p;       // 42（读取 p 指向的对象）
*p = 60;          // 通过 p 写入 → x 变成 60
cout << x;        // 60
```

| 语法 | 名称 | 作用 |
|------|------|------|
| `int* p` | 声明（Declaration） | 声明一个**指向 int 的指针**（pointer to int） |
| `&x` | 取地址（Address-of） | 取 x 的地址 |
| `*p` | **解引用（Dereference）** | 访问 p 指向的对象 |

> 💡 **通过 p 写入就改变了 x。** 这正是 Lecture 4 "引用参数能修改调用者变量"的底层机制——引用本质上就是**编译器强制解引用的指针**。

---

### 3.3 改变指针 vs 改变值 Changing the Pointer vs the Value

> ## ⭐ 重点掌握：加深讲解
>
> **本节是 Lecture 5 最关键的概念之一。** 指针赋值和解引用赋值是两个完全不同的操作，混淆它们会导致各种难以追踪的 bug。

```cpp
int x = 10, y = 20;
int* p = &x;
int* q = p;    // q 也指向 x
*p = 11;       // 通过 p 写 → x 变 11
p = &y;        // p 改为指向 y（q 不动！）
*p = 25;       // 通过 p 写 → y 变 25
```

**心智模型：每个变量都是内存中的一个盒子（box），指针盒子里装的是别人的门牌号。**

关键是：**`p` 和 `q` 是两个独立的盒子**。它们可以装着相同的地址，但改变一个盒子里的内容，绝不会影响另一个盒子。

类比：`p` 和 `q` 就像两个人各自拿一张纸写下同一个门牌号。一个人擦掉自己纸上的地址换个新的，另一个人纸上的地址**不会变**。

#### 逐步执行追踪（带内存图）

**第 0 步：`int x = 10, y = 20;`**

```
x 的盒子          y 的盒子
┌─────────┐      ┌─────────┐
│   10    │      │   20    │
└─────────┘      └─────────┘
 地址 1000        地址 2000     （地址是示例）
```

**第 1 步：`int* p = &x;`**

```
x                y                p
┌─────────┐      ┌─────────┐      ┌─────────┐
│   10    │      │   20    │      │  1000   │──→ 指向 x
└─────────┘      └─────────┘      └─────────┘
 1000             2000
```

**第 2 步：`int* q = p;`**

把 `p` 盒子里的**内容**（地址 1000）**复制**到 `q` 盒子里。

```
x                y                p                q
┌─────────┐      ┌─────────┐      ┌─────────┐     ┌─────────┐
│   10    │      │   20    │      │  1000   │     │  1000   │
└─────────┘      └─────────┘      └────┬────┘     └────┬────┘
 1000             2000                  └──→ x ←──────┘
```

**第 3 步：`*p = 11;`**

`*p` = "p 盒子里那个地址（1000）所住的对象"。`*p = 11` = 找到地址 1000 的盒子，把 11 写进去。

```
x                y                p                q
┌─────────┐      ┌─────────┐      ┌─────────┐     ┌─────────┐
│  ▶11◀   │      │   20    │      │  1000   │     │  1000   │
└─────────┘      └─────────┘      └─────────┘     └─────────┘
 1000             2000
```

> ⚠️ **注意**：`p` 和 `q` 的盒子**本身完全没变**（还是 1000），变的是它们**指向的** x。因为 `q` 也指向 x，所以此刻 `*q` 也会读到 11。

**第 4 步：`p = &y;` —— 最容易错的一步！**

这一步**只改 p 自己的盒子**：把里面的地址从 1000 擦掉，写上 y 的地址 2000。

```
x                y                p                q
┌─────────┐      ┌─────────┐      ┌─────────┐     ┌─────────┐
│   11    │      │   20    │      │ ▶2000◀  │     │  1000   │
└─────────┘      └─────────┘      └────┬────┘     └────┬────┘
 1000             2000                  │               │
                                        └──→ y          └──→ x（q 不动！）
```

> 🔑 **这就是整个谜题的核心**：
> - `p = &y` 只碰了 p 的纸条
> - `q` 的纸条上还是 1000
> - x 和 y 的值在这一步**都没动**

**第 5 步：`*p = 25;`**

现在 p 装的是 2000，所以 `*p = 25` 写的是 **y 的盒子**：

```
x                y                p                q
┌─────────┐      ┌─────────┐      ┌─────────┐     ┌─────────┐
│   11    │      │  ▶25◀   │      │  2000   │     │  1000   │
└─────────┘      └─────────┘      └─────────┘     └─────────┘
```

**状态追踪表：**

| 步骤 | 语句之后 | p 指向 | q 指向 | x | y |
|:---:|---------|--------|--------|---|---|
| 0 | `q = p;` | x | x | 10 | 20 |
| 3 | `*p = 11;` | x | x | **11** | 20 |
| 4 | `p = &y;` | **y** | **x（不变！）** | 11 | 20 |
| 5 | `*p = 25;` | y | x | 11 | **25** |

#### 核心区分：两种完全不同的赋值

| 语句形式 | 操作的是什么 | 形象说法 |
|---------|-------------|---------|
| `p = &y;` | **指针盒子本身**（装哪个地址） | 换掉自己纸条上的门牌号 |
| `*p = 25;` | **指针指向的对象** | 按纸条上的门牌号找到房子，改房子里的东西 |

**一句话记忆：**
- **没有 `*`** → 动的是**指针**本身
- **有 `*`** → 动的是**指向的东西**

#### 与 Lecture 4 引用的对照

```cpp
// 引用版本（Lecture 4）
int& r = x;
r = 11;      // 修改 x —— 相当于 *p = 11

// 但引用没有 `r = &y` 这种操作！引用永远不能换绑（rebind）。
// 指针可以：p = &y 换目标。这就是指针比引用多出来的能力（和危险）。
```

#### 自测题

**Q1**：全部执行完后，`*q` 的值是多少？
**Q2**：如果最后再加一句 `*q = 99;`，x 和 y 各是多少？
**Q3**：把第 4 步换成 `*p = *q;`，效果有什么不同？

<details>
<summary>答案</summary>

**A1**：`*q` = 11。q 一直指向 x，x 在第 3 步被改成 11 后再没变过。

**A2**：x = 99，y = 25。`*q = 99` 通过 q 写入它指向的 x。

**A3**：`*p = *q` 是"读 q 指向的值（11），写入 p 指向的对象（x）"——结果 x 还是 11（自我赋值），**p 仍然指向 x**，不会改指向 y。这和 `p = &y` 完全不同的效果。
</details>

---

### 3.4 nullptr 与有效访问 nullptr and Valid Access

```cpp
int* p = nullptr;   // p 不指向任何对象

if (p != nullptr) {
    cout << *p << '\n';
}
```

**三条规则：**
1. `nullptr`（**空指针**）表示指针**不指向任何对象**
2. **使用指针前先给它一个已知的值**
3. **非空指针仍然可能无效**——它可能指向数组之外，或指向生命周期已结束的对象（悬垂指针 Dangling Pointer，见 §4）

> 📌 **历史小知识**：C 风格是 `NULL`（宏定义为 0），C++ 推荐 `nullptr`（类型安全，可以和整数区分）。课程一律用 `nullptr`。

---

### 3.5 指针 vs 引用 Pointer vs Reference

| | 引用 Reference | 指针 Pointer |
|---|---|---|
| 声明 | `int& r = x;` | `int* p = &x;` |
| 访问对象 | `r`（直接用） | `*p`（要解引用） |
| 改指另一个对象 | **不能重新绑定（Rebind）** | `p = &y;` ✅ |
| 表示"无对象" | 没有空引用 | `p = nullptr;` ✅ |
| 是否需要初始化 | **必须**（声明时绑定） | 可以后赋值 |

> 💡 **总结**：引用给对象起**另一个名字（Alternative Name）**；指针是一个**存储地址值的对象（An Object That Stores an Address）**。
>
> 两者在使用时都要求目标**仍然存活（Still Alive）**。

---

### 3.6 指针参数 Pointer Parameters

```cpp
// 引用传参 Pass by reference
void setZero(int& x) { x = 0; }
setZero(value);          // 调用处看不出会修改

// 指针传参 Pass a pointer
void setZero(int* p) {
    if (p != nullptr) { *p = 0; }
}
setZero(&value);         // 调用处显式取地址
```

| 参数形式 | 调用处写法 | 能否表达"无对象" | 自文档性 |
|---------|----------|---------------|---------|
| `int&` | `setZero(value)` | ❌ 必须有对象 | 弱（看不出会修改） |
| `int*` | `setZero(&value)` | ✅ 可传 `nullptr` | 强（`&value` 提醒读者） |

> 💡 指针参数可以表达**"可选目标"（Optional Target）**——传 nullptr 表示"没有对象"，但函数必须定义如何处理 nullptr。
>
> 工程经验：**"必须有"用引用，"可选"用指针。**

---

### 3.7 指针参数仍然是副本！Parameters Are Still Copies

> ## ⭐ 重点掌握：加深讲解
>
> 这是和 §3.3 同一类的常见错误。**指针本身也是按值传递的（Passed by Value）。**

```cpp
void reset(int* p) {
    p = nullptr;    // 只改变了局部副本 p
}

int x = 7;
int* q = &x;
reset(q);
cout << *q << '\n';   // 输出 7！q 仍然指向 x
```

**逐步追踪：**

```
调用前：
x = 7, q → x

调用 reset(q)：
  形参 p 复制 q 的地址值（指向 x）
  p = nullptr  ← 只改了形参 p
  函数返回，形参 p 销毁

调用后：
x = 7, q → x（完全没变）
```

| 操作 | 效果 |
|------|------|
| `*p = ...` | 改变**被指向的对象** |
| `p = ...` | 只改变**局部指针**的选择，调用者的 q 不变 |

> ⚠️ 这和 Lecture 4 值传递的逻辑完全一致：**指针本身也是"值"（the pointer itself is a value）**。
>
> 想在函数里改变调用者的指针？需要 `int*&` 或 `int**`（指针的指针 Pointer to Pointer）。

---

### 3.8 const 与指针 const with Pointers

```cpp
int x = 10, y = 20;

const int* p = &x;        // 指向 const int 的指针（Pointer to const int）
int* const q = &x;        // const 指针，指向 int（const Pointer to int）
const int* const r = &x;  // 两者皆 const
```

| 声明 | 改变指针目标？ | 通过指针写入？ | 一句话理解 |
|------|:---:|:---:|------|
| `const int* p` | ✅ `p = &y` | ❌ `*p = 30` | "**指向 const 的指针**"——目标是只读 |
| `int* const q` | ❌ `q = &y` | ✅ `*q = 30` | "**const 指针**"——指针本身锁死 |
| `const int* const r` | ❌ | ❌ | 全锁 |

**记忆技巧（Reading Right-to-Left）：** 从**右往左**读。
- `const int* p` → "p 是指针，指向 const int"——**指向的东西**不可写
- `int* const q` → "q 是 const 指针，指向 int"——**指针本身**不可改

> 📌 **`const int*` 保护的是"通过这个指针的访问（Access Through This Pointer）"**，并不会让原来的 x 变成不可变（x 自己通过其他名字还是可以改）。
>
> 类比：一把只能看的门钥匙（`const int*`）——你不能改屋里，但屋里主人（`x`）自己可以改。

---

### 3.9 数组转换为指针 Arrays Convert to Pointers

```cpp
int a[4] = {10, 20, 30, 40};
int* p = a;        // a 转换为指向首元素的指针：&a[0]

p[2] = 99;
cout << a[2];      // 输出 99！赋值到达了原数组
```

**术语：数组到指针的退化（Array-to-Pointer Decay）**

> ⚠️ **关键认知**：
> - **指针存储的是"一个位置"，不包含数组长度信息**
> - 数组本身仍然有四个元素
> - 这就是数组"退化（Decay）"为指针——退化后指针只记得"起点"，忘掉"多大"

**对比记忆：**

| 变量 | 类型 | 知道自己多大吗 |
|------|------|:---:|
| 数组 `int a[4]` | `int[4]` | ✅ |
| 指针 `int* p` | `int*` | ❌ |

---

### 3.10 数组作为函数参数 Arrays as Function Parameters

```cpp
int sum(const int a[], int n) { ... }
int sum(const int* a, int n);    // 与上面完全等价！
```

**四个要点（考试必背）：**

1. **两种写法描述相同的参数类型（Same Parameter Type）**——都是指针，编译器看到的签名一样
2. 函数收到**一个指针 + 一个独立的长度**（**长度必须另外传！**）
3. 函数内部 `sizeof(a)` 测的是**指针**的大小（不是数组！§2.5 的公式在这里失效）
4. 参数里写 `a[100]` 也**不会**强制长度为 100——`[]` 里的数字被编译器忽略

> 💡 **这就是为什么 C 风格 API 总是"指针 + 长度"成对出现**：
> `void f(const int* a, size_t n)` 或 `void f(const char* s)`（后者靠 `'\0'` 找边界）。
>
> 对比 vector 的 API：`v.size()` 已经在容器里——这是抽象带来的优势。

---

### 3.11 指针算术 Pointer Arithmetic

```cpp
int a[4] = {10, 20, 30, 40};
int* p = a;
p += 2;
```

| 表达式 | 含义 | 结果 |
|--------|------|------|
| `p` | a[2] 的地址 | 示例地址 1008 |
| `*p` | a[2] 的值 | 30 |
| `p - a` | 距离（以**元素**为单位） | 2 |
| `p + 1` | 下一个元素的地址 | 1012 |

> ⚠️ **加 1 移动一个元素，不是一个字节！** 步长由**指向的类型（Pointed-to Type）**决定。
>
> | `p` 的类型 | `p + 1` 前进 |
> |-----------|-------------|
> | `int*`（sizeof = 4） | 4 字节 |
> | `double*`（sizeof = 8） | 8 字节 |
> | `char*`（sizeof = 1） | 1 字节 |
> | `int (*)[3]`（指向 int[3]） | 12 字节（见 §5） |

> ⚠️ 只能在**同一个数组内**移动（包括 one-past 位置），移出去就是**未定义行为（Undefined Behavior）**。

---

### 3.12 One-past 位置 One-Past-the-End

```cpp
int a[4] = {10, 20, 30, 40};
int* first = a;
int* last = a + 4;
```

| 位置 | 能形成这个指针吗？ | 能读取那里的元素吗？ |
|------|:---:|:---:|
| `a` 到 `a + 3` | ✅ | ✅ |
| `a + 4`（one-past） | ✅ | ❌ |
| `a + 5` | ❌（对这个数组而言） | ❌ |

> 💡 **半开区间（Half-open Range）`[first, last)`** 包含四个元素——这和 Lecture 4 迭代器的 `end()` 约定**完全一致**。
>
> **为什么这样设计？** 空数组时 `first == last` 自然成立；`last - first` 就是元素个数。简洁而严谨。
>
> 迭代器的概念就是从指针抽象出来的——所以 `v.end()` 也永远不能解引用。

---

### 3.13 三种循环对照 Three Loop Forms

```cpp
// 索引 Index
for (int i = 0; i < n; ++i) { cout << a[i] << ' '; }

// 指针 Pointer
for (int* p = a; p != a + n; ++p) { cout << *p << ' '; }

// 迭代器 Iterator
for (auto it = v.begin(); it != v.end(); ++it) { cout << *it << ' '; }
```

| 形式 | 起点 | 终点条件 | 访问元素 |
|------|------|---------|---------|
| 索引 | `i = 0` | `i != n` | `a[i]` |
| 指针 | `p = a` | `p != a + n` | `*p` |
| 迭代器 | `it = v.begin()` | `it != v.end()` | `*it` |

> 📌 **关键等式：`a[i]` ≡ `*(a + i)`** —— 下标运算本质上就是**指针算术 + 解引用**（Pointer Arithmetic + Dereference）。
>
> 三种循环都**不解引用 endpoint**。形式统一，机制也统一。

---

### 3.14 原生数组用标准算法 Raw Arrays and Standard Algorithms

```cpp
int a[] = {7, 2, 9, 2};
int n = 4;

sort(a, a + n);                     // 排序后：[2, 2, 7, 9]
int* p = find(a, a + n, 9);
if (p != a + n) {
    cout << p - a << '\n';          // 输出 3（下标 = 指针差）
}
```

> 💡 **指针可以充当数组上的迭代器（Pointers Act as Iterators on Arrays）。**
>
> 这就是为什么 Lecture 4 的算法（`sort`、`find`、`count`、`reverse`、`accumulate`）对数组和 vector 都管用——它们都接受迭代器范围 `[first, last)`。
>
> 一致性设计：**算法（Algorithms）+ 迭代器范围（Iterator Range）+ 容器（Container）**三者解耦。

---

### 3.15 `*p++`、`(*p)++`、`*++p` Dereference and Increment

每行独立从 `int a[] = {10, 20, 30}; int* p = a;` 开始：

| 表达式 | 分组 | 产生的值 | 效果 |
|--------|------|---------|------|
| `*p++` | `*(p++)` | 10 | **p 移动到 a[1]**（先取值，后移指针） |
| `(*p)++` | 括号强制 | 10 | **a[0] 变成 11**，p 不动 |
| `*++p` | `*(++p)` | 20 | **p 先移到 a[1]**，再读值 |

**解析逻辑**：`++`（前缀）和 `*` 优先级相同，结合方向**从右到左**，所以 `*p++` = `*(p++)`。
（后缀 `++` 优先级更高，`p++` 先作为整体。）

> 📌 **意图不清晰时，拆成两条语句写。** 考试爱考，工程中少这么写。
>
> 工程中 `*p++` 是常见惯用法（如字符串处理循环），但读代码时**永远先想清楚优先级**。

---

### 3.16 指向结构体的指针 Pointers to Structs

```cpp
struct Point { int x; int y; };
Point pt = {3, 4};
Point* p = &pt;
p->x = 8;       // p->x 就是 (*p).x
// 现在 pt 是 {8, 4}
```

| 语法 | 等价 | 用途 |
|------|------|------|
| `p->x` | `(*p).x` | 通过指针访问成员 |
| `pt.x` | — | 直接访问对象成员 |

> 💡 **指针和 Point 是两个独立的对象（Two Separate Objects）。** `->` 语法将在**链式结构（Linked Structure）**中大量使用——Lecture 6 的链表就用它连接节点。
>
> 结构体指针 = 指向 struct 对象的指针。指针算术同样适用（`p + 1` 前进一个 `Point`）。

---

### 3.17 字符数组与字符指针 Character Arrays and Character Pointers

```cpp
// 可编辑的数组 Editable Array
char word[] = "cat";
word[0] = 'b';   // ✅ 数组包含 4 个字符（含 '\0'）
cout << word;    // "bat"

// 字符串字面量 String Literal
const char* word = "cat";
// word[0] = 'b';   // ❌ 错误！
cout << word;       // cout 把字符指针当 C 字符串，读到 '\0' 为止
```

| 特性 | `char word[]` | `const char* word` |
|------|--------------|-------------------|
| 谁拥有存储？ | **word 自己** | 字符串字面量（静态存储） |
| 可修改内容？ | ✅ | ❌（是 const） |
| 修改指针指向？ | ❌（数组名不可重指） | ✅（`word = "dog"`） |

> ⚠️ **不要修改字符串字面量（Never Modify a String Literal）**——它们存储在只读区域，写入是**未定义行为**。
>
> 也不要打印**没有 `'\0'` 结尾的缓冲区**（`printf` 会一直读到找到 `'\0'` 或崩溃）。

---

### 3.18 本节自测

**Q1**：`int* p = &x; p = nullptr; *p = 5;` 会发生什么？
**Q2**：`const int* p` 和 `int* const q` 有什么区别？
**Q3**：数组作为函数参数后，`sizeof` 公式还有效吗？
**Q4**：`int* p = a + 5;`（数组有 4 个元素）合法吗？

<details>
<summary>答案</summary>

**A1**：`*p = 5` 是**未定义行为**——p 是空指针，解引用空指针非法（通常段错误）。

**A2**：`const int* p` 是"指向 const int"——**目标不可写，指针可改指向**；`int* const q` 是"const 指针指向 int"——**指针锁死，目标可写**。

**A3**：**无效**。数组退化为指针，`sizeof` 测的是指针大小。必须显式传长度。

**A4**：**不合法**（对 4 元素数组，`a + 5` 超出 one-past 位置 `a + 4`），是**未定义行为**。**形成**指向 `a + 4`（one-past）的指针合法，但 `a + 5` 就 UB 了。
</details>

---

## 4. 内存与生命周期 Memory and Lifetime

### 4.1 存储期 Storage Duration

| 对象 | 存储持续多久 | 典型实现 | 术语 |
|------|-------------|---------|------|
| 普通局部变量 | 直到它的**块（Block）**退出 | **栈（Stack）** | 自动存储期 Automatic Storage Duration |
| 全局或静态变量 | 程序的整个生命周期 | **静态存储（Static Storage）** | 静态存储期 Static Storage Duration |
| 用 `new` 创建的对象 | 直到配对的 `delete` | **堆（Heap）** | 动态存储期 Dynamic Storage Duration |

> 📌 **定长数组可以有任意一种存储期**——"定长"不等于"静态存储"。
>
> **栈和堆是常见的实现方式**；**语言规则告诉我们每个对象何时有效（Language rules tell us when each object is valid）**——这才是学习的重点，不要死记实现细节。

---

### 4.2 自动生命周期 Automatic Lifetime

```cpp
int* p = nullptr;
{
    int x = 8;
    p = &x;
    cout << *p << '\n';   // ✅ 块内：x 存在，访问有效
}
// cout << *p;            // ❌ x 离开作用域后无效！
```

**术语：悬垂指针（Dangling Pointer）** —— 指向已销毁对象的指针。

> ⚠️ **核心规则**：块结束后，p 还在，但 x 已经不存在了。
>
> **保存一个地址并不会让它的对象继续存活（Saving an address does not keep its object alive）。**
>
> 这与 Lecture 4 "不要返回局部引用"是同一原则——地址/引用/指针都要求目标存活。

---

### 4.3 局部 static 变量 Local Static Variables

```cpp
void countCalls() {
    static int calls = 0;   // 只初始化一次
    ++calls;
    cout << calls << '\n';
}
countCalls();  // 1
countCalls();  // 2（值在调用之间保留！）
```

> 💡 **作用域（Scope）** vs **生命周期（Lifetime）** 是两个独立概念：
>
> | 概念 | 回答的问题 | `calls` 的情况 |
> |------|----------|---------------|
> | 作用域 | 名字在哪里可见 | 只在 `countCalls` 函数内 |
> | 生命周期 | 对象本身活多久 | **整个程序**（static 存储期） |
>
> `calls` 名字只在函数内可见，但对象一直活着——这就是局部 static 的精髓。

---

### 4.4 new 和 delete Dynamic Allocation and Deallocation

```cpp
int* p = new int(42);   // 创建一个 int 并返回它的地址（分配）
cout << *p << '\n';     // 42
*p = 50;
delete p;               // 销毁那个 int 并释放存储（归还）
p = nullptr;            // 改变指针的值（delete 不会清空指针变量本身！）
```

| 术语 | 英文 | 含义 |
|------|------|------|
| 动态分配 | Dynamic Allocation | `new` 在堆上创建对象 |
| 释放 / 归还 | Deallocate / Free | `delete` 销毁对象并回收存储 |
| 悬垂指针 | Dangling Pointer | `delete` 后未清空的指针（仍指向已销毁对象） |

> ⚠️ **`delete p` 只销毁对象，不会清空 p 这个指针变量**——p 里仍然存着那个地址，只是地址处的对象已经不存在了。**手动 `p = nullptr` 是好习惯**。

---

### 4.5 动态数组 Dynamic Arrays

```cpp
int n;
cin >> n;
int* a = new int[n]{};          // 运行时决定长度
for (int i = 0; i < n; ++i) {
    a[i] = i * 10;
}
delete[] a;                     // 数组要用 delete[]
a = nullptr;
```

> 📌 这就是 §2.3 中 `int b[n]` 非法问题的**标准答案（The Standard Solution）**。
>
> **两种动态数组初始化：**
> - `new int[n]{}` → 全部**初始化为零**
> - `new int[n]` → 元素**未初始化（Uninitialized）**——和局部数组一样，可能是垃圾值

---

### 4.6 分配与释放必须配对 Matching Allocation and Release

| 创建方式 | 释放方式 | 备注 |
|---------|---------|------|
| `new int(5)` | `delete p;` | 单个对象 |
| `new int[n]` | `delete[] p;` | 数组——**必须用 `delete[]`** |
| 块内的 `int a[10];` | **自动清理**（块退出时） | 无需手动 |
| `vector<int> a(n);` | **容器自己管理**（RAII，见 §4.10） | 无需手动 |

> ⚠️ **两条铁律：**
> 1. **哪怕 `new int[1]` 也要用 `delete[]`**——`new[]` 和 `delete[]` 必须配对，`new` 和 `delete` 必须配对
> 2. 把**原始分配指针（Original Allocation Pointer）**传给 delete——永远不要 delete 数组中间的指针（如 `delete (a + 2);` 是**未定义行为**）

---

### 4.7 内存泄漏 Memory Leak

```cpp
void example() {
    int* p = new int(7);
    // 没有 delete
}
// example 返回后：
//   局部指针 p → 生命周期结束（栈帧销毁）
//   动态分配的 int → 仍然被分配（堆上），但没有任何指针能释放它了
```

> ⚠️ **局部指针消失不会自动 delete 它的目标（A Local Pointer's Disappearance Does NOT Automatically Delete Its Target）。**
>
> 这块内存就**永远泄漏**了——直到程序结束才被操作系统回收。
>
> **内存泄漏（Memory Leak）**的代价：程序越跑越吃内存，最终可能耗尽系统资源。

---

### 4.8 delete 后的别名 Aliases After delete

```cpp
int* p = new int(7);
int* q = p;        // q 是同一分配的别名（Alias）

delete p;
p = nullptr;       // ⚠️ 这不会改变 q！

// cout << *q;     // ❌ Use After Free（释放后使用）
// delete q;       // ❌ 重复释放同一分配（Double Delete）
```

> ⚠️ **三条铁律：**
> 1. 把 p 设为 nullptr **不会改变 q**
> 2. q 不再提供对 int 的**有效访问（Valid Access）**——它现在是**悬垂指针（Dangling Pointer）**
> 3. **拥有者（Owner）**负责安排 delete；**借用的指针（Borrowed Pointer）**绝不能再次 delete
>
> | 错误 | 术语 | 后果 |
> |------|------|------|
> | `delete p;` 后用 `*q` | Use After Free（释放后使用） | 未定义行为 |
> | `delete p; delete q;` | Double Delete（重复释放） | 未定义行为，常崩溃 |
>
> 这两类错误是 C/C++ 安全漏洞的重灾区（Use After Free 是浏览器/系统漏洞的常见成因）。

---

### 4.9 返回地址 Returning Addresses

```cpp
// ❌ 灾难：返回局部对象的地址
int* makeValue() {
    int x = 7;
    return &x;      // 函数返回时目标就死了！悬垂指针
}

// ⚠️ 可行但有责任：返回动态对象的地址
int* makeValue() {
    return new int(7);  // 目标存活，但调用者欠一个 delete
}
```

> 💡 **更好的办法（Preferred Approaches）：**
> 1. **只需要数值 → 按值返回 int**（Lecture 4）
> 2. **需要序列 → 返回 vector**（Lecture 4）
> 3. **需要返回对象 → 按值返回 struct/class**（Lecture 7）
>
> 这与 Lecture 4 的"不要返回局部引用（Never Return a Local Reference）"是同一原则：**地址/引用/指针的目标必须比指针活得久**。

---

### 4.10 容器替你管理内存 Containers Manage Memory (RAII)

```cpp
// 手动管理所有权 Manual Ownership Management
int* p = new int[n]{};
// 使用 p...
delete[] p;

// 局部容器 Local Container
vector<int> values(n);
// 使用 values...
// 清理是自动的！Cleanup is automatic!
```

> 💡 **术语：RAII（Resource Acquisition Is Initialization，资源获取即初始化）**
>
> vector 对象**拥有（Owns）**它的元素存储。vector 生命周期结束时**自动释放存储**（编译器在对象析构时调用清理代码）。
>
> 这种"**通过对象生命周期管理资源**"的方式叫 RAII——C++ 最重要的资源管理哲学。
>
> **实践建议：**
> - **日常存储（Daily Storage）用容器**——自动管理，安全
> - **学原始分配（Raw Allocation）是为了理解和实现数据结构**——如 Lecture 6 的链表
> - **智能指针（Smart Pointers）**是更好的现代方案，后续课程会讲

---

### 4.11 vector.data()

```cpp
vector<int> v = {10, 20, 30};
int* p = v.data();    // 返回指向首元素的 int*

cout << p[1];         // 20
p[2] = 99;            // v 变成 {10, 20, 99}
```

**三条规则：**

1. 指针访问的是**现有元素**，没有复制
2. **vector 仍然拥有存储**——❌ **绝对不要 `delete[] p`**（vector 会自己释放；手动释放 = Double Free）
3. **空 vector 没有可解引用的元素**——`v.data()` 可能返回合法指针，但**不能解引用**

> 📌 `v.data()` 是**借用（Borrowing）** vector 内存的标准方式——比如传给 C API 函数。所有权（Ownership）仍在 vector。

---

### 4.12 重新分配后指针失效 Pointers After Vector Reallocation

> ## ⭐ 重点掌握：加深讲解
>
> **这就是 Lecture 4 "迭代器失效（Iterator Invalidation）"的底层原因。**

```cpp
vector<int> v = {10, 20, 30};
int* p = v.data();
int oldCapacity = (int)v.capacity();

v.reserve(oldCapacity + 1);   // 请求超出旧容量 → 强制重新分配
// cout << *p;                // ❌ p 指向旧存储，已失效！
p = v.data();                 // ✅ 重新获取位置
```

**为什么 vector 增长会导致失效？步骤拆解（Reallocation Steps）：**

1. vector 发现容量不足（Insufficient Capacity）
2. **分配新块（Allocate New Block）**——通常是旧容量的 2 倍（倍增模型 Doubling Model）
3. **复制元素（Copy Elements）**到新块
4. **释放旧块（Free Old Block）** ← 旧指针、引用、迭代器全部悬空！
5. 更新内部指针指向新块

**失效全景图：**

| 操作 | `begin()` | `end()` | 中间迭代器 | `data()` 指针 |
|------|:---:|:---:|:---:|:---:|
| `push_back`（触发 reallocation） | ❌ 失效 | ❌ 失效 | ❌ 全部失效 | ❌ 失效 |
| `push_back`（容量足够） | ✅ | ❌ 失效 | ✅ | ✅ |
| `insert`（中间） | ❌ | ❌ | ⚠️ 插入点之后失效 | ⚠️ |
| `erase`（中间） | ❌ | ❌ | ⚠️ 被删点之后失效 | ⚠️ |

> 💡 **容器结构变化后要重新获取位置（Re-acquire positions after container changes）。**
>
> **绝对不要在 range-based loop 中 `push_back` 同一个 vector！**（Lecture 4 提过的铁律，底层原因就在这里。）

---

### 4.13 本节自测

**Q1**：局部指针超出作用域时，指向的动态内存会自动释放吗？
**Q2**：`new int[1]` 用 `delete` 还是 `delete[]`？
**Q3**：`delete p; p = nullptr;` 之后，指向同一对象的 `q` 会怎样？
**Q4**：为什么 vector 扩容后旧迭代器全部失效？

<details>
<summary>答案</summary>

**A1**：**不会**。局部指针消失只是栈帧销毁，堆上的动态对象仍在（内存泄漏）。必须手动 `delete`。

**A2**：**`delete[]`**。`new[]` 和 `delete[]` 必须配对，哪怕只有一个元素。

**A3**：`q` 变成**悬垂指针**——使用 `*q` 是 **Use After Free（释放后使用）**，未定义行为。`p = nullptr` 只影响 p 这个盒子。

**A4**：vector 扩容时执行 reallocation：分配新块 → 复制元素 → **释放旧块**。所有指向旧块的指针/引用/迭代器都指向已释放的内存（悬空），必须重新获取。
</details>

---

## 5. 二维数组与多维存储 Two-dimensional Arrays

### 5.1 二维数组基础 Two-dimensional Array Basics

```cpp
int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
cout << a[1][2];   // 6
```

**本质**：`a` 是"**两个行的数组**"，每一行是"**三个 int 的数组**"。

类型分解（Type Breakdown）：
- `a` 的类型：`int[2][3]`（2 个元素，每个是 `int[3]`）
- `a[0]` 的类型：`int[3]`（3 个 int）
- `a[0][0]` 的类型：`int`

---

### 5.2 内存布局（行优先）Row-Major Order

| 元素 | 值 | 地址（示例，sizeof(int)=4） |
|------|-----|------|
| `a[0][0]` | 1 | 1000 |
| `a[0][1]` | 2 | 1004 |
| `a[0][2]` | 3 | 1008 |
| `a[1][0]` | 4 | 1012（**下一行紧随其后**） |
| `a[1][1]` | 5 | 1016 |
| `a[1][2]` | 6 | 1020 |

**地址公式（Address Formula）：**

$$\text{Address of } a[i][j] = \text{base} + (i \times 3 + j) \times \text{sizeof(int)}$$

**推导**：先跳过 i 整行（每行 3 个 int），再跳过行内 j 个元素。

验证 `a[1][2]`：1000 + (1 × 3 + 2) × 4 = 1000 + 20 = 1020 ✓

> 💡 **行优先（Row-Major Order）**：C/C++ 把二维数组排成**一维的连续块**——先把第 0 行排完，再排第 1 行。对比 MATLAB/Fortran 的**列优先（Column-Major Order）**。
>
> ⚠️ `a[0][3]` 是非法的——**即使下一行就在内存旁边！** 数组边界由**类型**决定，不由内存连续性决定。

---

### 5.3 行指针与元素指针 Row Pointers and Element Pointers

```cpp
int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
int (*row)[3] = a;      // 指向"3个int的数组"的指针（Pointer to Array of 3 ints）
int* element = a[0];    // 指向 int 的指针
```

**类型解析：** `int (*row)[3]` 读作——"**row 是指针，指向一个 `int[3]` 数组**"。括号 `(*row)` 是必需的，去掉就变成 `int *row[3]`（3 个 int 指针的数组，完全不同的类型）。

| 表达式 | 位置 | 示例地址 | 步长 |
|--------|------|---------|------|
| `row` | 第一行 | 1000 | — |
| `row + 1` | 第二行 | 1012 | **前进 12 字节 = 3 个 int = 1 行** |
| `element` | 第一行第一个 int | 1000 | — |
| `element + 1` | 第一行第二个 int | 1004 | **前进 4 字节 = 1 个 int** |

> 💡 **被指向的类型决定步长（The Pointed-to Type Determines the Step Size）。** `++row` 前进一行，`++element` 前进一个 int。
>
> **类比**：`row` 像书签指着"一整页"，`element` 像放大镜指着"一个字"。翻页 vs 移一个字，步长完全不同。

---

### 5.4 强制指针转换的陷阱 A Forced Pointer Cast

```cpp
int a[6] = {1, 2, 3, 4, 5, 6};
int* p = a;
int (*row)[3] = (int (*)[3])p;
++row;    // ❓ 合法吗？
```

> ⚠️ **转换能编译，但 `++row` 是未定义行为！**
>
> **为什么？** 典型实现可能前进 `3 * sizeof(int)` 字节，恰好是 `a[3]` 的地址——**看起来对，但是 UB**。
>
> 原因：
> - 数组里是**6 个独立的 int**，不是**两个 int[3] 对象**
> - **转换改变的是指针类型（Type），不是内存中的对象（Object）**
> - 编译器的内存布局、对齐（Alignment）假设都可能被打破
>
> **结论：指针类型控制移动和访问方式，它必须与你实际访问的对象匹配。**

**对比：合法的往返转换（Valid Pointer Round Trip）**

```cpp
int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
int* p = (int*)a;
int (*row)[3] = (int (*)[3])p;   // a 本来就指向"第一行"
++row;                            // ✅ 合法！现在指向 a[1]
cout << (*row)[0];               // 输出 4
```

**合法 vs 非法对比：**

| 写法 | 合法性 | 原因 |
|------|:---:|------|
| `int* p = (int*)a; ... (int (*)[3])p` | ✅ | `a` 指向"第一行"，转回行指针**恢复了原类型** |
| `int* p = a[0]; ... (int (*)[3])p` | ❌ | `a[0]` 指向"第一个 int"，**不是行对象**，强行转行指针非法 |

> 💡 **关键概念：类型和对象必须匹配（Type Must Match the Object）。**
>
> 指针类型决定移动方式（步长）和访问方式（解引用几个元素）。**转换改的是"看法"，不改"事实"**——如果"看法"和"事实"不一致，就是 UB。

---

### 5.5 用指针访问二维元素 Accessing Elements with Pointers

```cpp
int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
// a[1][2] 等价于 *(*(a + 1) + 2)
```

**逐步推导：**

| 表达式 | 含义 | 类型 |
|--------|------|------|
| `a + 1` | 指向第二行的指针 | `int (*)[3]` |
| `*(a + 1)` | 第二行本身 | `int[3]`（退化为 `int*`） |
| `*(a + 1) + 2` | 指向该行第三个 int 的指针 | `int*` |
| `*(*(a + 1) + 2)` | 值 6 | `int` |

**通式**：`a[i][j]` ≡ `*(*(a + i) + j)`

> 💡 **两步走**：第一步 `*(a + i)` 选行，第二步 `+ j` 选元素，最后 `*` 取值。
>
> **三维同理**：`a[i][j][k]` ≡ `*(*(*(a + i) + j) + k)`，每次 `+1` 按被指向类型前进一个对象。

---

### 5.6 用指针遍历行 Traversing Rows with Pointers

```cpp
int a[2][3] = {{1, 2, 3}, {4, 5, 6}};
for (int (*row)[3] = a; row != a + 2; ++row) {        // 行指针走外循环
    for (int* p = *row; p != *row + 3; ++p) {         // 元素指针走内循环
        cout << *p << ' ';
    }
    cout << '\n';
}
// 输出：
// 1 2 3
// 4 5 6
```

**循环要点：**
- 内层指针在**自己行的末尾**停下（`*row + 3`），**不要解引用 endpoint**
- 行指针负责移到下一行（`++row` 前进一个 `int[3]`）
- `row != a + 2` —— **半开区间 `[a, a + 2)`** 包含两行

---

### 5.7 嵌套 vector Nested Vectors

```cpp
vector<vector<int>> a = {{1, 2, 3}, {4, 5}};
a[1].push_back(6);    // 行可以变长！
```

| 特性 | 原生 `int a[2][3]` | `vector<vector<int>>` |
|------|-------------------|----------------------|
| 行长 | 固定为 3 | 每行有自己的 size（**行可以不等长**） |
| 存储 | 所有行是**一个数组对象**（连续） | 每个内层 vector 拥有自己的存储，**行间不必相邻** |
| 改变行长 | 不支持 | 用内层 vector 的操作 |
| 访问速度 | 略快（缓存友好） | 略慢（多一次间接） |

**内存布局对比：**

```
int[2][3]:                vector<vector<int>>:
┌───┬───┬───┬───┬───┬───┐  外层: ┌──┬──┬──┬──┬──┬──┐
│ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │        │ptr│  │  │  │  │  │
└───┴───┴───┴───┴───┴───┘        └─┬┴──┴──┴──┴──┴──┘
（完全连续）                       │
                                  ↓ row 0
                                ┌───┬───┬───┐
                                │ 1 │ 2 │ 3 │
                                └───┴───┴───┘
                                  ↑ row 1（可能在别处）
                                ┌───┬───┬───┐
                                │ 4 │ 5 │ 6 │
                                └───┴───┴───┘
```

> 📌 **访问第 i 行的元素可以用 `a[i].data()`**——返回该行的连续内存指针。

---

### 5.8 本节自测

**Q1**：`int a[2][3]` 的 `a[0][3]` 合法吗？为什么？
**Q2**：`int (*row)[3]` 和 `int *row[3]` 有什么区别？
**Q3**：`a[i][j]` 用指针怎么表示？
**Q4**：`vector<vector<int>>` 的行一定相邻吗？

<details>
<summary>答案</summary>

**A1**：**不合法**（UB）。`a[0]` 是 `int[3]`，只有索引 0-2。即使 `a[0][3]` 的地址恰好等于 `a[1][0]`（内存相邻），类型上也不允许跨界。

**A2**：`int (*row)[3]` 是**指向 `int[3]` 数组的指针**（一个指针）；`int *row[3]` 是**3 个 int 指针的数组**（一个数组）。优先级：`[]` 比 `*` 高，括号强制改变分组。

**A3**：`a[i][j]` ≡ `*(*(a + i) + j)`——先选行，再选元素，最后取值。

**A4**：**不相邻**。每个内层 vector 有自己独立的存储块，外层 vector 存储的是这些块的"描述符"（指针+size+capacity）。行间可能分散在堆的不同位置。
</details>

---

## 6. LeetCode 实战题

### 6.1 LeetCode 88 · Merge Sorted Array

**题目**：合并两个有序序列到 `nums1`。`nums1` 已有 m + n 个位置（末尾 n 个是占位符）。

```
nums1 = [1, 4, 7, 0, 0, 0], m = 3
nums2 = [2, 5, 6],       n = 3
结果: [1, 2, 4, 5, 6, 7]
```

**关键技巧：从后往前合并（Merge from the Back）**

| 比较剩余最大值 | 写入位置 | nums1 写入后 |
|---------------|---------|-------------|
| 7 和 6 | 5 | `[1, 4, 7, 0, 0, **7**]` |
| 4 和 6 | 4 | `[1, 4, 7, 0, **6**, 7]` |
| 4 和 5 | 3 | `[1, 4, 7, **5**, 6, 7]` |
| 4 和 2 | 2 | `[1, 4, **4**, 5, 6, 7]` |
| 1 和 2 | 1 | `[1, **2**, 4, 5, 6, 7]` |

> 💡 **为什么从后往前？**
> - **从前往后写会覆盖还没读的原始值**（nums1 的前面是"有效数据"，覆盖就丢信息）
> - 从后往前，**已完成的后缀（Suffix）向左增长**，保护了未读的原始值
>
> **直觉**：nums1 的后部是"空位缓冲区"（padding），我们把它当作合并结果的**施工区**。

**易错点（Easy to Get Wrong）：**
- 索引前**先检查输入是否耗尽**
- `m` 可能为 0，`n` 可能为 0（边界测试）
- **末尾的 0 是存储空间，不是停止规则！**（可能有真的 0 数据）

---

### 6.2 LeetCode 189 · Rotate Array

**题目**：向右轮转 k 位，**原地（In-Place）**修改。

```
输入: [1, 2, 3, 4, 5, 6, 7], k = 3
输出: [5, 6, 7, 1, 2, 3, 4]
```

#### 方法一：额外数组（Extra Array）

```cpp
k %= n;   // 归一化（Normalize）
vector<int> result(n);
for (int i = 0; i < n; ++i) {
    result[(i + k) % n] = nums[i];
}
nums = result;
```

**关键**：**先读完再整体写回**——立即写回会覆盖后面还要读的值。

#### 方法二：三次反转 Three Reversals（原地，重点！）

| 阶段 | 序列 |
|------|------|
| 原始 | `1 2 3 4 5 6 7` |
| 反转整个数组 | **`7 6 5 4 3 2 1`** |
| 反转前 k 个 | **`5 6 7`** `4 3 2 1` |
| 反转剩余 | `5 6 7` **`1 2 3 4`** ✅ |

> 💡 **直觉**：最后 k 个值要移到最前面。
> 1. **整体反转**把两块交换了位置（`尾 k | 前 n-k`）——但**两块内部的顺序都反了**
> 2. 后两次反转**分别恢复每块内部的顺序**
>
> 空间复杂度 O(1)，时间复杂度 O(n)——比方法一更优。

**易错点：**
- **先归一化 `k %= n`**（k 可能远大于 n）
- **右轮转 ≠ 左轮转**（题目问的是哪个要看清）
- **第一段是 `[begin, begin + k)`（半开区间）**
- 测试边界：`k = 0`、`k = n`（无变化）、`k > n`、单元素数组

---

## 7. 通往链表 Toward Linked Structures

```cpp
struct Node {
    int value;
    Node* next;    // 显式存储下一个节点的地址
};
```

> 💡 **承上启下（Bridge to the Next Chapter）：**
>
> | 结构 | 如何找到下一个元素 | 访问第 i 个 | 插入/删除 |
> |------|-----------------|-----------|----------|
> | 数组 | **内存中的位置**（隐式，靠下标） | O(1) | O(n)（需要移动） |
> | 链表 | **显式存储的地址**（Node* next） | O(n)（遍历） | O(1)（改指针） |
>
> **下一节课（Lecture 6）** 就用 `Node*` 这些地址**构建（Build）和修改（Modify）**链表（Linked List）。
>
> 你现在理解的"指针、地址、动态分配、内存生命周期"就是链表的全部基础。

---

## 8. Summary 总结

> **数组（Arrays）** 给我们连续元素（Consecutive Elements）和固定边界（Fixed Bounds）。时刻分清：**分配长度（Allocated Length）、已用长度（Used Length）、有效索引（Valid Indices）**。
>
> **指针（Pointers）** 描述位置（Describe Positions）。**解引用（Dereferencing）、复制指针（Copying a Pointer）、复制对象（Copying an Object）**是三种不同的效果。
>
> **内存只在对象存活时可用（Memory Remains Usable Only While the Object Lives）。**
> 跟踪**所有权（Ownership）**，避免**过期指针（Stale Pointers）**，能用**容器（Container）管理存储**就用容器。

**三条主线（贯穿全课）：**

| 主线 | 核心公式/规则 | 出现章节 |
|------|-------------|---------|
| 数组 = 连续存储 | `&a[i] = base + i × sizeof(T)` | §2.6, §5.2 |
| 指针 = 位置 + 类型 | `a[i] ≡ *(a + i)`；步长由类型决定 | §3.11, §5.3 |
| 生命周期决定有效性 | 地址/引用/指针的目标必须存活 | §4.2, §4.9 |

---

## 9. 高危考点速查清单

| # | 考点 | 常见错误 |
|:---:|------|---------|
| 1 | 局部数组未初始化 | 误以为是 0（**实际是垃圾值**） |
| 2 | `sizeof(数组)` 公式 | 在函数参数中失效（**退化为指针**） |
| 3 | `p = &y` vs `*p = 25` | 追踪题必考（**指针 vs 指向对象**） |
| 4 | const 三组合 | `const int*` / `int* const` / `const int* const` 三者混淆 |
| 5 | new/delete 配对 | `new[]` 必须配 `delete[]`；`new` 必须配 `delete` |
| 6 | delete 后的别名 | Use After Free、Double Delete（**UB**） |
| 7 | 返回局部对象地址 | **悬垂指针**（Dangling Pointer） |
| 8 | `++p->c` 优先级 | 成员访问先绑定（**见谜题 1**） |
| 9 | `*p++` vs `(*p)++` | 优先级 + 结合方向（**从右到左**） |
| 10 | 二维数组退化 | 变成 `int (*)[3]`（行指针），**不是 `int**`** |
| 11 | vector 扩容 | 旧指针/引用/迭代器**全部失效** |
| 12 | 指针强转 | 转换改"看法"不改"事实"，**类型必须匹配对象** |
| 13 | 字符串字面量修改 | **UB**（只读存储区） |
| 14 | 数组越界 | **UB**（不保证报错，可能静默损坏） |

---

## 附录

### 配套文件

- **三道考研指针谜题详解**（Puzzle 1/2/3，已单独整理）：[`Lecture-05-Pointer-Puzzles-详解.md`](./Lecture-05-Pointer-Puzzles-详解.md)

### 推荐阅读顺序

1. 先读 §1 建立心智模型
2. §2（数组）→ §3（指针）→ §4（内存生命周期）是**递进关系**，顺序读
3. §5（二维数组）是综合应用，读完 §3 和 §4 再看
4. §6（LeetCode）是实战检验
5. 配套的谜题详解可以在学完 §3 之后交叉看

### 学习建议

**动手验证（Hands-on Verification）**：本笔记中所有代码都建议在本地编译运行一遍（`g++ -std=c++20`），尤其是 §3.3 的指针追踪和 §4.12 的迭代器失效——**跑一遍比读十遍管用**。
