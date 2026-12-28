---
title: "CSC3200 · L05｜Arrays, Pointers and Memory：数组、指针、动态内存"
course: CSC3200
lecture: 5
source: lecture-05-arrays-pointers-memory-student.pdf
aliases: ["CSC3200 L5", "Arrays Pointers Memory"]
tags: [CSC3200, C++, Arrays, Pointers, Memory, RAII, LeetCode]
---

# L05 · Arrays, Pointers and Memory｜真正理解 C++ 中的“地址”

> [!abstract] 本讲主线
> **数组是连续的一组真实对象；指针保存对象地址；指针算术取决于所指对象的类型；每个对象都有确定的生命周期。** 链表和各种动态数据结构都建立在这些规则之上，所以本讲的安全边界比记住指针题的输出更重要。

> [!info] 阅读方式
> 对应教授 **Lecture 5（69 页）**，`Pxx` 是原 PDF 页码。建议按顺序学习：**数组 → 指针 → 动态内存 → 多维数组 → LeetCode**。标有 **UB** 的反例是为了识别风险，不要把错误写法直接拿来运行。

## 导学地图

| 主题 | 关键问题 | 页码 |
|---|---|---|
| 原生数组 | 元素多大、连续存放、如何知道长度？ | P02–P12 |
| 指针基础 | `&`、`*`、`p++` 是什么？ | P14–P33 |
| 动态内存 | `new/delete`、悬空指针、泄漏、所有权 | P36–P50 |
| LeetCode 88 | 为什么要从后往前合并？ | P51–P53 |
| 多维数组 | `int (*row)[3]` 与 `int*` 为何不同？ | P54–P62 |
| LeetCode 189 | 三次反转如何完成数组右旋？ | P63–P66 |

---

## 1. 原生数组（Raw Array）：固定长度、连续存储（P02–P10）

### 1.1 为什么数组能按下标快速访问？

```cpp
int scores[4] = {80, 92, 75, 88};
```

四个 `int` 对象依次排列，假设每个占 4 字节、首元素地址为 `1000`：

```text
索引         [0]      [1]      [2]      [3]
元素         80       92       75       88
假设地址     1000     1004     1008     1012
```

第 `i` 个元素的位置可以通过**首地址 + i × sizeof(int)** 算出来。这叫**连续存储（Contiguous Storage）**，而链表下一讲会改用节点之间的地址链接。

### 1.2 创建数组与初始化（P03–P05）

```cpp
int a[3] = {1,2,3};
int b[3] = {7};        // {7,0,0}
int c[3]{};           // {0,0,0}
int d[] = {4,5,6};    // 编译器据初始化列表推断长度 3
```

在标准 C++ 中，原生数组的内置长度一般要求是**编译期可确定的常量表达式（Compile-time Constant Expression）**：

```cpp
int n;
cin >> n;
// int a[n]; // 标准 C++ 不允许这样的运行期长度局部数组；部分编译器扩展会接受
vector<int> a(n); // 长度在运行时确定时，优先这样做
```

### 1.3 越界不是“自动报错”（Bounds / Undefined Behavior，P06）

```cpp
int a[3] = {1,2,3};
// a[3] 或 a[-1] 不是合法的数组元素访问
```

**有效索引：** $0\le i<3$。数组越界在 C++ 中不保证抛异常，属于未定义行为（Undefined Behavior）。程序看似输出某个值，也不意味着代码合法。

### 1.4 `sizeof` 是字节数，不是“元素个数”（P07）

```cpp
int a[] = {3,6,9,12};
size_t count = sizeof(a) / sizeof(a[0]); // 4
```

若 `sizeof(int)==4`，`sizeof(a)==16` 字节，因此得到 4 个元素。

> [!danger] 仅当你手中仍是实际数组对象时，才可用这个公式
> 当数组传给形如 `void f(int a[])` 的函数，参数实际调整成指针 `int*`；函数体内 `sizeof(a)` 是指针大小，而非整组数组大小。调用时要单独传长度，或直接使用 `vector` / `std::array`。

