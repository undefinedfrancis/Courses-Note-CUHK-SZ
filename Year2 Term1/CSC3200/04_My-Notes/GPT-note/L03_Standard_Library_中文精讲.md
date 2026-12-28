---
title: "CSC3200 · L03｜Standard Library：输入输出、string 与 vector"
course: CSC3200
lecture: 3
source: lecture-03-standard-library-student.pdf
aliases: ["CSC3200 L3", "Standard Library"]
tags: [CSC3200, C++, STL, string, vector, I-O, LeetCode]
---

# L03 · Standard Library｜从输入文本到可用的数据结构

> [!abstract] 本讲主线
> **流（Stream）负责把字符解释成值，`string` 负责保存与操作文本，`vector` 负责保存与增长序列。** 每次调用标准库 API，都要搞清楚它修改了什么、返回什么、有没有边界条件，以及是否会分配新内存。

> [!info] 阅读说明
> 对应 **Lecture 3（60 页）**。`Pxx` 是原 PDF 页码。我们以 **C++17/20** 为背景解释，示例优先采用标准头文件（不要依赖竞赛常见的 `bits/stdc++.h`）。

## 本讲地图

| 主题 | 关键疑问 | 页码 |
|---|---|---|
| 标准库与流 | `cin >>` 和 `getline` 为什么得到不同结果？ | P02–P17 |
| 字符串 | 位置、字符、子串如何操作？ | P19–P36 |
| `vector` | 为什么 `reserve` 不等于创建元素？ | P38–P49 |
| 扩容 | 为什么 `push_back` 通常高效，却偶尔代价大？ | P50–P55 |
| 题目 | 434、1768、66、415 | P28, P35, P45, P56 |

---

## 1. 标准库（Standard Library）是什么？（P02–P04）

与其每次自己写文本处理和数组扩容代码，不如使用被广泛测试过的库组件。

| 头文件（Header） | 常见组件 | 学习时记住 |
|---|---|---|
| `<iostream>` | `std::cin`, `std::cout`, `std::cerr` | 标准输入、输出与错误输出 |
| `<iomanip>` | `std::fixed`, `std::setprecision` | 格式化输出 |
| `<string>` | `std::string`, `std::to_string` | 字符串 |
| `<vector>` | `std::vector<T>` | 动态数组 |
| `<sstream>` | `std::istringstream` | 从字符串解析数据 |
| `<algorithm>` | `std::sort`, `std::reverse` 等 | 通用算法，L4 会深入 |
| `<cstring>` | `std::strlen`, `std::strcat` | C 字符串操作 |

`std::` 是**命名空间（Namespace）**限定：`std::vector` 表示标准库的 `vector`。教学示例常写 `using namespace std;`，项目代码更建议清楚写出 `std::` 或有选择地引入名字。

---

## 2. 把输入理解成字符流（Input Stream，P06–P13）⭐⭐

### 2.1 `cin >>` 在做两件事

`std::cin` 不是“把整行读进来然后转换”，而是在**当前位置向前消费字符**，并试图解析出目标类型的一个值。

```cpp
int count;
double price;
char grade;
std::cin >> count >> price >> grade;
```

输入 `12 3.5 A\n` 后：

| 本次提取 | 得到值 | 剩余未读内容（示意） |
|---|---|---|
| `>> count` | `12` | ` 3.5 A\n` |
| `>> price` | `3.5` | ` A\n` |
| `>> grade` | `'A'` | `\n` |

**关键**：`>>` 对大多数格式化输入默认**跳过前导空白（Leading Whitespace）**。它读够一个值后停止，未消费的字符会保留给下一次读取。

### 2.2 为什么 `cin >> int` 读 `12.5` 会发生奇怪的事？（P09）

```cpp
int whole;
double fraction;
cin >> whole >> fraction;
```

输入 `12.5`：

1. 提取 `whole` 时读到 `12`，停在 `.`；
2. 后续 `fraction` 再读 `.5`，得到 `0.5`。

