---
title: "CSC3200 · L04｜Functions, References and Iterators：函数接口与泛型算法"
course: CSC3200
lecture: 4
source: lecture-04-functions-references-iterators-student.pdf
aliases: ["CSC3200 L4", "Functions References Iterators"]
tags: [CSC3200, C++, 函数, 引用, 迭代器, Comparator, LeetCode]
---

# L04 · Functions, References and Iterators｜从函数设计到可复用算法

> [!abstract] 本讲核心
> **函数接口表达“是否复制、能否修改”；迭代器（Iterator）表达“一个位置”；标准算法（Algorithm）表达“在一段范围上做什么”。** 看似许多零散语法，本质上都在解决如何正确、通用、低成本地操作数据。

> [!info] 阅读方法
> 讲义 **58 页**。按 `Pxx` 对照原 PDF。建议打开代码编辑器，亲手修改 `const`、`&`、`begin/end` 试试哪些代码会编译失败，再对照解释。

## 知识地图

| 核心主题 | 你会学会 | 页码 |
|---|---|---|
| 函数接口 | 定义、声明、重载、默认参数、作用域 | P02–P10 |
| 引用与生命周期 | 值传递、引用传递、`const&` | P11–P20 |
| 题目 680 | 双指针 + 一次删除机会 | P21–P23 |
| 迭代器与区间 | `begin/end`、`[first,last)`、查找/排序 | P26–P40 |
| 谓词和比较器 | `find_if`、自定义排序、严格弱序 | P41–P47 |
| 修改容器 | `insert/erase`、失效、边遍历边删除 | P48–P51 |
| 题目 1356 | 位数统计 + 双关键字排序 | P52–P55 |

---

## 1. 函数（Function）是“输入 → 计算 → 输出”的契约（P02–P08）

### 1.1 三个重要部分

```cpp
int square(int x) {        // ① 返回类型 ② 函数名 ③ 形参
    int answer = x * x;   // 函数体、局部变量
    return answer;        // 返回值
}

int main() {
    int y = square(5);    // 实参：5，返回：25
}
```

- **Parameter（形参）**：函数定义处的变量，如 `int x`。
- **Argument（实参）**：调用时交给函数的表达式，如 `5`。
- **Return Value（返回值）**：被 `return` 交回调用者的结果。

### 1.2 函数可以先声明、后定义（Declaration vs Definition，P04）

```cpp
int square(int x); // 声明：告诉编译器接口

int main() {
    return square(3);
}

int square(int x) { return x * x; } // 定义：提供实现
```

声明通常放头文件，定义放实现位置。若函数调用发生在编译器尚不知道其声明之时，会出错。

### 1.3 `void`、重载与默认参数

```cpp
void printHello() { cout << "hello\n"; } // 没有返回数值

int twice(int x) { return x * 2; }
double twice(double x) { return x * 2; } // Overloading：形参类型不同

int shifted(int x, int step = 1) {
    return x + step;
}
// shifted(5) == 6; shifted(5,3) == 8
```

**重载（Overloading）**依据函数名和参数列表区分，不是只靠返回类型；**默认参数（Default Argument）**让调用者省略末尾有默认值的参数。

### 1.4 作用域（Scope）让同名变量不互相影响（P06）

```cpp
int nextValue(int x) {
    int result = x + 1;
    return result;
}

int main() {
    int result = 100;
    int answer = nextValue(5);  // answer=6，main 的 result 仍为 100
}
```

函数里的 `result` 与 `main` 里的 `result` 属于不同的局部作用域；**同名不代表同一内存对象**。

---

## 2. 值传递还是引用传递？（Pass by Value vs Reference，P09–P19）⭐⭐

### 2.1 值传递会产生一个独立的形参对象

```cpp
void increment(int x) {
    ++x;
}
int n = 5;
increment(n); // n 仍然是 5
```

从调用者的视角：

```text
调用前：调用者 n = 5
调用时：形参   x = 5（独立副本）
函数内：形参   x = 6
返回后：调用者 n = 5（未受影响）
```