### 1.5 数组不能直接使用 `b=a` 复制全部元素（P09）

```cpp
int a[3] = {4,5,6};
int b[3];
// b = a; // 非法：原生数组不能整体赋值
for (int i=0; i<3; ++i) b[i] = a[i];
```

而 `vector<int> b=a;` 会构造出独立存储的序列，这正是使用现代容器的好处之一。

### 1.6 容量（Capacity）与有效使用长度（Used Length）

```cpp
const int CAP = 6;
int a[CAP] = {4,8,12};
int used = 3;
if (used < CAP) a[used++] = 16;
```

实际数组有 6 个位置，程序约定只有前 3 个是当前序列。注意：`int a[6]={4,8,12};` 剩余位置依旧被初始化为 0，只是逻辑上“不属于当前使用的数据”。

---

## 2. LeetCode 1920 · Build Array from Permutation（P11–P12）

原题给出一个 $0$ 到 $n-1$ 的**排列（Permutation）**，每个值恰好出现一次；构造：

$$ans[i]=nums[nums[i]].$$

例如输入 `[0,2,1,5,3,4]`：

| i | nums[i] | nums[nums[i]] | ans[i] |
|---:|---:|---:|---:|
| 0 | 0 | nums[0] | 0 |
| 1 | 2 | nums[2] | 1 |
| 2 | 1 | nums[1] | 2 |
| 3 | 5 | nums[5] | 4 |
| 4 | 3 | nums[3] | 5 |
| 5 | 4 | nums[4] | 3 |

结果 `[0,1,2,4,5,3]`。

```cpp
vector<int> buildArray(vector<int>& nums) {
    int n = static_cast<int>(nums.size());
    vector<int> ans(n);
    for (int i = 0; i < n; ++i) {
        ans[i] = nums[nums[i]];
    }
    return ans;
}
```

**重要**：内层的 `nums[i]` 是**值**，但它又被当作下一次访问的**索引**；若在原数组上直接覆写，后面的访问可能读取到已修改数据。题目有排列约束，确保第二次索引合法。时间 $O(n)$，新数组空间 $O(n)$。

---

## 3. 指针（Pointer）到底存了什么？（P14–P21）⭐⭐

### 3.1 将值、地址、指针变量分开

```cpp
int x = 42;
int* p = &x;
```

```text
变量 x：存放 42 的 int 对象（假设地址是 1000）
表达式 &x：得到 x 的地址，例如 1000
变量 p：自己也是一个对象；其中存储指针值（这里指向 x）
表达式 *p：沿着地址找到 x 本身，结果为 42
```

两次访问的区别：

```cpp
*p = 100; // 改的是被指向的 x
// p = &y; // 改的是指针 p 保存的地址
```

### 3.2 `nullptr`、悬空指针与访问合法性（P17）

```cpp
int* p = nullptr;
// cout << *p; // 非法：空指针不指向对象
```

指针能表示“当前没有对象”，这比非空引用更灵活。但**能够保存任意指针值不等于能够安全解引用**。只有当目标有效且对象仍存活时，`*p` 才合法。

### 3.3 指针 vs 引用（P18）

| | 引用 `int&` | 指针 `int*` |
|---|---|---|
| 如何声明 | `int& r = x;` | `int* p = &x;` |
| 访问 | `r` | `*p` |
| 能换目标？ | 不可改绑 | 可以 `p=&y` |
| 表示无目标？ | 普通有效引用不应为空 | `p=nullptr` |
| 安全前提 | 引用目标存活 | 非空且指向活对象 |

### 3.4 函数参数是指针，也仍然按值传递（P19–P20）

```cpp
void setZero(int* p) {
    if (p != nullptr) *p = 0;
}

int x = 7;
setZero(&x); // 变为 0
```

`setZero` 接收**地址的一份副本**，但通过该地址能访问调用者的 `x`。

下面却不会修改调用者保存的地址：