所以可能看到 `whole=12, fraction=0.5`，不是 “输入不是整数所以第一步失败”。**格式化提取并不保证整个 token 都被消费。**

### 2.3 `>> char` 与 `cin.get(char&)`（P08）

输入 `A B\n`：

```cpp
char a, b;
cin >> a >> b;   // a='A', b='B'；空格被跳过
```

```cpp
char a, b;
cin.get(a);
cin.get(b);      // a='A', b=' '；空格也当作字符
```

什么时候用哪个？**空格只是分隔符**用 `>>`；**空格本身是数据**用 `.get()`。

### 2.4 输入失败时，变量能否继续使用？（P12–P13）

```cpp
int x;
if (cin >> x) {
    cout << x << '\n';
} else {
    cerr << "Invalid input\n";
}
```

`cin >> x` 的结果可以用于检测流状态。与其先读再盲目使用，不如把检查写进条件：

```cpp
long long total = 0;
int x;
while (cin >> x) {
    total += x;
}
```

这叫 **read-while-successful** 惯用法；读取失败或到达 **EOF（End of File）** 时停止。

> [!warning] 输入失败不等于“数据为 0”
> 解析失败和合法输入 `0` 是两个不同状态，必须检查读取成功与否。流处于失败状态后，若还要继续使用，还需正确处理其状态与未读输入。

### 2.5 输出没有 Python `print` 的自动空格（P10–P11）

```cpp
cout << 12 << 7;              // "127"
cout << 12 << ' ' << 7 << '\n'; // "12 7\n"
```

```cpp
#include <iomanip>
double x = 12.3456;
cout << fixed << setprecision(2) << x << '\n'; // 12.35
```

`fixed` 下 `setprecision(2)` 表示保留 2 位**小数位**；不加 `fixed` 时通常是 2 位**有效数字**。格式设置会影响同一个流的后续输出，而不是改变 `x` 存储的值。

### 2.6 `scanf / printf` 要记哪些最易错格式？（P14–P16）

| 类型 | `scanf` 读取 | `printf` 输出 |
|---|---|---|
| `int` | `%d`，传地址 `&x` | `%d`，传值 `x` |
| `long long` | `%lld` | `%lld` |
| `float` | `%f` | `%f`（变参传递时提升为 double） |
| `double` | `%lf` | `%f` |

`scanf(" %c", &ch)` 中的前导空格表示跳过先前空白；`scanf("%c", &ch)` 会直接读下一个字符，可能是换行。

> [!danger] 格式字符串不匹配可能导致 UB
> 格式必须与实际参数类型匹配，不能把 `%d` 用来读取 `double`。学习中优先使用较为类型安全的 `cin/cout`。

---

## 3. 字符数组、`std::string` 与整行文本（P19–P27）

### 3.1 `char`、C 字符串、`std::string` 有何区别？

```cpp
char ch = 'A';          // 一个字符
char word[4] = "cat";  // 'c','a','t','\0' 四个 char
string text = "cat";   // 管理长度的字符串对象
```

传统 **C string（C 字符串）**以 `\0` 结尾；因此字符串 `"cat"` 需要 4 个 `char` 槽。`std::string` 记录自己的长度，提供 `size()`、`substr()` 等操作。

### 3.2 `cin >> string` 只读一个词（P23）

```cpp
string name;
cin >> name;
```

输入 `Ada Lovelace` 后，`name` 只有 `"Ada"`，`Lovelace` 仍在输入流里。因为空格被当作分隔符。

**读整行**应该用：

```cpp
string name;
getline(cin, name);   // 包含行内空格，消耗但不保存末尾换行
```

### 3.3 为什么先 `cin >> n` 再 `getline` 常读到空行？

```cpp
int age;
string name;
cin >> age;
getline(cin, name); // 可能读到上一行剩余的 \n
```

解决方法：在从格式化数值提取切换到整行读取时，先丢弃本行剩余部分。

```cpp
#include <limits>
cin >> age;
cin.ignore(numeric_limits<streamsize>::max(), '\n');
getline(cin, name);
```

