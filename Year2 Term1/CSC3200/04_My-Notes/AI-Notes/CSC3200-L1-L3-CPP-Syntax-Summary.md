# CSC3200 L1–L3 C++ 语法速查总结

> Data Structures and Advanced Programming  
> Lecture 1 (Introduction) + Lecture 2 (C++ Fundamentals) + Lecture 3 (Standard Library)  
> 本文仅覆盖写代码必须记忆的语法知识，不含详细解释。

---

## 1. 程序结构与编译

```cpp
#include <iostream>    // stdin/stdout
#include <string>      // std::string
#include <vector>      // std::vector
#include <utility>     // std::pair
#include <cstdlib>     // std::exit
#include <sstream>     // istringstream/ostringstream
#include <iomanip>     // setprecision
#include <cstdio>      // scanf/printf (C 风格)

int main() {
    // 代码写在这里
    return 0;
}
```

**编译命令：**

```bash
g++ -std=c++20 -Wall -Wextra -g main.cpp -o main
```

| 选项 | 作用 |
|---|---|
| `-std=c++20` | 选择 C++20 标准 |
| `-Wall -Wextra` | 启用警告（含未使用变量等）|
| `-g` | 包含调试信息 |
| `-o main` | 指定输出可执行文件名 |
| `-O2` | 开启优化（测性能时用）|

---

## 2. 基本类型

| 类型 | 位数 | 范围 |
|---|---|---|
| `short` | 16 | −32,768 ~ 32,767 |
| `int` | 32 | ±2.1×10⁹ |
| `long long` | 64 | ±9.2×10¹⁸ |
| `unsigned int` | 32 | 0 ~ 4.29×10⁹ |
| `double` | 64 | 约 ±1.8×10³⁰⁸ |
| `bool` | — | `true` / `false`（→ 1 / 0）|
| `char` | 8 | −128~127 或 0~255 |

**关键规则：**

- `signed` 溢出 → **未定义行为**（undefined behavior）
- `unsigned` 溢出 → 回绕（wrap around），有定义
- `int` × `int` 结果仍是 `int`，**赋给 `long long` 不会追溯扩展**

---

## 3. 变量声明与初始化

```cpp
int total;              // 未初始化（禁止读取！）
int total = 0;          // 初始化
int total{0};           // 花括号初始化（拒绝窄化转换）
int total(0);           // 括号初始化
total = 5;              // 赋值
```

**初始化方式对比（窄化转换）：**

| 写法 | 结果 | 原因 |
|---|---|---|
| `int x(5.5);` | `x = 5` | 括号允许截断 |
| `int x = 5.5;` | `x = 5` | 同上 |
| `int x{5.5};` | **编译错误** | 花括号禁止窄化 |

**未初始化局部变量读取 = undefined behavior**，绝不能假设是 0。

---

## 4. 运算符

### 4.1 算术运算

| 运算符 | 示例 | 结果 |
|---|---|---|
| `+` `-` `*` | `7+3`, `7-3`, `7*3` | 10, 4, 21 |
| `/`（整数除） | `7/3`, `-7/3`, `7/-3` | 2, **-2**, **-2** |
| `%`（取余） | `7%3`, `-7%3`, `7%-3` | 1, **-1**, **1** |

**整数除法向零截断**，不是四舍五入（与 Python `//` 不同）。

**余数符号同被除数（a）：** `a = (a / b) * b + a % b`

### 4.2 自增自减

```cpp
int x = 5;
y = ++x;   // x=6, y=6（先加后用）
y = x++;   // x=6, y=5（先用后加）
```

单独使用 `++x;` 和 `x++;` 效果相同。`--` 同理。

### 4.3 复合赋值

`+=`  `-=`  `*=`  `/=`  `%=`

### 4.4 类型提升

- `bool`、`char` 参与运算时提升为 `int`
- `'7' - '0'` = 7（字符 ↔ 数字转换）

### 4.5 运算符优先级（从高到低）

```
++x/--x, +x, -x, !x       ← 最高
* / %
+ -
< <= > >=
== !=
&&
||
= += -= ...                ← 最低
```

括号 `()` 可覆盖默认优先级。

---

## 5. 浮点除法陷阱

```cpp
int total = 7, count = 2;
double avg;
avg = total / count;          // 3.0 （整数除完再赋值）
avg = 1.0 * total / count;   // 3.5 ✓（先让操作数变 double）
avg = total / (count * 1.0); // 3.5 ✓
avg = total / count * 1.0;   // 3.0 ✗（先除完再 ×1.0，来不及了）
```

**必须在除法前让一个操作数变成浮点类型。**

---

## 6. 溢出防护

```cpp
int a = 100000;
// square = a * a;               // ✗ int 溢出（10^10 > 2^31）
long long square = 1LL * a * a;  // ✓ 先用 1LL 扩宽类型
```

**目的类型不能追溯修复已溢出的表达式。** 必须在运算前扩宽操作数。

---

## 7. 布尔表达式与短路求值

```cpp
// && 左边 false → 右边不执行
(d != 0 && 10 / d > 2)   // d=0 时安全，不会除零

// || 左边 true → 右边不执行
(d == 0 || 10 / d > 2)   // d=0 时安全
```