```cpp
void reset(int* p) { p = nullptr; }
int x = 7;
int* q = &x;
reset(q);
// q 仍然指向 x
```

> [!important] 分清 `p = ...` 与 `*p = ...`
> `p = nullptr` 修改**局部指针本身**；`*p = 0` 修改**指向的对象**。若确实需要函数修改调用者的指针，可使用 `int*&`（指针引用）或通过返回值交回新指针，L6 会见到 `Node*& head`。

### 3.5 三种 `const` 指针的读法（P21）

```cpp
int x = 10, y = 20;
const int* p = &x;       // 可让 p 指向 y，但不能通过 p 修改 *p
int* const q = &x;       // q 不能改指向，允许 *q=30
const int* const r = &x; // 地址与“经由 r 的写入权限”均受限制
```

| 声明 | 改指向？ | 通过此指针修改元素？ |
|---|---|---|
| `const int* p` | ✅ | ❌ |
| `int* const p` | ❌ | ✅ |
| `const int* const p` | ❌ | ❌ |

**读法技巧**：`const` 限制它直接修饰的对象；`const int*` 可以看成“指向 const int 的指针”，`int* const` 是“const 的指针对象”。

---

## 4. 数组退化与指针算术（Array-to-Pointer Conversion，P22–P28）⭐⭐

### 4.1 数组名不是指针变量，但常会转换为指向首元素的指针

```cpp
int a[4] = {10,20,30,40};
int* p = a;             // 在这里 a 转换为 &a[0]
p[2] = 99;             // a[2] 现在是 99
```

数组类型本身含有长度；指针 `p` 只保存位置，不会自动携带数组长度。

```cpp
int sum(const int a[], int n); // 形参类型实际调整为 const int*
int sum(const int* a, int n);  // 在函数参数层面等价
```

### 4.2 `p+1` 不等于地址数值加 1 字节

如果 `p` 指向 `int`，则 `p+1` 指向下一个 `int` 对象；若 `sizeof(int)==4`，地址数值通常加 4 个字节。**步长由所指向类型（Pointee Type）决定。**

```cpp
int a[] = {10,20,30,40};
int* p = a;
p += 2;        // 指向 a[2]
cout << *p;    // 30
cout << p-a;   // 2：差值单位是元素个数，而不是字节
```

### 4.3 尾后指针（One-past Pointer）可以形成，但不能读（P25）

```cpp
int a[4] = {10,20,30,40};
int* first = a;
int* last  = a + 4;
```

- `a` 到 `a+3`：合法的元素位置；
- `a+4`：合法的尾后位置，仅能作为边界等合理用途；
- `*last`：非法；
- `a+5`：不能在这个数组范围内这样形成位置。

这解释了为什么标准算法使用半开区间 `[first,last)`。

### 4.4 **三种自增表达式必考（P28）**

初始：`int a[]={10,20,30}; int* p=a;`。每行独立测试：

| 表达式 | 如何分组 | 得到的值 | 事后变化 |
|---|---|---:|---|
| `*p++` | `*(p++)` | `10` | `p` 移到 `a[1]` |
| `(*p)++` | 先解引用，再后置自增 | `10` | `a[0]` 变成 `11`，`p` 不动 |
| `*++p` | `*(++p)` | `20` | `p` 先移到 `a[1]` |

```text
*p++   重点移动“指针”
(*p)++ 重点增加“数值”
*++p   指针先移动，再读取
```

> [!tip] 学习建议
> 不要一开始就追求把多层 `*`、`++` 压成一句话。先拆成 `++p; cout << *p;` 等易读语句，再分析表达式分组。

### 4.5 `p->member` 的语法（P29）

```cpp
struct Point { int x; int y; };
Point q{3,4};
Point* p = &q;
p->x = 10;     // 等价于 (*p).x = 10
```

`p->x` 不是“改变指针 p”，而是访问指向对象的成员。

### 4.6 字符数组、字符指针与终止零字符（P30）