### 2.2 `int&` 引用是同一对象的另一个名字（Reference / Alias）

```cpp
void increment(int& x) { ++x; }
int n = 5;
increment(n);  // n 变成 6
```

`x` 是实参 `n` 的**别名（Alias）**，不是复制出另一份 `int`。声明时的 `&` 与 `L5` 中对变量取地址的 `&` 是两类不同语法上下文。

### 2.3 引用绑定之后不能“改绑”到另一个变量（P12）

```cpp
int a = 5, b = 9;
int& r = a;
r = b; // 将 b 的值 9 赋给 a；r 仍引用 a！
```

引用通常在初始化时完成绑定；`r=b` 不是“把引用挪过去”。这点非常重要。

### 2.4 哪些对象能够绑定到 `int&`？（P14）

假设存在 `void squareInPlace(int& x) { x *= x; }`：

| 调用 | 合法？ | 为什么 |
|---|---|---|
| `squareInPlace(n)` | ✅ | n 是可修改的 int 对象 |
| `squareInPlace(v[0])` | ✅ | 合法的 vector 元素也是 int 对象 |
| `squareInPlace(5)` | ❌ | 字面量不是可修改左值 |
| `squareInPlace(n+1)` | ❌ | 运算生成临时值，无法给非 const `int&` |
| `squareInPlace(fixed)`，`fixed` 为 const int | ❌ | 不能透过非 const 引用修改 const 对象 |

**左值（Lvalue）**可粗略理解为具有身份、可定位的对象表达式，但不是每个左值都可修改；这只是本讲的入门直觉。

### 2.5 `const T&` 是“共享对象，但不允许通过这个接口修改”（P15–P17）

```cpp
int countPositive(const vector<int>& values) {
    int count = 0;
    for (int x : values) {
        if (x > 0) ++count;
    }
    return count;
}
```

这比 `vector<int> values` 更适合**只读的大容器**：

- 不会复制整份 `vector`；
- 函数不能通过 `values` 修改其元素；
- 调用者知道这是一个只读视图。

| 形参形式 | 复制整份 vector？ | 通过形参修改原对象？ | 使用情景 |
|---|---|---|---|
| `int x` | 只复制一个值 | 否 | 小标量参数 |
| `vector<int> v` | 是 | 否 | 函数需要独立副本 |
| `vector<int>& v` | 否 | 是 | 函数要原地更改 |
| `const vector<int>& v` | 否 | 否 | 函数只读大量数据 |

### 2.6 返回局部对象的“值”与“引用”完全不同（Object Lifetime，P18）

```cpp
vector<int> makeValues() {
    vector<int> v{1, 2, 3};
    return v; // 正确：调用者收到有效的 vector 值；可能消除复制
}
```

```cpp
int& badResult() {
    int x = 5;
    return x; // 错误设计：函数返回后局部 x 生命周期结束
}
```

**悬空引用（Dangling Reference）**会引用一个已经结束生命周期的对象，随后使用它会产生未定义行为。把 `&` 当成“总能节省复制的神器”是典型误区：正确性先于性能。

### 2.7 Range-based for 的 `auto`、`auto&`、`const auto&`（P19）

```cpp
vector<int> v{1,2,3};
for (auto x : v) x *= 2;        // 只改副本
for (auto& x : v) x *= 2;       // 改真正的元素
for (const auto& x : v) cout << x; // 只读，不复制元素
```

---

## 3. LeetCode 680 · Valid Palindrome II（P21–P23）⭐⭐

**题意**：最多删除一个字符，能否让字符串成为回文？

| 输入 | 答案 | 原因 |
|---|---|---|
| `"aba"` | true | 删除 0 个就满足（**at most**） |
| `"abca"` | true | 删 b 或 c 皆可 |
| `"abc"` | false | 删除 1 个也无法对称 |

### 3.1 第一步：没有删除资格时如何检测回文？

用两个指针（**Two Pointers**）：`left` 从左开始，`right` 从右开始，每次比较一对字符，相等则向中间推进。