> [!tip] 区分“吃掉一个字符”和“清空剩余行”
> 简写 `cin.ignore()` 只丢弃**一个**字符，并不总能处理还有多个未读字符的情况。这里用 `ignore(max, '\n')` 更稳健。

### 3.4 `istringstream`：用同样的方法解析字符串（P26–P27）

```cpp
#include <sstream>
string line = "CSC3200 42 3.5";
istringstream in(line);
string course;
int students;
double hours;
if (in >> course >> students >> hours) {
    cout << course << ' ' << students << ' ' << hours;
}
```

**最重要的迁移思路**：输入源从键盘换成内存里的 `string`，`>>` 的解析语法和失败检测仍然适用。

---

## 4. 课堂题：LeetCode 434 · Number of Segments in a String（P28–P29）

**题意**：统计被空格分开的非空字符段数量；标点不是单独的分隔符。

| 输入 | 输出 | 说明 |
|---|---:|---|
| `" learn C++ together! "` | 3 | 前后空格不算段 |
| `"hello,world"` | 1 | 逗号保留在段中 |
| `""` | 0 | 空串 |
| `"    "` | 0 | 只有空格 |

**错误思路**：计算空格数量再 +1。若出现连续空格或两端空格就会出错。

**讲义解法：利用 `istringstream` 只提取成功的词**。

```cpp
#include <sstream>
#include <string>
using namespace std;

int countSegments(string s) {
    istringstream in(s);
    string word;
    int count = 0;
    while (in >> word) ++count;
    return count;
}
```

- 每次提取一个非空词，失败时循环自动终止；
- 时间 $O(n)$，因为要读取文本；流和词的存储开销也要考虑。

> [!question] 想一想
> 如果题目明确规定只能用**空格**分段、而制表符不算分隔符，这个 `istringstream` 解法还完全符合要求吗？
>
> <details><summary>答案</summary>
>
> 不完全符合。`operator>>` 把多种空白字符作为分隔符；应该根据题目具体定义手动扫描字符、只把 `' '` 当边界。LeetCode 434 的输入约束通常是空格分隔，因此上述写法适用。
>
> </details>

---

## 5. `std::string`：文本是可编辑的序列（P31–P36）⭐⭐

### 5.1 Python/Java 中的不可变字符串 ≠ C++ 的 `string`

```cpp
string s = "cat";
s[0] = 'b';
cout << s; // bat
```

`'b'` 是 `char`，而 `"b"` 是字符串字面量。修改 `s[i]` 必须保证 `0<=i<s.size()`；**C++ 不支持 Python 的负下标倒数访问**。

### 5.2 最常用的 8 个操作（P32–P34）

假设 `string s = "algorithm";`，每一行独立讨论：

| API | 返回/效果 | 例子 |
|---|---|---|
| `s.size()` | 字符单元数（`size_t`） | `9` |
| `s.empty()` | 是否为空 | `false` |
| `s.substr(pos, count)` | 从 pos 开始取 count 个字符 | `s.substr(2,4)` → `"gori"` |
| `s.find("rit")` | 首次匹配下标 | `4` |
| `s += "s"` | 在末尾追加 | `"algorithms"` |
| `s.erase(2,4)` | 从位置 2 删 4 个 | `"althm"` |
| `s[i]` | 下标访问 | `s[0]=='a'` |
| `to_string(42)` | 把数字转换为文本 | `"42"` |

`substr(2,4)` 的第二个参数是**长度（Count）**，不是右端点；这和 Python `s[2:6]` 的切片语义不同。

### 5.3 `find` 失败返回 `string::npos`，不是 0 ⭐

```cpp
string s = "banana";
auto a = s.find("ban"); // 0，找到！
auto b = s.find("ana"); // 1
auto c = s.find("pear"); // string::npos，不存在
```

**绝对不要**这样写：

```cpp
// if (s.find("ban")) { ... } // 错：找到开头时返回 0，会当作 false
```