```cpp
char word[] = "cat";        // 可修改的数组：c a t \0
word[0] = 'b';             // 变成 "bat"

const char* text = "cat";   // 指向字符串字面量中的字符
// text[0] = 'b';           // 非法：不能修改字符串字面量
```

C 字符串函数沿着内存读到 `\0` 才停止；指向不含终止符的缓冲区时若当 C 字符串打印，可能越界读取。

---

## 5. 三道课堂“指针谜题”逐个推演（P31–P33）⭐⭐

### 5.1 题 1：`++p->c` 是谁自增？

```cpp
struct Item { int c; };
Item a[] = {{10},{20},{30}};
Item* p = a + 1;
++p->c;
```

**拆解顺序**：

1. `->` 成员访问的绑定优先级高于前置 `++`；
2. 表达式实际是 `++(p->c)`；
3. `p` 指向 `a[1]`，所以修改 `a[1].c`；
4. 原本是 20，现在是 **21**，指针位置不变。

若将数组重新设为 `{10,20,30}`，改成 `(++p)->c`：指针先从 `a[1]` 移到 `a[2]`，表达式读取 **30**，成员本身没变。

### 5.2 题 2：为什么打印 `abcDE`？

```cpp
char a[20] = "ABCDE";
char b[20] = "abc";
char* p = a;
char* q = b;
p += 3;
strcat(q, p);
printf("%s", q);
```

逐步：

```text
a:  A B C D E \0 ...
             ↑ p+=3 后指向 D，表示从 D 开始的 C 字符串 "DE"
b:  a b c \0 ...
    ↑ q 指向 b 的首字符
strcat(q,p): 将 "DE" 追加到 "abc" 后，变为 "abcDE"
```

最终输出 `abcDE`。注意要包含 `<cstring>` 和 `<cstdio>`；目标数组必须有足够空间容纳新内容与终止符，原题给 `b[20]` 能容纳。

### 5.3 题 3：为什么输出 `5d`？

```cpp
char format[] = "%d%c";
printf(format, (int)sizeof(format), "abcdef"[2] + 1);
```

| 表达式 | 含义 | 结果 |
|---|---|---|
| `sizeof(format)` | `%`、`d`、`%`、`c`、`\0` 共 5 字节 | `5` |
| `"abcdef"[2]` | 索引 2 的字符 | `'c'` |
| `'c'+1` | 按 ASCII 编码加 1（题目假定 ASCII） | 编码 `'d'` |
| `%d%c` | 先打印整数，再打印字符 | `5d` |

**本题不是在转变字符串内容**，而是利用了字符串字面量可按下标访问和 `char` 可参与整数运算。

---

## 6. 对象何时活着？内存生命周期与所有权（P36–P46）⭐⭐⭐

### 6.1 自动、静态和动态存储期（Storage Duration）

| 例子 | 常见存储期 | 何时结束 |
|---|---|---|
| 函数内普通局部变量 | Automatic | 离开其作用域时 |
| `static int calls` | Static | 程序终止时 |
| `new int(7)` | Dynamic | 执行对应 `delete` 时 |
| 局部 `vector<int>` | vector 对象自动存储，元素由它管理 | vector 析构时自动释放所管理的存储 |

课堂讲义用 Stack/Heap 帮助形成直觉，但 **Stack/Heap 是典型实现模型；对象的合法使用取决于 C++ 的生命周期与存储期规则**。

### 6.2 `new` 与 `delete` 必须成对匹配（P39–P41）

```cpp
int* one = new int(42);
cout << *one;
delete one;
one = nullptr;

int n = 5;
int* many = new int[n]{}; // 分配五个 int，值初始化为 0
delete[] many;
many = nullptr;
```

| 分配方式 | 释放方式 |
|---|---|
| `new T(...)` | `delete p` |
| `new T[n]` | `delete[] p` |
| 局部 `T a[n]`（编译期固定 n） | 不用手动 delete |
| `vector<T> v(n)` | vector 自动管理 |

