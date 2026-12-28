# Lecture 01: Introduction

> CSC3200 · Data Structures and Advanced Programming
> Professor: Jingbang Chen · CUHK-Shenzhen

---

## 1. 课程概览

### 教授背景

- 研究方向：Graph Algorithm, Data Structure, AI + Data Science
- 竞赛背景：Codeforces International Grandmaster (rating 2705)
- ICPC 多次冠军/金牌，Universal Cup 联合创始人

### 课程定义

**Data Structures（数据结构）**：以合适的方式组织数据，高效地存储和访问。

**Advanced Programming（高级编程）**：通过 C/C++ 及其他语言正确实现算法逻辑。

### 应用领域

- 知识组织与检索（Knowledge Organization and Retrieval）
- 训练数据筛选（Training Data Curation）
- 可扩展的存储（Scalable Memory and Storage）
- 算子优化（Operator Optimization）
- 内核编程（Kernel Programming）
- 硬件感知执行（Hardware-aware Execution）

---

## 2. 教学计划

| Week | Lecture | 内容 | 作业 |
|------|---------|------|------|
| 1 | 1-3 | 课程概览, C++ 基础, 标准库 | — |
| 2 | 4 | 函数与引用 | A1 (7%) |
| 3 | 5-6 | 数组/指针/内存, 链表 | — |
| 4 | 7-9 | 结构体/类/模板, 栈/队列/集合/映射, 渐近分析/递推 | A2 (7%) |
| 5 | 10 | 分治法 | — |
| 6 | 11-12 | 树/二叉树, 图/BFS/DFS | — |
| 7 | 13-14 | **期中考试**, Hashing/Tries | — |
| 8 | 15-18 | Union-Find, 树状数组, 线段树 | A3 (8%) |
| 9-11 | 19-23 | 线段树续, 平衡搜索树 | A4 (8%) |
| 12-13 | 24-27 | 堆, 倒排文件索引 | — |
| 14 | 28 | 期末复习 | — |

---

## 3. 考核方式

| 部分 | 形式 | 占比 |
|------|------|------|
| 作业 (4次) | 笔试 + 编程 | 30% |
| 期中考试 | **编程** (2小时, 校内机房, 3道编程题, Lecture 1-12) | 30% |
| 期末考试 | **笔试** (2-3小时, 选择题/综合题/代码追踪/代码补全) | 40% |

### 作业安排

| 作业 | 发布 | 截止 | 主要内容 | 权重 |
|------|------|------|----------|------|
| A1 | Week 2 | Week 4 | C++ 基础, 标准库, 函数, 数组, 指针, 链表 | 7% |
| A2 | Week 4 | Week 6 | 类, 复杂度, 栈/队列/集合/映射, 递归, 树, 图 | 7% |
| A3 | Week 8 | Week 10 | Hashing, Tries, Union-Find, 树状数组, 线段树 | 8% |
| A4 | Week 11 | Week 13 | 平衡搜索树, 堆 | 8% |

### 迟交惩罚

| 迟交时间 | 惩罚 |
|----------|------|
| 0-24 小时 | × 0.8 |
| 24-72 小时 | × 0.5 |
| > 72 小时 | × 0 |

---

## 4. 学术诚信

**核心原则**：你的作业必须是你自己的。

**代码抄袭判定**：
- 重命名函数或改变数组大小**不**使拷贝的逻辑变成你自己的
- 改变变量名、删除注释、重排函数顺序都属于抄袭
- 将源码发给别人 = 抄袭 + 助长抄袭，**双方都受罚**
- 使用查重软件检测

---

## 5. 教授的 AI 时代观点

> "You may use AI to learn, but AI does not spare you from learning."

- 学习是为了获得更好的知识来使用 AI
- AI 不会免除你的学习责任
- CSC4801 (AI-assisted Software Engineering) 是关于 vibe coding 的课程
- 在此之前，你需要知道程序如何工作，以及如何精确地控制程序行为

---