正确写法：

```cpp
if (s.find("ban") != string::npos) {
    cout << "Found\n";
}
```

### 5.4 文本比较按字典序，不按数值大小（Lexicographic Order）

```cpp
string a = "10", b = "2";
cout << (a < b);  // 1 (true)：比较字符 '1' 与 '2'
```

`"10"` 并不是整数 `10`。要做数值比较，先按符合题目的规则解析成数值。`auto name = "Ada";` 推导的也不是 `std::string`，因此**需要可编辑字符串时明确写 `string`**。

### 5.5 LeetCode 1768 · Merge Strings Alternately（P35–P36）

从 `word1="cat"`、`word2="dogs"` 交替拿一个字符：

| i | word1[i] | word2[i] | 当前答案 |
|---:|---|---|---|
| 0 | c | d | `cd` |
| 1 | a | o | `cdao` |
| 2 | t | g | `cdaotg` |
| 3 | — | s | `cdaotgs` |

```cpp
string mergeAlternately(string word1, string word2) {
    string result;
    size_t n = max(word1.size(), word2.size());
    for (size_t i = 0; i < n; ++i) {
        if (i < word1.size()) result += word1[i];
        if (i < word2.size()) result += word2[i];
    }
    return result;
}
```

**为什么选 `max` 而不是 `min`？** 因为最短单词用完后，还必须继续添加较长单词剩下的字符。时间与输出长度成正比 $O(n+m)$；额外存放结果 $O(n+m)$。

---

## 6. `vector`：长度会改变的顺序容器（P38–P49）⭐⭐

### 6.1 构造器里 `()` 与 `{}` 差很多（P39）

```cpp
vector<int> a;       // {}
vector<int> b(3);    // {0, 0, 0}
vector<int> c(3, 7); // {7, 7, 7}
vector<int> d{3, 7}; // {3, 7}，不是 3 个 7
```

**记忆**：`(count, value)` 表示重复填充；`{value1,value2,...}` 表示初始化列表列举元素。若本来只有三个元素却写成 `vector<int>(3,0)`，它们都是合法的已有元素。

### 6.2 API 先记住这些（P40–P42）

| 操作 | 功能 | 陷阱 |
|---|---|---|
| `v.size()` | 元素数量 | 类型是 `size_t`（无符号） |
| `v.empty()` | 是否为空 | 推荐代替比较 `size()==0` |
| `v.push_back(x)` | 尾部增加元素 | 可能触发扩容 |
| `v.pop_back()` | 删除尾元素 | **不返回被删除值**，空时不能调用 |
| `v.front()` / `v.back()` | 读首尾 | 容器必须非空 |
| `v.clear()` | 删除全部元素 | `size` 归 0，capacity 不必归 0 |
| `v.at(i)` | 带检查的访问 | 越界抛异常 |
| `v[i]` | 下标访问 | 越界是 UB（不保证有异常） |
| `v.resize(n)` | 让元素数量变 n | 新增元素被初始化 |
| `v.reserve(n)` | 至少预留 n 个槽位 | **不会直接增加元素数量** |

### 6.3 核心：`size` 不是 `capacity`（P42）

- **大小（Size）**：当前真实存在的元素数；
- **容量（Capacity）**：无需再次重新分配，能容纳的元素数；

```cpp
vector<int> v; // size 0
v.reserve(5); // size 仍然 0，capacity 至少 5
// v[0] = 8;  // 非法！第 0 个元素尚不存在
v.push_back(8); // size 1
v.resize(3);    // {8, 0, 0}，size 3
v.resize(1);    // {8}，size 1，capacity 不必变小
```

> [!danger] `reserve` 的“空间”不等于已经构造出的对象
> **只有存在的元素**才能用 `[]` 访问。不要把 `reserve(n)` 当作 `resize(n)`。

### 6.4 for-range 是遍历，`auto x` 是复制（P43–P44）