```cpp
bool isPalindromeRange(const string& s, int left, int right) {
    while (left < right) {
        if (s[left] != s[right]) return false;
        ++left;
        --right;
    }
    return true;
}
```

### 3.2 第二步：遇到第一对不同字符怎么办？

`"abca"`：

```text
a  b  c  a
^        ^   相等 → 向中间移动
   ^  ^      b 与 c 不相等
```

如果只能删一个字符，**必须删掉这对冲突字符中的一个**：

- 方案 A：删左边 `b`，检查余下 `[left+1, right]`；
- 方案 B：删右边 `c`，检查 `[left, right-1]`。

后续任何位置都不能再删除字符，所以调用严格的回文判断函数。

### 3.3 完整 C++ 解法

```cpp
class Solution {
    bool check(const string& s, int l, int r) {
        while (l < r) {
            if (s[l] != s[r]) return false;
            ++l; --r;
        }
        return true;
    }
public:
    bool validPalindrome(string s) {
        int l = 0, r = static_cast<int>(s.size()) - 1;
        while (l < r) {
            if (s[l] != s[r]) {
                return check(s, l + 1, r) || check(s, l, r - 1);
            }
            ++l; --r;
        }
        return true;
    }
};
```

**复杂度**：主循环最多 $O(n)$，冲突时最多执行两次 $O(n)$ 检查，总时间 $O(n)$；空间 $O(1)$（不包含参数 `string s` 按题目接口接收时可能产生的复制）。

> [!warning] 关键易错
> 1. **“最多一个”允许 0 次删除**。
> 2. 检查剩余区间的 helper **不允许再次删除**。
> 3. helper 用 `const string&`，避免每次复制整个字符串。
> 4. 索引区间是**闭区间** `[l,r]`，`while(l<r)` 避免访问过头。

---

## 4. 迭代器（Iterator）究竟是什么？（P26–P32）⭐⭐

### 4.1 把“值”和“位置”分开

设 `vector<int> v{8,3,5}`：

```text
位置： begin()     begin()+1    begin()+2     end()
元素：    8           3            5           [不含元素]
```

一个迭代器表示一个容器中的**位置（Position）**。对有效元素迭代器写 `*it` 得到当前元素：

```cpp
auto it = v.begin();
cout << *it; // 8
++it;
cout << *it; // 3
```

`v.end()` 是**尾后位置（Past-the-end Iterator）**，能用于比较、作为区间终点，但**不能解引用**。

### 4.2 标准的半开区间 `[first,last)`（P34）

**包含 first，不包含 last**。

```cpp
vector<int> v{9,4,1,7,8};
sort(v.begin() + 1, v.begin() + 4);
// 排序的是下标 1、2、3 → {9,1,4,7,8}
```

半开区间的三个好处：

1. `first==last` 自然表示空区间；
2. 对随机访问迭代器，长度是 `last-first`；
3. 相邻区间 `[a,b)` 和 `[b,c)` 不重叠、无空隙。

### 4.3 `std::find` 返回“位置”，不是“下标”，也不是“布尔值”（P30–P31）

```cpp
#include <algorithm>
auto it = find(v.begin(), v.end(), 3);
if (it != v.end()) cout << *it;
```

如果找不到，`it==v.end()`。千万不要写 `*v.end()`。

| 查找接口 | 成功返回 | 失败返回 |
|---|---|---|
| `string::find("na")` | 数字下标 | `string::npos` |
| `std::find(first,last,x)` | 迭代器 | `last` |

**vector 没有 `v.find(...)` 这样的成员函数**；使用 `<algorithm>` 中的 `std::find`。

### 4.4 普通数组也能使用算法（P32）

```cpp
int a[] = {7, 2, 9};
auto it = find(a, a + 3, 2);
if (it != a + 3) cout << *it;
```

这说明算法依赖的是一段“可遍历区间”，不一定是 `vector` 的具体类型。

---

## 5. 必会的范围算法与迭代器变体（P33–P40）