**千万不要**混用 `delete` 和 `delete[]`，也不要对 `new[]` 分配区域中间的地址调用 `delete[]`。

### 6.3 内存泄漏（Memory Leak）是怎么发生的？（P42）

```cpp
void example() {
    int* p = new int(7);
} // p 这个局部变量销毁，但那个动态分配的 int 没被 delete
```

“指针变量消失”和“指针所指对象被释放”是不同事件。如果没有任何可用的拥有者还保存动态分配区域的位置，资源可能无法再被释放，造成**内存泄漏**。

### 6.4 悬空指针（Dangling Pointer）与重复释放（Double Delete，P43）

```cpp
int* p = new int(7);
int* q = p; // 两个指针指向同一块动态分配的 int

delete p;
p = nullptr;
// *q     // 不合法：指向对象已被释放
// delete q; // 不合法：同一分配不能释放两次
```

`p=nullptr` 只改变 `p`，不会自动使别名指针 `q` 也变为 `nullptr`。**多个指针指向同一对象时，谁负责释放？** 这是**所有权（Ownership）**问题。

### 6.5 不要返回局部对象的地址（P44）

```cpp
int* bad() {
    int x = 7;
    return &x;   // 返回后 x 已不存在，地址悬空
}
```

而 `return new int(7);` 虽然不会立刻悬空，但把释放责任交给了调用者；没有明确所有权时很容易泄漏。若只需要整数，**直接 `int makeValue(){return 7;}`**；若需要序列，优先返回 `vector`。

### 6.6 “复制指针”不等于“复制元素”（P45）

```cpp
int* a = new int[3]{2,4,6};
int* b = a;
b[0] = 99; // a[0] 也变成 99：因为 b 与 a 指向相同元素

int* c = new int[3];
for (int i=0; i<3; ++i) c[i] = a[i]; // 独立复制三个值

delete[] a; // 原分配只释放一次，b 不再可用
delete[] c;
```

**浅拷贝（Shallow Copy）**在这里指仅复制地址；**元素复制（Element Copy）**会产生独立的数据。将指针放到 class 里时，这个区别会变得更危险，L7 会继续讨论。

### 6.7 `vector` 为什么更安全？RAII 思想（P46–P50）

**资源获取即初始化（Resource Acquisition Is Initialization, RAII）**：资源与对象生命周期绑定。

```cpp
void f(int n) {
    vector<int> values(n); // 内部空间由 vector 管理
    // 使用 values
} // 离开作用域时，vector 自动清理它管理的资源
```

`vector.data()` 提供已有元素的首地址：

```cpp
vector<int> v{10,20,30};
int* p = v.data();
p[2] = 99; // 修改的是 v[2]
// delete[] p; // 绝对不要：资源属于 vector
```

若 `vector` 重新分配存储，`p` 会失效：

```cpp
int* old = v.data();
auto cap = v.capacity();
v.reserve(cap + 1); // 需求容量超过旧 capacity，触发重分配
// *old; // 旧元素位置不可再使用
old = v.data(); // 要重新获取
```

> [!warning] 最重要的安全边界
> **借来的地址（Borrowed Pointer）不拥有资源。** 不要对 `vector.data()`、局部数组的地址、字符串内部元素地址或其他人管理的对象随意调用 `delete`。

---

## 7. LeetCode 88 · Merge Sorted Array：为何必须从后面放？（P51–P53）⭐⭐

**题意**：`nums1` 前 `m` 个数、`nums2` 前 `n` 个数均已升序，`nums1` 总共预留 `m+n` 个位置；原地将两组数据合并到 `nums1`。

例子：`nums1=[1,4,7,0,0,0], m=3; nums2=[2,5,6], n=3`。

### 7.1 从左向右写有什么风险？

若首先尝试把 `2` 塞在 `nums1[1]`，原来的 `4` 还需要参与排序，就可能被覆盖。虽然可以挪动很多元素，但会更复杂。

### 7.2 关键观察：右端预留的空位可直接放最大值

设：