## 6. 核心教学示例：Range Sum Querying Oracle（区间求和查询）

### 问题定义

给定 $n$ 个元素 $a_1, a_2, \ldots, a_n$，实现一个 API `calc(l, r)`，返回：

$$a_l + a_{l+1} + \cdots + a_r$$

### 方案一：朴素解法（Naive Solution 1）

```
ALGORITHM calc(l, r):
    total ← 0
    FOR i ← l TO r DO
        total ← total + A[i]
    RETURN total
```

**分析**：
- **每次查询**：最坏 $n$ 次加法
- **存储**：一个大小为 $n$ 的数组
- **预处理**：0 次加法，$n$ 次赋值

### 方案二：预计算所有结果（Naive Solution 2）

共有 $n(n+1)/2$ 个不同的区间和，全部预先计算并存入 `ANS[l, r]`。

```
ALGORITHM calc(l, r):
    RETURN ANS[l, r]
```

**分析**：
- **每次查询**：0 次加法（直接查表）
- **存储**：$n \times n$ 的表

**预处理**（直接构造）：
```
FOR l ← 1 TO n DO
    FOR r ← l TO n DO
        ANS[l, r] ← 0
        FOR i ← l TO r DO
            ANS[l, r] ← ANS[l, r] + A[i]
```

加法次数：$n(n+1)(n+2)/6$

**优化预处理**（复用前一个结果）：
```
FOR l ← 1 TO n DO
    ANS[l, l-1] ← 0
    FOR r ← l TO n DO
        ANS[l, r] ← ANS[l, r-1] + A[r]
```

加法次数：$n(n+1)/2$

> 问：哪个构造更好？为什么？
> 答：复用方案更好，因为 $n(n+1)/2 < n(n+1)(n+2)/6$（少了因子 $(n+2)/3$），本质上是避免了重复计算。

### 方案三：前缀和数据结构（Prefix Data Structure）

定义：

$$\text{PRE}[i] = a_1 + a_2 + \cdots + a_i$$

查询：

$$\text{calc}(l, r) = \text{PRE}[r] - \text{PRE}[l-1]$$

**为什么正确？**

$$\text{PRE}[r] = a_1 + \cdots + a_{l-1} + a_l + \cdots + a_r$$
$$\text{PRE}[l-1] = a_1 + \cdots + a_{l-1}$$
$$\text{PRE}[r] - \text{PRE}[l-1] = a_l + \cdots + a_r$$

**分析**：
- **每次查询**：1 次减法 ✅
- **存储**：$n+1$ 个条目（包含 `PRE[0]`）
- **预处理**：
```
PRE[0] ← 0
FOR i ← 1 TO n DO
    PRE[i] ← PRE[i-1] + A[i]
```
  加法次数：$n$ 次

### 三种方案对比

| 方案 | 每次查询 | 存储 | 预处理加法 |
|------|----------|------|-----------|
| 朴素解法 1 | $O(n)$ | $O(n)$ | 0 |
| 预计算 | $O(1)$ | $O(n^2)$ | $O(n^2)$ 或 $O(n^3)$ |
| **前缀和** | **$O(1)$** | **$O(n)$** | $O(n)$ |

> **核心洞察**：前缀和在查询速度和存储空间之间取得了最佳平衡。预处理只需线性时间，查询只需常数时间。

### 扩展问题

教授提出了两个更复杂的问题：
1. **动态更新**：支持 `update(i, x)` — 修改 $a_i \leftarrow x$
2. **更复杂的查询**：如区间乘积 $a_l \times a_{l+1} \times \cdots \times a_r$

> 这些问题将在后续课程中用更高级的数据结构解决。

---

## 7. 从 Python/Java 到 C++

### 同一算法，不同语言

输入整数 $n$，输出 $2n$：

**Python:**
```python
n = int(input())
print(2 * n)
```

**Java:**
```java
import java.util.Scanner;
class Main {
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        int n = input.nextInt();
        System.out.println(2 * n);
    }
}
```