| 调用 | 结果 | 注意 |
|---|---|---|
| `sort(first,last)` | 升序，原地修改 | 默认 $O(n\log n)$ 时间 |
| `reverse(first,last)` | 原地反转 | $O(n)$ |
| `find(first,last,value)` | 匹配元素位置/last | 对线性序列 $O(n)$ |
| `count(first,last,value)` | 匹配数量 | $O(n)$ |
| `accumulate(first,last,0LL)` | 求和，初值 `long long` | 需 `<numeric>` |
| `find_if(first,last,pred)` | 第一个满足条件的位置 | 谓词在后面讲 |

### 5.1 用 `0LL` 作为累加初值为何重要？

```cpp
vector<int> v{1000000000,1000000000,1000000000};
long long s = accumulate(v.begin(), v.end(), 0LL); // 3000000000
```

`accumulate` 的**累计器类型取决于初始值**。如果写成 `0`，累加过程可能使用 `int` 而溢出，最后赋给 `long long` 也救不了。

### 5.2 哪些迭代器可以 `it+2`？（P36）

`vector` 和 `string` 的迭代器支持**随机访问（Random Access）**：`it+2`、`last-first`。但不是所有容器的迭代器都支持这种算术操作。例如链表迭代器不能随便加 2；只能反复前进。

### 5.3 反向迭代器（Reverse Iterator，P38–P39）

```cpp
vector<int> v{8,3,5};
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    cout << *it << ' '; // 5 3 8
}
```

不要把 `rbegin` 理解为 `begin` 减 1；它是另一套在“反向视角”下前进的迭代器接口。`++it` 会沿反向遍历方向移动。

### 5.4 两种 const 别搞混（P40）

```cpp
vector<int> v{8,3,5};
auto it = v.cbegin(); // 可以 ++it，不能通过 *it 修改元素
const auto pos = v.begin(); // 不能 ++pos，但 *pos 可以写入（若 v 非 const）
```

**`const_iterator` 是“元素只读”**，`const iterator variable` 是“迭代器这个位置变量不可更改”。二者约束不同。

---

## 6. 谓词、比较器和严格弱序（P41–P47）⭐⭐

### 6.1 谓词（Predicate）是返回 `bool` 的判断函数

```cpp
bool isVowel(char c) {
    return c=='a'||c=='e'||c=='i'||c=='o'||c=='u';
}

string flower = "rose";
auto it = find_if(flower.begin(), flower.end(), isVowel);
if (it != flower.end()) *it = 'i'; // "rise"
```

注意：传 `isVowel` 表示将函数作为条件交给算法；写 `isVowel('o')` 则是**立即调用**它，得到一个 `bool`，不能代替 `find_if` 所需的函数对象。

### 6.2 LeetCode 242 · Valid Anagram（P41–P42）

两个字符串是否包含相同的字符及次数？

```cpp
bool isAnagram(string s, string t) {
    if (s.size() != t.size()) return false;
    sort(s.begin(), s.end());
    sort(t.begin(), t.end());
    return s == t;
}
```

例如 `"listen"→"eilnst"`、`"silent"→"eilnst"`，相同；`"aab"` 与 `"abb"` 不相同。时间 $O(n\log n)$，排序 `string` 副本会修改副本而不是原调用者的对象。

**迁移**：若只包含小写英文字母，也可用长度为 26 的频次表计数；这是 $O(n)$ 解法，但并非本讲排序版的重点。

### 6.3 自定义排序（Custom Comparator）

```cpp
bool higherFirst(int a, int b) { return a > b; }
vector<int> scores{70,90,80};
sort(scores.begin(), scores.end(), higherFirst); // {90,80,70}
```

比较器 `comp(a,b)` 的语义：**a 是否应该排在 b 前面？** 不是“a 是否比 b 大等于”，也不是“交换这两者吗”。

### 6.4 `<=` 不能直接作为排序比较器（P45–P47）

`std::sort` 要求比较关系满足**严格弱序（Strict Weak Ordering）**，入门必须记住：

1. `comp(a,a)` 为 `false`；
2. 如果 `comp(a,b)` 为真，则 `comp(b,a)` 为假；
3. 次序具有传递性；
4. 被视为相等（互相都不排在对方前面）的元素，等价关系也要一致。