- `i=m-1` 指向 `nums1` 未合并部分的最后一个值；
- `j=n-1` 指向 `nums2` 未合并部分的最后一个值；
- `k=m+n-1` 指向最终结果当前待写位置。

| 比较 | 写入位置 k | 写完后的 nums1 |
|---|---:|---|
| 7 vs 6 → 取 7 | 5 | `[1,4,7,0,0,7]` |
| 4 vs 6 → 取 6 | 4 | `[1,4,7,0,6,7]` |
| 4 vs 5 → 取 5 | 3 | `[1,4,7,5,6,7]` |
| 4 vs 2 → 取 4 | 2 | `[1,4,4,5,6,7]` |
| 1 vs 2 → 取 2 | 1 | `[1,2,4,5,6,7]` |

### 7.3 正确 C++ 代码

```cpp
class Solution {
public:
    void merge(vector<int>& nums1, int m,
               vector<int>& nums2, int n) {
        int i = m - 1;
        int j = n - 1;
        int k = m + n - 1;
        while (j >= 0) {
            if (i >= 0 && nums1[i] > nums2[j]) {
                nums1[k--] = nums1[i--];
            } else {
                nums1[k--] = nums2[j--];
            }
        }
    }
};
```

**重点解释三个边界**：

1. 必须是 `i >= 0`，不是 `i > 0`，否则忽略下标 0。
2. 为什么 `while(j>=0)` 就够？当 `nums2` 全部写完，剩下的 `nums1` 本来已经处于最终正确位置。
3. `m=0` 时 `i=-1`：靠 `i>=0` 短路保护访问，直接写 `nums2`。

**复杂度**：时间 $O(m+n)$；额外空间 $O(1)$。

---

## 8. 多维数组并不是“很多个随便放的指针”（P54–P62）⭐⭐⭐

### 8.1 `int a[2][3]` 的真实类型是什么？

```cpp
int a[2][3] = {{1,2,3},{4,5,6}};
```

`a` 是长度为 2 的**数组**；其每个元素又是一个 `int[3]` 行数组。

```text
第一行 a[0] ：[1][2][3]
第二行 a[1] ：[4][5][6]
连续的元素存储次序：1,2,3,4,5,6
```

假设每个 `int` 4 字节，`a[0][0]` 从 1000 开始：

$$\operatorname{addr}(a[i][j])=1000+(i\times3+j)\times4.$$

因此 `a[1][2]` 的假设地址是 `1000+5*4=1020`，值为 `6`。

### 8.2 指向“整行”和指向“一个整数”的指针步长不一样（P56）

```cpp
int (*row)[3] = a; // 指向 int[3] 的指针
int* element = a[0]; // 指向第一个 int 的指针
```

| 表达式 | 意义 | 步长（假设 int 4 字节） |
|---|---|---|
| `row + 1` | 下一整行 | 3×4=12 字节 |
| `element + 1` | 下一个 int | 4 字节 |

**括号不可省略**：`int (*row)[3]` 是指向数组的指针；`int* row[3]` 则是含 3 个指针的数组！

### 8.3 双层解引用如何得到 `a[i][j]`（P60）

$$\boxed{a[i][j]\;\equiv\;*(*(a+i)+j)}$$

以 `a[1][2]` 为例：

1. `a+1`：定位到第 2 行；
2. `*(a+1)`：取得第 2 行数组，在适用表达式中退化为该行首元素位置；
3. `*(a+1)+2`：定位该行第 3 个元素；
4. `*(*(a+1)+2)`：读出 `6`。

### 8.4 课堂强制类型转换陷阱（P57–P58）⭐

**情形 A：**

```cpp
int a[6] = {1,2,3,4,5,6};
int* p = a;
int (*row)[3] = (int (*)[3])p;
// ++row; // 不能假定有效：实际没有 int[3] 的行数组对象
```

强转只改变“指针被解释为什么类型”，不会神奇地把 `int[6]` 转换成两个真实存在的 `int[3]` 行对象。讲义指出这样的 `++row` 属于未定义行为。

