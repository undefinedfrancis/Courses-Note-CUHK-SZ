# Lecture 03: The Standard Library

> **Course:** CSC3200 — Data Structures and Advanced Programming
> **Lecture:** 03
> **Topic:** The Standard Library (标准库)
> **Professor:** Jingbang Chen

---

## 目录

1. [使用标准库 Using the Standard Library](#1-使用标准库-using-the-standard-library)
2. [头文件与命名空间 Headers and std::](#2-头文件与命名空间-headers-and-std)
3. [输入输出 Input and Output](#3-输入输出-input-and-output)
4. [scanf 和 printf](#4-scanf-和-printf)
5. [选择 I/O 接口 Choosing an I/O Interface](#5-选择-io-接口-choosing-an-io-interface)
6. [字符串 Strings](#6-字符串-strings)
7. [向量 Vectors](#7-向量-vectors)
8. [存储机制 Inside a Vector](#8-存储机制-inside-a-vector)
9. [课堂练习题](#9-课堂练习题)

---

# 1. 使用标准库 Using the Standard Library

标准库（standard library）提供了可复用的**类型（types）、函数（functions）和 I/O 工具（I/O tools）**。

## 常用头文件 Common Headers

| 头文件（Header） | 提供的功能（Provides） | 常见示例（Examples） |
|---|---|---|
| `<iostream>`, `<iomanip>`, `<cstdio>` | 输入输出、格式化、解析（Input, output, formatting, and parsing） | `cin`, `cout`, `cerr`, `setprecision` |
| `<fstream>`, `<sstream>` | 文件和字符串流 I/O | `ifstream`, `ofstream`, `istringstream`, `ostringstream` |
| `<string>`, `<vector>`, `<cstring>` | 文本和序列（Text and sequences） | `std::string`, `std::vector`, `strlen` |
| `<algorithm>`, `<numeric>` | 搜索、排序、值合并（Searching, sorting, and combining values） | `std::sort`, `std::find`, `std::accumulate` |
| `<cmath>`, `<utility>` | 数学函数和小工具（Mathematical functions and small tools） | `std::sqrt`, `std::floor`, `std::pair`, `std::swap` |
| `<cstdlib>` | 整数绝对值；程序终止（Integer absolute value; termination） | `std::abs`, `std::exit` |

> ⚠️ **不推荐** `#include <bits/stdc++.h>`——它不是标准头文件，不是所有编译器都支持。工程中应只包含需要的头文件。

> 📌 更多容器头文件在 Lecture 8 中介绍：`<stack>`, `<queue>`, `<set>`, `<map>`。

---

# 2. 头文件与命名空间 Headers and std::

```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main() {
    double x = 25.0;
    cout << sqrt(x) << '\n';
    return 0;
}
```

| 语句 | 作用 |
|---|---|
| `#include <cmath>` | 提供 `std::sqrt` 的声明（declaration） |
| `std::` | 标识标准命名空间（standard namespace）中的名字 |
| `using namespace std;` | 允许直接写 `cout`、`sqrt` 而不加 `std::` 前缀 |

> 📌 `using namespace std;` 不会替代 `#include`，头文件仍然是必需的。后续示例中会使用这个简写，但教授在实际工程中保持 `std::` 前缀。

---

# 3. 输入输出 Input and Output

## 3.1 标准输入输出 Standard Input and Output

**流（stream）** 是将字符序列（sequence of characters）送入或送出程序的通道。

| 流（Stream） | 来自 | 用途（Typical use） |
|---|---|---|
| `cin` | `<iostream>` | 标准输入（standard input），读取输入值 |
| `cout` | `<iostream>` | 标准输出（standard output），输出结果 |
| `cerr` | `<iostream>` | 标准错误（standard error），输出错误信息 |

```cpp
int n;
cin >> n;           // 从 n 读入一个值
cout << n << '\n';  // 输出 n 的值
```

> 📌 `>>` 是**提取运算符（extraction operator）**，`<<` 是**插入运算符（insertion operator）**。

---

## 3.2 读取类型化数值 Reading Typed Values

输入示例：`12 3.5 A\n`

```cpp
int count;
double price;
char grade;
cin >> count >> price >> grade;
```

**逐步执行（step by step）：**

| 提取操作（Extraction） | 存储值（Stored value） | 输入剩余（Input still waiting） |
|---|---|---|
| `>> count` | `count = 12` | `" 3.5 A\n"` |
| `>> price` | `price = 3.5` | `" A\n"` |
| `>> grade` | `grade = 'A'` | `"\n"` |

**关键点：**
- 目标的类型（type）决定了如何解释字符
- `>>` 默认跳过前导空白（leading whitespace）
- 每次提取返回同一个流（stream），所以可以链式调用（chain）

---

## 3.3 空白与字符输入 Whitespace and Character Input

输入示例：` A B\n`（前面有空格）

```cpp
// 格式化提取 Formatted extraction
char a, b;
cin >> a;  // a = 'A'（跳过空格）
cin >> b;  // b = 'B'

// 逐字符读取 Read actual characters
char a, b;
cin.get(a);  // a = 'A'
cin.get(b);  // b = ' '（空格也是数据！）
```

> 💡 **使用 `>>`**：空白分隔值时（whitespace separates values）
> **使用 `get()`**：每个字符都很重要时（each individual character matters）
> 空格（spaces）、制表符（tabs）、换行符（newlines）都是空白（whitespace）。

---

## 3.4 读取消耗了什么？What Does a Read Consume?

输入示例：`12.5\n`

```cpp
int whole;
double fraction;
cin >> whole;
cin >> fraction;
```

| 操作（Operation） | 结果（Result） | 输入剩余（Input still waiting） |
|---|---|---|
| `cin >> whole` | `whole == 12` | `".5\n"` |
| `cin >> fraction` | `fraction == 0.5` | `"\n"` |

> ⚠️ **C++ 的整数读取不验证整个 token**——它读取整数前缀（integer prefix），留下剩余字符。Python 的 `int("12.5")` 会报错，但 C++ 不会。

---

## 3.5 用 cout 输出 Writing with cout

```cpp
// Python: print(12, 7)  → 输出 "12 7\n"（自动加空格和换行）
// C++:
cout << 12 << 7;  // 输出 "127"（没有空格或换行！）
```

**C++ 需要显式指定空格和换行：**
```cpp
cout << 12 << ' ' << 7 << '\n';  // 输出 "12 7\n"
```

> 📌 每个 `<<` 返回同一个流（same stream），所以可以继续链式调用。

---

## 3.6 格式化输出 Formatting Output

**操纵符（manipulators）** 改变流的后续输出格式。

```cpp
#include <iomanip>

double value = 12.3456;
cout << fixed << setprecision(2);
cout << value << '\n';  // 输出 12.35
```

| 操纵符 | 效果 |
|---|---|
| `fixed` | 精度（precision）表示小数位数 |
| `setprecision(n)` | 设置精度为 n |
| `boolalpha` | 将 `true`/`false` 输出为文本而非 1/0 |

```cpp
cout << true << '\n';       // 输出 1
cout << boolalpha;
cout << true << '\n';       // 输出 true
```

> 📌 **不加 `fixed` 或 `scientific` 时，精度表示有效数字（significant digits）位数。** 这些设置会持续生效，直到被修改。

---

## 3.7 输入可能失败 Input Can Fail

```cpp
int x;
if (cin >> x) {
    cout << x << '\n';
} else {
    cerr << "Invalid input\n";
}
```

| 输入 | 结果 |
|---|---|
| `23` | 读取成功，输出 `23` |
| `hello` | 读取失败，输出 `Invalid input` |

> ⚠️ 超出 `int` 范围的值也会使读取失败。**在使用值之前，先检查读取是否成功。**

---

## 3.8 循环读取 Read While Reading Succeeds

输入：`4 7 -2`，然后输入结束。

```cpp
int x;
long long total = 0;
while (cin >> x) {
    total += x;
}
// total = 9
```

**原理：**
1. `cin >> x` 读取成功时，循环体执行
2. 读取 `4`、`7`、`-2` 三次成功，`total = 9`
3. 下一次读取失败，循环终止，循环体不执行

---

# 4. scanf 和 printf

C 语言使用 `<stdio.h>` 提供 `scanf` 和 `printf`。C++ 中使用 `<cstdio>`。

```cpp
int n;
double price;
if (scanf("%d %lf", &n, &price) == 2) {
    printf("n=%d, price=%.2f\n", n, price);
}
// 输入 3 12.5 → 输出 n=3, price=12.50
```

## 格式说明符 Format Specifiers

| 类型（Type） | scanf 读取 | printf 写入 |
|---|---|---|
| `int` | `scanf("%d", &x);` | `printf("%d", x);` |
| `long long` | `scanf("%lld", &x);` | `printf("%lld", x);` |
| `float` | `scanf("%f", &x);` | `printf("%f", x);` |
| `double` | `scanf("%lf", &x);` | `printf("%f", x);` |

**注意事项：**
- `%d` 读取 int；`%lf` 读取 double；`&n` 和 `&price` 指定存储位置
- `scanf` 的返回值是成功赋值的次数（number of assignments）
- **格式不匹配会导致未定义行为（undefined behavior）**——格式不是类型安全的（type-safe）接口
- `printf` 接收 `float` 时自动提升为 `double`（float promoted to double），但 `scanf` 必须区分两者
- `scanf(" %c", &ch)` 中的空格用于跳过前导空白

> 📌 `&` 的含义（取地址）将在 Lecture 5 中详细讲解。

---

# 5. 选择 I/O 接口 Choosing an I/O Interface

| 考量（Consideration） | scanf / printf | cin / cout |
|---|---|---|
| 类型安全（Types） | 程序员自行保持格式与参数一致 | 参数类型自动选择流操作 |
| 格式化（Formatting） | 每次调用中紧凑的格式字符串 | 显式的 `<<` 链和操纵符，部分设置持续生效 |
| 检查输入（Checking input） | 检查赋值数量：`scanf(...) == 1` | 检查流状态：`if (cin >> n)` |
| 数值范围错误（Numeric range errors） | 越界转换是未定义行为（undefined behavior） | 越界提取会记录失败（records failure） |
| 适用场景（Where they fit） | C 程序和现有 C API | C++ 类型和通用接口（terminal、file、string I/O） |

> 📌 **课程中使用 cin/cout，但两种接口都要认识。**

---

# 6. 字符串 Strings

## 6.1 固定大小数组 Fixed-Size Arrays

数组（array）存储固定数量（fixed number）的同类型元素。

```cpp
int a[3] = {10, 20, 30};
```

- `int`：元素类型（element type）
- `3`：元素数量（number of elements）
- 大小在编译时固定（fixed at compile time），不能增长

| 索引（Index） | 0 | 1 | 2 |
|---|---|---|---|
| 初始值（Initial value） | 10 | 20 | 30 |

```cpp
a[1] = 99;
cout << a[1];  // 输出 99
```

> ⚠️ 本数组的有效索引（valid indices）是 0, 1, 2。访问 `a[3]` 是越界（out of bounds）。

---

## 6.2 字符数组与文本 Character Arrays and Text

```cpp
char word[4] = "cat";
```

4 个 char 槽位（slots），3 个文本字符。`'\0'` 标记 C 风格字符串（C-style string）的结尾。

| 索引（Index） | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| 存储字符（Stored character） | 'c' | 'a' | 't' | '\0' |

**常见文本操作：**
- 子串（Substring）：从 "hello" 中提取 "ell"
- 拼接（Concatenation）：连接 "cat" 和 "s" 得到 "cats"

> 💡 **库（libraries）提供了操作文本的函数。C++ 提供了 `string` 类型，具有这些操作且存储可以随文本增长。**

---

## 6.3 std::string 字符串

```cpp
#include <string>

char grade = 'A';        // 单个字符：单引号 single quotes
string name = "Ada Lovelace";  // 字符序列：双引号 double quotes

string text;
cout << text.size();  // 输出 0：默认构造的 string 是空的
```

### C 字符串 vs std::string

| 操作（Operation） | C 风格字符缓冲区（C-style character buffer） | std::string |
|---|---|---|
| 长度（Length） | `strlen(text)` — 查找第一个 `'\0'` | `text.size()` — 使用存储的长度 |
| 替换/追加（Replace/append） | `strcpy(dst, src)` / `strcat(dst, src)` | `dst = src` / `dst += src` |
| 相等比较（Equal contents?） | `strcmp(a, b) == 0` | `a == b` |

**对比：**
- **字符缓冲区**（Character buffer）：适合 C API 和显式控制存储，不自动分配（without dynamic allocation）
- **std::string**：管理长度和增长（manages length and growth），赋值和比较直接作用于文本

> ⚠️ C 风格字符串**必须提供足够空间**（包括 `'\0'`）才能复制或追加。`std::string` 会自动管理增长。

---

## 6.4 读取值，而非行 Reading Values, Not Lines

输入：`42 Ada Lovelace`

```cpp
int age;
string name;
cin >> age >> name;
// age = 42, name = "Ada"
// 输入流中剩余 ". Lovelace"
```

**`>>` 的行为：**
- `>> int` → 跳过空白，解析整数（parses an integer）
- `>> string` → 跳过空白，读取一个词（reads one word，遇到空白停止）
- `>> char` → 跳过空白，读取一个字符（reads one character）

---

## 6.5 读取 C 风格字符串 Reading C-Style Strings

输入：`abcdef`

```cpp
// C 风格缓冲区
char word[4];
scanf("%3s", word);  // 存储 "abc" + '\0'，输入剩余 "def"

// std::string
string word;
cin >> word;  // 存储完整的 "abcdef"，自动增长
```

> ⚠️ 对 `char word[4]`，`"%3s"` 留一个槽位给 `'\0'`。**不受限制的 `"%s"` 可能溢出缓冲区（overflow）**。两者都只读取一个词，不读一整行。

---

## 6.6 读取整行 Reading a Whole Line

```cpp
// Python: name = input()
// C++:
string name;
getline(cin, name);
```

输入 `Ada Lovelace\n` → `name == "Ada Lovelace"`

- 行内空格被保留（preserved）
- 换行符被消耗（consumed）但不存入字符串
- 空行产生空字符串（empty string）

---

## 6.7 流：统一接口，不同来源 Streams: One Interface, Different Sources

| 来源/目标（Source / destination） | 输入（Input） | 输出（Output） | 头文件（Header） |
|---|---|---|---|
| 标准 I/O（Standard I/O） | `cin` | `cout` | `<iostream>` |
| 内存中的文本（Text in memory） | `istringstream` | `ostringstream` | `<sstream>` |
| 文件（A file，可选） | `ifstream` | `ofstream` | `<fstream>` |

> 📌 **`>>` 提取值（extracts a value），`<<` 写入值（writes a value）。`getline` 从输入流读取一行。** 改变来源，保持读取逻辑不变。

---

## 6.8 用流解析字符串 Parse a String with a Stream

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
// 输出: CSC3200 42 3.5
```

**关键点：**
- `istringstream` 从内存中的文本读取（read values from text already in memory）
- 使用与 `cin` 相同的 `>>`、`getline` 和成功检查
- 从 `in` 读取**不会修改** `line`——流维护自己的输入位置（input position）

---

## 6.9 字符串中有多少段？Number of Segments in a String

**LeetCode 434 · Easy**

统计被空格分隔的非空字符组（nonempty groups）数量。

| 输入 s | 段数（Number of segments） |
|---|---|
| `" learn C++ together! "` | 3（"learn", "C++", "together!"） |
| `"hello,world"` | 1（逗号不是段分隔符） |
| `""` 或 `" "` | 0 |

**程序结构（Program Anatomy）：**
1. 从 s 创建 `istringstream`
2. 逐词读取（read one string word at a time）
3. 只在成功提取后才增加计数（increase the count only after a successful extraction）
4. 从 0 开始计数（start the count at 0）处理空输入

**易错点（Easy to Get Wrong）：**
- 数空格（counting spaces）在空格重复时给出错误答案
- 逗号不结束段（a comma does not end a segment）

---

## 6.10 字符串可变性 Strings: Mutable vs Immutable

```cpp
// Python: text[0] = 'b'  → Error（Python 字符串不可变 immutable）
// C++:
string text = "cat";
text[0] = 'b';
cout << text;  // 输出 "bat"（C++ string 可以修改）
```

> ⚠️ **Java String 也是不可变的（immutable）。不要将这个预期转移到 C++ 的 `string` 上。**

**使用规则：**
- 使用已有的字符位置：`0 <= i < text.size()`
- C++ **不支持**负索引倒数（negative indices do not count backward）
- `text[0] = 'b'` ✅（单字符赋值）
- `text[0] = "b"` ❌（字符串字面量不是 char）

---

## 6.11 常用字符串操作 Useful String Operations

以 `s = "algorithm"` 为例：

| 表达式/语句 | 含义（Meaning） | 结果（Result） |
|---|---|---|
| `s.size()` | 字符数量（Number of char units） | `9` |
| `s.empty()` | 字符串是否为空（Is the string empty?） | `false` |
| `s.substr(2, 4)` | 从位置 2 开始取 4 个字符（Start at 2, take 4） | `"gori"` |
| `s.find("rit")` | 第一个匹配位置（First matching position） | `4` |
| `s += "s"` | 追加到 s（Append to s） | `"algorithms"` |
| `s.erase(2, 4)` | 从位置 2 删除 4 个字符（Remove 4 from position 2） | `"althm"` |

> 📌 **C++ 的 `substr(2, 4)` 用计数（count），Python 的 `s[2:6]` 用结束位置（ending position）。** `substr` 创建新字符串，`erase` 修改原字符串。

---

## 6.12 查找失败不是位置零 A Failed Search Is Not Position Zero

```cpp
string text = "banana";
auto pos = text.find("ban");
if (pos != string::npos) {
    cout << "Found at " << pos;
}
```

| 搜索（Search） | 结果（Result） |
|---|---|
| `text.find("ban")` | `0` — 在开头找到 |
| `text.find("ana")` | `1` — 第一个匹配 |
| `text.find("pear")` | `string::npos` — 未找到 |

> ⚠️ **不要写 `if (text.find(...))`**——位置 0 是成功结果！Python 的 `str.find` 返回 -1 表示未找到，C++ 返回 `string::npos`，不要假设返回类型是 `int`。

---

## 6.13 文本不是数字 Text Is Not a Number

```cpp
string a = "10";
string b = "2";
cout << (a < b);  // 输出 1（字典序 lexicographically 比较，不是数值！）
```

> ⚠️ `"10" < "2"` 为 true，因为 `'1' < '2'`。**字符串比较是字典序，不是数值比较。**

**字符串拼接：**
```cpp
string label = "Score: ";
label += to_string(42);  // ✅ 正确：先转换再拼接
// string bad = "Score: " + "42";  // ❌ 不能直接拼接两个字符串字面量
```

**auto 陷阱：**
```cpp
auto name = "Ada";      // 这不是 string！是 const char*
string name2 = "Ada";   // 这才是 string
```

> 💡 **`auto` 从初始化器推导类型，不是从我们后续想做什么推导。** 暂时创建可修改文本时，显式写 `std::string`。

---

## 6.14 交替合并字符串 Merge Strings Alternately

**LeetCode 1768 · Easy**

从两个字符串交替取字符，从 word1 开始。一个字符串结束后，追加另一个的剩余部分。

`word1 = "cat"`, `word2 = "dogs"`:

| 位置（Position） | From word1 | From word2 | 结果（Result so far） |
|---|---|---|---|
| 0 | c | d | "cd" |
| 1 | a | o | "cdao" |
| 2 | t | g | "cdaotg" |
| 3 | (无) | s | "cdaotgs" |

**程序结构（Program Anatomy）：**
1. 维护位置 `i` 和初始为空的结果（result）
2. 只要任一字符串在位置 `i` 还有字符就继续
3. 分别检查每个字符串的边界，再追加其字符

**易错点（Easy to Get Wrong）：**
- 用 `&&` 作为循环条件会丢弃剩余字符（用 `||`）
- `result[i]` 不会创建字符（需要追加 `+=`）
- 两个 `char` 相加执行算术运算（`'c' + 'd'` = 199），要逐个追加

---

# 7. 向量 Vectors

## 7.1 为什么需要 vector

`int scores[3]` 只有 3 个位置，不能增长。vector 可以动态增长（grow）。

```cpp
// Python:   scores = []; scores.append(85)
// Java:     ArrayList<Integer> scores = new ArrayList<>(); scores.add(85);
// C++:      vector<int> scores; scores.push_back(85);
```

添加 `#include <vector>`。`int` 指定元素类型（element type），元素数量可以增长。

---

## 7.2 创建 vector Creating a Vector

| 声明（Declaration） | 元素（Elements） |
|---|---|
| `vector<int> a;` | 空（Empty） |
| `vector<int> b(3);` | 0, 0, 0（3 个初始化为 0 的 int） |
| `vector<int> c(3, 7);` | 7, 7, 7（3 个值为 7） |
| `vector<int> d{3, 7};` | 3, 7（列表初始化 list initialization） |

> 📌 **括号 `()` 和花括号 `{}` 在这里含义不同：**
> - `(count, value)` 重复一个值
> - `{value1, value2, ...}` 列出各个元素

---

## 7.3 基础操作 The Operations We Need First

以 `vector<int> v{10, 20};` 为例：

| 操作 | 效果/结果（Effect / result） |
|---|---|
| `v.size()` / `v.empty()` | 元素数量 / 是否为空 |
| `v.front()` / `v.back()` | 第一个元素 / 最后一个元素 |
| `v.push_back(30)` | 追加 30：10, 20, 30 |
| `v.pop_back()` | 删除最后一个元素：10, 20 |
| `v.clear()` | 删除所有元素；size 变为 0 |

> ⚠️ `front()`、`back()`、`pop_back()` 要求 vector 非空。`pop_back()` 不返回值（void），与 Python 的 `list.pop()` 不同。

---

## 7.4 索引不创建元素 An Index Does Not Create an Element

```cpp
vector<int> v{10, 20, 30};
v[1] = 99;         // ✅ 合法：10, 99, 30
// v[3] = 40;      // ❌ 不合法：没有第四个元素
```

有效索引：`0 <= i < v.size()`

| 访问方式 | 越界时的行为 |
|---|---|
| `v[i]` | 无边界检查，C++20 下是未定义行为（undefined behavior） |
| `v.at(i)` | 抛出 out-of-range 异常（throws an out-of-range exception） |

> ⚠️ `[]` 不会增长 vector。使用 `push_back` 或 `resize`。Python 的负索引（negative-index）不适用于 C++ vector。

---

## 7.5 Size 不是 Capacity Size Is Not Capacity

**Size（大小）**：当前有多少元素。
**Capacity（容量）**：在下一次存储分配（reallocation）前能容纳多少元素。

| 语句（按顺序执行） | Size | 元素 |
|---|---|---|
| `vector<int> v;` | 0 | 空 |
| `v.reserve(5);` | 0 | 仍为空；capacity ≥ 5 |
| `v.push_back(8);` | 1 | 8 |
| `v.resize(3);` | 3 | 8, 0, 0 |
| `v.resize(1);` | 1 | 8（capacity 不减少） |

> 💡 **预留空间不是可访问的元素集合。** `reserve` 是可选的空间提示（optional hint），不是增长要求。你可以直接用 `push_back` 而不先 `reserve`。

---

## 7.6 遍历元素 Loop over the Elements

以 `vector<int> v{4, 7, 2};` 为例：

```cpp
// 当需要位置索引 When we need a position
int n = v.size();
for (int i = 0; i < n; ++i) {
    cout << i << ": " << v[i] << '\n';
}

// 当只需要值 When we only need each value
for (auto x : v) {
    cout << x << '\n';
}
```

两个循环都访问 4, 7, 2。空 vector 不执行任何循环体。

---

## 7.7 循环变量可以是副本 A Loop Variable Can Be a Copy

```cpp
// 局部值 Local value — 修改的是副本
vector<int> v{1, 2, 3};
for (auto x : v) { x *= 2; }
// v 仍然是 {1, 2, 3}（不变！）

// 存储值 Stored value — 直接修改元素
vector<int> v{1, 2, 3};
int n = v.size();
for (int i = 0; i < n; ++i) { v[i] *= 2; }
// v 变成 {2, 4, 6}
```

> 💡 **`auto x` 创建一个值（value），不会自动创建别名（alias）。** 这和 Lecture 2 中的值拷贝（value copy）概念相同。Lecture 4 中的引用（reference）将提供另一种修改元素的方式。

---

## 7.8 vector 的值语义 Copying a Container

```cpp
// Python: a = [1,2,3]; b = a; b[0] = 99  → a 也变了（两个名字指向同一个 list）
// C++:
vector<int> a{1, 2, 3};
auto b = a;        // b 是 a 的独立副本
b[0] = 99;
// a 仍然是 {1, 2, 3}（不变！）
// b 是 {99, 2, 3}
```

> 💡 **对于 `vector<int>`，复制容器会复制其元素（copying the container copies its elements）。**

---

## 7.9 容器不自带 I/O A Container Does Not Define Its I/O

```cpp
vector<int> values{4, 7, 2};
// cout << values;  // ❌ 没有标准 vector 输出运算符
// cin >> values;   // ❌ 没有标准 vector 输入运算符
```

> 📌 **string 有流 I/O 运算符，vector 没有。** 需要自行定义输入输出格式：
> ```cpp
> for (auto x : values) { cout << x << ' '; }
> cout << '\n';
> ```

---

## 7.10 vector 可以包含其他类型 A vector Can Contain Other Values

```cpp
// 文本值 Text values
vector<string> names{"Ada", "Alan"};
names.push_back("Grace");

// 二维 vector — 值的行 Rows of values
vector<vector<int>> rows{{1, 2, 3}, {4, 5}};
cout << rows[1][0];  // 输出 4（行 1，元素 0）
```

> 💡 vector 的行可以不等长。vector of vectors 是独立行的序列（sequence of separate rows），后续会用于存储表（tables）和图的邻接表（graph adjacency lists）。

---

# 8. 存储机制 Inside a Vector

## 8.1 连续内存 Contiguous Memory

`vector<int>` 将元素存储在连续的内存块（contiguous block of memory）中。

```
初始状态：  [10, 20, 30, _, _, _, _, _]
            size = 3    capacity = 8

push_back(40) 后：
            [10, 20, 30, 40, _, _, _, _]
            size = 4    capacity = 8
```

> 📌 **空槽是预留存储（reserved storage），不是元素。不能用 `v[i]` 访问它们。**

---

## 8.2 当存储满了 When the Storage Is Full

使用**倍增模型（doubling model）**解释：块满了时，分配容量翻倍的块。

```
追加 50 之前：  [10, 20, 30, 40]    size = 4; capacity = 4
新存储：        [10, 20, 30, 40, 50, _, _, _]  size = 5; capacity = 8
```

**过程：** 分配（Allocate）→ 传输 4 个值（Transfer）→ 追加 50（Append）→ 释放旧存储（Release）

> 💡 vector 自动管理这个工作。实际的增长因子（growth factor）取决于库实现。

---

## 8.3 为什么要倍增？Why Grow by Doubling?

从 capacity 1 开始，追加 8 个值：

| 增长策略（Growth policy） | 每次加 1（One extra slot） | 容量翻倍（Double） |
|---|---|---|
| 使用的 capacity | 1, 2, 3, 4, 5, 6, 7, 8 | 1, 2, 4, 8 |
| 重新分配次数（Reallocations） | 7 | 3 |
| 传输的值数量（Values transferred） | 1+2+3+4+5+6+7 = 28 | 1+2+4 = 7 |

> 💡 **翻倍增长让大量后续追加使用同一块。每次加一会反复传输早期值。**

---

## 8.4 统计扩展次数 Counting the Expansions

| Size | Capacity | 扩展次数（Expansions） |
|---|---|---|
| 1 | 1 | 0 |
| 2 | 2 | 1 |
| 3-4 | 4 | 2 |
| 5-8 | 8 | 3 |
| 9-16 | 16 | 4 |
| 16 | 16 | 4（无更多扩展） |

> 💡 **$n$ 个值：$\log_2 n$ 次扩展。** 跨 $n$ 次插入，总共移动少于 $2n$ 个元素（fewer than 2 per insertion on average）。

---

## 8.5 用 reserve 规划存储 Planning Storage with reserve

如果已知要存储多少值，可以提前请求足够的存储：

```cpp
vector<int> values;
values.reserve(8);

for (int i = 0; i < 8; ++i) {
    values.push_back(i * 10);
}
// reserve(8) 后：size = 0, capacity ≥ 8
// 循环后：size = 8，无重新分配
```

> 📌 **`reserve` 准备存储（prepares storage），`resize` 改变元素数量（changes the number of elements）。** 预留空间不会使 `values[0]` 在空 vector 中有效。

---

## 8.6 读契约，不只是名字 Read the Contract, Not Just the Name

不需要记住每个库函数，但需要检查操作**要求（requires）**和**保证（guarantees）**什么。

```cpp
v.pop_back();
```

| 项目 | 说明 |
|---|---|
| 头文件（Header） | `<vector>` |
| 调用前要求（Before the call） | v 必须非空 |
| 效果（Effect） | 删除最后一个元素，size 减 1 |
| 返回值（Return value） | 无（void） |
| 其他后果（Other consequences） | 旧的最后一个索引不再有效 |

> 📌 参考：[cplusplus.com — vector::pop_back](https://cplusplus.com/reference/vector/vector/pop_back/)。AI 解释有用，但仍需检查操作契约并测试假设。

---

# 9. 课堂练习题

## LeetCode 66 · Plus One

**题目：** 向量存储非负整数的十进制数字（最高位在前）。加一并产生新数字。

| 输入 | 输出 |
|---|---|
| `[4, 2, 9]` | `[4, 3, 0]` |
| `[9, 9]` | `[1, 0, 0]` |

**算法思路：**
1. 从 carry = 1 开始，从右往左处理
2. 9 变成 0，传递进位（carry）
3. 否则加一，结束
4. 如果所有位处理完仍有 carry，resize 加一位，设为 1

**易错点：**
- 从 `int i = n-1` 开始，`i >= 0` 作为循环条件
- 全 9 的情况（如 `[9,9]`）需要额外一位

---

## LeetCode 415 · Add Strings

**题目：** 两个非负整数存储为字符串，返回它们的和作为字符串。每个输入最多 10,000 位。

| num1 | num2 | result |
|---|---|---|
| "456" | "77" | "533" |
| "999" | "1" | "1000" |

**算法思路（逐位相加 Adding Digit by Digit）：**

从右往左，缺失位视为 0。字符转数字：`'6' - '0'` = 6。

| 位（Place） | 求和（Sum） | 数字（Digit） | 进位（Carry） |
|---|---|---|---|
| 个位（Ones） | 6+7+0 = 13 | 3 | 1 |
| 十位（Tens） | 5+7+1 = 13 | 3 | 1 |
| 百位（Hundreds） | 4+0+1 = 5 | 5 | 0 |

存储数字：`[3, 3, 5]`（最低位在前）。倒序读取并拼接字符构建 `"533"`。

**关键代码模式：**
```cpp
carry = sum / 10;
digits.push_back(sum % 10);
```

**程序结构（Program Anatomy）：**
- **状态（State）：** 两个索引指向最后字符，一个 carry，一个空数字向量
- **循环（Repeat）：** 当任一输入还有数字，或 carry 非零时
- **进展（Progress）：** 读取可用数字，追加一个结果数字，向左移动
- **输出（Output）：** 倒序遍历向量，追加 `char('0' + digits[k])`

**易错点：**
- 访问前先检查索引（长度可能不同）
- 用 `||` 不用 `&&` 来处理较长的输入
- 不要忘记最终进位：`"999" + "1"` → `"1000"`
- `'0'` 是字符，不是整数 0——两个方向都要转换

---

# 总结 Summary

> **流（Streams）** 将输入文本转换为值。选择读取一个值、一个词还是一整行，并检查读取是否成功。
>
> **字符串和向量（Strings and vectors）** 为我们存储序列。它们的操作仍有类型、边界、复制和数据修改的规则。
>
> **向量（Vector）** 保留额外容量（spare capacity）以支持增长。理解其存储和重新分配（reallocation）有助于解释简单操作背后的开销。