`return a<=b` 让相等项也“排在自己前面”，违反条件，可能引发未定义行为。**升序写 `<`，降序写 `>`**。

### 6.5 结构体的双关键字排序（P46）

```cpp
struct Student { string name; int score; };
bool higherScore(const Student& a, const Student& b) {
    if (a.score != b.score) return a.score > b.score;
    return a.name < b.name;
}
```

先按分数降序；分数相同再按名字升序。`const Student&` 避免排序期间无谓复制，还阻止在比较器里改动记录。

---

## 7. 容器修改会让位置失效（Iterator Invalidation，P48–P51）⭐

### 7.1 `insert` 是“在指定位置之前插入”

```cpp
vector<int> v{10,20,30};
v.insert(v.begin()+1, 15); // {10,15,20,30}
```

`erase` 返回**删除位置的后一个有效位置**（可能是 `end()`）：

```cpp
auto it = v.erase(v.begin()+2); // 删除 20，v={10,15,30}
// it 指向 30
```

### 7.2 为什么修改后不能继续使用旧 iterator？

```cpp
vector<int> v{10,20};
auto it = v.begin();
v.push_back(30); // 可能重新分配整块内存
// cout << *it;  // 不可假定旧 it 仍有效
it = v.begin(); // 重新获取当前位置
```

扩容发生时，所有旧位置、指针和引用都可能失效；即使没扩容，追加也会使旧 `end()` 失效。修改前要检查相关容器 API 的失效规则。

### 7.3 在循环中删除多个目标元素的标准模式（P51）

```cpp
vector<int> v{3,2,3,3,4};
auto it = v.begin();
while (it != v.end()) {
    if (*it == 3) it = v.erase(it); // 删除后返回下一个有效位置
    else ++it;
}
// v = {2,4}
```

**不能在 `erase` 后无条件再 `++it`**：这会跳过紧跟的元素，也可能使 `end()` 被错误递增。此逐个删除方法的最坏时间可能是 $O(n^2)$，因为 `vector` 中间删除需要搬移后续元素。

---

## 8. LeetCode 1356 · Sort Integers by the Number of 1 Bits（P52–P55）⭐⭐

**题意**：按二进制中 `1` 的数量从小到大排序；数量相同则按整数从小到大。

输入 `[3,8,5,1,7,2]`：

| 数 | 二进制 | 1 的数量 | 分组 |
|---:|---|---:|---|
| 3 | `11` | 2 | 第二组 |
| 8 | `1000` | 1 | 第一组 |
| 5 | `101` | 2 | 第二组 |
| 1 | `1` | 1 | 第一组 |
| 7 | `111` | 3 | 第三组 |
| 2 | `10` | 1 | 第一组 |

结果：`[1,2,8,3,5,7]`。

### 8.1 第一步：数二进制 1

```cpp
int countOnes(int x) { // 题目给定非负整数
    int count = 0;
    while (x > 0) {
        count += x % 2;
        x /= 2;
    }
    return count;
}
```

例如 `x=5`：`5%2=1`、`2%2=0`、`1%2=1`，得到 2。`x=0` 时循环不进入，正确返回 0。

### 8.2 第二步：写一个遵守“主关键字→次关键字”的比较器

```cpp
bool comesBefore(int a, int b) {
    int ca = countOnes(a), cb = countOnes(b);
    if (ca != cb) return ca < cb;
    return a < b;
}
```

**课堂测试**：

- `comp(8,3)`：位数 1 vs 2 → `true`；
- `comp(5,3)`：位数都 2，但 `5<3` 假 → `false`；
- `comp(3,3)`：两个关键字均相等 → `false`。

### 8.3 第三步：传给 `sort`

```cpp
vector<int> sortByBits(vector<int>& arr) {
    sort(arr.begin(), arr.end(), comesBefore);
    return arr;
}
```

也可以写 **Lambda Expression（Lambda 表达式）**：