**情形 B：**

```cpp
int a[2][3] = {{1,2,3},{4,5,6}};
int* p = (int*)a;
int (*row)[3] = (int (*)[3])p;
++row;
cout << (*row)[0]; // 4；此例往返恢复的是来自行数组指针的位置
```

这个演示建立在实际数组本来就包含 **`int[3]` 行对象**的前提下。不要把各种任意强转都当成安全的泛用方法。写真实程序优先保留正确的数组指针类型：`int (*row)[3]=a;`。

### 8.5 多维数组的推广（P59）

```cpp
int a[2][3][4] = {};
int (*plane)[3][4] = a;    // +1 跨过 12 个 int
int (*row)[4]     = a[0]; // +1 跨过 4 个 int
int* element      = a[0][0]; // +1 跨过 1 个 int
```

结论：**指针加一，移动一个“所指向类型的对象”**，不一定是一个最内层元素。

### 8.6 多维 vector 不等于规则二维原生数组（P62）

```cpp
vector<vector<int>> v{{1,2,3},{4,5}};
v[1].push_back(6);
```

每一行 `vector<int>` 是独立容器，行内元素连续，但**不保证不同行的元素在同一块连续区域紧挨着**。可以有不同长度的行；与 `int a[2][3]` 固定列数不同。

---

## 9. LeetCode 189 · Rotate Array（P63–P66）⭐⭐

**题意**：数组向右循环移动 `k` 个位置。例：`[1,2,3,4,5,6,7]`，`k=3` → `[5,6,7,1,2,3,4]`。

### 9.1 第一步一定归一化 `k`

数组长度 `n`，移动 `n` 次等于不动，所以：

```cpp
if (nums.empty()) return; // n=0 时禁止 k %= n
k %= nums.size();
```

### 9.2 解法 A：额外数组，利用模运算定位（P64）

原下标 `i` 的元素移动到：

$$newIndex=(i+k)\bmod n.$$

```cpp
void rotateExtra(vector<int>& nums, int k) {
    int n = static_cast<int>(nums.size());
    if (n == 0) return;
    k %= n;
    vector<int> ans(n);
    for (int i = 0; i < n; ++i) {
        ans[(i + k) % n] = nums[i];
    }
    nums = ans;
}
```

时间 $O(n)$，额外空间 $O(n)$。**必须先从旧序列完整读取**，不要一边从 `nums[i]` 读一边在 `nums` 的其他位置覆写，可能破坏尚未处理的原值。

### 9.3 解法 B：三次反转（Three Reversals，P65）⭐

将原序列划成两段：

```text
A = [1 2 3 4]  （前 n-k 个）
B = [5 6 7]    （后 k 个）
目标：B A
```

反转三次：

```text
原序列：      [1 2 3 4 5 6 7]
整体反转：    [7 6 5 4 3 2 1]
前 k 个反转： [5 6 7 4 3 2 1]
后 n-k 反转：[5 6 7 1 2 3 4]
```

```cpp
#include <algorithm>
void rotate(vector<int>& nums, int k) {
    int n = static_cast<int>(nums.size());
    if (n == 0) return;
    k %= n;
    reverse(nums.begin(), nums.end());
    reverse(nums.begin(), nums.begin() + k);
    reverse(nums.begin() + k, nums.end());
}
```

**为什么正确？** 整体反转使块顺序从 `AB` 变成 `reverse(B)reverse(A)`；分别把这两块再反转一次，恰好恢复块内部顺序，得到 `BA`。

**复杂度**：时间 $O(n)$，额外空间 $O(1)$；测试 `k=0`、`k=n`、`k>n`、`n=1`、空数组。

---

## 10. 从 L5 看 L6：为什么链表不是数组？（P67）

```cpp
struct Node {
    int value;
    Node* next;
};
```

单个节点的 `next` 保存另一个节点的地址。**重要区别**：