**链式比较不能用 `0 <= x <= 100`**，C++ 会解析为 `(0 <= x) <= 100`，必须写：

```cpp
bool inside = (0 <= x && x <= 100);  // ✓
```

---

## 8. 控制流

### 8.1 if / else if / else

```cpp
if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else {
    grade = 'C';
}
```

### 8.2 for 循环

```cpp
for (int i = 0; i < n; ++i) { ... }
// 遍历半开区间 [0, n)
```

### 8.3 while 循环

```cpp
int remaining = 3;
while (remaining > 0) {
    cout << remaining << '\n';
    --remaining;    // 必须有 progress，否则死循环
}
```

### 8.4 do-while（至少执行一次）

```cpp
do {
    // 至少执行一次
    cin >> choice;
} while (choice != 0);
```

### 8.5 break / continue / exit

| 语句 | 效果 |
|---|---|
| `break` | 跳出当前循环 |
| `continue` | 跳过本次迭代，继续下一次（for 的 `++i` 仍执行）|
| `std::exit(0)` | 终止整个程序（需 `#include <cstdlib>`）|

### 8.6 常见陷阱

```cpp
for (int i{0}; i <= n; ++i)    // 可能多一次迭代（off-by-one）
for (int i{0}; i < n; ++i);    // 分号 = 空循环体！
if (x = 0) { ... }            // 赋值而非比较！应写 x == 0
```

---

## 9. I/O

### 9.1 cin / cout（推荐）

```cpp
int x;
string s;
cin >> x >> s;              // 读一个值 / 读一个词（跳过空白）
getline(cin, s);            // 读一整行（保留空格）

cout << x << ' ' << s << '\n';  // 手动控制空格和换行
// cout << x << s;               // ✗ 无空格无换行！
```

**`>>` 跳过前导空白**；`cin.get(ch)` 读取每个字符（含空格）。

### 9.2 格式化输出

```cpp
#include <iomanip>
cout << fixed << setprecision(2);  // 小数点后 2 位
cout << boolalpha;                 // bool 输出 true/false
// 这些设置持续生效，直到被改变
```

### 9.3 输入检查

```cpp
if (cin >> x) {
    cout << x << '\n';
} else {
    cerr << "Invalid input\n";
}
```

### 9.4 while(cin >> x) 批量读取

```cpp
int x;
long long total = 0;
while (cin >> x) {           // 输入结束或失败时退出
    total += x;
}
```

### 9.5 scanf / printf（C 风格）

```cpp
#include <cstdio>
int n; double price;
scanf("%d %lf", &n, &price);          // %d=int, %lf=double, %lld=long long
printf("n=%d, price=%.2f\n", n, price);
if (scanf("%d %lf", &n, &price) == 2) { ... }  // 检查赋值数
```

| 类型 | scanf | printf |
|---|---|---|
| `int` | `scanf("%d", &x)` | `printf("%d", x)` |
| `long long` | `scanf("%lld", &x)` | `printf("%lld", x)` |
| `float` | `scanf("%f", &x)` | `printf("%f", x)` |
| `double` | `scanf("%lf", &x)` | `printf("%f", x)` |

**scanf 格式串不匹配 → undefined behavior。** `%c` 前加空格 `" %c"` 可跳过空白。

### 9.6 istringstream（从内存字符串读取）

```cpp
#include <sstream>
string line = "CSC3200 42 3.5";
istringstream in(line);
string course; int students; double hours;
if (in >> course >> students >> hours) {
    cout << course << ' ' << students << ' ' << hours;
}
// 同样用 >>, getline, 和成功检查
```

---

## 10. std::string

```cpp
#include <string>
string s = "algorithm";
```

### 基本操作

| 操作 | 结果 |
|---|---|
| `s.size()` | 9 |
| `s.empty()` | false |
| `s.substr(2, 4)` | `"gori"`（从位置 2 取 4 个字符）|
| `s.find("rit")` | 4 |
| `s += "s"` | `"algorithms"` |
| `s.erase(2, 4)` | `"althm"` |

### 关键区别

- `substr(pos, count)` 用**数量**，不是结束位置（Python 用结束位置）
- `find()` 找不到返回 `string::npos`，**不是 0**！不能用 `if(s.find(...))`
- 字符串比较是**字典序**，`"10" < "2"` 为 true（字符 '1' < '2'）
- `"Score: " + "42"` → **编译错误**（两个字面量不能直接拼接）
- `to_string(42)` 将数字转为字符串

### 字面量陷阱

```cpp
auto name = "Ada";           // ✗ 不是 string（是 const char*）
string name2 = "Ada";        // ✓
```

### 字符转换

- `char` → `int`：`ch - '0'`
- `int` → `char`：`char('0' + digit)`

### string vs C-string 对比

| 操作 | C-string (`char[]`) | std::string |
|---|---|---|
| 长度 | `strlen(text)`（找 `\0`）| `text.size()`（O(1)）|
| 赋值 | `strcpy(dst, src)` | `dst = src` |
| 追加 | `strcat(dst, src)` | `dst += src` |
| 比较 | `strcmp(a, b) == 0` | `a == b` |