```cpp
sort(arr.begin(), arr.end(), [](int a, int b) {
    int ca = countOnes(a), cb = countOnes(b);
    if (ca != cb) return ca < cb;
    return a < b;
});
```

`[]` 是**捕获列表（Capture List）**：这里不需要捕获外部局部变量。排序复杂度大致是 $O(n\log n\cdot\log M)$，其中 $M$ 为值的最大大小，因每次比较要数二进制位；空间与排序实现、返回值有关。

---

## 9. 知识整合：四个概念总被一起考

| 你看到的代码 | 先问什么 | 关键结论 |
|---|---|---|
| `vector<int> v` 参数 | 是否要复制？ | 值传递复制整份容器 |
| `vector<int>& v` | 能否修改原容器？ | 可以 |
| `const vector<int>& v` | 能否避免复制又保持只读？ | 可以 |
| `auto it=v.end()` | 是否能 `*it`？ | 不能，尾后位置 |
| `sort(first,last)` | 范围包含哪几个元素？ | `[first,last)` |
| `erase(it)` | 迭代器如何继续？ | 使用返回值 |
| `comp(a,b)` | 相等时返回什么？ | 必须为 false |
| `return x` / `return x&` | 局部对象会活到什么时候？ | 局部引用不能返回给调用方长期使用 |

### 自测题（点击展开）

**Q1：** 为什么 `const vector<int>& v` 更适合作为“不修改数组的求和函数”形参？
<details><summary>答案</summary>
不会复制整份容器；禁止经由该接口修改元素；表达只读意图。</details>

**Q2：** `sort(v.begin()+2, v.begin()+5)` 影响哪些下标？
<details><summary>答案</summary>
仅下标 `2,3,4`，不包含 `5`。</details>

**Q3：** `std::find` 未找到目标后 `*it` 会怎样？
<details><summary>答案</summary>
未找到时返回 `last`；若这是 `end()`，解引用不合法。必须先检查 `it != last`。</details>

**Q4：** 为什么 `return a<=b` 不适合传给 `std::sort`？
<details><summary>答案</summary>
相等时返回 true，违反 `comp(a,a)==false` 的严格弱序要求。</details>

**Q5：** 为何删除 `vector` 元素时应该使用 `it=erase(it)`？
<details><summary>答案</summary>
`erase` 使被删除位置及其后的有关迭代器失效，但返回指向后继的新有效位置；避免跳过元素或访问失效迭代器。</details>

---

## 10. 英文术语与十分钟复盘

| English | 中文 | 关注点 |
|---|---|---|
| Declaration / Definition | 声明 / 定义 | 接口 vs 实现 |
| Parameter / Argument | 形参 / 实参 | 声明位置 vs 调用位置 |
| Pass by Value | 值传递 | 复制一份形参 |
| Pass by Reference | 引用传递 | 原对象的别名 |
| `const Reference` | 常量引用 | 可避免复制并限制修改 |
| Object Lifetime | 对象生命周期 | 防止返回悬空引用 |
| Iterator | 迭代器 | 指向容器中一个位置 |
| Past-the-end | 尾后位置 | `end()` 不可解引用 |
| Half-open Range | 半开区间 | `[first,last)` |
| Reverse Iterator | 反向迭代器 | `rbegin` 到 `rend` |
| Predicate | 谓词 | 布尔判断函数 |
| Comparator | 比较器 | `comp(a,b)` 决定相对次序 |
| Strict Weak Ordering | 严格弱序 | `sort` 的合法比较关系 |
| Iterator Invalidation | 迭代器失效 | 容器结构修改后的风险 |
| Lambda Expression | Lambda 表达式 | 就地传入简短函数逻辑 |

> [!success] 本讲最终结论
> **函数的参数类型表达所有权和修改意图；算法通过迭代器描述的范围工作；修改容器后要主动确认旧位置是否有效。**

**下一讲**：[[L05_Arrays_Pointers_Memory_中文精讲|L05 · Arrays, Pointers and Memory]] 会让你理解迭代器背后的地址、数组布局与动态内存。