```cpp
vector<int> v{1, 2, 3};
for (auto x : v) x *= 2; // 修改的是本轮局部副本
// v 还是 {1,2,3}
for (auto& x : v) x *= 2; // 修改元素本身
// v 现在是 {2,4,6}
```

`auto&` 是**引用（Reference）**，L4 将进一步解释。遍历只读的大对象时，可用 `const auto& x` 避免复制。

### 6.5 LeetCode 66 · Plus One（P45–P46）

数组 `[1,2,9]` 表示数字 129，+1 得到 `[1,3,0]`。**不把整个数组转成整数**，因为位数可能很大。

```cpp
vector<int> plusOne(vector<int>& digits) {
    for (int i = static_cast<int>(digits.size()) - 1; i >= 0; --i) {
        if (digits[i] < 9) {
            ++digits[i];
            return digits;
        }
        digits[i] = 0; // 当前位置进位
    }
    digits.insert(digits.begin(), 1); // 原来全是 9
    return digits;
}
```

**走一遍 `[9,9,9]`**：

```text
i=2：9 → 0，进位
 i=1：9 → 0，进位
 i=0：9 → 0，进位
进位仍未消化 → 首部插入 1 → [1,0,0,0]
```

本实现修改传入数组并返回一个 `vector` 值（返回值语义与复制优化是另一话题）。扫描 $O(n)$；当所有位置都是 9，需要在头部插入元素，花费 $O(n)$。

### 6.6 复制容器与“共享同一份数据”（P47）

```cpp
vector<int> a{1,2,3};
vector<int> b = a; // 深度复制 vector 的元素（对 int 而言）
b[0] = 99;       // 不影响 a[0]
```

这和 Python list 的 `b=a`、Java 常见对象引用赋值不同。**复制大容器可能耗时**，后面 L4 会学 `const vector<int>&` 作为只读函数参数。

---

## 7. 为什么 `vector` 扩容通常很快？（P50–P55）⭐⭐

### 7.1 底层是连续存储（Contiguous Storage）

想象 `vector<int>` 目前占有 4 格，全部装满：

```text
旧区域： [10][20][30][40]  (size=4, capacity=4)
push_back(50)
新区域： [10][20][30][40][50][空][空][空]  (示意 capacity=8)
```

若旧区域后面没有位置，一般需要：申请更大区域 → 移动/复制旧元素 → 释放旧区域 → 写新元素。

**注意**：这里“容量翻倍”是讲义采用的分析模型，不是标准保证每个 `vector` 实现都严格翻倍。

### 7.2 为什么倍增是有用的策略？

假设容量依次为 1、2、4、8、16 ……，增长到足够容纳 $n$ 个元素时，复制历史元素的总数至多是近似几何和：

$$1+2+4+\cdots <2n.$$

追加的直接写入一共 $n$ 次，所以整体总操作量是 $O(n)$。平均到每次追加：

$$\text{均摊复杂度（Amortized Complexity）}=O(1).$$

> [!important] 均摊 $O(1)$ 不等于每次都 $O(1)$
> 绝大多数 `push_back` 只写一个元素；个别追加触发扩容，可能要搬迁 $O(n)$ 个旧元素。将**一连串操作**的总成本平均，才得到均摊常数。

### 7.3 什么时候 `reserve` 有价值？（P54）

知道将放入约 100 万个元素时，可先 `v.reserve(1000000)`，减少多次扩容；但只是性能优化，并不能用来代替追加元素的操作。扩容后原来的指针、引用、迭代器可能失效（**Iterator Invalidation**），L4/L5 会继续讲。

---

## 8. LeetCode 415 · Add Strings：按位加法（P56–P58）⭐

**题意**：两个非负整数用字符串给出，不允许把它们直接转换为内置整数类型，返回和的字符串。

例如 `"456" + "77"`：

| 轮次 | a 位 | b 位 | 进位前总和 | 写入位 | 下一轮进位 |
|---|---:|---:|---:|---:|---:|
| 1（最右） | 6 | 7 | 13 | 3 | 1 |
| 2 | 5 | 7 | 13 | 3 | 1 |
| 3 | 4 | 0（缺省） | 5 | 5 | 0 |

