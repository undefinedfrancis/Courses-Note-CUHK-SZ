# Lecture 04: Functions, References and Iterators

> **Course:** CSC3200 — Data Structures and Advanced Programming
> **Lecture:** 04
> **Topic:** Functions, References and Iterators
> **Professor:** Jingbang Chen
> **Date Generated:** 2026-09-17

---

## 目录

1. [C++ 函数基础](#1-c-函数基础)
2. [引用（References）](#2-引用references)
3. [返回值与对象生命周期](#3-返回值与对象生命周期)
4. [范围 for 循环与引用](#4-范围-for-循环与引用)
5. [Python/Java/C++ 参数对比](#5-pythonjavac-参数对比)
6. [LeetCode 680 — Valid Palindrome II](#6-leetcode-680--valid-palindrome-ii)
7. [迭代器（Iterators）](#7-迭代器iterators)
8. [常用范围算法](#8-常用范围算法)
9. [反向迭代器](#9-反向迭代器)
10. [只读迭代器](#10-只读迭代器)
11. [Predicates 与函数作为算法参数](#11-predicates-与函数作为算法参数)
12. [自定义排序比较器](#12-自定义排序比较器)
13. [Lambda 表达式](#13-lambda-表达式)
14. [插入、删除与迭代器失效](#14-插入删除与迭代器失效)
15. [LeetCode 1356 — Sort by Bit Count](#15-leetcode-1356--sort-by-bit-count)
16. [总结与易错点](#16-总结与易错点)

---

## 1. C++ 函数基础

### 1.1 函数定义

在 C++ 中，函数接口必须明确声明**参数类型**和**返回类型**。

```cpp
int square(int x) { return x * x; }
```

| 部分 | 含义 |
|------|------|
| `int`（函数名前） | 返回类型（return type） |
| `int x` | 参数（parameter），接收调用时传入的值 |
| `return x * x` | 函数体，计算并返回结果 |

函数定义放在 `main()` 外面，调用时使用 `square(5)` 即可。

---

### 1.2 参数（Parameters）与实参（Arguments）

```cpp
int square(int x) { return x * x; }
int a = 5;
int b = square(a + 1);
```

**调用过程：**

1. **求值实参**（evaluate argument）：`a + 1` 产生 `6`
2. **进入函数**：参数 `x` 接收到 `6`
3. **返回**：结果 `36` 赋给 `b`
4. **调用结束后**：`a` 仍然是 `5`，`b` 变成 `36`

> 💡 `x` 是定义中的 **parameter**（形参），`a + 1` 是调用中的 **argument**（实参）。

---

### 1.3 声明与使用顺序（Declaration Before Use）

C++ 要求函数在调用之前必须**先声明**。

**方式一：定义放在 main 之前（定义即是声明）**

```cpp
int square(int x) { return x * x; }
int main() { cout << square(5) << '\n'; return 0; }
```

**方式二：声明 + 定义分离**

```cpp
int square(int x);   // 声明（prototype）：只有接口，分号结尾

int main() {
    cout << square(5) << '\n';
    return 0;
}

int square(int x) { return x * x; }  // 定义：提供函数体
```

> 📌 声明 = 函数签名 + 分号；定义 = 声明 + 函数体。如果定义在 main 之后，必须在 main 之前加声明。

---

### 1.4 返回值与 void

```cpp
int addOne(int x) { return x + 1; }       // 有返回值
int n = addOne(4);                          // n = 5

void printDouble(int x) { cout << 2 * x << '\n'; }  // 无返回值
printDouble(4);                              // 输出 8
```

| 类型 | 含义 |
|------|------|
| 有返回值 | 调用者**收到**一个值 |
| `void` | 函数执行一个操作，**不返回**任何值 |

> ⚠️ **打印和返回是完全不同的操作！** `cout` 输出不等于 `return`。

> ⚠️ **`return` 的语义**：`return` 退出当前函数，**不一定**结束整个程序。不要让非 void 函数"掉出"结尾。`main()` 是特殊的：执行到末尾自动返回 0。

---

### 1.5 局部变量与作用域（Local Variables and Scope）

```cpp
int nextValue(int x) {
    int result = x + 1;
    return result;
}

int main() {
    int result = 100;
    int answer = nextValue(5);  // answer = 6
    cout << answer << '\n';     // 输出 6
    cout << result << '\n';     // 输出 100（main 的 result 没变）
}
```

| 名字 | 属于 | 值 |
|------|------|-----|
| `x` | `nextValue` 的调用 | 5 |
| `result`（函数内） | `nextValue` 的调用 | 6 |
| `result`（main内） | main | 100 |
| `answer` | main | 6 |

> 💡 **核心规则**：同名变量在不同作用域是**完全独立的**，不会互相影响。

---

### 1.6 函数重载（Function Overloading）

C++ 允许**同名函数**根据参数类型自动选择：

```cpp
int addOne(int x) { return x + 1; }
double addOne(double x) { return x + 1; }

int main() {
    cout << addOne(5) << '\n';     // 调用 int 版本 → 6
    cout << addOne(5.0) << '\n';   // 调用 double 版本 → 6.0
}
```

**选择规则：**

- 根据**参数的类型**选择重载版本
- **不是**根据返回类型选择
- `addOne(5) / 4` → 整数除法 → `6/4 = 1`
- `addOne(5.0) / 4` → 浮点除法 → `6.0/4 = 1.5`

> ⚠️ **不同返回类型不能单独区分两个重载版本。**

---

### 1.7 默认参数（Default Arguments）

```cpp
int shifted(int x, int step = 1) { return x + step; }

int main() {
    cout << shifted(5) << '\n';    // step 默认为 1 → 6
    cout << shifted(5, 3) << '\n'; // step = 3 → 8
}
```

**规则：**

- 默认参数写在参数列表的**尾部**
- 缺省的尾部参数使用默认值
- **C++ 没有** Python 的关键字参数，按位置传入
- 默认值只写一次，在对调用者可见的声明中

---

### 1.8 值传递的陷阱

```cpp
void squareCopy(int x) { x *= x; }

int main() {
    int n = 5;
    squareCopy(n);
    cout << n << '\n';  // 输出 5！
}
```

**执行过程：**

1. 进入函数：`x = 5`（复制了 n 的值）
2. `x *= x`：`x` 变成 25，但这只是**局部副本**
3. 函数返回：局部 `x` 销毁
4. main 中的 `n` **仍然是 5**

> 💡 默认传递是**值传递**（pass by value），函数只操作副本，无法修改调用者的原始值。要修改原始值 → 需要 **References**。

---

## 2. 引用（References）

### 2.1 引用是另一个名字

```cpp
int original = 5;
int copy = original;     // copy 是独立的 int，值 = 5
int& alias = original;   // alias 是 original 的别名

alias = 9;    // original 变成 9
copy = 20;    // copy 变成 20，original 不变
```

| 名字 | 绑定的对象 | 最终值 |
|------|-----------|--------|
| `original` | 原始 int | 9 |
| `alias` | **同一个**原始 int | 9 |
| `copy` | **独立的** int | 20 |

**`int&` 创建引用**：读取或写入 `alias` 就是在操作 `original`。

> 📌 这里的 `&` 是声明语法的一部分（`int&`），**不是**取地址运算符（`&x`）。不要混淆。

---

### 2.2 引用不会重新绑定（Assignment Does Not Rebind）

```cpp
int a = 5;
int b = 8;
int& r = a;    // r 绑定到 a
r = b;         // 这是赋值！把 b 的值(8)复制到 a
b = 9;         // b 变成 9，a/r 不变
```

| 语句 | a | b | r |
|------|---|---|---|
| `int& r = a;` | 5 | 8 | 读 5 |
| `r = b;` | **8** | 8 | 读 8 |
| `b = 9;` | 8 | **9** | 读 8 |

> 💡 `r = b` 不是让 r 指向 b，而是把 b 的**值**复制到 r 所引用的对象（即 a）。引用一旦绑定，就**永远不能**指向另一个对象。

---

### 2.3 引用参数（Reference Parameters）

```cpp
void squareInPlace(int& x) { x *= x; }

int main() {
    int n = 5;
    squareInPlace(n);
    cout << n << '\n';  // 输出 25！
}
```

| 声明 | 参数代表什么 |
|------|------------|
| `void f(int x)` | 一个独立的 int，从实参**复制** |
| `void f(int& x)` | 实参的**别名**，可直接修改实参 |

**调用看起来一样**：`squareInPlace(n)` 和 `squareCopy(n)` 外观没区别，但 `int&` 使函数可以修改 `n`。

---

### 2.4 什么可以绑定到 `int&`？

```cpp
int n = 5;
const int fixed = 5;
vector<int> values{10, 20};
```

| 调用 | 有效？ | 原因 |
|------|--------|------|
| `squareInPlace(n)` | ✅ | n 是可变的 int |
| `squareInPlace(values[0])` | ✅ | vector 元素也是 int |
| `squareInPlace(5)` | ❌ | 字面量不是可修改的左值（lvalue） |
| `squareInPlace(n + 1)` | ❌ | 表达式结果是临时值 |
| `squareInPlace(fixed)` | ❌ | 对象是 const |

> 💡 `int&` 需要一个**可修改的、已存在的 int 对象**（non-const lvalue）。

---

### 2.5 const 与只读引用

```cpp
int score = 80;
const int& view = score;  // 只读引用
// view = 90;  // ❌ 错误！不能通过 view 修改
score = 90;    // ✅ 原对象可以变
cout << view;  // 输出 90（view 看到的是 score 的最新值）
```

- `const int&`：可以**读取**值，但不能**修改**
- 原对象仍然可以通过其他名字修改
- `const int&` 还可以绑定到临时值：`const int& view = 5;` 是合法的

---

### 2.6 读取容器而不复制

```cpp
int countPositive(const vector<int>& values) {
    int count = 0;
    for (int x : values) {
        if (x > 0) ++count;
    }
    return count;
}

vector<int> v{-2, 5, 0, 7};
cout << countPositive(v);  // 输出 2
// v 保持不变
```

**参数 `const vector<int>& values`：**

- `&`：不复制整个 vector，直接引用原始数据
- `const`：函数不能修改 v

> 💡 **性能要点**：对于大型的只读输入（`vector`、`string`），使用 `const T&` 避免不必要的复制。

---

### 2.7 参数类型选择总结

| 参数 | 意图 | 效果 |
|------|------|------|
| `int x` | 读取小值 | 复制；局部修改不影响调用者 |
| `vector<int> v` | 独立操作一个序列 | 复制整个 vector |
| `vector<int>& v` | 修改调用者的序列 | 共享并允许修改 |
| `const vector<int>& v` | 读取调用者的序列 | 共享但不能写入 |

函数可以混合使用值参数和引用参数。每个参数的类型应匹配其意图：

```cpp
void addScore(vector<int>& scores, int x) {
    scores.push_back(x);  // 修改调用者的 vector
}
```

---

## 3. 返回值与对象生命周期

### 3.1 按值返回是安全的

```cpp
vector<int> makeValues() {
    vector<int> v{1, 2, 3};
    return v;  // 调用者收到一个有效的 vector
}
```

按值返回是正常的 C++，编译器可能会优化掉复制（copy elision）。

---

### 3.2 不要返回局部引用！

```cpp
int& badResult() {
    int x = 5;
    return x;  // ❌ 危险！x 在函数返回后就不存在了
}
```

**问题**：`x` 是局部变量，函数返回后就销毁了。返回的引用指向一个已不存在的对象 → **悬垂引用（dangling reference）**。

> ⚠️ 返回的引用只在被引用对象**仍然存在**时才是安全的。

---

## 4. 范围 for 循环与引用

```cpp
vector<int> v{1, 2, 3};

// 方式一：复制（不修改 v）
for (auto x : v) { x *= 2; }
// v 仍然是 {1, 2, 3}，x 是每次迭代的副本

// 方式二：引用（修改 v）
for (auto& x : v) { x *= 2; }
// v 变成 {2, 4, 6}

// 方式三：只读引用（不复制，不修改）
for (const auto& name : names) {
    cout << name << '\n';
}
```

| 写法 | 含义 | 修改容器？ |
|------|------|-----------|
| `for (auto x : v)` | 每次迭代复制元素 | ❌ |
| `for (auto& x : v)` | 引用每个元素 | ✅ |
| `for (const auto& x : v)` | 只读引用，不复制 | ❌ |

> 📌 **`auto` 不会自动保留引用！** 需要写 `auto&` 或 `const auto&`。

---

## 5. Python/Java/C++ 参数对比

| 参数模型 | 操作 | 调用者看到的变化 |
|---------|------|----------------|
| Python list / Java ArrayList | `a[0] = 9` | ✅ 调用者看到元素改变 |
| | `a = [7, 8]`（重新绑定） | ❌ 调用者不变 |
| C++ `vector<int>` | `a[0] = 9` | ❌ a 是副本，调用者不变 |
| C++ `vector<int>&` | `a[0] = 9` | ✅ a 是别名，调用者变 |

> 💡 C++ 引用 ≠ Python/Java 的对象共享。Python 中变量名和对象的绑定关系与 C++ 引用是不同的机制。

---

## 6. LeetCode 680 — Valid Palindrome II

**题目：** 给定一个字符串，判断删除**最多一个**字符后能否变成回文。

### 分析思路

```
比较两端字符，向内移动
      ↓
第一个不匹配处，跳过左字符 或 跳过右字符，各尝试一次
      ↓
任一路径构成回文 → true
```

### 示例

| 输入 | 输出 | 原因 |
|------|------|------|
| `"aba"` | true | 已经是回文 |
| `"abca"` | true | 删除 b 或 c |
| `"abc"` | false | 删除一个不够 |

### 关键函数设计

```cpp
// 检查 [left, right] 范围是否是回文
// 不允许再删除，所以用 const string&
bool isPalindromeRange(const string& s, int left, int right);
```

### 程序结构

1. 先写 `isPalindromeRange`：从两端向中间比较
2. 主函数：从两端匹配，遇到不匹配时检查两个跳过范围

### 易错点

- "at most one" 包含**零次**删除（本身就是回文）
- helper 函数不能再允许删除
- 用 `const string&` 避免每次检查都复制整个字符串

---

## 7. 迭代器（Iterators）

### 7.1 为什么需要迭代器？

我们希望搜索和排序能**适用于多种序列类型**：

```
Container（容器）    → 存储值
Iterator Range（迭代器范围） → 指定处理哪些值
Algorithm（算法）    → 处理这些值
```

`vector<int>` 和 `string` 都可以用同样的算法（`find`、`sort`、`reverse`），通过迭代器提供统一接口。

---

### 7.2 begin() 和 end()

```cpp
vector<int> v{8, 3, 5};
```

```
索引:     0   1   2
值:       8   3   5
          ↑           ↑
      v.begin()    v.end()
```

- `begin()` 指向第一个元素（如果有的话）
- `end()` 是**最后一个元素之后**的位置（不是元素！）

> ⚠️ **`end()` 是边界，不是元素！永远不要读取 `*v.end()`！**

空 vector：`v.begin() == v.end()`，没有元素可读。

---

### 7.3 写迭代器循环

```cpp
vector<int> v{8, 3, 5};

// 显式写类型
vector<int>::iterator it = v.begin();

// 用 auto 推导
auto it = v.begin();

// 迭代器循环
for (auto it = v.begin(); it != v.end(); ++it) {
    cout << *it << '\n';  // *it 解引用，读取元素值
}
```

**迭代器操作分解：**

| 操作 | 含义 |
|------|------|
| `it = v.begin()` | 开始位置 |
| `it != v.end()` | 检查是否还有元素 |
| `*it` | 读取当前位置的值 |
| `++it` | 移动到下一个位置 |

> 💡 **位置 vs 值**：`++it` 改变位置；`*it` 读取值；`auto x = *it` 把值复制出来，修改 x 不影响 v。

---

### 7.4 位置与值的区别

```cpp
vector<int> v{8, 3, 5};
auto it = v.begin();
++it;           // 移动到第二个元素
*it = 30;       // 修改存储的元素：v 变成 8, 30, 5
auto x = *it;   // 复制值到 x
x = 99;         // 修改 x 不影响 v，v 仍然是 8, 30, 5
```

---

### 7.5 std::find — 查找元素

```cpp
#include <algorithm>

vector<int> v{8, 3, 5};
auto it = std::find(v.begin(), v.end(), 3);
if (it != v.end()) {
    cout << "Found: " << *it;  // 输出 Found: 3
}
```

- 找到：返回指向第一个匹配元素的迭代器
- 未找到：返回 `v.end()`
- **必须检查 `it != v.end()`** 再读取 `*it`

---

### 7.6 string::find vs std::find

```cpp
// string 的成员函数 — 返回索引（index）
string text = "banana";
auto pos = text.find("na");
if (pos != string::npos) cout << pos;  // 输出 2

// vector 的算法 — 返回迭代器（iterator）
vector<int> v{8, 3, 5};
auto it = std::find(v.begin(), v.end(), 3);
if (it != v.end()) cout << *it;  // 输出 3
```

| 特性 | `string::find` | `std::find` |
|------|----------------|-------------|
| 头文件 | `<string>` | `<algorithm>` |
| 返回类型 | 索引 (`size_t`) | 迭代器 |
| 未找到 | `string::npos` | `v.end()` |
| 适用对象 | `string` | `vector`、数组等 |

> 📌 **`vector` 没有 `v.find(...)` 成员函数！** 必须用 `std::find`。

---

### 7.7 std::find 用于普通数组

```cpp
int a[] = {8, 3, 5};
int n = 3;
auto it = std::find(a, a + n, 3);
if (it != a + n) {
    cout << *it << " at index " << it - a;  // 输出 3 at index 1
}
```

**指针当作迭代器**：`a` 是首元素位置，`a + n` 是末尾之后。`it - a` 得到索引。

---

## 8. 常用范围算法

每个调用作用于范围 `[first, last)`。

| 调用 | 效果 | 头文件 |
|------|------|--------|
| `sort(first, last)` | 升序排序，原地修改 | `<algorithm>` |
| `reverse(first, last)` | 反转顺序，原地修改 | `<algorithm>` |
| `find(first, last, value)` | 返回匹配的迭代器，或 `last` | `<algorithm>` |
| `count(first, last, value)` | 返回匹配元素的个数 | `<algorithm>` |
| `accumulate(first, last, 0LL)` | 求和，从 `0LL` 开始（返回 `long long`） | `<numeric>` |

> ⚠️ `sort` 和 `reverse` 需要可修改的元素（非 const）。`find`、`count`、`accumulate` 可以用于只读范围。

---

### 8.1 算法的范围是 [first, last)

```cpp
vector<int> v{9, 4, 1, 7, 8};
sort(v.begin() + 1, v.begin() + 4);  // 只排序索引 1,2,3
// 结果: 9, 1, 4, 7, 8
```

- 包含 first（索引 1），**不包含** last（索引 4）
- `last - first` = 元素个数（这里是 3 个）
- `first == last` 表示空范围

---

### 8.2 Python 与 C++ 排序对比

| 特性 | Python `sorted()` | C++ `std::sort()` |
|------|-------------------|-------------------|
| 返回值 | 新的列表 | 无（void） |
| 原始数据 | 不修改 | **原地修改** |
| 默认顺序 | 升序 | 升序 |

---

## 9. 反向迭代器

### 9.1 迭代器端点总结

对于 `vector<int> v{8, 3, 5}`：

| 端点 | 遍历顺序 | 可修改元素？ |
|------|---------|------------|
| `begin()`, `end()` | 8, 3, 5 | ✅ |
| `cbegin()`, `cend()` | 8, 3, 5 | ❌（只读） |
| `rbegin()`, `rend()` | 5, 3, 8 | ✅ |
| `crbegin()`, `crend()` | 5, 3, 8 | ❌（只读） |

- **`c` 前缀** = const（只读）
- **`r` 前缀** = reverse（反向遍历）

---

### 9.2 反向遍历示例

```cpp
vector<int> v{8, 3, 5};

// 正向输出
for (auto it = v.begin(); it != v.end(); ++it)
    cout << *it << ' ';
// 输出: 8 3 5

// 反向输出
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << ' ';
// 输出: 5 3 8
```

> 💡 反向遍历时仍写 `++it`，只是迭代器向更早的索引移动。vector 本身**不变**。

---

### 9.3 反向迭代器上的算法

```cpp
vector<int> v{4, 1, 4, 2};

// 正向
find(v.begin(), v.end(), 4)   → 指向索引 0
sort(v.begin(), v.end())      → 存储: 1, 2, 4, 4

// 反向
find(v.rbegin(), v.rend(), 4) → 指向索引 2
sort(v.rbegin(), v.rend())    → 存储: 4, 4, 2, 1（降序）
```

> 💡 反向 sort = 在反向方向升序 = 原始方向降序。

---

## 10. 只读迭代器

```cpp
vector<int> v{8, 3, 5};

// cbegin() → 只读迭代器：可移动，不可修改值
auto it = v.cbegin();
++it;            // ✅
cout << *it;     // ✅ 读取 3
*it = 30;        // ❌ 错误！

// const auto → const 迭代器对象：可修改值，不可移动
const auto it2 = v.begin();
*it2 = 30;       // ✅ 修改值
++it2;           // ❌ 错误！
```

**两种"只读"是不同的：**

| 类型 | 可移动？ | 可修改值？ |
|------|---------|-----------|
| `auto it = v.cbegin()` | ✅ | ❌ |
| `const auto it = v.begin()` | ❌ | ✅ |

---

## 11. Predicates 与函数作为算法参数

### 11.1 Predicates（谓词）

Predicate 是一个返回 `bool` 的函数，表达可复用的条件：

```cpp
bool isVowel(char c) {
    return c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u';
}

isVowel('o');  // true
isVowel('r');  // false
```

---

### 11.2 函数作为算法参数

```cpp
#include <algorithm>

string flower = "rose";
auto it = find_if(flower.begin(), flower.end(), isVowel);
if (it != flower.end()) {
    *it = 'i';  // flower 变成 "rise"
}

int count = count_if(flower.begin(), flower.end(), isVowel);
// count = 2（i 和 e）
```

| 算法 | 作用 |
|------|------|
| `find_if(first, last, pred)` | 扦到第一个满足条件的元素 |
| `count_if(first, last, pred)` | 计数满足条件的元素个数 |

> 💡 传入 `isVowel` 是**传函数名**（函数指针），不是调用 `isVowel('o')`。算法控制遍历，我们的函数提供判断。

---

## 12. 自定义排序比较器

### 12.1 基本比较器

```cpp
bool higherFirst(int a, int b) { return a > b; }

vector<int> scores{70, 90, 80};
sort(scores.begin(), scores.end(), higherFirst);
// scores 变成 90, 80, 70
```

**比较器规则：**

- `true` 表示 a 应该排在 b **前面**
- `higherFirst(a, a)` 必须是 `false`（元素不能排在自己前面）
- **用 `<` 不用 `<=`**（升序用 `<`，降序用 `>`）

---

### 12.2 排序记录（Sorting Records）

```cpp
struct Student { string name; int score; };

bool higherScore(const Student& a, const Student& b) {
    if (a.score != b.score) return a.score > b.score;  // 分数降序
    return a.name < b.name;                              // 名字升序（tie-break）
}

vector<Student> students{{"Zoe", 90}, {"Bob", 80}, {"Ada", 90}};
sort(students.begin(), students.end(), higherScore);
// 结果: Ada(90), Zoe(90), Bob(80)
```

> 💡 const references 让我们读取记录而不复制。

---

### 12.3 一致的比较器（Consistent Comparator）

| 规则 | 示例 |
|------|------|
| 元素不能排在自己前面 | `comp(a, a)` 是 `false` |
| 不能双向排序 | 如果 `comp(a, b)`，则不能 `comp(b, a)` |
| 必须满足传递性 | a 在 b 前，b 在 c 前 → a 在 c 前 |
| 相等元素一致处理 | 相等时不排序，保持稳定 |

> ⚠️ 不要在比较器中使用变化的计数器或修改正在比较的记录。

---

## 13. Lambda 表达式

**C++11** 引入的匿名函数，适合短逻辑：

```cpp
sort(arr.begin(), arr.end(), [](int a, int b) {
    int ca = countOnes(a);
    int cb = countOnes(b);
    if (ca != cb) return ca < cb;
    return a < b;
});
```

- `[]` 表示不捕获外部变量
- Lambda 保持短逻辑在使用处，不需要单独命名

---

## 14. 插入、删除与迭代器失效

### 14.1 插入和删除

```cpp
vector<int> v{10, 20, 30};

v.insert(v.begin() + 1, 15);
// v: 10, 15, 20, 30  （在位置1前插入，后续元素右移）

auto next = v.erase(v.begin() + 2);
// v: 10, 15, 30  （删除20，后续元素左移，next指向30）
```

- `erase` 返回**下一个有效位置**（可能是新的 `end()`）
- 中间的插入/删除会移动大量元素
- `insert` 允许 end 位置；`erase` 需要实际包含元素的位置

---

### 14.2 迭代器失效

```cpp
vector<int> v{10, 20};
auto it = v.begin();
v.push_back(30);
// cout << *it;  // ❌ 不能假设 it 仍然有效！
it = v.begin();  // 重新获取当前位置
cout << *it;     // ✅ 输出 10
```

**失效规则：**

- 如果存储重新分配（reallocation），**所有**旧迭代器失效
- 即使没有重新分配，`push_back` 也会使旧的 `end()` 失效

> ⚠️ **绝对不要在 range-based loop 中 push_back 同一个 vector！**

---

### 14.3 边遍历边删除

```cpp
vector<int> v{3, 2, 3, 3, 4};
auto it = v.begin();
while (it != v.end()) {
    if (*it == 3)
        it = v.erase(it);  // erase 返回下一个位置，不要 ++it
    else
        ++it;
}
// v: {2, 4}
```

> ⚠️ `erase` 已经返回了下一个有效位置，如果再 `++it` 就会跳过一个元素。

---

### 14.4 阅读操作契约

```cpp
auto next = v.erase(position);
```

| 项目 | 内容 |
|------|------|
| **头文件** | `<vector>` |
| **前置条件** | `position` 必须指向 v 中的一个现有元素 |
| **效果** | 删除该元素，修改 v |
| **返回值** | 下一个位置，可能是新的 `end()` |
| **其他后果** | 被删除位置及之后的迭代器失效 |

> 💡 不需要记住每个库函数，但需要检查操作的**前置条件**和**保证**。

---

## 15. LeetCode 1356 — Sort by Bit Count

**题目：** 按二进制中 `1` 的个数升序排序，相同个数时按数值升序。

### 示例

```
输入: [3, 8, 5, 1, 7, 2]

3  → 11   → 2个1
8  → 1000 → 1个1
5  → 101  → 2个1
1  → 1    → 1个1
7  → 111  → 3个1
2  → 10   → 1个1

输出: [1, 2, 8, 3, 5, 7]
```

### 程序结构

```cpp
int countOnes(int x);  // 计算二进制中1的个数

bool comesBefore(int a, int b) {
    int ca = countOnes(a);
    int cb = countOnes(b);
    if (ca != cb) return ca < cb;  // 第一键：1的个数
    return a < b;                  // 第二键：数值
}

// 排序
sort(arr.begin(), arr.end(), comesBefore);
```

### 易错点

- `0` 有零个 1，计数循环不需运行
- 相等的 bit count 需要数值 tie-breaker
- 用 `<`，不用 `<=`（比较相等时返回 false）

### 测试用例

- `[3, 8, 5, 1, 7, 2]` → `[1, 2, 8, 3, 5, 7]`
- `[0, 0, 1]` → `[0, 0, 1]`
- `[8, 4, 2, 1]` → `[1, 2, 4, 8]`

---

## 16. 总结与易错点

### 核心概念总结

| 概念 | 关键点 |
|------|--------|
| 函数声明 vs 定义 | 声明 = 签名 + 分号；定义 = 声明 + 函数体 |
| 值传递 vs 引用传递 | 值传递复制副本；引用传递直接操作原对象 |
| `const T&` | 读取不复制，不能修改 |
| 迭代器 | 描述位置，`begin()`/`end()` 构成范围 |
| `end()` | 边界，不是元素，不能解引用 |
| 比较器 | 必须满足严格弱序（strict weak ordering） |

### 高频易错点

| 错误 | 正确做法 |
|------|---------|
| 函数定义在 main 后面不加声明 | 在 main 前加声明（prototype） |
| `auto x : v` 想修改 v | 用 `auto& x : v` |
| `for (auto x : v)` 想避免复制 | 用 `const auto& x : v` |
| `*v.end()` 读取末尾元素 | 只检查 `it != v.end()`，不解引用 |
| `erase` 后再 `++it` | `erase` 返回下一个位置，不要再加 |
| 比较器用 `<=` | 用 `<`（相等时返回 false） |
| `vector` 上用 `v.find()` | 用 `std::find(v.begin(), v.end(), val)` |
| 返回局部变量的引用 | 按值返回，或确保引用的对象仍然存在 |

### 考试重点

1. **值传递 vs 引用传递**的输出判断
2. **`const T&`** 的使用场景和合法性判断
3. **迭代器失效**：push_back/insert/erase 后哪些迭代器失效
4. **自定义比较器**的编写（严格弱序）
5. **`std::find` vs `string::find`** 的区别
6. **反向迭代器**的遍历顺序和算法效果

---

> **Generated by Study Agent — Lecture 04**
> **Source:** `lecture-04-functions-references-iterators.pdf`