**C++:**
```cpp
#include <iostream>

int main() {
    int n;
    std::cin >> n;
    std::cout << 2 * n << '\n';
    return 0;
}
```

> 算法几乎不变；变化的是**程序员、编译器和运行时之间的职责划分**。

### 为什么学了 Python/Java 还要学 C++？

Python、Java、C++ 对**职责和控制**做出了不同的默认选择。

以 `append` 为例：

| | Python | Java | C++ |
|---|---|---|---|
| 代码 | `a = []`<br>`a.append(x)` | `ArrayList<Integer> a = new ArrayList<>();`<br>`a.add(x);` | `std::vector<int> a;`<br>`a.push_back(x);` |

**C++ 让你回答这些问题**：
- 数据在内存中如何排列？
- 空间耗尽时会发生什么？
- 为什么尾部插入通常很快？
- 扩容是否需要复制现有元素？
- 为什么头部插入通常很慢？

### C++ 学习数据结构的核心视角

```
抽象操作 ←→ 具体表示 ←→ 时间/空间代价
(What to do)   (How stored)   (What it costs)
```

> **C++ 让我们能同时看到操作、表示和实际代价。**

---

## 8. 高级语言 vs 面向对象编程

| 概念 | 定义 | 示例 |
|------|------|------|
| **高级语言** (High-level Language) | 用变量、循环、函数和容器代替直接写机器指令 | `total += x` 可能对应多条底层 load/add/store |
| **面向对象编程** (OOP) | 通过对象组织相关状态和行为，通常由类描述 | `account.deposit(x)` 让一个拥有余额的对象更新自己的状态 |

| 语言 | 高级语言 | OOP |
|------|---------|-----|
| Python | ✅ | 可选且动态；代码可以不在类中；名字通常引用对象 |
| Java | ✅ | 应用代码以类为中心；对象变量通常持有 JVM 管理的引用 |
| C++ | ✅ | **多范式**；代码可以不在类中；对象可以直接作为值存在或间接访问 |

> 关键区别：在 Python 和 C++ 中，独立的辅助函数是自然的；Java 通常要求将函数放在类中。

---

## 9. More Control Means More Responsibility（更多控制 = 更多责任）

| 语言 | 职责分配 |
|------|---------|
| Python | 隐式静态类型、对象布局、内存管理细节 |
| Java | 类型显式，但 JVM 管理对象和内存 |
| **C++** | **程序员需理解对象如何存储、复制、移动和销毁** |

**C++ 预览**（不需记忆）：
```cpp
int x = 10;
std::cout << sizeof(x) << '\n';   // 查看对象大小
std::cout << &x << '\n';          // 查看对象存储位置
std::vector<int> a;
a.reserve(1000);                   // 控制容器的预分配容量
```

| 语言 | 核心目标 |
|------|---------|
| Python | 方便地表达想法 |
| Java | 在托管运行时内安全地组织对象 |
| **C++** | 保持高级抽象的同时控制表示和代价 |

---

## 10. 三条执行路径

```
Python:  源代码 → Python 运行时直接执行
Java:    源代码 → 字节码 → JVM 执行或即时编译
C++:     源代码 → C++ 编译器 → 原生可执行程序
```

> **算法可以不变；语言改变了实现决策的时间和地点。**

---

## 11. 类型成为程序设计的一部分

**Python:**
```python
x = 10
x = "hello"   # ✅ 名字可以引用不同类型的对象
```

**C++:**
```cpp
int x = 10;
x = "hello";  // ❌ 在执行前就被拒绝
```

> 在 C++ 中，`int` 不仅仅是多了一个词——**类型是程序员给编译器的契约**：
> - 编译器知道 `x` 应该存储什么
> - 编译器知道需要多少空间
> - 编译器知道哪些操作是合法的
> - `std::cin` 知道要解析整数
> - 许多错误可以在执行前被检测到

---

## 12. 变量在不同语言中意味着不同的东西