```text
数组：   [10][20][30]          地址通常连续，可按下标跳转
链表：   [10|*] → [20|*] → [30|null]   节点可以分散在内存各处
```

因此 `p++` 只会尝试移动到下一个**连续 `Node` 对象位置**，不是沿链表前进；链表应该 `p=p->next`。这正是指针基础与下一讲连接的地方。

---

## 11. 复习测试（展开后看解析）

**Q1** `sizeof(a)/sizeof(a[0])` 为什么不能用来求 `void f(int a[])` 的参数长度？
<details><summary>答案</summary>函数中的 `a` 参数实际是 `int*`，`sizeof(a)` 测的是指针对象大小；数组长度信息没有一并传入。</details>

**Q2** 初始 `p=a`，`*p++` 与 `(*p)++` 的区别？
<details><summary>答案</summary>`*p++` 等于 `*(p++)`，前进指针；`(*p)++` 给当前位置的整数加 1，指针不移动。</details>

**Q3** `delete p; p=nullptr;` 后为什么 `q` 仍危险？
<details><summary>答案</summary>`q` 只是原地址的另一份副本，不会被 `p=nullptr` 更新，所指对象已结束生命周期。</details>

**Q4** `int (*row)[3]` 和 `int* row[3]` 哪个指向一整行？
<details><summary>答案</summary>前者是“指向 int[3] 的指针”；后者是“有 3 个元素的 int* 数组”。</details>

**Q5** Merge Sorted Array 中为什么 `while(j>=0)` 而不是必须同时 `i>=0`？
<details><summary>答案</summary>`nums2` 全部写完之后，`nums1` 剩余元素本来就处在正确位置；但 `nums2` 如果还没写完，必须继续写。</details>

**Q6** 右旋 7 个元素 `k=10` 应该转换成多少步？
<details><summary>答案</summary>`10%7=3` 步；`k=7` 则转换成 0 步。</details>

---

## 12. 核心英文术语 + 最后 10 分钟复盘

| English | 中文 | 一句话记忆 |
|---|---|---|
| Raw Array | 原生数组 | 固定长度、连续存储 |
| Array Bound | 数组边界 | 越界是 UB |
| `sizeof` | 字节大小运算符 | 不自动表示元素个数 |
| Pointer / Pointee | 指针 / 被指向对象 | 地址与对象不要混淆 |
| Address-of / Dereference | 取地址 / 解引用 | `&x` / `*p` |
| Pointer Arithmetic | 指针算术 | 移动一项所指类型的对象 |
| One-past Pointer | 尾后指针 | 可以比较，不能读取 |
| Array-to-Pointer Conversion | 数组到指针转换 | 不附带长度 |
| Storage Duration | 存储期 | 自动、静态、动态 |
| Object Lifetime | 对象生命周期 | 对象是否还活着 |
| Memory Leak | 内存泄漏 | 资源失去有效释放途径 |
| Dangling Pointer | 悬空指针 | 仍保存地址，目标已无效 |
| Double Delete | 重复释放 | 同一分配释放两次 |
| Ownership / Borrowing | 所有权 / 借用 | 谁负责释放资源 |
| RAII | 资源获取即初始化 | 用对象生命周期管理资源 |
| Reallocation | 重新分配 | vector 地址可失效 |
| Row Pointer | 行指针 | `int (*row)[3]` |
| In-place Algorithm | 原地算法 | 在既有存储中操作 |

> [!success] 本讲五条硬规则
> 1. **形成地址**不等于**能解引用地址**。
> 2. **复制指针**不等于**复制对象**。
> 3. `new` 必须有清楚的所有者与正确匹配的释放；一般存储优先使用 `vector`。
> 4. 多维数组中“指针指向什么类型”决定 `+1` 的跨度。
> 5. C++ 的未定义行为不能靠“我运行时看起来没问题”证明合法。

**下一讲**：[[CSC3200_Lecture06_Linked_Lists_中文详解|L06 · Linked Lists]] 将把这些地址和生命周期规则真正应用到节点插入、删除、反转与成环结构。