### C-string 注意事项

```cpp
char word[4];
scanf("%3s", word);    // 限长，留 1 位给 '\0'
// "%s" 不限长 → 溢出风险
// 传 word，不传 &word
```

---

## 11. std::vector

```cpp
#include <vector>
```

### 创建方式

| 写法 | 内容 |
|---|---|
| `vector<int> a;` | 空 |
| `vector<int> b(3);` | `{0, 0, 0}` |
| `vector<int> c(3, 7);` | `{7, 7, 7}` |
| `vector<int> d{3, 7};` | `{3, 7}` |

**圆括号 `(count, value)` vs 花括号 `{elem1, elem2, ...}`**，含义不同！

### 基本操作

| 操作 | 效果 |
|:--|---|
| `v.size()` / `v.empty()` | 元素数量 / 是否为空 |
| `v.front()` / `v.back()` | 首 / 尾元素（需非空）|
| `v.push_back(x)` | 尾部追加 |
| `v.pop_back()` | 尾部删除（**无返回值！**）|
| `v.clear()` | 清空，size = 0 |
| `v[i]` | 访问（**不做边界检查，越界 = UB**）|
| `v.at(i)` | 访问（越界抛异常）|
| `v.reserve(n)` | 预留容量（不改变 size）|
| `v.resize(n)` | 改变 size（多余补 0）|

### 遍历

```cpp
// 需要下标
for (int i = 0; i < v.size(); ++i) {
    cout << i << ": " << v[i] << '\n';
}

// 只需值（x 是副本！修改 x 不影响 v）
for (auto x : v) {
    cout << x << '\n';
}
```

### vector 没有内置 I/O

```cpp
// cout << v;  // ✗ 编译错误
for (auto x : v) cout << x << ' ';  // ✓ 手动输出
```

### 嵌套 vector

```cpp
vector<vector<int>> rows{{1, 2, 3}, {4, 5}};
cout << rows[1][0];  // 4
// 行长度可以不同
```

### size 与 capacity

- **size**：实际元素数
- **capacity**：无需重新分配即可容纳的元素数
- 满了时按**翻倍模型**重新分配（amortized O(1)）
- `reserve(n)` 预分配空间；`resize(n)` 改变实际大小

### 值拷贝（Value Semantics）

```cpp
vector<int> a{1, 2, 3};
auto b = a;       // b 是独立副本
b[0] = 99;        // a 不受影响
```

与 Python `b = a`（共享引用）完全不同！

---

## 12. auto 类型推导

```cpp
auto count = 5;      // int
auto rate = 2.5;     // double
auto ready = true;   // bool
auto grade = 'A';    // char
```

### 规则

- **必须有初始化器**（`auto i;` → 编译错误）
- 推导后类型**固定不变**（不是 Python 的动态绑定）
- `auto x = 5; x = 2.5;` → x 仍是 int，2.5 被截断为 2
- **不会自动扩展**：`auto x = 1000000000; x*3` 可能溢出，用 `1000000000LL`
- `auto` 推导表达式类型：`auto a = total/count;` → int（先除完再推导）

---

## 13. std::pair

```cpp
#include <utility>
std::pair<double, double> roots{1.0, 2.0};
roots.first;     // 1.0
roots.second;    // 2.0
```

- 类型可不同：`std::pair<bool, double>`
- 成员名固定为 `first` 和 `second`

---

## 14. struct

```cpp
struct QuadraticResult {
    bool hasRealRoots;
    double firstRoot;
    double secondRoot;
};   // ⚠️ 别忘了分号！

QuadraticResult result{true, 1.0, 2.0};
result.hasRealRoots;     // true
result.firstRoot;        // 1.0

auto copy = result;      // 值拷贝，独立副本
copy.firstRoot = 5.0;    // result.firstRoot 不变
```

### struct 自带 / 不自带的操作

| 操作 | 是否支持 |
|---|---|
| 赋值 `=` | ✓ |
| 拷贝构造 | ✓ |
| `cout << result` | ✗ |
| `cin >> result` | ✗ |
| `result + result` | ✗ |
| `result == result` | ✗ |

需逐成员操作：`cin >> result.firstRoot;`

---

## 15. 常见易错点速查

| 错误 | 正确做法 |
|---|---|
| `0 <= x <= 100` | `0 <= x && x <= 100` |
| `auto name = "Ada"` | `string name = "Ada"` |
| `cout << v`（vector） | `for(auto x : v) cout << x;` |
| `pop_back()` 的返回值 | 先 `back()` 读取，再 `pop_back()` |
| `find()` 返回 0 判断 | `find() != string::npos` |
| `int a = 1e9; a*a` 溢出 | `1LL * a * a` |
| `total / count` 赋给 double | `1.0 * total / count` |
| 未初始化变量读取 | 始终初始化 |
| `for(i=0; i<=n; i++)` | 确认是否应为 `i < n` |
| `for(...);` 分号 | 检查循环体是否被意外截断 |