**关键思路**：从右向左处理，保持**进位（Carry）**。

```cpp
#include <algorithm>
#include <string>
using namespace std;

string addStrings(string num1, string num2) {
    int i = static_cast<int>(num1.size()) - 1;
    int j = static_cast<int>(num2.size()) - 1;
    int carry = 0;
    string ans;

    while (i >= 0 || j >= 0 || carry != 0) {
        int a = (i >= 0) ? num1[i--] - '0' : 0;
        int b = (j >= 0) ? num2[j--] - '0' : 0;
        int sum = a + b + carry;
        ans += char('0' + sum % 10);
        carry = sum / 10;
    }
    reverse(ans.begin(), ans.end());
    return ans;
}
```

为什么先 `reverse`？因为从最低位往最高位算时，方便把每一个结果数字追加到末尾，构造出的顺序是反的。

**测试**：`"0"+"0"→"0"`、`"9"+"1"→"10"`、`"999"+"1"→"1000"`、两个不同长度输入。

复杂度：$O(n+m)$ 时间；用于答案的额外空间 $O(n+m)$。

---

## 9. 自测：检查自己是否只会背 API

**Q1：** `vector<int> v; v.reserve(10); v[0]=3;` 是否正确？

<details><summary>解析</summary>

不正确。`reserve` 只改变容量（至少 10），`size` 仍为 0，`v[0]` 越界。应 `push_back(3)`，或先 `resize(10)`。

</details>

**Q2：** `string s="banana"; if(s.find("ban")) ...` 为什么不对？

<details><summary>解析</summary>

位置 0 也是合法匹配，但 0 转换为 `bool` 是 `false`。使用 `!= string::npos` 检测。

</details>

**Q3：** `cin >> n; getline(cin,s);` 的 `s` 为什么可能为空？

<details><summary>解析</summary>

第一次格式化读取没有消费行尾换行；`getline` 接着把这行剩余的换行读掉。根据需求忽略剩余行，再读取真正的下一行。

</details>

**Q4：** 什么是均摊 $O(1)$？

<details><summary>解析</summary>

大量 `push_back` 的平均成本为常数，并不代表每一次调用都只有常数工作量；某次扩容仍可能 $O(n)$。

</details>

---

## 10. 英文关键词与考前压缩笔记

| English | 中文 | 一句话理解 |
|---|---|---|
| Standard Library | 标准库 | 稳定的容器、算法、输入输出接口 |
| Header / Namespace | 头文件 / 命名空间 | `#include <vector>` / `std::` |
| Input / Output Stream | 输入 / 输出流 | 逐步消费或产生字符 |
| Formatted Extraction | 格式化提取 | `>>` 按目标类型解析 |
| Whitespace | 空白字符 | 空格、制表符、换行等 |
| End of File (EOF) | 文件结束 | 循环读取可据此终止 |
| C String / Null Terminator | C 字符串 / 终止零字符 | `\0` 标识字符序列结束 |
| `std::string::npos` | 未找到位置 | **不是 0** |
| Mutable String | 可变字符串 | `s[0] = 'b'` |
| Dynamic Array / Vector | 动态数组 | 自动管理连续存储 |
| Size / Capacity | 大小 / 容量 | `reserve` 不创建元素 |
| Reallocation | 重新分配 | 可能使旧指针引用失效 |
| Amortized Complexity | 均摊复杂度 | 长序列操作的平均成本 |
| Carry | 进位 | Add Strings 的循环状态 |

> [!success] 本讲最终回答
> **读取数据要清楚字符是否被消费；使用容器要清楚元素是否存在；性能分析要清楚操作是否会复制、扩容或移动数据。**

**下一讲**：[[L04_Functions_References_Iterators_中文精讲|L04 · Functions, References and Iterators]] 将解释函数如何避免无意义复制，并教你正确使用 `begin/end`、范围算法和比较器。