| 语言 | 变量的本质 | `b = a` 后执行 `b[0] = 99` |
|------|-----------|---------------------------|
| Python | 指向对象的名字 | `a[0]` 通常也变了（同一对象） |
| Java | 基本类型存值；对象变量通常存引用 | `a[0]` 通常也变了（同一对象） |
| **C++** | **许多变量就是对象本身，具有清晰的值语义** | **`a[0]` 保持不变（独立副本）** |

```cpp
std::vector<int> b = a;  // 创建一个新的、独立的 vector
```

> **在 C++ 中，赋值或参数传递是否复制对象，是正确性和性能的一部分。**

---

## 13. 最小 C++ 程序详解

```cpp
#include <iostream>

int main() {
    int n;
    std::cin >> n;
    std::cout << n << '\n';
    return 0;
}
```

| 代码 | 作用 |
|------|------|
| `#include <iostream>` | 让编译器可用标准 I/O 声明（类似 import，但内部机制不同） |
| `int main()` | 定义程序执行的起点（C++ 从独立的 main 函数开始） |
| `{ }` | 花括号标记程序块（Python 用缩进，Java/C++ 用花括号） |
| `std::cin >> n` | 从标准输入读取一个值到 `n` |
| `std::cout << n << '\n'` | 输出 `n` 然后换行 |
| `std::` | "在 C++ 标准库的命名空间中查找"（可选 `using namespace std;`，但保持显式更好） |

---

## 14. 熟悉的逻辑，新的语法

| 操作 | Python | Java | C++ |
|------|--------|------|-----|
| 选择 | `if x > 0:` | `if (x > 0) {` | `if (x > 0) {` |
| 循环 | `for i in range(n):` | `for (int i = 0; i < n; ++i) {` | `for (int i = 0; i < n; ++i) {` |

> 分支逻辑不变：测试相同条件，更新相同状态。Java 和 C++ 增加了括号、花括号和分号。循环更显式：Python 的 `range(n)` 打包了初始值、停止条件和递增；Java 和 C++ 则全部显式写出。

---

## 15. 迁移清单

### 从 Python 迁移

你已经知道 `if`、`for` 和函数。在 C++ 中，**提前回答这些问题**：
- 这个变量的类型是什么？
- 这个容器存储什么类型？
- 这个对象是否被复制？
- 这个对象的生命周期有多长？

### 从 Java 迁移

语法很相似，但 C++ **不是 "Java 少了关键字"**：
- 不是所有东西都必须在类中
- 对象通常直接作为值存在
- 复制和销毁更显式
- 没有单一的 JVM 管理所有对象

**共同习惯**：先说明程序的含义；然后决定 C++ 应该如何表示数据、生命周期和操作。

---

## 16. 练习：提取算法

Python 代码：
```python
n = int(input())
positive = 0
for _ in range(n):
    x = int(input())
    if x > 0:
        positive += 1
print(positive)
```

**分析步骤**：
1. 程序维护什么状态？→ `n`, `positive`, `x`
2. 每个状态的类型？→ `int`, `int`, `int`
3. 循环部分？→ `for _ in range(n):`
4. 条件部分？→ `if x > 0:`
5. 哪些只属于 Python？→ `input()`, `print()`
6. 算法在 Java/C++ 中会改变吗？→ **不会**

**C++ 版本：**
```cpp
#include <iostream>

int main() {
    int n;
    std::cin >> n;
    int positive = 0;
    for (int i = 0; i < n; ++i) {
        int x;
        std::cin >> x;
        if (x > 0) {
            ++positive;
        }
    }
    std::cout << positive << '\n';
    return 0;
}
```

---

## 17. 总结

> **需求决定操作。操作决定数据结构。数据结构决定存储和访问的效率。**
>
> **Requirements determine operations. Operations determine data structures. Data structures determine the efficiency of storage and access.**

> **我们学习 C++ 不仅仅是为了写更快的程序，而是为了更清楚地理解程序实际在做什么。**
>
> **We learn C++ not only to write faster programs, but to understand more clearly what programs are actually doing.**
